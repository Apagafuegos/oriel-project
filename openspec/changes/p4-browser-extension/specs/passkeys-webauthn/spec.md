# Spec Delta

## Purpose
Define how the extension creates and uses synced passkeys on Chromium and Firefox pages, validates relying-party identity, and always leaves the browser's native WebAuthn path available.

## ADDED Requirements

### Requirement: Transparent WebAuthn Interception
On Chromium and Firefox in full mode, the extension SHALL offer vault passkeys for `navigator.credentials.create()` and `get()` calls with `publicKey` options. Other credential types and other API behavior MUST be unchanged, and the page-world script MUST be at most 3 KB gzipped.

#### Scenario: Password credential request
- **WHEN** a page calls `navigator.credentials.get({ password: true })`
- **THEN** the call reaches the browser's native implementation with unmodified arguments and result

#### Scenario: Page feature detection
- **WHEN** a page inspects `PublicKeyCredential`, its static capability methods and the returned credential object
- **THEN** results have the standard shape, including `instanceof` checks, `toJSON()` and `getClientExtensionResults()`

### Requirement: Page World Has No Authority
Everything received from the page-world script SHALL be treated as untrusted page input. The channel MUST carry only WebAuthn options and results, and the background MUST derive origin, top-level origin and frame relationship from browser-supplied sender data. The script MUST NOT receive vault metadata, tokens or keys.

#### Scenario: Page hijacks the channel
- **WHEN** a hostile script captures the channel and sends forged requests claiming another origin
- **THEN** the forged origin is ignored and the attacker can do nothing it could not do by calling `navigator.credentials` directly

### Requirement: Relying Party Identity Validation
The extension SHALL accept an `rpId` only if it equals the frame's host or is a registrable-domain suffix of it under the bundled Public Suffix List, in a secure context. Requests the extension cannot validate, including related-origin requests, MUST be passed to the native implementation, not answered with an error or a vault passkey.

#### Scenario: Public suffix as rpId
- **WHEN** a page on `https://example.co.uk` requests `rpId: "co.uk"`
- **THEN** no vault passkey is offered or used and the native implementation decides the outcome

#### Scenario: Related origin request
- **WHEN** a page on `https://example.de` requests `rpId: "example.com"`
- **THEN** the call is passed to the browser unchanged

### Requirement: Cross-Origin Frames and Permissions Policy
In a cross-origin frame, the extension SHALL serve a WebAuthn request only when the document's permissions policy allows that operation, and MUST set the cross-origin and top-origin client data accordingly and name both sites in the prompt.

#### Scenario: Frame without delegation
- **WHEN** a cross-origin frame without `publickey-credentials-get` permission calls `get()`
- **THEN** the extension does not prompt and the native implementation rejects the call

### Requirement: Explicit Consent and User Verification
Creation and assertion SHALL require an explicit choice in extension-origin UI showing the relying party, account and operation. When verification is `required`, or the item demands re-prompt, the user MUST verify with desktop biometrics or the master password. User-verified MUST be reported only if verification took place for that request.

#### Scenario: Verification required and vault already unlocked
- **WHEN** a site requests `userVerification: "required"` while the vault is unlocked
- **THEN** the extension asks for verification before signing

#### Scenario: Verification preferred and skipped
- **WHEN** a site requests `userVerification: "preferred"` and the user confirms without verifying
- **THEN** the assertion reports user presence without user verification

### Requirement: Conditional UI
For conditional `get()` requests, the extension SHALL show matching passkeys in the inline menu of fields annotated with `webauthn`, without a modal prompt. The native conditional request MUST remain active in parallel, and completing either path MUST cancel the other.

#### Scenario: Passkey chosen from the inline menu
- **GIVEN** a login page with a pending conditional request and a matching vault passkey
- **WHEN** the user focuses the username field and chooses the passkey
- **THEN** the page's promise resolves with the vault assertion and the native request is aborted without a visible error

#### Scenario: Page aborts the request
- **WHEN** the page aborts its signal while the menu is open
- **THEN** the passkey option disappears and the page receives an `AbortError`

### Requirement: Conditional Creation
When a site requests conditional creation right after a password sign-in, the extension MAY create a passkey for the login it just filled if the user has enabled automatic upgrades. The setting MUST default to off, the account name and origin MUST match, and a visible notice MUST follow.

#### Scenario: Upgrade after password sign-in
- **GIVEN** automatic upgrades are enabled and the extension filled a password on this site in the last 5 minutes
- **WHEN** the site requests conditional creation for the same account
- **THEN** a passkey is stored with that login and a notice offers undo

### Requirement: No Repeated Prompts After a Refusal
After the user refuses a passkey prompt or the unlock before it, the extension SHALL NOT open another one for pages in that tab until the user has clicked or pressed a key there. Until then, such requests MUST fail with `NotAllowedError`.

#### Scenario: Page asks again at once
- **WHEN** a page requests a passkey again right after the user said no, without a click in between
- **THEN** no window opens and the page receives a `NotAllowedError`

### Requirement: Passkey Creation Rules
Creation SHALL honor `excludeCredentials`, supported algorithms, resident-key and authenticator-attachment options. A new passkey MUST be stored and acknowledged by the local encrypted cache before the page receives the result. Security-key-only requests MUST go to the native implementation.

#### Scenario: Account already has a vault passkey
- **WHEN** `excludeCredentials` contains a passkey already in the vault
- **THEN** no new passkey is created and the user can choose another authenticator

#### Scenario: Storage fails
- **WHEN** the new passkey cannot be persisted
- **THEN** the page does not receive a credential and the user is told that nothing was saved

### Requirement: Native Fallback Always Available
Every extension passkey prompt SHALL offer "Use another device or security key", which calls the native implementation saved before page scripts ran. If the vault is locked and the user declines to unlock, the background is unavailable, or no answer arrives in 3 seconds before UI is shown, the call MUST fall back to native.

#### Scenario: User prefers a hardware key
- **WHEN** the user chooses "Use another device or security key"
- **THEN** the original options are passed to the browser's native dialog and the page receives its result

#### Scenario: Extension updated while the page is open
- **WHEN** the extension context is invalidated by an update and the page calls `get()`
- **THEN** the native implementation handles the call and no exception reaches the page

### Requirement: Safari Defers to the OS Provider
The Safari build SHALL NOT intercept WebAuthn. Passkeys in Safari MUST be provided by the `oriel-apple` credential provider, and the extension MUST guide the user to enable it when a passkey item matches the site.

#### Scenario: Passkey page in Safari
- **WHEN** a page calls `navigator.credentials.get()` in Safari with the extension enabled
- **THEN** the native Safari sheet handles the request
