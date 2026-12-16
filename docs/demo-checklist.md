# Demo Checklist

```bash
uv sync
npm --prefix web ci
npm --prefix web run build
uv run groundball-ui
```

Open `http://127.0.0.1:7861/`.

The structured-query steps are covered deterministically by the eval matrix, raw-surface tests, and Coverage Report gates; the demo's job is presenting them:

1. Ask `who had the most RBIs in 1962`; open SQL and QueryEvidence to show inspectable proof.
2. Discover `GIDP` in the catalog and build a raw query, showing the raw surface is not hidden behind promoted stats.
3. Export a result and show that the downloaded snapshot matches the visible rows.
4. Open the Coverage Report and show the passing gates.

When `assistant.enabled` is true, use these representative prompts:

| Prompt | What to inspect |
| --- | --- |
| How many homers did Aaron Judge hit in 2023? | 37, with the historical query and its evidence. |
| Show Aaron Judge home runs in 2021 and 2023, separately. | Only the two requested seasons; no implicit intermediate year. |
| Compare Aaron Judge and Shohei Ohtani OPS in 2023 and explain OPS. | Both players, the requested season, the definition and evidence for each part. |
| Explain that statistic again. | Reference-only context from the preceding answer; definition retrieved again. |
| Give me five interesting details about the upcoming Braves game. | Selected matchup/date, available source-backed facts, dated historical context and explicit limits. |
| Who are the top five MLB home run hitters this season? | Fresh regular-season records and cutoff ties; values depend on the source observation. |
| Who is expected to pitch in the next Braves game? | Scheduled matchup and pitchers marked probable or unannounced. |
| Give me three details about the 2021 World Series between the Braves and Astros. | Retained records, citations and the full visible Retrosheet credit. |

Also check a request for unsupported injury/news information. It should explain the limitation without inventing facts or silently answering a different question. A model outage may produce unavailable; do not count a safe refusal as a successfully answered question.