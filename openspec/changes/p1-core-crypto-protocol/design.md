# Design

## Context

`pk-core` is the Priority-1 independent Rust repository (`edition = "2024"`, MSRV pinned via `rust-toolchain.toml`) that underpins every Password Keeper (`pk`) client and server. It is organized as an internal Cargo workspace strictly for library crates + FFI targets (never mixing server/UI apps into a monorepo):

```text
pk-core/
├── Cargo.toml                  # workspace root
├── rust-toolchain.toml         # pinned Rust version + wasm32 target (CI adds android/ios)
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
- **Auth PAKE:** `opaque-ke` (RFC 9807, Ristretto255 + Argon2id) composed with an ephemeral client-generated `ML-KEM-768` key exchange in two HTTP round trips (4 messages), bound via transcript-hashed `HKDF-SHA-512` and mutual key confirmation:
  1. **Pre-login / cached:** Client obtains `(account_id, kdf_params)` and enforces client-side minimum KDF floors before starting OPAQUE. For an unknown account the server MUST return stable, plausible parameters and continue with a fake OPAQUE record, so this step does not reveal which accounts exist.
  2. **Msg 1 (Client → Server, `HybridLoginStart`):** Client generates ephemeral ML-KEM-768 keypair `(mlkem_ek, mlkem_dk)` and OPAQUE `KE1`; sends `(account_id, kdf_params, ke1, mlkem_ek)`.
  3. **Msg 2 (Server → Client, `HybridLoginResponse`):** Server verifies `kdf_params` match the account's registered parameters, runs OPAQUE `server_login_start` → `KE2`, encapsulates `(mlkem_ct, mlkem_ss) = ML-KEM-768.Encaps(mlkem_ek)`, and sends `(ke2, mlkem_ct)`.
  4. **Msg 3 (Client → Server, `HybridLoginFinish`):** Client runs OPAQUE `client_login_finish(ke2)` → `(ke3, opaque_session_key, export_key)` and decapsulates `mlkem_ss = ML-KEM-768.Decaps(mlkem_dk, mlkem_ct)`. Client computes `transcript_hash = SHA-512("pk-opaque-pq-transcript-v1" || len_prefixed(account_id) || canonical(kdf_params) || len_prefixed(ke1) || len_prefixed(mlkem_ek) || len_prefixed(ke2) || len_prefixed(mlkem_ct) || len_prefixed(ke3))`, derives `prk = HKDF-SHA-512-Extract(salt = transcript_hash, ikm = opaque_session_key || mlkem_ss)`, expands `combined_session_key` (`info = "pk-opaque-pq-session-v1" || transcript_hash`), `client_confirm_key` (`info = "pk-opaque-pq-c2s-confirm-v1" || transcript_hash`), and `server_confirm_key` (`info = "pk-opaque-pq-s2c-confirm-v1" || transcript_hash`), and sends `(ke3, client_confirm = HMAC-SHA-512(client_confirm_key, transcript_hash))`.
  5. **Msg 4 (Server → Client, `HybridLoginConfirmed`, HTTP response to Msg 3):** Server runs OPAQUE `server_login_finish(ke3)` → `opaque_session_key`, derives the same keys from `opaque_session_key || mlkem_ss` and `transcript_hash`, verifies `client_confirm` in constant time, and returns `server_confirm = HMAC-SHA-512(server_confirm_key, transcript_hash)`. Client verifies `server_confirm` in constant time before activating `combined_session_key`.
- **Vault AEAD:** `chacha20poly1305` (`XChaCha20-Poly1305`, independent 192-bit random nonces per AEAD operation, eliminating nonce-collision hazards across offline multi-device edits).
- **Ciphertext Envelope Format (deterministic CBOR):**
  ```rust
  pub struct CipherEnvelope {
      pub envelope_version: u8,     // 1
      pub cipher_suite_id: u8,      // 1 = XChaCha20-Poly1305
      pub kdf_id: u8,               // 0 = None (random/HKDF-derived key), 1 = Argon2id
      pub dek_nonce: [u8; 24],      // OS CSPRNG nonce for wrapping the 32-byte DEK
      pub payload_nonce: [u8; 24],  // OS CSPRNG nonce for encrypting the payload
      pub wrapped_dek: Vec<u8>,     // 48 B: AEAD(WrapKey, dek_nonce, DEK, dek_aad)
      pub ciphertext: Vec<u8>,      // AEAD(DEK, payload_nonce, plaintext, payload_aad)
  }
  ```
  - **Header semantics:** `kdf_id = 0` (`None`) denotes an envelope whose wrapping key is random or HKDF-derived (e.g., item DEKs wrapped under `ItemWrapKey` or `CollectionKey`, or the server-stored `AccountWrap`); `kdf_id = 1` (`Argon2id`) denotes a password-derived wrapping key (e.g., device-local unlock record or password-encrypted exports/Sends). Decoders MUST reject unknown `envelope_version`, `cipher_suite_id`, or `kdf_id` values with typed errors and reject trailing bytes or malformed lengths.
  - **Dual domain-separated AADs (deterministic RFC 8949 CBOR arrays):**
    - `dek_aad     = CBOR(["pk-env-dek-v1",     envelope_version, cipher_suite_id, kdf_id, tenant_id, item_id, field_path])`
    - `payload_aad = CBOR(["pk-env-payload-v1", envelope_version, cipher_suite_id, kdf_id, tenant_id, item_id, field_path])`
  - **Revision & rollback boundary:** Server-assigned `revision` is intentionally **not** bound in `CipherEnvelope` AAD because clients encrypt items offline before the server assigns a commit revision. Consequently, `CipherEnvelope` prevents cross-tenant, cross-item, cross-field, and header-downgrade tampering, but **does not prevent same-item rollback/replay** by a malicious server serving an older valid ciphertext for the same `(tenant_id, item_id, field_path)`. Rollback detection is handled at the vault domain and sync layers (`pk-domain` / `pk-store`), where each encrypted item payload carries an authenticated client-incremented monotonic `item_version` and `pk-store` tracks the highest observed `(server_revision, item_version)` per item and sync cursor. **Limit:** a device with no earlier state for an item (a new login, or a client without `pk-store`) cannot detect a rollback.
- **Alternatives Considered:** AES-256-GCM-SIV (faster with AES-NI, slower/riskier side-channels in WASM without hardware AES; XChaCha20-Poly1305 is constant-time everywhere including WASM and low-end ARM). Pure ML-KEM without X25519 (rejected: hybrid guarantees at least classical security if lattice cryptanalysis advances).

### 2. Key Hierarchy, Dual-Wrap Offline Unlock & KDF Governance
A single random 256-bit `UserKey` is protected by **two independent wraps** so online authentication and offline device unlock never conflict:

```text
1) Online Account Wrap (server-stored, kdf_id = 0):
   Master Password ─► OPAQUE(account_kdf_params) ─► export_key (64 B)
     └─► HKDF-SHA-512(export_key, "pk-account-wrap-v1" || account_id) ─► AccountWrapKey
           └─► Unwraps UserKey (256-bit random)

