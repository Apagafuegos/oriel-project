# Design

## Context

`pk-core` is the Priority-1 independent Rust repository (`edition = "2024"`, MSRV pinned via `rust-toolchain.toml`) that underpins every Password Keeper (`pk`) client and server. It is organized as an internal Cargo workspace strictly for library crates + FFI targets (never mixing server/UI apps into a monorepo):

```text
pk-core/
├── Cargo.toml                  # workspace root
├── rust-toolchain.toml         # pinned Rust version + wasm32/android/ios targets
├── crates/
│   ├── pk-crypto/              # pure-Rust PQ-hybrid crypto (no_std-friendly core)
│   ├── pk-domain/              # vault models, URI/PSL, WebAuthn, TOTP, generator, importer, grants
│   ├── pk-store/               # native-only rusqlite + SQLCipher + sync engine + audit log
│   ├── pk-ipc-proto/           # Noise-XX hybrid + postcard IPC envelopes
│   ├── pk-wasm/                # wasm-bindgen wrapper -> @pk/core-wasm (excludes pk-store)
│   └── pk-uniffi/              # UniFFI proc-macro wrapper -> Android AAR & Apple XCFramework
└── test-vectors/               # canonical JSON/CBOR KATs verified across all targets
```

## Goals / Non-Goals

**Goals:**
- Single audited source of truth for PQ cryptography, vault schemas, URI/PSL matching, WebAuthn authenticator logic, Bitwarden import, and local SQLCipher storage.
- True post-quantum defense-in-depth (hybrid classical + NIST FIPS 203/204 everywhere).
- Zero raw key material crossing JS/Kotlin/Swift boundaries.
- Sub-900 KB gzipped WASM binary and `<40 MB` memory footprint for mobile AutoFill queries.

**Non-Goals:**
- Wire-level compatibility with official Bitwarden clients/servers (Bitwarden *feature* and *import* parity is required, not legacy Bitwarden crypto/API compatibility).
- Shipping HTTP/WebSocket transport clients inside `pk-wasm` (the extension background uses `fetch`/WebSocket directly and passes ciphertext blobs to `pk-wasm`).

## Decisions

### 1. Post-Quantum Cryptographic Suite (`cipher_suite_id = 1`)
- **Hybrid KEM:** `x-wing` (`X25519 + ML-KEM-768`, FIPS 203). Pure-Rust, compact ciphertexts (1,120 B), protects organization collection key wrapping, emergency access envelopes, and local IPC handshakes against harvest-now-decrypt-later.
- **Hybrid Signatures:** Dual `ed25519-dalek` + RustCrypto `ml-dsa` (`MlDsa65`, FIPS 204). Both signatures are appended and verified in constant time; protects agent capability grants, signed device identities, and org trust roots.
- **Auth PAKE:** `opaque-ke` (RFC 9807, Ristretto255 + Argon2id) composed in parallel with ephemeral `ML-KEM-768`, combined via `HKDF-SHA-512("pk-opaque-pq-v1", opaque_session_key || ml_kem_ss)`.
- **Vault AEAD:** `chacha20poly1305` (`XChaCha20-Poly1305`, 192-bit random nonces, eliminating nonce-collision hazards across offline multi-device edits).
- **Ciphertext Envelope Format (CBOR / compact binary):**
  ```rust
  pub struct CipherEnvelope {
      pub v: u8,                 // 1
      pub suite: u8,             // 1 = XChaCha20-Poly1305
      pub nonce: [u8; 24],
      pub wrapped_dek: Vec<u8>,  // per-item 32B DEK wrapped with UserKey or CollectionKey
      pub ciphertext: Vec<u8>,   // AEAD(DEK, nonce, plaintext, AAD)
  }
  ```
  `AAD = CBOR([v, suite, tenant_id, item_id, context_tag])`.
