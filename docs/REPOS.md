# Multi-Repository Topology & Tech Stacks (`docs/REPOS.md`)

Password Keeper (`pk`) strictly avoids a monorepo. Every independently releasable product or shared contract library lives in its own Git repository with pinned SemVer releases and reproducible artifacts.

---

## 1. Repository Map (9 Repositories Total)

| # | Repository | Owner | Language / Primary Stack | Published Artifacts / Consumers |
|---|---|---|---|---|
| 0 | `password-keeper-project` | Shared (Hub) | OpenSpec 1.16+, Markdown | Central specs, architecture, roadmap, cross-repo governance |
| 1 | `pk-core` | Backend Master | Rust (2024 edition) — internal Cargo workspace (`pk-crypto`, `pk-domain`, `pk-store`, `pk-ipc-proto`, `pk-wasm`, `pk-uniffi`) | Crates (git tag / private registry) → `pk-server`, `pk-desktop`, `pk-agent`; `@pk/core-wasm` npm pkg → `pk-extension`; `pk-core-android` AAR → `pk-mobile-android`; `PkCore.xcframework` + SwiftPM → `pk-apple` |
| 2 | `pk-server` | Backend Master | Rust + `axum` + `tokio` + `sqlx` (SQLite default, PostgreSQL optional) + `rustls` (`aws-lc-rs` PQ TLS) | Static binary (`pk-server`), distroless Docker image (`<25 MB`), `docker-compose.yml`, OpenAPI 3.1 schema |
| 3 | `pk-design` | Frontend Master | W3C DTCG JSON + Style Dictionary v4 + Lucide SVGs + JSON Lexicon/i18n | `@pk/design-tokens` (CSS/TS), `pk-theme` Rust crate, `pk-design-android` Gradle pkg, `PkDesign` SwiftPM pkg, `autofill-lexicon` JSON |
| 4 | `pk-extension` | Frontend Master | WXT + TypeScript 5 (strict) + SolidJS 1.9+ (UI) + Vanilla TS (content scripts) + Valibot + Floating UI + `@pk/core-wasm` | Chromium MV3 `.zip` (Chrome Web Store / Edge / Brave), Firefox MV3 `.xpi` (AMO), Safari resource bundle `.zip` (consumed by `pk-apple`) |
| 5 | `pk-desktop` | Frontend Master | Rust + GPUI (exact pinned behind `pk-ui`) + `gpui-component` + Tokio bridge + `pk-core`/`pk-store` + `oo7`/Keychain/WinHello + `ssh-agent-lib` | Signed installers (`.deb`/`.rpm`/AppImage/Flatpak, notarized `.dmg`, Windows MSI/MSIX) + bundled `pk-nm-host` native messaging binary |
| 6 | `pk-mobile-android` | Frontend Master | Kotlin 2.x + Jetpack Compose (Material 3) + Hilt + `androidx.credentials` + `AutofillService` + `pk-core-android` AAR | Play Store AAB (internal → production) + optional F-Droid reproducible APK |
| 7 | `pk-apple` | Frontend Master | Swift 6 + SwiftUI + `ASCredentialProviderViewController` + `SafariWebExtensionHandler` + `PkCore.xcframework` | iOS App Store IPA (app + AutoFill/Passkey provider + iOS Safari extension) + macOS Safari Web Extension container app |
| 8 | `pk-agent` | Shared (Backend core, Frontend browser bridge) | Rust + `rmcp` (official MCP SDK: `stdio` + `streamable-http`) + `clap` + `reqwest`/`rustls` + `aho-corasick` + `pk-ipc-proto` | Static `pk` CLI binary (includes `pk mcp` subcommand) + MCP server container/package |

> **Why `pk-apple` combines iOS and macOS Safari:** Apple requires iOS Safari Web Extensions to ship inside an iOS app bundle and share App Group storage + Keychain access groups with `ASCredentialProviderViewController`. Merging iOS and the macOS Safari container in `pk-apple` prevents duplicating Swift Keychain/LocalAuthentication/UniFFI glue while keeping Android (`pk-mobile-android`) and Desktop (`pk-desktop`) cleanly separated.

