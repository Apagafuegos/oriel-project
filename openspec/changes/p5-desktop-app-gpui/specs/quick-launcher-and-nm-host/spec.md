# Spec Delta

## Purpose
Define the global Quick Launcher and the native messaging bridge that connects the desktop application to browser extensions for unlocking, locking, launcher fills and agent fills.

## ADDED Requirements

### Requirement: Global Hotkey
The launcher SHALL open with a global hotkey, by default Ctrl+Shift+Space or Cmd+Shift+Space, on Windows, macOS, X11 and Wayland desktops that provide a global-shortcut portal. The hotkey MUST be configurable. If registration fails, the application MUST say so and offer a command that the desktop environment can bind.

#### Scenario: Wayland desktop without the portal
- **WHEN** the desktop environment provides no global-shortcut portal
- **THEN** settings show the hotkey as unavailable and give the command `oriel-desktop --launcher` to bind manually

#### Scenario: Hotkey already taken
- **WHEN** another application owns the chosen combination
- **THEN** the application reports the conflict and asks for another combination

### Requirement: Launcher Speed and Search
With the application running, the launcher SHALL be visible and accept typing within 50 ms of the hotkey at p95, and use the same search rules as the main window. Keys typed before the first frame MUST NOT be lost.

#### Scenario: Fast typist
- **WHEN** the user presses the hotkey and immediately types "git"
- **THEN** all three characters are in the query when the launcher appears

### Requirement: Launcher Actions
The launcher SHALL offer copy username, copy password, copy one-time code, open address, open and fill, and show in vault, each with a visible shortcut. It MUST close on Escape, blur and completion, and return focus to the previous application.

#### Scenario: Launcher on a locked vault
- **WHEN** the hotkey is pressed while the vault is locked
- **THEN** the launcher shows unlock, continues with an empty query after success, and never lists items before unlock

### Requirement: Open and Fill
"Open and fill" SHALL send the item's address and identifier to a paired, connected browser, which opens the page and performs its own checks. No secret may be sent. If no paired browser is connected, the application MUST offer to open the address in the default browser and copy the password instead.

#### Scenario: No paired browser
- **WHEN** the user chooses "Open and fill" without a connected paired extension
- **THEN** nothing is filled and the user is offered open-and-copy or pairing instructions

#### Scenario: Several paired browsers
- **WHEN** more than one paired browser is connected
- **THEN** the most recently active one is used and named in the launcher

### Requirement: Bundled Native Messaging Host
The installer SHALL include `oriel-nm-host`, a relay between a browser's native messaging stream and the desktop's per-user local endpoint. It MUST hold no keys, write nothing to disk, accept only the published extension identifiers, and exit when either side disconnects.

#### Scenario: Unknown extension launches the host
- **WHEN** the host is started by an extension whose identifier is not allowed
- **THEN** it exits without connecting to the desktop

#### Scenario: Relayed content is opaque
- **WHEN** all traffic through the host is captured after the handshake
- **THEN** no item name, address, secret or session data is readable

### Requirement: Local Endpoint Protection
The desktop SHALL listen only on a per-user endpoint that other users cannot open, verify the connecting process owner, refuse unsafe pre-existing endpoints, and never listen on a network interface.

#### Scenario: Another local user connects
- **WHEN** a process of another user tries to open the endpoint
- **THEN** the connection is refused and a security event is recorded

#### Scenario: Endpoint path was pre-created
- **WHEN** the endpoint path exists with a different owner or wider permissions at startup
- **THEN** the application does not use it and reports the problem

### Requirement: Browser Manifest Installation and Repair
The application SHALL detect installed supported browsers, register the host for those the user selects, verify registrations at startup and repair them on request. Sandboxed browser packages that cannot reach the host MUST be reported as unsupported with guidance. Uninstalling MUST remove the registrations.

#### Scenario: Application moved
- **WHEN** the host path in a registration no longer exists
- **THEN** the application detects it at startup and offers a one-click repair

#### Scenario: Flatpak or Snap browser
- **WHEN** a detected browser is sandboxed and cannot start the host
- **THEN** it is listed as not supported with the reason

### Requirement: Pairing and Revocation
Pairing SHALL require a mutual hybrid post-quantum handshake with the extension and user confirmation of the same five-word fingerprint in both applications. Pairing MUST be started by the user, expire after 2 minutes, accept only one handshake, and be listed with browser, profile label and last use. Revocation MUST take effect immediately.

#### Scenario: Unrequested pairing attempt
- **WHEN** an extension starts pairing while pairing mode is off
- **THEN** the desktop refuses without showing a prompt that could be clicked by accident

#### Scenario: Repeated handshake while pairing
- **WHEN** a handshake fails during a pairing
- **THEN** the pairing ends without words to confirm, and only the user can start a new one

#### Scenario: Second connection while comparing words
- **WHEN** another connection tries to pair while the user compares the words of the first one
- **THEN** it is refused without showing anything, and the first pairing goes on with the same words

#### Scenario: Revoked browser
- **WHEN** the user revokes a paired browser while it is connected
- **THEN** its connection closes and later requests fail with `UntrustedPeer`

### Requirement: Browser Unlock Requests
For an unlock request from a paired extension, the desktop SHALL ask for biometric or password approval naming the browser, unless it is unlocked and automatic approval was chosen for that browser. The session MUST be sealed to the `response_key` of that request, and the answer MUST name its account in `account_id`. Requests MUST be limited to one prompt at a time and three per minute.

#### Scenario: Prompt flooding
- **WHEN** a paired extension sends 20 unlock requests in 10 seconds
- **THEN** the user sees at most one prompt at a time and excess requests are refused

### Requirement: Lock Broadcast
When either side locks with synchronization enabled, the desktop SHALL deliver the lock to all connected paired browsers within 1 second, and closing the desktop MUST be treated as a lock.

#### Scenario: Desktop quits
- **WHEN** the user quits the desktop application
- **THEN** connected extensions with synchronization enabled lock within 1 second
