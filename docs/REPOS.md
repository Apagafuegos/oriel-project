# Multi-Repository Topology & Tech Stacks (`docs/REPOS.md`)

Oriel strictly avoids a monorepo. Every independently releasable product or shared contract library lives in its own Git repository with pinned SemVer releases and reproducible artifacts.

---

## 1. Repository Map (9 Repositories Total)

| # | Repository | Owner | Language / Primary Stack | Published Artifacts / Consumers |
|---|---|---|---|---|
| 0 | `oriel-project` | Shared (Hub) | OpenSpec 1.16+, Markdown | Central specs, architecture, roadmap, cross-repo governance |
| 1 | `oriel-core` | Backend Master | Rust (2024 edition) — internal Cargo workspace (`oriel-crypto`, `oriel-domain`, `oriel-store`, `oriel-client`, `oriel-ipc-proto`, `oriel-wasm`, `oriel-uniffi`) | Crates (git tag / private registry) → `oriel-server`, `oriel-desktop`, `oriel-agent`; `@oriel/core-wasm` npm pkg → `oriel-extension`; `oriel-core-android` AAR → `oriel-mobile-android`; `OrielCore.xcframework` + SwiftPM → `oriel-apple` |
| 2 | `oriel-server` | Backend Master | Rust + `axum` + `tokio` + `sqlx` (SQLite default, PostgreSQL optional) + `rustls` (`aws-lc-rs` PQ TLS) | Static binary (`oriel-server`), distroless Docker image (`<25 MB`), `docker-compose.yml`, OpenAPI 3.1 schema |
| 3 | `oriel-design` | Frontend Master | W3C DTCG JSON + Style Dictionary v4 + Lucide SVGs + JSON Lexicon/i18n | `@oriel/design-tokens` (CSS/TS), `oriel-theme` Rust crate, `oriel-design-android` Gradle pkg, `OrielDesign` SwiftPM pkg, `autofill-lexicon` JSON |
| 4 | `oriel-extension` | Frontend Master | WXT + TypeScript 5 (strict) + SolidJS 1.9+ (UI) + Vanilla TS (content scripts) + Valibot + Floating UI + `@oriel/core-wasm` | Chromium MV3 `.zip` (Chrome Web Store / Edge / Brave), Firefox MV3 `.xpi` (AMO), Safari resource bundle `.zip` (consumed by `oriel-apple`) |
| 5 | `oriel-desktop` | Frontend Master | Rust + GPUI (exact pinned behind `oriel-ui`) + `gpui-component` + Tokio bridge + `oriel-core`/`oriel-store` + `oo7`/Keychain/WinHello + `ssh-agent-lib` | Signed installers (`.deb`/`.rpm`/AppImage/Flatpak, notarized `.dmg`, Windows MSI/MSIX) + bundled `oriel-nm-host` native messaging binary |
| 6 | `oriel-mobile-android` | Frontend Master | Kotlin 2.x + Jetpack Compose (Material 3) + Hilt + `androidx.credentials` + `AutofillService` + `oriel-core-android` AAR | Play Store AAB (internal → production) + optional F-Droid reproducible APK |
| 7 | `oriel-apple` | Frontend Master | Swift 6 + SwiftUI + `ASCredentialProviderViewController` + `SafariWebExtensionHandler` + `OrielCore.xcframework` | iOS App Store IPA (app + AutoFill/Passkey provider + iOS Safari extension) + macOS Safari Web Extension container app |
| 8 | `oriel-agent` | Shared (Backend core, Frontend browser bridge) | Rust + `rmcp` (official MCP SDK: `stdio` + `streamable-http`) + `clap` + `reqwest`/`rustls` + `aho-corasick` + `oriel-ipc-proto` | Static `oriel` CLI binary (includes `oriel mcp` subcommand) + MCP server container/package |

