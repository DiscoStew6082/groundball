# API Reference

Start the single-origin FastAPI/Svelte application locally:

```bash
npm --prefix web run build
uv run groundball-ui
```

The default origin is `http://127.0.0.1:7861`.

## Endpoints

- `GET /health` — liveness.
- `GET /api/capabilities` — query, catalog, Coverage Report, Retrosheet, assistant, and browser-local history capabilities. `assistant.enabled` reflects injected support; topics come from the public research contract (`pregame`, `team_history`, `definition`, `series_meeting`, `current_leaders`, `probable_pitchers`). `llm_required: false` describes the independent structured query engine.
- `GET /api/query-catalog` — published sources, raw fields, promoted values, and relationships. Optional `source`, `search`, `offset`, `limit`.
- `GET /api/query-coverage` — the canonical checked-in JSON Coverage Report (`503` when missing or malformed). `GET /coverage-report` is the derived human view.
- `POST /api/retrosheet/queries` — separately governed Retrosheet event families only; unsupported shapes return `422` and never fall through to an LLM.

## `POST /api/query-runs`

Provide exactly one natural-language question or structured recipe. A natural-language request may include `previous_recipe` (only the preceding completed recipe) and `previous_context` with the preceding answer's bounded reference object: `version`, `topic`, `team`, `opponent`, `season`, and `statistic`. Unknown fields and context over 2 KB are rejected. Rows, factual prose, and server-side conversation state are never accepted as context.

```json
{ "question": "who had the most RBIs in 1962" }
```

```json
{
  "recipe": {
    "source": "Batting",
    "grain": "player-season",
    "selections": ["player.name", "season", "batting.RBI"],
    "predicate": {"kind": "compare", "value": "season", "operator": "equals", "literal": 1962},
    "ranking": {
      "value": "batting.RBI",
      "direction": "highest",
      "count": 1,
      "tie_policy": "include_ties",
      "within": []
    }
  }
}
```

Responses are rendering-neutral outcomes: `rows`, `no_data`, `exported`, `answer`, `needs_clarification`, `rejected`, `unavailable`, or `failed`. Factual rows are withheld when proof verification is unavailable.

With assistant bindings, a supported research question returns `kind: "answer"` with schema `ground-ball-assistant-answer-v1`: `title`, `summary`, up to five `facts` with adjacent citations by `source_ids`, `sources` (URL, observation time, license, attribution, supporting `record`, fingerprint), `limitations`, `attributions`, and reference-only `context`. Historical statistical facts retain their `query_run`; compound answers retain a follow-up `recipe`. The browser downloads this complete object locally. See [assistant scope](assistant.md).

Public composition applies admission, leases, and the ten-second execution deadline to query, assistant, and Retrosheet routes. Public bodies are read incrementally: receipt stops with `413` above 16 KiB, an incomplete body gets `408` after ten seconds, and rejected uploads never start a run or charge admission.

## Public application composition

Use `baseball_rag.public_app.create_app` with `PublicAppBindings` supplied by the outer runtime: a deployment-shared CAS implementation, stable digest material, an initializer, and a hard-stop execution runner. The public repository deliberately supplies no concrete hosting implementation.

The optional `abuse_identity: Callable[[Request], str]` binding must return a stable identity derived from trusted deployment metadata. It must remain consistent across workers and cannot use a cookie, an arbitrary request header, or a forwarded address without verifying the trusted proxy boundary. Network identities should group IPv6 privacy addresses by network prefix. Returned identities must be 1–512 printable ASCII bytes without spaces; they are HMAC-pseudonymized before storage. Resolver exceptions or invalid values return a sanitized 503 without starting execution or charging the monthly budget.

Without a resolver, all anonymous callers share one deployment bucket: one active run, three starts per minute, twelve starts per hour. This protects the shared 100-start monthly allowance against cookie rotation. Public admission neither reads nor issues a visitor cookie.

`QuestionBindings` optionally supplies local interpretation and `ResearchSources`; transports and source callbacks supply I/O, not alternative prompts, factual prose, or query semantics.

Portable configuration is limited to release bundle selection and its independently approved digest, local web assets, local-CI proof configuration, CORS origins, source identity, and runtime cache timing. Configure release identity before importing catalog modules. Default CORS origins are localhost and loopback only.