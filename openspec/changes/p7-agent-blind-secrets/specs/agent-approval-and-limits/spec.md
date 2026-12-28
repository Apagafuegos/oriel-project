# Spec Delta

## Purpose
Define how the user allows agents to use logins, how far that goes, how it ends, and what is recorded.

## ADDED Requirements

### Requirement: One Prompt for Each Login
The holder SHALL ask before a machine uses a login for the first time, and show the machine, the login, its hosts, the access (`read` or `read and change`) and the duration (once, today, always). Requests within an approval MUST NOT ask again. Several logins SHALL fit in one prompt.

#### Scenario: Normal work
- **WHEN** the user has approved GitHub for today and an agent makes 200 requests to it
- **THEN** no further prompt appears

#### Scenario: Misleading reason
- **WHEN** the reason given by the agent claims to come from Oriel
- **THEN** it appears as a quote, without control characters, apart from the verified facts

### Requirement: Proof of the User
Approving a login for a machine for the first time MUST require fingerprint or master password. Logins that ask for the master password MUST require it for every approval and MUST NOT be approved as always.

#### Scenario: Simulated click
- **WHEN** a program on the device clicks the button to allow
- **THEN** nothing is approved without the proof

### Requirement: Access Levels
`read` SHALL allow `GET`, `HEAD` and `OPTIONS`. It SHALL allow a `POST` only to a path ending in `/git-upload-pack` with the content type of Git, or to the GraphQL path of a known service with `application/json`, no other keys than `query`, `variables` and `operationName`, and only operations that are queries. Everything else, including what the holder cannot parse, MUST count as a change.

#### Scenario: List with GraphQL
- **WHEN** `gh pr list` runs with `read`
- **THEN** it succeeds

#### Scenario: Mutation with read access
- **WHEN** a GraphQL body contains a mutation and the approval is `read`
- **THEN** the holder makes no request, and the agent learns that it needs `read and change`

#### Scenario: Change dressed as a query
- **WHEN** an agent with `read` sends `{"query":"query{a}","public":true}` to `/gists`, or a `GET` with `X-HTTP-Method-Override: DELETE`
- **THEN** the first is refused, and the second reaches the website as a plain `GET`

### Requirement: Limited Prompts
A machine MUST NOT cause more than three prompts in ten minutes. A refused login MUST NOT ask again in the same run.

#### Scenario: Flood
- **WHEN** an agent asks twenty times in a minute
- **THEN** the user sees at most three prompts

### Requirement: Approval on the Phone
The phone SHALL show the same facts and sign the approval with the key of the account after the user has proved who they are. The holder MUST check signature, end and machine, and by itself refuse approvals that were withdrawn, already used up, or issued before the last stop. Push messages MUST NOT name the login.

#### Scenario: Forged approval
- **WHEN** the server sends an approval that the account has not signed
- **THEN** the holder ignores it and records the attempt

#### Scenario: Old approval after a stop
- **WHEN** the server sends an earlier, still valid approval again after "Stop agents"
- **THEN** the holder refuses it without asking the server

### Requirement: Stopping
"Stop agents", "Lock now", signing out and quitting SHALL end all use within one second, including running requests. Locking after inactivity or with the screen SHALL close the vault but keep approved logins usable until their approval ends, at most 24 hours after the vault was last opened, unless the user turns that off. Sleep MUST remove their values from memory; they return with the next unlock, without a new prompt.

#### Scenario: User leaves
- **WHEN** the vault locks after inactivity with GitHub approved for today
- **THEN** the agent keeps working with GitHub and with no other login

#### Scenario: Stop
- **WHEN** the user stops agents during a request
- **THEN** the request ends, and all placeholders are worthless

### Requirement: Record
Every request, refusal, approval and stop SHALL be recorded with time, machine, login, host, method, path without its query, result and number of removals, and never with a secret, header value or body. The user SHALL see it per machine and per login.

#### Scenario: Token in an address
- **WHEN** an agent requests `/x?token=abc`
- **THEN** the record shows `/x`