- **Alternatives Considered:** AES-256-GCM-SIV (faster with AES-NI, slower/riskier side-channels in WASM without hardware AES; XChaCha20-Poly1305 is constant-time everywhere including WASM and low-end ARM). Pure ML-KEM without X25519 (rejected: hybrid guarantees at least classical security if lattice cryptanalysis advances).

### 2. Key Hierarchy & Session Rehydration
```text
Master Password + OPAQUE export_key
   └─► Argon2id(m=64MiB, t=3, p=4) ─► MasterUnlockKey (MUK)
         └─► Unwraps UserKey (256-bit random)
               ├─► HKDF("pk-item-wrap")       ─► Item DEK wrapping key
               ├─► HKDF("pk-local-db")        ─► SQLCipher database key
               ├─► HKDF("pk-domain-index")    ─► HMAC-SHA256 key for hmac_domain_index(etld1)
               ├─► HKDF("pk-reuse-index")     ─► HMAC-SHA256 key for local reused-password detection
               └─► Unwraps UserHybridKeypair  ─► X-Wing + (Ed25519 + ML-DSA-65) private keys
```
- **Session Blob (`export_session_blob`):** Returns an authenticated sealed blob containing `UserKey` + session metadata encrypted under an ephemeral or caller-wrapped key, specifically for browser `chrome.storage.session` and Android Keystore / Apple Keychain biometric wrapping.

### 3. Owned `pk-store` Inside `pk-core`
- Desktop (`pk-desktop`), Android (`pk-mobile-android`), iOS (`pk-apple`), and headless `pk-agent` all require identical encrypted offline storage, HMAC domain indexing, conflict-preserving delta sync, and tamper-evident audit logging.
- Owning `pk-store` (`rusqlite` + `bundled-sqlcipher-vendored-openssl`) inside `pk-core` (excluded from `pk-wasm` via workspace crate separation) eliminates Room/CoreData/SwiftData schema duplication and guarantees iOS AutoFill extensions can execute O(1) `SELECT item_id, ciphertext FROM items JOIN domain_index ... WHERE domain_hmac = ?` within `<40 MB` RAM.

### 4. ReDoS-Safe URI Matching & Bundled PSL
- Uses the `psl` crate (compile-time generated suffix trie from Mozilla PSL, including private sections) + a debug-only test override hook for `*.pk.test` fixtures.
- Regex URI match rules use Rust's `regex` crate (linear-time DFA/NFA guarantee — immune to catastrophic backtracking).

### 5. WASM & UniFFI Boundary Architecture
- `pk-wasm` maintains a `RefCell<HashMap<u32, ZeroizingSession>>` inside WASM linear memory, returning `SessionHandle(u32)` to JS. Binary buffers cross as `Uint8Array`.
- `pk-uniffi` uses UniFFI procedural macros (`#[uniffi::export]`, `#[derive(uniffi::Object)]`) with Tokio async bridging for `pk-store` and KDF calls.

## Risks / Trade-offs

- **WASM Argon2id Memory Pressure:** 64 MiB Argon2id inside Safari/Firefox/Chromium MV3 service workers can occasionally hit browser worker limits on low-RAM devices. *Mitigation:* Benchmark in CI across all 3 engines; support a documented `<= 48 MiB` low-memory KDF profile and prefer biometric/session-blob rehydration inside constrained extensions.
- **PQC Crate API Churn:** RustCrypto `ml-kem`, `ml-dsa`, and `x-wing` are rapidly maturing. *Mitigation:* Wrap all PQC crates behind internal traits in `pk-crypto` and pin exact versions in `Cargo.lock` with NIST FIPS 203/204 KAT vectors.
- **SQLCipher Binary Size on Mobile:** Vendored OpenSSL + SQLCipher adds ~2–3 MB per ABI. *Mitigation:* Strip symbols, compile only `arm64-v8a` + `x86_64` for Android, and isolate `pk-store` out of `pk-wasm` completely.
