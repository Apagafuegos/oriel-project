# Spec Delta

## Purpose
Define the post-quantum hybrid zero-knowledge cryptographic primitives, key hierarchy, envelope encryption format, and memory hygiene invariants for `pk-crypto` inside `pk-core`.

## ADDED Requirements

### Requirement: Hybrid Post-Quantum Key Encapsulation and Signatures
`pk-crypto` SHALL implement hybrid classical + post-quantum asymmetric primitives so vault confidentiality and authenticity remain secure if either classical or lattice assumptions fail. Key encapsulation MUST use X-Wing (`X25519 + ML-KEM-768`, FIPS 203), and digital signatures MUST use dual `Ed25519 + ML-DSA-65` (FIPS 204) verification where both signatures MUST verify for acceptance.

#### Scenario: Hybrid key encapsulation round-trip
- **WHEN** a sender encapsulates a shared secret to a recipient's X-Wing public key (e.g., for organization collection sharing or IPC pairing)
- **THEN** decapsulation with the recipient's X-Wing secret key produces the identical 32-byte shared secret
- **AND** tampering with either the X25519 ephemeral share or the ML-KEM-768 ciphertext causes decapsulation to derive an unrelated secret and subsequent AEAD authentication to fail

#### Scenario: Hybrid signature verification rejects partial forgery
- **WHEN** a signed payload (agent capability grant or organization trust chain) has a valid Ed25519 signature but an altered ML-DSA-65 signature (or vice versa)
- **THEN** `verify_hybrid_signature` MUST return an authentication error and reject the payload

### Requirement: Zero-Knowledge Hybrid OPAQUE Authentication
`pk-crypto` SHALL combine `opaque-ke` (RFC 9807) with a client-generated ephemeral `ML-KEM-768` exchange (`mlkem_ek` in `HybridLoginStart`, `mlkem_ct` in `HybridLoginResponse`) via `HKDF-SHA-512` binding `(account_id, kdf_params, ke1, mlkem_ek, ke2, mlkem_ct, ke3)` and mutual key confirmation (`client_confirm`, `server_confirm`). Master passwords MUST never leave the client; outer PQ TLS protects the classical Ristretto255 OPRF transcript on the wire.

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
`pk-crypto` SHALL protect a random 256-bit `UserKey` via two independent wraps: a server-stored Account Wrap under `HKDF-SHA-512(export_key, "pk-account-wrap-v1" || account_id)` using fixed per-account OPAQUE KDF parameters, and a local-only Device-Local Unlock Record under per-device `Argon2id` for offline unlock. Each item MUST use a random 256-bit DEK wrapped and encrypted with `XChaCha20-Poly1305` using separate 192-bit OS CSPRNG nonces (`dek_nonce`, `payload_nonce`).

#### Scenario: Offline unlock succeeds using device-local unlock record
- **WHEN** a previously logged-in desktop or mobile client is offline and the user enters their master password
- **THEN** `pk-crypto` derives `LocalUnlockKey` using the device-local record's salt and parameters, unwraps `UserKey` without contacting the server or needing an OPAQUE `export_key`, and decrypts local vault items

#### Scenario: Ciphertext swap between items is rejected by AAD
- **WHEN** a malicious or compromised server swaps the encrypted payload or wrapped DEK of Item A into Item B's database row
- **THEN** decrypting Item B MUST fail AEAD verification because Item B's `item_id` does not match the AAD bound during encryption

### Requirement: Client-Side KDF Parameter Floor Enforcement
`pk-crypto` MUST enforce hardcoded, non-overridable minimum Argon2id floors (`m >= 32 MiB`, `t >= 3`, `p >= 1`, `m * t >= 128 MiB·iterations`) and upper DoS bounds on both server-advertised OPAQUE parameters and device-local unlock records before executing Argon2id.

#### Scenario: Malicious server KDF downgrade is rejected
- **WHEN** a server advertises OPAQUE KDF parameters below `pk-crypto`'s minimum floor (e.g., `m = 1 MiB, t = 1, p = 1`)
- **THEN** `pk-crypto` MUST reject the login attempt with `WeakKdfParameters` before running Argon2id

### Requirement: Algorithm-Agile Ciphertext Headers and AAD Binding
Every `CipherEnvelope` MUST carry a versioned header (`envelope_version`, `cipher_suite_id`, `kdf_id`: `0` = random/HKDF-derived key, `1` = Argon2id) and two 24-byte nonces (`dek_nonce`, `payload_nonce`). Both AEAD calls MUST bind all header fields and `(tenant_id, item_id, field_path)` in deterministic CBOR AAD with distinct domain labels (`"pk-env-dek-v1"`, `"pk-env-payload-v1"`). Server revisions are excluded from envelope AAD; same-item rollback detection is handled at the sync layer.

#### Scenario: Algorithm-agile upgrade path and strict decoding
- **WHEN** a future `cipher_suite_id`, `envelope_version`, or `kdf_id` is encountered, or any header field, AAD component, nonce, or trailing byte is tampered with
- **THEN** existing items tagged with `envelope_version = 1, cipher_suite_id = 1` continue decrypting without migration breakage, unknown suite/version/KDF IDs return typed errors (`UnsupportedCipherSuite`, `UnsupportedEnvelopeVersion`, `UnsupportedKdf`), and any tampering or trailing data is rejected

### Requirement: Key Memory Hygiene and Zeroization
All secret key buffers, unwrapped item DEKs, plaintext password strings, and session keys in `pk-crypto` MUST implement `ZeroizeOnDrop` (`zeroize` / `secrecy`) and MUST NOT implement `Debug` or `Display` printing raw bytes. On native targets, long-lived session key arenas SHALL request OS memory locking (`mlock` / `VirtualLock`) with graceful warning telemetry if OS rlimits disallow locking.

#### Scenario: Lock clears active key material
- **WHEN** a caller invokes `lock(session_handle)` or drops the session struct
- **THEN** the underlying `UserKey`, derived subkeys, and cached collection keys are overwritten with zeros in memory and subsequent decrypt calls with the invalidated handle return `SessionLocked`
