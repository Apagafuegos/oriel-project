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
- **Hybrid KEM (`kem_suite_id = 1`, X-Wing: `X25519 + ML-KEM-768`, FIPS 203):**
  - Follows `draft-connolly-cfrg-xwing-kem` (`SHAKE256` seed expansion, `SHA3-256(ss_M || ss_X || ct_X || pk_X || "\.//^\")` combiner, implicit rejection including non-contributory X25519 shares so decapsulation never distinguishes invalid ciphertexts via an error). Protects organization collection key wrapping, emergency access envelopes, and local IPC handshakes against harvest-now-decrypt-later.
  - **Wire encodings (strict exact lengths, no trailing bytes):**
    - `XWingPublicKey`: `1,216 B` (`ml_kem_768_ek[1184] || x25519_pk[32]`), validated on decode with the FIPS 203 §7.2 modulus check.
    - `XWingSecretKey`: stored and serialized strictly as its `32 B` OS CSPRNG seed (never expanded on disk).
    - `XWingCiphertext`: `1,120 B` (`ml_kem_768_ct[1088] || x25519_ephemeral_pk[32]`).
    - `XWingSharedSecret`: `32 B` opaque zeroizing wrapper; raw shared secret bytes are NOT directly usable as a `WrappingKey`.
  - **KEM-to-`WrappingKey` derivation (`HKDF-SHA-512`):**
    - Requires a non-empty UTF-8 `purpose` label (`1 <= purpose.len() <= 255`), the recipient's `XWingPublicKey` (`1,216 B`), and the `XWingCiphertext` (`1,120 B`), binding the full ML-KEM-768 and X25519 transcript at the KDF layer:
      - `salt = SHA-512("pk-xwing-hkdf-salt-v1" || 0x01 || recipient_pk (1216 B) || ciphertext (1120 B))` (`64 B`)
      - `prk  = HKDF-SHA-512-Extract(salt, ikm = xwing_shared_secret (32 B))`
      - `info = domain_label || 0x01 || u8(purpose.len()) || purpose_utf8 || u16_be(output_len)` where `domain_label = "pk-xwing-wrap-v1"` (`output_len = 32`) for `WrappingKey` derivation and `"pk-xwing-key-v1"` for generic `SecretBytes<N>` subkey derivation (`1 <= N <= 16,320`).
  - **Suite agility:** X-Wing encodings stay at the exact draft lengths and carry no suite byte, so every stored record or wire message that contains one MUST carry `kem_suite_id` beside it.
- **Hybrid Signatures (`sig_suite_id = 1`, `Ed25519 + ML-DSA-65`, FIPS 204):**
  - Protects agent capability grants, signed device identities, and org trust roots. Both component keys are generated from independent 32-byte OS CSPRNG seeds and stored strictly as seeds.
  - **Wire encodings (self-identifying leading `suite_id: u8 = 0x01`; strict exact lengths, no trailing bytes; unknown `suite_id` returns `UnsupportedSignatureSuite`):**
    - `HybridVerifyingKey`: `1,985 B` = `0x01 (1 B) || ed25519_pk (32 B) || mldsa65_pk (1,952 B)`. Decode rejects small-order and non-canonical Ed25519 public keys (`InvalidPublicKey`).
    - `HybridSigningKey` (seed form): `65 B` = `0x01 (1 B) || ed25519_seed (32 B) || mldsa65_seed (32 B)`.
    - `HybridSignature`: `3,374 B` = `0x01 (1 B) || ed25519_sig (64 B) || mldsa65_sig (3,309 B)`.
  - **Signed message representative (`M'`, `162 + ctx.len()` bytes, max `417 B`):**
    - Requires a mandatory non-empty UTF-8 `context` (`1 <= context.len() <= 255`).
    - `pk_hash  = SHA-512(0x01 || ed25519_pk (32 B) || mldsa65_pk (1,952 B))` (`64 B`, cross-binding both component public keys).
    - `msg_hash = SHA-512(message)` (`64 B`).
    - `M' = "pk-hybrid-sig-ed25519-mldsa65-v1" (32 B) || 0x01 (1 B) || pk_hash (64 B) || u8(context.len()) (1 B) || context_utf8 || msg_hash (64 B)`.
  - **Signing & verification rules:**
    - `ed25519_sig = Ed25519.Sign(ed25519_sk, M')`; verified with `ed25519-dalek` `verify_strict` (rejecting small-order `A`/`R` and non-canonical `A`/`R`/`s`).
    - `mldsa65_sig = ML-DSA-65.Sign(mldsa65_sk, M', ctx = "pk-hybrid-sig-v1")` using **hedged** signing (32-byte OS CSPRNG `rnd`, FIPS 204 default) to harden against fault/side-channel attacks while degrading safely to deterministic signing if RNG quality drops; verified with `verify_with_context(M', "pk-hybrid-sig-v1", mldsa65_sig)`.
    - Verification ALWAYS evaluates both component signatures (no short-circuit) and returns a single opaque `SignatureVerificationFailed` error if either fails. Stripped component signatures cannot verify as standalone Ed25519 or ML-DSA-65 signatures over `message`.
    - Deliberately distinct from IETF LAMPS `draft-ietf-lamps-pq-composite-sigs-13` (uses a `pk`-specific prefix, mandatory non-empty `context`, `pk_hash` cross-binding, leading `suite_id`, non-short-circuiting verification, and strict Ed25519 checks; not wire-compatible with X.509/CMS composite signatures).
    - **Signatures are not unique identifiers.** Signing is hedged, so one message has many valid signatures, and halves from two signatures over the same `M'` can be recombined. Replay checks and use counters MUST key on an identifier inside the signed message, such as the grant ID, never on signature bytes.
