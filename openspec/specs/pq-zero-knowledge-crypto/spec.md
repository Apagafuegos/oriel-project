# pq-zero-knowledge-crypto Specification

## Purpose
Define the post-quantum hybrid zero-knowledge cryptographic primitives, key hierarchy, envelope encryption format, and memory hygiene invariants for `oriel-crypto` inside `oriel-core`.

## Requirements

### Requirement: Hybrid Post-Quantum Key Encapsulation and Signatures
`oriel-crypto` SHALL implement hybrid classical + post-quantum asymmetric primitives so vault confidentiality and authenticity remain secure if either classical or lattice assumptions fail. Key encapsulation MUST use X-Wing (`X25519 + ML-KEM-768`, FIPS 203), and digital signatures MUST use dual `Ed25519 + ML-DSA-65` (FIPS 204) verification where both signatures MUST verify for acceptance.

#### Scenario: Hybrid key encapsulation round-trip
- **WHEN** a sender encapsulates a shared secret to a recipient's X-Wing public key (e.g., for organization collection sharing or IPC pairing)
- **THEN** decapsulation with the recipient's X-Wing secret key produces the identical 32-byte shared secret
- **AND** tampering with either the X25519 ephemeral share or the ML-KEM-768 ciphertext causes decapsulation to derive an unrelated secret and subsequent AEAD authentication to fail

#### Scenario: Hybrid signature verification rejects partial forgery
- **WHEN** a signed payload (agent capability grant or organization trust chain) has a valid Ed25519 signature but an altered ML-DSA-65 signature (or vice versa)
- **THEN** `verify_hybrid_signature` MUST return an authentication error and reject the payload

### Requirement: Zero-Knowledge Hybrid OPAQUE Authentication
`oriel-crypto` SHALL combine `opaque-ke` (RFC 9807) with a client-generated ephemeral `ML-KEM-768` exchange (`mlkem_ek` in `HybridLoginStart`, `mlkem_ct` in `HybridLoginResponse`) via `HKDF-SHA-512` binding `(account_id, kdf_params, ke1, mlkem_ek, ke2, mlkem_ct, ke3)` and mutual key confirmation (`client_confirm`, `server_confirm`). Master passwords MUST never leave the client; outer PQ TLS protects the classical Ristretto255 OPRF transcript on the wire.

#### Scenario: Registration and login without exposing master password
- **WHEN** a client registers and subsequently logs in with a master password
- **THEN** the registration upload and login messages contain zero plaintext password bytes and zero static password hashes
- **AND** both client and server derive an identical combined session key verified by mutual `client_confirm` and `server_confirm` MACs over the full OPAQUE + ML-KEM transcript, while only the client derives the `export_key` used to unwrap the server-stored account wrap

#### Scenario: Rogue server or tampered ML-KEM ciphertext fails mutual authentication
- **WHEN** an attacker server without the user's genuine OPAQUE registration record responds to `HybridLoginStart`, or a MITM modifies `mlkem_ek`, `mlkem_ct`, or `kdf_params` in transit
- **THEN** OPAQUE authentication or hybrid key confirmation (`client_confirm` / `server_confirm`) MUST fail before either party activates the combined session key

#### Scenario: Login start does not reveal whether an account exists
- **WHEN** a client requests KDF parameters or sends `HybridLoginStart` for an account that does not exist
- **THEN** the server-side API returns the same parameters on every request for that account and a structurally valid `HybridLoginResponse` built from a fake record, and login fails only at the same step as a wrong password

### Requirement: Key Hierarchy, Dual-Wrap Offline Unlock, and Per-Item Envelope Encryption
`oriel-crypto` SHALL protect a random 256-bit `UserKey` via an `AccountWrap` (`kdf_id = 0`, HKDF-SHA-512 over `OpaqueExportKey` bound to `account_id`) and a local-only `DeviceUnlockRecord` (`kdf_id = 1`, Argon2id + 32-byte salt bound to `(account_id, device_id)`). `UserKey` SHALL derive distinct typed subkeys (`ItemWrapKey`, `LocalDbKey`, `DomainIndexKey`, `ReuseIndexKey`, `HybridKeypairWrapKey`). Items MUST use random 256-bit DEKs (`XChaCha20-Poly1305`), and every `open` MUST verify `kdf_id`.

#### Scenario: Offline unlock succeeds using device-local unlock record
- **WHEN** a previously logged-in desktop or mobile client is offline and the user enters their master password
- **THEN** `oriel-crypto` derives `LocalUnlockKey` using the device-local record's salt and validated `KdfParams`, unwraps `UserKey` without contacting the server or needing an OPAQUE `OpaqueExportKey`, and decrypts local vault items
- **AND** a wrong password, altered salt, altered in-range KDF parameters, altered ciphertext, or record swapped between accounts or devices all return the same opaque `DecryptionFailed` error

#### Scenario: Ciphertext swap between items is rejected by AAD
- **WHEN** a malicious or compromised server swaps the encrypted payload or wrapped DEK of Item A into Item B's database row
- **THEN** decrypting Item B MUST fail AEAD verification because Item B's `item_id` does not match the AAD bound during encryption

