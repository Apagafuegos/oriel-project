# Proposal

## Why

AI coding agents and autonomous workflows increasingly need to authenticate against APIs, Git remotes, cloud providers, databases, and web apps — and even provision new credentials or rotate passwords. Standard MCP servers and CLI tools either leak plaintext secrets into `.mcp.json`/environment files or pass raw tokens into the LLM context window, exposing every credential to prompt injection, provider telemetry, and chat-history exfiltration. Oriel (`oriel`) needs a **Zero-Exposure ("Hidden-but-Usable") Blind Secret Protocol** so agents can discover, generate, and *use* credentials while making it architecturally impossible for the LLM to read the secret value.

## What Changes

Introduce the **`oriel-agent`** repository (Priority 7 — developed LAST after `p1`–`p6` are complete; scaffolding already prepared in `p1`, `p2`, `p4`, and `p5`), owned jointly by Backend Master (`antigravity/gemini-4-neon` for core proxy/CLI/MCP/redactor/policy) and Frontend Master (`claudeAgent/claude-opus-5-5` for the browser blind-fill bridge & desktop approval UX):
- Single Rust binary (`oriel` CLI + `oriel mcp` MCP server built on the official `rmcp` SDK supporting `stdio` and `streamable-http` transports) communicating over Noise-XX hybrid IPC (`oriel-ipc-proto`) with `oriel-desktop` (or a dedicated headless agent-vault daemon).
- **Opaque Secret Handles (`pk_ref:<ulid>`)**: Agents list/search vault metadata and receive opaque handles only; no tool or CLI command in agent mode ever prints plaintext secrets.
- **Blind Secret Generation (`generate_and_store_secret`)**: Agents generate strong passwords, API tokens, or SSH keypairs inside the trusted vault boundary, bind them to explicit domains/labels, and receive only the `pk_ref` handle (plus public key for SSH).
- **Domain-Bound Blind HTTP Proxy (`blind_http_request`)**: Resolves `{{pk_ref:<id>:<field>}}` placeholders strictly inside trusted Rust memory ONLY if the target URL matches the secret's bound host/eTLD+1 allowlist (blocking SSRF and open-redirect exfiltration), executes the request, and scrubs any reflected secret (raw, URL-encoded, Base64, Base64URL, hex, JSON-escaped, across chunk boundaries) before returning the response.
- **Allowlisted Blind Subprocess Runner (`oriel run` / MCP `blind_exec`)**: Injects secrets via env var or sealed `memfd`/tmpfs file descriptor exclusively into explicitly allowlisted binaries (`git`, `gh`, `docker`, `psql`, `ssh`, etc.) with streaming stdout/stderr multi-encoding redaction — explicitly refusing arbitrary code interpreters unless overridden by an explicit human operator outside agent mode.
- **Blind Browser Fill (`browser_fill_credential`)**: Delegates an origin-bound signed `agent/fill` grant to `oriel-desktop` → `oriel-nm-host` → `oriel-extension` (`fill-and-submit` policy, visible agent-fill indicator).
- **Capability Policy, Human-in-the-Loop (HITL) Approval & Audit**: Hybrid `Ed25519 + ML-DSA-65` agent identities, scoped TTL/rate-limited grants, desktop approval prompts on first use or sensitive items, real-time Grant Revocation List checks, and hash-chained audit logs synced to `oriel-server`.

**Out of scope / deferred:** Defending against an agent granted unrestricted arbitrary-JS DOM access inside the same browser tab after fill (documented threat boundary with `fill-and-submit` mitigation) or arbitrary OS kernel root compromise on the host machine.

## Capabilities

### New Capabilities
- `opaque-handles-and-blind-generation`: Opaque `pk_ref:<ulid>` secret handles, metadata-only search, and blind password/token/SSH-key generation stored directly in the vault.
- `blind-http-proxy-and-redactor`: Domain-bound blind HTTP execution with placeholder injection, DNS-pinned SSRF/redirect defense, and streaming multi-encoding response redaction.
- `blind-exec-and-browser-fill`: Allowlisted blind subprocess runner (env/memfd injection + stdout/stderr redaction) and blind browser fill bridge (`agent/fill`).
- `capability-policy-hitl-and-audit`: Official `rmcp` MCP server (`stdio`/`streamable-http`), `oriel` CLI, hybrid agent identities, scoped grants, desktop HITL approval, revocation, and audit trail.

### Modified Capabilities

## Impact

- Target repository: **`oriel-agent`** (new independent Rust repository).
- Consumes `oriel-core` (`oriel-domain`, `oriel-ipc-proto`, `oriel-store`), `oriel-desktop` IPC, `oriel-extension` `agent/fill` hook, and `oriel-server` `/api/v1/agents/*` scaffolding.
- Developed strictly as the final priority phase (Phase 7) once core, server, extension, desktop, and mobile are operational.
