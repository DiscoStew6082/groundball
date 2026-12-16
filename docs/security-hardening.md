# Security hardening

The 2026-10 repository security scan's repairs are enforced by regression tests over the HTTP, Query Run, release readiness, interpretation, ResearchSources, ingestion, and MCP interfaces; the historical scan record and validation receipts live in Git history.

| Finding | Enforcement boundary |
| --- | --- |
| Rotatable visitor cookie | Stable deployment identity, independent of visitor cookies |
| Request body buffered before size check | Public POST stream stops above 16 KiB; ten-second receive timeout |
| Stale or mismatched pregame fixture | Fresh retained normalized evidence must match displayed fixture fields |
| Export ceilings enforced too late | Rows suppressed before Python materialization; bounded public export rendering |
| Unauthenticated, unbounded HTTP MCP | Loopback transport and bounded Statcast work |
| Catalog paths escape release roots | Canonical relative paths and containment checks before asset access |
| Runtime accepts an unapproved bundle | Independent expected digest and verified snapshot used by runtime consumers |
| Unexpected Retrosheet ZIP entries | Exact known member allowlists and staged extraction |
| Unbounded downloads and ZIP expansion | Download, member, expansion, ratio and row budgets with staged installation |
| Unbounded model and research envelopes | Byte, structure and collection budgets at injected interfaces |

## Integration requirements

Hosting remains outside public source. The deployment initializer must supply the approved source commit and bundle digest independently of the bundle being checked. Compute and approve these values during release publication; reading an expected digest from an untrusted replacement at startup defeats the pin.

Pregame adapters must retain `source.record.normalized` with the fixture identity, team IDs, start, status and optional venue that drive the answer. Observation age is at most ten minutes, with sixty seconds of future clock skew. Current-leader and probable-pitcher evidence keeps the same normalized-record contract.

The optional MCP HTTP server is for local use. Remote service requires a separately authenticated gateway with ingress and rate controls. HTTP requests must use a loopback Host and, when present, a loopback Origin to prevent browser DNS rebinding. CORS is not authentication.

Offline ingestion needs exclusive access. Each installed file uses atomic replacement, and installation errors restore the previous file set. This is not a multi-file transaction for concurrent readers or machine power loss.

## Adapter and host obligations

Application checks cannot prevent an injected adapter from allocating an oversized object before returning it. Adapters and host processes must also enforce their own network and memory limits; public validation rejects oversized materialized results before copying, searching or serializing them.

On the macOS validation host, address-space limit calls are rejected, so an injected deployment runner must supply whole-process memory isolation there. These checks do not establish a hard macOS resident-memory ceiling.

Release snapshots admit only the fixed bundle payload, at most 64 MiB per file and 128 MiB total. The snapshot is private to the process owner and read-only by filesystem permissions; it is not isolation from another process running as that same owner.

Numeric budgets (export ceilings, DuckDB execution, ingestion, event archives, MCP tool and transport limits) live in `db/ingestion_limits.py`, `query/service.py`, `public_results.py`, `integration_budget.py`, and the MCP module; see the [MCP guide](../src/mlb_api_mcp/README.md) for operation and upstream-allocation limits. Treat the tests as the authority for exact values.

Public source validation and a regenerated Release Bundle do not establish live deployment or close scan records. Publication, private runtime integration and live verification are separate steps.