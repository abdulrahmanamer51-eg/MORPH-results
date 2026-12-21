# Experiment "codec-replication-anthropic" — summary

Rebuilt 2026-12-21T04:39:37.910Z. 60 of 60 cells finished (0 failed, 0 not started). Run type full, 3 closed-loop round(s), 6 seeded run(s) per cell, reference condition "hq-ccmo".

Conditions: `hq-ccmo` = optimizer (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `hybrid-ga-matched` = matched (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `random-k` = random (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `greedy-k` = greedy (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `all-smells` = all.

## Conditions compared (anthropic:claude-sonnet-5-5)

Median [Q1, Q3] over finished runs; p = Holm-adjusted vs "hq-ccmo" (Wilcoxon signed-rank on runs paired by subject + seed, Mann-Whitney U otherwise); A12 = P(condition > reference).

### Original smells removed (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 42.000 [39.000, 55.000] |  |  |  |
| hybrid-ga-matched | 12 | 115 [103, 123] | 0.002 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 44.500 [38.500, 48.250] | 1.000 | 0.528 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 118 [106, 128] | 0.002 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 55.000 [41.750, 58.500] | 0.123 | 0.646 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 72.500 [27.500, 106] |  |  |  |
| hybrid-ga-matched | 12 | 135 [120, 151] | 0.002 | 0.865 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 158 [92.500, 169] | 0.030 | 0.767 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 198 [151, 259] | 0.002 | 0.944 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 165 [130, 198] | 0.010 | 0.865 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 8.500 [7.750, 9.250] |  |  |  |
| hybrid-ga-matched | 12 | 12.000 [11.750, 13.000] | 0.002 | 0.969 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 8.000 [7.750, 9.000] | 0.430 | 0.424 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 13.000 [12.000, 14.000] | 0.003 | 0.976 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 10.000 [9.000, 10.250] | 0.180 | 0.712 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.349 [0.311, 0.435] |  |  |  |
| hybrid-ga-matched | 12 | 0.704 [0.643, 0.717] | 0.002 | 0.986 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.328 [0.318, 0.362] | 0.677 | 0.451 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.640 [0.634, 0.659] | 0.002 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 0.245 [0.227, 0.270] | 0.007 | 0.132 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.000 [0.000, 0.015] |  |  |  |
| hybrid-ga-matched | 12 | 0.000 [0.000, 0.000] | 0.750 | 0.375 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.000 [0.000, 0.028] | 0.844 | 0.510 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.000 [0.000, 0.000] | 0.750 | 0.375 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 0.102 [0.090, 0.108] | 0.406 | 0.819 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 1.000 [1.000, 1.000] |  |  |  |
| hybrid-ga-matched | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| random-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| greedy-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| all-smells | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 95.167 [94.015, 96.391] |  |  |  |
| hybrid-ga-matched | 12 | 97.952 [96.571, 98.849] | 0.020 | 0.868 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 94.502 [94.236, 95.709] | 0.970 | 0.444 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 96.407 [95.840, 96.870] | 0.127 | 0.750 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 94.457 [94.121, 94.749] | 0.353 | 0.347 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -26.000 [-34.250, -19.000] |  |  |  |
| hybrid-ga-matched | 12 | -91.500 [-105, -83.500] | 0.002 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -23.000 [-27.250, -19.750] | 0.909 | 0.517 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | -91.000 [-99.500, -84.000] | 0.002 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | -33.000 [-36.500, -21.500] | 0.168 | 0.368 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -385 [-452, -354] |  |  |  |
| hybrid-ga-matched | 12 | -602 [-626, -509] | 0.006 | 0.063 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -375 [-387, -327] | 0.392 | 0.628 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | -592 [-644, -525] | 0.002 | 0.042 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | -464 [-521, -373] | 0.392 | 0.368 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 11.508 [9.769, 11.732] |  |  |  |
| hybrid-ga-matched | 12 | 11.149 [10.927, 12.105] | 0.603 | 0.542 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 10.688 [10.264, 11.558] | 0.970 | 0.465 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 11.789 [11.089, 11.957] | 0.388 | 0.632 | Wilcoxon signed-rank, 12 paired runs |
| all-smells | 12 | 12.911 [12.000, 13.042] | 0.010 | 0.854 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/durationMin.svg)

### Convergence over rounds

![convergence](figures/convergence.svg)

## Risk calibration (pooled fix outcomes of this experiment)

8997 outcomes, 290 broke the build/tests. Predicted risk: Spearman rho 0.176 (p 0.000), ROC AUC 0.745, Brier 0.072, ECE 0.199. Logistic model on the risk features: CV AUC 0.854. Details: calibration.json; to use a model run `npx tsx scripts/calibrate_risk.ts experiments_out`.

## Human readability rating

No filled rating forms yet (see review/README.md in each run folder).

## Provenance

Ollama 0.40.19, ; models qwen2.5-coder:7b dae161e27b0e, codellama:latest 8fdf8f752f6e, llama3:latest 365c0bd3c000, gemma4:26b 5571076f3d70, phi3:latest 4f2222927938, llama3:8b 365c0bd3c000, tinyllama:latest 2644915ede35, anthropic:claude-sonnet-5-5; git 68e9b00d313c+dirty; LLM seed = run seed, temperature .
