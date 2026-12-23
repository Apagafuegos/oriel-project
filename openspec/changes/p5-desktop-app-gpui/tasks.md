# Tasks

> **Delegation rule:** The Frontend Master (`claudeAgent/claude-opus-5-5`) implements `[MASTER-ONLY]` tasks directly. `[DELEGATE: pi-deepseek]` goes to `pi/fireworks/accounts/fireworks/routers/deepseek-flash-latest`; `[DELEGATE: vibe-deepseek]` goes to `acpRegistry_mistral_vibe/deepseek-v4-1-flash-1017`.
> **Every DeepSeek prompt MUST begin with:** `"Don't overthink too much. Do exactly this bounded task, then stop."`
> Every delegated task is capped at 300 changed lines and 5 files; if it does not fit, the Master splits it before delegating. All paths are in the `pk-desktop` repository.

## 1. Workspace and UI Foundation

- [ ] 1.1 [MASTER-ONLY] Create the Cargo workspace, toolchain pin, `deny.toml` (including the direct `gpui` dependency ban outside `pk-ui`), lint policy and a three-OS CI matrix. Verify: `cargo check --workspace && cargo clippy --workspace --all-targets -- -D warnings && cargo deny check`.
- [ ] 1.2 [MASTER-ONLY] Pin `gpui` and `gpui-component`, prove a single resolved `gpui`, and open a themed window on Linux, macOS and Windows with a readable error when no GPU is available. Verify: `cargo tree -i gpui` resolves without an ambiguity error, and `cargo run -p pk-app -- --smoke` exits 0 on all three OSes.
- [ ] 1.3 [MASTER-ONLY] Implement the `pk-ui` core: theme from `pk-theme`, keymap, focus ring, `Button`, `TextField`, `SecretField`, `VirtualList`, `SplitPane` and `Dialog`, plus a gallery binary. Verify: `cargo test -p pk-ui && cargo run -p pk-ui --example gallery -- --snapshot`.
- [ ] 1.4 [MASTER-ONLY] Measure screen-reader exposure on each OS with the gallery and record results and gaps in `docs/accessibility.md`. Verify: the document lists reader, OS version and result for each core component.
- [ ] 1.5 [MASTER-ONLY] Implement the Tokio bridge (`ServiceHandle`, events, generation numbers, cancellation) and a mock service. Verify: `cargo test -p pk-services -- bridge`, including stale-result dropping and shutdown.

## 2. Vault Workspace

