# request-ledger Specification

## Purpose

How the server plugin records the usage of each OpenRouter response in a per-session ledger, and which part of that ledger it sends to the TUI and the desktop GUI.

## Requirements

### Requirement: Capturing usage does not change the model response

For every OpenRouter response (the `http.response` session hook with `providerID: 'openrouter'`), the server SHALL split the body into two streams. It SHALL pass one stream on to OpenCode in a new response with the same status, status text and headers. It SHALL read the other stream in the background, so OpenCode does not wait for the capture. When the response has no body or the body cannot be split, the server SHALL leave the response as it is and record nothing.

#### Scenario: Streamed response

- **WHEN** OpenRouter answers with an event stream
- **THEN** OpenCode receives a response with the same status, status text, headers and body bytes
- **AND** the plugin reads its own copy without delaying OpenCode's copy

No automated test covers this.

#### Scenario: Malformed stream data

- **WHEN** a response contains a data line that is not valid JSON
- **THEN** the parser takes no usage from that line and does not throw

Covered by `test/parse.check.ts` (test `never throws on malformed lines`).

### Requirement: Usage is read from streamed and plain responses

The server SHALL read usage from the last `data:` line of an event stream whose JSON carries a `usage` object, and from a plain JSON body. A body whose content type is not `text/event-stream` SHALL be read as JSON when it starts with `{`, and as an event stream otherwise. Lines without `usage`, and `data: [DONE]`, SHALL be ignored. Usage without a numeric `cost` SHALL keep its token counts and record the cost as unknown. A response without usage SHALL record nothing.

#### Scenario: Event stream with usage in the final chunk

- **WHEN** an event stream ends with a chunk that carries `usage`
- **THEN** the plugin takes the generation ID, model, cost and token counts from that chunk

Covered by `test/parse.check.ts` (test `captures usage from the final data chunk of an SSE transcript`).

#### Scenario: Plain JSON body

- **WHEN** a non-streamed response has a JSON body with `usage`
- **THEN** the plugin takes the model and cost from that body

Covered by `test/parse.check.ts` (test `captures usage from a plain, non-streaming JSON body`).

#### Scenario: Usage without a cost

- **WHEN** a chunk carries token counts but no `cost`
- **THEN** the captured usage keeps its token counts
- **AND** its cost is unknown

Covered by `test/parse.check.ts` (test `usage without a cost field still yields tokens, with a null cost`).

#### Scenario: Stream without usage

- **WHEN** no chunk of an event stream carries `usage`
- **THEN** the plugin captures nothing

Covered by `test/parse.check.ts` (test `ignores chunks without usage`).

### Requirement: Aborted responses record nothing

The server SHALL record no entry and report no error when reading its copy of a response fails, for example because the request was aborted.

#### Scenario: User cancels a request mid-stream

- **WHEN** the response stream is aborted before it ends
- **THEN** no ledger entry is added for that request

No automated test covers this.

### Requirement: Each capture updates the ledger and is announced

For each captured response, the server SHALL add an entry (time, role, model, cost, BYOK cost, input and output tokens, generation ID) to the session's ledger, update `totalUSD`, `byokUSD` and `unknownBYOK`, and emit an `updated` event. The event SHALL carry the session ID, the three totals, the model, cost and BYOK cost of the new entry, and the request count.

#### Scenario: Request captured

- **WHEN** the server captures usage for a session
- **THEN** it emits an `updated` event with the new totals and the new entry's BYOK cost

Covered by `test/ledger.check.ts` (the `capture` helper waits for the `updated` event; tests `a BYOK request keeps OpenRouter's cost at 0 and adds the upstream cost separately`, `a non-BYOK request leaves BYOK alone, since its upstream figure is already inside cost` and `usage without is_byok is counted separately as unknown BYOK` assert on it).

### Requirement: Spend totals cover every request

The ledger SHALL keep only the newest 1000 entries of a session. `totalUSD`, `byokUSD` and `unknownBYOK` SHALL include every captured request, including requests whose entries were dropped. Known gap: the request count is the number of retained entries, so it stops at 1000 while the totals keep growing (#16).

#### Scenario: Session past 1000 requests

- **WHEN** a session records its 1001st request
- **THEN** the oldest entry is dropped
- **AND** the totals still include the dropped request's cost

No automated test covers this.

### Requirement: The ledger is stored per session

The server SHALL save a session's ledger, with its entries and its totals, under the storage key `spend/<sessionID>` after each captured request. It SHALL keep loaded ledgers in memory and read a ledger from storage the first time a session is used after the server starts. A stored value that cannot be read or decoded SHALL start a new, empty ledger. A failed storage read or write SHALL NOT stop the capture; the server logs it as a warning, at most one warning a day.

#### Scenario: Server restart

- **WHEN** the server restarts and a client asks for the summary of a session with stored spend
- **THEN** the summary reports the stored totals and request count

No automated test covers this.

#### Scenario: Stored ledger that does not decode

- **WHEN** the stored value under `spend/<sessionID>` does not match the ledger schema
- **THEN** the session starts with zero totals and no entries

No automated test covers this.

### Requirement: The summary sends the newest 200 entries

A session summary SHALL contain the session totals, the request count, at most the newest 200 entries (oldest first) and the server's last fetched wallet, which can be null. A summary for an empty session ID SHALL report zero totals and no entries.

#### Scenario: Session with more than 200 requests

- **WHEN** a client asks for the summary of a session with 450 retained entries
- **THEN** the summary has the newest 200 entries
- **AND** it reports 450 requests

No automated test covers this.

### Requirement: A partial list of requests is labelled

When a summary has fewer entries than the session has requests, the TUI dialog and the desktop panel SHALL say how many of the requests they show.

#### Scenario: TUI dialog with a partial list

- **WHEN** the summary has 3 entries and reports 450 requests
- **THEN** the dialog heading reads `Requests · 3 of 450 shown · newest first`

Covered by `test/dialog-layout.check.ts` (test `says in the heading when the server sent only the newest requests of the session`).

#### Scenario: Desktop panel with a partial list

- **WHEN** the summary has 200 entries and reports 450 requests
- **THEN** the panel heading reads `Requests (200 of 450 shown, newest first)`

No automated test covers this.