#### Scenario: Envelope kdf_id mismatch is rejected on open
- **WHEN** a caller attempts to open an `AccountWrap` or `SealedSessionBlob` carrying `kdf_id = 1`, or a `DeviceUnlockRecord` carrying `kdf_id = 0`
- **THEN** `open` MUST reject the record before decryption (and before running Argon2id) with a typed error

### Requirement: Canonical Master Password Normalization
`oriel-crypto` SHALL normalize every master password identically for OPAQUE and `DeviceUnlockRecord` via `MasterPassword`: reject empty input, inputs over 1,024 UTF-8 bytes, Unicode control characters (`Cc`), and noncharacters; map all 16 non-ASCII `Space_Separator` (`Zs`) characters to `U+0020` (RFC 8265 `OpaqueString`); and apply NFC without trimming, case folding, or silent truncation. Unassigned code points and ZWJ emoji pass through unchanged.

#### Scenario: Equivalent Unicode password forms unlock the same record
- **WHEN** a user seals a `DeviceUnlockRecord` with a master password in NFC form and unlocks it on another platform supplying the canonically equivalent NFD form or a non-ASCII `Space_Separator` character mapped to ASCII space
- **THEN** `MasterPassword` produces identical normalized bytes and unlock succeeds
- **AND** changing case or adding/removing leading or trailing ASCII spaces produces distinct bytes and fails unlock

### Requirement: Session Blob Custody and Sealed Handoff
`oriel-crypto` SHALL provide a secret-equivalent zeroizing `SessionBlob` (strictly versioned with `account_id`, `created_at_unix`, `expires_at_unix`, and `auth_epoch`, requiring platform keystore or WebCrypto wrapping before storage) and a separate `SealedSessionBlob` sealing it under a caller-supplied `WrappingKey` via `CipherEnvelope` (`kdf_id = 0`). Both `open` paths MUST verify `account_id` and `created_at_unix <= now_unix < expires_at_unix`.

#### Scenario: Expired, not-yet-valid, or cross-account session blob is rejected
- **WHEN** a caller opens a `SessionBlob` or `SealedSessionBlob` with `now_unix >= expires_at_unix`, `now_unix < created_at_unix`, or a mismatched `account_id`
- **THEN** `oriel-crypto` MUST reject the blob with `SessionExpired`, `SessionNotYetValid`, or an account/decryption error and return no key material

### Requirement: Client-Side KDF Parameter Floor Enforcement
`oriel-crypto` MUST enforce hardcoded, non-overridable minimum Argon2id floors (`m >= 32 MiB`, `t >= 3`, `p >= 1`, checked `m * t >= 128 MiB·iterations`) and upper DoS bounds (`m <= 512 MiB`, `t <= 16`, `p <= 16`) on both server-advertised OPAQUE parameters and device-local unlock records before allocating memory or executing Argon2id.

#### Scenario: Malicious server KDF downgrade or DoS cap overflow is rejected
- **WHEN** a server advertises OPAQUE KDF parameters or a hostile device record contains parameters below `oriel-crypto`'s minimum floor (e.g., `m = 1 MiB, t = 1, p = 1`) or above its upper DoS cap (e.g., `m = 1,024 MiB` or `t = 100`)
- **THEN** `oriel-crypto` MUST reject the parameters with `WeakKdfParameters` immediately without allocating memory or running Argon2id

### Requirement: Algorithm-Agile Ciphertext Headers and AAD Binding
Every `CipherEnvelope` MUST carry a versioned header (`envelope_version`, `cipher_suite_id`, `kdf_id`: `0` = random/HKDF-derived key, `1` = Argon2id) and two 24-byte nonces (`dek_nonce`, `payload_nonce`). Both AEAD calls MUST bind all header fields and `(tenant_id, item_id, field_path)` in deterministic CBOR AAD with distinct domain labels (`"pk-env-dek-v1"`, `"pk-env-payload-v1"`). Server revisions are excluded from envelope AAD; same-item rollback detection is handled at the sync layer.

#### Scenario: Algorithm-agile upgrade path and strict decoding
- **WHEN** a future `cipher_suite_id`, `envelope_version`, or `kdf_id` is encountered, or any header field, AAD component, nonce, or trailing byte is tampered with
- **THEN** existing items tagged with `envelope_version = 1, cipher_suite_id = 1` continue decrypting without migration breakage, unknown suite/version/KDF IDs return typed errors (`UnsupportedCipherSuite`, `UnsupportedEnvelopeVersion`, `UnsupportedKdf`), and any tampering or trailing data is rejected

### Requirement: Key Memory Hygiene and Zeroization
All secret key buffers, unwrapped item DEKs, plaintext password strings, and session keys in `oriel-crypto` MUST implement `ZeroizeOnDrop` (`zeroize` / `secrecy`) and MUST NOT implement `Debug` or `Display` printing raw bytes. On native targets, long-lived session key arenas SHALL request OS memory locking (`mlock` / `VirtualLock`) with graceful warning telemetry if OS rlimits disallow locking.

#### Scenario: Lock clears active key material
- **WHEN** a caller invokes `lock(session_handle)` or drops the session struct
- **THEN** the underlying `UserKey`, derived subkeys, and cached collection keys are overwritten with zeros in memory and subsequent decrypt calls with the invalidated handle return `SessionLocked`
