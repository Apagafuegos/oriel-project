# Spec Delta

## Purpose
Define the multi-browser extension shell, its permission modes, and how vault keys, sessions, cached data, messages and the clipboard are handled so that secrets stay out of web pages and off disk.

## ADDED Requirements

### Requirement: Multi-Browser Manifest V3 Builds
The extension SHALL build from one codebase as Manifest V3 for Chromium 120+, Firefox 140+ and Safari 17+. Each build MUST contain only the permissions and scripts its browser needs, and a missing browser API MUST disable the dependent feature visibly rather than cause an error.

#### Scenario: Three clean builds
- **WHEN** CI builds all targets from a clean checkout
- **THEN** it produces a Chromium zip, a Firefox xpi and a Safari resource bundle, and each passes its browser's manifest linter without errors

#### Scenario: Safari build excludes the WebAuthn shim
- **WHEN** the Safari bundle is inspected
- **THEN** it contains no page-world WebAuthn script, because passkeys are handled by the OS credential provider

### Requirement: Store Data-Use Declarations
The Firefox manifest SHALL declare `data_collection_permissions` with `required: ["none"]`, and the extension MUST contain no telemetry, analytics, crash upload or remote code. Network requests MUST go only to the user-configured `oriel-server` origin.

#### Scenario: Network destinations are audited
- **WHEN** the end-to-end suite records all extension-initiated requests during onboarding, sync, icon loading, breach check and fill
- **THEN** every request targets the configured server origin and no other host

### Requirement: Full and Minimal Permission Modes
Installation SHALL NOT require access to all sites. Onboarding SHALL offer full mode, which requests host access for in-page suggestions, and minimal mode, which uses only `activeTab`. The user MUST be able to switch modes later, and revoking host access MUST move the extension to minimal mode without losing data.

#### Scenario: Minimal mode fill
- **GIVEN** minimal mode with a matching login for the current site
- **WHEN** the user presses the fill shortcut or chooses the login in the popup
- **THEN** the extension gains access to that tab only, fills it, and has no content script in any other tab

#### Scenario: Host access is revoked in browser settings
- **WHEN** the user removes host permission while the extension is running
- **THEN** page scripts are unregistered, the toolbar shows minimal mode, and popup and shortcut filling still work

### Requirement: Background-Only Key Custody
Vault keys and the cryptographic module SHALL exist only in the extension background context. Popup, side panel, options, inline menu and content scripts MUST NOT load the module or receive a session handle, and MUST receive only the summaries or single field values needed for the current user action.

#### Scenario: Content script asks for a vault export
- **WHEN** a content script sends a message requesting item lists, keys, a session blob or an arbitrary secret field
- **THEN** the background rejects it as unauthorized for that sender class and records a local security event without secret values

#### Scenario: Popup lists items
- **WHEN** the popup opens on an unlocked vault
- **THEN** it receives summaries only, and a password crosses to the popup only after the user reveals or copies that password

### Requirement: Session Survives Background Suspension
After the browser suspends the background, the extension SHALL restore an unlocked session from an encrypted session blob kept in in-memory session storage restricted to trusted contexts. Raw keys MUST NOT be written to any storage. The blob MUST be wrapped by a non-extractable browser-held key where the browser supports it.

#### Scenario: Service worker restarts between two fills
- **GIVEN** an unlocked vault whose background was terminated by the browser
- **WHEN** the user focuses a login field
- **THEN** the session is restored without a password prompt and suggestions appear within 250 ms at p95

#### Scenario: Browser restarts
- **WHEN** the browser is closed and reopened
- **THEN** session storage is empty and the vault is locked

#### Scenario: Session blob fails authentication
- **WHEN** the stored blob is altered or its wrapping key is missing
- **THEN** the extension deletes the blob and locks, without retrying or falling back to unwrapped data

### Requirement: Automatic and Manual Locking
The extension SHALL lock on manual command, on the configured inactivity timeout (default 15 minutes), on system lock where the browser reports it, and on browser restart. Locking MUST invalidate the session handle, remove the session blob and pending save candidates, close in-page UI, and notify all extension views within 500 ms.

#### Scenario: Timeout elapses while the background is suspended
- **WHEN** the timeout expires during suspension and the background later wakes
- **THEN** the absolute deadline is checked before the session is restored, and the vault stays locked

#### Scenario: Lock with an open menu
- **WHEN** the vault locks while an inline menu is open
- **THEN** the menu closes or shows the locked state, and no item names remain in the page or menu document

### Requirement: Validated Message Boundaries
Every message received by the background SHALL be validated against a strict schema and authorized by sender class derived from browser-supplied sender data, not from the message body. Unknown message types, extra properties and oversized payloads MUST be rejected.

