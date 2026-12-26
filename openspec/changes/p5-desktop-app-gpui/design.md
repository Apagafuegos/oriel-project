# Design

## Context

`oriel-desktop` is the Priority-5 repository. It links `oriel-core` natively, so it has no foreign-function boundary, and it is the only client that brokers trust for others: browsers, SSH clients and, in Phase 7, agents.

```text
oriel-desktop/                      # Cargo workspace, edition 2024
├── crates/
│   ├── oriel-ui/                   # the ONLY crate importing gpui / gpui-component
│   ├── oriel-app/                  # binary: views, view models, app wiring
│   ├── oriel-services/             # Tokio side: vault, sync, search, health, import (no UI types)
│   ├── oriel-platform/             # keyring, biometrics, clipboard, hotkey, capture, session events
│   ├── oriel-bridge/               # local endpoint, pairing, unlock, launcher and agent messages
│   ├── oriel-ssh/                  # SSH agent
│   └── oriel-nm-host/              # tiny relay binary: std + endpoint client only
├── packaging/{linux,macos,windows}/
└── tests/{ui,platform,perf}/
```

## Goals / Non-Goals

**Goals:**
- One process that is quick enough to stay out of the way and strict enough to be the approval authority.
- GPUI churn contained in one crate.
- Platform guarantees described as they are, including where Linux is weaker.

**Non-Goals:**
- Protection from an attacker with root, or with code execution in the user's session who can patch the application.
- Auto-type into arbitrary windows.
- Feature parity with every Bitwarden organization screen.

## Decisions

### 1. Pinned stack

| Crate | Pin (`=` in Cargo.toml) | Use |
|---|---|---|
| Rust | `1.100.1` | Toolchain, in `rust-toolchain.toml` |
| `gpui`, `gpui_platform` | `=0.3.0` | UI framework, pre-1.0, and its windows on each system |
| `gpui-component` | `=1.0.0` | Inputs, lists, dialogs, menus |
| `tokio` | `1.x` | Service runtime |
| `nucleo` | `0.5` | Fuzzy matching on worker threads |
| `oo7`, `zbus_polkit`, `ashpd` | exact | Linux Secret Service, polkit, portals |
| `security-framework`, `objc2-local-authentication` | exact | macOS Keychain and Touch ID |
| `windows` | exact | Windows Hello, capture affinity, named pipes |
| `global-hotkey`, `arboard` | exact | Hotkey, clipboard |
| `ssh-agent-lib`, `ssh-key` | exact | SSH agent |

`gpui-component` 1.0.0 itself requires `gpui =0.3.0`, so the two always move together. Task 1.2 confirms that the lockfile holds a single `gpui` and that the pair runs on all three OSes; any change of pins is recorded in this table.

**Rule:** `oriel-ui` re-exports a small vocabulary (`Button`, `TextField`, `SecretField`, `VirtualList`, `SplitPane`, `Dialog`, `Theme`, `Keymap`). It also re-exports the few GPUI traits views must implement (`Render`, `Context`, `Window`). `cargo deny` bans `gpui*` as a direct dependency of every other crate, including `oriel-app`. The `actions!` macro needs `gpui` by that name, so all actions live in the keymap of `oriel-ui`.

### 2. Runtime bridge

GPUI owns the main thread; services live on a dedicated multi-thread Tokio runtime. `ServiceHandle` belongs to `oriel-services` and is UI-free; the adapter that turns its futures into view updates lives in `oriel-ui`.

```rust
pub struct ServiceHandle { tx: tokio::sync::mpsc::Sender<Command>, events: async_broadcast::Receiver<Event> }
impl ServiceHandle {
    /// Dropping the returned future cancels delivery, not work already committed.
    pub fn call<Q: Request>(&self, req: Q) -> impl Future<Output = Result<Q::Reply, ServiceError>> + Send + 'static;
}
```

- Services never see UI types. Views hold view models fed by `Event`.
- Every request carries a generation number, so late search or sync results are dropped.
- Secrets cross as `Zeroizing` values with a short-lived owner and are never stored in view models. Text shown on screen necessarily passes through GPUI's text layout, whose caches cannot be erased. Re-concealing drops references, and this residual exposure is documented.

### 3. Vault data flow

At unlock, summaries (no secrets) are decrypted in chunks into an `Arc<[ItemSummary]>` and a `nucleo` index. Details are decrypted on selection, and secret fields on reveal or copy. `uniform_list` rows have a fixed height and take pre-shaped strings to stay within 8.3 ms per frame.

