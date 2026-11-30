# Experiment "lang-thesis-anthropic-hybridga" — summary

Rebuilt 2026-11-05T15:27:16.058Z. 12 of 12 cells finished (0 failed, 0 not started). Run type full, 3 closed-loop round(s), 6 seeded run(s) per cell, reference condition "hq-ccmo".

Conditions: `hybrid-ga-graph` = optimizer (HYBRID_GA_GREEDY).

Compared READ-ONLY with 60 finished cell(s) of `experiments_compare/lang-thesis-anthropic` (conditions `hq-ccmo`, `optuna-motpe`, `all-smells`, `random-k`, `greedy-k`), paired by subject + seed; Holm correction covers all compared conditions.

## Conditions compared (anthropic:claude-sonnet-5-5)

Median [Q1, Q3] over finished runs; p = Holm-adjusted vs "hq-ccmo" (Wilcoxon signed-rank on runs paired by subject + seed, Mann-Whitney U otherwise); A12 = P(condition > reference).

### Original smells removed (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hybrid-ga-graph | 12 | 39.000 [36.750, 41.500] | 0.016 | 0.177 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo (reference) | 12 | 45.500 [42.500, 47.500] |  |  |  |
| optuna-motpe | 12 | 38.000 [35.000, 40.500] | 0.006 | 0.111 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 35.500 [32.000, 36.000] | 0.002 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 43.000 [41.500, 46.250] | 0.780 | 0.406 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 32.500 [31.750, 35.750] | 0.002 | 0.035 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hybrid-ga-graph | 12 | 138 [92.500, 148] | 0.237 | 0.212 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo (reference) | 12 | 183 [140, 215] |  |  |  |
| optuna-motpe | 12 | 150 [124, 196] | 1.000 | 0.438 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 113 [90.000, 140] | 0.111 | 0.222 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 190 [179, 218] | 1.000 | 0.597 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 120 [67.500, 148] | 0.032 | 0.167 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hybrid-ga-graph | 12 | 13.000 [13.000, 13.000] | 0.002 | 0.986 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo (reference) | 12 | 10.500 [10.000, 11.000] |  |  |  |
| optuna-motpe | 12 | 11.000 [10.000, 11.000] | 1.000 | 0.493 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 11.000 [10.000, 11.250] | 1.000 | 0.573 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 10.000 [9.000, 11.000] | 0.527 | 0.358 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 12.500 [12.000, 13.000] | 0.008 | 0.917 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hybrid-ga-graph | 12 | 0.103 [0.100, 0.112] | 0.002 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo (reference) | 12 | 0.163 [0.143, 0.174] |  |  |  |
| optuna-motpe | 12 | 0.122 [0.116, 0.130] | 0.002 | 0.049 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 0.080 [0.075, 0.082] | 0.002 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.142 [0.133, 0.150] | 0.204 | 0.285 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.106 [0.101, 0.122] | 0.002 | 0.059 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hybrid-ga-graph | 12 | 0.080 [0.073, 0.083] | 0.010 | 0.896 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo (reference) | 12 | 0.000 [0.000, 0.016] |  |  |  |
| optuna-motpe | 12 | 0.063 [0.039, 0.074] | 0.012 | 0.753 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 0.062 [0.062, 0.062] | 0.014 | 0.757 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.063 [0.036, 0.108] | 0.049 | 0.753 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.071 [0.069, 0.073] | 0.010 | 0.944 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hybrid-ga-graph | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| hq-ccmo (reference) | 12 | 1.000 [1.000, 1.000] |  |  |  |
| optuna-motpe | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| all-smells | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| random-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| greedy-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hybrid-ga-graph | 12 | 98.994 [98.943, 99.014] | 1.000 | 0.410 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo (reference) | 12 | 99.010 [98.931, 99.042] |  |  |  |
| optuna-motpe | 12 | 98.935 [98.848, 98.977] | 0.757 | 0.271 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 99.036 [99.007, 99.054] | 1.000 | 0.604 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 98.983 [98.943, 99.031] | 1.000 | 0.465 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 98.896 [98.835, 98.971] | 0.757 | 0.243 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hybrid-ga-graph | 12 | -23.000 [-24.000, -21.000] | 0.028 | 0.851 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo (reference) | 12 | -27.000 [-28.000, -26.500] |  |  |  |
| optuna-motpe | 12 | -20.500 [-22.250, -18.000] | 0.012 | 0.903 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | -18.000 [-20.000, -15.000] | 0.002 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -24.000 [-28.250, -21.750] | 0.225 | 0.639 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | -16.500 [-17.000, -15.000] | 0.004 | 0.997 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hybrid-ga-graph | 12 | -373 [-410, -329] | 0.004 | 0.910 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo (reference) | 12 | -460 [-506, -414] |  |  |  |
| optuna-motpe | 12 | -322 [-389, -269] | 0.005 | 0.882 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | -277 [-336, -244] | 0.004 | 0.993 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -423 [-513, -349] | 0.569 | 0.611 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | -296 [-330, -280] | 0.002 | 0.993 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hybrid-ga-graph | 12 | 12.502 [12.210, 13.189] | 0.733 | 0.549 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo (reference) | 12 | 12.441 [12.091, 12.880] |  |  |  |
| optuna-motpe | 12 | 84.356 [84.007, 86.617] | 0.002 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 13.035 [12.597, 13.422] | 0.048 | 0.722 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 11.852 [11.307, 12.551] | 0.085 | 0.285 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 13.703 [13.152, 14.081] | 0.037 | 0.882 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/durationMin.svg)

### Convergence over rounds

![convergence](figures/convergence.svg)

## Risk calibration (pooled fix outcomes of this experiment)

3815 outcomes, 274 broke the build/tests. Predicted risk: Spearman rho 0.090 (p 0.000), ROC AUC 0.590, Brier 0.090, ECE 0.153. Logistic model on the risk features: CV AUC 0.675. Details: calibration.json; to use a model run `npx tsx scripts/calibrate_risk.ts experiments_out`.

## Human readability rating

No filled rating forms yet (see review/README.md in each run folder).

## Provenance

Ollama 0.40.10; models qwen2.5-coder:7b dae161e27b0e, codellama:latest 8fdf8f752f6e, llama3:latest 365c0bd3c000, gemma4:26b 5571076f3d70, phi3:latest 4f2222927938, llama3:8b 365c0bd3c000, tinyllama:latest 2644915ede35, anthropic:claude-sonnet-5-5; git n/a; LLM seed = run seed, temperature .
