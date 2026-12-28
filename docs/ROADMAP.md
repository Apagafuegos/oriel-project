# Priority Horizon & Delivery Roadmap (`docs/ROADMAP.md`)

Development strictly follows the user's priority order: **Core & Server first → Flawless Browser Extension → Native GPUI Desktop → Native Mobile (Android first) → Zero-Exposure Agent Integration (scaffolding early, full build last)**.

---

## 1. Dependency Graph & Execution Horizon

```mermaid
flowchart TD
    P1["Phase 1: oriel-core\n(PQ Crypto, Domain, oriel-store, WASM & UniFFI)"]
    P2["Phase 2: oriel-server\n(Self-Hosted Rust Server, Sync, Docker, Agent Scaffold)"]
    P3["Phase 3: oriel-design\n(W3C Tokens, Icons, 13-Lang Autofill Lexicon)"]
    P4["Phase 4: oriel-extension\n(Chromium/Firefox/Safari MV3 + Flawless Autofill + Passkeys)"]
    P5["Phase 5: oriel-desktop\n(Native GPUI App + Quick Launcher + NM Host + SSH Agent)"]
    P6A["Phase 6a: oriel-mobile-android\n(Kotlin/Compose + AutofillService + Passkeys)"]
    P6B["Phase 6b: oriel-apple\n(iOS/macOS CredentialProvider + Safari Container)"]
    P7["Phase 7: oriel-agent\n(Agents use logins, secrets stay with the user)"]

    P1 --> P2
    P1 --> P3
    P1 --> P4
    P2 --> P4
    P3 --> P4
    P1 --> P5
    P2 --> P5
    P3 --> P5
    P4 -. "Native Messaging & agent/fill contract" .-> P5
    P1 --> P6A
    P2 --> P6A
    P3 --> P6A
    P1 --> P6B
    P3 --> P6B
    P4 --> P6B
    P2 -. "Agent Principal & Audit Scaffold" .-> P7
    P4 -. "agent/fill Hook" .-> P7
    P5 --> P7
```

---

## 2. Detailed Phase Breakdown & Exit Gates

### Phase 1 — Core Cryptography, Domain & Store (`p1-core-crypto-protocol` → `oriel-core`)
- **Owner:** Backend Master (`antigravity/gemini-4-neon`) + DeepSeek Flash (`pi`).
- **Milestones:**
  - **M1.1:** `oriel-crypto` — X-Wing (X25519 + ML-KEM-768), ML-DSA-65 + Ed25519 hybrid signatures, OPAQUE + ML-KEM-768 auth primitives, Argon2id, XChaCha20-Poly1305 envelope encryption, zeroize/`mlock` arena, NIST/RFC KAT vectors.
  - **M1.2:** `oriel-domain` — Full Bitwarden-parity models (Login, Passkey, API Key, Card, Identity, Note, SSH Key, TOTP, Custom Fields, Attachments, Folders, Collections, Tags, Trash, History, Send), URI matching + bundled PSL + equivalent domains, WebAuthn authenticator, generator + strength estimator, Bitwarden JSON/CSV importer, `hmac_domain_index`, agent `pk_ref` & grant signing primitives.
  - **M1.3:** `oriel-store` + `oriel-ipc-proto` — SQLCipher encrypted local store, HMAC domain index queries, delta sync state machine, append-only audit log, Noise-XX hybrid IPC framing.
  - **M1.4:** Cross-platform bindings — `oriel-wasm` (`<900 KB` gzipped, opaque `SessionHandle`, `export_session_blob`) + `oriel-uniffi` (Android AAR + Apple XCFramework).
- **Exit Gate:** 100% KAT & round-trip test pass across native, `wasm32-unknown-unknown`, Android `aarch64`, and iOS `arm64`; `cargo audit` & `cargo deny` clean; zero raw key leakage across WASM/UniFFI boundaries.

