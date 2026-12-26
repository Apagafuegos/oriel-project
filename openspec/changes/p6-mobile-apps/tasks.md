# Tasks

> **Delegation rule:** The Frontend Master (`claudeAgent/claude-opus-5-5`) implements `[MASTER-ONLY]` tasks directly. `[DELEGATE: pi-deepseek]` goes to `pi/fireworks/accounts/fireworks/routers/deepseek-flash-latest`; `[DELEGATE: vibe-deepseek]` goes to `acpRegistry_mistral_vibe/deepseek-v4-1-flash-1017`.
> **Every DeepSeek prompt MUST begin with:** `"Don't overthink too much. Do exactly this bounded task, then stop."`
> Every delegated task is capped at 300 changed lines and 5 files; if it does not fit, the Master splits it before delegating.
> Sections 1 to 5 are `oriel-mobile-android` (Phase 6a) and finish before sections 6 to 9, which are `oriel-apple` (Phase 6b). Kotlin packages are abbreviated: `feature/x/Foo.kt` means the module's source path for that class.

## 1. Android Foundation

- [x] 1.1 [MASTER-ONLY] Create the Gradle project: version catalog, dependency verification, `play` and `free` flavors, modules from design.md, Detekt, ktlint, Android Lint as errors, and CI. Verify: `./gradlew detekt lint assemblePlayDebug assembleFreeDebug`.
  - `app`, `core/vault` and `core/security` exist. The other modules come with their first feature.
- [x] 1.2 [MASTER-ONLY] Implement `VaultGateway` over the pinned `oriel-core-android` AAR with session state, `withSecret` wiping and lock erasure. Verify: `./gradlew :core:vault:connectedDebugAndroidTest`, including the marker-string scan of app storage.
  - The storage scan runs in `AppTest`, against a real server. `matches` and `passkeyGet` come with sections 3 and 4.
- [ ] 1.3 [MASTER-ONLY] Implement the Keystore layer and `BiometricPrompt` unlock with StrongBox fallback, class 3 check, invalidation and the API 29 path. Verify: `./gradlew :core:security:connectedDebugAndroidTest` on API 29 and 36, plus a recorded device check of enrollment change.
  - Built, and tested on emulators as far as they allow. Open: the check of an enrollment change on a real phone.
- [x] 1.4 [MASTER-ONLY] Implement PIN unlock with hardware-bound key and the write-before-attempt counter. Verify: `./gradlew :core:security:connectedDebugAndroidTest --tests '*Pin*'`, including process death between attempts.
- [x] 1.5 [MASTER-ONLY] Implement privacy defaults: `FLAG_SECURE`, overlay protection, backup exclusion, auto-lock and the canonical Compose unlock screen. Verify: `./gradlew :app:connectedPlayDebugAndroidTest --tests '*Privacy*' --tests '*Unlock*'`.
- [ ] 1.6 [MASTER-ONLY] Implement onboarding sign-in (server URL, OPAQUE, second factor, token storage). Verify: `./gradlew :app:connectedPlayDebugAndroidTest --tests '*Onboarding*'` against a local `oriel-server`.
  - Built, with sign-in, registration and stored tokens tested on API 29 and 36. Open: a test of the second factor.
- [ ] 1.7 [MASTER-ONLY] Offer biometric unlock once after the first unlock with the master password ("Turn on" / "Not now"), reusing the setup from the settings. Verify: `./gradlew :app:connectedPlayDebugAndroidTest --tests '*BiometricOffer*'`, including that a declined offer does not return.

## 2. Android Vault Features

- [ ] 2.1 [DELEGATE: pi-deepseek] Build the vault list, search and adaptive two-pane navigation, following 1.5. Files: `feature/vault/{VaultListScreen,VaultListViewModel,VaultNav}.kt` and their tests. Verify: `./gradlew :feature:vault:testDebugUnitTest :feature:vault:connectedDebugAndroidTest`.
  - A first list with search exists in `app`. Open: the two-pane layout and the move to `feature/vault`.
- [ ] 2.2 [DELEGATE: pi-deepseek] Build detail screens for all item types with reveal, copy and code countdown. Files: `feature/vault/detail/{DetailScreen,DetailViewModel,SecretRow,TotpRow}.kt` and one test. Verify: `./gradlew :feature:vault:testDebugUnitTest --tests '*Detail*'`.
  - First detail screens exist in `app`. Open: the move to `feature/vault` and its own tests.
- [ ] 2.3 [DELEGATE: pi-deepseek] Build edit screens for login, card and identity with encrypted drafts. Files: `feature/vault/edit/{EditScreen,EditViewModel,LoginForm,CardIdentityForms}.kt` and one test. Verify: `./gradlew :feature:vault:testDebugUnitTest --tests '*Edit*'`, including unknown-field preservation.
  - A form for every kind of item exists in `app`, with tags and favorites. It keeps unknown values. Open: encrypted drafts and the match rule of a website.
