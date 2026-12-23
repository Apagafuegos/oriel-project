# Proposal

## Why

Sign-in on phones runs through operating-system autofill and passkey providers, so a password manager without native providers is unusable there. Android and iOS both constrain those providers tightly (short deadlines, strict origin rules, small memory limits), which is why Oriel (`oriel`) needs native apps over the shared `oriel-core` store rather than a cross-platform wrapper.

**Target repositories:** `oriel-mobile-android` (primary, built and released first) and `oriel-apple` (independent repositories, no monorepo). **Owner:** Frontend Master (`claudeAgent/claude-opus-5-5`). **Priority phase:** 6, as 6a (Android) then 6b (Apple).

## What Changes

- **Phase 6a, `oriel-mobile-android`:** Kotlin and Jetpack Compose app over the `oriel-core-android` library with its encrypted store (no Room database).
  - Vault for all item types, biometric and PIN unlock backed by hardware keys, background sync with push wake-ups, TOTP with QR scanning, Vault Health and Bitwarden import.
  - Autofill service for apps and browsers with inline suggestions and save prompts, using the shared autofill lexicon.
  - Credential provider for passkeys and passwords on Android 14 and later.
  - Release through the Play Console internal track, with a build variant free of proprietary dependencies.
- **Phase 6b, `oriel-apple`:** Swift and SwiftUI app for iOS, a credential provider extension for iOS and macOS, and the Safari Web Extension container for both.
  - Provider extension within a 40 MB steady memory budget, using indexed lookups rather than loading the vault.
  - Safari extension built from the pinned `oriel-extension` release bundle with a native unlock handler.

**Out of scope / deferred:**
- Android versions below 10 and iOS below 17; Wear OS, watchOS, tvOS and car surfaces; home-screen widgets.
- A full macOS vault application. macOS users get `oriel-desktop`; `oriel-apple` ships only the container, credential provider and Safari extension there.
- Organization administration, Emergency Access setup, agent approval on mobile beyond viewing and revoking agents, and FIDO CXF transfer (v1.1).
- Android accessibility-service autofill, which has broad access and poor origin information.

## Capabilities

### New Capabilities
- `android-vault-foundation`: Android vault app covering storage, unlock, privacy, sync, TOTP, health, import and distribution.
- `android-autofill-and-passkeys`: Android autofill service and credential provider with app and web origin verification.
- `apple-ios-and-safari-provider`: iOS app, iOS and macOS credential provider with a strict memory budget, and the Safari Web Extension container.

### Modified Capabilities

## Impact

- New repositories `oriel-mobile-android` (Play AAB, optional F-Droid APK) and `oriel-apple` (App Store IPA, macOS container app).
- Depends on pinned `oriel-core-android` and `OrielCore.xcframework` (`p1`), `oriel-server` sync, push, icon and breach APIs (`p2`), `oriel-design` packages including the autofill lexicon (`p3`), and the Safari bundle from `oriel-extension` (`p4`).
- Needs from `oriel-core`: per-operation `user_verified` input for passkeys (request CR-6 in `p4-browser-extension` design.md section 12) and read access to the store from a second process.
- Needs from the user: a Play Console account for 6a, and an Apple Developer Program membership plus a macOS build machine for 6b.
