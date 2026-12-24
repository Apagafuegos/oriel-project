# Design

## Context

Phase 6 delivers two repositories over the same Rust core. Android comes first because the user can test and publish there today; Apple follows on the same contracts. Both platforms put the most valuable feature inside a short-lived process started by the system, so the design starts from those limits.

```text
oriel-mobile-android/                         oriel-apple/
├── app/            Compose UI, DI         ├── PKApp/                  SwiftUI (iOS), setup UI (macOS)
├── core/vault/     UniFFI facade, session ├── PKCredentialProvider/   ASCredentialProviderViewController
├── core/security/  Keystore, PIN, prompt  ├── PKSafariExtension/      handler + unpacked pinned bundle
├── core/sync/      WorkManager, push      ├── Packages/PKShared/      vault facade, Keychain, matching
├── feature/autofill/   service, classify  ├── Packages/PKDesign/      re-export of oriel-design package
├── feature/passkeys/   credential provider├── extension.lock          version + sha256
└── benchmark/                             └── Tests/{Unit,Memory,UI}/
```

## Goals / Non-Goals

**Goals:**
- System sign-in flows that are fast, verified and need one biometric action.
- No vault logic in Kotlin or Swift: storage, crypto, matching, sync state, passkey signing and import stay in `oriel-core`.
- Memory and latency limits tested on physical devices.

**Non-Goals:**
- Shared UI code between platforms.
- Supporting apps that do not cooperate with system autofill.

## Decisions

### 1. Pinned stacks

| Android | Apple |
|---|---|
| Kotlin 2.x, AGP and Compose BOM in `libs.versions.toml` | Swift 6 language mode, strict concurrency |
| `minSdk 29`, `targetSdk 36` | iOS 17, macOS 14 |
| Hilt, Coroutines, `androidx.credentials`, `androidx.autofill`, `androidx.biometric`, WorkManager, CameraX | AuthenticationServices, LocalAuthentication, SafariServices, Security |
| ML Kit barcode (Play flavor), ZXing core (free flavor) | AVFoundation for QR |
| `oriel-core-android` AAR, checksum-verified | `OrielCore.xcframework` through SwiftPM checksum |

Dependency verification metadata is on for Gradle, and lockfiles are committed on both sides.

### 2. Vault facade

Both platforms wrap UniFFI in one small facade; features never touch generated bindings directly.

```kotlin
interface VaultGateway {
    val state: StateFlow<VaultState>                        // SignedOut | Locked | Unlocked
    suspend fun unlockWithBlob(blob: ByteArray): Result<Unit>
    suspend fun matches(target: VerifiedTarget, kinds: Set<ItemKind>): List<ItemSummary>   // hmac_domain_index
    suspend fun <R> withSecret(ref: FieldRef, block: (ByteArray) -> R): R                  // array wiped after block
    suspend fun passkeyGet(req: PasskeyGet, userVerified: Boolean): PasskeyAssertion
    fun lock()
}
```

JVM and Swift strings cannot be wiped. Values cross as byte arrays and become strings only where a platform API demands it (`AutofillValue`, `ASPasswordCredential`, on-screen text). This remains a known exposure.

**Client in the core:** `oriel-client` in `oriel-core` holds sign-in, registration, token renewal, the open vault, item details and sync. It does no input or output itself: it hands out requests and takes answers, and Kotlin and Swift only carry them. Refresh tokens work once, so the new one is stored before anything else uses it.

**Pinned parts:** `scripts/fetch.sh` in `oriel-mobile-android` downloads the releases of `oriel-core` and `oriel-design` and checks their checksums. `server.lock` names the server that the tests run against.

**Releases:** a tag builds the `free` flavor, signed with our own key, and publishes the APK on GitHub. `scripts/smoke.py` uses that shrunk build on API 29 and 36 first, because the other device tests run in a debug build.

**Sync while locked (planned for 2.6):** the locked phone keeps fetched pages, still encrypted, in an inbox file and applies them at unlock. The tokens for this are sealed by a device key that needs no user.

### 3. Android unlock

| Path | Keystore key | Behavior |
|---|---|---|
| Biometric | AES-256-GCM, `setIsStrongBoxBacked` with fallback to TEE, authentication required per use, class 3 only, invalidated by enrollment | Unwraps the session blob through a `CryptoObject` |
| PIN | HMAC key without user authentication, hardware-backed | `Argon2id(PIN, salt)` then keyed HMAC gives the wrapping key; the counter is written before each attempt |
| Master password | none | Full derivation in `oriel-core` |

- API 29 lacks `setUserAuthenticationParameters`; there the older per-use form is used with a class 3 check through `BiometricManager`.
- A PIN shorter than six digits is refused before it counts as an attempt.
- The PIN counter is software state. A rooted attacker able to roll back app storage could reset it. The hardware key still ties guessing to the device, and the PIN setup screen explains that the PIN is a convenience.

### 4. Android privacy details

`FLAG_SECURE` on all vault activities and dialogs; `filterTouchesWhenObscured` and, from API 31, hiding of non-system overlays; `allowBackup=false` plus data-extraction rules; `EXTRA_IS_SENSITIVE` on clips (the raw key string below API 33). Android does not allow clipboard reads from the background, so the app tracks its own last clip through a change listener while its process lives, and a short WorkManager task handles the case where it does not.

