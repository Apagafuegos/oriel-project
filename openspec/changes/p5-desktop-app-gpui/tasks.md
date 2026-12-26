# Tasks

> **Delegation rule:** The Frontend Master (`claudeAgent/claude-opus-5-5`) implements `[MASTER-ONLY]` tasks directly. `[DELEGATE: pi-deepseek]` goes to `pi/fireworks/accounts/fireworks/routers/deepseek-flash-latest`; `[DELEGATE: vibe-deepseek]` goes to `acpRegistry_mistral_vibe/deepseek-v4-1-flash-1017`.
> **Every DeepSeek prompt MUST begin with:** `"Don't overthink too much. Do exactly this bounded task, then stop."`
> Every delegated task is capped at 300 changed lines and 5 files; if it does not fit, the Master splits it before delegating. All paths are in the `oriel-desktop` repository.

## 1. Workspace and UI Foundation

- [x] 1.1 [MASTER-ONLY] Create the Cargo workspace, toolchain pin, `deny.toml` (including the direct `gpui` dependency ban outside `oriel-ui`), lint policy and a three-OS CI matrix. Verify: `cargo check --workspace && cargo clippy --workspace --all-targets -- -D warnings && cargo deny check`.
- [ ] 1.2 [MASTER-ONLY] Pin `gpui` and `gpui-component`, prove a single resolved `gpui`, and open a themed window on Linux, macOS and Windows with a readable error when no GPU is available. Verify: `cargo tree -i gpui` resolves without an ambiguity error, and `cargo run -p oriel-app -- --smoke` exits 0 on all three OSes.
  - Done: single `gpui`, themed window and `--smoke` on Linux. Open: macOS, Windows and the message without a GPU.
- [ ] 1.3 [MASTER-ONLY] Implement the `oriel-ui` core: theme from `oriel-theme`, keymap, focus ring, `Button`, `TextField`, `SecretField`, `VirtualList`, `SplitPane` and `Dialog`, plus a gallery binary. Verify: `cargo test -p oriel-ui && cargo run -p oriel-ui --example gallery -- --snapshot`.
  - Done: theme, keymap, focus ring, `Button`, `TextField`, concealed values, scrollbar. Open: `SplitPane`, `Dialog`, gallery.
- [ ] 1.4 [MASTER-ONLY] Measure screen-reader exposure on each OS with the gallery and record results and gaps in `docs/accessibility.md`. Verify: the document lists reader, OS version and result for each core component.
- [x] 1.5 [MASTER-ONLY] Implement the Tokio bridge (`ServiceHandle`, events, generation numbers, cancellation) and a mock service. Verify: `cargo test -p oriel-services -- bridge`, including stale-result dropping and shutdown.

## 2. Vault Workspace

- [ ] 2.1 [MASTER-ONLY] Implement the vault service over `oriel-store`: open, unlock, lock with erasure, summaries, detail and field decryption, mutations. Verify: `cargo test -p oriel-services -- vault`, including the disk marker-string scan.
  - Done, on `LocalVault` of `oriel-client` 0.6.0 instead of `oriel-store`: also create, change, trash and restore. Open: the disk marker-string scan.
- [ ] 2.2 [MASTER-ONLY] Implement auto-lock with OS session events (sleep, screen lock, user switch) for the three platforms in `oriel-platform`. Verify: `cargo test -p oriel-platform -- session` and a recorded manual check on each OS.
  - Done: lock when idle and after the clock jumps, as after sleep. Open: the events of the three systems.