> **Why `oriel-apple` combines iOS and macOS Safari:** Apple requires iOS Safari Web Extensions to ship inside an iOS app bundle and share App Group storage + Keychain access groups with `ASCredentialProviderViewController`. Merging iOS and the macOS Safari container in `oriel-apple` prevents duplicating Swift Keychain/LocalAuthentication/UniFFI glue while keeping Android (`oriel-mobile-android`) and Desktop (`oriel-desktop`) cleanly separated.

---

## 2. Detailed Tech Stack Per Repository

### 2.1 `oriel-core` (Shared Cryptography, Protocol, Domain & Encrypted Store)
- **Language:** Rust (MSRV pinned in `rust-toolchain.toml`, Edition 2024).
- **Cryptography (`oriel-crypto`):**
  - Hybrid PQ Key Encapsulation: `x-wing` (**X25519 + ML-KEM-768** per draft-connolly-cfrg-xwing-kem / FIPS 203).
  - Hybrid PQ Signatures: `ml-dsa` (**ML-DSA-65** FIPS 204) + `ed25519-dalek` dual-signature construction.
  - Password-Authenticated Key Exchange: `opaque-ke` (RFC 9807) wrapped with hybrid **ML-KEM-768** key agreement (`HKDF-SHA-512` combiner) for harvest-now-decrypt-later protection.
  - Password KDF: `argon2` (**Argon2id**, default `m=64 MiB, t=3, p=4`; hard cap `<= 48 MiB` for constrained extension fallback or biometric-wrapped session blob).
  - Symmetric AEAD: `chacha20poly1305` (**XChaCha20-Poly1305**, 192-bit random nonces, AAD binding envelope header + tenant + item UUID + field path).
  - Key Derivation & MAC: `hkdf` + `sha2` (SHA-512), `hmac` (for `hmac_domain_index` and password reuse grouping).
  - Memory Hygiene: `zeroize`, `secrecy`, OS `mlock`/`VirtualLock` key arena (`oriel-core` native builds), opaque `SessionHandle(u32)` across WASM/UniFFI boundaries so raw key bytes never cross FFI/JS.
- **Domain (`oriel-domain`):**
  - Full Bitwarden-parity vault schema (Login, Passkey/FIDO2, API Key, Payment Card, Identity, Secure Note, SSH Key, TOTP/HOTP, Custom Fields, Attachments, Folders, Collections, Tags, Trash, Password History, Send).
  - URI matching engine + bundled Public Suffix List (`psl` crate) + equivalent domains seeded from Apple `password-manager-resources`.
  - WebAuthn authenticator (`ES256`/`EdDSA`, `coset`/`ciborium` CBOR encoding, `UP|UV|BE|BS` synced passkey flags, `signCount = 0`).
  - Password/passphrase generator (CSPRNG + EFF diceware) & `zxcvbn` strength estimator.
  - Importers: Bitwarden JSON (encrypted & unencrypted, including `fido2Credentials` & `sshKey`), Bitwarden CSV, FIDO CXF (v1.1).
  - Agent primitives: opaque `pk_ref` handle model, canonical signed `AgentGrant`, policy evaluator.
- **Local Store & Sync (`oriel-store`, native only — excluded from WASM):**
  - `rusqlite` (`bundled-sqlcipher-vendored-openssl`), SQLCipher key derived via `HKDF(user_key, "oriel-local-db")`.
  - `hmac_domain_index` table so mobile AutoFill extensions query matching items in O(1) without decrypting the full vault.
  - Delta sync state machine & append-only audit log.
- **Bindings:**
  - `oriel-wasm` (`wasm-bindgen`, `opt-level="z"`, `lto`, `wasm-opt -Oz`, SIMD128, target `<900 KB` gzipped).
  - `oriel-uniffi` (`uniffi` proc-macros -> Kotlin AAR + Swift XCFramework).

