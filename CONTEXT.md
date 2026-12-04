# Ground Ball Context

This is the canonical current architecture and domain context. Historical implementation notes are not current interfaces; dated results live in Git history and [the archived ledger](docs/archive/public-release-implementation-ledger.md).

## Product contract

- Ground Ball combines a local-first historical MLB query engine with a bounded sourced baseball assistant in the same chat.
- The Published Query Catalog is the only structured-query capability authority. A Query Recipe is the visible, editable request; Query Plan v1 is its closed, deterministic, serializable meaning containing no user SQL or executable code. The compiler owns identifiers; user values are bound data.
- Every loaded primary Lahman field and row, and the synthesized TeamReference source, must remain discoverable and reachable through filtering, stable pagination, or export. The checked-in Coverage Report is the executable proof of that guarantee, and factual adapter results are available only when it passes and matches the runtime exactly.
- Retrosheet event queries are separately governed and never extend the Published Query Catalog.
- Assistant answers use `ground-ball-assistant-answer-v1`: at most five sourced facts with source records, observation times, fingerprints, scope limits, and required attribution.
- Assistant scope: team history through 2025, next-game context, historical World Series follow-ups, ten reviewed definitions, current regular-season MLB batting leaders, and probable pitchers for the next scheduled fixture. Injuries, news, and other unsupported conditions are rejected rather than dropped; current records require injected sources and freshness evidence; probable pitchers remain tentative.
- Bounded compound plans use two or three tool steps and at most one statistical query, composing no more than five sourced facts. Any unavailable step prevents a partial answer. Browser follow-up context contains only validated references; facts are retrieved again.
- One interpretation call dispatches validated queries or bounded research. The model does not consume tool results to plan further autonomous iterations. Evidence proves the returned operation and sources were executed; it does not prove the model preserved every condition in the original question.

## Public composition

`baseball_rag.public_app.create_app` is the public composition boundary. Local construction needs no bindings; public construction accepts only injected `PublicAppBindings` and fails closed when they are missing or unsafe. The public repository contains no concrete hosting adapter or environment-driven hosting construction; hosting integrations belong outside this repository.

Public admission uses a deployment-owned abuse identity, never the visitor cookie or caller-supplied forwarding headers. Resolver failure or an invalid identity refuses the request before charging the monthly budget. The deployment, not this repository, decides which identity metadata is trustworthy and stable across workers.

The direct-import `baseball_rag.api.server.app` remains available for local use and offline release proof only.

Public source owns the interpretation prompt, response schema, validation, and factual answer construction. Optional model transport and bounded external source callbacks are injected by the outer runtime; no transport or source callback owns product prompts, query semantics, or factual prose.

Interpretation grammar derives field operators and literal types from the Published Query Catalog. Listed seasons are alternatives; one World Series meeting is one research request including both teams. These instructions are model-independent.

## Release model

- `release/bundle/` is the immutable deterministic payload, assembled and verified against an exact source commit.
- Keep release topology non-circular: commit source artifacts first; the next commit may change only `release/bundle/**` and its direct parent must be the source commit.
- Release runtime pins the approved bundle digest and source commit independently before catalog imports. Approved digest provenance is an operator decision no public check can supply.
- Pregame adapters retain fresh normalized fixture evidence; external model and research envelopes have mandatory structural budgets. See [security hardening](docs/security-hardening.md).

## Scope boundaries

Broader news, injuries, unrestricted live statistics, and autonomous research remain outside the supported scope. Earlier experiments are evidence for decisions, not unimplemented work. The architecture and assistant guides describe the current implementation.

## Frozen seams

- Preserve the Query contracts and the exact Coverage Report.
- Preserve one Svelte/FastAPI application for local and public composition.
- Preserve safe text rendering, adjacent source citations, visible attribution, and evidence-complete local JSON downloads for assistant answers.
- Preserve a ten-second execution deadline, lease accounting, fail-closed public mode, and immutable runtime caching.
- Do not add a second query interface, hidden retry, local machine fallback, or public hosting implementation.

## Checks

Baseline checks (generators with `--check`, eval matrix, provider neutrality, Python and web tests, build, package parity) run in CI; `docs/development.md` is the local recipe. Run the risk-scaled subset before committing and regenerate checked-in artifacts when their inputs change.