- [x] 2.3 [MASTER-ONLY] Implement onboarding authentication (server URL, OPAQUE, second factor, token rotation) and the unlock screen as the canonical view pattern. Verify: `cargo test -p oriel-app -- unlock` against a local `oriel-server`.
- [x] 2.4 [DELEGATE: pi-deepseek] Build the three-pane shell with navigation tree and narrow-width behavior, following 2.3. Files: `crates/oriel-app/src/views/{workspace,nav}.rs`, `crates/oriel-app/tests/workspace.rs`. Verify: `cargo test -p oriel-app -- workspace`.
- [x] 2.5 [DELEGATE: pi-deepseek] Implement the search service on `nucleo` with ranking and stale-query dropping. Files: `crates/oriel-services/src/search.rs`, `crates/oriel-services/tests/search.rs`, `crates/oriel-services/benches/search.rs`. Verify: `cargo test -p oriel-services -- search && cargo bench -p oriel-services -- search` with p95 under 16 ms for 10,000 items.
- [ ] 2.6 [DELEGATE: pi-deepseek] Build the virtualized item list with selection, multi-select and context menu. Files: `crates/oriel-app/src/views/item_list.rs`, `crates/oriel-app/tests/item_list.rs`. Verify: `cargo test -p oriel-app -- item_list`.
  - Done: virtualized list with selection by mouse and keys. Open: multi-select and context menu.
- [ ] 2.7 [DELEGATE: pi-deepseek] Build item detail views for login, passkey, card and identity with reveal, copy and re-conceal. Files: `crates/oriel-app/src/views/detail/{mod,login,card,identity}.rs`, `crates/oriel-app/tests/detail.rs`. Verify: `cargo test -p oriel-app -- detail`.
  - Done: one view for every type, in `views/detail.rs`. Open: tests of reveal and re-conceal in the view.
- [ ] 2.8 [DELEGATE: pi-deepseek] Build detail views for note, SSH key, API key, custom fields and attachments. Files: `crates/oriel-app/src/views/detail/{note,ssh_key,api_key,extras}.rs`, `crates/oriel-app/tests/detail_extra.rs`. Verify: `cargo test -p oriel-app -- detail_extra`.
  - Done: note, SSH key, API key and custom fields, in the same view. Open: attachments.
- [ ] 2.9 [DELEGATE: pi-deepseek] Build the edit form for login, card and identity with validation and the unsaved-changes dialog. Files: `crates/oriel-app/src/views/edit/{mod,login,card,identity}.rs`, `crates/oriel-app/tests/edit.rs`. Verify: `cargo test -p oriel-app -- edit`.
  - Done for every kind of item in `views/form.rs`, with the discard question, tags and favorites. Open: the match rule of a website in the form.
- [ ] 2.10 [DELEGATE: pi-deepseek] Build the edit forms for the remaining types and the generator panel with history. Files: `crates/oriel-app/src/views/edit/{note,ssh_key,api_key}.rs`, `crates/oriel-app/src/views/generator.rs`, `crates/oriel-app/tests/edit_extra.rs`. Verify: `cargo test -p oriel-app -- edit_extra`.
  - Done: all kinds in `views/form.rs`, custom fields, and the generator, which replaces an existing password only when the user takes the new one. Open: the history of the generator.
- [ ] 2.11 [DELEGATE: pi-deepseek] Implement sync (delta pull, push queue, WebSocket with backoff) over `oriel-store`. Files: `crates/oriel-services/src/sync/{mod,ws}.rs`, `crates/oriel-services/tests/sync.rs`. Verify: `cargo test -p oriel-services -- sync` against a local `oriel-server`.
  - Done: pull and push queue with `Sync` of `oriel-client`, at sign-in, at unlock, every minute and after each change. Open: WebSocket.
- [ ] 2.12 [DELEGATE: pi-deepseek] Build the conflict comparison view. Files: `crates/oriel-app/src/views/conflict.rs`, `crates/oriel-app/tests/conflict.rs`. Verify: `cargo test -p oriel-app -- conflict`.
- [ ] 2.13 [DELEGATE: pi-deepseek] Build settings for shortcuts, appearance, scale, language and lock behavior with conflict warnings. Files: `crates/oriel-app/src/views/settings/{mod,shortcuts,appearance,security}.rs`, `crates/oriel-app/tests/settings.rs`. Verify: `cargo test -p oriel-app -- settings`.
  - Done: the page, with unlocking by fingerprint. Open: the rest.

