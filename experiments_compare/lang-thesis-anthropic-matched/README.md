# Size-matched Hybrid GA vs HQ-CCMO (Claude Sonnet, 24 runs)

Do HQ-CCMO's end-to-end gains come only from the size of its plan? In every round, condition `hybrid-ga-matched`
first runs HQ-CCMO to get its knee size *k*, then approves the member of the Hybrid GA (+ Graph) Pareto front
whose number of approved smells is closest to *k* (ties: lower predicted risk). Over all 36 rounds the matched plan
differed from *k* by at most 3 smells (median 1). The reference `hq-ccmo` was run again in the same batch, so the
two conditions share the machine, tool versions, starting state and model version.

- Model `anthropic:claude-sonnet-5-5`, Lang-1f + Lang-5f, seeds 1–6, 3 rounds, 3000 evaluations,
  ≤ 5 files × 2 regions per round, Defects4J + coverage + SonarQube 26.8 (`config.json`).
- Run 2026-12-01/02 on a different computer from the other experiments (laptop, Intel i7-8750H, 16 GB RAM).
  Run times are therefore not comparable with the other experiments and are not reported.
- Starting state: the fresh SonarQube before-scan on this computer reported 491 issues instead of 490
  (code smells 472 and SonarQube debt 5773 min unchanged), so round 1 offers 677 instead of 676 smells and
  HQ-CCMO's knees differ from the earlier experiments. Compare the two conditions within this batch.
- A network outage made 44 of 104 LLM requests of cell 11 (Lang-1f, hq-ccmo, seed 6) fail; that run and the
  interrupted cell 12 were discarded and re-run (`runs/c011_2`, `runs/c012`). No other run had an LLM request
  fail because of the network.

## Results (paired by bug + seed, n = 12)

| Metric (median) | hq-ccmo | hybrid-ga-matched | Hodges–Lehmann shift [95% CI] | Wilcoxon p | A12 (matched vs hq) |
| :-- | --: | --: | --: | --: | --: |
| Smells removed | 43 | 35.5 | −6.75 [−10.5, −2.5] | 0.002 | 0.15 |
| Removal rate | 0.145 | 0.118 | −0.031 [−0.042, −0.016] | 0.002 | 0.03 |
| SonarQube debt change (min) | −465.5 | −333.5 | +125 [+72.5, +177] | < 0.001 | 0.88 |
| Files changed | 10 | 13 | +3 [+2.5, +3.5] | < 0.001 | 1.00 |
| Smells attempted | 242.5 | 275 | +23.25 [+2, +36.5] | 0.028 | 0.79 |
| Break rate | 0.044 | 0.075 | +0.003 [−0.011, +0.051] | 0.43 | 0.59 |
| Final code without regressions | 12/12 | 12/12 | – | – | – |

TOST equivalence of smells removed with margin ±5: p = 0.85 (not equivalent). HQ-CCMO removed more smells in 11
of 12 pairs. The new hq-ccmo runs are consistent with the earlier Claude runs (median 43 vs 45.5,
Mann–Whitney p = 0.32).

## Why the matched plan removed fewer smells (mechanism checks)

- The deficit is already present in round 1 (median 10.5 vs 12 removed, p = 0.028).
- Not which files were sent: the matched plan approves smells in fewer files per round (59.3 vs 65.5, p < 0.001),
  and its removal rate is lower in all 13 files sent by both conditions.
- Not the rule mix: at hq-ccmo's per-rule removal rates its submissions would remove 16.5 %, not 11.6 %.
- Within the same file and rule: 11.3 % vs 13.7 % removed.
- Prompt density: more smells per sent file (18.3 vs 16.2, p = 0.026). Per (run, round, file), the condition effect
  on the removal rate is −0.018 (p = 0.013), −0.010 (p = 0.19) controlling for log(submitted smells), and −0.027
  (p = 0.007) additionally controlling for file and round: density accounts for part, but not all, of the gap.
- Method-region coverage (2 regions per file): 15.7 % vs 17.6 % of the submitted smells (p = 0.016), but not
  related to the run-level gap (Spearman −0.19, n.s.).
- The mechanism could not be identified from the recorded data.

Files: `summary/` (runner summary), `analysis/mechanism.json` and `analysis/mechanism_regressions.txt` (checks above), `analysis/matched_analysis.json` (all tests), `analysis/paired_runs.csv`,
`analysis/plan_sizes_per_round.csv` (HQ-CCMO knee and approved plan size per run and round).
