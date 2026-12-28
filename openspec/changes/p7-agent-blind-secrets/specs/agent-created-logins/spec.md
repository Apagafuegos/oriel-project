# Spec Delta

## Purpose
Define how agents create logins and keep new tokens without seeing them.

## ADDED Requirements

### Requirement: Created at the Holder
Agents SHALL be able to request a password, token or SSH key. It MUST be made and stored at the holder, and the agent receives a handle, plus the public key for SSH. The user confirms name and hosts.

#### Scenario: Deploy key
- **WHEN** an agent requests an Ed25519 key named "Deploy"
- **THEN** it receives handle and public key, and the private key exists only in the vault

### Requirement: Captured Tokens
For known services, the holder SHALL store a token from an answer in the vault and replace it with a placeholder before the answer leaves. If it cannot find the token, it MUST withhold the answer.

#### Scenario: New access token
- **WHEN** an approved request creates a token at a known service
- **THEN** the agent sees a placeholder, and the vault has a new login for the same hosts
