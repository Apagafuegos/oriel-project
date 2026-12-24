# Spec Delta

## Purpose
Define the iOS vault app, the iOS and macOS credential provider that must work within strict memory limits, and the Safari Web Extension container that reuses the browser extension bundle.

## ADDED Requirements

### Requirement: Apple Platform Scope
The project SHALL deliver an iOS 17+ vault app, a credential provider extension for iOS 17+ and macOS 14+, and a Safari Web Extension for both. On macOS the container app MUST offer only setup, status and unlock and refer to the desktop app for vault management.

#### Scenario: Opening the macOS container
- **WHEN** the user opens the container app on macOS
- **THEN** it shows whether Safari and the credential provider are enabled, with links to the correct system settings

### Requirement: Shared Store Between App and Extensions
The app and its extensions SHALL share one encrypted store in the App Group container and one Keychain access group. The provider MUST open the store read-mostly, tolerate the app holding it, and MUST NOT be terminated by the system for keeping a database lock while suspended.

#### Scenario: App and provider at the same time
- **WHEN** the app syncs while the provider answers a request
- **THEN** both finish without a corruption, deadlock or lock-related termination

#### Scenario: File protection
- **WHEN** the device has not been unlocked since restart
- **THEN** the store file cannot be read, and the provider reports that the user must unlock the device

### Requirement: Provider Memory Budget
Outside password-based key derivation, the credential provider SHALL keep its physical memory footprint at or below 40 MB in every flow with a 5,000-item vault. It MUST look up matches by domain index, decrypt only matching items, and MUST NOT load the full vault, icons or the full app interface.

#### Scenario: Password lookup in a large vault
- **WHEN** the provider lists matches for one site from a vault of 5,000 items
- **THEN** the peak footprint is at most 40 MB and only matching items are decrypted

#### Scenario: Memory gate fails
- **WHEN** any scripted provider flow exceeds 40 MB on a physical device
- **THEN** the release gate fails and reports the flow and its peak

### Requirement: Unlock in the Provider
The provider SHALL unlock through Face ID, Touch ID or the device-bound Keychain item without password-based key derivation. Master-password unlock inside the provider MUST be offered only if the account's key-derivation memory is at most 48 MiB, and MUST stay below 96 MB in total. Otherwise the user MUST be directed to the app.

#### Scenario: Account uses the default key derivation
- **WHEN** biometrics are unavailable and the account uses 64 MiB of key-derivation memory
- **THEN** the provider asks the user to unlock in the app and does not start the derivation

#### Scenario: Face ID enrollment changes
- **WHEN** the biometric set has changed since enrollment
- **THEN** the Keychain item is unusable and the master password is required in the app

### Requirement: Biometric Offer After the First Password Unlock
After the first successful unlock with the master password on a device with Face ID or Touch ID set up, the app SHALL offer it once by its name, with "Turn on" and "Not now". The offer MUST NOT block the vault, and biometric unlock MUST stay off unless the user accepts. The offer MUST NOT return after an answer; the settings keep the option.

#### Scenario: Offer accepted
- **WHEN** the user chooses "Turn on" right after unlocking with the master password
- **THEN** the app stores the Keychain item and the next unlock uses Face ID or Touch ID

#### Scenario: Offer declined
- **WHEN** the user chooses "Not now"
- **THEN** biometric unlock stays off and the offer does not appear again for this account on this device

### Requirement: Password AutoFill
The provider SHALL return passwords for the service identifiers supplied by the system, using the same address-matching rules as other clients. It MUST offer search for unmatched items with a clear statement of the requesting site or app, and return only the chosen credential.

#### Scenario: Suggestion above the keyboard
- **WHEN** the user taps a suggested login and passes Face ID
- **THEN** the login is filled without showing the provider's own screen

#### Scenario: No match
- **WHEN** no item matches the requesting site
- **THEN** the provider shows search with the site's name, and choosing an item needs confirmation because the site differs

### Requirement: Passkeys on Apple Platforms
The provider SHALL register and use passkeys for the relying party supplied by the system, honor exclusion lists and supported algorithms, and report user verification only if it took place. A new passkey MUST be saved in the store before registration completes.

#### Scenario: Passkey registration in Safari
- **WHEN** a site registers a passkey and the user chooses Oriel
- **THEN** a standard relying-party verifier accepts the registration, and the passkey syncs to other devices

#### Scenario: Save fails
- **WHEN** the store cannot be written
- **THEN** registration is cancelled with an error and the site receives no credential

### Requirement: Credential Identity Index
The app SHALL publish account names, sites and passkey identifiers to the system identity store so that suggestions appear above the keyboard. Because this data is held by the system outside the encrypted store, the user MUST be told, be able to turn it off, and have it removed on sign-out.

#### Scenario: Item deleted on another device
- **WHEN** a login is deleted elsewhere and the app syncs
- **THEN** its entry is removed from the system identity store

#### Scenario: Suggestions turned off
- **WHEN** the user disables system suggestions
- **THEN** all entries are removed and the provider remains usable through its search screen

### Requirement: One-Time Codes Through the System
On system versions that support it, the provider SHALL supply one-time codes for matching fields. On other versions the app MUST offer to copy the code after a password fill, with a time-limited, device-local clipboard entry.

#### Scenario: Universal Clipboard
- **WHEN** a code or password is copied on iOS
- **THEN** it is not shared to other devices and expires after the configured delay

### Requirement: iOS App Privacy
The iOS app SHALL support all item types, search, generator, codes, import and health reports, lock after a configurable time, hide its content in the app switcher, and conceal secrets during screen recording. It MUST meet WCAG 2.2 AA equivalents with VoiceOver and Dynamic Type.

#### Scenario: App switcher
- **WHEN** the user opens the app switcher
- **THEN** the app's preview shows a cover without vault content

### Requirement: Safari Extension From Pinned Bundle
The Safari Web Extension SHALL be built from an exact `oriel-extension` release identified by version and SHA-256 checksum, without changing its files. The build MUST fail on a checksum mismatch.

#### Scenario: Bundle altered
- **WHEN** the downloaded Safari bundle does not match the pinned checksum
- **THEN** the build stops before packaging

### Requirement: Safari Native Unlock Handler
The extension's native handler SHALL accept only messages from its own extension, validate them against a fixed schema, and offer only unlock, lock and status. A session MUST be released only after biometric or passcode release by the Keychain. The handler MUST NOT return single vault values.

#### Scenario: Unlock with Touch ID in Safari
- **WHEN** the user chooses unlock in the Safari popup and passes Touch ID
- **THEN** the extension is unlocked without entering the master password

#### Scenario: Unknown message
- **WHEN** the handler receives an unknown or malformed message
- **THEN** it returns a typed error and no vault data

#### Scenario: Passkeys in Safari
- **WHEN** a site requests a passkey in Safari
- **THEN** the credential provider handles it and the web extension does not intervene

### Requirement: Apple Release Gate
Before release, the app and provider SHALL pass password and passkey sign-in in Safari and three native apps on two physical iPhones, one of them the oldest supported class, and on macOS Safari. The App Store privacy declaration MUST match observed network traffic.

#### Scenario: Oldest device is slow
- **WHEN** the provider takes more than 1 second at p95 from request to match list on the oldest device
- **THEN** the release gate fails
