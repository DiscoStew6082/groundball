# Sourced baseball assistant

The assistant uses the existing chat and `POST /api/query-runs`. Public code owns its question interpretation contract, factual selection, evidence, and presentation. The outer runtime may inject model transport and bounded external source callbacks. Check `GET /api/capabilities` for enabled support; the deterministic query engine remains usable without these optional bindings.

## Supported scope

| Request | Evidence and limits |
| --- | --- |
| Historical context for one MLB team | Verified statistical Query Runs through 2025. Historical players are not presented as current participants. |
| Context for one team's upcoming game | The next listed, unstarted fixture; dated team statistics; supported historical World Series meetings between the opponents. Coverage is incomplete and start times may change. |
| Historical World Series follow-up | Both opponents and season carried as references; the retained games are retrieved and checked again. |
| Current batting leaders | Regular-season HR/RBI/SB, top one to five plus cutoff ties; fresh MLB records with retained raw provenance. |
| Probable pitchers | Next scheduled fixture within seven days; unannounced pitchers explicit and tentative status retained. |
| Comparison plus explanation | One verified statistical query and reviewed definition composed into at most five facts; unavailable parts prevent a partial answer. |
| Stat definition | Reviewed local definition with an MLB glossary citation: 2B, AVG, BB, ERA, HR, OPS, PO, RBI, SB, or WHIP. |

Research requests allow one to five details; answers may contain fewer when evidence is missing, with the limitation explicit. Injuries, rosters, news, betting, weather, live player totals, and current statistics beyond the listed leaderboards are outside this scope. Requested dates, additional teams, or other unsupported conditions must not be dropped to manufacture an answer. Ambiguous requests need clarification; unsupported requests are rejected. Specific historical statistical questions continue through the catalog-backed query engine.

## Interpretation and evidence

`question_interpretation.py` owns the prompt, response schema, validation, and `run_question_input`. The deterministic adapter is tried first; optional model interpretation returns catalog-derived slots, a direct recipe, a research request, a bounded compound plan, a clarification code, or rejection. It does not write factual answers, and every proposed recipe passes the published planner/compiler. Typed season scopes must fit the immutable release coverage.

A compound plan has two or three steps and at most one statistical query, preserving all requested players within it. Follow-up context accepts only version, topic, canonical team/opponent, season and statistic references within 2 KB, never prior factual prose.

This is a bounded agentic workflow: one interpretation may select several approved operations that the harness then validates and executes. It is not an autonomous research loop feeding tool results back to the model. Correct source evidence alone does not prove that every condition in the user's wording survived interpretation; scope guards and evaluations reduce that risk but do not eliminate it.

`assistant.py` validates source records and builds `ground-ball-assistant-answer-v1`. Each fact identifies its supporting sources with URLs, observation times, fingerprints, license information, and application-owned attribution. Current answers, including pregame fixtures, require observations no older than ten minutes with at most sixty seconds of clock skew, and pregame fixture identity must equal `source.record.normalized`; stale or mismatched evidence is unavailable. Observation time is not a promise that the source covers every game or has changed since the last observation.

The UI shows citations beside facts and required credits outside collapsed evidence, renders source text safely, permits HTTPS source links only, preserves the last completed answer after a failed attempt, and supports browser-local history with full evidence JSON downloads.

Injected model responses are capped (65,536 UTF-8 bytes, then bounded JSON structure budgets enforced by `integration_budget.py`); invalid envelopes fail closed. Adapters must also bound their own network reads and allocations before returning a result.

The Published Query Catalog remains the sole statistical capability authority. External records and model interpretation cannot introduce query formulas or bypass Coverage Report verification. Retrosheet event queries retain their separate supported families. See [architecture](architecture.md), [API](api.md), and [source attribution](source-attribution.md).