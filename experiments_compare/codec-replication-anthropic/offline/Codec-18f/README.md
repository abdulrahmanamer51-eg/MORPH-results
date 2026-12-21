# RQ1 — optimizer benchmark and HQ-CCMO ablation — Codec-18f

Problem: round-1 smells of the closed-loop experiment (Defects4J Codec-18f checkout (63 of 90 scanned files exist there; 63 Java files in src/main/java); exported from experiments_compare/codec-replication-anthropic/runs/c031).

| Field | Value |
| :-- | :-- |
| Smells (decision variables) | 363 |
| Coupling edges | 6000 |
| Independent runs per optimizer / variant | 10 (seeds 1–10) |
| Evaluations per run | 3000 |
| Seeding | extremes: every optimizer receives the 'fix nothing' and 'fix everything' plans at start (population member / enqueued trial / archive seed), evaluated within its budget |
| Statistics | Mann-Whitney U (two-sided, independent runs) + Vargha-Delaney A12, Holm-Bonferroni; Kruskal-Wallis omnibus |
| Kruskal-Wallis p (HV, all optimizers) | 0.0000 |
| Libraries | optuna 4.9.0, pymoo 0.6.1.6, numpy 2.4.6, scipy 1.17.1, cmaes 0.13.0 |
| Parallel workers | 10 (wall-clock runtime is affected by parallel load and P/E cores; compare CPU time) |
| CMA-ES variant | sep-CMA-ES (Optuna CmaEsSampler use_separable_cma=True) in Optuna CMA-ES and Hybrid CMA-ES + SA: full CMA-ES did not finish one 3000-evaluation run in 38 h on 16 cores at ~680 dimensions |

## Optimizers

| Rank | Optimizer | HV median [Q1, Q3] | IGD+ | Spacing | CPU ms (median) | Holm p vs greedy | A12 vs greedy |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| 1 | Hybrid GA + Graph Blast-Radius Decomposition | 1.1104 [1.1062, 1.1130] | 0.0046 | 0.0022 | 2328 | 0.0006 | 1.0000 |
| 2 | PyMoo Classic NSGA-II | 1.1074 [1.1014, 1.1089] | 0.0069 | 0.0021 | 2219 | 0.0006 | 1.0000 |
| 3 | Hybrid Memetic NSGA-II + Local Search | 1.1055 [1.0989, 1.1074] | 0.0083 | 0.0026 | 2203 | 0.0006 | 1.0000 |
| 4 | Hybrid Optuna MOTPE + NSGA-III Reference Directions | 1.0679 [1.0651, 1.0765] | 0.0346 | 0.0037 | 662570 | 0.0006 | 1.0000 |
| 5 | Optuna Multi-Objective TPE (MOTPE) | 1.0623 [1.0612, 1.0626] | 0.0417 | 0.0075 | 3958750 | 0.0006 | 1.0000 |
| 6 | Greedy Heuristic Baseline | 1.0557 [1.0557, 1.0557] | 0.0510 | 0.0031 | 188 | n/a | n/a |
| 7 | Optuna NSGA-II Sampler | 1.0513 [1.0418, 1.0560] | 0.0601 | 0.0816 | 206328 | 0.1153 | 0.3000 |
| 8 | Optuna CMA-ES (Tchebycheff decomposition) | 1.0480 [1.0451, 1.0505] | 0.0552 | 0.0411 | 138906 | 0.0006 | 0.0000 |
| 9 | Hybrid CMA-ES + Metropolis Simulated Annealing | 1.0374 [1.0341, 1.0405] | 0.0649 | 0.0434 | 78914 | 0.0006 | 0.0000 |
| 10 | Quantum-Inspired Evolutionary Algorithm (QIEA) | 0.9942 [0.9846, 0.9966] | 0.0942 | 0.1379 | 1297 | 0.0006 | 0.0000 |
| 11 | Hybrid Quantum-Inspired Circular Memetic (HQ-CCMO) | 0.9843 [0.9809, 0.9895] | 0.1035 | 0.0857 | 1375 | 0.0006 | 0.0000 |
| 12 | Circular Permutation & Cyclic Coordinate (CCMO) | 0.7468 [0.7468, 0.7468] | 0.2460 | 0.0000 | 1156 | 0.0002 | 0.0000 |

Hybrid GA + Graph Blast-Radius Decomposition has the highest median hypervolume (1.1104, IQR [1.1062, 1.1130]) across 10 independent runs with an identical budget of 3000 evaluations per run. The gap to the runner-up PyMoo Classic NSGA-II (median HV 1.1074) is NOT statistically significant (Holm-adjusted Mann-Whitney p = 0.07566, A12 of runner-up vs best = 0.260).

Kruskal-Wallis across all algorithms: p = 2.297e-19. 5 algorithm(s) have significantly higher HV than the greedy baseline after Holm correction (alpha = 0.05): Hybrid GA + Graph Blast-Radius Decomposition, PyMoo Classic NSGA-II, Hybrid Memetic NSGA-II + Local Search, Hybrid Optuna MOTPE + NSGA-III Reference Directions, Optuna Multi-Objective TPE (MOTPE).

## Ablation (HQ-CCMO, one component removed at a time)

| Model | Variant | HV median [Q1, Q3] | ΔHV vs M0 | Holm p vs M0 | A12 vs M0 | Verdict |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| M0 | M0: Full HQ-CCMO | 0.9843 [0.9809, 0.9895] | 0.00% | n/a | n/a | Reference configuration |
| M1 | M1: w/o Quantum exploration | 0.9743 [0.9722, 0.9757] | -1.02% | 0.0038 | 0.0500 | Removing this component significantly LOWERS HV |
| M2 | M2: w/o Circular coordinate descent | 0.9748 [0.9654, 0.9790] | -0.97% | 0.0772 | 0.2000 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M3 | M3: w/o Memetic Pareto local search | 0.9914 [0.9857, 0.9924] | 0.71% | 0.2082 | 0.7200 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M4 | M4: w/o Graph blast-radius guidance | 0.9896 [0.9875, 0.9945] | 0.54% | 0.2082 | 0.7200 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M5 | M5: w/o Multi-objective search | 0.9788 [0.9743, 0.9793] | -0.56% | 0.0291 | 0.1400 | Removing this component significantly LOWERS HV |

## Figures

![Hypervolume per optimizer](figures/optimizer_hv.svg)

![Median CPU time per run (log scale)](figures/optimizer_cpu_time.svg)

![Convergence](figures/optimizer_convergence.svg)

![Ablation M0–M5](figures/ablation_hv.svg)


Files: `results.json` (raw service output), `payload.json` (exact input), `tables/*.csv` (blank = not measured).
