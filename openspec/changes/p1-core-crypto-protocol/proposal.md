# Proposal

## Why

Password Keeper (`pk`) requires a single, audited, zero-knowledge, post-quantum cryptographic and domain foundation shared across every platform (self-hosted server, Chromium/Firefox/Safari browser extensions via WASM, native GPUI desktop app, Android/iOS mobile apps via UniFFI, and the blind-secret AI agent runtime). Duplicating cryptography, URI/PSL matching, WebAuthn authenticator logic, Bitwarden import parsing, or encrypted local storage across languages causes subtle security divergences and maintenance drag.

## What Changes

Introduce the **`pk-core`** repository (Priority 1, owned by Backend Master `antigravity/gemini-4-neon`): a pure-Rust Cargo workspace (library crates only — not a multi-product monorepo) delivering:
- Hybrid post-quantum zero-knowledge cryptography (`pk-crypto`): X-Wing (`X25519 + ML-KEM-768`), hybrid `ML-DSA-65 + Ed25519` signatures, hybrid `OPAQUE + ML-KEM-768` authentication, Argon2id KDF, XChaCha20-Poly1305 AEAD envelope encryption, and `mlock`/zeroize memory hygiene.
- Complete Bitwarden-parity vault domain model and logic (`pk-domain`): Login, Passkey/FIDO2, API Key, Payment Card, Identity, Secure Note, SSH Key, TOTP/HOTP, Custom Fields, Attachments, Folders, Collections, Tags, Trash, Password History, Send, URI/PSL matching engine, WebAuthn authenticator, password/passphrase generator & strength analyzer, Bitwarden JSON/CSV importer, `hmac_domain_index`, and agent opaque handle / signed grant primitives.
- Shared encrypted local store & sync engine (`pk-store`, native-only): `rusqlite` + SQLCipher, O(1) HMAC domain index queries, delta-sync state machine, and append-only audit log.
- Authenticated IPC protocol crate (`pk-ipc-proto`): Noise-XX hybrid (`X25519 + ML-KEM-768`) channel and `postcard` message schemas for Desktop ↔ Native Messaging Host ↔ Agent.
- Cross-platform bindings (`pk-wasm` → `@pk/core-wasm` npm package `<900 KB` gzipped; `pk-uniffi` → Android AAR + Apple `PkCore.xcframework`).

**Out of scope / deferred:** Server HTTP/DB hosting (`p2-self-hosted-server`), browser/desktop/mobile UI (`p3`–`p6`), full blind HTTP/subprocess proxy execution (`p7-agent-blind-secrets`), and FIDO Credential Exchange Format (CXF) import/export (planned for v1.1).

## Capabilities

### New Capabilities
- `pq-zero-knowledge-crypto`: Hybrid post-quantum cryptography (X-Wing, ML-DSA-65+Ed25519, OPAQUE+ML-KEM-768, Argon2id, XChaCha20-Poly1305) with zeroize/mlock memory protection and algorithm-agile ciphertext headers.
- `vault-domain-and-matching`: Bitwarden-parity vault item models, URI matching with bundled Public Suffix List and equivalent domains, TOTP/HOTP, WebAuthn passkey authenticator, password/passphrase generator, strength estimator, and Bitwarden JSON/CSV importer.
- `encrypted-local-store-and-ipc`: Shared native Rust `pk-store` (SQLCipher, HMAC eTLD+1 domain index, delta sync state machine, append-only audit log) and `pk-ipc-proto` (Noise-XX hybrid channel + agent capability grant primitives).
- `cross-platform-bindings`: Opaque-handle `@pk/core-wasm` WebAssembly binding (`<900 KB` gzipped) and UniFFI bindings (`pk-core-android` AAR + `PkCore.xcframework`) enforcing zero raw key leakage across FFI boundaries.

### Modified Capabilities

## Impact

- Target repository: **`pk-core`** (new independent Rust repository).
- Publishes versioned Rust crates (`pk-crypto`, `pk-domain`, `pk-store`, `pk-ipc-proto`), npm package `@pk/core-wasm`, Android Maven AAR `pk-core-android`, and Swift Package `PkCore.xcframework`.
- Blocks all downstream repositories (`pk-server`, `pk-extension`, `pk-desktop`, `pk-mobile-android`, `pk-apple`, `pk-agent`) until Milestone M1.4 exit gate passes.
