# Cross-model comparison

Built 2026-11-07T08:05:29.960Z from the ledgers of: `experiments_out/lang-thesis-gpu` (60/60 cells), `experiments_compare/lang-thesis-gemma4` (60/60 cells), `experiments_compare/lang-thesis-anthropic` (60/60 cells), `experiments_compare/lang-thesis-openai` (60/60 cells). Inputs are read only.

Reference model: **qwen2.5-coder:7b**. Every experiment ran the same 2 Defects4J bugs × seeds × conditions from the same start state (identical SonarQube issues and optimizer input per seed), so the LLM is the only planned difference. Statistics: Wilcoxon signed-rank on runs paired by bug + seed (Mann-Whitney U when fewer than 5 pairs), Holm-adjusted over the models, A12 = P(model > reference).

## Sampling and versions (differences to report as threats to validity)

| Model | Cells | Ollama version | Temperature | Seed |
| :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b | 60 | 0.23.0, 0.40.10 | 0.2 | run seed |
| gemma4:26b | 60 | 0.40.10 | 0.2 | run seed |
| anthropic:claude-sonnet-5-5 | 60 | 0.40.10 | n/a | n/a |
| openai:gpt-5.5-2026-04-23 | 60 | 0.40.10 | n/a | run seed |

Cloud models whose API rejects `temperature` (e.g. claude-sonnet-5-5, gpt-5.5) ran with the provider's default sampling; Anthropic has no seed parameter.

## Condition `hq-ccmo`

