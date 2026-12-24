# Spec Delta

## Purpose
Define the Android vault application: encrypted storage, hardware-backed unlock, on-device privacy, background sync, one-time codes, import, health reports and distribution.

## ADDED Requirements

### Requirement: Supported Devices and Native Interface
The app SHALL support Android 10 (API 29) and later, target API 36, run on arm64-v8a and x86_64, and adapt to phones, tablets and foldables. It MUST support TalkBack, font scaling to 200 percent, dark theme, high contrast and all shared locales.

#### Scenario: Large font with TalkBack
- **WHEN** TalkBack is active and font scale is 200 percent
- **THEN** unlock, search, copy and edit can be completed, and concealed secrets are announced as concealed

#### Scenario: Fold state changes during editing
- **WHEN** a foldable is opened while an item is being edited
- **THEN** the layout changes to two panes and the unsaved input is kept

### Requirement: Shared Encrypted Store Only
Vault data SHALL be stored only through the encrypted store in `oriel-core-android`. The app MUST NOT keep vault content in another database, preferences, saved instance state, logs, notifications or backups, and MUST exclude its data from cloud backup and device transfer.

#### Scenario: Storage inspection
- **WHEN** a test vault with marker strings is used and the app's private directory is then inspected
- **THEN** no marker string is found in any file

#### Scenario: Process death while editing
- **WHEN** Android kills the process during an unsaved edit
- **THEN** the draft is lost or restored from encrypted storage, and no plaintext appears in saved state

### Requirement: Hardware-Backed Biometric Unlock
Biometric unlock SHALL be opt-in and use a Keystore key in StrongBox or a trusted execution environment that needs a strong biometric for each use and is invalidated by new enrollment. A successful prompt MUST release the wrapped session through that key; the prompt result alone MUST NOT unlock.

#### Scenario: New fingerprint enrolled
- **WHEN** a fingerprint is added after biometric unlock was enabled
- **THEN** the key is invalid, the wrapped session is deleted and the master password is required

#### Scenario: Only a weak biometric is available
- **WHEN** the device offers only a class 2 biometric
- **THEN** biometric unlock is not offered and the reason is shown

#### Scenario: Software-only Keystore
- **WHEN** the device has no hardware-backed Keystore
- **THEN** biometric and PIN unlock are unavailable and the master password is used

### Requirement: Biometric Offer After the First Password Unlock
After the first successful unlock with the master password on a device with an enrolled class 3 biometric, the app SHALL offer biometric unlock once, with "Turn on" and "Not now". The offer MUST NOT block the vault, and biometric unlock MUST stay off unless the user accepts. The offer MUST NOT return after an answer; the settings keep the option.

#### Scenario: Offer accepted
- **WHEN** the user chooses "Turn on" right after unlocking with the master password
- **THEN** one biometric prompt turns it on, without asking for the master password again

#### Scenario: Offer declined
- **WHEN** the user chooses "Not now"
- **THEN** biometric unlock stays off and the offer does not appear again for this account on this device

### Requirement: PIN Unlock With Lockout
PIN unlock SHALL be opt-in, need at least 6 digits, and combine the PIN with a hardware-backed key so that the stored data cannot be attacked off the device. After 5 wrong attempts the wrapped session MUST be deleted and the master password required.

#### Scenario: Fifth wrong attempt
- **WHEN** the user enters a wrong PIN five times, including across app restarts and reboots
- **THEN** PIN unlock is removed and only the master password works

### Requirement: Locking
The app SHALL lock on manual command, after the configured time in the background (default 5 minutes), on screen off if chosen, and on process restart. Locking MUST erase keys, close the store, clear decrypted state from the interface and end any autofill or passkey flow in progress.

#### Scenario: Return after the timeout
- **WHEN** the user returns after the background timeout
- **THEN** the first frame shows the unlock screen and no vault content

