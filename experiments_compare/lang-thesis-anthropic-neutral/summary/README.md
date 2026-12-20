# Experiment "lang-thesis-anthropic-neutral" — summary

Rebuilt 2026-12-20T16:46:45.242Z. 36 of 36 cells finished (0 failed, 0 not started). Run type full, 3 closed-loop round(s), 6 seeded run(s) per cell, reference condition "hq-ccmo".

Conditions: `hq-ccmo` = optimizer (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `hybrid-ga-matched` = matched (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `random-k` = random (HYBRID_QUANTUM_CIRCULAR_MEMETIC).

## Conditions compared (anthropic:claude-sonnet-5-5)

Median [Q1, Q3] over finished runs; p = Holm-adjusted vs "hq-ccmo" (Wilcoxon signed-rank on runs paired by subject + seed, Mann-Whitney U otherwise); A12 = P(condition > reference).

### Original smells removed (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 47.000 [40.750, 48.250] |  |  |  |
| hybrid-ga-matched | 12 | 38.500 [36.500, 43.250] | 0.003 | 0.170 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 42.000 [37.750, 47.000] | 0.436 | 0.347 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 250 [180, 268] |  |  |  |
| hybrid-ga-matched | 12 | 128 [95.000, 169] | 0.002 | 0.090 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 158 [145, 235] | 0.013 | 0.226 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 10.000 [10.000, 10.250] |  |  |  |
| hybrid-ga-matched | 12 | 13.000 [12.000, 13.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 10.000 [9.750, 11.000] | 0.781 | 0.549 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.142 [0.140, 0.154] |  |  |  |
| hybrid-ga-matched | 12 | 0.120 [0.116, 0.138] | 0.002 | 0.132 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.145 [0.117, 0.157] | 0.339 | 0.431 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.072 [0.000, 0.084] |  |  |  |
| hybrid-ga-matched | 12 | 0.075 [0.064, 0.086] | 0.551 | 0.528 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 0.039 [0.000, 0.066] | 0.551 | 0.361 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 1.000 [1.000, 1.000] |  |  |  |
| hybrid-ga-matched | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| random-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 99.014 [98.964, 99.047] |  |  |  |
| hybrid-ga-matched | 12 | 99.011 [98.846, 99.029] | 0.220 | 0.375 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 98.977 [98.870, 99.046] | 0.220 | 0.417 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -25.500 [-27.500, -23.750] |  |  |  |
| hybrid-ga-matched | 12 | -22.000 [-25.000, -20.750] | 0.020 | 0.740 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -23.000 [-28.000, -20.500] | 0.604 | 0.604 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -434 [-490, -386] |  |  |  |
| hybrid-ga-matched | 12 | -370 [-393, -364] | 0.220 | 0.736 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | -421 [-546, -295] | 0.791 | 0.528 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 19.739 [18.852, 20.191] |  |  |  |
| hybrid-ga-matched | 12 | 19.455 [19.039, 20.377] | 1.000 | 0.535 | Wilcoxon signed-rank, 12 paired runs |
| random-k | 12 | 19.625 [19.353, 20.586] | 1.000 | 0.521 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/durationMin.svg)

### Convergence over rounds

![convergence](figures/convergence.svg)

## Risk calibration (pooled fix outcomes of this experiment)

9260 outcomes, 544 broke the build/tests. Predicted risk: Spearman rho 0.037 (p 0.000), ROC AUC 0.541, Brier 0.095, ECE 0.184. Logistic model on the risk features: CV AUC 0.647. Details: calibration.json; to use a model run `npx tsx scripts/calibrate_risk.ts experiments_out`.

## Human readability rating

No filled rating forms yet (see review/README.md in each run folder).

## Provenance

Ollama 0.40.19; models qwen2.5-coder:7b dae161e27b0e, codellama:latest 8fdf8f752f6e, llama3:latest 365c0bd3c000, gemma4:26b 5571076f3d70, phi3:latest 4f2222927938, llama3:8b 365c0bd3c000, tinyllama:latest 2644915ede35, anthropic:claude-sonnet-5-5; git 68e9b00d313c+dirty; LLM seed = run seed, temperature .