### Original smells removed (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 10.500 [7.500, 14.500] |  |  |  |
| gemma4:26b | 12 | 27.500 [24.000, 30.250] | 0.001 | 0.986 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 45.500 [42.500, 47.500] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 53.500 [50.500, 56.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/hq-ccmo_smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 7.500 [-5.000, 35.000] |  |  |  |
| gemma4:26b | 12 | -5.000 [-41.250, 33.750] | 0.693 | 0.424 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 183 [140, 215] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 223 [154, 279] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/hq-ccmo_debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 5.000 [4.750, 6.250] |  |  |  |
| gemma4:26b | 12 | 8.000 [8.000, 9.000] | 0.003 | 0.924 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 10.500 [10.000, 11.000] | 0.001 | 0.997 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 10.000 [10.000, 11.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/hq-ccmo_filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.035 [0.023, 0.053] |  |  |  |
| gemma4:26b | 12 | 0.099 [0.087, 0.119] | 0.001 | 0.972 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 0.163 [0.143, 0.174] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 0.173 [0.169, 0.182] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/hq-ccmo_removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.543 [0.397, 0.614] |  |  |  |
| gemma4:26b | 12 | 0.170 [0.088, 0.224] | 0.001 | 0.028 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 0.000 [0.000, 0.016] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 0.069 [0.000, 0.121] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/hq-ccmo_breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 1.000 [1.000, 1.000] |  |  |  |
| gemma4:26b | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| anthropic:claude-sonnet-5-5 | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| openai:gpt-5.5-2026-04-23 | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/hq-ccmo_verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 99.044 [98.703, 99.113] |  |  |  |
| gemma4:26b | 12 | 99.001 [98.923, 99.077] | 1.000 | 0.458 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 99.010 [98.931, 99.042] | 1.000 | 0.424 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 98.913 [98.861, 98.969] | 1.000 | 0.354 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/hq-ccmo_changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | -5.000 [-7.250, -3.750] |  |  |  |
| gemma4:26b | 12 | -8.000 [-15.000, -3.750] | 0.167 | 0.326 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | -27.000 [-28.000, -26.500] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | -29.500 [-33.000, -27.750] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/hq-ccmo_sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | -70.500 [-114, -65.000] |  |  |  |
| gemma4:26b | 12 | -244 [-291, -199] | 0.001 | 0.042 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | -460 [-506, -414] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | -529 [-625, -473] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/hq-ccmo_sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 16.066 [12.589, 16.908] |  |  |  |
| gemma4:26b | 12 | 15.036 [14.059, 15.821] | 0.677 | 0.493 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 12.441 [12.091, 12.880] | 0.185 | 0.264 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 16.724 [15.747, 19.672] | 0.081 | 0.688 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/hq-ccmo_durationMin.svg)

## Condition `optuna-motpe`

### Original smells removed (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 10.000 [5.750, 13.250] |  |  |  |
| gemma4:26b | 12 | 23.500 [22.750, 28.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 38.000 [35.000, 40.500] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 50.500 [42.750, 51.250] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/optuna-motpe_smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.000 [-8.750, 23.750] |  |  |  |
| gemma4:26b | 12 | -2.500 [-15.000, 22.500] | 0.592 | 0.448 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 150 [124, 196] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 175 [108, 259] | 0.001 | 0.972 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/optuna-motpe_debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 4.500 [3.750, 5.000] |  |  |  |
| gemma4:26b | 12 | 9.000 [9.000, 10.000] | 0.001 | 0.979 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 11.000 [10.000, 11.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 11.000 [10.000, 11.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/optuna-motpe_filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.036 [0.018, 0.043] |  |  |  |
| gemma4:26b | 12 | 0.086 [0.081, 0.088] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 0.122 [0.116, 0.130] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 0.163 [0.134, 0.169] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/optuna-motpe_removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.579 [0.512, 0.732] |  |  |  |
| gemma4:26b | 12 | 0.137 [0.106, 0.167] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 0.063 [0.039, 0.074] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 0.078 [0.065, 0.152] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/optuna-motpe_breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 11 | 1.000 [1.000, 1.000] |  |  |  |
| gemma4:26b | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| anthropic:claude-sonnet-5-5 | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| openai:gpt-5.5-2026-04-23 | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/optuna-motpe_verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 11 | 99.103 [99.016, 99.244] |  |  |  |
| gemma4:26b | 12 | 98.974 [98.915, 99.087] | 0.083 | 0.318 | Wilcoxon signed-rank, 11 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 98.935 [98.848, 98.977] | 0.021 | 0.174 | Wilcoxon signed-rank, 11 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 98.912 [98.804, 99.010] | 0.021 | 0.197 | Wilcoxon signed-rank, 11 paired runs |

![Coverage of changed lines (%)](figures/optuna-motpe_changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 11 | -4.000 [-5.500, -3.500] |  |  |  |
| gemma4:26b | 12 | -9.000 [-12.250, -7.000] | 0.021 | 0.174 | Wilcoxon signed-rank, 11 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | -20.500 [-22.250, -18.000] | 0.003 | 0.000 | Wilcoxon signed-rank, 11 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | -25.000 [-29.250, -22.250] | 0.003 | 0.000 | Wilcoxon signed-rank, 11 paired runs |

![SonarQube code_smells after − before](figures/optuna-motpe_sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 11 | -82.000 [-92.500, -54.000] |  |  |  |
| gemma4:26b | 12 | -170 [-198, -137] | 0.003 | 0.045 | Wilcoxon signed-rank, 11 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | -322 [-389, -269] | 0.003 | 0.000 | Wilcoxon signed-rank, 11 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | -376 [-433, -357] | 0.003 | 0.000 | Wilcoxon signed-rank, 11 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/optuna-motpe_sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 147 [87.533, 151] |  |  |  |
| gemma4:26b | 12 | 87.529 [86.754, 88.994] | 0.037 | 0.271 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 84.356 [84.007, 86.617] | 0.037 | 0.215 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 89.375 [88.787, 89.702] | 0.037 | 0.319 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/optuna-motpe_durationMin.svg)

## Condition `all-smells`

### Original smells removed (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 8.500 [7.000, 11.000] |  |  |  |
| gemma4:26b | 12 | 19.500 [18.000, 22.000] | 0.008 | 0.913 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 35.500 [32.000, 36.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 45.500 [42.000, 47.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/all-smells_smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.000 [-30.000, 1.250] |  |  |  |
| gemma4:26b | 12 | -47.500 [-65.000, -17.500] | 0.026 | 0.229 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 113 [90.000, 140] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 158 [101, 196] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/all-smells_debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 4.000 [4.000, 5.250] |  |  |  |
| gemma4:26b | 12 | 10.000 [9.000, 10.000] | 0.005 | 0.931 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 11.000 [10.000, 11.250] | 0.001 | 0.997 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 12.000 [12.000, 12.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/all-smells_filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.019 [0.016, 0.025] |  |  |  |
| gemma4:26b | 12 | 0.043 [0.041, 0.050] | 0.002 | 0.931 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 0.080 [0.075, 0.082] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 0.105 [0.096, 0.106] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/all-smells_removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.562 [0.516, 0.615] |  |  |  |
| gemma4:26b | 12 | 0.235 [0.230, 0.257] | 0.001 | 0.021 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 0.062 [0.062, 0.062] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 0.063 [0.063, 0.130] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/all-smells_breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 1.000 [1.000, 1.000] |  |  |  |
| gemma4:26b | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| anthropic:claude-sonnet-5-5 | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| openai:gpt-5.5-2026-04-23 | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/all-smells_verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 98.246 [98.092, 98.408] |  |  |  |
| gemma4:26b | 12 | 99.098 [99.024, 99.184] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 99.036 [99.007, 99.054] | 0.002 | 0.938 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 99.064 [99.023, 99.075] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/all-smells_changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | -5.500 [-6.500, -3.750] |  |  |  |
| gemma4:26b | 12 | -12.000 [-12.000, -9.500] | 0.010 | 0.118 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | -18.000 [-20.000, -15.000] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | -24.000 [-25.000, -24.000] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/all-smells_sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | -66.500 [-81.250, -58.250] |  |  |  |
| gemma4:26b | 12 | -175 [-201, -167] | 0.001 | 0.056 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | -277 [-336, -244] | 0.001 | 0.003 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | -382 [-406, -365] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/all-smells_sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 17.707 [15.716, 18.139] |  |  |  |
| gemma4:26b | 12 | 16.890 [16.513, 17.351] | 0.850 | 0.389 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 13.035 [12.597, 13.422] | 0.063 | 0.167 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 15.906 [15.458, 16.343] | 0.761 | 0.319 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/all-smells_durationMin.svg)

## Condition `random-k`

### Original smells removed (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 10.000 [7.750, 14.750] |  |  |  |
| gemma4:26b | 12 | 28.500 [26.250, 30.500] | 0.001 | 0.969 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 43.000 [41.500, 46.250] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 51.000 [44.500, 55.250] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/random-k_smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 15.000 [-5.000, 35.000] |  |  |  |
| gemma4:26b | 12 | -10.000 [-23.750, 26.250] | 0.348 | 0.378 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 190 [179, 218] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 243 [218, 263] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/random-k_debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 4.500 [4.000, 6.000] |  |  |  |
| gemma4:26b | 12 | 9.000 [7.750, 9.000] | 0.002 | 0.962 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 10.000 [9.000, 11.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 10.000 [9.000, 10.000] | 0.001 | 0.997 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/random-k_filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.035 [0.026, 0.046] |  |  |  |
| gemma4:26b | 12 | 0.103 [0.094, 0.109] | 0.001 | 0.993 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 0.142 [0.133, 0.150] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 0.164 [0.150, 0.188] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/random-k_removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.579 [0.541, 0.630] |  |  |  |
| gemma4:26b | 12 | 0.139 [0.065, 0.186] | 0.001 | 0.007 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 0.063 [0.036, 0.108] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 0.068 [0.044, 0.126] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/random-k_breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 11 | 1.000 [1.000, 1.000] |  |  |  |
| gemma4:26b | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| anthropic:claude-sonnet-5-5 | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| openai:gpt-5.5-2026-04-23 | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/random-k_verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 11 | 98.483 [98.420, 99.080] |  |  |  |
| gemma4:26b | 12 | 99.069 [99.013, 99.113] | 0.202 | 0.720 | Wilcoxon signed-rank, 11 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 98.983 [98.943, 99.031] | 0.350 | 0.667 | Wilcoxon signed-rank, 11 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 98.949 [98.877, 99.071] | 0.350 | 0.667 | Wilcoxon signed-rank, 11 paired runs |

![Coverage of changed lines (%)](figures/random-k_changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 11 | -3.000 [-8.000, 1.500] |  |  |  |
| gemma4:26b | 12 | -10.500 [-12.250, -7.500] | 0.057 | 0.227 | Wilcoxon signed-rank, 11 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | -24.000 [-28.250, -21.750] | 0.003 | 0.000 | Wilcoxon signed-rank, 11 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | -26.000 [-29.250, -22.750] | 0.003 | 0.000 | Wilcoxon signed-rank, 11 paired runs |

![SonarQube code_smells after − before](figures/random-k_sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 11 | -109 [-141, -55.500] |  |  |  |
| gemma4:26b | 12 | -258 [-302, -184] | 0.003 | 0.076 | Wilcoxon signed-rank, 11 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | -423 [-513, -349] | 0.003 | 0.000 | Wilcoxon signed-rank, 11 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | -499 [-546, -387] | 0.003 | 0.000 | Wilcoxon signed-rank, 11 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/random-k_sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 17.430 [13.376, 17.832] |  |  |  |
| gemma4:26b | 12 | 15.252 [14.241, 16.007] | 1.000 | 0.431 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 11.852 [11.307, 12.551] | 0.231 | 0.181 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 16.970 [15.028, 18.464] | 0.407 | 0.604 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/random-k_durationMin.svg)

## Condition `greedy-k`

### Original smells removed (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 10.000 [7.500, 17.500] |  |  |  |
| gemma4:26b | 12 | 26.500 [23.250, 30.000] | 0.004 | 0.938 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 32.500 [31.750, 35.750] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 46.000 [43.250, 49.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Original smells removed](figures/greedy-k_smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 17.500 [0.000, 35.000] |  |  |  |
| gemma4:26b | 12 | -12.500 [-41.250, -7.500] | 0.022 | 0.163 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 120 [67.500, 148] | 0.007 | 0.903 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 135 [105, 199] | 0.001 | 0.965 | Wilcoxon signed-rank, 12 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/greedy-k_debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 4.000 [4.000, 7.250] |  |  |  |
| gemma4:26b | 12 | 11.000 [10.000, 12.000] | 0.002 | 0.958 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 12.500 [12.000, 13.000] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 12.000 [11.000, 12.250] | 0.001 | 1.000 | Wilcoxon signed-rank, 12 paired runs |

![Files changed (kept)](figures/greedy-k_filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.034 [0.024, 0.065] |  |  |  |
| gemma4:26b | 12 | 0.091 [0.073, 0.098] | 0.092 | 0.813 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 0.106 [0.101, 0.122] | 0.003 | 0.868 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 0.154 [0.139, 0.167] | 0.003 | 0.965 | Wilcoxon signed-rank, 12 paired runs |

![Removal rate of attempted fixes](figures/greedy-k_removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 0.557 [0.459, 0.655] |  |  |  |
| gemma4:26b | 12 | 0.155 [0.114, 0.212] | 0.001 | 0.007 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 0.071 [0.069, 0.073] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 0.099 [0.087, 0.112] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |

![Break rate of attempted fixes](figures/greedy-k_breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 1.000 [1.000, 1.000] |  |  |  |
| gemma4:26b | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| anthropic:claude-sonnet-5-5 | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| openai:gpt-5.5-2026-04-23 | 12 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/greedy-k_verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 98.332 [98.159, 98.432] |  |  |  |
| gemma4:26b | 12 | 99.045 [99.006, 99.172] | 0.063 | 0.903 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 98.896 [98.835, 98.971] | 0.068 | 0.847 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 98.766 [98.665, 98.841] | 0.077 | 0.833 | Wilcoxon signed-rank, 12 paired runs |

![Coverage of changed lines (%)](figures/greedy-k_changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | -5.000 [-6.250, -2.750] |  |  |  |
| gemma4:26b | 12 | -13.000 [-14.250, -10.750] | 0.001 | 0.038 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | -16.500 [-17.000, -15.000] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | -19.000 [-20.500, -15.500] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube code_smells after − before](figures/greedy-k_sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | -67.500 [-118, -52.750] |  |  |  |
| gemma4:26b | 12 | -215 [-244, -194] | 0.001 | 0.028 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | -296 [-330, -280] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | -326 [-368, -296] | 0.001 | 0.000 | Wilcoxon signed-rank, 12 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/greedy-k_sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 12 | 14.877 [12.549, 16.431] |  |  |  |
| gemma4:26b | 12 | 15.280 [15.112, 15.706] | 0.939 | 0.507 | Wilcoxon signed-rank, 12 paired runs |
| anthropic:claude-sonnet-5-5 | 12 | 13.703 [13.152, 14.081] | 0.939 | 0.479 | Wilcoxon signed-rank, 12 paired runs |
| openai:gpt-5.5-2026-04-23 | 12 | 20.237 [18.941, 21.176] | 0.103 | 0.917 | Wilcoxon signed-rank, 12 paired runs |

![Wall-clock minutes](figures/greedy-k_durationMin.svg)

## All conditions pooled (paired by bug + seed + condition)

### Original smells removed (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 60 | 10.000 [7.000, 14.000] |  |  |  |
| gemma4:26b | 60 | 25.000 [22.000, 29.000] | 0.000 | 0.952 | Wilcoxon signed-rank, 60 paired runs |
| anthropic:claude-sonnet-5-5 | 60 | 38.000 [34.000, 43.250] | 0.000 | 1.000 | Wilcoxon signed-rank, 60 paired runs |
| openai:gpt-5.5-2026-04-23 | 60 | 47.500 [43.000, 52.250] | 0.000 | 1.000 | Wilcoxon signed-rank, 60 paired runs |

![Original smells removed](figures/pooled_smellsRemoved.svg)

### Heuristic remediation minutes removed (AST analyzer) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 60 | 0.000 [-7.500, 31.250] |  |  |  |
| gemma4:26b | 60 | -15.000 [-40.000, 15.000] | 0.006 | 0.341 | Wilcoxon signed-rank, 60 paired runs |
| anthropic:claude-sonnet-5-5 | 60 | 155 [109, 195] | 0.000 | 0.985 | Wilcoxon signed-rank, 60 paired runs |
| openai:gpt-5.5-2026-04-23 | 60 | 193 [123, 255] | 0.000 | 0.985 | Wilcoxon signed-rank, 60 paired runs |

![Heuristic remediation minutes removed (AST analyzer)](figures/pooled_debtRemovedMin.svg)

### Files changed (kept) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 60 | 5.000 [4.000, 6.000] |  |  |  |
| gemma4:26b | 60 | 9.000 [8.000, 10.000] | 0.000 | 0.940 | Wilcoxon signed-rank, 60 paired runs |
| anthropic:claude-sonnet-5-5 | 60 | 11.000 [10.000, 11.250] | 0.000 | 0.995 | Wilcoxon signed-rank, 60 paired runs |
| openai:gpt-5.5-2026-04-23 | 60 | 11.000 [10.000, 12.000] | 0.000 | 0.996 | Wilcoxon signed-rank, 60 paired runs |

![Files changed (kept)](figures/pooled_filesChanged.svg)

### Removal rate of attempted fixes (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 60 | 0.032 [0.020, 0.045] |  |  |  |
| gemma4:26b | 60 | 0.087 [0.065, 0.103] | 0.000 | 0.903 | Wilcoxon signed-rank, 60 paired runs |
| anthropic:claude-sonnet-5-5 | 60 | 0.125 [0.100, 0.142] | 0.000 | 0.978 | Wilcoxon signed-rank, 60 paired runs |
| openai:gpt-5.5-2026-04-23 | 60 | 0.160 [0.129, 0.173] | 0.000 | 0.990 | Wilcoxon signed-rank, 60 paired runs |

![Removal rate of attempted fixes](figures/pooled_removalRate.svg)

### Break rate of attempted fixes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 60 | 0.560 [0.492, 0.640] |  |  |  |
| gemma4:26b | 60 | 0.169 [0.113, 0.230] | 0.000 | 0.011 | Wilcoxon signed-rank, 60 paired runs |
| anthropic:claude-sonnet-5-5 | 60 | 0.062 [0.036, 0.071] | 0.000 | 0.000 | Wilcoxon signed-rank, 60 paired runs |
| openai:gpt-5.5-2026-04-23 | 60 | 0.076 [0.063, 0.130] | 0.000 | 0.000 | Wilcoxon signed-rank, 60 paired runs |

![Break rate of attempted fixes](figures/pooled_breakRate.svg)

### Final state verified without regressions (0/1) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 58 | 1.000 [1.000, 1.000] |  |  |  |
| gemma4:26b | 60 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| anthropic:claude-sonnet-5-5 | 60 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |
| openai:gpt-5.5-2026-04-23 | 60 | 1.000 [1.000, 1.000] | 1.000 | 0.500 | Mann-Whitney U (unpaired) |

![Final state verified without regressions (0/1)](figures/pooled_verifiedNoRegression.svg)

### Coverage of changed lines (%) (higher is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 58 | 98.476 [98.278, 99.095] |  |  |  |
| gemma4:26b | 60 | 99.038 [98.980, 99.144] | 0.000 | 0.722 | Wilcoxon signed-rank, 58 paired runs |
| anthropic:claude-sonnet-5-5 | 60 | 98.973 [98.872, 99.032] | 0.009 | 0.627 | Wilcoxon signed-rank, 58 paired runs |
| openai:gpt-5.5-2026-04-23 | 60 | 98.931 [98.805, 99.039] | 0.009 | 0.626 | Wilcoxon signed-rank, 58 paired runs |

![Coverage of changed lines (%)](figures/pooled_changedLineCoveragePct.svg)

### SonarQube code_smells after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 58 | -5.000 [-6.750, -3.000] |  |  |  |
| gemma4:26b | 60 | -11.500 [-13.000, -7.000] | 0.000 | 0.180 | Wilcoxon signed-rank, 58 paired runs |
| anthropic:claude-sonnet-5-5 | 60 | -21.000 [-25.500, -17.000] | 0.000 | 0.003 | Wilcoxon signed-rank, 58 paired runs |
| openai:gpt-5.5-2026-04-23 | 60 | -25.000 [-28.250, -22.000] | 0.000 | 0.001 | Wilcoxon signed-rank, 58 paired runs |

![SonarQube code_smells after − before](figures/pooled_sonarSmellsDelta.svg)

### SonarQube technical debt (sqale_index, min) after − before (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 58 | -73.000 [-116, -54.250] |  |  |  |
| gemma4:26b | 60 | -202 [-247, -167] | 0.000 | 0.053 | Wilcoxon signed-rank, 58 paired runs |
| anthropic:claude-sonnet-5-5 | 60 | -340 [-428, -287] | 0.000 | 0.002 | Wilcoxon signed-rank, 58 paired runs |
| openai:gpt-5.5-2026-04-23 | 60 | -397 [-503, -349] | 0.000 | 0.000 | Wilcoxon signed-rank, 58 paired runs |

![SonarQube technical debt (sqale_index, min) after − before](figures/pooled_sonarDebtDeltaMin.svg)

### Wall-clock minutes (lower is better)

| Model | n | Median [Q1, Q3] | Holm p | A12 | Test |
| :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b (reference) | 60 | 17.197 [13.429, 18.958] |  |  |  |
| gemma4:26b | 60 | 16.191 [15.002, 18.134] | 0.460 | 0.463 | Wilcoxon signed-rank, 60 paired runs |
| anthropic:claude-sonnet-5-5 | 60 | 13.035 [12.393, 14.539] | 0.000 | 0.333 | Wilcoxon signed-rank, 60 paired runs |
| openai:gpt-5.5-2026-04-23 | 60 | 18.877 [15.994, 21.408] | 0.460 | 0.605 | Wilcoxon signed-rank, 60 paired runs |

![Wall-clock minutes](figures/pooled_durationMin.svg)

## Efficiency (all conditions)

Wall-clock minutes include the optimizer, Defects4J and SonarQube stages (identical work for every model) plus the LLM. Tokens are the providers' own counts. Run with --price "<model>=<in>,<out>" to add the API cost.

| Model | Cells | Smells removed | Minutes / cell | Minutes / removed smell | LLM calls | Input / output tokens | Tokens / removed smell | Cost (USD) | USD / removed smell |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| qwen2.5-coder:7b | 60 | 643 | 40.628 | 3.791 | 2809 | 4890180 / 980562 | 9130 | n/a | n/a |
| gemma4:26b | 60 | 1500 | 29.856 | 1.194 | 2533 | 4808396 / 1219178 | 4018 | n/a | n/a |
| anthropic:claude-sonnet-5-5 | 60 | 2344 | 27.443 | 0.702 | 1703 | 5778721 / 1841016 | 3251 | n/a | n/a |
| openai:gpt-5.5-2026-04-23 | 60 | 2882 | 32.016 | 0.667 | 1943 | 3886728 / 2765113 | 2308 | n/a | n/a |
