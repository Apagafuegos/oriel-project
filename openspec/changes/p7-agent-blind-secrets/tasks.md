# Tasks

> **Delegation rule:** Backend Master (`antigravity/gemini-4-neon`) implements `[BACKEND]`, Frontend Master (`claudeAgent/claude-opus-5-6`) implements `[FRONTEND]`; both are master-only. `[DELEGATE: pi-deepseek]` goes to `pi/fireworks/accounts/fireworks/models/deepseek-v4p1-flash-1214`, at most 300 changed lines and 5 files.
> **Every DeepSeek prompt MUST begin with:** `"Don't overthink too much. Do exactly this bounded task, then stop."`

## 1. First release: agents use a login over HTTPS through Desktop Holder + Blind Relay

- [x] 1.1 [BACKEND] `oriel-agent`: delete `blind_exec.rs` and its tool, CLI command, tests and documentation, so that nobody starts to rely on it. Verify: `cargo test && ! grep -rn blind_exec src docs README.md`.
- [x] 1.2 [BACKEND] `oriel-core`: crate `oriel-agent-proto` with the messages of design.md section 7 (including `End`, `Mint`, `BrowserFill`), framing, streams and credit over `NoiseTransport`. Verify: `cargo test -p oriel-agent-proto`, including stable wire positions, a slow reader, and altered, repeated and reordered frames.
- [x] 1.3 [BACKEND] `oriel-core`: add access level and place to `AgentGrant` with a new version of its encoding; classify requests as read or change, with GraphQL and Git (`X-HTTP-Method-Override` stripped, path/content-type/key pinned). Verify: `cargo test -p oriel-domain -- agent`, including batches, mixed operations and text that does not parse.
- [x] 1.4 [DELEGATE: pi-deepseek] `oriel-core`: list of known services (hosts, place, variables, shape of the placeholder, GraphQL path) as data with tests, starting with GitHub, GitLab, Cloudflare, npm, OpenAI, Anthropic, Fireworks and Hugging Face. Verify: `cargo test -p oriel-domain -- services`.
- [x] 1.5 [BACKEND] `oriel-server`: relay endpoint with rendezvous for pairing, own frame limit, limits per account and removal of revoked machines. Verify: `cargo test --test relay`, including two accounts that try to meet.
- [x] 1.6 [BACKEND] `oriel-core` (`oriel-holder`): crate `oriel-holder` with placeholders, bound host and place, the request, address checks and the full multi-encoding DFA scrubber moved from `oriel-agent`. Verify: `cargo test -p oriel-holder`, one test for each scenario of `secret-use-at-the-holder`.
- [x] 1.7 [FRONTEND] `oriel-desktop`: role `agent` in the pairings, apart from browsers, with pairing over the relay. Verify: `cargo test -p oriel-bridge`, including an agent that sends `unlock/request`.
- [x] 1.8 [FRONTEND] `oriel-services`: connect holder, relay and vault: shared logins, approvals, limits on prompts, values that outlast idle lock for at most 24 hours (time-bounded approvals only; cleared on OS sleep/lock-now/stop), stopping within 1 s, and the audit record. *(Wired `oriel_services::agents::holder::holder_desk` + `relay` WebSocket carrier into `Service::with_agents` in `oriel-desktop` PR #11.)*
- [x] 1.9 [FRONTEND] `oriel-desktop`: approval window with biometric/master-password proof of the user. Verify: `cargo test -p oriel-app -- agent_approval` and visual check in both themes.
- [x] 1.10 [FRONTEND] `oriel-desktop`: Agents page with machines, shared logins, approvals, record and "Stop agents"; texts in 13 languages. Verify: `cargo test -p oriel-app -- agents` and visual check in both themes.
- [x] 1.11 [BACKEND] `oriel-agent`: `oriel link`, `status` and `run` with proxy, private CA, local non-TLS address (`OPENAI_BASE_URL`, etc.), direct connections for other hosts and terminal behavior (Linux/macOS/Windows). Verify: `cargo test`, and `gh`, `git`, `curl`, Node, Python and Go against a local HTTPS server.
- [x] 1.12 [DELEGATE: pi-deepseek] `oriel-agent`: `.oriel.toml`, `oriel use`, and actionable error messages. Verify: `cargo test -- project errors`.
- [x] 1.13 [BACKEND] `oriel-agent`: `oriel mcp` on `rmcp` with the three tools (`find`, `ask`, `status`). Verify: `cargo test -- mcp` and a session with Claude Code and Codex.
- [x] 1.14 [BACKEND] Attack test across all parts: a hostile agent with `sudo` on its machine, a hostile relay and a hostile website. Search memory, files, environment and traffic of the agent's machine for the secret in all encodings. Verify: `cargo test --test hostile` in `oriel-agent`; each Master reviews the other's code; no open high or medium findings.
- [ ] 1.15 [FRONTEND] Release: a paired server uses GitHub through the laptop for a working day. Verify: one prompt, no broken tool, the owner agrees.

## 2. SSH and Android Phone Fallback Holder (Zero Firebase, Zero Extra Apps)

- [x] 2.1 [BACKEND] Signing at the holder with session binding and approved hosts, and the agent socket in `oriel run` (Unix `SSH_AUTH_SOCK` on Linux/macOS + OpenSSH Named Pipe on Windows). Shares its core with `p5-desktop-app-gpui` section 5. Verify: `cargo test -p oriel-holder -- ssh`.
- [x] 2.2 [BACKEND] `oriel-core` and `oriel-server`: signed approvals (`SignedAgentGrant`) with local revocation/last-stop verification, multi-holder failover routing, and zero-secret relay notifications. Verify: `cargo test -p oriel-holder -- remote_approval`, including forged, expired, revoked, and replayed grants.
- [x] 2.3 [FRONTEND] `oriel-mobile-android`: opt-in **Built-In Direct WebSocket Fallback Holder** inside a `specialUse` foreground service (no Firebase, no Google Play Services, no companion app, Unrestricted battery setup guide, quiet collapsible status notification), biometric approval UI, real UniFFI `CoreEngine` + OkHttp pinned-IP transport (`followRedirects=false`, no proxy), 5-word pairing UI, and Agents page with "Stop agents" + optional UnifiedPush (`oriel-mobile-android` PR #9; 107/107 tests + 50 consecutive real `oriel link`/`oriel run` relay runs).
- [x] 2.4 [FRONTEND] Multi-holder failover: Local Broker → Desktop → Phone Fallback → Headless Holder; first reachable approved holder answers within 5 s. Verify: laptop asleep, Android phone answers seamlessly with no new pairing. *(Implemented in `oriel-server` PR #10 active Ping/Pong liveness probing + Desktop→Phone→Headless priority, `oriel-desktop` PR #13 auto-relay, `oriel-mobile-android` `kind=phone` Direct WS, and `oriel-agent` `connect_holder_with_failover` with Local Broker Unix IPC + 5 s relay timeout; verified end-to-end in `pk-agent/tests/failover_and_proxy.rs` and `pk-server/tests/relay.rs`.)*

## 3. Cross-Platform Local Isolated Broker (`oriel-broker`) & Headless/Enclave Holder

- [x] 3.1 [BACKEND] `oriel-holder` + `oriel-agent`: headless `oriel-broker` mode holding only the agent-shared sub-vault sealed to its own key, with kernel-enforced local IPC (`SO_PEERCRED` on Linux, `LOCAL_PEERCRED` on macOS, Named Pipe DACL + Client SID on Windows). Verify: `cargo test -p oriel-holder -- broker` and cross-UID rejection tests.
- [x] 3.2 [DELEGATE: pi-deepseek] `oriel-agent`: `oriel doctor` cross-platform privilege audit (checks `sudo`, `docker`, `lxd`, `wheel`/Admin, same-UID/SID) reporting `Kernel-Isolated` vs `CoT-Blind Only`. Verify: `cargo test --lib doctor`.
- [x] 3.3 [DELEGATE: pi-deepseek] Service templates and guides: `systemd` (`oriel-vault` user), `launchd` (`_oriel`), Windows Service, Docker/unprivileged LXC, and isolated/SEV-SNP enclave deployment guide. Verify: files audited under `docs/broker/`.

## 4. Agent-Created Logins, Captured Tokens & Burn-After-Use Minting

- [x] 4.1 [BACKEND] Create passwords, tokens and SSH keys at the holder. Verify: `cargo test -p oriel-holder -- create`.
- [x] 4.2 [BACKEND] Capture tokens from answers of known services. Verify: `cargo test -p oriel-holder -- capture`, including an answer of an unknown shape.
- [x] 4.3 [BACKEND] Burn-after-use short-lived token minting (`ToHolder::Mint` / `ToHolder::End`): GitHub App installation tokens + OAuth2 token exchange/refresh with automatic revocation on run exit and stop. Verify: `cargo test -p oriel-holder -- mint`.

## 5. Browser Sign-In (Paired Extension + Programmatic CDP Blind-Fill)

- [x] 5.1 [FRONTEND] Connect `agent/fill` from `oriel` through the holder to `oriel-extension`, with the honest prompt. Verify: end-to-end test with Chromium for sign-in, wrong origin, stop, and locked vault. *(Extension half + v2 `AgentGrant` WASM + 13-language honest prompt + 16/16 Chromium E2E tests in `oriel-extension` PR #46; `ToHolder::BrowserFill` -> `Bridge::agent_fill` with signed `ReadWrite` v2 grant wired in `oriel-desktop` PR #11.)*
- [x] 5.2 [BACKEND] Programmatic CDP Blind-Fill Helper (`oriel-agent::cdp_fill`): origin check (including public-suffix wildcard block), `Network.*`/`Fetch.*`/`Runtime.*`/`Log.*`/`Console.*`/`Accessibility.*` lock during login, CDP `Input.dispatchKeyEvent`, `e.isTrusted` + non-configurable `HTMLInputElement.prototype.value` readback shield. Verify: `cargo test --lib cdp_fill`.
