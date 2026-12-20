# Pre-registration: replication on a second subject (Apache Commons Codec)

Written 2026-12-20, before any closed-loop or offline run on Commons Codec. Not changed after the first run.

## Subject and design
- Subject: Apache Commons Codec through Defects4J, fixed versions **Codec-14f** (57 source files) and **Codec-18f**
  (63 source files); chosen as the two largest recent fixed versions with the `src/main/java` layout that compile and pass
  all tests in the container. Not chosen on outcomes.
- Closed loop (replication of RQ2 / E8 / E9): Claude Sonnet 5.5 (`anthropic:claude-sonnet-5-5`), 2 versions x 6 seeds = 12
  pairs per condition; conditions `hq-ccmo` (reference), `hybrid-ga-matched` (Hybrid GA front member closest to HQ-CCMO's
  knee size), `random-k`, `greedy-k`, `all-smells` (60 runs). Same settings as the main study: 3,000 evaluations, 3 rounds,
  <= 5 files and 2 regions per round, 3 compile-repair attempts, <= 2 attempts per smell, coverage and SonarQube 26.8.
  Neutral prompt label (`SELECTED FIXES`) in every condition (as E9). Framework `main` with `MORPH_STUDY_COMPAT=1`
  (formulation and graph context as executed in the main study). One batch, one machine, identical starting state per
  version and seed (one SonarQube before-analysis per version).
- Offline (replication of RQ1, E1): the round-1 problem of each version (exported from the first `hq-ccmo` run), twelve
  optimizers + HQ-CCMO ablation, 3,000 evaluations, 30 runs each if time allows, otherwise 10 (stated in the paper).

## Hypotheses (directions from the Commons Lang study), primary metric = original smells removed per run
- H1: `hq-ccmo` removes more smells than `all-smells`.
- H2: `hq-ccmo` removes more smells than `greedy-k`.
- H3: no detectable difference between `hq-ccmo` and `random-k` (TOST margin +-10% of the `hq-ccmo` median reported).
- H4: `hybrid-ga-matched` removes fewer smells than `hq-ccmo`.
- H5 (offline): a greedy-seeded NSGA-II (Hybrid GA) has the highest median hypervolume; HQ-CCMO does not rank first.

## Analysis plan
- Paired by version + seed; two-sided Wilcoxon signed-rank, Holm correction over the four comparisons with `hq-ccmo`,
  Hodges-Lehmann shift with 95% CI, Vargha-Delaney A12. Secondary metrics (break rate, files changed, SonarQube debt and
  bugs) reported descriptively with the same tests, not used for the hypotheses.
- Offline: Kruskal-Wallis + Holm-corrected Mann-Whitney U against the best optimizer and the greedy baseline, A12.
- Commons Codec and Commons Lang are analysed separately and compared by effect direction and size; runs are not pooled.
- All results are reported whichever direction they take. Runs with an infrastructure failure (SonarQube data missing,
  network failure of an LLM request) are repeated, as recorded in the ledger.
