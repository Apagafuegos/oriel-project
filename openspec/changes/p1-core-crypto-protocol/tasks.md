# Tasks

> **Delegation Rule:** Backend Master (`antigravity/gemini-4-neon`) implements all `[MASTER-ONLY]` tasks directly and delegates `[DELEGATE: pi-deepseek]` tasks to `pi/fireworks/accounts/fireworks/routers/deepseek-flash-latest`. **Every DeepSeek prompt MUST begin with:** `"Don't overthink too much. Do exactly this bounded task, then stop."`

## 1. Workspace Scaffold & CI Foundations

- [x] 1.1 [MASTER-ONLY] Initialize `pk-core` repository, Cargo workspace (`pk-crypto`, `pk-domain`, `pk-store`, `pk-ipc-proto`, `pk-wasm`, `pk-uniffi`), pinned `rust-toolchain.toml`, `deny.toml` (`cargo-deny` + `cargo-audit`), and GitHub Actions CI matrix. Verify: `cargo check --workspace && cargo clippy --workspace -- -D warnings`.

## 2. Post-Quantum Zero-Knowledge Crypto (`pk-crypto`)

- [x] 2.1 [MASTER-ONLY] Implement key types, `ZeroizeOnDrop` wrappers, native `mlock`/`VirtualLock` key arena, and `CipherEnvelope` (XChaCha20-Poly1305, separate `dek_nonce`/`payload_nonce`, `envelope_version`/`cipher_suite_id`/`kdf_id` header, dual domain-separated canonical CBOR AADs) in `crates/pk-crypto`. Verify: `cargo test -p pk-crypto`.
- [x] 2.2 [MASTER-ONLY] Implement hybrid X-Wing (`X25519 + ML-KEM-768`) KEM wrapper and dual `Ed25519 + ML-DSA-65` hybrid signature API with NIST FIPS 203/204 KAT vectors. Verify: `cargo test -p pk-crypto -- hybrid`.
- [x] 2.3a [MASTER-ONLY] Implement `MasterPassword` normalization (RFC 8265 `OpaqueString` NFC + non-ASCII space mapping), `KdfParams` with canonical encoding and hardcoded minimum-floor / DoS-cap enforcement, memory-zeroizing `Argon2id` KDF (`argon2` 0.6.0), typed `UserKey` HKDF-SHA-512 subkeys, dual `UserKey` wraps (`AccountWrap` + `DeviceUnlockRecord`), and `SessionBlob` / `SealedSessionBlob` with independent golden vectors. Verify: `cargo test -p pk-crypto`.
- [x] 2.3b [MASTER-ONLY] Implement hybrid `OPAQUE + ML-KEM-768` registration/login state machines (`opaque-ke` 4.0.1 with custom `Ksf` over 2.3a's `Argon2id`, transcript-bound HKDF-SHA-512 combiner, mutual key confirmation, and fake records for unknown accounts) producing `OpaqueExportKey`. Verify: `cargo test -p pk-crypto -- opaque`.
- [x] 2.4 [DELEGATE: pi-deepseek] Add comprehensive property-based and negative tamper tests (AAD mismatch, truncated nonce, corrupted ML-KEM ciphertext, partial hybrid signature forgery, zeroize drop assertions) in `crates/pk-crypto/tests/`. Verify: `cargo test -p pk-crypto && cargo clippy -p pk-crypto -- -D warnings`.

## 3. Vault Domain, Matching, WebAuthn & Importer (`pk-domain`)

- [x] 3.1 [DELEGATE: pi-deepseek] Define versioned Bitwarden-parity vault domain structs (all items carrying a client-incremented `item_version`; `Login`, `ApiKey`, `PaymentCard`, `Identity`, `SecureNote`, `SshKey`, `CustomField`, `Attachment`, `Folder`, `Collection`, `Send`, `ItemSummary`) with unknown-field preservation and round-trip serde tests. Verify: `cargo test -p pk-domain -- models`.
- [x] 3.2a [DELEGATE: pi-deepseek] Implement the bundled PSL `registrable_domain` (private suffixes, unknown-TLD handling, `None` for public suffixes, debug-only `pk.test` test override hook), `parse_uri` host/port/`androidapp://` package parsing, and built-in + custom `EquivalentDomains` with a golden table pinned to Bitwarden's `StaticStore.cs`. Verify: `cargo test -p pk-domain -- uri`.
- [x] 3.2b [DELEGATE: pi-deepseek] Implement `match_uris` (all 6 Bitwarden rules + `androidapp://` + equivalent domains + `scheme_downgrade`/`exact_host_match` flags, unknown rule treated as `Never`) and ReDoS-safe regex tests. Verify: `cargo test -p pk-domain -- uri`.
- [ ] 3.3a [DELEGATE: pi-deepseek] Implement RFC 4226 HOTP, RFC 6238 TOTP (`SHA1`/`SHA256`/`SHA512`, 6–8 digits, configurable period), `otpauth://` and bare Base32 parsing, and RFC 4226/6238 test vectors in `crates/pk-domain/src/totp/`. Verify: `cargo test -p pk-domain -- totp`.
- [ ] 3.3b [DELEGATE: pi-deepseek] Implement CSPRNG password generator, EFF Large Wordlist (7,776 words) diceware passphrase generator, and Apple/W3C `passwordrules` parser/generator in `crates/pk-domain/src/generator/`. Verify: `cargo test -p pk-domain -- generator`.
- [ ] 3.3c [DELEGATE: pi-deepseek] Implement WASM-compact pure-Rust `zxcvbn`-algorithm password strength analyzer (user-input dictionary with l33t/reverse penalties, bundled common passwords + EFF wordlist reuse, spatial/repeat/sequence/date matchers, DP minimum-guess solver, typed feedback) in `crates/pk-domain/src/strength/`. Verify: `cargo test -p pk-domain -- strength`.
- [ ] 3.4 [MASTER-ONLY] Implement synced WebAuthn passkey authenticator (`webauthn_create`, `webauthn_get`, `ES256`/`EdDSA`, PSL `rpId` checks, CBOR `authenticatorData` with `UP|BE|BS` + explicit `user_verified: bool` controlling `UV`, `signCount = 0`). Verify: `cargo test -p pk-domain -- webauthn`.
- [ ] 3.5 [DELEGATE: pi-deepseek] Implement Bitwarden JSON (unencrypted & encrypted, including `fido2Credentials` and `sshKey`) and CSV importers with fixture tests and warning reporting. Verify: `cargo test -p pk-domain -- import`.
- [ ] 3.6 [MASTER-ONLY] Implement `hmac_domain_index`, canonical `SecretHandle` (`pk_ref:<ulid>`), `AgentGrant`, and hybrid-signed grant policy evaluator (replay and max-use checks keyed on grant ID, not signature bytes). Verify: `cargo test -p pk-domain -- agent`.

## 4. Encrypted Local Store & IPC Protocol (`pk-store`, `pk-ipc-proto`)

- [ ] 4.1 [MASTER-ONLY] Implement `pk-store` SQLCipher connection lifecycle (`HKDF("pk-local-db")` key derivation, lock/zeroize), schema migrations, item CRUD, and `domain_hmac` indexed lookup (`find_items_by_etld1`). Verify: `cargo test -p pk-store`.
- [ ] 4.2 [DELEGATE: pi-deepseek] Implement `pk-store` deterministic delta-sync state machine (conflict copy preservation on `server_revision > base_revision`, `RollbackDetected` when `item_version` goes backwards) and SHA-512 hash-chained append-only audit log with tamper-detection tests. Verify: `cargo test -p pk-store -- sync audit`.
- [ ] 4.3 [MASTER-ONLY] Implement `pk-ipc-proto` versioned `postcard` envelopes (`bridge/hello`, `unlock/request`, `lock/broadcast`, `fill/open`, canonical `agent/fill` with `filled_field_kinds`, `vault/changed`) and end-to-end Noise-XX hybrid (`X25519 + ML-KEM-768`) handshake with 5-word pairing fingerprint derivation (usable on native and WASM). Verify: `cargo test -p pk-ipc-proto`.

## 5. Cross-Platform Bindings (`pk-wasm`, `pk-uniffi`)

- [ ] 5.1 [MASTER-ONLY] Implement `pk-wasm` opaque `SessionHandle(u32)` store and JS/TS API (`opaque_register_*`, `opaque_login_*`, `unlock_with_password`, `unlock_with_session_blob`, `export_session_blob`, `encrypt_item`, `decrypt_item_summaries`, `decrypt_item_field`, `match_uris`, `registrable_domain`, `totp_now`, `generate_*`, `strength`, `import_bitwarden_*`, `hmac_domain_index`, `webauthn_*`, `verify_agent_grant`, `bridge_*`, `lock`) with release size optimization (`opt-level="z"`, `wasm-opt -Oz`, SIMD128). Verify: `wasm-pack test --headless --chrome crates/pk-wasm` and confirm gzipped `.wasm <= 900 KB`.
- [ ] 5.2 [MASTER-ONLY] Implement `pk-uniffi` proc-macro facade wrapping `pk-crypto`, `pk-domain`, and async `pk-store` for Android (`pk-core-android` AAR) and Apple (`PkCore.xcframework`). Verify: `cargo test -p pk-uniffi` and CI cross-compile for `aarch64-linux-android` and `aarch64-apple-ios`.
- [ ] 5.3 [DELEGATE: pi-deepseek] Build canonical cross-platform test-vector runner verifying byte-for-byte parity across native Rust, `@pk/core-wasm`, Kotlin UniFFI, and Swift UniFFI. Verify: `cargo test --workspace && npm --prefix bindings/wasm test`.
