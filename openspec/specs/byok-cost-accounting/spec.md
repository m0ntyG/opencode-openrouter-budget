# byok-cost-accounting Specification

## Purpose

How the plugin counts the cost of a request that OpenRouter routes through the user's own provider key (BYOK), so that spend is never reported as lower than it is.

## Requirements

### Requirement: OpenRouter cost and BYOK cost are separate amounts

The server SHALL keep what OpenRouter charged (`usage.cost`) in `totalUSD` and what the upstream provider charged on the user's own key in `byokUSD`, as two separate amounts. The session total SHALL be `totalUSD + byokUSD`. The TUI sidebar and the desktop panel SHALL show both amounts on a split line, `OpenRouter <totalUSD> + BYOK <byokUSD>`.

#### Scenario: BYOK request

- **WHEN** a response reports `is_byok: true`, `cost: 0` and `cost_details.upstream_inference_cost: 0.25`
- **THEN** `totalUSD` does not change
- **AND** `byokUSD` grows by 0.25

Covered by `test/ledger.check.ts` (block `// BYOK request: …`) and `test/parse.check.ts` (block `// BYOK: the upstream cost is a separate charge…`).

#### Scenario: Session line shows both amounts

- **WHEN** a session has `totalUSD` 0.18324, `byokUSD` 0.01 and 3 requests
- **THEN** the split line reads `OpenRouter $0.1832 + BYOK $0.0100`
- **AND** the session line reads `Session total $0.1932 · 3 req`

Covered by `test/gui-budget.check.ts` (the `sessionLine(totals)` and `splitLine(totals)` assertions).

### Requirement: Upstream cost of a non-BYOK request is not added

The server SHALL record a BYOK cost of 0 when `is_byok` is `false`, and SHALL NOT add `upstream_inference_cost` as a separate charge, because OpenRouter already includes it in `cost`.

#### Scenario: Non-BYOK request with an upstream figure

- **WHEN** a response reports `is_byok: false`, `cost: 0.01` and `cost_details.upstream_inference_cost: 0.009`
- **THEN** the request's BYOK cost is 0
- **AND** `byokUSD` does not change

Covered by `test/parse.check.ts` (block `// Non-BYOK: …`) and `test/ledger.check.ts` (block `// Non-BYOK request: …`).

### Requirement: A missing BYOK cost is unknown, never $0

The server SHALL treat the BYOK cost of a request as unknown when `is_byok` is missing, and when `is_byok` is `true` but `cost_details.upstream_inference_cost` is not a number. It SHALL NOT add an unknown BYOK cost to `byokUSD`. It SHALL add 1 to the session's `unknownBYOK` count instead.

#### Scenario: Usage without is_byok

- **WHEN** a response reports usage without an `is_byok` field
- **THEN** the request's BYOK cost is unknown
- **AND** `unknownBYOK` grows by 1 and `byokUSD` does not change

Covered by `test/parse.check.ts` (block `// Usage without is_byok …`) and `test/ledger.check.ts` (block `// No is_byok in the usage: …`).

#### Scenario: BYOK request without an upstream figure

- **WHEN** a response reports `is_byok: true` and no `upstream_inference_cost`
- **THEN** the request's BYOK cost is unknown

Covered by `test/parse.check.ts` (block `// BYOK without an upstream figure is unknown, not zero`).

### Requirement: Unknown BYOK requests are counted, not guessed

The plugin SHALL show the `unknownBYOK` count next to the BYOK amount and SHALL NOT estimate an amount for those requests. The TUI budget dialog and the desktop pill SHALL show the count in the warning tone. The TUI sidebar and the desktop panel SHALL show it in the same colour as the rest of the split line.

#### Scenario: Split line with unknown BYOK requests

- **WHEN** a session has `totalUSD` 0.18324, `byokUSD` 0.01 and 2 requests with an unknown BYOK cost
- **THEN** the split line reads `OpenRouter $0.1832 + BYOK $0.0100 (2 unknown)`

Covered by `test/gui-budget.check.ts` (the `splitLine({ ...totals, unknownBYOK: 2 })` assertion).

#### Scenario: Sidebar and panel keep their normal colour

- **WHEN** the TUI sidebar or the desktop panel shows a split line with an unknown count
- **THEN** the line uses the sidebar's base text colour or the panel's weak text style, not the warning tone

No automated test covers this.

#### Scenario: Spend row of the budget dialog

- **WHEN** the dialog shows a session with 132 requests whose BYOK cost is unknown
- **THEN** the `BYOK upstream` row ends with `132 unknown` in the warning tone

Covered by `test/dialog-layout.check.ts` (block `#unknown-marked`, the assertion on `narrow.summary`).

#### Scenario: Spend row of the desktop pill

