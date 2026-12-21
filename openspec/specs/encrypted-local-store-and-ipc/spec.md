# encrypted-local-store-and-ipc Specification

## Purpose
Define the shared native encrypted SQLCipher local store, delta-sync state machine, append-only audit log (`pk-store`), and Noise-XX hybrid IPC protocol (`pk-ipc-proto`) shared by desktop, mobile, and agent runtimes.

## Requirements

### Requirement: Encrypted Local Vault Store with O(1) Domain Lookup
`pk-store` (native targets only, excluded from WASM) SHALL persist encrypted vault items, folders, collections, sync cursors, and local audit entries inside a `rusqlite` SQLCipher database whose database key is derived via `HKDF-SHA-512(UserKey, "pk-local-db")`. Items MUST remain individually AEAD-encrypted inside SQLCipher (defense-in-depth), and a blind index table keyed by `hmac_domain_index(etld1)` SHALL allow querying matching item IDs without decrypting unrelated vault entries.

#### Scenario: Constrained extension queries domain matches without full-vault decrypt
- **WHEN** an unlocked session queries `find_items_by_etld1("github.com")` on a vault containing 5,000 items
- **THEN** `pk-store` retrieves only the matching rows via the indexed `domain_hmac` column and decrypts only those items, keeping heap allocation bounded for mobile AutoFill extensions

#### Scenario: Locked store refuses all queries
- **WHEN** `lock()` is called on `pk-store`
- **THEN** the SQLCipher connection is closed, the derived DB key is zeroized, and subsequent read/write calls fail with `StoreLocked`

### Requirement: Deterministic Delta Sync State Machine
`pk-store` SHALL track a monotonic `last_revision_id` and per-item `local_dirty` / `base_revision` metadata to support offline edits and deterministic conflict resolution (`server_revision > base_revision` preserves the conflicting local version as a flagged conflict copy rather than silently overwriting user data).

#### Scenario: Concurrent offline edits never cause silent data loss
- **WHEN** two offline devices edit the same login item and both subsequently sync with `pk-server`
- **THEN** the second device detects `server_revision > base_revision`, saves a clearly labeled conflict copy containing its local edits, and surfaces the conflict flag to the client UI

### Requirement: Same-Item Rollback Detection
Every encrypted item payload SHALL carry an `item_version` that the client increments on each edit. `pk-store` SHALL record the highest `(server_revision, item_version)` it has accepted per item and MUST NOT silently replace an item with an older version. A device with no earlier state for an item cannot detect a rollback, and clients MUST NOT claim otherwise.

#### Scenario: Server replays an older ciphertext
- **WHEN** a sync response delivers a validly encrypted item whose decrypted `item_version` is lower than the highest version `pk-store` has accepted for that item
- **THEN** `pk-store` keeps the newer local item, returns a typed `RollbackDetected` result, and records the event in the audit log

### Requirement: Append-Only Tamper-Evident Local Audit Log
`pk-store` SHALL maintain an append-only local audit log (recording unlock events, export/import events, SSH agent signatures, and agent blind-secret executions) chained with SHA-512 hash links (`entry_hash = SHA512(prev_hash || canonical_entry)`) and NEVER storing plaintext secrets.

#### Scenario: Audit log rejects plaintext secret fields and detects tampering
- **WHEN** an audit event is recorded for an agent or SSH operation
- **THEN** only metadata (timestamp, principal ID, `pk_ref` handle, target host/operation, decision) is stored and `verify_audit_chain()` detects any modified or deleted historical row

### Requirement: End-to-End Noise-XX Hybrid Authenticated IPC Channel
`pk-ipc-proto` SHALL define versioned (`v: u16`) `postcard`-serialized IPC envelopes (`bridge/hello`, `unlock/request`, `lock/broadcast`, `vault/changed`, `fill/open`, and canonical `agent/fill` request/result using `filled_field_kinds`) and a Noise-XX-style handshake augmented with X-Wing (`X25519 + ML-KEM-768`) terminating end-to-end between `pk-desktop` and `pk-extension` (or `pk-agent`), while `pk-nm-host` relays ciphertext frames blindly without seeing unlocked session keys.

#### Scenario: Native messaging relay cannot read session key payloads
- **WHEN** `pk-desktop` sends an unlocked session blob to `pk-extension` across `pk-nm-host`
- **THEN** `pk-nm-host` forwards only Noise-XX hybrid ciphertext frames and the 5-word pairing fingerprint binds `pk-desktop` directly to `pk-extension`'s WASM identity key

#### Scenario: Unpaired local process cannot invoke desktop IPC methods
- **WHEN** an unknown local process connects to the desktop IPC socket and sends an `unlock/request` or `agent/fill` frame without completing hybrid pairing with a pinned peer public key
- **THEN** the IPC server MUST close the connection immediately with `UntrustedPeer`
