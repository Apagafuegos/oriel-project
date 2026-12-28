# AGENTS.md — Oriel Multi-Agent Engineering Contract

This repository (`oriel-project`) is the **central OpenSpec planning, architecture, and governance hub** for Oriel. Implementation code lives in **8 separate repositories** (strictly **NO monorepo** — see [docs/REPOS.md](docs/REPOS.md)).

---

## 1. Roles & Model Assignments

| Role | Provider / Model ID | Owns | Delegates Implementation To |
|---|---|---|---|
| **Backend Master** | `antigravity/gemini-4-neon` | `oriel-core`, `oriel-server`, `oriel-agent` (core/proxy/CLI/MCP), cross-repo crypto & protocol contracts | `pi/fireworks/accounts/fireworks/models/deepseek-v4p1-flash-1214` |
| **Frontend Master** | `claudeAgent/claude-opus-5-6` | `oriel-design`, `oriel-extension`, `oriel-desktop`, `oriel-mobile-android`, `oriel-apple`, `oriel-agent` browser fill bridge, UX & design tokens | `acpRegistry_mistral_vibe/deepseek-v4-1-flash-1017` and `pi/fireworks/accounts/fireworks/models/deepseek-v4p1-flash-1214` |

### Delegation Split Guidelines
- **Backend Implementer (`pi/fireworks/accounts/fireworks/routers/deepseek-flash-latest`)**: Bounded Rust modules, DTOs, SQL migrations, CRUD route handlers, Bitwarden field mappers, unit/integration test suites, CLI subcommands, Docker/CI boilerplate.
- **Frontend Primary Implementer (`pi/fireworks/accounts/fireworks/routers/deepseek-flash-latest`)**: Sequential `tasks.md` items per repo in isolated worktrees (SolidJS UI views, GPUI screens using `oriel-ui`, Jetpack Compose screens, SwiftUI views, Style Dictionary transforms, settings & import UI).
- **Frontend Parallel Leaf Implementer (`acpRegistry_mistral_vibe/deepseek-v4-1-flash-1017`)**: Independent parallel fan-out tasks — autofill HTML fixture batches + `expect.json`, 13-language autofill lexicon entries, framework fixture bundles, per-site `quirks.json` entries, icon mapping tables, i18n string extraction, and blind spec-based test authoring.

---

## 2. Mandatory DeepSeek Delegation Rules

1. **MANDATORY OPENING DIRECTIVE**: Every single delegation prompt sent to any DeepSeek model **MUST** begin with:
   > `Don't overthink too much. Do exactly this bounded task, then stop.`
2. **Bounded Scope**: Maximum ~300 lines of diff and ≤ 5 files per delegated task. Split larger work before delegating.
3. **Explicit Contracts**: Always specify the exact file allowlist, exact type/function signatures, reference pattern file, and exact verification commands (`cargo test`, `cargo clippy -- -D warnings`, `pnpm vitest run`, `./gradlew test`, etc.).
4. **Zero Architectural Ambiguity**: Masters make all design decisions *before* delegating. Tell DeepSeek: *"If anything is ambiguous, pick the simplest option and report it; do not redesign."*
5. **Security Boundaries Are `[MASTER-ONLY]`**: Never delegate security-critical code to DeepSeek. Masters implement directly:
   - **Backend Master (`gemini-4-neon`)**: All `oriel-crypto` primitives (X-Wing, ML-DSA-65, OPAQUE+ML-KEM, Argon2id, AEAD, `mlock`/zeroize), server auth middleware, tenant/vault authorization boundaries, blind proxy domain-binding + SSRF/redirect checks + streaming multi-encoding redactor, capability token signing/verification.
   - **Frontend Master (`claude-opus-5-5`)**: Extension origin authority, frame/visibility gating, clickjacking defenses, WebAuthn MAIN-world shim & bridge, Native Messaging Noise-hybrid pairing, `agent/fill` origin/policy checks, Android Keystore/BiometricPrompt & Apple Keychain/LocalAuthentication wrapping, `oriel-core` WASM/UniFFI boundary glue.
6. **Review Discipline**: Masters independently inspect `git diff` and verification output before merging. At most 2 correction rounds per delegated task; on a second failure, the Master finishes it directly.

---

## 3. Priority Horizon (Strict Execution Order)

1. **`p1-core-crypto-protocol`** (`oriel-core`) — PQ zero-knowledge crypto, Bitwarden-parity domain models, URI/PSL matching, WebAuthn core, `oriel-store` SQLCipher, WASM & UniFFI bindings, agent capability primitives.
2. **`p2-self-hosted-server`** (`oriel-server`) — Rust Axum single-binary + Docker server, SQLite/Postgres, OPAQUE+ML-KEM auth, delta sync + WebSocket, attachments, Organizations/Send, icon & HIBP proxies, agent scaffolding.
3. **`p3-design-system`** (`oriel-design`) — W3C DTCG tokens, Style Dictionary outputs for all platforms, Lucide icons, 13-language autofill lexicon.
4. **`p4-browser-extension`** (`oriel-extension`) — Chromium/Firefox/Safari MV3 extension with zero-lag SolidJS/vanilla-TS architecture, **Flawless Autofill Engine**, Passkeys, clickjacking defenses, 150-fixture CI gate, Native Messaging & `agent/fill` hook.
5. **`p5-desktop-app-gpui`** (`oriel-desktop`) — Native Rust GPUI augmented vault app, Quick Launcher, OS biometrics/keyring, `oriel-nm-host`, SSH agent, Vault Health, Bitwarden importer, Agent approval UI.
6. **`p6-mobile-apps`** (`oriel-mobile-android` primary + `oriel-apple` iOS/Safari) — Native Kotlin/Compose & Swift/SwiftUI over UniFFI + `oriel-store`, OS Autofill & Passkey Credential Providers (<40 MB iOS memory cap).
7. **`p7-agent-blind-secrets`** (`oriel-agent` + holder in `oriel-desktop` + relay in `oriel-server`) — Agents use logins without a secret on their machine: placeholders there, the request made by the user's own device, approval on desktop and phone, SSH signing at the holder, `oriel run` and `oriel mcp`.

---

## 4. OpenSpec Workflow Commands

All planning lives under `openspec/changes/<change-name>/`. Always validate before committing or delegating:

```bash
openspec list --json
openspec status --change "<change-name>" --json
openspec validate --all
```

Never edit implementation code during a planning/propose step. Follow `openspec-delegate` (and `.pi/skills/openspec-apply-change`) when executing `tasks.md` in each target repository.