2) Device-Local Unlock Record (local-only, NEVER uploaded, kdf_id = 1):
   Master Password + random 32 B per-device salt ─► Argon2id(device_kdf_params) ─► LocalUnlockKey
     └─► Unwraps UserKey (same 256-bit random key)

Derived keys from UserKey:
   UserKey (256-bit random)
     ├─► HKDF-SHA-512("pk-item-wrap")     ─► Item DEK wrapping key
     ├─► HKDF-SHA-512("pk-local-db")      ─► SQLCipher database key
     ├─► HKDF-SHA-512("pk-domain-index")  ─► HMAC-SHA256 key for hmac_domain_index(etld1)
     ├─► HKDF-SHA-512("pk-reuse-index")   ─► HMAC-SHA256 key for local reused-password detection
     └─► Unwraps UserHybridKeypair        ─► X-Wing + (Ed25519 + ML-DSA-65) private keys
```

- **KDF Parameter Separation & Downgrade Resistance:**
  - **Account OPAQUE KDF parameters** are fixed per account at registration (default `m = 64 MiB, t = 3, p = 4`; constrained registration option `m = 48 MiB, t = 4, p = 1`) and sent to clients before login (and bound into the OPAQUE+ML-KEM transcript). OPAQUE already applies Argon2id stretching internally when producing `export_key`, so `AccountWrapKey` is derived via `HKDF-SHA-512` without a redundant second Argon2id pass.
  - **Device-local unlock parameters** are chosen independently per device when creating the local unlock record after a successful online login (default `m = 64 MiB, t = 3, p = 4` on desktop/mobile; constrained profile `<= 48 MiB`, e.g. `m = 48 MiB, t = 4, p = 1`, on constrained devices/extensions). Offline unlock uses *only* the local unlock record and never requires `export_key`.
  - **Hard minimum floor enforcement:** `pk-crypto` enforces hardcoded, non-overridable client-side minimum Argon2id parameters (`m >= 32 MiB`, `t >= 3`, `p >= 1`, `m * t >= 128 MiB·iterations`, plus an upper DoS cap `m <= 512 MiB, t <= 16, p <= 16`) on both server-advertised OPAQUE parameters and device-local records, rejecting any attempt by a malicious server to downgrade a client to weak KDF parameters with `WeakKdfParameters`. Clients also cache the account's previously verified KDF parameters locally and reject silent downgrades without explicit user confirmation.
- **Password Change & Stale Local Records:** Changing the master password runs a new OPAQUE registration, re-wraps `UserKey` into a new Account Wrap, increments the server's `auth_epoch`, and revokes all active server sessions. An offline device with a stale local unlock record can still decrypt its local cache with the *old* password until it reconnects; upon reconnection, the server rejects its revoked session / stale `auth_epoch`, forcing an online OPAQUE login with the new password, after which the client atomically replaces its device-local unlock record using a fresh 32-byte random salt. (Compromise recovery uses an explicit `UserKey` rotation flow.)
- **Device-Local Unlock Threat Model:** Because the device-local unlock record does not involve the server's OPAQUE OPRF, an attacker who exfiltrates local device storage can perform offline password guessing against that record at the device's Argon2id cost. Clients SHOULD prefer OS keystore / biometric-wrapped `SessionBlob` unlock where available and enforce strong master passwords.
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

- **Post-Quantum Limits of Classical OPAQUE OPRF:** RFC 9807 OPAQUE uses a classical Ristretto255 OPRF (`Z = H'(password)^(r·k)`). A cryptographically relevant quantum computer (CRQC) holding a recorded **inner** OPAQUE login transcript `(M, Z, env_u)` can use Shor's algorithm to recover the server's per-user OPRF key `k = dlog_M(Z)` and then mount an offline password-guessing attack against `env_u` (and, if the password is recovered, derive `export_key` and unwrap `UserKey`) at Argon2id cost per guess. The parallel ephemeral `ML-KEM-768` combiner protects the negotiated `combined_session_key` against harvest-now-decrypt-later breaking of OPAQUE's classical 3DH key exchange, **not** the classical OPRF transcript itself. Outer hybrid PQ TLS (`X25519MLKEM768` + TLS 1.3) prevents passive wire eavesdroppers from recording the inner OPAQUE transcript, though it cannot protect against a compromised TLS-terminating proxy or compromised server (which already holds `k` and `env_u` classically). End-to-end post-quantum security holds for symmetric vault ciphertexts (256-bit XChaCha20-Poly1305), X-Wing KEM envelopes, Ed25519+ML-DSA-65 signatures, and PQ-TLS-wrapped session keys; migrating authentication to a standardized PQ-OPRF/PQ-PAKE is deferred until NIST/CFRG standardization matures.
- **WASM Argon2id Memory Pressure:** 64 MiB Argon2id inside Safari/Firefox/Chromium MV3 service workers can occasionally hit browser worker limits on low-RAM devices. *Mitigation:* Benchmark in CI across all 3 engines; support a documented `<= 48 MiB` low-memory KDF profile (while keeping `pk-crypto`'s hard minimum floor `>= 32 MiB`) and prefer biometric/session-blob rehydration inside constrained extensions.
- **PQC Crate API Churn:** RustCrypto `ml-kem`, `ml-dsa`, and `x-wing` are rapidly maturing. *Mitigation:* Wrap all PQC crates behind internal traits in `pk-crypto` and pin exact versions in `Cargo.lock` with NIST FIPS 203/204 KAT vectors.
- **SQLCipher Binary Size on Mobile:** Vendored OpenSSL + SQLCipher adds ~2–3 MB per ABI. *Mitigation:* Strip symbols, compile only `arm64-v8a` + `x86_64` for Android, and isolate `pk-store` out of `pk-wasm` completely.
