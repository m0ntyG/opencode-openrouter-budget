# session-totals-sync Specification

## Purpose

How the session totals in the TUI sidebar, the desktop pill and the desktop panel stay correct after client restarts, server restarts and replies that arrive out of order.

## Requirements

### Requirement: Live updates replace a session's totals

When the server emits an `updated` event, the TUI and the desktop GUI SHALL replace the totals they hold for that session with the totals in the event. The desktop GUI SHALL also pass the event to the open panel, which reloads its request list.

#### Scenario: Update in the desktop GUI

- **WHEN** the server emits an `updated` event for a session with 1 request
- **THEN** the desktop store holds 1 request for that session
- **AND** its update listeners receive the event

Covered by `test/gui-store.check.ts` (`testStaleClientRejectionAndGenerationBump`, last part).

#### Scenario: Update in the TUI

- **WHEN** the server emits an `updated` event for a session
- **THEN** the TUI sidebar shows that event's totals

No automated test covers this.

### Requirement: Totals are back after a client restart

A client SHALL load a session's stored summary when it has no totals for that session, so the sidebar and the pill show the stored totals without waiting for a new request. It SHALL apply a summary only when the summary has entries.

#### Scenario: Summary without entries

- **WHEN** a loaded summary has no entries
- **THEN** the desktop GUI does not apply it

Covered by `test/gui-budget.check.ts` (the `shouldHydrate` assertion with message `nothing captured`).

### Requirement: The TUI loads each session once

The TUI SHALL load a session's summary when the sidebar shows an OpenRouter session it has no totals for, at most once per session for the life of the TUI, even when the load fails.

#### Scenario: TUI restarted in a session with spend

- **WHEN** the TUI restarts and the user opens an OpenRouter session with stored spend
- **THEN** the sidebar shows the stored session total before any new request

No automated test covers this.

### Requirement: The desktop GUI loads a session on first read

The desktop GUI SHALL load a session's summary the first time the store reads that session's totals. It SHALL try again on the next read when the load from the current server fails. After it connects to a new server, it SHALL load again every session it holds no totals for.

#### Scenario: Desktop app restarted in a session with spend

- **WHEN** the desktop app restarts and the pill shows for a session with stored spend
- **THEN** the pill shows the stored session total before any new request

No automated test covers this.

### Requirement: In the desktop GUI, a late summary never overwrites newer totals

The desktop GUI SHALL apply a loaded summary to a session's totals only when the summary has entries and either it holds no totals for that session or the summary reports more requests than the totals it holds (`shouldHydrate`). This applies to summaries loaded for the pill and for the panel. Known gap: the TUI does not make this check. It writes any loaded summary that has entries, so a reply that arrives after a live update can overwrite newer totals (#30).

#### Scenario: Summary arrives after a live update

- **WHEN** a live update has moved a session to 3 requests and a summary for 2 requests arrives later
- **THEN** the desktop GUI keeps the totals for 3 requests

Covered by `test/gui-budget.check.ts` (the `shouldHydrate` assertion with message `late reply`).

#### Scenario: Events already caught up

- **WHEN** the desktop GUI holds totals for 2 requests and a summary for 2 requests arrives
- **THEN** the desktop GUI keeps its totals

Covered by `test/gui-budget.check.ts` (the `shouldHydrate` assertion with message `events already caught up`).

#### Scenario: Server is ahead

- **WHEN** the desktop GUI holds totals for 1 request and a summary for 2 requests arrives
- **THEN** the desktop GUI applies the summary

Covered by `test/gui-budget.check.ts` (the `shouldHydrate` assertion with message `server is ahead`).

### Requirement: Updates keep arriving after a server restart

When the desktop app connects to a new server, the desktop GUI SHALL listen to the new server's events, load the wallet again and reload the open panel. It SHALL ignore replies and errors that belong to the connection from before the restart.

#### Scenario: Server restarts while a call is pending

- **WHEN** a summary call and a refresh call sent before a server restart fail after the restart
- **THEN** the desktop GUI does not mark the budget unavailable and keeps the new server's wallet
- **AND** live updates from the new server reach the store and its update listeners

Covered by `test/gui-store.check.ts` (`testStaleClientRejectionAndGenerationBump`).

### Requirement: An older wallet reply never replaces a newer one

The desktop GUI SHALL keep the wallet from its newest wallet request and drop the reply to any older wallet request.

#### Scenario: Refresh finishes before an earlier load

- **WHEN** a wallet refresh answers before an earlier wallet load
- **THEN** the desktop GUI keeps the refreshed wallet

Covered by `test/gui-store.check.ts` (`testOutOfOrderWalletReplyIsDropped`).

### Requirement: A cancelled call does not mark the budget unavailable

When a summary call is cancelled, the desktop GUI SHALL NOT mark the budget unavailable because of it. A failed summary call to the current server, and a failed wallet load or refresh that is still the newest wallet request, SHALL mark the budget unavailable until a later call succeeds.

#### Scenario: Summary call cancelled

- **WHEN** a summary call fails because its signal was aborted
- **THEN** the desktop GUI does not mark the budget unavailable

Covered by `test/gui-store.check.ts` (`testAbortedSummaryDoesNotMarkUnavailable`).

#### Scenario: Server plugin missing

- **WHEN** the wallet call to the current server fails
- **THEN** the desktop GUI marks the budget unavailable

No automated test covers this.
