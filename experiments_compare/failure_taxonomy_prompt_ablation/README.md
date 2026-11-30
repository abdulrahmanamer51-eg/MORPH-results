# Failure taxonomy of the LLM refactorings

Built 2026-11-07T08:06:08.720Z from the logs of every finished cell (data/pipeline_result.json) in: `experiments_compare/lang-thesis-prompt-ablation`. Inputs are read only.

A file sent to the LLM in a round either gets an answer that is applied, or the answer is rejected (reason below). Applied files are then compiled (full Defects4J rebuild); javac errors go back to the model up to 3 times, and a file that still does not compile is reverted. The round's cumulative patch is then tested; a round with regressions or a compilation failure is rejected and rolled back. javac reasons are grouped by message; "Java language level" = constructs the subject's `-source 6` build does not accept (diamond `<>`, lambdas, try-with-resources, ...).

## qwen2.5-coder:7b

36 cells (lang-thesis-prompt-ablation).

| Stage | Count | Share |
| :-- | :-- | :-- |
| Files sent to the LLM (file × round) | 515 | |
| Answer applied | 515 | 100.0% of sent |
| Answer rejected / no usable answer | 0 | 0.0% of sent |
| Method regions applied / attempted | 1015 / 1023 | 99.2% |
| Files reverted after compile repair | 277 | 53.8% of applied |
| Repair attempts that produced a corrected file / not corrected | 471 / 69 | |
| Rounds kept / rejected (none) | 96 / 0 | |

**Why method regions failed**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Unbalanced braces in the answer (rejected) | 5 | 62.5% |
| Answer cut at the output/token limit | 3 | 37.5% |

![Why method regions failed](figures/qwen2.5-coder-7b_region_failures.svg)

**Why files were reverted (javac error that remained after the last repair)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Type / signature error | 138 | 49.8% |
| Unknown symbol / missing import or member | 55 | 19.9% |
| Syntax error | 31 | 11.2% |
| Other javac error | 28 | 10.1% |
| Java language level (feature not in -source 6/7) | 21 | 7.6% |
| Definite assignment / flow error | 4 | 1.4% |

![Why files were reverted (javac error that remained after the last repair)](figures/qwen2.5-coder-7b_revert_reasons.svg)

**javac errors in the first compile check of each round (up to 2 examples per check)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Syntax error | 67 | 34.7% |
| Type / signature error | 47 | 24.4% |
| Other javac error | 37 | 19.2% |
| Java language level (feature not in -source 6/7) | 25 | 13.0% |
| Unknown symbol / missing import or member | 17 | 8.8% |

![javac errors in the first compile check of each round (up to 2 examples per check)](figures/qwen2.5-coder-7b_first_compile_errors.svg)