### Phase 2 — Self-Hosted Server (`p2-self-hosted-server` → `oriel-server`)
- **Owner:** Backend Master (`antigravity/gemini-4-neon`) + DeepSeek Flash (`pi`).
- **Milestones:**
  - **M2.1:** Axum core, `rustls` PQ TLS, SQLite (embedded default) + PostgreSQL dual migrations, OPAQUE + ML-KEM-768 registration/login, JWT/PASETO short-lived access + rotating refresh tokens, MFA (TOTP + WebAuthn).
  - **M2.2:** Zero-knowledge vault CRUD, monotonic revision delta sync, WebSocket real-time push + UnifiedPush/FCM wake-up hooks, chunked encrypted attachments (FS + S3).
  - **M2.3:** Organizations, Collections, hybrid X-Wing group key sharing, Emergency Access, Bitwarden Send parity, privacy-preserving Favicon & HIBP k-anonymity proxies.
  - **M2.4:** **Agent Scaffolding** (agent principal registration, capability policy storage, grant revocation list, immutable audit log ingestion/query) + single static binary + `<25 MB` distroless Docker image + `docker-compose.yml` + load/benchmark suite.
- **Exit Gate:** Server starts in `<100 ms` with SQLite; handles 1,000 concurrent WebSocket sync clients at `<150 MB` RAM; zero-knowledge audit confirms no plaintext secret ever touches DB/logs/wire; Docker image passes Trivy/SBOM check.

### Phase 3 — Cross-Platform Design System (`p3-design-system` → `oriel-design`)
- **Owner:** Frontend Master (`claudeAgent/claude-opus-5-5`) + Vibe/Pi DeepSeek.
- **Note:** Can run in parallel with late Phase 2 once `oriel-core` domain types stabilize.
- **Milestones:**
  - **M3.1:** W3C DTCG tokens (WCAG AA contrast-verified slate-blue palette, spacing, type, motion) + Style Dictionary v4 outputs (CSS, TS, Rust, Kotlin, Swift).
  - **M3.2:** Lucide icon pipeline + 13-language autofill lexicon JSON + payment/SSO frame allowlists + `quirks.json` + shared i18n strings.
- **Exit Gate:** Automated contrast verification passes AA on all semantic pairs; zero drift check across all 5 generated target languages.

### Phase 4 — Browser Extensions (`p4-browser-extension` → `oriel-extension`) **[TOP CLIENT PRIORITY]**
- **Owner:** Frontend Master (`claudeAgent/claude-opus-5-5`) + Pi & Vibe DeepSeek.
- **Milestones:**
  - **M4.1:** WXT multi-browser shell (Chromium MV3, Firefox MV3 with AMO data consent, Safari MV3 resources), background-only `oriel-core-wasm` session management (`storage.session` + auto-lock), SolidJS popup/sidepanel/options.
  - **M4.2:** **Flawless Autofill Engine Core** — zero-idle-CPU event-driven pipeline, deterministic weighted field classifier + negative vetoes, open/closed Shadow DOM + SPA handling, framework-safe `setValue` (React/Vue/Angular/Svelte/Lit/Stencil), visibility & cross-origin iframe gating.
  - **M4.3:** **Inline Menu & Flows** — clickjacking-hardened extension-origin iframe in closed Shadow DOM + `popover="manual"` + Floating UI, keyboard navigation, identifier-first continuations, save/update notification bar, password generator + history, TOTP (inline + auto-copy), cards, identities, API keys/custom fields.
  - **M4.4:** **Passkeys (WebAuthn)** — MAIN-world shim + private `MessageChannel` bridge + Conditional UI + OS fallback (Chromium/Firefox).
  - **M4.5:** **150+ Fixture E2E & Perf Gate** + Native Messaging bridge client + `agent/fill` scaffold hook (ready for Phase 5 & Phase 7).
- **Exit Gate:**
  - Classifier precision `>= 0.995`, recall `>= 0.98` across 150+ fixtures.
  - **0** fills on `mustNotFill` decoy/hidden fields; **0** clickjacking fixtures where activation succeeds.
  - Popup FCP `< 120 ms` p95; focus-to-menu `< 50 ms` p95; fill latency `< 35 ms`; `< 2%` main-thread time under 5,000 DOM mutations/s.

### Phase 5 — Native PC App (`p5-desktop-app-gpui` → `oriel-desktop`)
- **Owner:** Frontend Master (`claudeAgent/claude-opus-5-5`) + Pi DeepSeek.
- **Milestones:**
  - **M5.1:** Pinned GPUI + `oriel-ui` wrapper + `gpui-component` + Tokio bridge + `oriel-store` SQLCipher + 3-pane augmented vault workspace + `nucleo` instant fuzzy search.
  - **M5.2:** OS biometrics/keyring (Linux `oo7`+polkit, macOS Keychain+Touch ID, Windows Hello `KeyCredentialManager`), auto-lock, screen-capture protection, sensitive clipboard with content-verified auto-clear.
  - **M5.3:** Global Spotlight Quick Launcher (`Ctrl/Cmd+Shift+Space`, `<50 ms` open, Open & Fill continuation) + `oriel-nm-host` Native Messaging host (Noise-XX hybrid pairing + unlock-with-desktop).
  - **M5.4:** SSH Agent daemon (per-use approval prompt), Vault Health dashboard, Bitwarden JSON/CSV Importer wizard, and Agent Access Approval & Audit UI (scaffolding ready for Phase 7).
