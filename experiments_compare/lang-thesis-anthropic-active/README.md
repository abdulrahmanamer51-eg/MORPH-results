# E10: repaired graph inputs end-to-end (Commons Lang, Claude Sonnet, 36 runs)

E1-E9 ran with a Java parser that emitted no `CALLS` edges: the fan-in term was always 0, the complexity term mostly at its
default (13 distinct predicted-risk values), the call coupling never occurred and Graph RAG produced only hop-1 lines.
E10 repeats the key comparison with the repaired graph: framework `main` WITHOUT `MORPH_STUDY_COMPAT`, runner override
`activeInputs: true` (method complexity from the graph, strongest coupling edges under the 6,000 cap), so the risk uses
fan-in and method complexity, the coupling includes calls, and Graph RAG adds call (hop 2) and caller (hop 3) lines.

- Conditions `hq-ccmo`, `random-k`, `greedy-k`; neutral prompt label `SELECTED FIXES`; Lang-1f + Lang-5f, seeds 1-6.
- Same start as E8/E9 (`sameStartAs`: E8's SonarQube before-analyses, 677 smells); run 2026-12-22 on the laptop of E8/E9.
- All 36 runs: verdict NO_REGRESSIONS; no failed or repeated cell.

## Results (smells removed, 12 pairs by bug + seed)

| Comparison | Medians | Hodges-Lehmann shift [95% CI] | p |
| :-- | --: | --: | --: |
| random-k vs hq-ccmo (E10) | 44.5 vs 45.5 | +3.5 [-3, 8] | Holm 0.41 (TOST +-10%: 0.29) |
| greedy-k vs hq-ccmo (E10) | 36 vs 45.5 | -6.5 [-10, -4] | Holm 0.004 |
| hq-ccmo: E10 vs E9 (as executed, other batch) | 45.5 vs 47 | -0.5 | 0.77 |

Break rate of hq-ccmo: median 0.072 (E9) -> 0.000 (E10), p = 0.012 (cross-batch; coincides with the richer Graph RAG
context). Predicted-risk calibration on the outcomes of the runs: ROC AUC 0.52 with the repaired risk (E10, 8,741 outcomes,
159 distinct values) vs 0.54 with the as-executed risk (E9). Files: `analysis/e10_analysis.json`, `summary/`.
