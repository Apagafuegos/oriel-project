# Spec Delta

## Purpose
Define how an agent signs in to a website through a paired browser extension or an isolated programmatic CDP blind-fill helper without exposing passwords to the LLM.

## ADDED Requirements

### Requirement: Sign-In Through a Paired Browser
The holder SHALL send an approved, signed `agent/fill` to a browser paired with it. All checks of `oriel-extension` apply. The answer MUST contain only the website, the kinds of fields and whether the form was submitted.

#### Scenario: Other website
- **WHEN** the open page does not belong to the login
- **THEN** nothing is decrypted, and the agent receives `OriginMismatch`

### Requirement: Programmatic CDP Blind-Fill Helper
For headless Chromium automation through a holder-owned or broker-owned CDP proxy, the helper SHALL verify the exact page origin against the approved login, inject credentials via low-level CDP key events, submit and clear the form, and return only `{ origin, fields, submitted }` without returning secrets or TOTP codes to the LLM.

#### Scenario: Origin check before fill
- **WHEN** the headless tab origin does not match the approved login
- **THEN** the helper decrypts nothing and returns `OriginMismatch`

### Requirement: CDP Fill Readback Isolation
During a programmatic CDP blind fill, the helper MUST block agent `Network.*` and `Runtime.*` observation and install an `HTMLInputElement.prototype.value` readback shield on password fields so the secret cannot leak back via DOM queries, console logs, or network logs.

#### Scenario: Agent attempts DOM readback after blind fill
- **WHEN** an agent inspects `input.value` or captures CDP console/network events during or immediately after a programmatic blind fill
- **THEN** the password value is masked or absent and never enters the agent's context

### Requirement: Honest Prompt
The prompt SHALL say that the agent can use the account in that browser afterwards, and that a program which controls the browser can read the page.

#### Scenario: First sign-in
- **WHEN** an agent asks for a sign-in for the first time
- **THEN** both statements are visible before the user can allow it