## 3. Biometrics, Memory and Clipboard

- [ ] 3.1 [MASTER-ONLY] Implement process hardening and the redacting panic hook before any secret is loaded. Verify: `cargo test -p oriel-platform -- hardening`, and a forced abort leaves no core file on each OS.
  - Done: hardening on Linux and the panic hook. Open: macOS, Windows and the forced-abort check.
- [ ] 3.2 [MASTER-ONLY] Implement `BiometricVault` for macOS (Keychain with `biometryCurrentSet`). Verify: `cargo test -p oriel-platform -- biometric_contract` and a recorded device check including fingerprint change.
- [ ] 3.3 [MASTER-ONLY] Implement `BiometricVault` for Windows (Hello signature derivation with the double-sign check). Verify: the same contract tests and a recorded device check including credential reset.
- [ ] 3.4 [MASTER-ONLY] Implement `BiometricVault` for Linux (`oo7`, polkit policy file, optional PIN layer) and the limitation notice. Verify: the same contract tests with a mock Secret Service, plus a recorded fingerprint check.
  - Done: implementation, policy file, PIN and notice; tested with a real GNOME Keyring and stand-ins for polkit and the reader. Open: the recorded check with a real reader, KDE Wallet, and the round trip before reporting success where the system allows it without a second question.
- [x] 3.5 [MASTER-ONLY] Build the offer after the first password unlock, the biometric settings and the unlock UI over the trait, including unavailable reasons and retry limits. Moved to the Master because the views handle the PIN and the master password. Files: `crates/oriel-app/src/views/{settings,door,workspace}.rs`. Verify: `cargo test -p oriel-services --test biometrics && cargo test -p oriel-app`.
- [ ] 3.6 [MASTER-ONLY] Implement sensitive clipboard writes, verified clearing, clear on lock and exit, and the Wayland ownership path. Verify: `cargo test -p oriel-platform -- clipboard`, plus a recorded Windows clipboard-history check.
  - Done: sensitive writes, verified clearing, clearing on lock and exit; checked on X11. Open: Wayland and the Windows clipboard-history check.
- [ ] 3.7 [DELEGATE: pi-deepseek] Implement capture protection for Windows and macOS and the per-platform status shown in settings. Files: `crates/oriel-platform/src/capture.rs`, `crates/oriel-platform/tests/capture.rs`. Verify: `cargo test -p oriel-platform -- capture`.

## 4. Launcher and Browser Bridge

- [ ] 4.1 [MASTER-ONLY] Implement the hotkey service (global-hotkey, Wayland portal, `--launcher` command, conflict reporting) and the warm launcher window. Verify: `cargo test -p oriel-platform -- hotkey` and `cargo run -p oriel-app -- --bench-launcher` with p95 under 50 ms.
  - Done: the keys, the portal, `--launcher` and the report of a conflict. The window is created when it is asked for, not kept warm. Open: `--bench-launcher` and the 50 ms limit, and a check on a Wayland desktop.
- [x] 4.2 [DELEGATE: pi-deepseek] Build the launcher view and copy, open and show actions on 4.1. Files: `crates/oriel-app/src/views/launcher.rs`, `crates/oriel-app/tests/launcher.rs`. Verify: `cargo test -p oriel-app -- launcher`.
  - Done in `views/launcher.rs`: open and fill, open and copy, copy user name, password and code, show in vault.
- [ ] 4.3 [MASTER-ONLY] Implement the protected local endpoint for the three platforms with peer checks and unsafe-path refusal. Verify: `cargo test -p oriel-bridge -- endpoint`, including a second-user test in the Linux CI container.
  - Done in the crate `oriel-endpoint` for Unix and Windows. macOS uses a folder of the user instead of the App Group. Open: the test with a second user.
- [x] 4.4 [MASTER-ONLY] Implement `oriel-nm-host` as an opaque relay with extension identifier checks. Verify: `cargo test -p oriel-nm-host`, and a capture test finds no marker strings.
  - Done. The relay takes only the published identifiers, and its test finds no marker strings.