- **WHEN** the pill menu shows a session with 2 requests whose BYOK cost is unknown
- **THEN** the spend row reads the split line without the count, in the warning tone
- **AND** its detail reads `2 unknown`

No automated test covers this.

### Requirement: Request rows mark an unknown BYOK cost

The TUI dialog's compact table SHALL show a request with an unknown BYOK cost as its OpenRouter cost followed by `?`, in the warning tone, and its footer SHALL explain `? = BYOK cost unknown`. The wide table SHALL show `unknown` in the BYOK column, in the warning tone, and no `?` note. The desktop panel SHALL show the OpenRouter cost followed by `?` and the detail `BYOK unknown`. A request with a known BYOK cost SHALL show OpenRouter cost + BYOK cost in the compact table and in the panel.

#### Scenario: Compact and wide dialog tables

- **WHEN** the dialog shows a request with `cost` 0.0164 and an unknown BYOK cost
- **THEN** the compact table shows `$0.0164?` in the warning tone and the footer contains `? = BYOK cost unknown`
- **AND** the wide table shows `unknown` in the warning tone and the footer has no `?` note

Covered by `test/dialog-layout.check.ts` (block `#unknown-marked`).

#### Scenario: Desktop panel row

- **WHEN** the panel shows a request with `cost` 0.05 and an unknown BYOK cost
- **THEN** its cost reads `$0.0500?`
- **AND** its detail line contains `BYOK unknown`

Covered by `test/gui-budget.check.ts` (the `entryCost(entry(0.05, null))` and `entryByok(entry(0.05, null))` assertions).

#### Scenario: Desktop panel row with a known BYOK cost

- **WHEN** the panel shows a request with `cost` 0.05 and a BYOK cost of 0.01
- **THEN** its cost reads `$0.0600`

Covered by `test/gui-budget.check.ts` (the `entryCost(entry(0.05, 0.01))` assertion).

### Requirement: Ledgers stored before BYOK tracking

The server SHALL load a session ledger that was saved before BYOK tracking existed. It SHALL set that ledger's `byokUSD` to 0 and count every retained entry of it as unknown BYOK. An entry without a `byokCost` field SHALL count as an unknown BYOK cost wherever it is shown.

#### Scenario: Legacy ledger after an upgrade

- **WHEN** the stored ledger has `totalUSD` 0.5, one entry and no BYOK fields
- **THEN** the session summary reports `totalUSD` 0.5, `byokUSD` 0 and `unknownBYOK` 1
- **AND** the unknown BYOK count is not marked as a lower bound

Covered by `test/ledger.check.ts` (block `// A legacy ledger reports its old entries as unknown BYOK, never as a zero.`, and the `after.unknownBYOKLowerBound` assertion).

#### Scenario: Legacy entry in the desktop panel

- **WHEN** the panel shows an entry with `cost` 0.05 and no `byokCost` field
- **THEN** its cost reads `$0.0500?`

Covered by `test/gui-budget.check.ts` (the `entryCost(entry(0.05))` assertion, message `entries from before BYOK tracking`).

### Requirement: Unknown BYOK counts that cannot be rebuilt are lower bounds

When a ledger stored before BYOK tracking has 1000 entries, older requests may have been dropped. The server SHALL mark its unknown BYOK count as a lower bound (`unknownBYOKLowerBound`), store that mark and keep it after new requests arrive. A summary or `updated` event without the mark SHALL mean an exact count.

#### Scenario: Legacy ledger at the cap

- **WHEN** the stored ledger has 1000 entries and no BYOK fields
- **THEN** the session summary reports `unknownBYOK` 1000 marked as a lower bound
- **AND** after one more captured request the `updated` event still marks it as a lower bound

Covered by `test/ledger.check.ts` (the `fullLegacy` and `afterCap` assertions).

#### Scenario: Ledger from the BYOK era at the cap

- **WHEN** the stored ledger has 1000 entries, `byokUSD` and `unknownBYOK` 7
- **THEN** the session summary reports `unknownBYOK` 7 with no lower-bound mark

Covered by `test/ledger.check.ts` (the `fullByok` assertions).

### Requirement: Lower-bound unknown BYOK counts are shown with a ≥ prefix

The TUI and the desktop GUI SHALL show an unknown BYOK count that is marked as a lower bound with a `≥` prefix.

#### Scenario: Lower-bound unknown BYOK count on screen

- **WHEN** a session has 1000 unknown BYOK requests marked as a lower bound
- **THEN** the TUI sidebar and the desktop split line read `OpenRouter $0.1832 + BYOK $0.0100 (≥1000 unknown)`
- **AND** the TUI dialog reads `≥1,000 unknown`

Covered by `test/gui-budget.check.ts` (the `splitLine(legacyTotals)` assertion) and `test/dialog-layout.check.ts` (the `truncatedLegacy` assertions).