- **Auth PAKE:** `opaque-ke` (RFC 9807, Ristretto255 + SHA-512 OPRF, Ristretto255 + SHA-512 TripleDH, and a custom `Ksf` invoking `pk-crypto`'s memory-zeroizing Argon2id with RFC 9807's 16-byte all-zero salt and 64-byte `Nh` output, isolated behind a private backend adapter) composed with an ephemeral client-generated `ML-KEM-768` key exchange (`ml-kem`, FIPS 203 §7.2 encapsulation-key validation, OS CSPRNG randomness) in two HTTP round trips (4 login messages), bound via transcript-hashed `HKDF-SHA-512` and mutual key confirmation:
  - **Identity & context binding:**
    - `account_id` (`1..=255` UTF-8 bytes) is bound in four places: OPAQUE `credential_identifier` (per-account OPRF key derivation), OPAQUE `Identifiers::client` (Envelope AAD and TripleDH preamble), `OpaqueServerRecord` (checked against `HybridLoginStart.account_id`), and outer `transcript_hash`.
    - Fixed server identity `"pk-server-v1"` is bound in OPAQUE `Identifiers::server` during registration and login.
    - Versioned OPAQUE login context (`37 B`): `"pk-opaque-pq-context-v1" (23 B) || 0x01 (1 B) || canonical(kdf_params) (13 B)` is bound into OPAQUE TripleDH on both client and server.
  - **Server setup & stored record:**
    - `OpaqueServerSetup` is a secret-equivalent, zeroizing, non-`Clone` long-term secret encoded as deterministic CBOR v1 `CBOR([1u8, opaque_server_setup (128 B), fake_params_secret (32 B)])` (`166 B`). **Losing or changing `OpaqueServerSetup` permanently breaks login for every registered account.**
    - `OpaqueServerRecord` is a zeroizing, non-`Clone` per-account record encoded as `CBOR([1u8, account_id, canonical_kdf_params (13 B), password_file (192 B)])`.
  - **Registration (3 messages, deterministic RFC 8949 CBOR v1):**
    - `HybridRegistrationStart` (Client → Server): `CBOR([1u8, account_id, canonical_kdf_params (13 B), registration_request (32 B)])`
    - `HybridRegistrationResponse` (Server → Client): `CBOR([1u8, registration_response (64 B)])`
    - `HybridRegistrationFinish` (Client → Server, zeroizing): `CBOR([1u8, account_id, canonical_kdf_params (13 B), registration_upload (192 B)])`; client registration finish yields `OpaqueExportKey` (`64 B`).
  - **Login (4 messages, single-use consumed-by-value states, deterministic RFC 8949 CBOR v1):**
    1. **Pre-login / cached:** Client obtains `(account_id, kdf_params)` and enforces client-side minimum KDF floors before starting OPAQUE. For an unknown account the server derives stable, plausible fake parameters via `HMAC-SHA-512(fake_params_secret, "pk-opaque-fake-kdf-params-v1" || 0x01 || u16_be(|account_id|) || account_id)` selecting `CONSTRAINED` when `tag[0] < 64` (25%) and `DEFAULT` otherwise (75%), running this PRF unconditionally on both real and unknown paths.
    2. **Msg 1 (Client → Server, `HybridLoginStart`):** Client generates ephemeral ML-KEM-768 keypair `(mlkem_ek, mlkem_dk)` (retaining only its 64-byte zeroizing seed) and OPAQUE `KE1`; sends `CBOR([1u8, account_id, canonical_kdf_params (13 B), ke1 (96 B), mlkem_ek (1184 B)])`.
    3. **Msg 2 (Server → Client, `HybridLoginResponse`):** Server unconditionally computes `fake_kdf_params(account_id)`, verifies `kdf_params` matches the registered record (for `Some(record)`) or `fake_kdf_params` (for `None`) — failing identically with `AuthenticationFailed` on mismatch — validates `mlkem_ek` (FIPS 203 §7.2), runs OPAQUE `server_login_start` (with `Some(password_file)` or `None` dummy record) → `KE2`, encapsulates `(mlkem_ct, mlkem_ss) = ML-KEM-768.Encaps(mlkem_ek)` using OS CSPRNG randomness, keeps an in-memory-only non-`Clone` zeroizing `ServerLoginStarted` state, and sends `CBOR([1u8, ke2 (320 B), mlkem_ct (1088 B)])`.
    4. **Msg 3 (Client → Server, `HybridLoginFinish`):** Client runs OPAQUE `client_login_finish(ke2)` → `(ke3, opaque_session_key (64 B), export_key (64 B))` and decapsulates `mlkem_ss (32 B) = ML-KEM-768.Decaps(mlkem_dk, mlkem_ct)` (FIPS 203 implicit rejection). With `lp(x) = u16_be(x.len()) || x`, client computes `transcript_hash (64 B) = SHA-512("pk-opaque-pq-transcript-v1" || lp(account_id) || canonical(kdf_params) || lp(ke1) || lp(mlkem_ek) || lp(ke2) || lp(mlkem_ct) || lp(ke3))`, derives `prk = HKDF-SHA-512-Extract(salt = transcript_hash, ikm = opaque_session_key || mlkem_ss)`, expands `combined_session_key (32 B)` (`info = "pk-opaque-pq-session-v1" || transcript_hash`), `client_confirm_key (64 B)` (`info = "pk-opaque-pq-c2s-confirm-v1" || transcript_hash`), and `server_confirm_key (64 B)` (`info = "pk-opaque-pq-s2c-confirm-v1" || transcript_hash`), holds `combined_session_key` and `export_key` unexposed inside `ClientLoginAwaitingConfirm`, and sends `CBOR([1u8, ke3 (64 B), client_confirm (64 B) = HMAC-SHA-512(client_confirm_key, transcript_hash)])`.
    5. **Msg 4 (Server → Client, `HybridLoginConfirmed`, HTTP response to Msg 3):** Server runs OPAQUE `server_login_finish(ke3)` → `opaque_session_key`, derives the same keys from `opaque_session_key || mlkem_ss` and `transcript_hash`, verifies `client_confirm` in constant time, and only then releases `HybridSessionKey (32 B)` and returns `CBOR([1u8, server_confirm (64 B) = HMAC-SHA-512(server_confirm_key, transcript_hash)])`. Client verifies `server_confirm` in constant time inside `ClientLoginAwaitingConfirm::confirm` before releasing `HybridSessionKey` and `OpaqueExportKey`.
  - **Server duties outside `pk-crypto` (P2):**
    - `OpaqueServerRecord::finish_registration` checks the format, not who is asking. `pk-server` MUST authorize the caller for that `account_id` before storing or replacing a record, and MUST tie the finish to the registration it started.
    - `register_start` evaluates the same per-account OPRF as login, so it MUST share login's rate limits and MUST NOT reveal whether the account already exists.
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
1) Online Account Wrap (server-stored, CipherEnvelope kdf_id = 0):
   MasterPassword (normalized) ─► OPAQUE(account_kdf_params) ─► OpaqueExportKey (64 B)
     └─► HKDF-SHA-512(salt="pk-account-wrap-salt-v1", ikm=export_key,
                      info="pk-account-wrap-v1" || 0x01 || u16_be(|account_id|) || account_id || u16_be(32))
           ─► AccountWrapKey (32 B) ─► unwraps UserKey (256-bit random)

2) Device-Local Unlock Record (local-only, NEVER uploaded, CipherEnvelope kdf_id = 1):
   MasterPassword (normalized) + random 32 B per-device salt ─► Argon2id(device_kdf_params) ─► LocalUnlockKey (32 B)
     └─► unwraps UserKey (same 256-bit random key; AAD binds account_id and device_id)

Derived subkeys from UserKey (each a distinct Rust type; HKDF-SHA-512):
   prk = HKDF-SHA-512-Extract(salt="pk-user-subkey-salt-v1", ikm=UserKey)
   info(label) = "pk-user-subkey-v1" || 0x01 || u16_be(|label|) || label || u16_be(32)
   UserKey (256-bit random)
     ├─► label "pk-item-wrap-v1"           ─► ItemWrapKey (32 B, wraps item DEKs)
     ├─► label "pk-local-db-v1"            ─► LocalDbKey (32 B, SQLCipher database key)
     ├─► label "pk-domain-index-v1"        ─► DomainIndexKey (32 B, HMAC-SHA256 for hmac_domain_index)
     ├─► label "pk-reuse-index-v1"         ─► ReuseIndexKey (32 B, HMAC-SHA256 for local password reuse)
     └─► label "pk-hybrid-keypair-wrap-v1" ─► HybridKeypairWrapKey (32 B, wraps UserHybridKeypair seeds)