- [ ] 2.4 [DELEGATE: pi-deepseek] Build edit forms for note, SSH key, API key and custom fields, and the generator screen. Files: `feature/vault/edit/{NoteForm,KeyForms,CustomFields}.kt`, `feature/vault/GeneratorScreen.kt` and one test. Verify: `./gradlew :feature:vault:testDebugUnitTest`.
  - The other kinds, custom fields and the generator exist in `app`. Open: the move to `feature/vault`.
- [x] 2.5 [MASTER-ONLY] Implement sensitive clipboard handling with clear tracking and the background-expiry path. Verify: `./gradlew :core:security:connectedDebugAndroidTest --tests '*Clipboard*'`.
- [ ] 2.6 [DELEGATE: pi-deepseek] Implement sync workers and scheduling over `oriel-store`, working while locked. Files: `core/sync/{SyncWorker,SyncScheduler,SyncModule}.kt` and one test. Verify: `./gradlew :core:sync:testDebugUnitTest`.
  - Needs a way in the core to store fetched pages while locked and to apply them at unlock, see design.md.
- [ ] 2.7 [DELEGATE: pi-deepseek] Implement the push receivers: UnifiedPush in both flavors and FCM in `play`, passing on empty wake-ups only. Files: `core/sync/push/{UnifiedPushReceiver,FcmService,PushRegistrar}.kt` and one test. Verify: `./gradlew :core:sync:testPlayDebugUnitTest :core:sync:testFreeDebugUnitTest`.
- [ ] 2.8 [DELEGATE: pi-deepseek] Implement the QR scanner with ML Kit and ZXing analyzers behind one interface, plus image and manual entry. Files: `feature/totp/{ScannerScreen,QrAnalyzer,MlKitAnalyzer,ZxingAnalyzer}.kt` and one test. Verify: `./gradlew :feature:totp:testPlayDebugUnitTest :feature:totp:testFreeDebugUnitTest`.
- [x] 2.9 [DELEGATE: pi-deepseek] Build the import flow with file picker, preview and atomic commit through `oriel-core`. Files: `feature/importer/{ImportScreen,ImportViewModel}.kt` and one test. Verify: `./gradlew :feature:importer:testDebugUnitTest`.
  - In `app`, `ui/ImportScreen.kt`, tested on devices with the real file picker while the vault locks at once.
- [ ] 2.10 [DELEGATE: pi-deepseek] Build the Vault Health screen with opt-in breach checks. Files: `feature/health/{HealthScreen,HealthViewModel}.kt` and one test. Verify: `./gradlew :feature:health:testDebugUnitTest`.
- [ ] 2.11 [DELEGATE: pi-deepseek] Build settings (security, sync, appearance, language, agents list with revoke). Files: `feature/settings/{SettingsScreen,SecuritySettings,SyncSettings,AgentsScreen}.kt` and one test. Verify: `./gradlew :feature:settings:testDebugUnitTest`.
  - Security, clipboard and account settings exist in `app`.

## 3. Caller Verification and Classification

- [ ] 3.1 [MASTER-ONLY] Implement caller verification: signing certificates, saved package links, Digital Asset Links with caching and the browser allowlist. Verify: `./gradlew :core:security:testDebugUnitTest --tests '*Caller*'`, including look-alike, redirect, stale-cache and offline cases.
  - Done in `core/autofill/Caller.kt` and `app/autofill/{Callers,Website,LinkedApps}.kt`. Open: a check with a real browser.
- [ ] 3.2 [DELEGATE: pi-deepseek] Port the lexicon reference classifier to Kotlin over the `oriel-design` package. Files: `feature/autofill/classify/{Normalizer,Scorer,Lexicon}.kt`, `feature/autofill/ConformanceTest.kt`. Verify: `./gradlew :feature:autofill:testDebugUnitTest --tests '*Conformance*'` with every vector equal.
  - Done in `core/autofill`, with every vector equal.
- [ ] 3.3 [DELEGATE: pi-deepseek] Implement `AssistStructure` parsing into classifier input for native and web nodes. Files: `feature/autofill/parse/{StructureParser,ParsedField}.kt` and one test. Verify: `./gradlew :feature:autofill:testDebugUnitTest --tests '*Parser*'`.
  - Done in `core/autofill`, for native and web nodes.

## 4. Android Autofill and Credential Provider

