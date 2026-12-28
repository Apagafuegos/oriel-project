# Design

## Context

```text
 Mode 1: Device & Phone Holder (Zero-Trust VPS / sudo agents / personal logins)
 ┌──────────────────────────────┐      ┌────────────┐      ┌─────────────────────────────────────┐
 │ agent machine (untrusted)    │      │oriel-server│      │ holder: Desktop (awake) OR          │
 │ claude / gh / git / npm ...  │      │   relay    │      │         Android Phone (Direct WS)   │
 │   GH_TOKEN=<placeholder>     │      │ ciphertext │      │ limits → approval → swap/mint →     │
 │        │ HTTPS / SSH         │      │    only    │      │         scrub                       │
 │ oriel: proxy, no secrets ────┼──────┼────────────┼──────┼──►  api.github.com (TLS from here)  │
 └────────┬─────────────────────┘      └────────────┘      └─────────────────────────────────────┘
          └──► every host without an approved login: directly, as always

 Mode 2: Local Isolated Broker (Same Machine, Non-sudo / Sandboxed Agents, 24/7)
 ┌──────────────────────────────┐      kernel IPC          ┌─────────────────────────────────────┐
 │ isolated agent (non-sudo /   │  SO_PEERCRED /           │ oriel-broker (locked-down host svc) │
 │ container / VM / AppContainer│  LOCAL_PEERCRED /        │ user: oriel-vault / _oriel / SYSTEM │
 │   GH_TOKEN=<placeholder>     │  Win Named Pipe SID      │ agent-shared sub-vault ONLY         │
 │ oriel: proxy, no secrets ────┼──────────────────────────┼──►  api.github.com (TLS from here)  │
 └──────────────────────────────┘                          └─────────────────────────────────────┘
```

Consulted: `antigravity/gemini-4-neon` (Backend Master) & `claudeAgent/claude-opus-5-6` (Frontend Master), 2026-12-27 / 2026-12-28.

### Checked before writing

- With a proxy, a private CA and a placeholder, unmodified `gh` 2.103, `git` 2.53, `curl` 8.18, Node 24 `fetch` and Python 3.14 `urllib` sent the placeholder and accepted the answer. Local test, fake tokens, no contact with GitHub.
- `blind_exec` leaks (see proposal). `blind_http_request` also accepts a secret in the body, so it could be posted somewhere public on an allowed host.
- A paired browser may ask for the whole vault (`unlock/request`). An agent must never be such a peer.
- The WebSocket for sync allows 4 KiB per message, so the relay needs its own endpoint.
- On Android 15+, `dataSync` foreground services are hard-capped at 6 cumulative hours per 24h rolling window (even with Unrestricted battery), whereas `specialUse` has no 6h cap — enabling a zero-Firebase, zero-extra-app built-in WebSocket fallback holder.
- All three desktop/server OSes provide kernel-enforced caller identity for Mode 2: Linux `SO_PEERCRED`, macOS `LOCAL_PEERCRED`, Windows Named Pipe DACL + `GetNamedPipeClientProcessId` / client SID.

## Goals / Non-Goals

**Goals**
- No secret of the vault ever enters LLM context, Chain-of-Thought, transcripts, or tool output.
- In Mode 1 (Device/Phone Holder), no secret ever reaches the agent's machine — holding even against an agent with passwordless `sudo`.
- In Mode 2 (Local Isolated Broker), non-`sudo` / sandboxed users get 24/7 operation on the same Linux/macOS/Windows machine with zero extra hardware and a kernel-enforced isolation boundary.
- No always-on PC required: Android phone acts as a built-in fallback holder with **zero Firebase and zero extra companion apps**.
- Agents use their usual tools unchanged on Linux, macOS, and Windows. One prompt per login, not per request.

**Non-Goals**
- Preventing misuse within what was approved. An agent that may write to GitHub can delete a branch. Narrow access, short-lived minted tokens, and the audit record limit this.
- Protecting Mode 2 from an agent that holds host `root`/`sudo`/`docker`/`Administrator` on the broker's own OS kernel. `oriel doctor` detects this and warns explicitly that local mode is CoT-blind only unless agents are isolated or Mode 1 is used.
- Protecting a desktop/phone holder from an attacker who already controls that device.

