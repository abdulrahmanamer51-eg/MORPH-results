# MORPH — experimental results

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25570781.svg)](https://doi.org/10.5281/zenodo.25570781)


Results, evaluation metrics and figures of **MORPH (MetaRefactor)**, a Graph RAG-enhanced multi-optimizer framework
for LLM-based code refactoring, developed for a Master's thesis at the Arab Academy for Science, Technology and
Maritime Transport (2026).

MORPH builds an AST knowledge graph of a Java repository, detects code smells (heuristic analyzer + SonarQube),
selects which smells to fix with multi-objective optimizers, lets an LLM refactor the selected code regions with
Graph RAG context, and verifies every change with Defects4J (compile, tests, coverage) and a SonarQube re-scan.

Every number in this repository comes from an executed run; values that were not measured are reported as
"not measured", never filled in. The framework source code is not part of this repository.

## Subjects and setup

- Subjects: Defects4J **Lang-1f** and **Lang-5f** (Apache Commons Lang, fixed versions).
- Closed loop: 3 refactoring rounds per run, 6 seeds per bug and condition.
- Verification: Defects4J compile/test/coverage before and after, SonarQube before/after scans.
- Statistics: Wilcoxon signed-rank on runs paired by bug + seed (Mann-Whitney U otherwise), Vargha-Delaney A12,
  Holm-Bonferroni correction.

## Experiments

| Folder | What it answers | Summary |
| :-- | :-- | :-- |
| `experiments_out/rq1/` | RQ1: offline benchmark of 12 multi-objective optimizers + HQ-CCMO ablation (30 runs × 3000 evaluations per optimizer) | [Lang-1f](experiments_out/rq1/Lang-1f/README.md), [Lang-5f](experiments_out/rq1/Lang-5f/README.md) |
| `experiments_out/lang-thesis-gpu/` | Fix-selection conditions (HQ-CCMO, Optuna MOTPE, all smells, random-k, greedy-k) with qwen2.5-coder:7b, 60 runs | [summary](experiments_out/lang-thesis-gpu/summary/README.md) |
| `experiments_compare/lang-thesis-gemma4/` | Same 60 runs with gemma4:26b | [summary](experiments_compare/lang-thesis-gemma4/summary/README.md) |
| `experiments_compare/lang-thesis-anthropic/` | Same 60 runs with Claude Sonnet (claude-sonnet-5-5) | [summary](experiments_compare/lang-thesis-anthropic/summary/README.md) |
| `experiments_compare/lang-thesis-openai/` | Same 60 runs with GPT-5.5 (gpt-5.5-2026-04-23) | [summary](experiments_compare/lang-thesis-openai/summary/README.md) |
| `experiments_compare/lang-thesis-prompt-ablation/` | Prompt ablation: with vs without Graph RAG context, and a Java 6 language-level rule (qwen2.5-coder:7b, 36 runs) | [summary](experiments_compare/lang-thesis-prompt-ablation/summary/README.md) |
| `experiments_compare/lang-thesis-anthropic-hybridga/` | Optimizer with the best offline hypervolume (Hybrid GA + Graph) in the closed loop with Claude Sonnet, 12 runs (compared with the Claude runs) | [summary](experiments_compare/lang-thesis-anthropic-hybridga/summary/README.md) |
| `experiments_compare/lang-thesis-anthropic-matched/` | Hybrid GA at HQ-CCMO's plan size vs HQ-CCMO, both re-run in one batch with Claude Sonnet, 24 runs (plan size held constant) | [README](experiments_compare/lang-thesis-anthropic-matched/README.md) |
| `experiments_compare/lang-thesis-anthropic-neutral/` | E9: HQ-CCMO, size-matched Hybrid GA and random-k with a neutral prompt label (same start as E8), Claude Sonnet, 36 runs | [README](experiments_compare/lang-thesis-anthropic-neutral/README.md) |
| `experiments_compare/codec-replication-anthropic/` | Pre-registered replication on Apache Commons Codec (Codec-14f, Codec-18f): 60 closed-loop runs (Claude Sonnet, five selection conditions) + 360 offline optimizer runs | [README](experiments_compare/codec-replication-anthropic/README.md) |
| `experiments_compare/lang-thesis-anthropic-active/` | E10: hq-ccmo, random-k, greedy-k with repaired graph inputs (call graph, Graph RAG hop 2/3), Claude Sonnet, 36 runs | [README](experiments_compare/lang-thesis-anthropic-active/README.md) |
| `experiments_compare/compress-replication-anthropic/` | Pre-registered replication on Apache Commons Compress: 36 closed-loop runs (Claude Sonnet, three selection conditions) + offline optimizer runs | [README](experiments_compare/compress-replication-anthropic/README.md) |
| `data/derived/revision/review2/` | Second review: SonarQube bugs/vulnerabilities per run, language-level errors within E6, and the offline benchmark + calibration with the repaired call graph | [README](data/derived/revision/review2/README.md) |
| `experiments_compare/model_comparison/` | Cross-model comparison (qwen2.5-coder:7b vs gemma4:26b vs Claude Sonnet vs GPT-5.5) from identical start states, incl. efficiency (time, tokens) | [README](experiments_compare/model_comparison/README.md) |
| `experiments_compare/failure_taxonomy/` | Why LLM refactorings fail (rejected answers, failed regions, first-compile javac errors, reverted files), four LLMs | [README](experiments_compare/failure_taxonomy/README.md) |
| `experiments_compare/failure_taxonomy_prompt_ablation/` | Failure taxonomy of the prompt ablation | [README](experiments_compare/failure_taxonomy_prompt_ablation/README.md) |
| `experiments_compare/failure_taxonomy_hybridga/` | Failure taxonomy of the Hybrid GA runs | [README](experiments_compare/failure_taxonomy_hybridga/README.md) |
| `data/derived/` | Aggregates computed from the per-run tables and cited in the article (knee plans, stage timing, fix outcomes by rule and model, SonarQube measure and rule deltas, calibration bins, files, token totals) | CSV files |
| `data/derived/revision/` | Re-analyses of the existing runs for the revised article: selected vs submitted smells per round, risk calibration with cluster-bootstrap CIs and run-/file-grouped cross-validation, Hodges-Lehmann shifts with CIs and TOST equivalence of random-k vs HQ-CCMO | CSV, JSON, PDF |
| `data/derived/revision/offline/` | Offline analyses without LLM calls: run-level regression of smells removed on plan size, Hybrid GA at HQ-CCMO's plan size on the recorded round-1 problems (files and smells that would reach the LLM), and one-at-a-time sensitivity of HQ-CCMO and Hybrid GA to the objective parameters (10 seeds, both bugs) | CSV, JSON |

## Layout

```
<experiment>/summary/README.md       statistics per condition (median [Q1, Q3], Holm p, A12) with figures
<experiment>/summary/cells.csv       one row per run (cell): bug, seed, condition, all metrics
<experiment>/summary/stats.csv       statistical tests vs the reference condition
<experiment>/summary/convergence.csv cumulative removed smells per round
<experiment>/summary/calibration.json predicted risk vs measured breakage (AUC, Spearman, ECE, reliability bins)
<experiment>/summary/figures/*.svg   box plots / convergence per metric
<experiment>/runs/cNNN/tables/*.csv  per-run tables: smells, smell outcomes, files, rounds, Defects4J,
                                     changed-code coverage, SonarQube measures and rules, LLM token usage,
                                     time-stamped pipeline log (logs.csv)
<experiment>/runs/cNNN/figures/*.svg per-run figures
rq1/<bug>/tables/*.csv               optimizer and ablation results (per optimizer and per run)
rq1/<bug>/results.json               Pareto fronts and convergence curves of every optimizer run
```

The mapping from run folder (`cNNN`) to bug, seed and condition is in each experiment's `summary/cells.csv`.

## License and citation

The results, tables and figures are licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): you may share and adapt them, including
commercially, as long as you give appropriate credit. Please cite this repository (see `CITATION.cff` or the
"Cite this repository" button) and the thesis.

Apache Commons Lang file names and rule identifiers that appear in the tables belong to their respective projects.

Contact: Abdelrahman Amer — A.Mohamed33802@student.aast.edu
