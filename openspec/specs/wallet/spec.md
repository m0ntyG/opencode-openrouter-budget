# wallet Specification

## Purpose

What the plugin shows about the user's OpenRouter key, budgets and account credits, and how it behaves when OpenRouter returns partial, changed or no data.

## Requirements

### Requirement: Wallet data comes from the OpenRouter key and credits endpoints

The server SHALL read key data from `GET https://openrouter.ai/api/v1/key` and account credits from `GET https://openrouter.ai/api/v1/credits`, with the credential as a bearer token and a 10-second timeout.

#### Scenario: Wallet fetch

- **WHEN** the server fetches the wallet with a valid key
- **THEN** it calls `/api/v1/key` and then `/api/v1/credits`

No automated test covers this.

### Requirement: The older key endpoint is a fallback for failed requests only

When the request to `/api/v1/key` fails (network error, timeout or a non-2xx status), the server SHALL read label, usage and limit from the older `GET /api/v1/auth/key` instead. When `/api/v1/key` answers but its body does not decode, the server SHALL leave the key fields empty, SHALL NOT call `/api/v1/auth/key` and SHALL NOT add a note.

#### Scenario: Key endpoint fails

- **WHEN** `/api/v1/key` returns an error status and `/api/v1/auth/key` succeeds
- **THEN** the wallet has the key label, usage and limit from `/api/v1/auth/key`

No automated test covers this.

#### Scenario: Both key endpoints fail

- **WHEN** the requests to `/api/v1/key` and `/api/v1/auth/key` both fail
- **THEN** the wallet's note starts with `key info failed:`

No automated test covers this.

#### Scenario: Key response that does not decode

- **WHEN** `/api/v1/key` answers with a body that does not match the key schema
- **THEN** the wallet has no key fields and no note

No automated test covers this.

### Requirement: Changed response shapes give less data, not a failure

The decoders SHALL ignore fields the plugin does not model and treat every modelled field as optional. A response that does not match at all SHALL decode to no data instead of throwing.

#### Scenario: Response with extra fields

- **WHEN** `/api/v1/key` returns fields such as `is_management_key` that the plugin does not model
- **THEN** the decoded key data has the modelled fields and drops the others

Covered by `test/decode.check.ts` (the first `decodeKeyInfo` block, message `unmodeled fields must be dropped`).

#### Scenario: Unlimited key

- **WHEN** `/api/v1/key` returns `limit: null` and `limit_remaining: null`
- **THEN** the decoded key data keeps both as null

Covered by `test/decode.check.ts` (block `// Unlimited key: limit and limit_remaining come back as null`).

#### Scenario: Malformed response

- **WHEN** a key or credits response has a field with the wrong type, or is not an object
- **THEN** the decoder returns no data instead of throwing

Covered by `test/decode.check.ts` (block `// Malformed payloads decode to null instead of throwing`).

### Requirement: Account credits need a management key

The server SHALL set the account balance to total credits minus total usage, never below 0. When the request to `/api/v1/credits` fails, it SHALL mark the credits unavailable: the desktop panel then reads `Credits: not readable with this key (management key required)` and the TUI dialog reads `not readable with this key (needs a management key)`. No client SHALL show a global balance without credits data. A credits body that does not decode SHALL give no balance and no unavailable mark.

#### Scenario: Key without credits access in the desktop panel

- **WHEN** the wallet marks the credits unavailable
- **THEN** the panel's wallet details contain `Credits: not readable with this key (management key required)`

Covered by `test/gui-budget.check.ts` (the `walletDetailLines(wallet({ creditsUnavailable: true }))` assertion).

#### Scenario: Key without credits access in the TUI dialog

- **WHEN** the wallet marks the credits unavailable
- **THEN** the dialog's limits section reads `Account credits` with `not readable with this key (needs a management key)`

No automated test covers this.

#### Scenario: Global balance

- **WHEN** the wallet has an account balance of 392.08
- **THEN** the TUI sidebar and the desktop panel show `Global: $392.08 left`

Covered by `test/gui-budget.check.ts` (the `globalBudgetLine(wallet({ creditsRemaining: 392.08 }))` assertion).

### Requirement: Missing credential is explained

The server SHALL use the key of the active OpenRouter connection, and the `OPENROUTER_API_KEY` environment variable when there is no such key. When neither gives a non-empty key, the wallet SHALL carry the note `No OpenRouter credential available. Connect OpenRouter (/connect) or set OPENROUTER_API_KEY.` and no balances.

#### Scenario: No connection and no environment key

- **WHEN** OpenRouter is not connected and `OPENROUTER_API_KEY` is not set
- **THEN** the wallet carries that note and no balances

No automated test covers this.

#### Scenario: Note in the TUI dialog

- **WHEN** the wallet carries that note and the dialog is 54 columns wide
- **THEN** the limits section shows it in a `Note` row, wrapped under the value column

