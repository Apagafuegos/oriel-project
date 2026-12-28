# Spec Delta

## Purpose
Define SSH and Git over SSH for agents with keys that stay at the holder across Linux, macOS, and Windows.

## ADDED Requirements

### Requirement: Signing at the Holder
`oriel` SHALL offer the approved keys through the SSH agent protocol inside `oriel run` (Unix domain socket `SSH_AUTH_SOCK` on Linux/macOS, OpenSSH named pipe on Windows). The private key MUST NOT leave the holder, and requests to export or add keys MUST be refused.

#### Scenario: Large push
- **WHEN** `git push` sends 500 MB over SSH
- **THEN** only the signature passes through the holder

### Requirement: Bound to Hosts
The holder MUST sign only for a session bound to a host key that the user has approved for that key, and MUST refuse data that is not an SSH sign-in.

#### Scenario: Other server
- **WHEN** an agent connects to a server that is not approved for the key
- **THEN** the holder refuses, or asks with the name and the fingerprint of the server

#### Scenario: Client without session binding
- **WHEN** a client does not bind its session
- **THEN** the holder refuses and says which version of OpenSSH is needed
