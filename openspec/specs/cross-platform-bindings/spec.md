# cross-platform-bindings Specification

## Purpose
Define the `@oriel/core-wasm` WebAssembly binding and `oriel-uniffi` Kotlin/Swift bindings enforcing opaque key handles, bounded WASM bundle size, and consistent cross-platform behavior.

## Requirements

### Requirement: Opaque-Handle Key Isolation Across FFI and WASM
Both `oriel-wasm` and `oriel-uniffi` SHALL keep `UserKey` and all derived vault keys strictly inside Rust/WASM linear memory referenced only by an opaque `SessionHandle(u32)`. Raw key bytes MUST NEVER cross FFI/WASM boundaries except via `export_session_blob` / `unlock_with_session_blob` (platform keystore/WebCrypto wrapped) or `seal_session_blob` / `open_sealed_session_blob` (caller-wrapped for IPC/Safari).

#### Scenario: Background extension decrypts summaries and single fields on demand
- **WHEN** the browser extension calls `unlock_with_password(...)` and receives `SessionHandle(1)`, then calls `decrypt_item_summaries(1, ciphertexts)` followed by `decrypt_item_field(1, item_id, "password")`
- **THEN** summaries contain zero secret fields, only the single requested field is returned at fill time, and calling `lock(1)` immediately invalidates `SessionHandle(1)`

### Requirement: WASM Bundle Size and Async Non-Blocking Contract
`oriel-wasm` SHALL compile to `wasm32-unknown-unknown` (excluding `oriel-store` and native OS crates) with `opt-level = "z"`, LTO, `wasm-opt -Oz`, and SIMD128 enabled, keeping the gzipped `.wasm` artifact `<= 900 KB`.

#### Scenario: WASM release artifact stays within size budget
- **WHEN** CI builds `@oriel/core-wasm` in release profile
- **THEN** the gzipped `.wasm` binary size is `<= 900 KB` and contains zero native SQLite or OS keyring symbols

### Requirement: WASM Async Vault Operations
`oriel-wasm` SHALL expose async Promise-returning functions for expensive operations (`unlock_with_password`, `opaque_register_start/finish`, `opaque_login_start/finish`, bulk `decrypt_item_summaries`, and Bitwarden JSON/CSV import) so browser service workers yield cleanly without blocking or OOM.

#### Scenario: Service worker OPAQUE login and bulk decrypt complete without OOM
- **WHEN** `opaque_login_start/finish` and bulk vault summary decryption run inside a headless Chromium MV3 service worker via `@oriel/core-wasm`
- **THEN** the async unlock promise resolves cleanly with an opaque `SessionHandle` and zero raw key export

### Requirement: WASM Synchronous Crypto, Domain, and Noise Bridge API
`oriel-wasm` SHALL expose synchronous `Uint8Array` functions for `encrypt_item`, `decrypt_item_field`, `match_uris`, `registrable_domain`, `totp_now`, `generate_*`, `strength`, `hmac_domain_index`, `webauthn_*`, `verify_agent_grant`, and end-to-end Noise-XX bridge operations (`bridge_identity_create`, `bridge_handshake_step`, `bridge_seal`, `bridge_open`, `bridge_fingerprint`).

#### Scenario: Extension saves an item and verifies an agent grant inside WASM
- **WHEN** the browser extension calls `encrypt_item`, `verify_agent_grant`, and `bridge_open` through `@oriel/core-wasm`
- **THEN** every operation completes synchronously inside WASM linear memory using the opaque `SessionHandle`

### Requirement: UniFFI Mobile Bindings Including Embedded `oriel-store`
`oriel-uniffi` SHALL generate idiomatic Kotlin (packaged as a versioned Android AAR `oriel-core-android` with `arm64-v8a` and `x86_64` `.so` libraries) and Swift (packaged as `OrielCore.xcframework` + `Package.swift` for `aarch64-apple-ios`, `aarch64-apple-ios-sim`, and `aarch64-apple-darwin`), exposing async `oriel-store` CRUD, sync, and `hmac_domain_index` query APIs so mobile apps never touch SQLite directly.

#### Scenario: Cross-platform vector parity across native, WASM, Kotlin, and Swift
- **WHEN** the canonical test vector suite (X-Wing, OPAQUE+ML-KEM, Argon2id, XChaCha20-Poly1305, URI/PSL matching, TOTP, WebAuthn, Bitwarden import) is executed through native Rust, `@oriel/core-wasm`, Kotlin UniFFI, and Swift UniFFI
- **THEN** all four targets produce byte-for-byte identical outputs