### 5. Android autofill

```text
onFillRequest ─► parse AssistStructure ─► classify (lexicon) ─► verify caller ─► index lookup
   locked:   FillResponse.setAuthentication(unlock activity)
   unlocked: Dataset per match with setAuthentication(confirm activity) ─► EXTRA_AUTHENTICATION_RESULT with values
```

- Dataset values are placeholders until authentication, because the response passes through the system process.
- `SaveInfo` uses `FLAG_DELAY_SAVE` for multi-screen forms, with client state carrying only field identifiers.
- Browser allowlist: package plus SHA-256 of the signing certificate, bundled and reviewed like `frames.json`. Chrome and others in compatibility or third-party mode report `webDomain` and `webScheme`; a missing scheme counts as HTTPS only for allowlisted browsers known always to report HTTP.
- Chrome's third-party mode state is read from its published content provider and the settings screen is opened by its preferences intent. The exact authority and intent are confirmed against current Chrome documentation in task 4.6, not assumed here.

**Digital Asset Links** are fetched by the device from `https://<domain>/.well-known/assetlinks.json` without following redirects, cached for 24 hours on success and 1 hour on failure. Autofill accepts `delegate_permission/common.get_login_creds`. The fetch reveals the site to the network, but only for a site whose own app is already open.

### 6. Android credential provider

- `CredentialProviderService` returns entries in the begin phase using summaries only. Locked: one authentication action.
- `CallingAppInfo.getOrigin(allowlistJson)` supplies the web origin for privileged browsers. For other apps the origin is `android:apk-key-hash:` followed by the unpadded base64url SHA-256 of the signing certificate, and asset links are required.
- The provider signs over `clientDataHash` when a privileged browser supplies it; otherwise it builds the client data itself.
- `BiometricPromptData` with a `CryptoObject` is used from API 35, so that the system sheet's biometric unlocks our Keystore key directly. Below that, a transparent activity shows `BiometricPrompt`.

### 7. Apple provider within 40 MB

Budget at steady state: Swift runtime and AuthenticationServices about 15 MB, Rust core and SQLCipher with a reduced page cache about 10 MB, list interface about 8 MB, reserve 7 MB. These are planning figures; task 7.3 replaces them with measurements before more interface is built.

- Unlock by a Keychain item (`biometryCurrentSet`, device-only, shared access group) holding the session blob: no Argon2id in the common path.
- **The two limits in the roadmap conflict if read together:** a 48 MiB derivation cannot fit inside 40 MB. This design resolves it: 40 MB applies to every flow without password derivation, and password derivation in the provider is a separate path with a 96 MB ceiling, allowed only for accounts whose stored derivation profile is at most 48 MiB. The default profile is 64 MiB and derivation settings belong to the account, so for most users the fallback is "unlock in the app".
- The list uses UIKit cells rather than a full SwiftUI tree if measurement shows SwiftUI exceeding its share.
- SQLite in an App Group: WAL mode, short read transactions, and connections closed in `applicationWillResignActive` and on extension suspension, because iOS terminates processes that hold a shared-container file lock while suspended.

### 8. Safari extension

- `extension.lock` holds the `oriel-extension` version and checksum. A build phase downloads, verifies and unpacks it; the unpacked files are never committed.
- `SafariWebExtensionHandler` schema: `status`, `unlock/request`, `lock`. The unlock reply contains the session blob sealed to a key sent by the background page.
- Whether a biometric prompt can be shown from the handler process differs between iOS and macOS. Task 8.2 tests this first. If the prompt cannot be shown on iOS, the extension opens the app through its URL scheme, and the app leaves a one-time sealed blob in the shared container that expires in 30 seconds.
- WebAuthn is not intercepted; the credential provider already serves Safari.

### 9. Distribution

Android: Play App Signing with an upload key held by the user; internal track first; the `free` flavor swaps ML Kit and FCM for ZXing and UnifiedPush. Apple: TestFlight, then App Store and a notarized macOS container.

### 10. Alternatives considered

- **Flutter, React Native, Kotlin Multiplatform UI:** rejected; the critical surfaces are system extensions that need native code and minimal memory.
- **Room, Core Data or SwiftData:** rejected; `oriel-store` already provides encryption, index and conflict rules, and a second schema would drift.
- **Accessibility-service autofill:** rejected; excessive privileges and unreliable origin information.
- **Separate iOS and Safari repositories:** rejected; iOS requires the Safari extension inside the app bundle.

## Risks / Trade-offs

- **Autofill behavior differs by manufacturer and keyboard.** *Mitigation:* device matrix, dropdown fallback, documented exceptions.
- **Browser allowlist goes stale when certificates rotate.** *Mitigation:* reviewed at each release; an unlisted browser degrades to confirmed search instead of a wrong fill.
- **Identity-store entries sit outside our encryption.** *Mitigation:* stated in setup, switchable, erased on sign-out.
- **No macOS build machine or Apple membership today.** *Mitigation:* 6a does not depend on it; section 6 starts only when both exist.
- **Provider memory creeping up with `oriel-core` releases.** *Mitigation:* the memory gate runs on every `OrielCore.xcframework` bump.
- **UnifiedPush adoption is small.** *Mitigation:* periodic sync is the baseline and push only shortens the delay.
