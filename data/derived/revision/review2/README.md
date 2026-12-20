# Second review: re-analyses without new LLM runs

| File | Content | Script |
| :-- | :-- | :-- |
| `bugs_by_model.csv`, `bugs_vulnerabilities.csv`, `bugs_vulnerabilities_runs.csv` | SonarQube bugs and vulnerabilities after − before per run, condition and LLM (E2–E8) | `paper_tools/m2_quality.py` |
| `e6_language_level_within.csv` | Language-level javac errors at the first compile check per prompt variant within E6 (paired by bug + seed) | `paper_tools/m5_java6_within.py` |
| `active_inputs/` | Round-1 problems rebuilt with the repaired Java call graph (fan-in, call coupling, method complexity, strongest-edge cap): problem summaries and per-smell features, the 12-optimizer benchmark + HQ-CCMO ablation on them (10 runs × 3000 evaluations; `<bug>/tables/`), rank/knee comparison with E1 (`comparison.*`) and the risk calibration with active inputs (`calibration_active.csv`) | framework `scripts/export_problem_active.ts`, `scripts/run_rq1.ts --root`; `paper_tools/m6_benchmark_summary.py`, `paper_tools/m6_calibration.py` |

The 100-smell validation sample (blinded) is kept private until it has been rated.
