# Spec Delta

## Purpose
Define how the Android app provides passwords, one-time codes and passkeys to other apps and browsers, and how it verifies who is asking before releasing anything.

## ADDED Requirements

### Requirement: Autofill Service Coverage
The app SHALL provide an Android autofill service for logins, one-time codes, cards and identities in native apps and web content. Field classification MUST use the shared lexicon and pass its conformance vectors, and vetoed or unrecognized fields MUST NOT be filled.

#### Scenario: Shared vectors
- **WHEN** the Kotlin classifier runs all lexicon conformance vectors
- **THEN** every field kind and score equals the expected value

#### Scenario: Search field in a native app
- **WHEN** a focused text field is a search box
- **THEN** the service returns no suggestions

### Requirement: Timely Fill Responses
The service SHALL answer a fill request within 500 ms at p95 with a warm process and 1,200 ms with a cold one, honor cancellation, and find matches through the domain index without decrypting the whole vault. A failure MUST return an empty response, never an exception to the requesting app.

#### Scenario: Request cancelled
- **WHEN** the system cancels a request during lookup
- **THEN** work stops and no late response is delivered

### Requirement: Authentication Before Values
Fill responses SHALL contain no secret values. While the vault is locked, the response MUST offer only unlock. Each dataset MUST require app-controlled authentication or confirmation before it returns values, and values MUST be limited to the fields of that request.

#### Scenario: Locked vault
- **WHEN** a login screen asks for autofill while the vault is locked
- **THEN** one "Unlock" suggestion appears without item names, and matches appear after unlock

#### Scenario: Inspecting the response
- **WHEN** the response sent to the system is inspected in a test
- **THEN** it holds no password, one-time code or card number before the user's choice

### Requirement: Native App Verification
For a native app, a login SHALL be suggested directly only if the item is linked to that package and signing certificate, or if verified Digital Asset Links tie the item's website to them. Otherwise the user MUST search and confirm in a screen showing the package name, and MAY save the link including the certificate.

#### Scenario: Look-alike app
- **WHEN** an app with a copied name but another signing certificate requests a login linked to the original app
- **THEN** no direct suggestion appears and the app is shown as unverified

#### Scenario: Asset links unavailable
- **WHEN** the website's asset links cannot be fetched and no saved link exists
- **THEN** the match is treated as unverified, not as verified

### Requirement: Browser Trust for Web Origins
A web domain reported in a request SHALL be trusted only if the requesting package and its signing certificate are on a bundled browser allowlist. Other apps' claims MUST be ignored and the app treated as a native app. HTTPS downgrade and address-matching rules MUST equal those of the browser extension.

#### Scenario: App claims a bank's web domain
- **WHEN** an app that is not an allowlisted browser reports `bank.example` as its web domain
- **THEN** logins for `bank.example` are not suggested on that basis

#### Scenario: Insecure page in a trusted browser
- **WHEN** an allowlisted browser reports an HTTP page for a login saved with HTTPS
- **THEN** the login is not suggested directly and a warning screen is offered

### Requirement: Suggestions in Keyboard and Dropdown
Suggestions SHALL appear inline in keyboards that support it and otherwise in the system dropdown, showing the item name and username only. At most 5 matches MUST be listed, followed by an entry to search the vault.

#### Scenario: Keyboard without inline support
- **WHEN** the active keyboard does not support inline suggestions
- **THEN** the same matches appear in the dropdown

### Requirement: Save and Update on Android
The service SHALL offer to save new logins and update changed ones after sign-in, including multi-step forms, with the verified app or site shown. It MUST skip unchanged values, vetoed fields and never-save entries, and MUST NOT write anything without confirmation. A generated password that the user takes SHALL be stored at once, because not every form leads to a save prompt; the prompt then adds the username to the same login.

#### Scenario: Sign-up without a save prompt
- **WHEN** the user takes a generated password and the system never offers to save
- **THEN** a login with that password and the app or site is in the vault

#### Scenario: Username and password on separate screens
- **WHEN** an app asks for the username and password on two screens
- **THEN** one save prompt includes both values

### Requirement: Guided Setup
Onboarding SHALL take the user to the system settings for autofill and the credential provider, and to the third-party autofill setting of Chrome-based browsers that have one. It MUST check the actual state after return and MUST NOT show setup as complete when any step is missing.

#### Scenario: Chrome still uses its own service
- **WHEN** system autofill is enabled but Chrome's third-party setting is off
- **THEN** the setup screen shows Chrome as incomplete with a button to open its settings

### Requirement: Credential Provider for Passkeys and Passwords
On Android 14 and later, the app SHALL register as a credential provider that creates and uses passkeys and saves and returns passwords. Entries MUST list matching accounts for the verified caller, and no private key or password may leave the vault before user verification.

#### Scenario: Passkey sign-in in a native app
- **WHEN** a verified app requests a passkey for its relying party and the user picks an account and verifies
- **THEN** a valid assertion is returned that a standard relying-party verifier accepts

#### Scenario: Device below Android 14
- **WHEN** the app runs on Android 13
- **THEN** passkey provider setup is hidden and autofill works

### Requirement: Passkey Caller Origin
For allowlisted browsers the web origin supplied by the system SHALL be used. For other apps the origin MUST be the `android:apk-key-hash` form of the signing certificate, and the relying party MUST be verified through Digital Asset Links. If verification fails or is impossible, the request MUST be refused.

#### Scenario: Unverified app requests a website's passkey
- **WHEN** an app without a valid asset-links relation requests a passkey for `example.com`
- **THEN** the request is refused, and no account name is shown to the requesting app

#### Scenario: Browser supplies the origin
- **WHEN** an allowlisted browser requests an assertion for `https://login.example.com`
- **THEN** the client data uses that origin, and the relying-party identifier is checked against it with the public suffix rules

### Requirement: Single-Tap Biometric Use
Where the system can show biometric verification within its account sheet, the app SHALL use it so that one biometric action completes the request. Elsewhere the app MUST show its own verification screen. User verification MUST be reported only if it took place for that request.

#### Scenario: Supported system version
- **WHEN** the user picks a passkey on a device whose system sheet supports built-in biometrics
- **THEN** one biometric confirmation completes sign-in without opening the app

#### Scenario: Biometric fails in the sheet
- **WHEN** the built-in biometric check fails or is cancelled
- **THEN** no assertion is produced and the user can retry or use the master password in the app

### Requirement: Real-Device Verification
Before release, autofill and passkey sign-in SHALL pass on at least three physical devices from two manufacturers, covering Android 10, 14 and the newest stable version, in Chrome, Firefox and five native apps.

#### Scenario: One browser fails on one device
- **WHEN** passkey sign-in fails in Firefox on one test device
- **THEN** the release is held or the combination is documented as unsupported with the Master's approval