- **Exit Gate:** Cold start `< 350 ms`, idle RAM `< 80 MB`, 120 FPS virtualized scrolling over 10,000 vault items, seamless unlock-with-desktop from Chrome & Firefox, working SSH agent signing.

### Phase 6 — Native Mobile Apps (`p6-mobile-apps` → `oriel-mobile-android` & `oriel-apple`)
- **Owner:** Frontend Master (`claudeAgent/claude-opus-5-5`) + Pi DeepSeek.
- **Priority Sub-Order:** **Phase 6a (Android)** built, tested, and released FIRST (since the user can test and release on Android); **Phase 6b (Apple/iOS/Safari)** follows cleanly using the exact same `oriel-core` UniFFI + `oriel-store` + `oriel-design` contracts.
- **Milestones:**
  - **M6a.1:** `oriel-mobile-android` foundation (Compose + Material 3 + `oriel-core-android` AAR + StrongBox/TEE Keystore + `BiometricPrompt` + `FLAG_SECURE` + WorkManager sync).
  - **M6a.2:** Android `OrielAutofillService` (inline keyboard suggestions, Digital Asset Links + `androidapp://`, browser allowlist, save prompts) + `OrielCredentialProviderService` (API 34+ Passkeys & Passwords + single-tap biometric).
  - **M6a.3:** Android TOTP + QR scanner, Bitwarden SAF importer, Vault Health, Play Console internal track release.
  - **M6b.1:** `oriel-apple` Xcode workspace (`PKApp`, `PKCredentialProvider` under `<= 40 MB` RAM budget with `hmac_domain_index` & KDF cap `<= 48 MiB`, `PKSafariExtension` pulling pinned `oriel-extension` Safari bundle).
- **Exit Gate:** Android warm startup `< 400 ms`, verified Autofill + Passkey sign-in across Chrome/Firefox/native apps on real Android hardware; iOS extension XCTest memory gate `<= 40 MB`.

### Phase 7 — Agents (`p7-agent-blind-secrets` → `oriel-agent`, `oriel-desktop`, `oriel-server`, `oriel-mobile-android`)
- **Owner:** Backend Master (`antigravity/gemini-4-neon`) + Frontend Master (`claudeAgent/claude-opus-5-6`) + Worker (`pi/fireworks/accounts/fireworks/models/deepseek-v4p1-flash-1214`).
- **Principle:** One blind agent client (`oriel`) across Linux/macOS/Windows; secrets never enter LLM context/CoT. Multi-mode `oriel-holder`: Desktop + zero-Firebase Android Direct WebSocket fallback for personal/`sudo` setups, and cross-platform Local Isolated Broker (`oriel-broker`) for non-`sudo`/sandboxed setups.
- **Milestones:**
  - **M7.1:** `oriel link` and `oriel run` over HTTPS through Desktop Holder + blind relay, approval on desktop, Agents page, audit record, `oriel mcp`.
  - **M7.2:** SSH signing at the holder (Unix socket + Windows Named Pipe), Android Phone Fallback Holder (built-in Direct WebSocket `specialUse` FGS, zero Firebase, zero extra apps), multi-holder failover.
  - **M7.3:** Cross-platform Local Isolated Broker (`oriel-broker` via `SO_PEERCRED`/`LOCAL_PEERCRED`/Windows Named Pipe SID) + `oriel doctor` privilege audit + headless/enclave holder.
  - **M7.4:** Agent-created logins, captured tokens, and burn-after-use short-lived token minting (GitHub App / OAuth2 / auto-revoke on run exit).
  - **M7.5:** Paired browser `agent/fill` + Programmatic CDP Blind-Fill Helper.
- **Exit Gate:** With `sudo` on the agent's machine (Mode 1) or as an isolated local user (Mode 2), a hostile relay and a hostile website, the secret is found in no memory, file, environment, output, LLM context, or traffic of the agent, and no request exceeds its approval.
