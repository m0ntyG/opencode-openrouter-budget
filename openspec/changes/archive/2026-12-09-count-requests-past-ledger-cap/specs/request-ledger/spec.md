## MODIFIED Requirements

### Requirement: Spend totals cover every request

The ledger SHALL keep only the newest 1000 entries of a session. `totalUSD`, `byokUSD`, `unknownBYOK` and the request count SHALL include every captured request, including requests whose entries were dropped. The summary and the `updated` event SHALL report that request count, not the number of retained entries.

#### Scenario: Session past 1000 requests

- **WHEN** a session records its 1001st request
- **THEN** the oldest entry is dropped
- **AND** the totals still include the dropped request's cost
- **AND** the request count is 1001

Covered by `test/ledger.check.ts` (the `afterCap` assertions: the count goes to 1001 while the stored entries stay at 1000).

#### Scenario: Stored request count keeps growing

- **WHEN** a stored ledger has a request count of 1500 and the server captures one more request
- **THEN** the `updated` event reports 1501 requests and no lower-bound mark

Covered by `test/ledger.check.ts` (the `counted` assertions).

## ADDED Requirements

### Requirement: Request counts that cannot be rebuilt are lower bounds

The server SHALL load a ledger stored before the request count existed and start its count at its number of entries. Below 1000 entries the count SHALL be exact. At 1000 entries the server SHALL mark the count as a lower bound (`requestsLowerBound`), store that mark and keep it after new requests arrive. A summary or `updated` event without the mark SHALL mean an exact count.

#### Scenario: Small legacy ledger

- **WHEN** a ledger stored without a request count has one entry
- **THEN** the summary reports 1 request with no lower-bound mark

Covered by `test/ledger.check.ts` (the `after.requestsLowerBound` assertion).

#### Scenario: Legacy ledger at the cap

- **WHEN** a ledger stored without a request count has 1000 entries
- **THEN** the summary reports 1000 requests marked as a lower bound
- **AND** after one more captured request the `updated` event reports 1001 requests, still marked as a lower bound

Covered by `test/ledger.check.ts` (the `fullLegacy`, `fullByok` and `afterCap` assertions).

### Requirement: Lower-bound request counts are shown with a ≥ prefix

The TUI and the desktop GUI SHALL show a request count that is marked as a lower bound with a `≥` prefix.

#### Scenario: Lower-bound request count in the TUI sidebar and the desktop pill

- **WHEN** a session has 1000 requests marked as a lower bound and a total of $0.1932
- **THEN** the pill reads `$0.1932 · ≥1000 req`
- **AND** the session line reads `Session total $0.1932 · ≥1000 req`

Covered by `test/gui-budget.check.ts` (the `pillLabel(legacyTotals)` and `sessionLine(legacyTotals)` assertions).

#### Scenario: Lower-bound request count in the TUI dialog

- **WHEN** the dialog shows a summary with 3 entries and 1000 requests marked as a lower bound
- **THEN** the summary reads `≥1,000 requests`
- **AND** the heading reads `Requests · 3 of ≥1,000 shown · newest first`

Covered by `test/dialog-layout.check.ts` (the `truncatedLegacy` assertions).

#### Scenario: Lower-bound request count in the desktop panel

- **WHEN** the panel shows a summary with 200 entries and 1000 requests marked as a lower bound
- **THEN** the panel heading reads `Requests (200 of ≥1,000 shown, newest first)`

No automated test covers this.
