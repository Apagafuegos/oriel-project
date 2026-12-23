# Spec Delta

## Purpose
Define the authenticated channel between the extension and the desktop application, unlock and lock synchronization, launcher-initiated fills, and the blind agent fill hook with its enforced limits and stated limitations.

## ADDED Requirements

### Requirement: Registered Native Host Only
The extension SHALL communicate with the desktop only through the native messaging host `com.oriel.bridge`, opened on demand when the feature is enabled. The native messaging permission MUST be optional and requested when the user starts pairing. The extension MUST work fully without a desktop application.

#### Scenario: Desktop is not installed
- **WHEN** the user enables desktop integration and the host is missing
- **THEN** the extension shows installation guidance and all other features keep working

### Requirement: Verified Pairing
Before exchanging anything but handshake messages, the extension and desktop SHALL complete a mutual hybrid post-quantum handshake, show the same five-word fingerprint in both applications, and require confirmation in both. The peer identity MUST be pinned. A pairing MUST use only one handshake: if it fails, only the user can start another. The native host MUST relay only encrypted frames after the handshake.

#### Scenario: Successful pairing
- **WHEN** the user confirms that the five words match in both applications
- **THEN** both sides pin the peer's identity and later connections need no confirmation

#### Scenario: Handshake fails while pairing
- **WHEN** the handshake of a pairing fails or its connection closes
- **THEN** the pairing ends and the extension does not try again on its own

#### Scenario: Peer identity changes
- **WHEN** a paired desktop presents a different identity key
- **THEN** the extension refuses the connection, sends nothing sensitive and asks the user to pair again

#### Scenario: Unpaired peer requests a fill
- **WHEN** a fill or unlock message arrives before pairing is confirmed
- **THEN** it is rejected with `UntrustedPeer` and the port is closed

### Requirement: Frame Integrity and Limits
Every bridge message SHALL be versioned, authenticated, ordered and at most 1 MB. Replayed, reordered, unknown or undecryptable messages MUST close the channel without processing. Requests MUST carry a unique identifier and time out.

#### Scenario: Replayed frame
- **WHEN** a previously received encrypted frame is delivered again
- **THEN** decryption fails, the channel closes, and no action is repeated

### Requirement: Unlock With Desktop
A paired extension SHALL be able to request unlock from the desktop. The desktop MUST require biometric or password approval for each request unless it is unlocked and the user chose automatic approval. The session MUST be sealed to a key created for that request and be unreadable to the native host.

#### Scenario: Biometric unlock from the browser
- **GIVEN** a paired and running desktop application
- **WHEN** the user chooses "Unlock with desktop" and passes biometric verification
- **THEN** the extension is unlocked for the same account within 1 second of approval at p95

#### Scenario: Different accounts
- **WHEN** the desktop is signed in to another account
- **THEN** the request fails with an account-mismatch message and the extension stays locked

### Requirement: Lock Synchronization
With synchronization enabled (default on after pairing), locking either side SHALL lock the other within 1 second while connected. Loss of the connection MUST NOT unlock anything or extend any timeout. Unlocking MUST NOT propagate without a request.

#### Scenario: Desktop locks on system sleep
- **WHEN** the desktop locks because the system sleeps
- **THEN** the connected extension locks too, and the vault is locked on wake

### Requirement: Launcher Open-and-Fill
On a request from the paired desktop launcher, the extension SHALL open the item's address in a new tab and offer one fill bound to that tab, item and matching origin for 60 seconds. The desktop user's selection counts as the gesture. All target checks apply, and the form MUST NOT be submitted.

#### Scenario: Launcher opens a login
- **WHEN** the user chooses "Open and fill" for a login in the desktop launcher
- **THEN** the site opens in a new tab and the login is filled once its visible form is verified

#### Scenario: Site redirects elsewhere
- **WHEN** the opened address redirects to an origin that does not match the item
- **THEN** the pending fill is discarded and the user sees why

### Requirement: Agent Fill Authorization
The extension SHALL accept `agent/fill` only over a paired channel, with a valid signed grant that is unexpired, unused, permits browser fill, and lists the item and `allowed_etld1`. The frame's origin MUST match both the grant and the item's own address rules. Any failure MUST occur before decryption.

#### Scenario: Active tab is a phishing page
- **WHEN** an agent requests a GitHub login while the target tab is `https://evil.example/phish`
- **THEN** the extension returns `OriginMismatch`, decrypts nothing and writes nothing to the page

#### Scenario: Ambiguous target
- **WHEN** the tab selector matches several tabs or no tab
- **THEN** the extension returns `TargetAmbiguous` or `TargetNotFound` and does not guess

#### Scenario: Vault is locked
- **WHEN** an agent fill arrives while the extension is locked
- **THEN** it returns `VaultLocked` and does not open an unlock prompt on the agent's behalf more than once per minute

### Requirement: Fill-and-Submit Policy
Agent fills SHALL default to `fill-and-submit`: fill, submit immediately, and clear any still-present secret field after 2 seconds. `fill-only` MUST require explicit permission in the grant. Agent fills MUST NOT apply to cards, cross-origin frames outside the reviewed allowlist, or items marked for re-prompt without fresh user approval.

#### Scenario: Submission does not happen
- **WHEN** the form remains on the page 2 seconds after a fill-and-submit
- **THEN** the secret fields are cleared and the result reports `submitted: false`

#### Scenario: Agent asks for fill-only without permission
- **WHEN** the request asks for `fill-only` and the grant does not allow it
- **THEN** the extension returns `PolicyDenied` and fills nothing

### Requirement: Visible Agent Activity
Every agent fill SHALL show "Filled by agent via Oriel" with the agent's name in extension-origin UI in the page for at least 5 seconds, and mark the toolbar icon. The user MUST be able to stop agent fills immediately from that notice. If the notice cannot be shown visibly, the fill MUST NOT proceed.

#### Scenario: User stops an agent
- **WHEN** the user chooses "Stop agent" in the notice
- **THEN** further agent fills are refused in this browser until re-enabled and the desktop is informed

### Requirement: Secret-Free Agent Results
The result of an agent fill SHALL contain only success state, origin, page title, filled field kinds, submission state and an error code. It MUST NOT contain values, lengths, hints or page content, and each request MUST be recorded in the audit trail as metadata.

#### Scenario: Page title echoes the password
- **WHEN** the page title contains any value that was just filled
- **THEN** the title is omitted from the result

### Requirement: Stated DOM-Reading Limitation
The product SHALL state that an agent able to run scripts in or inspect the same page can read a value after it is filled, and that blind fill does not prevent this. Results MUST carry an exposure notice, and enabling agent fill MUST show this limitation and recommend a separate browser profile.

#### Scenario: Enabling agent fill
- **WHEN** the user turns on agent fill
- **THEN** the limitation is shown in plain language and must be acknowledged before the setting takes effect

#### Scenario: Automation-controlled browser detected
- **WHEN** the target page reports that it is controlled by automation and the grant forbids that
- **THEN** the extension returns `AutomationControlled` and fills nothing
