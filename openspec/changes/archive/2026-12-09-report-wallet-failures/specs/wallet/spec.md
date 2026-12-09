## MODIFIED Requirements

### Requirement: The server keeps the wallet fresh

The server SHALL fetch the wallet when it starts and every 5 minutes, skipping a timed fetch while the last wallet is less than 1 minute old. It SHALL save the wallet under the storage key `wallet`, load it from storage when it starts, and treat a stored value that does not decode as no wallet. After each fetch it SHALL emit a `wallet.updated` event. Clients SHALL then load the wallet again; the TUI keeps its last wallet when that load fails.

#### Scenario: Stored wallet that does not decode

- **WHEN** the stored value under `wallet` is not a wallet
- **THEN** the summary never returns that value as the wallet

Covered by `test/ledger.check.ts` (the `assert.notEqual(initialSummary.wallet, 'corrupt')` assertion).

#### Scenario: Saving the wallet fails

- **WHEN** the server cannot save the fetched wallet to storage
- **THEN** it still emits `wallet.updated` and serves the fetched wallet from memory

No automated test covers this.

#### Scenario: TUI without the server plugin

- **WHEN** the TUI's wallet call fails because the server plugin is not serving the wallet, for example because it is not loaded on a remote server
- **THEN** the sidebar shows no key or global balance line and no error

Covered by `test/rpc-failure.check.ts` (the `isServerPluginUnreachable` assertions for `rpc.unavailable` and `rpc.method_not_found`). No automated test covers the sidebar.

#### Scenario: Timed fetch

- **WHEN** the 5-minute timer fires and the last wallet is at least 1 minute old
- **THEN** the server fetches the wallet again and emits `wallet.updated`

No automated test covers this.

## ADDED Requirements

### Requirement: Failed wallet storage is logged

The server SHALL log a warning when it cannot save the fetched wallet, cannot read the stored wallet, or reads a stored value that is not a wallet, at most one warning a day. A missing stored wallet SHALL NOT be logged.

#### Scenario: Saving the wallet fails and is logged

- **WHEN** the server cannot save the fetched wallet to storage
- **THEN** it logs a warning

No automated test covers this.

#### Scenario: Loading the stored wallet fails

- **WHEN** the server cannot read the storage key `wallet` when it starts
- **THEN** it starts with no wallet and logs a warning

No automated test covers this.

#### Scenario: Stored wallet that does not decode is logged

- **WHEN** the stored value under `wallet` is not a wallet when the server starts
- **THEN** it starts with no wallet and logs a warning

No automated test covers this.

#### Scenario: No stored wallet

- **WHEN** the storage has no value under `wallet` when the server starts
- **THEN** it starts with no wallet and logs nothing

No automated test covers this.

### Requirement: The TUI reports wallet load failures

When the TUI's wallet call fails for a reason other than the server plugin not serving the wallet, the TUI SHALL show a warning toast that starts with `OpenRouter wallet unavailable:` and SHALL keep its last wallet. This applies to the first load and to each load after a `wallet.updated` event.

#### Scenario: Server wallet handler fails

- **WHEN** the TUI's wallet call fails with an error other than the server plugin not serving the wallet, for example the server's wallet handler fails
- **THEN** the TUI shows a warning toast that starts with `OpenRouter wallet unavailable:`
- **AND** it keeps its last wallet

Covered by `test/rpc-failure.check.ts` (the `isServerPluginUnreachable` and `rpcFailureMessage` assertions for `rpc.internal` and a plain `Error`). No automated test covers the toast.