---

## 2. Detailed Tech Stack Per Repository

### 2.1 `pk-core` (Shared Cryptography, Protocol, Domain & Encrypted Store)
- **Language:** Rust (MSRV pinned in `rust-toolchain.toml`, Edition 2024).
- **Cryptography (`pk-crypto`):**
  - Hybrid PQ Key Encapsulation: `x-wing` (**X25519 + ML-KEM-768** per draft-connolly-cfrg-xwing-kem / FIPS 203).
  - Hybrid PQ Signatures: `ml-dsa` (**ML-DSA-65** FIPS 204) + `ed25519-dalek` dual-signature construction.
  - Password-Authenticated Key Exchange: `opaque-ke` (RFC 9807) wrapped with hybrid **ML-KEM-768** key agreement (`HKDF-SHA-512` combiner) for harvest-now-decrypt-later protection.
  - Password KDF: `argon2` (**Argon2id**, default `m=64 MiB, t=3, p=4`; hard cap `<= 48 MiB` for constrained extension fallback or biometric-wrapped session blob).
  - Symmetric AEAD: `chacha20poly1305` (**XChaCha20-Poly1305**, 192-bit random nonces, AAD binding envelope header + tenant + item UUID + field path).
  - Key Derivation & MAC: `hkdf` + `sha2` (SHA-512), `hmac` (for `hmac_domain_index` and password reuse grouping).
  - Memory Hygiene: `zeroize`, `secrecy`, OS `mlock`/`VirtualLock` key arena (`pk-core` native builds), opaque `SessionHandle(u32)` across WASM/UniFFI boundaries so raw key bytes never cross FFI/JS.
- **Domain (`pk-domain`):**
  - Full Bitwarden-parity vault schema (Login, Passkey/FIDO2, API Key, Payment Card, Identity, Secure Note, SSH Key, TOTP/HOTP, Custom Fields, Attachments, Folders, Collections, Tags, Trash, Password History, Send).
  - URI matching engine + bundled Public Suffix List (`psl` crate) + equivalent domains seeded from Apple `password-manager-resources`.
  - WebAuthn authenticator (`ES256`/`EdDSA`, `coset`/`ciborium` CBOR encoding, `UP|UV|BE|BS` synced passkey flags, `signCount = 0`).
  - Password/passphrase generator (CSPRNG + EFF diceware) & `zxcvbn` strength estimator.
  - Importers: Bitwarden JSON (encrypted & unencrypted, including `fido2Credentials` & `sshKey`), Bitwarden CSV, FIDO CXF (v1.1).
  - Agent primitives: opaque `pk_ref` handle model, canonical signed `AgentGrant`, policy evaluator.
- **Local Store & Sync (`pk-store`, native only — excluded from WASM):**
  - `rusqlite` (`bundled-sqlcipher-vendored-openssl`), SQLCipher key derived via `HKDF(user_key, "pk-local-db")`.
  - `hmac_domain_index` table so mobile AutoFill extensions query matching items in O(1) without decrypting the full vault.
  - Delta sync state machine & append-only audit log.
- **Bindings:**
  - `pk-wasm` (`wasm-bindgen`, `opt-level="z"`, `lto`, `wasm-opt -Oz`, SIMD128, target `<900 KB` gzipped).
  - `pk-uniffi` (`uniffi` proc-macros -> Kotlin AAR + Swift XCFramework).