#### Scenario: Page-controlled origin claim
- **WHEN** a message from a content script carries an origin that differs from the browser-supplied sender origin
- **THEN** the background uses the browser-supplied origin and rejects the message as malformed

#### Scenario: Fuzzed message input
- **WHEN** the boundary test sends 10,000 generated malformed messages to each handler
- **THEN** all are rejected with a typed error, no handler throws an uncaught exception, and no secret appears in a response

### Requirement: Restrictive Content Security Policy
Extension pages SHALL run only packaged scripts, allow WebAssembly compilation, and disallow inline script, `eval`, remote code, objects and plugins. Source code MUST NOT assign untrusted strings to HTML-parsing sinks.

#### Scenario: Item name contains markup
- **WHEN** a vault item is named `<img src=x onerror=alert(1)>`
- **THEN** every extension view shows it as literal text and no request or script execution occurs

### Requirement: Popup, Side Panel and Options
The popup and side panel SHALL provide current-site suggestions, search, item view and edit, generator, TOTP, lock and account state, with complete keyboard operation and WCAG 2.2 AA conformance. Options SHALL cover server, timeout, permission mode, clipboard, autofill, never-save sites and pairing.

#### Scenario: Suggestion is one action away
- **WHEN** the user opens the popup on a site with one matching login and presses Enter
- **THEN** that login is filled into the page and the popup closes

#### Scenario: Large vault stays responsive
- **WHEN** the user searches a vault of 10,000 items
- **THEN** results update within 50 ms at p95 and scrolling renders only visible rows

### Requirement: Encrypted Offline Cache and Live Sync
The extension SHALL cache vault items only as ciphertext envelopes, fetch changes by revision, and react to server push notifications. When a write is rejected as stale, the local edit MUST be kept as a labeled conflict copy. Sync failure MUST NOT block use of cached items.

#### Scenario: Edit conflicts with a newer revision
- **WHEN** the server answers a save with 409 and a newer envelope
- **THEN** the newer version is stored, the user's edit is saved as a conflict copy, and the user is told

#### Scenario: Server is unreachable
- **WHEN** the vault is unlocked and the server is offline
- **THEN** search and fill work from the cache, new items are queued encrypted, and the UI shows the offline state

### Requirement: Clipboard Auto-Clear
Copied secrets SHALL be removed from the clipboard after a configurable delay (default 30 seconds) and on lock. If clipboard reading is permitted, the extension MUST clear only when the content is still the copied secret. Without that permission it MUST explain that clearing may overwrite newer content and let the user disable it.

#### Scenario: User copied something else
- **GIVEN** clipboard read permission is granted
- **WHEN** the user copies a password and then other text before the delay expires
- **THEN** the newer text is left untouched

#### Scenario: Popup closes after copying
- **WHEN** the popup closes immediately after a password is copied
- **THEN** the clear still happens within 5 seconds of the configured delay

### Requirement: Account Unlock and Server Onboarding
The extension SHALL let the user set a self-hosted server URL, sign in with the zero-knowledge login flow including second factors, and unlock offline afterwards. Server URLs MUST use HTTPS except for loopback hosts. The master password MUST NOT be stored or sent to the server.

#### Scenario: Plain HTTP server on a public host
- **WHEN** the user enters `http://vault.example.com`
- **THEN** onboarding refuses the URL and explains that HTTPS is required

#### Scenario: Wrong master password offline
- **WHEN** the user enters a wrong master password while offline
- **THEN** unlock fails with a generic message and repeated failures are delayed progressively

### Requirement: Account Creation
The extension SHALL let the user create an account on a server that accepts new ones. It MUST ask for the master password twice, MUST say that nobody can recover it, and MUST refuse one that `oriel-core` rates below 3 of 4, before anything is sent.

#### Scenario: Weak master password
- **WHEN** the user chooses `password` as the master password
- **THEN** the extension explains why it is refused and sends no request

### Requirement: Account Settings
The options page SHALL let the user change the master password, turn two-step sign-in on and off, get new recovery codes, and see and sign out devices. The first three MUST ask for the current master password. Wrong ones count like those for unlocking.

#### Scenario: Answer to a password change is lost
- **WHEN** the connection breaks after the extension has sent the change
- **THEN** it says that either password may be the right one, and the vault on this device still opens with the old one until the user signs in again

#### Scenario: Recovery codes
- **WHEN** two-step sign-in was turned on
- **THEN** the page shows the recovery codes once and warns before it is closed

### Requirement: Remote Sign-Out Takes Effect Locally
When the server says that this device was signed out, the extension SHALL lock the vault and delete its unlock record and tokens, so that the master password alone no longer opens anything there. Changes that the server never got stay encrypted until the same account signs in again.

#### Scenario: Device signed out from another one
- **WHEN** the user signs out this browser from another device while it is online
- **THEN** the vault locks and opens again only after a new sign-in with the server