- [ ] 2.1 [MASTER-ONLY] Implement the vault service over `pk-store`: open, unlock, lock with erasure, summaries, detail and field decryption, mutations. Verify: `cargo test -p pk-services -- vault`, including the disk marker-string scan.
- [ ] 2.2 [MASTER-ONLY] Implement auto-lock with OS session events (sleep, screen lock, user switch) for the three platforms in `pk-platform`. Verify: `cargo test -p pk-platform -- session` and a recorded manual check on each OS.
- [ ] 2.3 [MASTER-ONLY] Implement onboarding authentication (server URL, OPAQUE, second factor, token rotation) and the unlock screen as the canonical view pattern. Verify: `cargo test -p pk-app -- unlock` against a local `pk-server`.
- [ ] 2.4 [DELEGATE: pi-deepseek] Build the three-pane shell with navigation tree and narrow-width behavior, following 2.3. Files: `crates/pk-app/src/views/{workspace,nav}.rs`, `crates/pk-app/tests/workspace.rs`. Verify: `cargo test -p pk-app -- workspace`.
- [ ] 2.5 [DELEGATE: pi-deepseek] Implement the search service on `nucleo` with ranking and stale-query dropping. Files: `crates/pk-services/src/search.rs`, `crates/pk-services/tests/search.rs`, `crates/pk-services/benches/search.rs`. Verify: `cargo test -p pk-services -- search && cargo bench -p pk-services -- search` with p95 under 16 ms for 10,000 items.
- [ ] 2.6 [DELEGATE: pi-deepseek] Build the virtualized item list with selection, multi-select and context menu. Files: `crates/pk-app/src/views/item_list.rs`, `crates/pk-app/tests/item_list.rs`. Verify: `cargo test -p pk-app -- item_list`.
- [ ] 2.7 [DELEGATE: pi-deepseek] Build item detail views for login, passkey, card and identity with reveal, copy and re-conceal. Files: `crates/pk-app/src/views/detail/{mod,login,card,identity}.rs`, `crates/pk-app/tests/detail.rs`. Verify: `cargo test -p pk-app -- detail`.
- [ ] 2.8 [DELEGATE: pi-deepseek] Build detail views for note, SSH key, API key, custom fields and attachments. Files: `crates/pk-app/src/views/detail/{note,ssh_key,api_key,extras}.rs`, `crates/pk-app/tests/detail_extra.rs`. Verify: `cargo test -p pk-app -- detail_extra`.
- [ ] 2.9 [DELEGATE: pi-deepseek] Build the edit form for login, card and identity with validation and the unsaved-changes dialog. Files: `crates/pk-app/src/views/edit/{mod,login,card,identity}.rs`, `crates/pk-app/tests/edit.rs`. Verify: `cargo test -p pk-app -- edit`.
- [ ] 2.10 [DELEGATE: pi-deepseek] Build the edit forms for the remaining types and the generator panel with history. Files: `crates/pk-app/src/views/edit/{note,ssh_key,api_key}.rs`, `crates/pk-app/src/views/generator.rs`, `crates/pk-app/tests/edit_extra.rs`. Verify: `cargo test -p pk-app -- edit_extra`.
- [ ] 2.11 [DELEGATE: pi-deepseek] Implement sync (delta pull, push queue, WebSocket with backoff) over `pk-store`. Files: `crates/pk-services/src/sync/{mod,ws}.rs`, `crates/pk-services/tests/sync.rs`. Verify: `cargo test -p pk-services -- sync` against a local `pk-server`.
- [ ] 2.12 [DELEGATE: pi-deepseek] Build the conflict comparison view. Files: `crates/pk-app/src/views/conflict.rs`, `crates/pk-app/tests/conflict.rs`. Verify: `cargo test -p pk-app -- conflict`.
- [ ] 2.13 [DELEGATE: pi-deepseek] Build settings for shortcuts, appearance, scale, language and lock behavior with conflict warnings. Files: `crates/pk-app/src/views/settings/{mod,shortcuts,appearance,security}.rs`, `crates/pk-app/tests/settings.rs`. Verify: `cargo test -p pk-app -- settings`.

## 3. Biometrics, Memory and Clipboard

- [ ] 3.1 [MASTER-ONLY] Implement process hardening and the redacting panic hook before any secret is loaded. Verify: `cargo test -p pk-platform -- hardening`, and a forced abort leaves no core file on each OS.
- [ ] 3.2 [MASTER-ONLY] Implement `BiometricVault` for macOS (Keychain with `biometryCurrentSet`). Verify: `cargo test -p pk-platform -- biometric_contract` and a recorded device check including fingerprint change.
- [ ] 3.3 [MASTER-ONLY] Implement `BiometricVault` for Windows (Hello signature derivation with the double-sign check). Verify: the same contract tests and a recorded device check including credential reset.
- [ ] 3.4 [MASTER-ONLY] Implement `BiometricVault` for Linux (`oo7`, polkit policy file, optional PIN layer) and the limitation notice. Verify: the same contract tests with a mock Secret Service, plus a recorded fingerprint check.
- [ ] 3.5 [DELEGATE: pi-deepseek] Build the biometric settings and unlock UI over the trait, including unavailable reasons and retry limits. Files: `crates/pk-app/src/views/settings/biometrics.rs`, `crates/pk-app/tests/biometrics.rs`. Verify: `cargo test -p pk-app -- biometrics`.
- [ ] 3.6 [MASTER-ONLY] Implement sensitive clipboard writes, verified clearing, clear on lock and exit, and the Wayland ownership path. Verify: `cargo test -p pk-platform -- clipboard`, plus a recorded Windows clipboard-history check.
- [ ] 3.7 [DELEGATE: pi-deepseek] Implement capture protection for Windows and macOS and the per-platform status shown in settings. Files: `crates/pk-platform/src/capture.rs`, `crates/pk-platform/tests/capture.rs`. Verify: `cargo test -p pk-platform -- capture`.

