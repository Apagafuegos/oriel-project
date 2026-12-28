# Proposal

## Why

AI agents need to use logins: push to GitHub, call an API, sign in to a web dashboard, deploy. Today that means either returning raw secrets to an LLM (leaking into context, Chain-of-Thought, transcripts, and provider logs) or placing real tokens on the agent's machine (where a prompt-injected agent with shell or `sudo` can read them).

The first version of this plan kept secrets out of the conversation but resolved them inside `oriel-agent` on the agent's host. Reviewed on 2026-12-27 with a dummy secret, the existing `blind_exec` runner printed the secret in full with only `git` allowed, once through `git -c alias.x='!…'` and once through another program named `git`. Meanwhile, relying *only* on a personal laptop/PC forces a user's computer to stay awake 24/7 for overnight server agents.

## What Changes

**One blind agent protocol, multiple holder modes.** On the agent's side (`oriel`), every tool and LLM stays 100% blind: it only ever sees opaque placeholders, a local HTTP/HTTPS proxy, an SSH signing socket, and a programmatic browser-fill helper. The real secrets live exclusively in **`oriel-holder`**, which runs in whichever mode fits the user's threat model and machine:

- **Mode 1 — Device & Phone Holder (Zero-Trust Agent Host, zero always-on PC):**
  - `oriel-desktop` handles requests when the user's computer is awake (~20 ms).
  - When desktop is asleep, **`oriel-mobile-android` acts as a built-in fallback holder** over an opt-in encrypted **Direct WebSocket** (`specialUse` foreground service — **zero Firebase, zero extra companion apps**, no 6h `dataSync` cap; UnifiedPush optional). It handles SSH signing, pre-approved HTTPS requests, biometric approval prompts, and **burn-after-use short-lived token minting** (GitHub App / OAuth2 / auto-revoke on run end).
- **Mode 2 — Cross-Platform Local Isolated Broker (`oriel-broker`, zero extra device, 24/7):**
  - For users who isolate agents away from host root (non-`sudo` Linux user, unprivileged LXC/Bubblewrap/Docker, macOS non-admin/VM, Windows non-Admin/AppContainer/WSL2), the exact same `oriel-holder` engine runs locally as a locked-down system service (`oriel-vault` / `_oriel` / `NT SERVICE\OrielBroker`) verified by kernel caller identity (`SO_PEERCRED` / `LOCAL_PEERCRED` / Windows Named Pipe SID), holding **only** an agent-shared sub-vault.
  - `oriel doctor` audits the host and transparently reports **Kernel-Isolated** vs **CoT-Blind Only** (warning loudly if the agent has `sudo`, `docker`, `lxd`, Admin, or same-UID access).
- **Mode 3 — Optional Dedicated / Air-Gapped / Enclave Holder:**
  - The same headless `oriel-holder` binary can also run on a dedicated isolated box (e.g., Pi Zero, separate isolated VPS, or AMD SEV-SNP enclave) for 24/7 airplane-mode uptime even with `sudo` agents.
- **Blind Client (`oriel` on Linux, macOS, Windows):**
  - Paired once by comparing five words. `oriel run -- <anything>` gives any program placeholders, a private proxy, and an SSH agent socket (Unix socket or Windows Named Pipe).
  - Programmatic browser sign-in via both paired extension `agent/fill` and an isolated **CDP Blind-Fill Helper** (low-level key dispatch, origin verification, `HTMLInputElement.value` shield, CDP `Network` lock during login — password never enters LLM context).
- **Relay in `oriel-server`:** Connects agents and holders without open ports; sees only Noise ciphertext.
- **BREAKING:** `blind_exec` and every path that resolves a secret inside `oriel-agent` are removed. Nothing uses them yet.

Target repositories: `oriel-agent`, `oriel-core`, `oriel-server`, `oriel-desktop`, `oriel-mobile-android`, `oriel-extension`. Owners: Backend Master (`antigravity/gemini-4-neon`) for core, server, holder engine, broker, CLI and MCP; Frontend Master (`claudeAgent/claude-opus-5-6`) for desktop UI/bridge, Android fallback holder/UI, and browser fill; Worker (`pi/fireworks/accounts/fireworks/models/deepseek-v4p1-flash-1214`) for bounded modules and tests. Priority phase 7.

**Execution phases of this change:**
1. Release 1: Desktop holder + blind relay + `oriel link`/`run`/`mcp` over HTTPS (Linux/macOS/Windows).
2. Release 2: SSH signing at the holder + **Android Phone Fallback Holder** (zero-Firebase Direct WebSocket `specialUse` FGS, biometric approval, multi-holder failover).
3. Release 3: **Cross-Platform Local Isolated Broker (`oriel-broker`)** + `oriel doctor` privilege audit + headless/container/enclave holder.
4. Release 4: Agent-created logins, captured tokens, and **burn-after-use short-lived token minting** (GitHub App / OAuth2 / auto-revoke).
5. Release 5: Paired browser `agent/fill` + **Programmatic CDP Blind-Fill Helper**.

**Out of scope:** databases and other non-HTTPS/SSH wire protocols, AWS SigV4 request signing, passkeys for agents, organizations, iOS silent background holder (iOS supports interactive approval only), and swapping passwords inside arbitrary HTTP request bodies on the wire (see design.md, decision 3 & 9).

## Capabilities

### New Capabilities
- `agent-link-and-relay`: pairing an agent's machine, the encrypted channel, the relay, multi-mode holder selection (desktop, phone fallback, local isolated broker), and what a paired machine can never ask for.
- `secret-use-at-the-holder`: placeholders, where a secret may go, the request made by the holder, response scrubbing, streaming, and burn-after-use short-lived token minting.
- `agent-approval-and-limits`: approval, limits, locking, stopping, phone fallback execution/notifications, and the audit record.
- `agent-tools-and-setup`: `oriel run`, project setup, `oriel doctor` privilege audit, cross-platform IPC (Linux/macOS/Windows), MCP tools, and errors an agent can act on.
- `ssh-signing-for-agents`: signing at the holder (Unix socket + Windows OpenSSH named pipe).
- `agent-created-logins`: creating logins and storing tokens that an API returns.
- `agent-browser-sign-in`: signing in through a paired browser (`agent/fill`) or an isolated programmatic CDP blind-fill helper.

### Modified Capabilities

None. The approval screens of `p5-desktop-app-gpui` section 7 are built here.

## Impact

- `oriel-core`: new `oriel-agent-proto` crate; `AgentGrant` gains access level and position; one grant type instead of two; known-services catalog + token-minting metadata.
- `oriel-server`: relay endpoint and rendezvous for pairing + opaque wake-up hooks. No change to what it can read.
- `oriel-desktop`: `oriel-holder` crate (reusable across desktop, Android UniFFI/FFI, and `oriel-broker`), approval window, Agents page.
- `oriel-mobile-android`: opt-in Direct WebSocket fallback holder (`specialUse` FGS, zero Firebase, zero extra apps), biometric approval, Agents page, optional UnifiedPush.
- `oriel-agent`: most of the 0.1 code is replaced; adds `oriel broker` (`oriel-broker`), `oriel doctor`, cross-platform proxy/SSH/CDP blind-fill client.
