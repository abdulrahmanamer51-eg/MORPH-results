# Experiment "lang-thesis-anthropic-active" — summary

Rebuilt 2026-12-22T12:50:51.170Z. 36 of 36 cells finished (0 failed, 0 not started). Run type full, 3 closed-loop round(s), 6 seeded run(s) per cell, reference condition "hq-ccmo".

Conditions: `hq-ccmo` = optimizer (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `random-k` = random (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `greedy-k` = greedy (HYBRID_QUANTUM_CIRCULAR_MEMETIC).

## Conditions compared (anthropic:claude-sonnet-5-5)

Median [Q1, Q3] over finished runs; p = Holm-adjusted vs "hq-ccmo" (Wilcoxon signed-rank on runs paired by subject + seed, Mann-Whitney U otherwise); A12 = P(condition > reference).

### Original smells removed (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 45.500 [40.000, 47.000] |  |  |  |
| random-k | 12 | 44.500 [43.000, 53.250] | 0.413 | 0.622 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 36.000 [35.000, 39.250] | 0.004 | 0.115 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 203 [183, 239] |  |  |  |
| random-k | 12 | 183 [170, 246] | 0.986 | 0.434 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 103 [65.000, 136] | 0.023 | 0.083 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 11.500 [10.750, 12.000] |  |  |  |
| random-k | 12 | 10.000 [9.750, 11.000] | 0.031 | 0.250 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 13.000 [13.000, 14.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.159 [0.139, 0.174] |  |  |  |
| random-k | 12 | 0.159 [0.144, 0.161] | 0.733 | 0.444 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.125 [0.121, 0.131] | 0.001 | 0.125 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.000 [0.000, 0.000] |  |  |  |
| random-k | 12 | 0.000 [0.000, 0.062] | 0.438 | 0.604 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 0.000 [0.000, 0.000] | 0.500 | 0.417 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 1.000 [1.000, 1.000] |  |  |  |
| random-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| greedy-k | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 98.972 [98.923, 99.048] |  |  |  |
| random-k | 12 | 98.971 [98.877, 99.025] | 0.939 | 0.479 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 98.932 [98.886, 98.985] | 0.939 | 0.410 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -25.500 [-27.000, -22.000] |  |  |  |
| random-k | 12 | -24.500 [-29.250, -22.750] | 0.510 | 0.469 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | -21.500 [-23.000, -20.000] | 0.023 | 0.792 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -469 [-498, -386] |  |  |  |
| random-k | 12 | -457 [-530, -395] | 0.677 | 0.458 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | -393 [-420, -335] | 0.088 | 0.694 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 19.070 [18.589, 19.690] |  |  |  |
| random-k | 12 | 20.100 [19.113, 20.231] | 0.154 | 0.715 | Wilcoxon signed-rank, 12 paired runs |
| greedy-k | 12 | 19.784 [19.537, 20.011] | 0.154 | 0.715 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/durationMin.svg)

### Convergence over rounds

![convergence](figures/convergence.svg)

## Risk calibration (pooled fix outcomes of this experiment)

8741 outcomes, 93 broke the build/tests. Predicted risk: Spearman rho 0.005 (p 0.611), ROC AUC 0.515, Brier 0.095, ECE 0.279. Logistic model on the risk features: CV AUC 0.748. Details: calibration.json; to use a model run `npx tsx scripts/calibrate_risk.ts experiments_out`.

## Human readability rating

No filled rating forms yet (see review/README.md in each run folder).

## Provenance

Ollama 0.40.19; models qwen2.5-coder:7b dae161e27b0e, codellama:latest 8fdf8f752f6e, llama3:latest 365c0bd3c000, gemma4:26b 5571076f3d70, phi3:latest 4f2222927938, llama3:8b 365c0bd3c000, tinyllama:latest 2644915ede35, anthropic:claude-sonnet-5-5; git 68e9b00d313c+dirty; LLM seed = run seed, temperature .
