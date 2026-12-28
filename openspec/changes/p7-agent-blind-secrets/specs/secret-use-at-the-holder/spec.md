# Spec Delta

## Purpose
Define how the holder uses a secret for an agent without the secret reaching the agent's machine or LLM context, including burn-after-use short-lived token minting.

## ADDED Requirements

### Requirement: Placeholders
The agent's machine SHALL receive only random placeholders, each valid for one machine, one run and one login. A placeholder MUST stop working when the run, the approval or the pairing ends.

#### Scenario: Placeholder used elsewhere
- **WHEN** a placeholder is sent from another machine or after its run has ended
- **THEN** the holder refuses it and makes no request

#### Scenario: Search of the agent's machine
- **WHEN** environment, files, process memory and captured traffic of the agent's machine are searched during and after a run
- **THEN** the secret is found in none of its encodings

### Requirement: Bound Host and Place
A secret SHALL be put only into the place set for its login (`Bearer`, `Basic` or one named header) in an HTTPS request to one of its hosts. The port MUST be 443 unless the user has set another for that login. Hosts MUST come from the login or from the list of known services, never from the agent. A placeholder in a body, an address or another header MUST NOT be replaced.

#### Scenario: Secret for a public post
- **WHEN** an agent sends the placeholder for GitHub in the text of a public gist
- **THEN** the gist contains the placeholder and not the token

#### Scenario: Other host
- **WHEN** a request with the placeholder for GitHub goes to `evil.example`
- **THEN** the holder makes no request and records a refusal

### Requirement: Request Built by the Holder
The holder SHALL build each request from structured parts, take TLS name, `Host` and `:authority` from one checked host, verify the certificate, and drop `Connection`, `Upgrade`, `Transfer-Encoding`, `TE`, `Trailer`, `Range`, `Proxy-*` and headers that replace the method, such as `X-HTTP-Method-Override`, `X-HTTP-Method`, and `X-Method-Override`. Private addresses MUST be refused unless the user has allowed them for that login.

#### Scenario: Differing host
- **WHEN** the host of the address and the `Host` header differ
- **THEN** the holder ignores the header and uses the checked host

#### Scenario: Name that points into the local network
- **WHEN** an allowed name resolves to `169.254.169.254` or a private address without permission
- **THEN** no connection is made

### Requirement: Redirects Return to the Tool
The holder MUST NOT follow redirects.

#### Scenario: Redirect to another host
- **WHEN** an allowed host answers `302` to `evil.example`
- **THEN** the tool receives the redirect, and its next request carries no secret

### Requirement: Scrubbed Answers
The holder SHALL remove the secret from headers and body in raw, URL, Base64, Base64URL, hex, JSON and HTML form, also across chunks and in bodies of any or no declared type. It MUST refuse an answer with an encoding it cannot unpack. Trailers MUST be dropped.

#### Scenario: Echo
- **WHEN** a host returns the `Authorization` header in its answer, split into chunks of one byte
- **THEN** the agent sees a marker instead of the secret

#### Scenario: Git download
- **WHEN** `git fetch` receives a pack through the holder
- **THEN** the pack arrives unchanged

### Requirement: Streaming
Bodies SHALL be streamed in both directions with a limit on unsent data per stream. One slow stream MUST NOT hold up others.

#### Scenario: Large answer
- **WHEN** an answer of 1 GiB is streamed to a slow reader
- **THEN** the holder uses at most 32 MiB more memory

### Requirement: Burn-After-Use Short-Lived Token Minting
For supported providers (starting with GitHub App installation tokens and OAuth2 token exchange/refresh), the holder SHALL mint a scoped, short-lived token (5–60 minute TTL) bound to a run while keeping the long-lived signing key or refresh token exclusively on the holder, bind it to a run placeholder, and revoke the minted token at the provider when the run ends (`ToHolder::End`) or when agents are stopped.

#### Scenario: Minted GitHub token revoked on run exit
- **WHEN** an agent run finishes after using a minted single-repository GitHub token
- **THEN** the holder sends the revocation call to GitHub, wipes the minted token from memory, and refuses any further use of its placeholder