## 4. Launcher and Browser Bridge

- [ ] 4.1 [MASTER-ONLY] Implement the hotkey service (global-hotkey, Wayland portal, `--launcher` command, conflict reporting) and the warm launcher window. Verify: `cargo test -p pk-platform -- hotkey` and `cargo run -p pk-app -- --bench-launcher` with p95 under 50 ms.
- [ ] 4.2 [DELEGATE: pi-deepseek] Build the launcher view and copy, open and show actions on 4.1. Files: `crates/pk-app/src/views/launcher.rs`, `crates/pk-app/tests/launcher.rs`. Verify: `cargo test -p pk-app -- launcher`.
- [ ] 4.3 [MASTER-ONLY] Implement the protected local endpoint for the three platforms with peer checks and unsafe-path refusal. Verify: `cargo test -p pk-bridge -- endpoint`, including a second-user test in the Linux CI container.
- [ ] 4.4 [MASTER-ONLY] Implement `pk-nm-host` as an opaque relay with extension identifier checks. Verify: `cargo test -p pk-nm-host`, and a capture test finds no marker strings.
- [ ] 4.5 [MASTER-ONLY] Implement pairing, pinning, revocation, unlock requests with rate limits, and lock broadcast (needs CR-3, CR-8 and CR-9 from `pk-core` v0.3.0, with one handshake per pairing). Verify: `cargo test -p pk-bridge -- pairing unlock lock`.
- [ ] 4.6 [DELEGATE: pi-deepseek] Implement browser detection, manifest installation, verification, repair and removal. Files: `crates/pk-bridge/src/manifests/{mod,linux,macos,windows}.rs`, `crates/pk-bridge/tests/manifests.rs`. Verify: `cargo test -p pk-bridge -- manifests`.
- [ ] 4.7 [DELEGATE: pi-deepseek] Build the browser integration screen: detected browsers, pairing words, paired list and revocation. Files: `crates/pk-app/src/views/settings/browsers.rs`, `crates/pk-app/tests/browsers.rs`. Verify: `cargo test -p pk-app -- browsers`.
- [ ] 4.8 [MASTER-ONLY] Implement open-and-fill (needs CR-5) and run the bridge against the real extension in Chrome and Firefox. Verify: `cargo xtask e2e-bridge --browser chrome` and `--browser firefox` pass pairing, unlock, lock and open-and-fill.

## 5. SSH Agent

- [ ] 5.1 [MASTER-ONLY] Implement the agent daemon, key listing, signing without SHA-1, session binding, forwarding detection and allowed-host rules. Verify: `cargo test -p pk-ssh` and an integration test signing in to a containerized `sshd` with OpenSSH.
- [ ] 5.2 [MASTER-ONLY] Implement process inspection and the approval broker with timeouts, limited-time approvals and denial on lock. Verify: `cargo test -p pk-ssh -- approval`.
- [ ] 5.3 [DELEGATE: pi-deepseek] Build the SSH approval window over the broker. Files: `crates/pk-app/src/views/approval/ssh.rs`, `crates/pk-app/tests/ssh_approval.rs`. Verify: `cargo test -p pk-app -- ssh_approval`.
- [ ] 5.4 [DELEGATE: pi-deepseek] Implement SSH key generation, import, export and fingerprints with `ssh-key`. Files: `crates/pk-services/src/ssh_keys.rs`, `crates/pk-services/tests/ssh_keys.rs`. Verify: `cargo test -p pk-services -- ssh_keys`, comparing with `ssh-keygen -lf`.
- [ ] 5.5 [DELEGATE: pi-deepseek] Build SSH agent settings with per-OS setup instructions and conflict detection. Files: `crates/pk-app/src/views/settings/ssh.rs`, `crates/pk-app/tests/ssh_settings.rs`. Verify: `cargo test -p pk-app -- ssh_settings`.