### Requirement: Screen and Input Privacy
Vault windows SHALL be excluded from screenshots, screen recording and the recent-apps preview by default. Secret inputs MUST ask keyboards not to learn from them, and sensitive windows MUST reject touches while another app draws over them.

#### Scenario: Recent apps
- **WHEN** the user opens the recent-apps view with the vault unlocked
- **THEN** the preview shows no vault content

#### Scenario: Overlay during unlock
- **WHEN** another app's overlay covers the unlock or approval screen
- **THEN** touches passing through the overlay are ignored

### Requirement: Sensitive Clipboard
Copied secrets SHALL be flagged as sensitive so that the system hides them in its preview, and cleared after a configurable delay (default 30 seconds). Clearing MUST happen even if the app was closed, and MUST NOT remove newer content where the system lets the app determine that.

#### Scenario: Copy on Android 13 and later
- **WHEN** the user copies a password
- **THEN** the system clipboard preview hides the value

#### Scenario: App in the background at clear time
- **WHEN** the delay expires while the app cannot read the clipboard
- **THEN** the app clears its own clip if it is still the latest known change, otherwise it leaves the clipboard and clears nothing

### Requirement: Offline Use, Background Sync and Wake-Ups
The app SHALL work offline, sync on open and change, and sync in the background at most every 15 minutes or on an empty push wake-up through UnifiedPush or, if chosen, FCM. Background sync MUST move ciphertext only and MUST work while locked. Conflicts MUST be kept as labeled copies.

#### Scenario: Wake-up while locked
- **WHEN** a push wake-up arrives while the vault is locked
- **THEN** changed ciphertext is fetched and stored without unlocking, and no notification shows vault data

#### Scenario: No Google services
- **WHEN** the device has no Google Play services
- **THEN** sync works through UnifiedPush or periodic work, and nothing fails at startup

### Requirement: Complete Vault on Mobile
The app SHALL create, view, edit, search, organize, trash and restore all item types and generate passwords and passphrases. Search MUST return results within 50 ms at p95 for 10,000 items on the reference device.

#### Scenario: Unknown fields from a newer client
- **WHEN** the user edits an item that contains fields added by a newer client version
- **THEN** those fields are preserved after saving

### Requirement: One-Time Codes and QR Scanning
The app SHALL show one-time codes with remaining time and add them by camera scan, image or manual entry. Scanning MUST run on the device, images MUST NOT be stored, and the camera permission MUST be requested only when scanning starts.

#### Scenario: Camera denied
- **WHEN** the user denies the camera permission
- **THEN** image and manual entry remain available

#### Scenario: Unrelated QR code
- **WHEN** the scanned code is not an `otpauth` address
- **THEN** the app rejects it, opens no link and explains what is expected

### Requirement: Import and Vault Health
The app SHALL import Bitwarden JSON and CSV files through the system file picker with a preview and an all-or-nothing commit, and provide the same health checks and privacy rules as the desktop app. Imported files MUST NOT be copied into app storage.

#### Scenario: Import cancelled
- **WHEN** the user leaves the import at the preview
- **THEN** the vault is unchanged and no temporary file exists

### Requirement: Distribution Variants
The project SHALL build a Play variant and a variant without proprietary libraries, both free of analytics and advertising code. The Play data-safety form MUST match observed network behavior, and Phase 6a MUST be released to the Play internal track before Phase 6b starts.

#### Scenario: Dependency audit
- **WHEN** the free variant's dependency graph is checked
- **THEN** it contains no Google Play services, Firebase or ML Kit library

### Requirement: Android Performance Limits
On the reference mid-range device, warm start to an interactive screen SHALL take under 400 ms and cold start under 900 ms at p95, scrolling 5,000 items MUST have under 1 percent janky frames, and the per-ABI download MUST be under 25 MB.

#### Scenario: Startup regression
- **WHEN** the macrobenchmark shows a warm start p95 of 460 ms
- **THEN** the release gate fails
