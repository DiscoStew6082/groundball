# Architecture

Ground Ball has one structured-query pipeline and a bounded sourced assistant, presented through the same application:

```text
question or recipe -> Recipe Adapter -> Query Plan v1 validator
  -> catalog-bound compiler -> DuckDB execution -> QueryEvidence + Coverage proof
  -> HTTP / CLI / Svelte
```

Failure outcomes (`NeedsClarification`, `Rejected`, `ExecutionUnavailable`, `NoData`, `Exported`, `ExecutionFailed`) are part of the contract; the closed plan schema, parameterization, and deterministic ordering are enforced by `contracts.py`, `compiler.py`, and their tests.

## Authority boundaries

The Published Query Catalog owns sources, raw fields, promoted values, grains, relationships, combinations, recipes, operations, formulas, roll-up policy, and public visibility. The runtime never discovers a second semantic vocabulary from Python registries or router rules.

The compiler owns all SQL structure and identifiers; recipe literals become bound parameters. Cross-source results use only catalog-declared relationships and combinations. Ranking and pagination use deterministic total ordering with explicit tie policy.

## Question interpretation and sourced answers

`question_interpretation.py` owns the model prompt, closed response schema, validation, and `run_question_input`. The deterministic adapter runs first; injected interpretation may only propose typed statistics slots, a published recipe, a bounded research request or compound plan, a clarification code, or rejection. It cannot supply factual prose or SQL, and every proposed recipe passes the same planner and compiler.

`assistant.py` owns factual selection and rendering for the topics in `RESEARCH_TOPICS`. Statistical facts retain their immutable Query Run and QueryEvidence; `ResearchSources` supplies bounded fixture, postseason, and optional current records that public code validates and composes into `ground-ball-assistant-answer-v1` (at most five sourced facts, application-owned credits). The outer runtime owns model transport and external I/O; the public repository remains the source of product behavior.

Fixture metadata identifies the next listed upcoming game, not a complete schedule. Statistical history ends in 2025. Unsupported conditions must be rejected or clarified, never removed to produce a generic answer. See [assistant.md](assistant.md) for the capability table, evidence rules, and structural budgets.

## Data identity and evidence

DuckDB loads People, Batting, Pitching, Fielding, and the versioned TeamReference asset. Runtime compatibility compares the catalog against a semantic data-manifest hash: provenance timestamps may change without changing identity, but content, checksums, row counts, or schema changes invalidate it.

Every successful execution produces QueryEvidence binding the canonical plan, catalog revision, data release, SQL, bound values, and result/source fingerprints; returned rows are immutable snapshots. The Coverage Report independently binds that evidence to generated release proof. If the proof is missing, failing, malformed, hash-invalid, or stale, adapters return `unavailable` and never expose unverified factual rows.

## Completeness proof

`generate_coverage_report.py` blocks network access and exercises six fixed gates covering catalog/schema identity, raw discovery and full-row traversal, promoted values and combinations, plan parsing and rejection cases, outcome/evidence completeness, and the absence of LLM, network, or local-runtime dependencies. The JSON report is canonical; Markdown and the HTTP view are derived from it.

## Separate capabilities

Retrosheet event queries use six explicit template families and a checksum-validated team identity reference. They are not a fallback for arbitrary questions. Legacy biography and open-explanation modules are auxiliary, are not the assistant's factual answer path, and do not arbitrate structured statistics or extend the Published Query Catalog.