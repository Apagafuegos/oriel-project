# Spec Delta

## Purpose
Define how the desktop application unlocks with operating-system biometrics and keyrings, hardens its process against secret leakage, and treats the clipboard and screen capture as untrusted surfaces.

## ADDED Requirements

### Requirement: Opt-In Biometric Unlock
Biometric unlock SHALL be off by default and enabled only after a successful master-password unlock on that device. It MUST store only a wrapped session secret, never the master password, and MUST be removable. The master password MUST be required at least every 14 days and after a restart if the user chooses.

#### Scenario: Enabling biometrics
- **WHEN** the user enables biometric unlock
- **THEN** the application asks for the master password, stores a wrapped secret in the OS facility and proves a round trip before reporting success

#### Scenario: Biometrics disabled
- **WHEN** the user turns biometric unlock off or signs out
- **THEN** the wrapped secret and its OS key are deleted

#### Scenario: Password entered a moment ago
- **WHEN** the user enables biometric unlock within 5 minutes of entering the master password
- **THEN** the application does not ask for the master password again

### Requirement: Offer After the First Password Unlock
After the first successful unlock with the master password on a device where biometric unlock can be used, the application SHALL offer it once, with "Turn on" and "Not now". The offer MUST NOT block the vault, and biometric unlock MUST stay off unless the user accepts. The offer MUST NOT return after an answer; the settings keep the option.

#### Scenario: Offer accepted
- **WHEN** the user chooses "Turn on"
- **THEN** the application asks the system for the user and turns it on, or on Linux first shows the stated limits and the optional PIN

#### Scenario: Offer declined
- **WHEN** the user chooses "Not now"
- **THEN** biometric unlock stays off and the offer does not appear again for this account on this device

#### Scenario: Nothing to offer
- **WHEN** the device has no reader or no enrolled finger
- **THEN** no offer appears

### Requirement: Biometric Prompt at Start
With biometric unlock on, the application SHALL ask by itself only when it starts, after the PIN if there is one. After locking it MUST wait for the user to ask. The master password MUST remain usable while the system asks, and using it MUST cancel the question.

#### Scenario: Vault locked while in use
- **WHEN** the vault locks, by the user or after a time without use
- **THEN** no prompt opens until the user chooses "Unlock with fingerprint"

### Requirement: macOS Biometric Binding
On macOS the wrapped secret SHALL be a device-only Keychain item released only by the current biometric set. A change of enrolled fingerprints MUST invalidate it and require the master password. A positive biometric result without the Keychain releasing the secret MUST NOT unlock.

#### Scenario: New fingerprint added
- **WHEN** a fingerprint is added in system settings after enrollment
- **THEN** the next biometric unlock fails and the application asks for the master password and offers to enroll again

### Requirement: Windows Hello Binding
On Windows the wrapping key SHALL be derived from a Windows Hello protected key that requires user verification for each use. If Hello is unavailable, reset or changed, the application MUST fall back to the master password.

#### Scenario: Hello credential reset
- **WHEN** the Windows Hello credential was reset
- **THEN** unwrapping fails, the stale secret is deleted and the master password is requested

### Requirement: Linux Authorization and Stated Limits
On Linux the wrapped secret SHALL be kept in the Secret Service and released by the application only after a polkit check for `com.oriel.desktop.unlock`. Because other processes of the same user may read an unlocked keyring, the setup screen MUST state that this is weaker than on macOS or Windows, and offer adding a PIN of at least 6 characters. It MUST be offered only if a finger is enrolled. A polkit answer without a question to the user MUST NOT count: if the rules of the system would allow or refuse without asking, biometric unlock is unavailable.

#### Scenario: Administrator allows everything
- **WHEN** a polkit rule allows the action without asking
- **THEN** biometric unlock is shown as unavailable

#### Scenario: No polkit agent or Secret Service
- **WHEN** either service is missing or refuses the request
- **THEN** biometric unlock is shown as unavailable with the reason, and master-password unlock works

#### Scenario: Setup shows the limitation
- **WHEN** a Linux user opens biometric setup
- **THEN** the weaker guarantee is explained before the option can be enabled

### Requirement: Failure and Retry Behavior
A cancelled or failed biometric prompt SHALL never unlock, delete data or loop. After 5 failed attempts in a row the application MUST require the master password. Repeated wrong master passwords MUST be delayed progressively.

#### Scenario: Prompt cancelled
- **WHEN** the user cancels the biometric prompt
- **THEN** the password field is focused and no new prompt appears until the user asks

### Requirement: Process and Memory Hardening
Keys SHALL be kept in locked, erased-on-drop memory. The application and native host MUST disable core dumps and, where the OS allows, debugger attachment and dump inclusion before any secret is loaded. If memory cannot be locked, the application MUST continue with a visible warning in the security status.

#### Scenario: Forced crash
- **WHEN** the unlocked application is terminated with an abort signal in a test build
- **THEN** no core dump is produced by the application, and panic output contains no secret or item name

#### Scenario: Memory-lock limit too low
- **WHEN** the OS refuses to lock the key memory
- **THEN** security status shows the condition and how to raise the limit

### Requirement: Sensitive Clipboard Writes
Copied secrets SHALL be marked with each platform's concealed or history-exclusion hint. The application MUST tell the user when the platform or session offers no such hint. Secrets MUST NOT be placed in the primary selection on Linux.

#### Scenario: Clipboard history on Windows
- **WHEN** a password is copied with clipboard history and cloud clipboard enabled
- **THEN** the password does not appear in either

### Requirement: Content-Verified Clipboard Clearing
Copied secrets SHALL be cleared after a configurable delay (default 30 seconds), on lock and on exit, only if the clipboard still holds the copied value or the application still owns it. If neither can be determined, the application MUST leave the content and tell the user.

#### Scenario: Newer content present
- **WHEN** the user copies other text before the delay expires
- **THEN** the newer content is left unchanged

#### Scenario: Application exits early
- **WHEN** the user quits the application 5 seconds after copying a password
- **THEN** the password is cleared before the process ends

### Requirement: Screen-Capture Protection
Where the OS supports it, windows showing vault content SHALL be excluded from screenshots and screen sharing by default, with a user setting. On platforms or OS versions where exclusion is absent or not dependable, the settings MUST say so and MUST NOT show protection as active.

#### Scenario: Windows screen sharing
- **WHEN** the user shares the screen on Windows with protection enabled
- **THEN** the vault window appears blank or absent to viewers

#### Scenario: Linux session
- **WHEN** the user opens capture settings on Linux
- **THEN** the setting is shown as not supported, and concealment on blur is described as the available protection