```

- **Master Password Normalization (`MasterPassword`):**
  - Single canonical normalization inside `pk-crypto` applied identically by OPAQUE registration/login and `DeviceUnlockRecord`, following the RFC 8265 `OpaqueString` space-mapping and NFC normalization rules:
    1. Reject empty input and raw UTF-8 inputs `> 1,024` bytes before normalizing (no silent truncation).
    2. Reject Unicode control characters (`Cc`: `U+0000..=U+001F`, `U+007F..=U+009F`) and Unicode noncharacters (`U+FDD0..=U+FDEF`, `U+xxFFFE`, `U+xxFFFF`).
    3. Map all 16 non-ASCII Unicode `Space_Separator` (`Zs`) code points (`U+00A0`, `U+1680`, `U+2000..=U+200A`, `U+202F`, `U+205F`, `U+3000`) to ASCII space `U+0020`.
    4. Normalize with Unicode **NFC** (`unicode-normalization`), and verify normalized UTF-8 byte length is `1..=1,024` bytes.
    5. No leading/trailing whitespace trimming, no case folding, and no NFKC compatibility folding.
    6. **Unassigned code points (`Cn`) and ZWJ emoji:** deliberately accepted and passed through unchanged by NFC (a conscious deviation from strict RFC 8264 `FreeformClass` `Cn`/ContextJ prohibitions) so passwords containing newer Unicode characters or ZWJ emoji are not refused by older clients and `pk-wasm` avoids bundling large UCD category tables.
    7. **Unicode table stability:** per the Unicode Normalization Stability Policy, upgrading Unicode tables MUST NOT change normalized bytes for any already-assigned character; `unicode-normalization` is pinned in `Cargo.lock` and covered by golden vectors. That policy does not cover characters that were unassigned when the password was set (point 6), so a Unicode table upgrade MUST be reviewed as a compatibility change.
- **KDF Parameter Governance & Canonical Encoding (`KdfParams`):**
  - Canonical binary encoding (`13 B`, bound into the OPAQUE+ML-KEM transcript and `DeviceUnlockRecord`): `0x01 (Argon2id v0x13) || u32_be(memory_kib) || u32_be(iterations) || u32_be(parallelism)`.
  - **Account OPAQUE KDF parameters** are fixed per account at registration (default `m = 65,536 KiB (64 MiB), t = 3, p = 4`; constrained profile `m = 49,152 KiB (48 MiB), t = 4, p = 1`) and sent to clients before login (and bound into the OPAQUE+ML-KEM transcript). OPAQUE already applies Argon2id stretching internally when producing `OpaqueExportKey`, so `AccountWrapKey` is derived via `HKDF-SHA-512` without a redundant second Argon2id pass.
  - **Device-local unlock parameters** are chosen independently per device when creating the local unlock record after a successful online login (default `64 MiB / t = 3 / p = 4` on desktop/mobile; constrained profile `48 MiB / t = 4 / p = 1` on constrained devices/extensions). Offline unlock uses *only* the local unlock record and never requires `OpaqueExportKey`.
  - **Hard minimum floor and upper DoS cap enforcement:** `pk-crypto` enforces hardcoded, non-overridable client-side bounds (`m >= 32,768 KiB (32 MiB)`, `t >= 3`, `p >= 1`, checked `m * t >= 131,072 KiB·iterations (128 MiB·iterations)`, and DoS caps `m <= 524,288 KiB (512 MiB)`, `t <= 16`, `p <= 16`) on every path before any Argon2id memory is allocated, rejecting out-of-range parameters with `WeakKdfParameters`. Clients also cache the account's previously verified KDF parameters locally and reject silent downgrades without explicit user confirmation.
- **Record Wire Formats & `kdf_id` Enforcement (deterministic RFC 8949 CBOR):**
  - `AccountWrap`: `CBOR([1u8, envelope_bytes])` where `CipherEnvelope` has `kdf_id = 0`, `EnvelopeContext { tenant_id: account_id, item_id: "account-wrap-v1", field_path: "user-key" }`, plaintext = `UserKey (32 B)`.
  - `DeviceUnlockRecord`: `CBOR([1u8, kdf_params (13 B), salt (32 B), envelope_bytes])` where `CipherEnvelope` has `kdf_id = 1`, `EnvelopeContext { tenant_id: account_id, item_id: device_id, field_path: "device-unlock-v1" }`, plaintext = `UserKey (32 B)`. Wrong password, altered salt, altered in-range KDF parameters, altered ciphertext, or swapped account/device all return opaque `DecryptionFailed`; out-of-range KDF parameters fail fast with `WeakKdfParameters` before Argon2id runs.
  - `UserHybridKeypair` wrap: `CipherEnvelope` under `HybridKeypairWrapKey` with `kdf_id = 0` and `EnvelopeContext { tenant_id: account_id, item_id: "user-hybrid-keypair-v1", field_path: "hybrid-keypair" }`.
  - Every record `open` function MUST reject an envelope whose `kdf_id` does not match its record type (`0` for `AccountWrap` and `SealedSessionBlob`; `1` for `DeviceUnlockRecord`).
- **Password Change & Stale Local Records:** Changing the master password runs a new OPAQUE registration, re-wraps `UserKey` into a new `AccountWrap`, increments the server's `auth_epoch`, and revokes all active server sessions. An offline device with a stale local unlock record can still decrypt its local cache with the *old* password until it reconnects; upon reconnection, the server rejects its revoked session / stale `auth_epoch`, forcing an online OPAQUE login with the new password, after which the client atomically replaces its `DeviceUnlockRecord` using a fresh 32-byte random salt. (Compromise recovery uses an explicit `UserKey` rotation flow.)
- **Device-Local Unlock Threat Model:** Because the device-local unlock record does not involve the server's OPAQUE OPRF, an attacker who exfiltrates local device storage can perform offline password guessing against that record at the device's Argon2id cost. Clients SHOULD prefer OS keystore / biometric-wrapped `SessionBlob` unlock where available and enforce strong master passwords.
- **Session Blob (`SessionBlob` & `SealedSessionBlob`):**
  - **Raw `SessionBlob` (`export_session_blob` / `open_session_blob`):** Secret-equivalent to `UserKey` — whoever holds the raw bytes can open the vault. Returned as a zeroizing type (`ZeroizeOnDrop`, redacted `Debug`, no `Clone`) that **MUST be wrapped by the platform store before touching persistent or session storage**. Strict deterministic CBOR v1 encoding: `CBOR([1u8, account_id (1..=255 B), created_at_unix (u64), expires_at_unix (u64), auth_epoch (u64), user_key (32 B)])` with `expires_at_unix > created_at_unix`.
  - **Caller-sealed `SealedSessionBlob` (`seal_session_blob` / `open_sealed_session_blob`):** Separate API that seals the exact `SessionBlob` bytes under a caller-supplied `WrappingKey` via `CipherEnvelope` (`kdf_id = 0`, `EnvelopeContext { tenant_id: account_id, item_id: "session-blob-v1", field_path: "session-blob" }`), encoded as `CBOR([1u8, envelope_bytes])`.
  - **Client custody mapping:**
    - *Raw `SessionBlob` wrapped by platform store:* `pk-extension` (non-extractable WebCrypto AES-GCM `CryptoKey` in IndexedDB + `storage.session`), `pk-desktop` macOS (Data-protection Keychain `biometryCurrentSet`) and Linux plain Secret Service (with documented polkit/same-user limit), `pk-mobile-android` biometric (Keystore AES-256-GCM `CryptoObject`), `pk-apple` app & Credential Provider (Keychain `biometryCurrentSet`, shared App Group).
    - *`SealedSessionBlob` under caller-supplied `WrappingKey`:* `pk-desktop` Windows (HKDF of `KeyCredentialManager` signature) and Linux PIN (Argon2id-derived key), `pk-mobile-android` PIN (`Argon2id(PIN)` + Keystore HMAC), `pk-nm-host` IPC handoffs, and `pk-apple` `SafariWebExtensionHandler` / iOS URL-scheme 30-second handoff (ephemeral key from background page).
  - **Expiry honesty:** Both `open` paths check `created_at_unix <= now_unix < expires_at_unix` against a caller-supplied Unix timestamp (returning `SessionNotYetValid` / `SessionExpired`) and verify `account_id`. This prevents accidental stale rehydration, **not** an attacker who controls the local clock or extracts `UserKey` from an unwrapped blob.

### 3. Owned `pk-store` Inside `pk-core`
- Desktop (`pk-desktop`), Android (`pk-mobile-android`), iOS (`pk-apple`), and headless `pk-agent` all require identical encrypted offline storage, HMAC domain indexing, conflict-preserving delta sync, and tamper-evident audit logging.
- Owning `pk-store` (`rusqlite` + `bundled-sqlcipher-vendored-openssl`) inside `pk-core` (excluded from `pk-wasm` via workspace crate separation) eliminates Room/CoreData/SwiftData schema duplication and guarantees iOS AutoFill extensions can execute O(1) `SELECT item_id, ciphertext FROM items JOIN domain_index ... WHERE domain_hmac = ?` within `<40 MB` RAM.

### 4. URI Matching & Bundled PSL

**Crate choices (pinned in `Cargo.lock`):** `psl` (compile-time suffix trie generated from the Mozilla PSL, full list **including** the private section, so `github.io` is a public suffix), `url` (WHATWG URL parsing; IDNA/punycode normalisation, userinfo and port handling), `regex` (linear-time NFA/DFA engine, so catastrophic backtracking — and therefore the whole ReDoS class — cannot occur).

**Host and registrable-domain normalisation (`registrable_domain`):**
- Every host is normalised before any comparison: trim ASCII whitespace, strip one trailing `.` (FQDN form), lowercase the ASCII form, and IDNA/punycode-encode non-ASCII labels. The **punycode form is canonical**, so `测试.com` and `xn--0zwm56d.com` compare equal. Bitwarden instead falls back to a punycode→Unicode comparison on a miss; normalising up front removes that second code path.
- `http`/`https` URLs are parsed with `url::Url`, then the registrable domain is `psl::domain_str(host)`. Because the full PSL is used, `alice.github.io` and `bob.github.io` are distinct registrable domains.
- `localhost` and IPv4/IPv6 literals have no registrable domain and match only themselves.
- **Unknown TLDs** are treated as a public suffix (`a.example.invalidtld` → `example.invalidtld`), matching the tldts behaviour Bitwarden relies on. Verified against `psl` 2.1.282: `psl::domain_str` already does this, so no extra fallback is written; a host with no registrable domain (`com`, `localhost`, an IP literal) returns `None`.
- **Debug-only test override hook:** under `#[cfg(debug_assertions)]` only, `pk.test` is treated as a public suffix, so `a.example.pk.test` → `example.pk.test`. This exists solely for fixture hosts; it is compiled out of release builds and `.test` is an IANA-reserved TLD, so no real host is affected.
- `androidapp://<package>` URIs have no domain. The package name is parsed by hand (drop the scheme, cut at the first `/`, `?` or `#`, lowercase) and matches only an identical package name.