## Decisions

### 1. The holder makes the request
The agent's side sends method, host, port, path, headers and a body stream, never raw bytes. The holder builds a new request from these. TLS name, `Host` and `:authority` come from one checked value. `Connection`, `Upgrade`, `Transfer-Encoding`, `TE`, `Trailer`, `Range`, `Proxy-*` and `X-HTTP-Method-Override` with its variants (`X-HTTP-Method`, `X-Method-Override`) are dropped. The port is 443 unless the login says otherwise. Connections are not shared between logins. WebSockets with a login are refused.

*Rejected:* resolving in `oriel-agent` (readable there); sandboxing commands via allowlists (does not hold against `git -c alias` or `sudo`).

### 2. A placeholder is worthless elsewhere
Random, 128 bits, shaped like the real thing where tools check the shape (`ghp_…`). Valid for one paired machine, one `oriel run`, one login. The proxy listens on loopback and needs a password of its own for each run. Somebody with `sudo` there can still use what is approved, as the agent can, but cannot take the underlying secret along.

### 3. A login has hosts and one place
Hosts come from the login in the vault or from Oriel's list of known services, never from the agent. The place is `Authorization: Bearer`, `Basic`, or one named header. A placeholder anywhere else, including body and address, is sent as it is and never swapped. This is the actual protection against sending a secret to a public place on an allowed host.

### 4. Answers
- The holder asks for uncompressed answers. A compressed one is unpacked if it is `gzip`, `deflate` or `br`, alone, and refused otherwise.
- The scrubber looks for the secret and its encodings in headers and body. It is a second line and not what privacy rests on.
- Every body goes through the full multi-encoding DFA scrubber, with any or no declared type. Binary answers then pass (`git fetch`, downloads, empty answers) without letting untyped error bodies leak encoded headers.
- Redirects go back to the tool unfollowed. The next request is judged on its own.
- A token that the website issues in an answer is new and reaches the agent, unless capturing is on (decision 8). The approval says so for hosts known to do this.

### 5. "Read" and "read and change"
`read` allows `GET`, `HEAD`, and `OPTIONS`, plus two explicitly scoped `POST` read forms:
- `POST` to a path ending in `/git-upload-pack` with `Content-Type: application/x-git-upload-pack-request`.
- `POST` to the service's GraphQL path with `Content-Type: application/json`, only keys `query`/`variables`/`operationName` (no `extensions`), and all parsed operations being `query` (no mutations/subscriptions, no parse failures).
Anything else counts as a change.

### 6. Relay and Multi-Mode Holder Failover
Both desktop/phone holders and remote agent machines dial out to `oriel-server`. Noise between them uses the existing handshake, five words, commitment and counters. The server can delay or drop, but not read, alter, replay or join.

Holder failover order for a paired agent machine:
1. **Local Isolated Broker** (when configured and reachable on local kernel IPC — `<1 ms`).
2. **Desktop / PC Holder** (local socket if same host, else via `oriel-server` relay — `~20 ms`).
3. **Android Phone Fallback Holder** (via `oriel-server` relay over its built-in Direct WebSocket — `~50–100 ms`).
4. **Dedicated / Enclave Headless Holder** (if paired).

The first reachable holder with an active approval answers. If none answers within 5 s, the agent gets an actionable error naming which holders are paired and offline.

### 7. Messages
A new crate `oriel-agent-proto`, separate from `IpcMessage` (which the browser extension carries). Peers have a role in the pairing record: `browser` or `agent`. The agent's connection is another type and has no unlock.

