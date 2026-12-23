# Spec Delta

## Purpose
Define the native desktop application shell and vault workspace, including keyboard operation, search, synchronization, locking behavior and the performance limits that justify a native client.

## ADDED Requirements

### Requirement: Supported Platforms and Native Rendering
The application SHALL run natively on Linux (Wayland and X11, x86_64 and aarch64), macOS 14+ (Apple silicon and Intel) and Windows 11 without a webview. If GPU rendering is unavailable, it MUST show a clear error naming the cause rather than an empty window.

#### Scenario: Missing graphics driver
- **WHEN** the application starts on Linux without a usable GPU driver
- **THEN** it exits with a readable message naming the missing capability, and the vault file is unchanged

### Requirement: Shared Encrypted Store
All vault data on disk SHALL be held only in the shared encrypted store from `oriel-core`. The application MUST NOT write item names, URLs, search terms or secrets to configuration, logs, window titles, crash reports or temporary files.

#### Scenario: Disk inspection after use
- **WHEN** a test vault with marker strings is used for search, edit, copy, import and lock
- **THEN** no marker string is found in the application's data, configuration, cache, log or temporary directories

### Requirement: Three-Pane Vault Workspace
The main window SHALL show navigation (types, folders, collections, tags, favorites, trash), an item list and item details, and support creating, viewing, editing, duplicating, archiving to trash and restoring every item type. Panes MUST collapse predictably at narrow widths down to 480 px.

#### Scenario: Narrow window
- **WHEN** the window is resized to 480 px wide
- **THEN** the application shows one pane at a time with back navigation, and no control is cut off

#### Scenario: Unsaved edit
- **WHEN** the user selects another item while an edit is unsaved
- **THEN** the application asks to save, discard or continue editing

### Requirement: Instant Fuzzy Search
Search SHALL match names, usernames, addresses, folders and tags with typo-tolerant ranking and update results on each keystroke within 16 ms at p95 for 10,000 items. Secret values MUST NOT be searchable.

#### Scenario: Search by secret value
- **WHEN** the user types part of a stored password in search
- **THEN** no item matches because of its password

#### Scenario: Results stay ordered while typing
- **WHEN** the user types quickly and earlier queries finish late
- **THEN** only results for the latest query are shown

### Requirement: Keyboard-First Operation
Every action SHALL be reachable by keyboard, with Bitwarden-familiar defaults for search, copy username, copy password, copy one-time code, new item, edit and lock. Shortcuts MUST be shown in menus, be user-configurable and warn about conflicts. Focus MUST always be visible.

#### Scenario: Copy without a pointer
- **WHEN** the user opens the window, types a query, moves to a result and presses the copy-password shortcut
- **THEN** the password is copied without any pointer use and a notice confirms it

### Requirement: Concealed Secrets
Secret fields SHALL be concealed by default, revealed individually, and concealed again after 30 seconds, on lock and on window blur. Items marked for re-prompt MUST require verification before reveal, copy, edit or export.

#### Scenario: Window loses focus
- **WHEN** a password is revealed and the user switches to another application
- **THEN** the password is concealed before the window can be captured as inactive

### Requirement: Locking and Unlocked State
The application SHALL lock manually, after inactivity (default 15 minutes), on screen lock, sleep and user switch, and on exit. Locking MUST close the encrypted store, erase keys and decrypted summaries, close the launcher and detail views, and deny SSH, browser and agent requests until unlock.

#### Scenario: System sleep
- **WHEN** the computer sleeps with the vault unlocked
- **THEN** the vault is locked before or immediately on wake and no item content appears in the first frame after wake

#### Scenario: Pending approval at lock
- **WHEN** the vault locks while an SSH or agent approval is waiting
- **THEN** the request is denied and recorded

### Requirement: Offline Use and Live Sync
The application SHALL work fully offline, synchronize changes when connected, and apply remote changes within 2 seconds of a server push. Conflicts MUST be kept as labeled conflict copies with a side-by-side comparison. Network work MUST NOT block the interface.

#### Scenario: Conflict comparison
- **WHEN** an item was edited on two devices while offline
- **THEN** the application shows both versions, marks differing fields without revealing secrets, and lets the user keep either or both

### Requirement: Accessibility and Preferences
The interface SHALL support light, dark and high-contrast modes, reduced motion, interface scaling from 80 to 200 percent and all shared locales. The application MUST document which screen readers are supported on each OS and MUST NOT claim support that is not covered by a test.

#### Scenario: High contrast at 200 percent
- **WHEN** high contrast and 200 percent scale are active
- **THEN** all primary workflows remain usable without truncated controls

### Requirement: Desktop Performance Limits
On the reference machine, the application SHALL reach an interactive unlock screen in under 350 ms from cold start, use under 80 MB resident memory when idle with a 5,000-item vault, use under 0.5 percent CPU when idle, and scroll 10,000 items with 99 percent of frames within 8.3 ms.

#### Scenario: Idle resource check
- **WHEN** the unlocked application is idle for 10 minutes with 5,000 items
- **THEN** resident memory is under 80 MB and average CPU is under 0.5 percent

#### Scenario: Frame-time regression
- **WHEN** scripted scrolling through 10,000 items yields more than 1 percent of frames above 8.3 ms
- **THEN** the performance gate fails

### Requirement: Signed Distribution and Updates
Every installer SHALL be signed for its platform and published with checksums and a software bill of materials. Update checks MUST be user-controllable, MUST contact only the configured release source, and MUST verify a signature before an update is offered.

#### Scenario: Tampered update
- **WHEN** a downloaded update fails signature verification
- **THEN** it is deleted, never executed, and the user is told
