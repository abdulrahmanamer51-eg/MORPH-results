# Experiment "compress-replication-anthropic" — summary

Rebuilt 2026-12-22T19:09:17.542Z. 36 of 36 cells finished (0 failed, 0 not started). Run type full, 3 closed-loop round(s), 6 seeded run(s) per cell, reference condition "hq-ccmo".

Conditions: `hq-ccmo` = optimizer (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `greedy-k` = greedy (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `random-k` = random (HYBRID_QUANTUM_CIRCULAR_MEMETIC).

## Conditions compared (anthropic:claude-sonnet-5-5)

Median [Q1, Q3] over finished runs; p = Holm-adjusted vs "hq-ccmo" (Wilcoxon signed-rank on runs paired by subject + seed, Mann-Whitney U otherwise); A12 = P(condition > reference).

### Original smells removed (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 59.500 [56.500, 67.500] |  |  |  |
| greedy-k | 12 | 58.500 [52.250, 67.500] | 0.558 | 0.399 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 56.500 [48.750, 62.750] | 0.558 | 0.351 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 290 [258, 343] |  |  |  |
| greedy-k | 12 | 340 [306, 388] | 0.008 | 0.733 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 270 [243, 351] | 0.752 | 0.458 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 9.500 [9.000, 10.250] |  |  |  |
| greedy-k | 12 | 12.500 [12.000, 13.000] | 0.002 | 0.958 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 9.500 [8.000, 10.000] | 0.215 | 0.361 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.231 [0.210, 0.264] |  |  |  |
| greedy-k | 12 | 0.290 [0.229, 0.332] | 0.010 | 0.681 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.215 [0.164, 0.223] | 0.010 | 0.215 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.000 [0.000, 0.000] |  |  |  |
| greedy-k | 12 | 0.000 [0.000, 0.000] | 1.000 | 0.503 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.000 [0.000, 0.000] | 1.000 | 0.458 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 1.000 [1.000, 1.000] |  |  |  |
| greedy-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| random-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 82.982 [80.770, 84.509] |  |  |  |
| greedy-k | 12 | 81.734 [80.251, 83.313] | 0.185 | 0.382 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 83.062 [80.951, 84.431] | 0.910 | 0.486 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -34.000 [-35.250, -31.500] |  |  |  |
| greedy-k | 12 | -26.500 [-32.750, -22.750] | 0.023 | 0.757 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -30.500 [-32.500, -24.000] | 0.031 | 0.719 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -280 [-343, -249] |  |  |  |
| greedy-k | 12 | -248 [-295, -188] | 0.128 | 0.708 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -266 [-296, -202] | 0.301 | 0.639 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 10.052 [9.832, 10.495] |  |  |  |
| greedy-k | 12 | 10.628 [10.209, 11.230] | 0.259 | 0.722 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 10.290 [9.638, 10.768] | 0.519 | 0.542 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/durationMin.svg)

### Convergence over rounds

![convergence](figures/convergence.svg)

## Risk calibration (pooled fix outcomes of this experiment)

7447 outcomes, 12 broke the build/tests. Predicted risk: Spearman rho 0.002 (p 0.869), ROC AUC 0.513, Brier 0.063, ECE 0.237. Logistic model on the risk features: CV AUC 0.754. Details: calibration.json; to use a model run `npx tsx scripts/calibrate_risk.ts experiments_out`.

## Human readability rating

No filled rating forms yet (see review/README.md in each run folder).

## Provenance

Ollama 0.40.19; models qwen2.5-coder:7b dae161e27b0e, codellama:latest 8fdf8f752f6e, llama3:latest 365c0bd3c000, gemma4:26b 5571076f3d70, phi3:latest 4f2222927938, llama3:8b 365c0bd3c000, tinyllama:latest 2644915ede35, anthropic:claude-sonnet-5-5; git 68e9b00d313c+dirty; LLM seed = run seed, temperature .
