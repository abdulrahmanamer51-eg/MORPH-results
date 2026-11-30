# Failure taxonomy of the LLM refactorings

Built 2026-11-07T08:06:07.774Z from the logs of every finished cell (data/pipeline_result.json) in: `experiments_out/lang-thesis-gpu`, `experiments_compare/lang-thesis-gemma4`, `experiments_compare/lang-thesis-anthropic`, `experiments_compare/lang-thesis-openai`. Inputs are read only.

A file sent to the LLM in a round either gets an answer that is applied, or the answer is rejected (reason below). Applied files are then compiled (full Defects4J rebuild); javac errors go back to the model up to 3 times, and a file that still does not compile is reverted. The round's cumulative patch is then tested; a round with regressions or a compilation failure is rejected and rolled back. javac reasons are grouped by message; "Java language level" = constructs the subject's `-source 6` build does not accept (diamond `<>`, lambdas, try-with-resources, ...).

## anthropic:claude-sonnet-5-5

60 cells (lang-thesis-anthropic).

| Stage | Count | Share |
| :-- | :-- | :-- |
| Files sent to the LLM (file × round) | 900 | |
| Answer applied | 872 | 96.9% of sent |
| Answer rejected / no usable answer | 28 | 3.1% of sent |
| Method regions applied / attempted | 1610 / 1770 | 91.0% |
| Files reverted after compile repair | 52 | 6.0% of applied |
| Repair attempts that produced a corrected file / not corrected | 70 / 143 | |
| Rounds kept / rejected (none) | 180 / 0 | |

**Why answers were not applied (files)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Invalid / missing JSON or code in the answer | 18 | 64.3% |
| Only class-level smells in a file too large to send whole (not sent) | 10 | 35.7% |

![Why answers were not applied (files)](figures/anthropic-claude-sonnet-5-5_llm_rejections.svg)

**Why method regions failed**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Invalid / missing JSON or code in the answer | 153 | 95.6% |
| Answer cut at the output/token limit | 7 | 4.4% |

![Why method regions failed](figures/anthropic-claude-sonnet-5-5_region_failures.svg)

**Why files were reverted (javac error that remained after the last repair)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Type / signature error | 51 | 98.1% |
| Java language level (feature not in -source 6/7) | 1 | 1.9% |

![Why files were reverted (javac error that remained after the last repair)](figures/anthropic-claude-sonnet-5-5_revert_reasons.svg)

**javac errors in the first compile check of each round (up to 2 examples per check)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Type / signature error | 94 | 87.0% |
| Java language level (feature not in -source 6/7) | 14 | 13.0% |

![javac errors in the first compile check of each round (up to 2 examples per check)](figures/anthropic-claude-sonnet-5-5_first_compile_errors.svg)

## gemma4:26b

60 cells (lang-thesis-gemma4).

| Stage | Count | Share |
| :-- | :-- | :-- |
| Files sent to the LLM (file × round) | 890 | |
| Answer applied | 884 | 99.3% of sent |
| Answer rejected / no usable answer | 6 | 0.7% of sent |
| Method regions applied / attempted | 1675 / 1760 | 95.2% |
| Files reverted after compile repair | 177 | 20.0% of applied |
| Repair attempts that produced a corrected file / not corrected | 499 / 112 | |
| Rounds kept / rejected (REGRESSIONS_DETECTED 3) | 175 / 3 | |

**Why answers were not applied (files)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Only class-level smells in a file too large to send whole (not sent) | 5 | 83.3% |
| Unbalanced braces in the answer (rejected) | 1 | 16.7% |

![Why answers were not applied (files)](figures/gemma4-26b_llm_rejections.svg)

**Why method regions failed**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Unbalanced braces in the answer (rejected) | 50 | 58.8% |
| Invalid / missing JSON or code in the answer | 35 | 41.2% |

![Why method regions failed](figures/gemma4-26b_region_failures.svg)

**Why files were reverted (javac error that remained after the last repair)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Type / signature error | 149 | 84.2% |
| Unknown symbol / missing import or member | 11 | 6.2% |
| Syntax error | 7 | 4.0% |
| Other javac error | 6 | 3.4% |
| Java language level (feature not in -source 6/7) | 2 | 1.1% |
| Definite assignment / flow error | 2 | 1.1% |

![Why files were reverted (javac error that remained after the last repair)](figures/gemma4-26b_revert_reasons.svg)

