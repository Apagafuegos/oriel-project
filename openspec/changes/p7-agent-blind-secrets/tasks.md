# Tasks

> **Delegation Rule:** Backend Master (`antigravity/gemini-4-neon`) implements all `[MASTER-ONLY]` tasks directly and delegates `[DELEGATE: pi-deepseek]` tasks to `pi/fireworks/accounts/fireworks/routers/deepseek-flash-latest` (with Frontend Master `claudeAgent/claude-opus-5-5` owning the `oriel-desktop`/`oriel-extension` browser-fill integration tasks). **Every DeepSeek prompt MUST begin with:** `"Don't overthink too much. Do exactly this bounded task, then stop."`

## 1. Repository Scaffold, CLI & `rmcp` Server Core

- [ ] 1.1 [MASTER-ONLY] Initialize `oriel-agent` Rust repo with `clap` CLI (`oriel`), official `rmcp` MCP server (`stdio` + authenticated `streamable-http`), `oriel-core` (`oriel-domain` + `oriel-ipc-proto`) dependency, and Noise-XX hybrid IPC client to `oriel-desktop`. Verify: `cargo test && cargo clippy -- -D warnings`.
- [ ] 1.2 [MASTER-ONLY] Implement hybrid `Ed25519 + ML-DSA-65` agent principal enrollment (`oriel agent enroll`), signed `AgentGrant` verification, GRL revocation client (fail-closed on expired lease), and HITL desktop approval request handshake. Verify: `cargo test -- auth policy revocation`.

## 2. Opaque Handles & Blind Secret Generation

- [ ] 2.1 [DELEGATE: pi-deepseek] Implement `list_secret_handles` and `get_secret_metadata` MCP tools + CLI commands with strict non-secret DTO serialization and regression tests asserting zero secret fields in JSON output. Verify: `cargo test -- handles`.
- [ ] 2.2 [MASTER-ONLY] Implement `generate_and_store_secret` (passwords, passphrases, API tokens, Ed25519 SSH keypairs) delegating generation and encrypted storage to `oriel-desktop`/`oriel-core` and returning only `pk_ref` handles (plus SSH public key/fingerprint). Verify: `cargo test -- blind_generate`.

## 3. Domain-Bound Blind HTTP Proxy & Streaming Redactor

- [ ] 3.1 [MASTER-ONLY] Implement the Streaming Multi-Encoding Redactor (`aho-corasick` DFA over raw, URL-encoded, Base64/Base64URL, shifted Basic-Auth Base64, hex, JSON-escaped, HTML-escaped variants) with sliding chunk-boundary overlap and `gzip`/`deflate`/`br` decompression. Verify: `cargo test -- redactor`.
- [ ] 3.2 [MASTER-ONLY] Implement `blind_http_request` placeholder parser (`{{pk_ref:<id>:<field>}}` + first-class `basic`/`bearer` auth bindings), strict `allowed_domains` + HTTPS validation, DNS-pinned SSRF private-IP blocklist, redirect host re-validation, and zeroized secret lifecycle. Verify: `cargo test -- blind_http`.
- [ ] 3.3 [DELEGATE: pi-deepseek] Build comprehensive adversarial red-team test suite for `blind_http_request` and redactor (echoed raw/Base64/URL/hex secrets, split across 1-byte TCP chunks, gzipped echo, open redirect to `evil.example`, DNS rebinding / `169.254.169.254` SSRF). Verify: `cargo test --test redteam_http`.

## 4. Blind Subprocess Runner, Browser Fill & Audit Trail

- [ ] 4.1 [MASTER-ONLY] Implement `oriel run` and MCP `blind_exec` with strict per-grant binary/subcommand allowlist (explicitly blocking `sh`/`bash`/`python`/`node`/etc. in agent mode), env and sealed `memfd`/tmpfs FD injection, and streaming stdout/stderr multi-encoding redaction. Verify: `cargo test -- blind_exec`.
- [ ] 4.2 [MASTER-ONLY] Implement `browser_fill_credential` MCP tool dispatching signed `agent/fill` grants to `oriel-desktop` → `oriel-nm-host` → `oriel-extension` with end-to-end integration tests verifying origin enforcement and zero secret echo. Verify: `cargo test -- browser_fill`.
- [ ] 4.3 [DELEGATE: pi-deepseek] Implement tamper-evident metadata-only audit event writer (syncing to `oriel-store` and `oriel-server` `/api/v1/agents/audit`) and headless `oriel-vaultd` automation daemon mode with scoped sub-vault unlock. Verify: `cargo test -- audit vaultd`.
- [ ] 4.4 [DELEGATE: pi-deepseek] Package static `oriel` CLI/MCP release binaries (`x86_64`/`aarch64` Linux, macOS, Windows), MCP host setup examples (`claude_desktop_config.json`, T3 Code, Cursor), and threat-model operator guide. Verify: `cargo build --release && ./target/release/pk --help`.
