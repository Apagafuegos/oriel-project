# Complete the WASM bindings

## Why

`p1-core-crypto-protocol` was archived with task 5.1 ticked, but `pk-wasm` in `pk-core` v0.1.0 lacks the OPAQUE, WebAuthn and bulk summary functions, does not export the bridge handshake, and was never packaged. The release has no files. The extension cannot sign in, list items, use passkeys or talk to the desktop without them, which blocks `p4` tasks 2.2, 2.5, 3.8, section 7 and 8.2 to 8.6.

Reading the callers showed gaps that the list in 5.1 did not name either: nothing turns a finished login into a session, nothing creates the record for offline unlock, a whole item cannot be read for editing, and a bridge identity is lost when the background is suspended.

## What Changes

- `pk-wasm` exports everything that `p1` 5.1 names, under the names of the specification.
- New functions for the gaps: unlocking with the account wrap, creating an unlock record, reading a whole record or any field, listing passkeys without their keys, keeping a bridge identity, and encoding bridge messages.
- Master passwords are passed once per login. Private keys of passkeys never reach JavaScript.
- `@pk/core-wasm` is built, tested in Node, held to the size budget in CI, and attached to `pk-core` v0.1.1.

## Impact

- Specs: `cross-platform-bindings`.
- Code: `pk-core` (`pk-wasm`, small additions to `pk-crypto`, `pk-domain` and `pk-ipc-proto`), `docs/contracts.md` in `pk-extension`.
- The wrapped key pair that registration produces has no place in the `pk-server` API yet. `p2` has to add one before clients offer registration.
- Not part of this change: the same functions in `pk-uniffi`, which `p6` needs.