**javac errors in the first compile check of each round (up to 2 examples per check)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Syntax error | 115 | 43.1% |
| Type / signature error | 91 | 34.1% |
| Other javac error | 23 | 8.6% |
| Unknown symbol / missing import or member | 23 | 8.6% |
| Java language level (feature not in -source 6/7) | 15 | 5.6% |

![javac errors in the first compile check of each round (up to 2 examples per check)](figures/gemma4-26b_first_compile_errors.svg)

## openai:gpt-5.5-2026-04-23

60 cells (lang-thesis-openai).

| Stage | Count | Share |
| :-- | :-- | :-- |
| Files sent to the LLM (file × round) | 900 | |
| Answer applied | 892 | 99.1% of sent |
| Answer rejected / no usable answer | 8 | 0.9% of sent |
| Method regions applied / attempted | 1777 / 1778 | 99.9% |
| Files reverted after compile repair | 86 | 9.6% of applied |
| Repair attempts that produced a corrected file / not corrected | 34 / 240 | |
| Rounds kept / rejected (none) | 180 / 0 | |

**Why answers were not applied (files)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Only class-level smells in a file too large to send whole (not sent) | 7 | 87.5% |
| Invalid / missing JSON or code in the answer | 1 | 12.5% |

![Why answers were not applied (files)](figures/openai-gpt-5.5-2026-04-23_llm_rejections.svg)

**Why method regions failed**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Invalid / missing JSON or code in the answer | 1 | 100.0% |

![Why method regions failed](figures/openai-gpt-5.5-2026-04-23_region_failures.svg)

**Why files were reverted (javac error that remained after the last repair)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Type / signature error | 86 | 100.0% |

![Why files were reverted (javac error that remained after the last repair)](figures/openai-gpt-5.5-2026-04-23_revert_reasons.svg)

**javac errors in the first compile check of each round (up to 2 examples per check)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Type / signature error | 84 | 77.8% |
| Java language level (feature not in -source 6/7) | 22 | 20.4% |
| Syntax error | 2 | 1.9% |

![javac errors in the first compile check of each round (up to 2 examples per check)](figures/openai-gpt-5.5-2026-04-23_first_compile_errors.svg)

## qwen2.5-coder:7b

60 cells (lang-thesis-gpu).

| Stage | Count | Share |
| :-- | :-- | :-- |
| Files sent to the LLM (file × round) | 845 | |
| Answer applied | 819 | 96.9% of sent |
| Answer rejected / no usable answer | 26 | 3.1% of sent |
| Method regions applied / attempted | 1535 / 1669 | 92.0% |
| Files reverted after compile repair | 495 | 60.4% of applied |
| Repair attempts that produced a corrected file / not corrected | 785 / 59 | |
| Rounds kept / rejected (none) | 154 / 0 | |

**Why answers were not applied (files)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Unbalanced braces in the answer (rejected) | 10 | 38.5% |
| Answer dropped declarations of the original (rejected) | 10 | 38.5% |
| Only class-level smells in a file too large to send whole (not sent) | 6 | 23.1% |

![Why answers were not applied (files)](figures/qwen2.5-coder-7b_llm_rejections.svg)

**Why method regions failed**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Unbalanced braces in the answer (rejected) | 132 | 98.5% |
| Answer cut at the output/token limit | 1 | 0.7% |
| Invalid / missing JSON or code in the answer | 1 | 0.7% |

![Why method regions failed](figures/qwen2.5-coder-7b_region_failures.svg)

**Why files were reverted (javac error that remained after the last repair)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Unknown symbol / missing import or member | 142 | 28.7% |
| Type / signature error | 139 | 28.1% |
| Java language level (feature not in -source 6/7) | 98 | 19.8% |
| Syntax error | 96 | 19.4% |
| Other javac error | 18 | 3.6% |
| Definite assignment / flow error | 2 | 0.4% |

![Why files were reverted (javac error that remained after the last repair)](figures/qwen2.5-coder-7b_revert_reasons.svg)

**javac errors in the first compile check of each round (up to 2 examples per check)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Syntax error | 140 | 45.2% |
| Java language level (feature not in -source 6/7) | 108 | 34.8% |
| Type / signature error | 28 | 9.0% |
| Unknown symbol / missing import or member | 22 | 7.1% |
| Other javac error | 12 | 3.9% |

![javac errors in the first compile check of each round (up to 2 examples per check)](figures/qwen2.5-coder-7b_first_compile_errors.svg)