**Equivalent domains (`EquivalentDomains`):**
- Bundles Bitwarden's 22 global equivalent-domain groups verbatim (Google, Apple, Merrill, Microsoft, PayPal, Amazon, Comcast, Alibaba, Autodesk, Facebook, Disney, Turbotax, Ebay, MorganStanley, Airbnb, StackExchange, Docusign, Ubiquiti, Yandex, Proton, Atlassian, Twitter), transcribed from `bitwarden/server` `src/Core/Utilities/StaticStore.cs` at commit `c325331c1e6f0c2b61afe7cbf18305c138d3b201`, plus caller-supplied custom groups (org/user-defined).
- Membership is symmetric and transitive **within** a group: `equivalents_of(domain)` returns the domain plus every domain in the same group. Groups are compared on normalised registrable domains, and a custom group can never widen another group's membership.

**`match_uris(target_url, item_uris, default_rule, equivalent_domains) -> UriMatchOutcome`:**
- The effective rule per stored URI is `uri.match_rule.unwrap_or(default_rule)`. An unknown `UriMatchRule::Other` is always `Never`, per the record-format rule above.
- `BaseDomain` (default): match iff the target's registrable domain equals the stored URI's, or is in `equivalents_of(stored)`; then apply Bitwarden's `DomainMatchBlacklist` (currently `google.com` does **not** match `script.google.com`, because that host serves arbitrary user content).
- `Host`: the `(host, port)` pair must be equal, punycode-normalised. Parsing already normalises a scheme's default port away, so `https://example.com` and `https://example.com:443` are the same host, while `example.com` and `example.com:8443` are not.
- `androidapp://<package>`: the target of an Android app fill is `androidapp://<package>`. `Host` compares package names exactly, and a stored `androidapp://` URI under `BaseDomain` (the default) falls back to exact package equality, so the default rule still works on Android. That fallback can only *narrow* matching — package equality is stricter than domain equality.
- `StartsWith`: the target URL starts with the stored URI string, byte-for-byte and case-sensitive, after trimming the stored URI.
- `Exact`: full string equality with the stored URI.
- `Regex`: the stored URI is compiled as a case-insensitive `regex::Regex` and tested against the whole target URL. **Deviation from Bitwarden:** Rust's `regex` has no backreferences or look-around, and matching is linear-time; an unsupported pattern, or one exceeding a fixed compiled-size limit, is treated as a non-match — the same outcome as Bitwarden's invalid-regex case.
- `Never`: never matches.

