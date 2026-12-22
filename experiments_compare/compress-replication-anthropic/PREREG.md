# Pre-registration: replication on a third subject (Apache Commons Compress)

Written 2026-12-22, before any closed-loop or offline run on Commons Compress. Not changed after the first run.

## Why
On Commons Lang the knee plan of HQ-CCMO beat `greedy-k`; on Commons Codec `greedy-k` (and the size-matched Hybrid GA) beat
it by a factor of almost three, with about 60% of their removals from one SonarQube rule (S5361) in two files. This third
subject tests which pattern generalises and whether a greedy advantage, if any, depends on a single rule cluster.

## Subject and design
- Defects4J **Compress-5f** (62 source files) and **Compress-12f** (97 source files): two fixed versions of different size
  that compile and pass all tests in the container (Java 6 build). Chosen before any run on size and build status only.
  (Gson was considered first but its test code does not compile in the container; Csv is too small; JxPath and
  Collections are much larger than the other subjects.)
- Closed loop: Claude Sonnet 5.5 (`anthropic:claude-sonnet-5-5`); conditions `hq-ccmo` (reference), `greedy-k`,
  `random-k`; 2 versions x 6 seeds = 12 pairs per comparison (36 runs). Same settings as the Commons Lang and Codec studies:
  3,000 evaluations, 3 rounds, <= 5 files and 2 regions per round, 3 compile-repair attempts, <= 2 attempts per smell,
  coverage, SonarQube 26.8; neutral prompt label `SELECTED FIXES`; framework `main` with `MORPH_STUDY_COMPAT=1`
  (formulation and graph context as executed in the Lang and Codec studies). One batch, one machine, identical starting
  state per version and seed.
- Offline: round-1 problem of each version (from the seed-1 `hq-ccmo` run), 12 optimizers + HQ-CCMO ablation, 10 runs each,
  3,000 evaluations.

## Hypotheses (primary metric: original smells removed per run)
- H1: `greedy-k` and `hq-ccmo` differ (two-sided; the direction is not predicted because Lang and Codec disagreed).
- H2: no detectable difference between `hq-ccmo` and `random-k` (TOST margin +-10% of the `hq-ccmo` median reported).
- H3 (rule-cluster explanation): the H1 comparison is repeated after removing, from all conditions, the single SonarQube
  rule that accounts for the largest share of `greedy-k`'s removals; the share of that rule and of the two files with the
  most `greedy-k` removals is reported for every condition.
- H4 (offline): the Hybrid GA has the highest median hypervolume and HQ-CCMO does not rank first.

## Analysis plan
- Paired by version + seed; two-sided Wilcoxon signed-rank; Holm over H1 and H2; Hodges-Lehmann shift with 95% CI; A12.
  H3 is a pre-specified sensitivity analysis (reported with its p-value, not used to adjust H1). Secondary metrics
  (break rate, files changed, SonarQube debt and bugs) descriptive.
- Offline: Kruskal-Wallis + Holm-corrected Mann-Whitney U against the best optimizer and the greedy baseline, A12.
- Compress, Codec and Lang are analysed separately and compared by direction and size; runs are not pooled.
- All results are reported whichever direction they take; infrastructure failures are repeated as recorded in the ledger.