## 6. Health and Import

- [ ] 6.1 [DELEGATE: pi-deepseek] Implement the local health analyses (reused, weak, old, insecure address, expiring, missing second factor). Files: `crates/pk-services/src/health/{mod,rules}.rs`, `crates/pk-services/tests/health.rs`. Verify: `cargo test -p pk-services -- health` with 10,000 items under 5 seconds.
- [ ] 6.2 [DELEGATE: pi-deepseek] Implement opt-in breach checks through the server proxy with not-checked states. Files: `crates/pk-services/src/health/breach.rs`, `crates/pk-services/tests/breach.rs`. Verify: `cargo test -p pk-services -- breach`, asserting that only five-character prefixes are sent.
- [ ] 6.3 [DELEGATE: pi-deepseek] Build the Vault Health dashboard. Files: `crates/pk-app/src/views/health.rs`, `crates/pk-app/tests/health.rs`. Verify: `cargo test -p pk-app -- health`.
- [ ] 6.4 [MASTER-ONLY] Implement the atomic import service with preview, duplicate detection and encryption before commit. Verify: `cargo test -p pk-services -- import`, including failure injection at each step.
- [ ] 6.5 [DELEGATE: pi-deepseek] Build the import wizard with preview, warnings and the export-removal step using the exact wording from the spec. Files: `crates/pk-app/src/views/import.rs`, `crates/pk-app/tests/import.rs`. Verify: `cargo test -p pk-app -- import`.

## 7. Agent Access Scaffold

- [ ] 7.1 [MASTER-ONLY] Define the `ApprovalRequest` backend trait, queue, arming delay, text sanitizing and simulated client. Verify: `cargo test -p pk-bridge -- agent_approval`, including misleading text, timeout and lock.
- [ ] 7.2 [DELEGATE: pi-deepseek] Build the agent approval window. Files: `crates/pk-app/src/views/approval/agent.rs`, `crates/pk-app/tests/agent_approval.rs`. Verify: `cargo test -p pk-app -- agent_approval`.
- [ ] 7.3 [DELEGATE: pi-deepseek] Build the agents, grants and audit views with revoke, stop-all and chain-verification state. Files: `crates/pk-app/src/views/agents/{mod,grants,audit}.rs`, `crates/pk-app/tests/agents.rs`. Verify: `cargo test -p pk-app -- agents`.

## 8. Packaging and Release Gates

- [ ] 8.1 [DELEGATE: pi-deepseek] Add Linux packages with desktop entry, polkit policy, icons and host registration. Files: `packaging/linux/{deb.toml,rpm.spec,appimage.yml,com.pk.desktop.policy,flatpak.yml}`. Verify: `cargo xtask package linux`, then install and remove in clean Debian and Fedora containers.
- [ ] 8.2 [MASTER-ONLY] Add macOS signing, entitlements and notarization and the signed Windows installer, driven by CI secrets. Verify: `spctl -a -vv` on macOS and `signtool verify /pa` on Windows pass; without credentials the job builds unsigned nightlies.
- [ ] 8.3 [DELEGATE: pi-deepseek] Implement the performance suite: cold start, idle memory and CPU, scroll frame times, launcher. Files: `tests/perf/{main,metrics}.rs`, `.github/workflows/perf.yml`. Verify: `cargo xtask perf --gate`.
- [ ] 8.4 [MASTER-ONLY] Implement signed update checks and review the bridge, SSH, biometric and approval code, recording results in `docs/security-review.md`. Verify: `cargo test -p pk-services -- update`, no open high or medium findings, and `cargo audit` is clean.
- [ ] 8.5 [MASTER-ONLY] Run the full acceptance pass on Linux, macOS and Windows for all four capabilities. Verify: `cargo test --workspace && cargo xtask perf --gate`, with the completed checklist in `docs/acceptance.md`.