Covered by `test/dialog-layout.check.ts` (block `// Limits: a $0 key balance still shows; …`).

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

### Requirement: Refresh reports OpenRouter failures as a note

The server's `refresh` call SHALL always fetch a new wallet and SHALL NOT fail because of an OpenRouter error; it SHALL return a wallet whose note says what went wrong. The desktop GUI SHALL replace its wallet with the refreshed one and show the note in a `Wallet refresh failed` toast, or the `OpenRouter wallet refreshed` toast when there is no note. When the call fails or returns no wallet, it SHALL show a `Wallet refresh failed` toast with the error.

#### Scenario: Refresh returns a note

- **WHEN** a desktop refresh returns a wallet whose note reads `key info failed: 500`
- **THEN** the desktop GUI shows a `Wallet refresh failed` toast with that note

Covered by `test/gui-store.check.ts` (`testRefreshClearsStaleReason`, last part).

#### Scenario: Refresh after a failure is fixed

- **WHEN** a refresh returns a wallet without a note after an earlier wallet had one
- **THEN** the old note is gone
- **AND** the desktop GUI shows the `OpenRouter wallet refreshed` toast

Covered by `test/gui-store.check.ts` (`testRefreshClearsStaleReason`, first part).

#### Scenario: Server unreachable during refresh

- **WHEN** the refresh call itself fails
- **THEN** the desktop GUI shows a `Wallet refresh failed` toast with the error message

No automated test covers this.

#### Scenario: OpenRouter fails during a server refresh

- **WHEN** the server refreshes and the OpenRouter key endpoints fail
- **THEN** the `refresh` call returns a wallet with a `key info failed:` note instead of failing

No automated test covers this.

### Requirement: Each budget says whether it counts BYOK

The plugin SHALL show the key limit and the effective budget (the budget that blocks requests first, OpenRouter's `effective_budget`) each with its own BYOK setting: `include_byok_in_limit` for the key, `effective_budget.include_byok` for the effective budget. Each SHALL read `BYOK counted: yes`, `BYOK counted: no` or `BYOK counted: unknown`. The TUI dialog and the desktop panel show these notes.

#### Scenario: Effective budget counts BYOK, key limit does not, in the TUI dialog

- **WHEN** the key has `include_byok_in_limit: false` and the effective budget has `include_byok: true`
- **THEN** the dialog's key limit row ends with `BYOK counted: no`
- **AND** its effective budget row ends with `BYOK counted: yes`

Covered by `test/dialog-layout.check.ts` (block `// Limits: a $0 key balance still shows; …`).

#### Scenario: Effective budget counts BYOK, key limit does not, in the desktop panel

- **WHEN** the key has `include_byok_in_limit: false` and the effective budget has `include_byok: true`
- **THEN** the panel's key line ends with `BYOK counted: no` and its effective budget line with `BYOK counted: yes`

No automated test covers this.

#### Scenario: Setting not reported

- **WHEN** OpenRouter does not report a BYOK setting for a budget
- **THEN** that budget reads `BYOK counted: unknown`

Covered by `test/gui-budget.check.ts` (the `byokCountedNote(undefined)` assertion).

### Requirement: Key balance

The key balance SHALL be `limit_remaining`, or `limit − usage` (never below 0) when `limit_remaining` is missing. An exhausted key SHALL still show its balance, as `$0.00 key left` in the TUI sidebar and the desktop panel.

#### Scenario: Balance from limit and usage

- **WHEN** the key has no `limit_remaining`, a limit of 10 and usage of 4
- **THEN** the key line reads `$6.00 key left`

Covered by `test/gui-budget.check.ts` (assertion message `explicit null falls back to limit − usage`).

#### Scenario: Exhausted key

- **WHEN** the key has `limit_remaining: 0`
- **THEN** the key line reads `$0.00 key left`

Covered by `test/gui-budget.check.ts` (the `keyBudgetLine(wallet({ keyLimitRemaining: 0 }))` assertion).

### Requirement: Budget tone follows the tightest budget

The budget tone SHALL follow the smaller remaining share of the key limit and the effective budget: warning below 20%, danger below 5%, neutral when neither has a limit above 0. The desktop pill's icon and the panel's budget bar use this tone.

#### Scenario: Effective budget is tighter than the key

- **WHEN** the key has 50% left and the effective budget has 10% left
- **THEN** the budget tone is warning

Covered by `test/gui-budget.check.ts` (assertion message `effective budget is tighter`).

#### Scenario: Key is tighter than the effective budget

- **WHEN** the key has 3% left and the effective budget has 50% left
- **THEN** the budget tone is danger

Covered by `test/gui-budget.check.ts` (assertion message `key is tighter`).

#### Scenario: Thresholds

- **WHEN** the tightest share is exactly 20%, or exactly 5%
- **THEN** the tone is neutral at 20% and warning at 5%

Covered by `test/gui-budget.check.ts` (assertion messages `20% is not below 20%` and `5% is not below 5%`).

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