**Outcome flags (reported to clients; never a fill decision by themselves):**
- `scheme_downgrade = true` iff the stored URI's scheme is `https` and the target's is `http`. Clients MUST refuse silent autofill on a downgrade.
- `exact_host_match = true` iff the target host equals the stored URI's host (punycode-normalised); otherwise `false`, so clients can show the "different subdomain" hint.
- The outcome also reports which stored URI matched and which rule applied, so clients can explain a match. When several stored URIs match, the reported *best* one prefers a non-downgrade, exact-host match, then a non-downgrade match, then the first in input order; all matches are returned in input order.

**Security properties:**
- Comparison always uses the **parsed** host, never the raw string, so userinfo tricks (`https://example.com@evil.com/`), fragment tricks (`https://evil.com#@example.com`) and percent-encoded hosts all resolve to the real host (`evil.com`).
- A stored URI with no scheme is parsed as `http://<uri>` for host extraction only and never reports `scheme_downgrade` (there is no `https` to downgrade from); clients MUST NOT treat a schemeless entry as an `https` match.
- Matching is a pure function: no I/O, no clocks, no global state; every input is an explicit argument.

### 5. WASM & UniFFI Boundary Architecture
- `pk-wasm` maintains a `RefCell<HashMap<u32, ZeroizingSession>>` inside WASM linear memory, returning `SessionHandle(u32)` to JS. Binary buffers cross as `Uint8Array`.
- `pk-uniffi` uses UniFFI procedural macros (`#[uniffi::export]`, `#[derive(uniffi::Object)]`) with Tokio async bridging for `pk-store` and KDF calls.

### 6. Decrypted Vault Record Format (`schema_version = 1`)
The plaintext inside an item's `CipherEnvelope` is one JSON object with snake_case names:

```json
{"schema_version":1,"item_version":3,"created_at":0,"updated_at":0,"name":"Example",
 "favorite":false,"reprompt":false,"tags":["work"],
 "data":{"login":{"username":"alice","password":"...","uris":[{"uri":"https://example.com"}]}}}
```

