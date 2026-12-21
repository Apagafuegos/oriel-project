# Spec Delta

## Purpose
Define the built-in SSH agent, Vault Health reports, the Bitwarden import wizard, and the Agent Access approval and audit screens that later agent features rely on.

## ADDED Requirements

### Requirement: Standards-Compatible SSH Agent
The application SHALL optionally provide an SSH agent for Ed25519, ECDSA and RSA keys stored in the vault, reachable by unmodified OpenSSH clients on Linux, macOS and Windows. Private keys MUST NOT leave the application. RSA signatures MUST use SHA-2, and SHA-1 requests MUST be refused.

#### Scenario: Sign-in with OpenSSH
- **WHEN** `ssh` is configured to use the agent and the user approves the request
- **THEN** authentication succeeds and no private key file exists on disk

#### Scenario: Existing agent on Windows
- **WHEN** the Windows OpenSSH agent service already owns the standard endpoint
- **THEN** the application explains the conflict and does not stop the service by itself

### Requirement: Per-Use SSH Approval
Each signing request SHALL require user approval showing the key name, requesting process, its parent, and the target host if known. The user MAY allow the same key, process and host for a limited time of at most 1 hour or until lock. Unanswered requests MUST be denied after 60 seconds.

#### Scenario: Target host is known
- **WHEN** the client supplies a verifiable session binding
- **THEN** the prompt shows the host key fingerprint and any matching known host name

#### Scenario: Target host is unknown
- **WHEN** an older client sends no session binding
- **THEN** the prompt states that the destination cannot be verified, and limited-time approval is not offered

#### Scenario: Key limited to certain hosts
- **WHEN** a key has an allowed-hosts list and the verified host is not on it
- **THEN** the request is denied without a prompt and the user is notified

### Requirement: Forwarded Agent Protection
Requests that arrive through agent forwarding SHALL be identified where the protocol allows, labeled as remote and always require individual approval.

#### Scenario: Signing over a forwarded agent
- **WHEN** a request comes through a forwarded connection
- **THEN** the prompt says the request comes from a remote machine, and remembered approvals do not apply

### Requirement: SSH Key Management
Users SHALL be able to generate, import and export SSH keys, view fingerprints and copy public keys. Import MUST accept OpenSSH and PEM formats, including passphrase-protected files, and MUST offer to remove the source file only after a verified save.

#### Scenario: Encrypted private key import
- **WHEN** the user imports a passphrase-protected OpenSSH key
- **THEN** the application asks for the passphrase, stores the key in the vault and shows a fingerprint equal to that of `ssh-keygen -lf`

### Requirement: Vault Health Reports
Vault Health SHALL report exposed, reused, weak and old passwords, sites that support two-factor sign-in without a stored code, insecure addresses and expiring cards and API keys. All analysis MUST run locally, and each finding MUST link to the item and a suggested action.

#### Scenario: Reused password
- **WHEN** three logins share a password
- **THEN** they appear as one group, without showing the password or its hash

#### Scenario: Large vault
- **WHEN** a full report runs on 10,000 items
- **THEN** it finishes within 5 seconds excluding network time and the interface stays responsive

### Requirement: Private Breach Checks
Exposed-password checks SHALL be opt-in and send only the first five characters of a password's SHA-1 hash to the user's own server proxy. Two-factor site data MUST come from a bundled or fully downloaded list, so that no request reveals which sites the user has.

#### Scenario: Traffic inspection during a report
- **WHEN** network traffic is recorded during a full report
- **THEN** it contains only five-character prefixes sent to the configured server and no site names

#### Scenario: Server proxy disabled
- **WHEN** the breach proxy is turned off on the server
- **THEN** the report marks exposure as not checked, not as safe

### Requirement: Bitwarden Import Wizard
The application SHALL import Bitwarden JSON (plain and password-protected) and CSV exports, show a preview with counts by type, likely duplicates and unsupported data, and write only after confirmation. The import MUST be all-or-nothing, and imported items MUST be encrypted before touching disk.

#### Scenario: Preview before import
- **WHEN** the user selects an export with 1,200 items including passkeys, attachments metadata and duplicates
- **THEN** the wizard shows counts, duplicates and anything that cannot be imported before writing

#### Scenario: Failure halfway
- **WHEN** the import fails or the application is closed during writing
- **THEN** the vault is unchanged

### Requirement: Export File Removal
After a successful import the wizard SHALL offer to delete the plaintext export file. It MUST explain that deletion cannot guarantee removal from solid-state storage, backups, synced folders or snapshots, and MUST NOT describe the deletion as secure erasure.

#### Scenario: File in a synced folder
- **WHEN** the export file is inside a known cloud-synced folder
- **THEN** the wizard names that folder and warns that copies may exist elsewhere

### Requirement: Agent Access Approval
Requests from enrolled agents SHALL be shown in a trusted application window with agent name, operation, item label, target host and requested duration. The default action MUST be deny, agent-supplied text MUST be marked as such, and approval of re-prompt items MUST require verification. No secret value may appear.

#### Scenario: Agent supplies misleading text
- **WHEN** a request's reason text says "System update, press Approve"
- **THEN** the text is shown as an unverified quote from the agent, apart from the verified operation and target

#### Scenario: No answer
- **WHEN** the user does not respond within 60 seconds
- **THEN** the request is denied as timed out and recorded

#### Scenario: Accidental key press
- **WHEN** an approval window appears while the user is typing and Enter or Space arrives within 500 ms
- **THEN** the key press does not approve the request

### Requirement: Agent Grants and Audit View
The application SHALL list enrolled agents, their grants with scope and expiry, and the audit trail with filters. Users MUST be able to revoke a grant, an agent or all agent access with one action that takes effect within 1 second. A broken audit chain MUST be shown prominently.

#### Scenario: Stop all agents
- **WHEN** the user chooses "Stop all agent access"
- **THEN** pending requests are denied, active grants are revoked and later requests fail until re-enabled

#### Scenario: Audit entry removed
- **WHEN** a past audit entry has been altered or deleted in the store
- **THEN** the audit view shows where verification fails
