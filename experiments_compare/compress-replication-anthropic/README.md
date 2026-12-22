# R2: pre-registered replication on Apache Commons Compress (Claude Sonnet, 36 closed-loop runs + offline)

Pre-registration: [`PREREG.md`](PREREG.md), committed (a13c801, 2026-12-22 03:11 +02:00) before any run.

- Defects4J **Compress-5f** (62 source files, 373 smells in round 1) and **Compress-12f** (97 files, 485 smells).
- Conditions `hq-ccmo`, `greedy-k`, `random-k`; Claude Sonnet 5.5; 6 seeds per version; settings as for Lang and Codec;
  neutral prompt label; framework `main` with `MORPH_STUDY_COMPAT=1`. All 36 runs NO_REGRESSIONS; no failed cell.

## Closed loop (smells removed, 12 pairs; Holm over H1, H2)

| Hypothesis | Medians | Hodges-Lehmann shift [95% CI] | p (Holm) | Result |
| :-- | --: | --: | --: | :-- |
| H1 greedy-k vs hq-ccmo (two-sided) | 58.5 vs 59.5 | -4.5 [-12, 3.5] | 0.56 | no difference |
| H2 random-k vs hq-ccmo | 56.5 vs 59.5 | -5.5 [-11, 2.5] | 0.56 (TOST 0.45) | consistent (no difference; equivalence not shown) |

H3 (pre-registered sensitivity): greedy-k's most frequent removed rule is the heuristic Long Method (22% of its removals,
18% for hq-ccmo); without it greedy-k removed 44.5 vs 37.5 attempted smells (p = 0.052). No rule cluster as on Commons
Codec. SonarQube bugs fell in every condition (median -6 per run). Offline (H4, `offline/`): the Hybrid GA has the best median hypervolume on both versions (1.136, 1.114); HQ-CCMO ranks 11th and 10th of 12, below the greedy baseline (9th) - H4 supported.
Files: `analysis/compress_analysis.json`, `summary/`, `ledger.jsonl`.