- **Item type:** `data` holds exactly one key naming the type (`login`, `api_key`, `payment_card`, `identity`, `secure_note`, `ssh_key`). Serde's tagged enum forms are not used, because they buffer the whole record in memory that is never wiped.
- **What stays outside:** `item_id`, `collection_id` and `server_revision` belong to the server record. `item_id` is already bound by the envelope AAD, so a second copy could only disagree with it. `deleted_at` exists in both places; clients MUST trust the encrypted one, and the server copy only schedules the purge.
- **Times** are integer milliseconds since the Unix epoch, so Bitwarden dates import without loss.
- **Older clients, newer data:** adding an optional field, enum value or item type keeps `schema_version`. Unknown fields, enum values and item types MUST be preserved when an older client edits the record. An unknown URI match rule MUST be treated as `Never`. A higher `schema_version` marks a breaking change, and older clients MUST refuse the record.
- **Password history** is stored on the item, not only on logins, because Bitwarden also records changed hidden fields on other types.
- **Folders, collections and Sends** use the same versioning rules and carry their own `item_version`. A Send has two records: `SendContent`, which recipients can decrypt, and the owner's `Send`, which adds private notes and limits and is never shared.
- **List summaries** (`ItemSummary`) contain no passwords, keys, notes or field values. A payment card shows its last four digits, unless the item has `reprompt` set or the number has fewer than 12 digits.
- **Secrets in memory:** secret fields are wiped on drop, model types never print their contents, and decode errors never quote the input. Encoding leaves no unwiped copy. **Limit:** `serde_json` unescapes strings containing escapes (such as a password with `"` or `\`) through a scratch buffer that it frees without wiping, and non-secret fields such as usernames are not wiped.

### 7. TOTP/HOTP, Password/Passphrase Generator (`passwordrules`), and Strength Analyzer

#### 7.1 RFC 4226 HOTP & RFC 6238 TOTP (`pk-domain::totp`)
- **Pure & zeroizing:** Every function takes an explicit `unix_secs: u64` (no wall-clock I/O). Decoded raw secrets live in `pk_crypto::SecretVec` and generated codes live in `SecretString` (wiped on drop, redacted `Debug`, constant-time equality). `TotpError` NEVER quotes the secret or raw URI string.
- **Algorithms & bounds:** `OtpAlgorithm::{Sha1, Sha256, Sha512}` (default `Sha1`, using `sha1 0.11` + `sha2 0.11` + `hmac 0.13`, all with `zeroize`), `digits` strictly `6..=8` (default `6`), `period >= 1` (default `30`).
- **Parsing (`parse_otp`):**
  - Accepts `otpauth://totp/<label>?secret=...` and `otpauth://hotp/<label>?secret=...&counter=...` (case-insensitive scheme, host, and `algorithm`; percent-decoded label split on first `:` into `(issuer, account)` with explicit `issuer` query parameter taking precedence).
  - Accepts bare RFC 4648 Base32 secret strings (no `://`), ignoring ASCII whitespace and hyphens (`-`), case-insensitive, optional trailing `=` padding, rejecting invalid characters, impossible unpadded lengths (`len % 8` in `{1, 3, 6}`), or empty decoded secrets, defaulting to `Totp { period: 30 }`, `Sha1`, `6` digits.
  - Unknown schemes, unknown `otpauth` types, out-of-range `digits`, `period == 0`, or missing/invalid `counter` on `hotp` return typed `TotpError` variants.
- **Generation:**
  - `hotp(secret, counter, algorithm, digits) -> Result<SecretString, TotpError>` implements RFC 4226 §5.3 dynamic truncation.
  - `totp_at(config, unix_secs) -> Result<TotpCode, TotpError>` computes `counter = unix_secs / period`, `valid_from_secs = counter * period`, `valid_until_secs = valid_from_secs.saturating_add(period)`, and `remaining_secs = period - (unix_secs % period)` (`1..=period`).
  - `totp_now(input, unix_secs)` composes `parse_otp` + `totp_at`.
  - `totp_next_if_expiring(config, unix_secs, min_remaining_secs)` advances to the next period when `remaining_secs < min_remaining_secs` (supporting the extension's 3-second autofill rollover rule).
- **Golden vectors:** All 10 RFC 4226 Appendix D HOTP vectors and all 18 RFC 6238 Appendix B TOTP vectors (`SHA1`, `SHA256`, `SHA512`).

#### 7.2 CSPRNG Password, EFF Diceware Passphrase & `passwordrules` (`pk-domain::generator`)
- **Randomness:** Strictly OS CSPRNG via `pk_crypto::keys::fill_random` (`getrandom`), with unbiased rejection sampling over `u64` (never modulo bias) and Fisher-Yates shuffling. Intermediate byte buffers are zeroized before returning `SecretString`.
- **Random passwords (`generate_password`):**
  - `PasswordOptions { length (1..=256, default 20), lowercase (true), uppercase (true), digits (true), symbols (true), exclude_ambiguous (false), min_lowercase (1), min_uppercase (1), min_digits (1), min_symbols (1), custom_symbols: Option<String> }`.
  - Default pools: `a-z`, `A-Z`, `0-9`, symbols `!@#$%^&*` (matches Bitwarden's universally accepted default; `exclude_ambiguous` strips `l`, `I`, `1`, `O`, `0`, `|`). `custom_symbols` overrides the default symbol pool when `Some` (must be non-empty ASCII printable if `symbols` is true).
  - Rejects `length == 0`, `length > 256`, empty combined pool, `min_* > 0` for a disabled/empty class, or `sum(min_*) > length` with typed `GeneratorError`.
- **EFF diceware passphrases (`generate_passphrase`):**
  - Bundles the official **EFF Large Wordlist** (`7,776` unique ASCII words, CC BY 3.0, newline-delimited without dice indices, ~24.5 KB gzipped, SHA-256 pinned in unit tests).
  - `PassphraseOptions { words (1..=32, default 5), separator (default "-", max 16 bytes), capitalize (false), include_number (false) }`. `include_number` appends one uniform random digit `0..=9` to one randomly selected word.
- **Apple / W3C `passwordrules` (`parse_password_rules`, `generate_from_password_rules`):**
  - Parses `;`-delimited `minlength`, `maxlength`, `max-consecutive`, `required`, and `allowed` directives (case-insensitive keys/class names; named classes `lower`, `upper`, `digit`, `special`, `ascii-printable`, `unicode`→`ascii-printable`, plus custom bracketed `[...]` classes with `\]`/`\\` escapes).
  - Multiple `required:` properties each represent an independent requirement (each requiring at least one char from its comma-separated union of classes). Effective allowed pool = union of all `allowed:` classes ∪ union of all `required:` classes (and when no `allowed:` directive is supplied, also includes `lower ∪ upper ∪ digit ∪ special`).
  - Target length clamps default `20` into `[minlength, maxlength]`. Enforces `max-consecutive` and every `required:` group via bounded rejection/retry; impossible rules (`minlength > maxlength`, `required.len() > target_length`, `max_consecutive == 0`, or unsatisfiable `max_consecutive` for pool size) return `GeneratorError::UnsatisfiableRules`.

#### 7.3 `zxcvbn`-Grade Strength Analyzer (`pk-domain::strength`)
- **Pure-Rust, WASM-compact `zxcvbn` algorithm (zero extra crates):** Rather than pulling the `zxcvbn` crate (whose `frequency_lists.rs` alone adds ~389 KB gzipped — nearly half the 900 KB WASM cap — plus `fancy-regex` backtracking and `web-sys`), `pk-domain::strength` implements the Dropbox `zxcvbn` multi-matcher + dynamic-programming minimum-guess partition directly in pure Rust:
  - **Matchers:** (1) caller-supplied `user_inputs` dictionary (case-insensitive, reversed, and l33t-decoded `@/4->a, 8->b, 3->e, 1/!->i/l, 0->o, $/5->s, 7/+->t, 2->z`); (2) compact bundled top common passwords list (~500 entries) plus reuse of the bundled 7,776-word EFF wordlist as a ranked English dictionary (zero extra WASM bytes); (3) QWERTY & numeric keypad spatial adjacency matcher (turns & shifted penalties); (4) linear-time repeat matcher (`aaaa`, `abcabc`, no backtracking regex); (5) ascending/descending sequence matcher (`abcd`, `1234`, `9876`); (6) year & date matcher (`1900..=2050`, separated and compact dates); (7) bruteforce fallback using exact character-class cardinality.
  - **DP & DoS cap:** Finds the minimum-guess non-overlapping partition via dynamic programming, capping DP evaluation at 128 characters (remaining tail scored linearly by bruteforce) so adversarial long inputs remain O(1) ms.
  - **Output (`StrengthReport`):** Exact `zxcvbn` `StrengthScore` (`VeryWeak = 0` `< 10^3`, `Weak = 1` `< 10^6`, `Fair = 2` `< 10^8`, `Strong = 3` `< 10^10`, `VeryStrong = 4` `>= 10^10`), `guesses: f64`, `guesses_log10: f64`, `crack_times` (online throttled `100/hr`, online unthrottled `10/s`, offline slow `10^4/s`, offline fast `10^10/s`), and typed `StrengthFeedback { warning: Option<StrengthWarning>, suggestions: Vec<StrengthSuggestion> }` for clean 13-language UI localization.
  - **Pure & non-leaking:** Takes `&str` and `&[&str]` user inputs, uses fixed reference year `2026` (no clock I/O), and never copies password slices into `StrengthReport`.

### 8. Synced WebAuthn Passkey Authenticator (`pk-domain::webauthn`)
- **Supported COSE algorithms:** `ES256` (`-7`, NIST P-256 ECDSA w/ SHA-256 via `p256 0.14`, low-S normalized ASN.1 DER signatures) and `EdDSA` (`-8`, Ed25519 via `ed25519-dalek 3.0`, raw 64-byte RFC 8032 signatures over `authData || clientDataHash`). `webauthn_create` selects the first supported algorithm from `pub_key_cred_params` (defaulting to `ES256` when empty; returning `UnsupportedAlgorithm` when non-empty and unsupported). `webauthn_get` refuses `PasskeyAlgorithm::Other(_)` before touching key material.
- **Strict origin & `rpId` validation (`validate_rp_id`):**
  - Requires a potentially trustworthy origin (`https://<domain>[:port]` or `http://localhost[:port]` / `http://*.localhost[:port]`) with no path (beyond `/`), query, fragment, or userinfo. Non-HTTPS non-localhost origins fail with `InsecureOrigin`.
  - Rejects IPv4/IPv6 literals as `rpId`, rejects public suffixes (`registrable_domain(rp_id).is_none()`, except `localhost`) including private PSL suffixes like `github.io`, and verifies `origin_host == rp_id` or `origin_host` is a strict subdomain of `rp_id` AND `rp_id` equals or is a subdomain of `registrable_domain(origin_host)`.
  - Runs strictly BEFORE key generation (`webauthn_create`) or private-key decoding (`webauthn_get`). `webauthn_get` also verifies that the stored `Passkey.rp_id` matches the validated `effective_rp_id` before decoding `Passkey.private_key`.
- **`clientDataJSON` & OS-provider precomputed hash:**
  - `ClientData::Challenge { challenge, cross_origin, top_origin }` constructs canonical WebAuthn `clientDataJSON` (`type`, unpadded base64url `challenge`, canonical `origin`, `crossOrigin`, optional `topOrigin` when `cross_origin == true`) and hashes it with SHA-256.
  - `ClientData::PrecomputedHash([u8; 32])` supports native OS credential providers (Android `androidx.credentials` / Apple `ASCredentialProviderViewController`) that supply `clientDataHash` directly.
- **`authenticatorData`, flags & CR-6 `user_verified`:**
  - Binary layout: `SHA-256(effective_rp_id) (32 B) || flags (1 B) || signCount = 0u32.to_be_bytes() (4 B) || [attestedCredentialData on create]`.
  - Flags: `UP (0x01) | BE (0x08) | BS (0x10)` always set (`signCount = 0` for synced passkeys); `AT (0x40)` set on `webauthn_create` only; `UV (0x04)` controlled **exclusively** by the explicit `user_verified: bool` parameter (CR-6).
  - `attestedCredentialData` carries Password Keeper's fixed 16-byte `PK_AAGUID`, 32-byte OS-CSPRNG `credentialId`, and CTAP2 canonical CBOR `COSE_Key` (`minicbor`, integer keys in bytewise canonical order `1, 3, -1, -2[, -3]`).
  - `attestationObject` is CTAP2 canonical CBOR `{"fmt": "none", "attStmt": {}, "authData": <bytes>}` (keys ordered by encoded length then lexicographically: `"fmt"`, `"attStmt"`, `"authData"`).
- **Key storage & hygiene:**
  - `webauthn_create` returns a ready-to-persist `Passkey` model (`credential_id`, `private_key` PKCS#8 DER, and `user_handle` encoded as unpadded base64url; `private_key` wrapped in `SecretString`) alongside `public_key_spki` (DER SPKI for `getPublicKey()`) and `public_key_algorithm` (`-7` or `-8`).
  - Intermediate PKCS#8 DER buffers and signing keys are zeroized on drop; `WebAuthnError` never quotes private keys or raw secrets.

### 9. Bitwarden JSON & CSV Importers (`pk-domain::import`)
- **Unencrypted Bitwarden JSON (`import_bitwarden_json`):**
  - Parses standard Bitwarden vault export JSON (`folders`, `items`, `encrypted: false`) into `BitwardenImportResult { folders: Vec<ImportedFolder>, items: Vec<VaultItem>, warnings: Vec<ImportWarning> }`.
  - Maps all Bitwarden item types: `1` (`Login`, including `uris` with match rules `0..=5`, `totp`, `fido2Credentials` → `Passkey`, and `passwordHistory`), `2` (`SecureNote`), `3` (`PaymentCard`), `4` (`Identity`), and `5` (`SshKey`, inferring `SshKeyAlgorithm` from public key prefix `ssh-ed25519`/`ecdsa-sha2-*`/`ssh-rsa`).
  - Maps `fields` (`0`→`Text`, `1`→`Hidden`, `2`→`Boolean`, `3`→`Linked`), `favorite`, `reprompt` (`!= 0`), `folderId`, `creationDate`/`revisionDate`/`deletedDate` (ISO-8601 → `UnixMillis`), and reports unsupported/unknown item types, field types, or unparseable timestamps as structured `ImportWarning`s rather than silently dropping data.
  - Rejects `encrypted: true` with `ImportError::EncryptedExportRequiresPassword` (caller must use `import_bitwarden_encrypted_json`).
- **Password-Encrypted Bitwarden JSON (`import_bitwarden_encrypted_json`):**
  - Supports Bitwarden's password-protected JSON export (`encrypted: true`, `passwordProtected: true`, `kdfType` `0` = PBKDF2-SHA256 / `1` = Argon2id, `kdfIterations`, `kdfMemory`, `kdfParallelism`, `salt`, `encKeyValidation_MAC`, `data` in Bitwarden EncString `2.<iv_b64>|<ct_b64>|<mac_b64>` AES-256-CBC + HMAC-SHA256 format, with HKDF-SHA256 stretch into 32-byte `enc_key` + 32-byte `mac_key`).
  - Verifies HMAC-SHA256 in constant time (`subtle::ConstantTimeEq`) BEFORE AES-256-CBC decryption (Encrypt-then-MAC), enforces DoS caps on KDF parameters, zeroizes derived keys and decrypted JSON plaintext (`SecretVec`), and delegates the decrypted JSON to `import_bitwarden_json`.
  - Account-restricted encrypted exports (`encrypted: true`, `passwordProtected: false`) return `ImportError::AccountRestrictedExportUnsupported`.
- **Bitwarden CSV (`import_bitwarden_csv`):**
  - Pure-Rust RFC 4180 CSV parser (handles quoted fields, `""` escapes, multiline quoted notes, `\r\n` and `\n`) reading Bitwarden's standard columns (`folder,favorite,type,name,notes,fields,reprompt,login_uri,login_username,login_password,login_totp`), mapping `login` and `note` rows, splitting multi-line `login_uri` and `name: value` `fields` lines, deduplicating folders, and reporting unknown row types or malformed rows as `ImportWarning`s.

### 10. HMAC Domain Index & Agent Capability Primitives (`pk-domain::agent`)
- **HMAC Domain Index (`hmac_domain_index`):**
  - Pure function `hmac_domain_index(key: &pk_crypto::DomainIndexKey, host_or_url: &str) -> Option<[u8; 32]>`: extracts the canonical registrable domain (eTLD+1) via `crate::uri::registrable_domain` (or exact host for `localhost`), computes `HMAC-SHA256(key, "pk-domain-index-v1:" || canonical_domain)`, and returns `None` for unindexable inputs. Enables O(1) SQLCipher lookup on mobile AutoFill without decrypting the vault.
- **Opaque Secret Handle (`SecretHandle`):**
  - Canonical format `pk_ref:<ulid>` where `<ulid>` is a 26-character Crockford Base32 ULID (`0-9A-HJKMNP-TV-Z`, first char `0-7`). Validated on parse (`SecretHandle::parse`), mintable via `SecretHandle::generate(unix_ms)` using OS CSPRNG for the 80-bit random suffix.
- **Hybrid-Signed Agent Capability Grant (`AgentGrant`, `SignedAgentGrant`, `verify_agent_grant`):**
  - `AgentGrant` fields: `grant_id: String` (unique replay/use-counter key — NEVER key on signature bytes because hybrid ML-DSA-65 signing is hedged!), `principal_id: String`, `item_ids: Vec<String>`, `tags: Vec<String>`, `allowed_hosts: Vec<String>`, `allowed_ops: Vec<AgentOp>` (`HttpProxy`, `BlindExec`, `BrowserFill`, `GenerateSecret`), `issued_at_unix: u64`, `expires_at_unix: u64`, `max_uses: Option<u32>`, `require_user_presence: bool`.
  - Signed with `pk_crypto::HybridSigningKey` over deterministic CBOR (`minicbor`) with fixed domain context `"pk-agent-grant-v1"`.
  - `verify_agent_grant(signed, principal_key, now_unix, request, prior_uses) -> Result<&AgentGrant, PolicyError>`:
    1. Verifies hybrid Ed25519 + ML-DSA-65 signature (`PolicyError::InvalidSignature`).
    2. Checks `now_unix < grant.expires_at_unix` (`PolicyError::GrantExpired`) and `now_unix >= grant.issued_at_unix` (`PolicyError::GrantNotYetValid`).
    3. Checks `max_uses` against `prior_uses` (keyed by caller on `grant.grant_id`, returning `PolicyError::MaxUsesExceeded`).
    4. Checks requested `AgentOp` is in `grant.allowed_ops` (`PolicyError::OperationNotAllowed`).
    5. Checks requested `item_id` (or tag) is in scope (`PolicyError::ItemNotAllowed`).
    6. Checks requested `target_host` matches `grant.allowed_hosts` (exact normalized host or `*.domain` wildcard on a label boundary, rejecting public-suffix wildcards; returns `PolicyError::DomainNotAllowed`).

## Risks / Trade-offs

- **Post-Quantum Limits of Classical OPAQUE OPRF:** RFC 9807 OPAQUE uses a classical Ristretto255 OPRF (`Z = H'(password)^(r·k)`). A cryptographically relevant quantum computer (CRQC) holding a recorded **inner** OPAQUE login transcript `(M, Z, env_u)` can use Shor's algorithm to recover the server's per-user OPRF key `k = dlog_M(Z)` and then mount an offline password-guessing attack against `env_u` (and, if the password is recovered, derive `export_key` and unwrap `UserKey`) at Argon2id cost per guess. The parallel ephemeral `ML-KEM-768` combiner protects the negotiated `combined_session_key` against harvest-now-decrypt-later breaking of OPAQUE's classical 3DH key exchange, **not** the classical OPRF transcript itself. Outer hybrid PQ TLS (`X25519MLKEM768` + TLS 1.3) prevents passive wire eavesdroppers from recording the inner OPAQUE transcript, though it cannot protect against a compromised TLS-terminating proxy or compromised server (which already holds `k` and `env_u` classically). End-to-end post-quantum security holds for symmetric vault ciphertexts (256-bit XChaCha20-Poly1305), X-Wing KEM envelopes, Ed25519+ML-DSA-65 signatures, and PQ-TLS-wrapped session keys; migrating authentication to a standardized PQ-OPRF/PQ-PAKE is deferred until NIST/CFRG standardization matures.
- **WASM Argon2id Memory Pressure:** 64 MiB Argon2id inside Safari/Firefox/Chromium MV3 service workers can occasionally hit browser worker limits on low-RAM devices. *Mitigation:* Benchmark in CI across all 3 engines; support a documented `<= 48 MiB` low-memory KDF profile (while keeping `pk-crypto`'s hard minimum floor `>= 32 MiB`) and prefer biometric/session-blob rehydration inside constrained extensions.
- **PQC Crate API Churn:** RustCrypto `ml-kem`, `ml-dsa`, and `x-wing` are rapidly maturing. *Mitigation:* Wrap all PQC crates behind internal traits in `pk-crypto` and pin exact versions in `Cargo.lock` with NIST FIPS 203/204 KAT vectors.
- **Incomplete Wiping Inside Upstream Crates:** `pk-crypto` wipes every secret it holds (including the caller-supplied 64 MiB Argon2id work buffer via `hash_password_into_with_memory`, because `argon2` 0.6.0's internal `Blocks::drop` does not zeroize; the KSF input passed by value to `Argon2idKsf::hash`; and every `opaque-ke` result `export_key`, `session_key`, and serialized `ServerSetup`/`RegistrationUpload` buffer immediately after copying), and enables `zeroize` on `argon2`, `blake2`, `chacha20poly1305`, `ed25519-dalek`, `hmac`, `ml-dsa`, `ml-kem`, `sha2`, `sha3`, and `x-wing`. Upstream crates still leave some short-lived secret intermediates on the stack:
  - Expanded PQC seeds, signing nonces, Argon2id 1 KiB `fill_blocks`/`compress` stack blocks and `blake2b_long` outputs, and `unicode-normalization` transient char iterators.
  - Inside `opaque-ke` 4.0.1 (while its persistent states `ClientRegistration`, `ClientLogin`, `ServerRegistration`, `ServerLogin`, and `ServerSetup`'s `OprfSeed`/`PrivateKey` do implement `ZeroizeOnDrop`): `get_password_derived_key` does not wipe its original `oprf_output` (`64 B`), the returned `hardened_output` (`64 B`), `randomized_pwd`, or `hkdf 0.12`'s internal PRK; `ClientLogin::finish` leaves `masking_key` and `mask_response`/`unmask_response`'s `xor_pad` unwiped; `Envelope::seal_raw`/`open_raw`/`build_inner_envelope_internal`/`recover_keys_internal` leave stack `hmac_key`, `export_key`, and `keypair_seed` unwiped; `TripleDh` leaves `DerivedKeys` (`session_key`, `km2`, `km3`, `extracted_ikm`, `handshake_secret`, `shared_secret_1/2/3`) and `sha2 0.10` / `hmac 0.12` digest states unwiped; `ServerRegistration::start` / `ServerLogin::builder` leave transient `key_material` and `oprf_key` unwiped; and `KeyPair::derive_random` leaves `scalar_bytes` unwiped.
  - *Mitigation:* enable every `zeroize` feature, allocate and wipe large buffers ourselves, generate seeds ourselves, wipe returned secrets immediately, and re-check on each upgrade (including when migrating to `opaque-ke` 5.x, which moves to `digest 0.11` / `hmac 0.13` / `hkdf 0.13`). This is a residual risk against an attacker who can read process memory.
- **Accepted Advisories in `opaque-ke` 4.0.1's Dependencies:** P1 ships stable `opaque-ke` 4.0.1 rather than the 5.0.0 pre-release, so `deny.toml` in `pk-core` carries exceptions for exactly two advisories. RUSTSEC-2026-0387 (`crypto-bigint` 0.5.5 timing leaks) does not apply because no `crypto-bigint` code is linked into the ristretto255 login. RUSTSEC-2026-0620 (`curve25519-dalek` 4.1.3 AVX-512 bug) does not apply because that backend needs a nightly compiler and the toolchain is pinned to stable. *Mitigation:* never build releases with nightly, re-check both reasons when `opaque-ke`, `voprf` or the toolchain changes, and remove both exceptions when moving to a stable 5.x. The move is confined to `opaque/backend.rs`.
- **SQLCipher Binary Size on Mobile:** Vendored OpenSSL + SQLCipher adds ~2–3 MB per ABI. *Mitigation:* Strip symbols, compile only `arm64-v8a` + `x86_64` for Android, and isolate `pk-store` out of `pk-wasm` completely.
- **Compact Strength Dictionary vs. Full `zxcvbn` Corpus:** Our pure-Rust `zxcvbn` implementation reuses the 7,776-word EFF wordlist plus ~500 top breached passwords (~3 KB gzipped) instead of `zxcvbn`'s ~30,000-word Wikipedia/TV/names corpus (~389 KB gzipped), keeping `@pk/core-wasm` well under the 900 KB gzipped gate and avoiding `fancy-regex` backtracking. Rare proper names not present in `user_inputs` or the bundled lists may score slightly higher than upstream `zxcvbn`; callers SHOULD pass account email, username, display name, and site domain in `user_inputs`, and breached passwords are also caught by the server's HIBP k-anonymity proxy.
