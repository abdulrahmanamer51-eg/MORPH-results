# Experiment "lang-thesis-openai" — summary

Rebuilt 2026-11-07T08:01:37.279Z. 60 of 60 cells finished (0 failed, 0 not started). Run type full, 3 closed-loop round(s), 6 seeded run(s) per cell, reference condition "hq-ccmo".

Conditions: `hq-ccmo` = optimizer (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `optuna-motpe` = optimizer (OPTUNA_MOTPE); `all-smells` = all; `random-k` = random (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `greedy-k` = greedy (HYBRID_QUANTUM_CIRCULAR_MEMETIC).

## Conditions compared (openai:gpt-5.5-2026-04-23)

Median [Q1, Q3] over finished runs; p = Holm-adjusted vs "hq-ccmo" (Wilcoxon signed-rank on runs paired by subject + seed, Mann-Whitney U otherwise); A12 = P(condition > reference).

### Original smells removed (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 53.500 [50.500, 56.000] |  |  |  |
| optuna-motpe | 12 | 50.500 [42.750, 51.250] | 0.016 | 0.208 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 45.500 [42.000, 47.000] | 0.006 | 0.069 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 51.000 [44.500, 55.250] | 0.482 | 0.385 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 46.000 [43.250, 49.000] | 0.015 | 0.128 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 223 [154, 279] |  |  |  |
| optuna-motpe | 12 | 175 [108, 259] | 0.133 | 0.378 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 158 [101, 196] | 0.100 | 0.281 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 243 [218, 263] | 0.568 | 0.566 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 135 [105, 199] | 0.053 | 0.278 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 10.000 [10.000, 11.000] |  |  |  |
| optuna-motpe | 12 | 11.000 [10.000, 11.000] | 0.875 | 0.545 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 12.000 [12.000, 12.000] | 0.012 | 0.941 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 10.000 [9.000, 10.000] | 0.461 | 0.351 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 12.000 [11.000, 12.250] | 0.047 | 0.851 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.173 [0.169, 0.182] |  |  |  |
| optuna-motpe | 12 | 0.163 [0.134, 0.169] | 0.019 | 0.236 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 0.105 [0.096, 0.106] | 0.002 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.164 [0.150, 0.188] | 0.301 | 0.403 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.154 [0.139, 0.167] | 0.015 | 0.153 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.069 [0.000, 0.121] |  |  |  |
| optuna-motpe | 12 | 0.078 [0.065, 0.152] | 0.814 | 0.632 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 0.063 [0.063, 0.130] | 0.939 | 0.625 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.068 [0.044, 0.126] | 0.939 | 0.528 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.099 [0.087, 0.112] | 0.814 | 0.639 | Wilcoxon signed-rank, 12 paired runs |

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
| hq-ccmo (reference) | 12 | 98.913 [98.861, 98.969] |  |  |  |
| optuna-motpe | 12 | 98.912 [98.804, 99.010] | 0.679 | 0.500 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 99.064 [99.023, 99.075] | 0.002 | 0.924 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 98.949 [98.877, 99.071] | 0.679 | 0.632 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 98.766 [98.665, 98.841] | 0.081 | 0.201 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -29.500 [-33.000, -27.750] |  |  |  |
| optuna-motpe | 12 | -25.000 [-29.250, -22.250] | 0.063 | 0.806 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | -24.000 [-25.000, -24.000] | 0.003 | 0.969 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -26.000 [-29.250, -22.750] | 0.104 | 0.733 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | -19.000 [-20.500, -15.500] | 0.002 | 0.997 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -529 [-625, -473] |  |  |  |
| optuna-motpe | 12 | -376 [-433, -357] | 0.014 | 0.889 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | -382 [-406, -365] | 0.002 | 0.965 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -499 [-546, -387] | 0.151 | 0.632 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | -326 [-368, -296] | 0.002 | 0.993 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 16.724 [15.747, 19.672] |  |  |  |
| optuna-motpe | 12 | 89.375 [88.787, 89.702] | 0.002 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 15.906 [15.458, 16.343] | 0.154 | 0.292 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 16.970 [15.028, 18.464] | 0.569 | 0.417 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 20.237 [18.941, 21.176] | 0.103 | 0.778 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/durationMin.svg)

### Convergence over rounds

![convergence](figures/convergence.svg)

## Risk calibration (pooled fix outcomes of this experiment)

17638 outcomes, 1607 broke the build/tests. Predicted risk: Spearman rho 0.051 (p 0.000), ROC AUC 0.547, Brier 0.114, ECE 0.159. Logistic model on the risk features: CV AUC 0.619. Details: calibration.json; to use a model run `npx tsx scripts/calibrate_risk.ts experiments_out`.

## Human readability rating

No filled rating forms yet (see review/README.md in each run folder).

## Provenance

Ollama 0.40.10; models qwen2.5-coder:7b dae161e27b0e, codellama:latest 8fdf8f752f6e, llama3:latest 365c0bd3c000, gemma4:26b 5571076f3d70, phi3:latest 4f2222927938, llama3:8b 365c0bd3c000, tinyllama:latest 2644915ede35, openai:gpt-5.5-2026-04-23; git n/a; LLM seed = run seed, temperature .
