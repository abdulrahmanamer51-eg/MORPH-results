# Experiment "lang-thesis-gpu" — summary

Rebuilt 2026-10-27T15:28:08.894Z. 60 of 60 cells finished (0 failed, 0 not started). Run type full, 3 closed-loop round(s), 6 seeded run(s) per cell, reference condition "hq-ccmo".

Conditions: `hq-ccmo` = optimizer (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `optuna-motpe` = optimizer (OPTUNA_MOTPE); `all-smells` = all; `random-k` = random (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `greedy-k` = greedy (HYBRID_QUANTUM_CIRCULAR_MEMETIC).

## Conditions compared (qwen2.5-coder:7b)

Median [Q1, Q3] over finished runs; p = Holm-adjusted vs "hq-ccmo" (Wilcoxon signed-rank on runs paired by subject + seed, Mann-Whitney U otherwise); A12 = P(condition > reference).

### Original smells removed (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 10.500 [7.500, 14.500] |  |  |  |
| optuna-motpe | 12 | 10.000 [5.750, 13.250] | 1.000 | 0.427 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 8.500 [7.000, 11.000] | 1.000 | 0.431 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 10.000 [7.750, 14.750] | 1.000 | 0.493 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 10.000 [7.500, 17.500] | 1.000 | 0.476 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 7.500 [-5.000, 35.000] |  |  |  |
| optuna-motpe | 12 | 0.000 [-8.750, 23.750] | 1.000 | 0.465 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 0.000 [-30.000, 1.250] | 0.631 | 0.330 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 15.000 [-5.000, 35.000] | 1.000 | 0.517 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 17.500 [0.000, 35.000] | 1.000 | 0.559 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 5.000 [4.750, 6.250] |  |  |  |
| optuna-motpe | 12 | 4.500 [3.750, 5.000] | 1.000 | 0.365 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 4.000 [4.000, 5.250] | 1.000 | 0.382 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 4.500 [4.000, 6.000] | 1.000 | 0.427 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 4.000 [4.000, 7.250] | 1.000 | 0.472 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.035 [0.023, 0.053] |  |  |  |
| optuna-motpe | 12 | 0.036 [0.018, 0.043] | 0.611 | 0.403 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 0.019 [0.016, 0.025] | 0.002 | 0.167 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.035 [0.026, 0.046] | 0.677 | 0.451 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.034 [0.024, 0.065] | 0.611 | 0.500 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.543 [0.397, 0.614] |  |  |  |
| optuna-motpe | 12 | 0.579 [0.512, 0.732] | 0.934 | 0.625 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 0.562 [0.516, 0.615] | 1.000 | 0.535 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.579 [0.541, 0.630] | 1.000 | 0.604 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.557 [0.459, 0.655] | 1.000 | 0.549 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 1.000 [1.000, 1.000] |  |  |  |
| optuna-motpe | 11 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| all-smells | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| random-k | 11 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| greedy-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 99.044 [98.703, 99.113] |  |  |  |
| optuna-motpe | 11 | 99.103 [99.016, 99.244] | 0.524 | 0.652 | Wilcoxon signed-rank, 11 paired runs |
| all-smells | 12 | 98.246 [98.092, 98.408] | 0.170 | 0.160 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 11 | 98.483 [98.420, 99.080] | 0.939 | 0.439 | Wilcoxon signed-rank, 11 paired runs |
| greedy-k | 12 | 98.332 [98.159, 98.432] | 0.939 | 0.264 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -5.000 [-7.250, -3.750] |  |  |  |
| optuna-motpe | 11 | -4.000 [-5.500, -3.500] | 1.000 | 0.564 | Wilcoxon signed-rank, 11 paired runs |
| all-smells | 12 | -5.500 [-6.500, -3.750] | 1.000 | 0.507 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 11 | -3.000 [-8.000, 1.500] | 1.000 | 0.602 | Wilcoxon signed-rank, 11 paired runs |
| greedy-k | 12 | -5.000 [-6.250, -2.750] | 1.000 | 0.552 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -70.500 [-114, -65.000] |  |  |  |
| optuna-motpe | 11 | -82.000 [-92.500, -54.000] | 1.000 | 0.489 | Wilcoxon signed-rank, 11 paired runs |
| all-smells | 12 | -66.500 [-81.250, -58.250] | 1.000 | 0.580 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 11 | -109 [-141, -55.500] | 1.000 | 0.439 | Wilcoxon signed-rank, 11 paired runs |
| greedy-k | 12 | -67.500 [-118, -52.750] | 1.000 | 0.559 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 16.066 [12.589, 16.908] |  |  |  |
| optuna-motpe | 12 | 147 [87.533, 151] | 0.002 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 17.707 [15.716, 18.139] | 0.529 | 0.660 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 17.430 [13.376, 17.832] | 1.000 | 0.590 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 14.877 [12.549, 16.431] | 1.000 | 0.458 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/durationMin.svg)

### Convergence over rounds

![convergence](figures/convergence.svg)

## Risk calibration (pooled fix outcomes of this experiment)

17278 outcomes, 9800 broke the build/tests. Predicted risk: Spearman rho 0.015 (p 0.055), ROC AUC 0.508, Brier 0.351, ECE 0.316. Logistic model on the risk features: CV AUC 0.550. Details: calibration.json; to use a model run `npx tsx scripts/calibrate_risk.ts experiments_out`.

## Human readability rating

No filled rating forms yet (see review/README.md in each run folder).

## Provenance

Ollama 0.23.0, 0.40.10; models qwen2.5-coder:7b dae161e27b0e; git n/a; LLM seed = run seed, temperature 0.2.