### 2.2 `oriel-server` (Self-Hosted Zero-Knowledge Core Server)
- **Web & Runtime:** Rust + `axum` 0.8+ + `tokio` + `tower-http` (rate limiting, request ID, strict CORS, body limits, compression).
- **TLS:** `rustls` with `aws-lc-rs` crypto provider negotiating hybrid post-quantum TLS (`X25519MLKEM768` + TLS 1.3).
- **Database:** `sqlx` supporting **SQLite (WAL mode, embedded zero-config default)** AND **PostgreSQL 16+** (selectable via `ORIEL_DATABASE_URL`), compile-time checked migrations.
- **Real-Time Sync & Push:** Axum WebSockets (`/api/v1/sync/ws`) sending lightweight opaque revision notifications + optional UnifiedPush / FCM wake-up triggers (zero plaintext in push payloads).
- **Blob Storage:** Pluggable `BlobStore` trait — local filesystem (default) or S3-compatible (`object_store` / `aws-sdk-s3`) storing client-encrypted attachment chunks.
- **Privacy Proxies:** Built-in opt-in `/api/v1/icons/{domain}` (SSRF-hardened, LRU disk cache) and `/api/v1/breach/range/{prefix5}` (HIBP k-anonymity proxy).
- **Observability & Ops:** `tracing` structured JSON logs (strictly scrubbing auth headers/tokens), Prometheus `/metrics`, `/healthz` + `/readyz`, single static binary + scratch/distroless Docker image (`<25 MB`).

### 2.3 `oriel-design` (Cross-Platform Design Tokens, Icons & Autofill Lexicon)
- **Tokens:** W3C DTCG JSON (`tokens/*.json`) → **Style Dictionary v4** → CSS custom properties, TypeScript constants, Rust `oriel_theme.rs`, Kotlin `OrielTokens.kt`, Swift `OrielTokens.swift`.
- **Brand Palette:** One hue, slate blue. Anchor and light primary action `#1e4258`, dark primary action `#a9d0e3` with `#0d2230` text, slate neutral surfaces (`#f4f7f9`/`#16232c`). See `DESIGN.md` in `oriel-design`.
- **Typography:** Albert Sans (extension/desktop), Roboto Flex / SF Pro (mobile), **JetBrains Mono** everywhere for secrets (`0/O`, `1/l/I` clarity).
- **Icons:** Lucide SVG master set → SVG sprite (extension), embedded SVGs (GPUI), Android VectorDrawables, SF Symbols mapping (Apple).
- **Autofill Lexicon:** Multilingual field classification keywords (`en, es, de, fr, pt, it, nl, pl, ru, ja, zh, ko, tr`) + payment/SSO frame allowlists + `quirks.json` shared by `oriel-extension` and `oriel-mobile-android`.

### 2.4 `oriel-extension` (Chromium, Firefox & Safari MV3)
- **Framework & Language:** WXT + TypeScript 5.x (ultra-strict) + Valibot runtime boundary validation.
- **UI:** SolidJS 1.9+ (`@tanstack/solid-virtual`) for popup, sidepanel, options, inline-menu iframe (`<25 KB` gz), and save-notification bar.
- **Content Scripts:** **Vanilla TypeScript (zero UI framework)**, `<30 KB` gz main script, `<3 KB` gz MAIN-world WebAuthn shim.
- **Overlay & Positioning:** Closed Shadow DOM host (`popover="manual"` top layer) + extension-origin `<iframe>` + `@floating-ui/dom` (`transform: translate3d`) + IntersectionObserver v2 / clickjacking guards.
- **Testing & Quality Gate:** Biome + ESLint (`no-unsanitized`, banned `innerHTML`/`eval`), Vitest Browser Mode (Playwright provider) for real-layout classifier matrix, Playwright (Chrome for Testing / bundled Chromium) + Puppeteer BiDi (Firefox) over 150+ HTML/SPA/framework fixtures.

