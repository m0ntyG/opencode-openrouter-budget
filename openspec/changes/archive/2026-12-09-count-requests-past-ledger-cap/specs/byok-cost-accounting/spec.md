## MODIFIED Requirements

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

## ADDED Requirements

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