- [x] 4.5 [MASTER-ONLY] Implement pairing, pinning, revocation, unlock requests with rate limits, and lock broadcast (needs CR-3, CR-8 and CR-9 from `oriel-core` v0.3.0, with one handshake per pairing). Verify: `cargo test -p oriel-bridge -- pairing unlock lock`.
  - Done on `oriel-core` 0.6.0. While words are compared, a second connection is refused and the first one goes on, see design.md section 8.
- [ ] 4.6 [DELEGATE: pi-deepseek] Implement browser detection, manifest installation, verification, repair and removal. Files: `crates/oriel-bridge/src/manifests/{mod,linux,macos,windows}.rs`, `crates/oriel-bridge/tests/manifests.rs`. Verify: `cargo test -p oriel-bridge -- manifests`.
  - Done: detection, registration at start and on pairing, repair and removal, on Windows also when the app is uninstalled. Open: the same on Linux and macOS.
- [x] 4.7 [DELEGATE: pi-deepseek] Build the browser integration screen: detected browsers, pairing words, paired list and revocation. Files: `crates/oriel-app/src/views/settings/browsers.rs`, `crates/oriel-app/tests/browsers.rs`. Verify: `cargo test -p oriel-app -- browsers`.
  - Done in `views/settings/browsers.rs`.
- [ ] 4.8 [MASTER-ONLY] Implement open-and-fill (needs CR-5) and run the bridge against the real extension in Chrome and Firefox. Verify: `cargo xtask e2e-bridge --browser chrome` and `--browser firefox` pass pairing, unlock, lock and open-and-fill.
  - Done with Chromium and the real extension, by hand: pairing, unlock, refusal, lock from both sides, open and fill, and connecting again. Open: Firefox, and `cargo xtask e2e-bridge`.

## 5. SSH Agent

- [ ] 5.1 [MASTER-ONLY] Implement the agent daemon, key listing, signing without SHA-1, session binding, forwarding detection and allowed-host rules. Verify: `cargo test -p oriel-ssh` and an integration test signing in to a containerized `sshd` with OpenSSH.
- [ ] 5.2 [MASTER-ONLY] Implement process inspection and the approval broker with timeouts, limited-time approvals and denial on lock. Verify: `cargo test -p oriel-ssh -- approval`.
- [ ] 5.3 [DELEGATE: pi-deepseek] Build the SSH approval window over the broker. Files: `crates/oriel-app/src/views/approval/ssh.rs`, `crates/oriel-app/tests/ssh_approval.rs`. Verify: `cargo test -p oriel-app -- ssh_approval`.
- [ ] 5.4 [DELEGATE: pi-deepseek] Implement SSH key generation, import, export and fingerprints with `ssh-key`. Files: `crates/oriel-services/src/ssh_keys.rs`, `crates/oriel-services/tests/ssh_keys.rs`. Verify: `cargo test -p oriel-services -- ssh_keys`, comparing with `ssh-keygen -lf`.
- [ ] 5.5 [DELEGATE: pi-deepseek] Build SSH agent settings with per-OS setup instructions and conflict detection. Files: `crates/oriel-app/src/views/settings/ssh.rs`, `crates/oriel-app/tests/ssh_settings.rs`. Verify: `cargo test -p oriel-app -- ssh_settings`.

## 6. Health and Import

