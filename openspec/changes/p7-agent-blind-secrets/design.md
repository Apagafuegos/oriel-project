# Design

## Context

`oriel-agent` is the Priority-7 independent Rust repository (developed LAST, after `p1`–`p6` are live) delivering both a developer CLI (`oriel`) and an official Rust MCP server (`oriel mcp` via `rmcp`) implementing Oriel's **Zero-Exposure ("Hidden-but-Usable") Blind Secret Architecture**.

```text
[ AI Agent / LLM Host ]  ──(MCP stdio / streamable-http: opaque pk_ref handles ONLY)──►
[ oriel-agent (Rust binary) ]
   ├── Policy & Grant Verifier (Ed25519 + ML-DSA-65, GRL check)
   ├── Blind HTTP Proxy (domain-bound, DNS-pinned SSRF guard, redirect guard, streaming redactor)
   ├── Blind Subprocess Runner (strict binary allowlist, env/memfd inject, streaming redactor)
   └── Noise-XX Hybrid IPC Client ──► [ oriel-desktop (or headless oriel-vaultd) ]
                                           ├── HITL Approval UI + Audit Log (oriel-store)
                                           ├── Vault Decrypt / Blind Secret Generator (oriel-core)
                                           └── oriel-nm-host ──► [ oriel-extension (agent/fill) ]
```

## Goals / Non-Goals

**Goals:**
- Make it architecturally impossible for an LLM to read secret values through MCP tools, CLI agent mode, error messages, prompt-injected HTTP exfiltration, or reflected API responses.
- Enable agents not only to *use* credentials (HTTP APIs, allowlisted CLIs, browser logins) but also to *generate and store* brand-new passwords, API tokens, and SSH keys blindly.
- Maintain honest, crystal-clear cryptographic and systems threat boundaries (no security theater).

**Non-Goals:**
- Preventing exfiltration if an operator gives an LLM *both* raw env secret injection *and* arbitrary code execution (`python -c`, `bash -c`) — that is mathematically unsolvable by output redaction alone, so `blind_exec` explicitly forbids general interpreters in agent mode and channels API usage through `blind_http_request`.
- Preventing an agent that simultaneously owns unrestricted Playwright `page.evaluate()` DOM-read access on the same browser tab from reading `input.value` after fill (mitigated by `policy: "fill-and-submit"` + recommended isolated browser profiles, documented honestly).

## Decisions

### 1. Trust Boundary Separation (`oriel-agent` ↔ `oriel-desktop` / `oriel-vaultd`)
- By default, `oriel-agent` does **NOT** hold the user's `UserKey` on disk or in its own config. It authenticates as a registered agent principal (`Ed25519 + ML-DSA-65`) to `oriel-desktop` over the Noise-XX hybrid IPC channel (`oriel-ipc-proto`).
- `oriel-desktop` resolves ONLY the single field authorized by a valid `AgentGrant` + user HITL approval, returning it over the encrypted IPC channel strictly into `oriel-agent`'s `Zeroizing<SecretString>` memory for the millisecond duration of the proxy/exec call, then immediately zeroizing it.
- For headless CI/server environments without `oriel-desktop`, an optional headless `oriel-vaultd` mode unlocks a dedicated sub-vault/collection scoped specifically for automation rather than the user's entire personal vault.

### 2. Streaming Multi-Encoding Redactor Architecture
- Built on `aho-corasick` (DFA mode, linear `O(n)` scan time with zero ReDoS risk).
- On each blind call, construct a short-lived automaton over all resolved secret values (minimum length guard: skip trivial `< 6` char values for non-secret fields like short usernames while always redacting passwords/tokens/keys) expanded across encodings:
  1. Raw UTF-8 bytes
  2. Standard URL percent-encoding (`%XX` upper & lower)
  3. Base64 (standard & URL-safe, padded & unpadded) + shifted 1-byte/2-byte Base64 slices for secrets embedded inside Basic Auth (`user:pass` base64!)
  4. Hex (lowercase & uppercase)
  5. JSON string-escaped & HTML entity-escaped forms
- **Chunk-boundary safety:** Maintain a rolling tail buffer of `max_pattern_len - 1` bytes between consecutive stream chunks so an upstream server cannot bypass redaction by splitting a secret across TCP/HTTP chunk boundaries.
- **Compression:** Automatically decode `gzip`, `deflate`, and `br` streams before scanning; refuse opaque binary responses (e.g., `application/octet-stream` unless allowlisted) so a server cannot sneak a secret back inside an image/zip.

### 3. Defense Against Prompt-Injection Exfiltration Channels
| Attack Vector | Defense in `oriel-agent` |
|---|---|
| Direct ask ("print my API key") | No plaintext-read MCP tool exists; only `pk_ref` handles & metadata returned. |
| Exfiltrate to attacker URL (`POST https://evil.com`) | Strict `allowed_domains` binding on BOTH the vault item AND `AgentGrant`; fails before secret resolution. |
| Open redirect (`https://allowed.com/redir -> https://evil.com`) | Redirect target re-validated against `allowed_domains`; credentials stripped on host change; blocked by default. |
| SSRF (`http://169.254.169.254` / DNS rebinding) | DNS-pinned IP validation rejecting loopback, RFC 1918, link-local, metadata, and ULA IPv6 ranges. |
| Reflected secret in error/echo body (raw, Base64, URL-encoded) | Streaming multi-encoding `aho-corasick` redactor with chunk-boundary overlap + decompression. |
| Secret extraction via `python -c "print(secret[::-1])"` | `blind_exec` enforces strict per-grant binary allowlist and blocks general-purpose shells/interpreters. |
| Timing / side-channel oracle via brute-force probing | Per-grant `max_uses` and strict sliding-window rate limits + HITL approval + audit alerts on `redaction_count > 0`. |

### 4. Official `rmcp` SDK (`stdio` + `streamable-http`)
- Uses `rmcp` (`server`, `macros`, `schemars`, `transport-io`, `transport-streamable-http-server`) in a single static binary (`oriel mcp`), avoiding Node/Python runtime bloat and guaranteeing `< 20 MB` idle RSS.

## Risks / Trade-offs

- **False-Positive Redaction on Short Secrets:** A 4-digit PIN or short username could match unrelated response text. *Mitigation:* Only redact fields classified as secret (`password`, `token`, `secret`, `private_key`, `cvv`, `hidden`) with length `>= 6`, and warn users if a bound secret is shorter than 8 characters.
- **HTTP Basic Auth (`Authorization: Basic base64(user:pass)`):** Base64-encoding `user:pass` produces a different string than `base64(pass)`. *Mitigation:* Explicitly support a first-class `auth_bindings: { type: "basic", username_ref, password_ref }` builder AND add the full computed `Basic <b64>` header value to the redactor's pattern set!
- **Browser Automation Dual-Control Caveat:** If the user grants the same agent Playwright `evaluate` access on login pages, the agent could read `input.value`. *Mitigation:* Enforce `policy: "fill-and-submit"` by default, show the 5 s visual banner, and document isolated browser-profile hygiene clearly.