### 2.2 `pk-server` (Self-Hosted Zero-Knowledge Core Server)
- **Web & Runtime:** Rust + `axum` 0.8+ + `tokio` + `tower-http` (rate limiting, request ID, strict CORS, body limits, compression).
- **TLS:** `rustls` with `aws-lc-rs` crypto provider negotiating hybrid post-quantum TLS (`X25519MLKEM768` + TLS 1.3).
- **Database:** `sqlx` supporting **SQLite (WAL mode, embedded zero-config default)** AND **PostgreSQL 16+** (selectable via `PK_DATABASE_URL`), compile-time checked migrations.
- **Real-Time Sync & Push:** Axum WebSockets (`/api/v1/sync/ws`) sending lightweight opaque revision notifications + optional UnifiedPush / FCM wake-up triggers (zero plaintext in push payloads).
- **Blob Storage:** Pluggable `BlobStore` trait — local filesystem (default) or S3-compatible (`object_store` / `aws-sdk-s3`) storing client-encrypted attachment chunks.
- **Privacy Proxies:** Built-in opt-in `/api/v1/icons/{domain}` (SSRF-hardened, LRU disk cache) and `/api/v1/breach/range/{prefix5}` (HIBP k-anonymity proxy).
- **Observability & Ops:** `tracing` structured JSON logs (strictly scrubbing auth headers/tokens), Prometheus `/metrics`, `/healthz` + `/readyz`, single static binary + scratch/distroless Docker image (`<25 MB`).

### 2.3 `pk-design` (Cross-Platform Design Tokens, Icons & Autofill Lexicon)
- **Tokens:** W3C DTCG JSON (`tokens/*.json`) → **Style Dictionary v4** → CSS custom properties, TypeScript constants, Rust `pk_theme.rs`, Kotlin `PkTokens.kt`, Swift `PkTokens.swift`.
- **Brand Palette:** Anchor `#16a34a` (brand logo/icons/focus glow), WCAG AA light primary action `#15803d` (5.02:1 with white text), dark primary action `#22c55e` (6.54:1 with `#052e16` text), Zinc neutral surfaces (`#ffffff`/`#09090b`).
- **Typography:** Inter (extension/desktop), Roboto Flex / SF Pro (mobile), **JetBrains Mono** everywhere for secrets (`0/O`, `1/l/I` clarity).
- **Icons:** Lucide SVG master set → SVG sprite (extension), embedded SVGs (GPUI), Android VectorDrawables, SF Symbols mapping (Apple).
- **Autofill Lexicon:** Multilingual field classification keywords (`en, es, de, fr, pt, it, nl, pl, ru, ja, zh, ko, tr`) + payment/SSO frame allowlists + `quirks.json` shared by `pk-extension` and `pk-mobile-android`.

### 2.4 `pk-extension` (Chromium, Firefox & Safari MV3)
- **Framework & Language:** WXT + TypeScript 5.x (ultra-strict) + Valibot runtime boundary validation.
- **UI:** SolidJS 1.9+ (`@tanstack/solid-virtual`) for popup, sidepanel, options, inline-menu iframe (`<25 KB` gz), and save-notification bar.
- **Content Scripts:** **Vanilla TypeScript (zero UI framework)**, `<30 KB` gz main script, `<3 KB` gz MAIN-world WebAuthn shim.
- **Overlay & Positioning:** Closed Shadow DOM host (`popover="manual"` top layer) + extension-origin `<iframe>` + `@floating-ui/dom` (`transform: translate3d`) + IntersectionObserver v2 / clickjacking guards.
- **Testing & Quality Gate:** Biome + ESLint (`no-unsanitized`, banned `innerHTML`/`eval`), Vitest Browser Mode (Playwright provider) for real-layout classifier matrix, Playwright (Chrome for Testing / bundled Chromium) + Puppeteer BiDi (Firefox) over 150+ HTML/SPA/framework fixtures.