```rust
enum ToHolder {
    Hello { version: u16 },
    Find { id: u64, query: String },                    // names and hosts of shared logins only
    Ask { id: u64, wants: Vec<Want>, reason: String },  // reason is shown as a quote
    Begin { id: u64, run: RunId, label: String },
    End { id: u64, run: RunId },                        // revokes run placeholders & minted tokens
    Request { stream: u32, run: RunId, head: RequestHead },
    Sign { id: u64, key: SecretHandle, session: SshBinding, data: Vec<u8> },
    Mint { id: u64, run: RunId, key: SecretHandle, scope: Option<String> },
    BrowserFill { id: u64, run: RunId, key: SecretHandle, target: BrowserTarget },
    Data { stream: u32, bytes: Vec<u8>, last: bool },   // at most 64 KiB
    Credit { stream: u32, bytes: u32 },
    Reset { stream: u32 },
}
enum ToAgent {
    Hello { version: u16 },
    Found { id: u64, logins: Vec<LoginName> },
    Answered { id: u64, granted: Vec<GrantInfo> },      // placeholders, hosts, end
    Minted { id: u64, grant: MintedGrant },             // placeholder bound to short-lived token
    BrowserFilled { id: u64, origin: String, fields: Vec<String>, submitted: bool },
    Response { stream: u32, head: ResponseHead },
    Signed { id: u64, signature: Vec<u8> },
    Data { stream: u32, bytes: Vec<u8>, last: bool },
    Credit { stream: u32, bytes: u32 },
    Reset { stream: u32, why: Refusal },
    Stopped,
}
```

`SecretHandle` (`pk_ref:<ulid>`) stays the name of a login. Encoding is `postcard`, length-prefixed, sealed per frame.

### 8. New tokens
Created logins are made at the holder. For known services, a field of an answer can be captured: stored in the vault, and replaced with a placeholder. The user confirms the hosts once.

### 9. Browser: Paired Extension `agent/fill` + Programmatic CDP Blind-Fill
Two blind browser login paths — both keep raw passwords out of LLM context and CoT, and both clearly inform the user that once signed in, the agent holds the authenticated browser session (though never the reusable password or TOTP seed):
1. **Paired Browser (`agent/fill`):** Holder sends a signed `agent/fill` to a paired `oriel-extension` instance. All extension origin/clickjacking/visibility checks apply.
2. **Programmatic CDP Blind-Fill Helper (`oriel-broker` / holder-owned CDP proxy):** For headless Playwright/Chromium automation where no interactive desktop browser is open, the helper owns the CDP login transaction: verifies the exact page origin against the vault entry, blocks/strips `Network.*` and `Runtime.*` inspection for the agent during the fill, injects credentials via low-level CDP `Input.dispatchKeyEvent`, installs an `HTMLInputElement.prototype.value` readback shield on password fields, submits the form, waits for post-login navigation, clears the field, and returns only `{ origin, fields, submitted }`.

### 10. Approval
- Shows verified machine, login, hosts, access and duration. The agent's own words are a separate quote.
- First approval of a login for a machine requires biometric proof or master password.
- "always" is offered for changes too, with "today" preselected. Logins that require master password re-prompt never get "always".
- At most three prompts in ten minutes per machine. Several logins fit in one.
- The phone signs a grant (`SignedAgentGrant`) with the account key after biometric proof. Other holders verify signature, expiry, machine, and local revocation/last-stop timestamps without trusting `oriel-server`.

### 11. Locking
When the vault locks after inactivity or with the screen, time-bounded approved logins stay usable until they end, at most 24 hours after the vault was last opened (never exposing other logins). Their values live in memory apart from the closed vault. "Lock now", "Stop agents", signing out, quitting, and OS sleep clear them at once (sleep restores on next unlock without a new prompt).