- [ ] 4.1 [MASTER-ONLY] Implement `OrielAutofillService` fill handling: deadlines, cancellation, locked state, placeholder datasets and authenticated value return. Verify: `./gradlew :feature:autofill:connectedDebugAndroidTest --tests '*Fill*'`, asserting that no secret is in the first response.
  - Done in `app/autofill`, tested on API 29 and 36 against another app. Open: the time limits.
- [ ] 4.2 [DELEGATE: pi-deepseek] Implement inline and dropdown presentations with the 5-match limit and search entry. Files: `feature/autofill/ui/{InlinePresentations,DropdownPresentations}.kt` and one test. Verify: `./gradlew :feature:autofill:testDebugUnitTest --tests '*Presentation*'`.
  - Done in `app/autofill/Suggestions.kt`.
- [ ] 4.3 [MASTER-ONLY] Implement save and update handling, including multi-screen flows and never-save entries. Verify: `./gradlew :feature:autofill:connectedDebugAndroidTest --tests '*Save*'`.
  - Done: new and changed logins, several screens, never-save entries, and saving after unlocking. A generated password is stored as soon as it is used.
- [ ] 4.4 [MASTER-ONLY] Implement `OrielCredentialProviderService` for passkeys and passwords with origin rules, asset links and persist-before-return (needs CR-6). Verify: `./gradlew :feature:passkeys:connectedDebugAndroidTest` with an independent relying-party verifier.
  - Done for passkeys in `app/passkeys`, on a core with `client_data_hash` (oriel-core #32). Open: passwords through the credential provider, and an independent verifier.
- [ ] 4.5 [MASTER-ONLY] Implement single-tap biometrics through the system sheet with fallback activity below API 35. Verify: `./gradlew :feature:passkeys:connectedDebugAndroidTest --tests '*Biometric*'` on API 34 and 36.
- [ ] 4.6 [DELEGATE: pi-deepseek] Build guided setup with true state checks for autofill, credential provider and Chrome's third-party mode; the Master confirms Chrome's authority and intent from its documentation in the brief. Files: `feature/setup/{SetupScreen,SetupState,ChromeAutofillState}.kt` and one test. Verify: `./gradlew :feature:setup:testDebugUnitTest`.
  - Done: a card in the vault and the settings check the real state of autofill, passkeys and Chrome.
- [ ] 4.7 [DELEGATE: pi-deepseek] Build a test companion app with login, two-step, card, code, search and passkey screens. Files: `testapp/{MainActivity,LoginScreens,PasskeyScreen}.kt`, `testapp/build.gradle.kts`. Verify: `./gradlew :testapp:assembleDebug`, and tests 4.1 to 4.5 run against it.
  - A small shop with sign-in and sign-up lives in `androidTest`. Open: the other screens.

## 5. Android Release

- [ ] 5.1 [DELEGATE: pi-deepseek] Add macrobenchmarks and a baseline profile for startup, scroll, search and fill latency. Files: `benchmark/{StartupBenchmark,ScrollBenchmark,FillBenchmark,BaselineProfile}.kt`. Verify: `./gradlew :benchmark:connectedBenchmarkAndroidTest` meets the spec limits on the reference device.
- [ ] 5.2 [MASTER-ONLY] Run the physical-device matrix for autofill and passkeys and record it in `docs/device-matrix.md`. Verify: three devices, two manufacturers, Chrome, Firefox and five native apps are recorded with results.
- [ ] 5.3 [MASTER-ONLY] Review exported components, intents, Keystore use and provider code, and compare network traffic with the data-safety form. Verify: no open high or medium findings in `docs/security-review.md`.
- [ ] 5.4 [MASTER-ONLY] Configure signing and publish the first Play internal-track release with credentials supplied by the user. Verify: the build installs from the internal track on a physical device, and the per-ABI download is under 25 MB.

## 6. Apple Foundation

- [ ] 6.1 [MASTER-ONLY] Create the Xcode workspace with three targets, App Group, Keychain group, Swift 6 mode, SwiftLint and macOS CI. Verify: `xcodebuild build -workspace Oriel.xcworkspace -scheme PKApp -destination 'generic/platform=iOS'` and the macOS destination both succeed.
- [ ] 6.2 [MASTER-ONLY] Implement `PKShared`: vault facade over `OrielCore`, App Group store opening with file protection, connection release on suspension, and Keychain-bound unlock. Verify: `xcodebuild test -scheme PKShared`, including two-process access.
- [ ] 6.3 [MASTER-ONLY] Implement onboarding sign-in, the unlock screen, app-switcher cover and auto-lock as the canonical SwiftUI pattern. Verify: `xcodebuild test -scheme PKApp -only-testing:PKAppUITests/UnlockTests`.
- [ ] 6.4 [MASTER-ONLY] Offer Face ID or Touch ID once after the first unlock with the master password ("Turn on" / "Not now"). Verify: `xcodebuild test -scheme PKApp -only-testing:PKAppUITests/BiometricOfferTests`, including that a declined offer does not return.

## 7. Apple App and Credential Provider

- [ ] 7.1 [DELEGATE: pi-deepseek] Build vault list, search and detail views following 6.3. Files: `PKApp/Vault/{VaultListView,VaultListModel,ItemDetailView,SecretRow}.swift`, `Tests/Unit/VaultListTests.swift`. Verify: `xcodebuild test -scheme PKApp -only-testing:PKAppTests/VaultListTests`.
- [ ] 7.2 [DELEGATE: pi-deepseek] Build edit forms and the generator. Files: `PKApp/Edit/{ItemEditView,ItemEditModel,TypeForms,GeneratorView}.swift`, `Tests/Unit/ItemEditTests.swift`. Verify: `xcodebuild test -scheme PKApp -only-testing:PKAppTests/ItemEditTests`.
- [ ] 7.3 [MASTER-ONLY] Build a minimal provider that unlocks by Keychain and lists matches, measure it on a physical device, and record the budget split in `docs/provider-memory.md`. Verify: the footprint is at most 40 MB with 5,000 items before any further provider work.
- [ ] 7.4 [MASTER-ONLY] Implement password and one-time-code provision, search with confirmation and the key-derivation rule for master-password fallback. Verify: `xcodebuild test -scheme PKCredentialProvider`, including the 64 MiB account case.
- [ ] 7.5 [MASTER-ONLY] Implement passkey registration and assertion with persist-before-complete (needs CR-6). Verify: `xcodebuild test -scheme PKCredentialProvider -only-testing:ProviderTests/PasskeyTests` with an independent relying-party verifier.
- [ ] 7.6 [DELEGATE: pi-deepseek] Implement identity-store synchronization with opt-out and removal on sign-out. Files: `Packages/PKShared/Sources/IdentityIndex.swift`, `Packages/PKShared/Tests/IdentityIndexTests.swift`. Verify: `xcodebuild test -scheme PKShared -only-testing:PKSharedTests/IdentityIndexTests`.
- [ ] 7.7 [DELEGATE: pi-deepseek] Build import, health and settings screens with device-local expiring clipboard. Files: `PKApp/{Import/ImportView,Health/HealthView,Settings/SettingsView}.swift`, `Packages/PKShared/Sources/SecureClipboard.swift`, `Tests/Unit/ImportHealthTests.swift`. Verify: `xcodebuild test -scheme PKApp -only-testing:PKAppTests/ImportHealthTests`.
- [ ] 7.8 [DELEGATE: pi-deepseek] Add memory tests for every provider flow with a 5,000-item store. Files: `Tests/Memory/{ProviderMemoryTests,LargeVaultFixture}.swift`. Verify: `xcodebuild test -scheme ProviderMemory` on a physical device fails above 40 MB.

## 8. Safari Container

- [ ] 8.1 [DELEGATE: pi-deepseek] Implement the pinned-bundle build phase and a checksum-mismatch test. Files: `extension.lock`, `scripts/{fetch-extension.sh,test-fetch.sh}`. Verify: `scripts/test-fetch.sh` passes for good, altered and missing bundles.
- [ ] 8.2 [MASTER-ONLY] Test whether biometric prompts work from the extension handler on iOS and macOS, then implement `SafariWebExtensionHandler` with the fixed schema and sealed session reply, or the app hand-off. Verify: `xcodebuild test -scheme PKSafariExtension` and a recorded Touch ID and Face ID unlock in Safari.
- [ ] 8.3 [DELEGATE: pi-deepseek] Build the setup and status screens for iOS and macOS. Files: `PKApp/Setup/{SetupView,SetupModel,MacStatusView}.swift`, `Tests/Unit/SetupTests.swift`. Verify: `xcodebuild test -scheme PKApp -only-testing:PKAppTests/SetupTests`.

## 9. Apple Release

- [ ] 9.1 [MASTER-ONLY] Run the device acceptance pass (two iPhones, macOS Safari, three native apps), the latency check and VoiceOver review, and record them in `docs/device-matrix.md`. Verify: every flow in the spec is recorded as passed, with request-to-list p95 under 1 second.
- [ ] 9.2 [MASTER-ONLY] Review Keychain access, handler, provider and App Group code, and match the privacy declaration to observed traffic. Verify: no open high or medium findings in `docs/security-review.md`.
- [ ] 9.3 [MASTER-ONLY] Publish the first TestFlight build and the notarized macOS container with credentials supplied by the user. Verify: both install on clean devices and pass password and passkey sign-in.
