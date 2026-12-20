# E9: neutral prompt label + random arm at equal plan size (Claude Sonnet, 36 runs)

In experiments E2–E8 every prompt contained a line `OPTIMIZER: <selector>` that named the selection strategy (e.g.
`HYBRID_QUANTUM_CIRCULAR_MEMETIC`, `HYBRID_GA_GREEDY`, "random baseline"). E9 fixes this line to the constant
`SELECTED FIXES` for every condition (`promptLabel` in `config.json`), so the prompts of the strategies differ only in
the approved smells, and adds a `random-k` arm to the size-matched comparison of E8.

- Conditions: `hq-ccmo`, `hybrid-ga-matched` (Hybrid GA front member closest to HQ-CCMO's knee size), `random-k`.
- Model `anthropic:claude-sonnet-5-5`, Lang-1f + Lang-5f, seeds 1–6, 3 rounds, 3000 evaluations, ≤ 5 files × 2 regions.
- Same starting state as E8 (`sameStartAs`: E8's SonarQube before-analyses read-only, 677 smells in round 1); framework
  `main` with `MORPH_STUDY_COMPAT=1` (graph and Graph RAG context as in E1–E8). Run 2026-12-19/20 on the laptop of E8.
- A first attempt of cell 1 could not read the SonarQube before-analysis and was stopped during round-1 planning,
  before any LLM request; it was re-run (ledger). No run had an LLM request fail for a network reason.

## Results (smells removed, paired by bug + seed, n = 12)

| Comparison | Medians | Hodges–Lehmann shift [95% CI] | Wilcoxon p |
| :-- | --: | --: | --: |
| hybrid-ga-matched vs hq-ccmo (E9) | 38.5 vs 47 | −5 [−7.5, −2.5] | 0.002 |
| random-k vs hq-ccmo (E9) | 42 vs 47 | −2.25 [−10, 5.5] | 0.44 |
| hybrid-ga-matched vs random-k (E9) | 38.5 vs 42 | −2.5 [−8, 2] | 0.26 |
| hq-ccmo: neutral (E9) vs named label (E8) | 47 vs 43 | +2 [−2.5, 5] | 0.44 (TOST ±5: p = 0.041) |
| hybrid-ga-matched: neutral (E9) vs named (E8) | 38.5 vs 35.5 | +3 [−1, 6.5] | 0.18 |

The size-matched deficit of the Hybrid GA persists with the neutral label; the label had no detectable effect on the
number of removed smells. Files: `summary/` (runner summary), `analysis/e9_analysis.json` (all metrics),
`analysis/paired_runs.csv` (per bug + seed, E8 and E9).
