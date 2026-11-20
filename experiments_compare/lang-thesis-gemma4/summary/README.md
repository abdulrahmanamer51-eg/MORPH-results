# Experiment "lang-thesis-gemma4" — summary

Rebuilt 2026-10-30T17:56:20.532Z. 60 of 60 cells finished (0 failed, 0 not started). Run type full, 3 closed-loop round(s), 6 seeded run(s) per cell, reference condition "hq-ccmo".

Conditions: `hq-ccmo` = optimizer (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `optuna-motpe` = optimizer (OPTUNA_MOTPE); `all-smells` = all; `random-k` = random (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `greedy-k` = greedy (HYBRID_QUANTUM_CIRCULAR_MEMETIC).

## Conditions compared (gemma4:26b)

Median [Q1, Q3] over finished runs; p = Holm-adjusted vs "hq-ccmo" (Wilcoxon signed-rank on runs paired by subject + seed, Mann-Whitney U otherwise); A12 = P(condition > reference).

### Original smells removed (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 27.500 [24.000, 30.250] |  |  |  |
| optuna-motpe | 12 | 23.500 [22.750, 28.000] | 0.557 | 0.323 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 19.500 [18.000, 22.000] | 0.012 | 0.066 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 28.500 [26.250, 30.500] | 0.860 | 0.510 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 26.500 [23.250, 30.000] | 0.783 | 0.431 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -5.000 [-41.250, 33.750] |  |  |  |
| optuna-motpe | 12 | -2.500 [-15.000, 22.500] | 1.000 | 0.538 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | -47.500 [-65.000, -17.500] | 0.078 | 0.243 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -10.000 [-23.750, 26.250] | 1.000 | 0.510 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | -12.500 [-41.250, -7.500] | 0.286 | 0.365 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 8.000 [8.000, 9.000] |  |  |  |
| optuna-motpe | 12 | 9.000 [9.000, 10.000] | 0.439 | 0.722 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 10.000 [9.000, 10.000] | 0.439 | 0.760 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 9.000 [7.750, 9.000] | 1.000 | 0.569 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 11.000 [10.000, 12.000] | 0.016 | 0.865 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.099 [0.087, 0.119] |  |  |  |
| optuna-motpe | 12 | 0.086 [0.081, 0.088] | 0.231 | 0.292 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 0.043 [0.041, 0.050] | 0.002 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.103 [0.094, 0.109] | 0.850 | 0.472 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.091 [0.073, 0.098] | 0.353 | 0.337 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.170 [0.088, 0.224] |  |  |  |
| optuna-motpe | 12 | 0.137 [0.106, 0.167] | 1.000 | 0.424 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 0.235 [0.230, 0.257] | 0.107 | 0.799 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.139 [0.065, 0.186] | 1.000 | 0.382 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.155 [0.114, 0.212] | 1.000 | 0.521 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 1.000 [1.000, 1.000] |  |  |  |
| optuna-motpe | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| all-smells | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| random-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| greedy-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 99.001 [98.923, 99.077] |  |  |  |
| optuna-motpe | 12 | 98.974 [98.915, 99.087] | 0.970 | 0.507 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 99.098 [99.024, 99.184] | 0.084 | 0.778 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 99.069 [99.013, 99.113] | 0.388 | 0.688 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 99.045 [99.006, 99.172] | 0.388 | 0.694 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -8.000 [-15.000, -3.750] |  |  |  |
| optuna-motpe | 12 | -9.000 [-12.250, -7.000] | 1.000 | 0.479 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | -12.000 [-12.000, -9.500] | 1.000 | 0.476 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -10.500 [-12.250, -7.500] | 1.000 | 0.472 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | -13.000 [-14.250, -10.750] | 0.953 | 0.354 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -244 [-291, -199] |  |  |  |
| optuna-motpe | 12 | -170 [-198, -137] | 0.029 | 0.799 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | -175 [-201, -167] | 0.027 | 0.788 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -258 [-302, -184] | 0.910 | 0.486 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | -215 [-244, -194] | 0.467 | 0.642 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 15.036 [14.059, 15.821] |  |  |  |
| optuna-motpe | 12 | 87.529 [86.754, 88.994] | 0.002 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 16.890 [16.513, 17.351] | 0.700 | 0.840 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 15.252 [14.241, 16.007] | 0.700 | 0.569 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 15.280 [15.112, 15.706] | 0.700 | 0.583 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/durationMin.svg)

### Convergence over rounds

![convergence](figures/convergence.svg)

## Risk calibration (pooled fix outcomes of this experiment)

17843 outcomes, 3169 broke the build/tests. Predicted risk: Spearman rho 0.057 (p 0.000), ROC AUC 0.540, Brier 0.156, ECE 0.075. Logistic model on the risk features: CV AUC 0.598. Details: calibration.json; to use a model run `npx tsx scripts/calibrate_risk.ts experiments_out`.

## Human readability rating

No filled rating forms yet (see review/README.md in each run folder).

## Provenance

Ollama 0.40.10; models gemma4:26b 5571076f3d70; git n/a; LLM seed = run seed, temperature 0.2.