### 12. Cross-Platform Local Isolated Broker (`oriel-broker`) & Headless Holder
The `oriel-holder` crate also runs as a headless service (`oriel-broker`) holding **only** logins explicitly shared with agents, sealed to its own sub-vault key (never the main vault key):
- **Linux:** `systemd` service running as dedicated user `oriel-vault` (`PR_SET_DUMPABLE=0`, `ProtectSystem=strict`, `0600` store) exposing a Unix domain socket authenticated via kernel `SO_PEERCRED`.
- **macOS:** `launchd` LaunchDaemon running as `_oriel` exposing a Unix domain socket authenticated via `LOCAL_PEERCRED`.
- **Windows:** Windows Service (`NT SERVICE\OrielBroker`) exposing a Named Pipe (`\\.\pipe\oriel-broker`) with strict DACL and `GetNamedPipeClientProcessId` / client SID verification.
- **`oriel doctor`:** Inspects the agent's execution context (`sudo`, `docker`, `lxd`, `wheel`/Admin group, same UID/SID as broker) and prints a clear verdict: **Kernel-Isolated** (strong boundary) vs **CoT-Blind Only** (warns that local broker only stops LLM/CoT leaks and recommends Mode 1 Device/Phone Holder or isolating the agent user/container).
- **Dedicated / Enclave mode:** The same binary runs cleanly in an isolated container, on a Pi Zero / separate VPS, or inside an AMD SEV-SNP confidential VM.

### 13. Burn-After-Use Short-Lived Token Minting
For services that support short-lived scoped tokens (GitHub App installation tokens, OAuth2 token exchange/refresh, AWS STS, Cloudflare scoped tokens), the holder (desktop or phone) holds the long-lived private key / refresh token and mints a narrow-scope, short-TTL token (5–60 min) bound to `RunId`.
- The agent's machine still only sees a placeholder through the blind proxy (zero CoT leakage).
- When `oriel run` exits (sending `ToHolder::End`), the holder immediately revokes the minted token at the provider API where supported and wipes it from RAM.
- Cuts remote holder / phone traffic to **one wake per run/hour** for heavy overnight coding runs, while bounding any worst-case `sudo` theft to a dead or minutes-old single-repo token.

### 14. Phone as On-Demand Fallback Holder (Zero Firebase, Zero Extra Apps)
`oriel-mobile-android` acts as a full fallback holder when desktop is asleep:
- **Zero Firebase, zero companion apps:** Uses an opt-in built-in encrypted **Direct WebSocket** to `oriel-server` hosted inside an Android `foregroundServiceType="specialUse"` service (exempt from Android 15+'s 6-hour `dataSync` cumulative cap). Guides the user once to set Oriel's battery mode to **Unrestricted** and displays one quiet, collapsible status notification.
- **Latency & Battery:** ~50–100 ms response time (no cold FCM wake delay), ~1–2%/day battery with adaptive keepalive.
- **Execution:** Executes pre-approved grants (HTTPS proxy, SSH Ed25519 signing, short-lived token minting) using an agent-only sub-vault key backed by Android Keystore/StrongBox; pops a biometric approval prompt for new grants.
- **Optional extras:** UnifiedPush (`ntfy` / `Sunup`) remains an optional power-user setting; Play Store flavor can fall back to Play push only if Google Play rejects `specialUse` review.

## What stays from 0.1

| `oriel-agent/src` | |
|---|---|
| `redactor.rs`, `ssrf.rs` | move to `oriel-holder`; close the gaps in decision 4 |
| `policy.rs`, `handles.rs` | drop for `oriel-domain::agent`, which has both already |
| `blind_http.rs` | split: parser stays, execution is new in the holder |
| `browser_fill.rs`, `mcp.rs`, `main.rs` | rewrite |
| `blind_exec.rs` | delete |

## Risks / Trade-offs

- **Programs with their own certificates** (some Rust and Java programs, pinned apps) → local non-TLS base-URL mode (`OPENAI_BASE_URL`, etc.) for services whose tools accept one; otherwise actionable error.
- **`docker build`** does not see the proxy → documented proxy address; never pass real secrets as build args.
- **Large pushes through phone/home uplink** → SSH signing (only 64-byte signature crosses the holder) or burn-after-use GitHub App token minting.
- **Play Store `specialUse` manual review** → `free`/direct-APK/F-Droid builds ship Direct WebSocket unconditionally; `play` flavor submits explanation/video and retains optional fallback.
- **iOS silent background limits** → iOS supports interactive tap-to-approve, not unattended 3 AM silent holder execution; documented clearly.
- **Agent host with `sudo` + Mode 2** → `oriel doctor` refuses to misrepresent local mode as root-proof and directs users to Mode 1 or user/container isolation.
