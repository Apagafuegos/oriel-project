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
`pk-crypto` SHALL implement asymmetric password-authenticated key exchange using `opaque-ke` (RFC 9807) combined with an ephemeral `ML-KEM-768` key exchange via `HKDF-SHA-512` so that the master password never leaves the client, server database leaks resist pre-computation attacks, and harvested network handshakes resist future quantum decryption.

#### Scenario: Registration and login without exposing master password
- **WHEN** a client registers and subsequently logs in with a master password
- **THEN** the registration upload and login messages contain zero plaintext password bytes and zero static password hashes
- **AND** both client and server derive an identical mutually authenticated session key while only the client derives the `export_key` used to unwrap the vault key

#### Scenario: Rogue server detection via mutual authentication
- **WHEN** an attacker server without the user's genuine OPAQUE registration record responds to a client login start message
- **THEN** the client login finish step MUST fail authentication before sending any vault payload or session confirmation

### Requirement: Key Hierarchy and Per-Item Envelope Encryption
`pk-crypto` SHALL derive a Master Unlock Key via Argon2id (default `m = 64 MiB, t = 3, p = 4`, plus a `<= 48 MiB` constrained-device profile) combined with the OPAQUE `export_key`, unwrapping a random 256-bit `UserKey`. Each vault item MUST be encrypted with its own random 256-bit Item DEK wrapped under `UserKey` (or Collection Key) using `XChaCha20-Poly1305` (192-bit random nonces).

#### Scenario: Ciphertext swap between items is rejected by AAD
- **WHEN** a malicious or compromised server swaps the encrypted payload of Item A into Item B's database row
- **THEN** decrypting Item B MUST fail AEAD verification because Item B's `item_id` does not match the AAD bound during encryption

### Requirement: Algorithm-Agile Ciphertext Headers and AAD Binding
Every ciphertext envelope MUST carry an explicit versioned header (`envelope_version`, `cipher_suite_id`, `kdf_id`) authenticated via AEAD Associated Data (AAD) bound to `(tenant_id, item_id, revision_or_field_path)` so future cryptographic suites can be rolled out without breaking existing vaults.

#### Scenario: Algorithm-agile upgrade path
- **WHEN** a future `cipher_suite_id` is introduced for newly created or rotated items
- **THEN** existing items tagged with `cipher_suite_id = 1` (`XChaCha20-Poly1305` + `X-Wing`) continue decrypting without migration breakage while unknown future suite IDs return a typed `UnsupportedCipherSuite` error

### Requirement: Key Memory Hygiene and Zeroization
All secret key buffers, unwrapped item DEKs, plaintext password strings, and session keys in `pk-crypto` MUST implement `ZeroizeOnDrop` (`zeroize` / `secrecy`) and MUST NOT implement `Debug` or `Display` printing raw bytes. On native targets, long-lived session key arenas SHALL request OS memory locking (`mlock` / `VirtualLock`) with graceful warning telemetry if OS rlimits disallow locking.

#### Scenario: Lock clears active key material
- **WHEN** a caller invokes `lock(session_handle)` or drops the session struct
- **THEN** the underlying `UserKey`, derived subkeys, and cached collection keys are overwritten with zeros in memory and subsequent decrypt calls with the invalidated handle return `SessionLocked`