### 2.5 `oriel-desktop` (Native Rust + GPUI)
- **UI:** `gpui` (exact version pinned + `Cargo.lock`) + `gpui-component` wrapped behind internal `oriel-ui` crate so GPUI upstream churn is isolated to one crate.
- **Runtime:** Dedicated multi-thread Tokio runtime bridged cleanly to GPUI's foreground/background executors.
- **Local Data & Search:** `oriel-core` + `oriel-store` (SQLCipher) + `nucleo` fuzzy matcher over in-memory decrypted summaries.
- **OS Integrations:**
  - Keyring/Biometrics: Linux `oo7` (Secret Service) + `polkit` (`com.oriel.desktop.unlock`); macOS `security-framework` + `objc2-local-authentication` (Touch ID); Windows `windows` crate `KeyCredentialManager` (Windows Hello).
  - Global Hotkey: `global-hotkey` (X11/macOS/Windows) + `ashpd` XDG GlobalShortcuts portal (Wayland).
  - Clipboard: `arboard` + OS concealed/sensitive hints + content-verified auto-clear.
  - Native Messaging: bundled `oriel-nm-host` stdio shim talking over `0600` Unix socket / DACL named pipe using Noise-XX hybrid (`X25519 + ML-KEM-768`) channel.
  - SSH Agent: `ssh-agent-lib` + `ssh-key` with per-use approval prompt (process + host inspection).

### 2.6 `oriel-mobile-android` & `oriel-apple` (Native Mobile + Safari Container)
- **Android (`oriel-mobile-android`, primary mobile target):** `minSdk 29`, `targetSdk 36`, Kotlin 2.x, Jetpack Compose + Material 3, Hilt, Coroutines/Flow, `oriel-core-android` AAR (Rust UniFFI + `oriel-store` SQLCipher — zero Room DB), StrongBox/TEE Keystore + `BiometricPrompt`, `AutofillService`, `CredentialProviderService` (API 34+ Passkeys & Passwords), WorkManager + UnifiedPush/FCM, CameraX + ML Kit (Play) / ZXing (F-Droid).
- **Apple (`oriel-apple`):** Swift 6, SwiftUI (iOS 17+ / macOS 14+), `OrielCore.xcframework` (UniFFI + `oriel-store` SQLCipher), `ASCredentialProviderViewController` (`<= 40 MB` memory budget, `hmac_domain_index` O(1) queries, KDF cap `<= 48 MiB`), `ASCredentialIdentityStore`, multiplatform Safari Web Extension container pulling pinned `oriel-extension` Safari zip.

### 2.7 `oriel-agent` (Zero-Exposure Blind Secret CLI & MCP Server)
- **Language & SDK:** Rust + `rmcp` (official MCP SDK: `stdio` + `streamable-http`), `clap` CLI, `tokio`, `reqwest`/`rustls`, `aho-corasick`, `oriel-core` (`oriel-domain` + `oriel-ipc-proto`).
- **Core Mechanisms:** Opaque secret handles (`pk_ref:<ulid>`), blind secret generator, domain-bound Blind HTTP Proxy (strict eTLD+1/host allowlist + redirect re-check + SSRF IP blocklist + streaming multi-encoding redactor), allowlisted Blind Subprocess Runner (`oriel run`), Blind Browser Fill client (via `oriel-desktop` IPC → `oriel-nm-host` → `oriel-extension`), signed capability grants, desktop HITL approval, immutable audit log.

---

## 3. Cross-Repo Contract Synchronization

Without a monorepo, contract drift is prevented via **three strict rules**:
1. **Single Source of Truth per Contract:**
   - Crypto, wire formats, vault schemas, URI matching, and IPC message enums live in `oriel-core` (`oriel-domain` / `oriel-ipc-proto`), versioned with SemVer + explicit `schema_version` / `v` discriminators.
   - HTTP/WebSocket API contract is exported as an OpenAPI 3.1 spec from `oriel-server` CI releases.
   - Design tokens, icons, and autofill lexicon live in `oriel-design`, versioned with SemVer and verified via CI drift checks.
2. **Exact Artifact Pinning:** Downstream repos pin exact versions + SHA-256 checksums (`Cargo.lock`, `pnpm-lock.yaml`, `libs.versions.toml`, `Package.resolved`, `extension.lock`).
3. **Backward-Compatible Evolution:** Additive fields only within a major version; every IPC/message envelope carries `v: u16`; vault ciphertext headers carry explicit `cipher_suite_id` + `kdf_id` so future PQ algorithms upgrade seamlessly without breaking existing vaults.
