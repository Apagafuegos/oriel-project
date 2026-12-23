# Proposal

## Why

The desktop app is the trusted hub of Oriel (`oriel`): it unlocks with OS biometrics, unlocks the browser extension, approves AI agent requests and serves SSH keys. Existing password managers use webview shells that start slowly and hold hundreds of megabytes; a native Rust and GPUI app shares `oriel-core` directly and can open its launcher in under 50 ms.

**Target repository:** `oriel-desktop` (independent repository, no monorepo). **Owner:** Frontend Master (`claudeAgent/claude-opus-5-5`). **Priority phase:** 5.

## What Changes

- Introduce the **`oriel-desktop`** repository: a native Linux, macOS and Windows application in Rust with GPUI, isolated behind an internal `oriel-ui` crate.
- **Vault workspace:** three-pane, keyboard-first, Bitwarden-familiar vault for all item types, instant fuzzy search and offline use over the shared encrypted store.
- **OS integration:** biometric unlock on Linux, macOS and Windows; auto-lock on system events; hardened process memory; sensitive clipboard handling; screen-capture protection where the OS provides it.
- **Quick Launcher:** global hotkey search with copy, open, and open-and-fill.
- **Browser bridge:** bundled `oriel-nm-host`, manifest install and repair, verified pairing and unlock-with-desktop.
- **SSH agent** with per-use approval naming the requesting process and target host.
- **Vault Health** reports, **Bitwarden import** wizard, and the **Agent Access** approval, grant and audit screens used by Phase 7.

**Out of scope / deferred:**
- The agent CLI, MCP server and blind proxy (`p7-agent-blind-secrets`); this change delivers the approval and audit UI and a simulated agent client for tests.
- Native autofill into other desktop applications (auto-type). It cannot verify its target reliably.
- Organization administration screens, Emergency Access setup, and FIDO CXF import/export (v1.1).
- A tray-only or headless daemon (`oriel-vaultd` belongs to `p7`), and plugin or theme systems.

## Capabilities

### New Capabilities
- `gpui-desktop-shell`: Native application shell, vault workspace, search, keyboard model, sync, locking behavior and performance limits.
- `os-biometrics-and-clipboard`: Biometric and keyring unlock per OS, process and memory hardening, clipboard hygiene and capture protection.
- `quick-launcher-and-nm-host`: Global launcher, open-and-fill, native messaging host, manifest installation, pairing and browser unlock.
- `ssh-agent-health-and-import`: SSH agent with per-use approval, Vault Health, Bitwarden import, and Agent Access approval and audit screens.

### Modified Capabilities

## Impact

- New repository `oriel-desktop`, publishing signed `.deb`, `.rpm`, AppImage and Flatpak packages, a notarized `.dmg`, and a signed Windows installer, each bundling `oriel-nm-host`.
- Depends on pinned `oriel-core` crates (`oriel-domain`, `oriel-store`, `oriel-ipc-proto`), `oriel-server` APIs, and `oriel-theme`, icons and copy from `oriel-design`.
- Shares the bridge contract with `p4-browser-extension`. Contract additions CR-3 and CR-5 in that change's design.md section 12 also block milestone M5.3 here.
- Provides the approval and audit surface consumed by `p7-agent-blind-secrets`.