### 2.5 `pk-desktop` (Native Rust + GPUI)
- **UI:** `gpui` (exact version pinned + `Cargo.lock`) + `gpui-component` wrapped behind internal `pk-ui` crate so GPUI upstream churn is isolated to one crate.
- **Runtime:** Dedicated multi-thread Tokio runtime bridged cleanly to GPUI's foreground/background executors.
- **Local Data & Search:** `pk-core` + `pk-store` (SQLCipher) + `nucleo` fuzzy matcher over in-memory decrypted summaries.
- **OS Integrations:**
  - Keyring/Biometrics: Linux `oo7` (Secret Service) + `polkit` (`com.pk.desktop.unlock`); macOS `security-framework` + `objc2-local-authentication` (Touch ID); Windows `windows` crate `KeyCredentialManager` (Windows Hello).
  - Global Hotkey: `global-hotkey` (X11/macOS/Windows) + `ashpd` XDG GlobalShortcuts portal (Wayland).
  - Clipboard: `arboard` + OS concealed/sensitive hints + content-verified auto-clear.
  - Native Messaging: bundled `pk-nm-host` stdio shim talking over `0600` Unix socket / DACL named pipe using Noise-XX hybrid (`X25519 + ML-KEM-768`) channel.
  - SSH Agent: `ssh-agent-lib` + `ssh-key` with per-use approval prompt (process + host inspection).

### 2.6 `pk-mobile-android` & `pk-apple` (Native Mobile + Safari Container)
- **Android (`pk-mobile-android`, primary mobile target):** `minSdk 29`, `targetSdk 36`, Kotlin 2.x, Jetpack Compose + Material 3, Hilt, Coroutines/Flow, `pk-core-android` AAR (Rust UniFFI + `pk-store` SQLCipher — zero Room DB), StrongBox/TEE Keystore + `BiometricPrompt`, `AutofillService`, `CredentialProviderService` (API 34+ Passkeys & Passwords), WorkManager + UnifiedPush/FCM, CameraX + ML Kit (Play) / ZXing (F-Droid).
- **Apple (`pk-apple`):** Swift 6, SwiftUI (iOS 17+ / macOS 14+), `PkCore.xcframework` (UniFFI + `pk-store` SQLCipher), `ASCredentialProviderViewController` (`<= 40 MB` memory budget, `hmac_domain_index` O(1) queries, KDF cap `<= 48 MiB`), `ASCredentialIdentityStore`, multiplatform Safari Web Extension container pulling pinned `pk-extension` Safari zip.

### 2.7 `pk-agent` (Zero-Exposure Blind Secret CLI & MCP Server)
- **Language & SDK:** Rust + `rmcp` (official MCP SDK: `stdio` + `streamable-http`), `clap` CLI, `tokio`, `reqwest`/`rustls`, `aho-corasick`, `pk-core` (`pk-domain` + `pk-ipc-proto`).
- **Core Mechanisms:** Opaque secret handles (`pk_ref:<ulid>`), blind secret generator, domain-bound Blind HTTP Proxy (strict eTLD+1/host allowlist + redirect re-check + SSRF IP blocklist + streaming multi-encoding redactor), allowlisted Blind Subprocess Runner (`pk run`), Blind Browser Fill client (via `pk-desktop` IPC → `pk-nm-host` → `pk-extension`), signed capability grants, desktop HITL approval, immutable audit log.

---

## 3. Cross-Repo Contract Synchronization

Without a monorepo, contract drift is prevented via **three strict rules**:
1. **Single Source of Truth per Contract:**
   - Crypto, wire formats, vault schemas, URI matching, and IPC message enums live in `pk-core` (`pk-domain` / `pk-ipc-proto`), versioned with SemVer + explicit `schema_version` / `v` discriminators.
   - HTTP/WebSocket API contract is exported as an OpenAPI 3.1 spec from `pk-server` CI releases.
   - Design tokens, icons, and autofill lexicon live in `pk-design`, versioned with SemVer and verified via CI drift checks.
2. **Exact Artifact Pinning:** Downstream repos pin exact versions + SHA-256 checksums (`Cargo.lock`, `pnpm-lock.yaml`, `libs.versions.toml`, `Package.resolved`, `extension.lock`).
3. **Backward-Compatible Evolution:** Additive fields only within a major version; every IPC/message envelope carries `v: u16`; vault ciphertext headers carry explicit `cipher_suite_id` + `kdf_id` so future PQ algorithms upgrade seamlessly without breaking existing vaults.
