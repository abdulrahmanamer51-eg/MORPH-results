# Experiment "lang-thesis-prompt-ablation" — summary

Rebuilt 2026-11-01T21:21:57.502Z. 36 of 36 cells finished (0 failed, 0 not started). Run type full, 3 closed-loop round(s), 6 seeded run(s) per cell, reference condition "hq-ccmo".

Conditions: `hq-ccmo` = optimizer (HYBRID_QUANTUM_CIRCULAR_MEMETIC); `hq-ccmo-no-graphrag` = optimizer (HYBRID_QUANTUM_CIRCULAR_MEMETIC), no Graph RAG context in the LLM prompts; `hq-ccmo-java6` = optimizer (HYBRID_QUANTUM_CIRCULAR_MEMETIC), target level "Java 6" stated to the LLM.

## Conditions compared (qwen2.5-coder:7b)

Median [Q1, Q3] over finished runs; p = Holm-adjusted vs "hq-ccmo" (Wilcoxon signed-rank on runs paired by subject + seed, Mann-Whitney U otherwise); A12 = P(condition > reference).

### Original smells removed (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 14.500 [12.000, 16.000] |  |  |  |
| hq-ccmo-no-graphrag | 12 | 10.500 [5.000, 12.250] | 0.209 | 0.274 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo-java6 | 12 | 16.500 [12.750, 18.000] | 0.245 | 0.625 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 25.000 [-23.750, 55.000] |  |  |  |
| hq-ccmo-no-graphrag | 12 | 0.000 [-22.500, 55.000] | 0.831 | 0.462 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo-java6 | 12 | 32.500 [3.750, 56.250] | 0.726 | 0.573 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 6.000 [5.750, 7.000] |  |  |  |
| hq-ccmo-no-graphrag | 12 | 5.000 [3.750, 6.250] | 0.211 | 0.309 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo-java6 | 12 | 7.000 [5.750, 7.000] | 0.738 | 0.563 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.050 [0.047, 0.056] |  |  |  |
| hq-ccmo-no-graphrag | 12 | 0.035 [0.018, 0.043] | 0.068 | 0.215 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo-java6 | 12 | 0.053 [0.048, 0.060] | 0.301 | 0.590 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 0.496 [0.454, 0.539] |  |  |  |
| hq-ccmo-no-graphrag | 12 | 0.614 [0.537, 0.733] | 0.014 | 0.764 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo-java6 | 12 | 0.505 [0.342, 0.543] | 0.233 | 0.410 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 1.000 [1.000, 1.000] |  |  |  |
| hq-ccmo-no-graphrag | 11 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| hq-ccmo-java6 | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 98.444 [98.363, 98.664] |  |  |  |
| hq-ccmo-no-graphrag | 11 | 98.378 [98.302, 98.456] | 0.557 | 0.326 | Wilcoxon signed-rank, 11 paired runs |
| hq-ccmo-java6 | 12 | 98.493 [98.393, 99.101] | 0.569 | 0.590 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -2.000 [-7.000, -0.750] |  |  |  |
| hq-ccmo-no-graphrag | 11 | -3.000 [-3.500, -2.000] | 0.703 | 0.511 | Wilcoxon signed-rank, 11 paired runs |
| hq-ccmo-java6 | 12 | -2.000 [-5.000, 2.500] | 0.703 | 0.601 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | -79.500 [-117, -13.750] |  |  |  |
| hq-ccmo-no-graphrag | 11 | -43.000 [-74.000, -17.500] | 0.287 | 0.648 | Wilcoxon signed-rank, 11 paired runs |
| hq-ccmo-java6 | 12 | -123 [-150, -68.250] | 0.042 | 0.340 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Condition | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| hq-ccmo (reference) | 12 | 11.375 [10.623, 12.509] |  |  |  |
| hq-ccmo-no-graphrag | 12 | 10.875 [9.446, 11.598] | 0.569 | 0.389 | Wilcoxon signed-rank, 12 paired runs |
| hq-ccmo-java6 | 12 | 12.086 [11.614, 12.560] | 0.353 | 0.632 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/durationMin.svg)

### Convergence over rounds

![convergence](figures/convergence.svg)

## Risk calibration (pooled fix outcomes of this experiment)

8589 outcomes, 4504 broke the build/tests. Predicted risk: Spearman rho -0.014 (p 0.199), ROC AUC 0.492, Brier 0.329, ECE 0.269. Logistic model on the risk features: CV AUC 0.510. Details: calibration.json; to use a model run `npx tsx scripts/calibrate_risk.ts experiments_out`.

## Human readability rating

No filled rating forms yet (see review/README.md in each run folder).

## Provenance

Ollama 0.40.10; models qwen2.5-coder:7b dae161e27b0e; git n/a; LLM seed = run seed, temperature 0.2.
