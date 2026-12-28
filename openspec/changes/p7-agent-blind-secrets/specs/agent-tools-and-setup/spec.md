# Spec Delta

## Purpose
Define what agents and people use on the agent's machine across Linux, macOS, and Windows.

## ADDED Requirements

### Requirement: Any Program
`oriel run -- <program>` SHALL start any program on Linux, macOS, and Windows, shells and interpreters included, with placeholders and the settings that common tools need for the proxy. Hosts without an approved login MUST be reached directly from that machine. Output, exit code, signals and the terminal MUST behave as without `oriel`.

#### Scenario: Usual tools
- **WHEN** `gh`, `git`, `curl`, Node, Python and Go programs run under `oriel run`
- **THEN** they use the approved login without changes

#### Scenario: Whole session
- **WHEN** `oriel run -- claude` starts an agent
- **THEN** every command the agent starts can use the approved logins

### Requirement: Private Proxy
The proxy SHALL listen on loopback only and require a password made for each run. Its certificate authority MUST be made on that machine and MUST NOT be added to the trust of the system unless the user asks for it.

#### Scenario: Another process
- **WHEN** a process outside the run connects to the proxy without the password
- **THEN** it is refused

### Requirement: Tools Without a Proxy
For services whose tools accept another address, `oriel run` SHALL offer a local address that needs no certificate, under the same rules and with the placeholder of the run.

#### Scenario: Program with its own certificates
- **WHEN** a program ignores the certificate settings but reads `OPENAI_BASE_URL`
- **THEN** it works through the local address

### Requirement: Project Setup
`oriel use <login>` SHALL store the names of logins and variables in `.oriel.toml`, which contains no secret and can be committed. Known services SHALL need no further settings.

#### Scenario: Second checkout
- **WHEN** a repository with `.oriel.toml` is opened on another paired machine
- **THEN** `oriel run` asks for the same logins with one prompt

### Requirement: Few MCP Tools
`oriel mcp` SHALL offer finding logins, asking for access, and state. Requests go through `oriel run`. It MUST show only logins that the user has shared with agents, with name, hosts and handle, and no user name unless the user allows it.

#### Scenario: Unshared login
- **WHEN** an agent searches for a login that is not shared
- **THEN** the answer does not reveal that it exists

### Requirement: Privilege Separation Audit (`oriel doctor`)
`oriel doctor` SHALL inspect the agent's OS execution environment on Linux, macOS, and Windows (`sudo`, `docker`, `lxd`, `wheel`/Administrator membership, and whether the agent shares a UID/SID with a local `oriel-broker`) and report an explicit security verdict: `Kernel-Isolated` when the agent cannot inspect the broker, or `CoT-Blind Only` with a warning recommending Device/Phone Holder mode or user/container isolation when the agent has elevated host privileges.

#### Scenario: Agent has passwordless sudo on Linux
- **WHEN** `oriel doctor` runs as a Linux user with `sudo`, `docker`, or `lxd` access alongside a local broker
- **THEN** it reports `CoT-Blind Only` and warns that local broker secrets are not protected from host root

#### Scenario: Agent isolated as non-sudo user
- **WHEN** `oriel doctor` runs as a dedicated non-`sudo` user without `docker`/`lxd` access talking to `oriel-broker` under `oriel-vault`
- **THEN** it reports `Kernel-Isolated`

### Requirement: Useful Errors
Every refusal SHALL say what happened and what helps, for the agent and in `oriel status`.

#### Scenario: Waiting for the user
- **WHEN** a request needs an approval that is open
- **THEN** the tool waits up to two minutes, and then reports that the user has not answered
