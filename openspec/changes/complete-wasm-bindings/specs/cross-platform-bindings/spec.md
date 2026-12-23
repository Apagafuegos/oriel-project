## MODIFIED Requirements

### Requirement: WASM Async Vault Operations
`oriel-wasm` SHALL expose async Promise-returning functions for expensive operations (`unlock_with_password`, `create_unlock_record`, `opaque_register_start/finish`, `opaque_login_start/finish/confirm`, `unlock_with_account_wrap`, bulk `decrypt_item_summaries`, and Bitwarden JSON/CSV import). Each call runs on the calling thread, so callers MUST split bulk work into chunks to keep a service worker responsive. A bulk call MUST return the good items and name the ones that failed.

#### Scenario: Service worker OPAQUE login and bulk decrypt complete without OOM
- **WHEN** `opaque_login_start/finish/confirm`, `unlock_with_account_wrap` and bulk vault summary decryption run inside a headless Chromium MV3 service worker via `@oriel/core-wasm`
- **THEN** the async unlock promise resolves cleanly with an opaque `SessionHandle` and zero raw key export

#### Scenario: One damaged item
- **WHEN** one of 100 envelopes passed to `decrypt_item_summaries` is damaged
- **THEN** 99 summaries are returned and the damaged item is named

### Requirement: WASM Synchronous Crypto, Domain, and Noise Bridge API
`oriel-wasm` SHALL expose synchronous `Uint8Array` functions for `encrypt_item`, `update_item`, `decrypt_item`, `decrypt_item_field`, `decrypt_text`, `match_uris`, `registrable_domain`, `totp_now`, `generate_*`, `strength`, `hmac_domain_index`, `webauthn_*`, `verify_agent_grant`, and end-to-end Noise-XX bridge operations (`bridge_identity_*`, `bridge_handshake_start`, `bridge_handshake_finish`, `bridge_seal`, `bridge_open`, `bridge_fingerprint`, `bridge_peer_identity`, `bridge_encode`, `bridge_decode`, `bridge_close`).

#### Scenario: Extension saves an item and verifies an agent grant inside WASM
- **WHEN** the browser extension calls `encrypt_item`, `verify_agent_grant`, and `bridge_open` through `@oriel/core-wasm`
- **THEN** every operation completes synchronously inside WASM linear memory using the opaque `SessionHandle`

## ADDED Requirements

### Requirement: Login Secrets Stay Inside WASM
Pending OPAQUE states, the export key and the account's private keys SHALL be reachable from JavaScript only through single-use handles. The vault key of a login MUST become usable only after the server's confirmation was verified.

#### Scenario: Server confirmation is wrong
- **WHEN** `opaque_login_confirm` receives a message that the server of this login did not make
- **THEN** it fails, the pending login is wiped, and no session can be opened from it

#### Scenario: Second factor between login and unlock
- **WHEN** the server asks for a second factor after `opaque_login_confirm`
- **THEN** the login handle stays valid, and `unlock_with_account_wrap` opens the session once the account wrap arrives

### Requirement: Passkey Private Keys Stay Inside WASM
`webauthn_create` SHALL return the new passkey only inside the encrypted item, and `webauthn_get` SHALL sign from the encrypted item. `webauthn_list` MUST omit private keys. `decrypt_item` MUST return passkeys with an empty private key, `update_item` MUST restore the keys from the previous envelope, and `encrypt_item` MUST refuse an item with an empty one.

#### Scenario: Create and use a passkey
- **WHEN** the extension creates a passkey and later signs with it
- **THEN** no value that JavaScript receives contains the private key, and an independent verifier accepts both results

#### Scenario: Edit a login that has a passkey
- **WHEN** an item from `decrypt_item` is changed and saved with `update_item`
- **THEN** the passkey still signs, although JavaScript never held its key

### Requirement: Verified WASM Package
Every `oriel-core` release SHALL contain `@oriel/core-wasm` as a file with its SHA-256. CI MUST run the canonical vectors against the optimized package, except those that start from a given vault key, which the package does not accept. The optimized file MUST stay under 900,000 bytes with gzip.

#### Scenario: Extension pins the package
- **WHEN** `oriel-extension` installs `@oriel/core-wasm`
- **THEN** the file matches the checksum of the `oriel-core` release

### Requirement: Public Suffix Rules
`registrable_domain` SHALL follow the algorithm of the Public Suffix List on every platform. A host that only a wildcard rule makes a public suffix MUST have no registrable domain, also when longer rules exist below it.

#### Scenario: Wildcard with longer rules below it
- **WHEN** the list has `*.run.app` and `*.mtls.run.app`, and the host is `mtls.run.app`
- **THEN** there is no registrable domain, and the host does not match a login saved for another site under `run.app`
