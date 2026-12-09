# desktop-gui Specification

## Purpose

The OpenRouter composer pill, side panel and command in OpenCode Desktop: what they show, for which sessions, and when they stay hidden.

## Requirements

### Requirement: The GUI bundle loads in the desktop main process

The built `gui-experimental` bundle SHALL load in OpenCode Desktop's main process, where only the host's shared modules are available, without running its setup. It SHALL export a plugin with a window `setup`, the inline SVG logo and English texts.

#### Scenario: Main process loads the bundle

- **WHEN** the main process evaluates `dist/gui-experimental.cjs` with only the host modules
- **THEN** the bundle loads and its default export has `setup`, an SVG `logo` and the title `OpenRouter`

Covered by `test/gui-bundle.check.ts` (test `evaluates in the desktop main process, where window-only SDK exports are undefined and window modules are inert`).

### Requirement: The pill shows only for sessions the plugin can track

The composer pill SHALL show only when the composer's model is an OpenRouter model and the session runs on the app's own (built-in) server. The budget store reads that server, and a session on another server has no ledger there.

#### Scenario: OpenRouter model on the built-in server

- **WHEN** the composer uses an OpenRouter model in a session on the built-in server
- **THEN** the pill shows

No automated test covers this.

#### Scenario: Other provider

- **WHEN** the composer uses a model from another provider
- **THEN** no pill shows

No automated test covers this.

#### Scenario: Session on another server

- **WHEN** the session runs on a server other than the built-in one
- **THEN** no pill shows

No automated test covers this.

### Requirement: The pill hides without the server plugin

When the store has no totals for the session and has marked the budget unavailable, the pill SHALL stay hidden instead of showing `waiting…`. When the store has no totals but the budget is available, the pill label SHALL read `waiting…`.

#### Scenario: Server plugin not installed

- **WHEN** the wallet call fails and the session has no totals
- **THEN** no pill shows

No automated test covers this.

#### Scenario: Pill label before the first request

- **WHEN** the pill shows for a session without totals
- **THEN** its label reads `waiting…`

Covered by `test/gui-budget.check.ts` (the `pillLabel(undefined)` assertion).

### Requirement: The pill label shows the session total

The pill label SHALL read `<session total> · <N> req`, where the session total is `totalUSD + byokUSD`. The pill icon SHALL take the budget tone (see the wallet spec).

#### Scenario: Session with three requests

- **WHEN** a session has `totalUSD` 0.18324, `byokUSD` 0.01 and 3 requests
- **THEN** the pill reads `$0.1932 · 3 req`

Covered by `test/gui-budget.check.ts` (the `pillLabel(totals)` assertion).

#### Scenario: Pill icon tone

- **WHEN** the tightest budget has less than 20% left
- **THEN** the pill icon uses the warning tone

No automated test covers this.

### Requirement: The pill menu lists what the store knows

The pill menu SHALL list, each only when known: the last request (`Last <model>`, with its cost as detail), the spend split, the key balance (`Key <amount> left`, with the reset period as detail and the key tone), the effective budget (`Budget <amount> left`, with its scope as detail and the effective budget tone) and the global balance (`Global <amount> left`). It SHALL always end with `Refresh wallet` and `Open details…`, which opens the panel.

#### Scenario: Menu of a session with a key limit

- **WHEN** the session has totals with a last model and the wallet has a weekly key limit with $70.31 left
- **THEN** the menu lists the last request, the spend split, `Key $70.31 left` with detail `weekly`, `Refresh wallet` and `Open details…`

No automated test covers this.

### Requirement: The command toggles the panel

The `/openrouter-budget` command (title `OpenRouter budget`) SHALL open the `OpenRouter` side panel for the current session, or close it when it is open. The command SHALL be disabled without a current session. The session panel menu SHALL offer `OpenRouter budget`, which opens the panel.

#### Scenario: Run the command twice

- **WHEN** the user runs `/openrouter-budget` twice in a session
- **THEN** the panel opens, then closes

No automated test covers this.

### Requirement: The panel covers built-in server sessions only

The side panel SHALL show the budget only for sessions on the app's own server. For any other session it SHALL read `The OpenRouter budget covers sessions on this app’s own server only.`

#### Scenario: Panel open on a remote session

- **WHEN** the panel is open for a session on another server
- **THEN** it shows that message and no figures

No automated test covers this.

### Requirement: The panel never mixes sessions

The panel SHALL show only the data of the session it is open on. Switching sessions SHALL NOT show one session's figures or requests under another.

#### Scenario: User switches session with the panel open

- **WHEN** the user switches from session A to session B while A's summary is still loading
- **THEN** the panel shows only session B's data

No automated test covers this.

### Requirement: The panel shows the session and the budgets

The panel SHALL show the session line and the split line with a refresh button, then the key balance and the effective budget, each with its `BYOK counted` note, a bar for the tightest budget in the budget tone, the global balance and the wallet details. It SHALL use the store's wallet, or the summary's wallet when the store has none. The panel SHALL end with a link to `https://openrouter.ai/activity`.

#### Scenario: Wallet details

- **WHEN** the wallet has a key label, key usage, account credits and a note
- **THEN** the details read `Key: <label> · lifetime usage <amount>`, `Credits: <remaining> remaining (<used> used of <total>)`, `Note: <note>` and the fetch time last

Covered by `test/gui-budget.check.ts` (the `walletDetailLines` assertions on `fullDetail`).

### Requirement: The panel lists the requests

The panel SHALL list the requests newest first. Each row SHALL show its time (`HH:MM:SS`), `<model> · <role>` with the generation ID as tooltip, its cost, its input and output tokens, and its BYOK cost when it is not 0. Without requests the panel SHALL read `No OpenRouter requests captured in this session yet.`

#### Scenario: Request row with a BYOK cost

- **WHEN** a request has a BYOK cost of 0.0123
- **THEN** its detail line ends with `BYOK $0.0123`

Covered by `test/gui-budget.check.ts` (the `entryByok(entry(0.05, 0.0123))` assertion).

#### Scenario: Request row without a BYOK cost

- **WHEN** a request has a BYOK cost of 0
- **THEN** its detail line shows no BYOK part

Covered by `test/gui-budget.check.ts` (the `entryByok(entry(0.05, 0))` assertion).

### Requirement: The panel's request list follows new requests

The panel SHALL load its request list again when its session records a new request, and when the app connects to a new server.

#### Scenario: New request in the open session

- **WHEN** the session shown in the panel records a request
- **THEN** the new request appears at the top of the list

No automated test covers this.

### Requirement: The panel explains failures and offers a retry

When the first summary fails, the panel SHALL read `OpenRouter budget unavailable` with a Retry button. When a later reload fails, it SHALL keep the last data and read `Could not update the requests` with a Retry button.

#### Scenario: First load fails

- **WHEN** the panel opens and the summary call fails
- **THEN** it shows `OpenRouter budget unavailable` and Retry

No automated test covers this.

#### Scenario: Reload fails after data was shown

- **WHEN** the panel has shown a summary and the next reload fails
- **THEN** the panel keeps the earlier figures
- **AND** it shows `Could not update the requests` and Retry

No automated test covers this.
