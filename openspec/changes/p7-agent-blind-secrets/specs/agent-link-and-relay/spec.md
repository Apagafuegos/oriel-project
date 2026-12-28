# Spec Delta

## Purpose
Define how a machine with agents is paired with the user's holders, how they reach each other across desktop, phone fallback, and local isolated broker modes, and what such a machine can never obtain.

## ADDED Requirements

### Requirement: Pairing an Agent's Machine
`oriel link` SHALL pair a machine with a holder after the user has compared five words on both sides. The holder MUST identify the machine only by its pinned keys, allow one handshake per pairing, and end a pairing after two minutes.

#### Scenario: Words differ
- **WHEN** the user says that the words are not the same
- **THEN** no machine is stored, and only the user can start another pairing

#### Scenario: Name claimed by a machine
- **WHEN** a paired machine sends the name of another one
- **THEN** prompts and the record keep showing the name from the pairing

### Requirement: No Message Returns a Secret
The protocol between machine and holder MUST NOT contain a message that returns a stored secret or a vault key. A peer paired as an agent MUST be refused for every message of the browser protocol, including `unlock/request`.

#### Scenario: Agent asks to unlock
- **WHEN** a peer with the role `agent` sends an `unlock/request`
- **THEN** the holder closes the connection, sends no key material and records the attempt

### Requirement: Blind Relay
`oriel-server` SHALL connect both sides over connections that each of them opens. It MUST see only ciphertext, sizes and times. The holder MUST NOT listen on a network port.

#### Scenario: Hostile relay
- **WHEN** the relay alters, repeats, reorders or injects a frame
- **THEN** the receiving side ends the connection without acting on that frame

### Requirement: Holder Selection and Multi-Mode Failover
If several holders are configured or paired (local isolated broker, desktop/PC, Android phone fallback, or dedicated headless holder), a request SHALL route to the highest-priority reachable holder with an active approval. If none answers within 5 seconds, the agent machine MUST report which holders are offline.

#### Scenario: Laptop asleep with phone fallback active
- **WHEN** the laptop sleeps and the user's Android phone has the built-in Direct WebSocket fallback holder enabled with an active approval
- **THEN** the next request routes automatically through the phone without a new pairing or Firebase dependency

#### Scenario: All holders offline
- **WHEN** no paired desktop, phone, or local broker responds within 5 seconds
- **THEN** `oriel` fails clearly and names the unreachable holders

### Requirement: Phone Fallback Holder Without Firebase or Companion Apps
`oriel-mobile-android` SHALL offer an opt-in fallback holder mode using a built-in encrypted WebSocket connection to `oriel-server` inside an Android `specialUse` foreground service, requiring neither Firebase nor any external distributor app. UnifiedPush MAY be supported as an optional power-user transport.

#### Scenario: Overnight unattended SSH push via phone fallback
- **WHEN** the user's computers are off at night and an agent runs `git push` over SSH with an active approval
- **THEN** the Android phone receives the encrypted signing request over its Direct WebSocket, signs at the phone without exposing the private key, and returns the signature without needing Firebase or a companion app

### Requirement: Cross-Platform Local Isolated Broker
`oriel-broker` SHALL run as a locked-down local holder service holding only an agent-shared sub-vault (never the main vault), verifying local callers via kernel-enforced identity: `SO_PEERCRED` on Linux, `LOCAL_PEERCRED` on macOS, and Named Pipe DACL + client SID verification on Windows.

#### Scenario: Unauthorized local user connects to broker
- **WHEN** a local OS user that is not authorized for `oriel-broker` connects to its socket or named pipe
- **THEN** the broker rejects the connection before reading any protocol frames
