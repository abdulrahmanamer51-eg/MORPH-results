# Failure taxonomy of the LLM refactorings

Built 2026-11-07T08:06:09.551Z from the logs of every finished cell (data/pipeline_result.json) in: `experiments_compare/lang-thesis-anthropic-hybridga`. Inputs are read only.

A file sent to the LLM in a round either gets an answer that is applied, or the answer is rejected (reason below). Applied files are then compiled (full Defects4J rebuild); javac errors go back to the model up to 3 times, and a file that still does not compile is reverted. The round's cumulative patch is then tested; a round with regressions or a compilation failure is rejected and rolled back. javac reasons are grouped by message; "Java language level" = constructs the subject's `-source 6` build does not accept (diamond `<>`, lambdas, try-with-resources, ...).

## anthropic:claude-sonnet-5-5

12 cells (lang-thesis-anthropic-hybridga).

| Stage | Count | Share |
| :-- | :-- | :-- |
| Files sent to the LLM (file × round) | 180 | |
| Answer applied | 180 | 100.0% of sent |
| Answer rejected / no usable answer | 0 | 0.0% of sent |
| Method regions applied / attempted | 339 / 360 | 94.2% |
| Files reverted after compile repair | 11 | 6.1% of applied |
| Repair attempts that produced a corrected file / not corrected | 3 / 30 | |
| Rounds kept / rejected (none) | 36 / 0 | |

**Why method regions failed**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Invalid / missing JSON or code in the answer | 18 | 85.7% |
| Answer cut at the output/token limit | 3 | 14.3% |

![Why method regions failed](figures/anthropic-claude-sonnet-5-5_region_failures.svg)

**Why files were reverted (javac error that remained after the last repair)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Type / signature error | 11 | 100.0% |

![Why files were reverted (javac error that remained after the last repair)](figures/anthropic-claude-sonnet-5-5_revert_reasons.svg)

**javac errors in the first compile check of each round (up to 2 examples per check)**

| Reason | Count | Share |
| :-- | :-- | :-- |
| Type / signature error | 13 | 100.0% |

![javac errors in the first compile check of each round (up to 2 examples per check)](figures/anthropic-claude-sonnet-5-5_first_compile_errors.svg)
