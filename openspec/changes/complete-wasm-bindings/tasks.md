# Tasks

All tasks are `[MASTER-ONLY]`, because they are the boundary between vault keys and JavaScript. All paths are in the `oriel-core` repository unless they say otherwise.

- [x] 1.1 Add `UserHybridKeypair` (generate, seal, open) to `oriel-crypto` and seed encoding for `BridgeIdentity` to `oriel-ipc-proto`. Verify: `cargo test -p oriel-crypto -p oriel-ipc-proto`.
- [x] 1.2 Bind OPAQUE registration and login, account wrap and unlock record in `oriel-wasm`. Verify: `cargo test -p oriel-wasm`, with a complete exchange against the server side of `oriel-crypto`.
- [x] 1.3 Bind bulk summaries, whole records and arbitrary fields. Verify: `cargo test -p oriel-wasm`, including one damaged item among good ones.
- [x] 1.4 Bind passkey creation, listing and assertion on encrypted items. Verify: `cargo test -p oriel-wasm && npm --prefix bindings/wasm test`, with signatures checked by an independent verifier.
- [x] 1.5 Bind the bridge handshake, identity custody and message encoding. Verify: `cargo test -p oriel-wasm`, against the responder of `oriel-ipc-proto`.
- [x] 1.6 Build, test and size-check the npm package `@oriel/core-wasm` in `bindings/wasm`. Verify: `npm --prefix bindings/wasm run build && npm --prefix bindings/wasm test && npm --prefix bindings/wasm run size`, and the same in CI.
- [x] 1.7 Release `oriel-core` v0.1.1 with the package and `SHA256SUMS`. Verify: the checksum of the downloaded file.
- [x] 1.8 Update `docs/contracts.md` in `oriel-extension` with the final names and types. Verify: the table names the release.