- [ ] 6.1 [DELEGATE: pi-deepseek] Implement the local health analyses (reused, weak, old, insecure address, expiring, missing second factor). Files: `crates/oriel-services/src/health/{mod,rules}.rs`, `crates/oriel-services/tests/health.rs`. Verify: `cargo test -p oriel-services -- health` with 10,000 items under 5 seconds.
- [ ] 6.2 [DELEGATE: pi-deepseek] Implement opt-in breach checks through the server proxy with not-checked states. Files: `crates/oriel-services/src/health/breach.rs`, `crates/oriel-services/tests/breach.rs`. Verify: `cargo test -p oriel-services -- breach`, asserting that only five-character prefixes are sent.
- [ ] 6.3 [DELEGATE: pi-deepseek] Build the Vault Health dashboard. Files: `crates/oriel-app/src/views/health.rs`, `crates/oriel-app/tests/health.rs`. Verify: `cargo test -p oriel-app -- health`.
- [ ] 6.4 [MASTER-ONLY] Implement the atomic import service with preview, duplicate detection and encryption before commit. Verify: `cargo test -p oriel-services -- import`, including failure injection at each step.
  - The core reads the files and imports them in one transaction, for every app: JSON and CSV of Bitwarden, and CSV of Chrome, Edge, Firefox, Safari, 1Password, LastPass, Proton Pass and KeePassXC. Folders become tags, because no app can make folders yet. Open: failure injection at each step.
- [x] 6.5 [DELEGATE: pi-deepseek] Build the import wizard with preview, warnings and the export-removal step using the exact wording from the spec. Files: `crates/oriel-app/src/views/import.rs`, `crates/oriel-app/tests/import.rs`. Verify: `cargo test -p oriel-app -- import`.
  - A card in Settings, `views/settings/import.rs`, tested with the shell.

## 7. Agent Access Scaffold

- [ ] 7.1 [MASTER-ONLY] Define the `ApprovalRequest` backend trait, queue, arming delay, text sanitizing and simulated client. Verify: `cargo test -p oriel-bridge -- agent_approval`, including misleading text, timeout and lock.
- [ ] 7.2 [DELEGATE: pi-deepseek] Build the agent approval window. Files: `crates/oriel-app/src/views/approval/agent.rs`, `crates/oriel-app/tests/agent_approval.rs`. Verify: `cargo test -p oriel-app -- agent_approval`.
- [ ] 7.3 [DELEGATE: pi-deepseek] Build the agents, grants and audit views with revoke, stop-all and chain-verification state. Files: `crates/oriel-app/src/views/agents/{mod,grants,audit}.rs`, `crates/oriel-app/tests/agents.rs`. Verify: `cargo test -p oriel-app -- agents`.

## 8. Packaging and Release Gates

- [ ] 8.1 [DELEGATE: pi-deepseek] Add Linux packages with desktop entry, polkit policy, icons and host registration. Files: `packaging/linux/{deb.toml,rpm.spec,appimage.yml,com.oriel.desktop.policy,flatpak.yml}`. Verify: `cargo xtask package linux`, then install and remove in clean Debian and Fedora containers.
  - Done: `scripts/package.sh` makes a .deb with desktop entry, polkit policy and icon. Open: rpm, AppImage and Flatpak.
- [ ] 8.2 [MASTER-ONLY] Add macOS signing, entitlements and notarization and the signed Windows installer, driven by CI secrets. Verify: `spctl -a -vv` on macOS and `signtool verify /pa` on Windows pass; without credentials the job builds unsigned nightlies.
  - Done: an unsigned .dmg and Windows installer from CI. Open: signing and notarization, which need paid accounts.
- [ ] 8.3 [DELEGATE: pi-deepseek] Implement the performance suite: cold start, idle memory and CPU, scroll frame times, launcher. Files: `tests/perf/{main,metrics}.rs`, `.github/workflows/perf.yml`. Verify: `cargo xtask perf --gate`.
- [ ] 8.4 [MASTER-ONLY] Implement signed update checks and review the bridge, SSH, biometric and approval code, recording results in `docs/security-review.md`. Verify: `cargo test -p oriel-services -- update`, no open high or medium findings, and `cargo audit` is clean.
- [ ] 8.5 [MASTER-ONLY] Run the full acceptance pass on Linux, macOS and Windows for all four capabilities. Verify: `cargo test --workspace && cargo xtask perf --gate`, with the completed checklist in `docs/acceptance.md`.
