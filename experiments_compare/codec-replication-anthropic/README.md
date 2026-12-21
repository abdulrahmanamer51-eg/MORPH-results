# R: pre-registered replication on Apache Commons Codec (Claude Sonnet, 60 closed-loop + 360 offline runs)

Pre-registration: [`PREREG.md`](PREREG.md), committed (4b72783, 2026-12-20 19:00 +02:00) before any run.

- Subject: Defects4J **Codec-14f** (57 source files, 307 smells in round 1) and **Codec-18f** (63 files, 363 smells).
- Closed loop: `hq-ccmo`, `hybrid-ga-matched`, `random-k`, `greedy-k`, `all-smells`; Claude Sonnet 5.5; 2 versions x 6 seeds;
  same settings as the Commons Lang study (3,000 evaluations, 3 rounds, <= 5 files x 2 regions, coverage, SonarQube 26.8);
  neutral prompt label `SELECTED FIXES`; framework `main` with `MORPH_STUDY_COMPAT=1`; run 2026-12-20/21 on one laptop.
- Offline (`offline/`): round-1 problem of each version (exported from the seed-1 `hq-ccmo` run), 12 optimizers + HQ-CCMO
  ablation, 10 runs each, 3,000 evaluations.
- Incident (execution, not design): the runner cut cell ids at 60 characters, so the ids of `hybrid-ga-matched` lost their
  seed and seeds 2-4 of Codec-14f were skipped as done. Found after 19 cells, fixed (ids no longer cut), the seed-1 run
  re-keyed under its full id and the skipped runs executed (`ledger.jsonl`). All 60 cells completed with verdict
  NO_REGRESSIONS; no SonarQube or network failure.

## Results (smells removed per run, 12 pairs by version + seed; Holm over the four comparisons)

| Hypothesis | Condition | Median vs hq-ccmo (42) | HL shift [95% CI] | p (Holm) | Supported? |
| :-- | :-- | --: | --: | --: | :-- |
| H1 hq > all-smells | all-smells | 55 | +8.5 [0, 14] | 0.12 | no (opposite direction, n.s.) |
| H2 hq > greedy-k | greedy-k | 117.5 | +70 [53, 83] | 0.002 | **no, reversed** |
| H3 hq ~ random-k | random-k | 44.5 | +0.25 [-19, 17.5] | 1.00 | consistent (no difference; equivalence not shown) |
| H4 matched < hq | hybrid-ga-matched | 114.5 | +66.75 [51.5, 80.5] | 0.002 | **no, reversed** |
| H5 offline | Hybrid GA best, HQ-CCMO not first | HQ-CCMO 11th of 12 on both | | | yes |

About 60% of the smells removed by `greedy-k` and `hybrid-ga-matched` are SonarQube rule S5361 (`String#replaceAll` ->
`replace`) in Caverphone1/2.java, which these plans send and the HQ-CCMO plan rarely does; counting only removals of
attempted smells and excluding S5361 (exploratory, not pre-registered), all three conditions still remove more than
`hq-ccmo` (p = 0.016 / 0.001 / 0.0005). Files: `analysis/codec_analysis.json`, `analysis/per_condition.csv`, `summary/`.