One table in `oriel-services` (`detail.rs`) lists the fields of every item type in order and says which are secret. One view shows them all, so a new type or field needs no new view, and no view decides what is secret.

The app uses the released `oriel-core` v0.6.0. `LocalVault` and `Sync` of `oriel-client` hold the vault and the queue of changes, behind `ServiceHandle`. The store of v0.6.0 has another file name (`vault-<user>-2.db`), because the new version empties an older one but still counts it as synced. The older file is deleted at the next sign-in or unlock with the password; it only had copies of what the server has.

Editing works on a draft with all secrets of one item. What the app does not know about the item stays in it. If the server takes an earlier change of the same device while the user edits, that is no conflict. If another device has changed the item, both versions are kept. Items in the trash show their name only, until they are restored.

### 4. Biometric unlock per platform

| | Protects the wrapped secret with | On enrollment change | Honest limit |
|---|---|---|---|
| macOS | Data-protection Keychain, `WhenPasscodeSetThisDeviceOnly` + `biometryCurrentSet` | Item becomes unreadable | Needs a signed, entitled build; development builds have no biometrics |
| Windows | `KeyCredentialManager` signs a fixed random challenge; HKDF of the signature is the wrapping key | Unwrap fails | Relies on the signature being deterministic (RSA PKCS#1 v1.5); checked at enrollment by signing twice |
| Linux | Secret Service item + polkit check in our process | Not detectable | polkit authorizes, it does not encrypt: a process of the same user can read an unlocked keyring. An optional PIN adds an Argon2id layer |

A `LAContext` boolean or a polkit "yes" alone never unlocks: a key must come from the protected store. That key is random and made for this purpose. The user key of the vault lies in the data folder, sealed under it by `oriel-core`; with a PIN, it is wrapped a second time with Argon2id. Neither the file nor the store is enough alone, and neither holds the master password.

```rust
pub trait BiometricVault: Send + Sync {
    fn availability(&self) -> Answer<'_, Availability>;   // Ready, or why not
    fn is_weak(&self) -> bool;                            // other programs of the user could get at the key
    fn store(&self, id: &str, key: &[u8]) -> Answer<'_, Result<(), BiometricError>>;
    fn release(&self, id: &str) -> Answer<'_, Result<Zeroizing<Vec<u8>>, BiometricError>>;
    fn remove(&self, id: &str) -> Answer<'_, Result<(), BiometricError>>;
    fn cancel(&self) -> Answer<'_, ()>;
}
```

- Failures and the date of the last master password are kept in the same file. An attempt is counted before it starts, so that closing the app does not give another one. They are software state: whoever can write the user's files can reset them.
- Linux: packages install `com.oriel.desktop.policy` with `auth_self` for the active session only. polkit then accepts what the system accepts for the user, which includes the login password. The setup screen says so.

### 5. Process hardening

Before loading any secret: Linux `prctl(PR_SET_DUMPABLE, 0)` and `RLIMIT_CORE = 0`; macOS `RLIMIT_CORE = 0`, hardened runtime without the get-task-allow entitlement; Windows excludes key pages from error reports and sets process mitigation policies. Keys sit in the `oriel-core` locked arena. The panic hook prints type and location only.

### 6. Clipboard and capture

- `arboard` with history exclusion: Linux `x-kde-passwordManagerHint`, macOS concealed and transient types, Windows exclusion formats. The clear task compares a keyed hash of the content rather than keeping the secret.
- On Wayland the clipboard may be unreadable without focus. The app then relies on selection ownership: still the owner means clear, otherwise leave.
- Capture: Windows `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)`; macOS `NSWindow.sharingType = .none`, which newer ScreenCaptureKit-based capture may ignore, so it is presented as best effort; Linux has no equivalent.

### 7. Quick Launcher

The launcher window is created each time and closed after use, so that no hidden window holds the vault. The app goes on running after its last window is closed, while the hotkey is on or a browser is paired. `global-hotkey` serves Windows, macOS and X11; Wayland uses the GlobalShortcuts portal through `ashpd`. A single-instance command (`oriel-desktop --launcher`) covers other desktops. Wayland compositors may refuse to place or raise a window, so centering is requested, not assumed.

### 8. Browser bridge

```text
extension ══ Noise-XX + X-Wing, end to end ══════════════════ oriel-desktop
    └─ native messaging (JSON, base64 frames) ─ oriel-nm-host ─ local endpoint ─┘   (host sees ciphertext only)
```

- **The host is a relay, not a Noise endpoint.** This depends on CR-3 in `p4-browser-extension` design.md section 12. If the Backend Master refuses CR-3, unlock-with-desktop is deferred here too.
- Endpoint: Unix socket in `$XDG_RUNTIME_DIR/oriel/` (directory `0700`, socket `0600`) with peer-credential checks; the App Group container on macOS; a named pipe with a current-user DACL, first-instance flag and remote clients rejected on Windows.
- Messages, from `oriel-ipc-proto`: `bridge/hello`, `unlock/request`, `lock/broadcast`, `vault/changed`, `agent/fill`, plus `fill/open` (CR-5).
- Same-user malware can start the host itself. Pairing with pinned identities is what stops it from acting as the browser; it cannot stop it from reading that user's browser profile.

- One connection at a time may try to pair. A second one that comes while the user compares words is refused, and the first one goes on. Ending the pairing instead would let any program of the user stop every attempt. A failed handshake ends the pairing.
- While the vault is open, unlocking a browser needs the master password or a fingerprint, unless the user has chosen to unlock both together. While it is locked, the unlock screen has a checkbox for the browser that asks.
- The keys of the app and those of the paired browsers are in `browsers.json`, in the folder of the app with mode `0700`. They must work while the vault is locked. They identify the app and open nothing.
- The Chromium extension has a fixed identifier through the `key` in its manifest, because the registration has to name it.

Registration paths cover Chrome, Chromium, Edge, Brave, Vivaldi and Firefox per OS, written atomically, with a manifest naming only the published extension identifiers.

### 9. SSH agent

- `ssh-agent-lib` session per connection. The Unix socket has the same protections as the bridge; Windows uses the `openssh-ssh-agent` pipe.
- Process identity comes from peer credentials (`SO_PEERCRED`, `LOCAL_PEERPID`, `GetNamedPipeClientProcessId`) and is captured at connect time. It is **advisory**: process names can be faked and identifiers reused, and the prompt says "reported by the system".
- Destination comes from the `session-bind@openssh.com` extension: the agent verifies the host-key signature over the session identifier, then looks up `known_hosts`. That is what permits remembered approvals.
- Multiple hops in the bind chain, or `is_forwarding`, mark a request as remote.

### 10. Vault Health and import

Reuse detection groups by an HMAC under the `oriel-reuse-index` key, never by plaintext. Breach checks use `/api/v1/breach/range/{prefix5}`. The 2fa.directory dataset is bundled at release and refreshed as one whole file through the release channel.

Import parses in `oriel-domain`, builds encrypted envelopes in memory and commits in one `oriel-store` transaction. Duplicate detection compares the normalized address, username and secret HMAC.

### 11. Agent Access screens

The queue is modal to the application, one request at a time, in arrival order. Buttons arm after 500 ms, deny has focus, and agent-supplied text is length-limited, stripped of control and bidirectional characters and visually quoted. The backend is a trait implemented by a simulated client now and by the Phase 7 IPC later:

```rust
pub struct ApprovalRequest { pub id: Ulid, pub principal: VerifiedPrincipal, pub operation: AgentOperation,
    pub item: ItemLabel, pub target: VerifiedTarget, pub untrusted_reason: Option<String>, pub expires_at: Timestamp }
pub enum ApprovalDecision { DenyOnce, AllowOnce, AllowUntil(Timestamp) }
```

### 12. Alternatives considered

- **Tauri or Electron:** rejected on cold start, idle memory and a second JavaScript trust boundary.
- **Iced, Slint, egui:** rejected; GPUI's text quality, virtualization and keyboard model suit a dense vault list.
- **PAM on Linux:** rejected; it would handle the login password, and polkit already drives fingerprint agents.
- **Native host with its own unlock logic:** rejected; it would double the places that can hold a session.

## Risks / Trade-offs

- **GPUI breaking changes:** *Mitigation:* exact pins, one importing crate, upgrades as separate changes with visual snapshots.
- **Accessibility depends on what GPUI exposes to screen readers.** *Mitigation:* task 1.4 measures it per OS early; the results are published and gaps are filed upstream. No claim is made without a test.
- **Memory target of 80 MB includes GPU buffers on some drivers.** *Mitigation:* measured on a fixed reference machine, with renderer memory reported separately.
- **Flatpak limits native messaging and SSH sockets.** *Mitigation:* `.deb`, `.rpm` and AppImage are the primary Linux packages; the Flatpak listing states the limits.
- **Windows Hello key behavior varies by hardware.** *Mitigation:* the double-sign check at enrollment refuses devices with non-deterministic signatures.
- **Signing and notarization need paid developer accounts.** *Mitigation:* unsigned nightly builds without biometrics until the user supplies credentials.
