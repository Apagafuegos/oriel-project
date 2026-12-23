<img src="assets/icon.svg" width="64" height="64" alt="Oriel logo">

# Oriel — Architecture & OpenSpec Hub

A self-hosted, zero-knowledge, post-quantum, feature-complete replacement for Bitwarden — engineered for uncompromising security, zero-lag performance, flawless browser autofill, native GPUI desktop ergonomics, native Android/iOS integration, and **zero-exposure ("hidden-but-usable") AI agent secret management**.

> **Important:** This repository is the **central specification, architecture, roadmap, and workflow hub**. Implementation code lives in **8 independent repositories** (no monorepo).

---

## Documentation Index

- **[AGENTS.md](AGENTS.md)** — Multi-agent roles (`gemini-4-neon`, `claude-opus-5-5`, DeepSeek implementers) and mandatory delegation rules.
- **[docs/REPOS.md](docs/REPOS.md)** — Complete multi-repo topology, stacks, ownership, and cross-repo contract pinning.
- **[docs/ROADMAP.md](docs/ROADMAP.md)** — Priority-ordered development horizon (Phases 0–6), milestones, critical path, and exit gates.
- **[docs/WORKFLOW.md](docs/WORKFLOW.md)** — Multi-agent orchestration playbook, DeepSeek task brief template, review checklists, and cross-master handoffs.

---

## Priority-Ordered OpenSpec Suite (`openspec/changes/`)

| Priority | Change ID | Target Repo(s) | Owner | Focus |
|---|---|---|---|---|
| **P1** | [`p1-core-crypto-protocol`](openspec/changes/archive/2026-12-21-p1-core-crypto-protocol/proposal.md) | `oriel-core` | Backend Master | PQ-hybrid zero-knowledge crypto, Bitwarden-parity vault models, URI/PSL matching, WebAuthn, `oriel-store` SQLCipher, WASM & UniFFI bindings, agent capability primitives |
| **P2** | [`p2-self-hosted-server`](openspec/changes/p2-self-hosted-server/proposal.md) | `oriel-server` | Backend Master | Rust Axum single-binary + Docker self-hosted server, SQLite/Postgres, OPAQUE+ML-KEM auth, WebSocket delta sync, attachments, Orgs/Send, icon & HIBP proxies, agent scaffolding |
| **P3** | [`p3-design-system`](openspec/changes/p3-design-system/proposal.md) | `oriel-design` | Frontend Master | W3C DTCG design tokens (WCAG AA slate-blue palette), Style Dictionary outputs (CSS/TS/Rust/Kotlin/Swift), Lucide icons, 13-language autofill lexicon |
| **P4** | [`p4-browser-extension`](openspec/changes/p4-browser-extension/proposal.md) | `oriel-extension` | Frontend Master | Chromium/Firefox/Safari MV3 extension, zero-lag SolidJS + vanilla TS architecture, **Flawless Autofill Engine**, Passkeys, clickjacking defenses, 150-fixture CI gate, Native Messaging & `agent/fill` hook |
| **P5** | [`p5-desktop-app-gpui`](openspec/changes/p5-desktop-app-gpui/proposal.md) | `oriel-desktop` | Frontend Master | Native Rust + GPUI desktop app, Quick Launcher, OS biometrics/keyring, `oriel-nm-host`, SSH agent, Vault Health, Bitwarden importer, Agent approval UI |
| **P6** | [`p6-mobile-apps`](openspec/changes/p6-mobile-apps/proposal.md) | `oriel-mobile-android`, `oriel-apple` | Frontend Master | Android-first Kotlin/Compose + iOS/macOS Swift/SwiftUI over UniFFI + `oriel-store`, OS Autofill & Passkey Credential Providers (<40 MB iOS memory cap), Safari container |
| **P7** | [`p7-agent-blind-secrets`](openspec/changes/p7-agent-blind-secrets/proposal.md) | `oriel-agent` | Shared (Backend + Frontend) | Rust CLI + `rmcp` MCP server: opaque secret handles (`pk_ref`), blind secret generation, domain-bound Blind HTTP Proxy + streaming redactor, allowlisted blind exec, blind browser fill |

---

## Validation

```bash
openspec list
openspec validate --all
```

## License

[MIT](LICENSE). Parts by others keep their own licenses.
