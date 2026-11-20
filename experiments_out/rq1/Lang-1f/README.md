# RQ1 — optimizer benchmark and HQ-CCMO ablation — Lang-1f

Problem: round-1 smells of the closed-loop experiment (Defects4J Lang-1f checkout (107 of 264 scanned files exist there, + 1 checkout-only files; 108 Java files in src/main/java); exported from experiments_out/lang-thesis-gpu/runs/c001).

| Field | Value |
| :-- | :-- |
| Smells (decision variables) | 676 |
| Coupling edges | 6000 |
| Independent runs per optimizer / variant | 30 (seeds 1–30) |
| Evaluations per run | 3000 |
| Seeding | extremes: every optimizer receives the 'fix nothing' and 'fix everything' plans at start (population member / enqueued trial / archive seed), evaluated within its budget |
| Statistics | Mann-Whitney U (two-sided, independent runs) + Vargha-Delaney A12, Holm-Bonferroni; Kruskal-Wallis omnibus |
| Kruskal-Wallis p (HV, all optimizers) | 0.0000 |
| Libraries | optuna 4.9.0, pymoo 0.6.1.6, numpy 2.4.6, scipy 1.17.1, cmaes 0.13.0 |
| Parallel workers | 16 (wall-clock runtime is affected by parallel load and P/E cores; compare CPU time) |
| CMA-ES variant | sep-CMA-ES (Optuna CmaEsSampler use_separable_cma=True) in Optuna CMA-ES and Hybrid CMA-ES + SA: full CMA-ES did not finish one 3000-evaluation run in 38 h on 16 cores at ~680 dimensions |

## Optimizers

| Rank | Optimizer | HV median [Q1, Q3] | IGD+ | Spacing | CPU ms (median) | Holm p vs greedy | A12 vs greedy |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| 1 | Hybrid GA + Graph Blast-Radius Decomposition | 1.0908 [1.0728, 1.0985] | 0.0062 | 0.0021 | 500 | 0.0000 | 1.0000 |
| 2 | PyMoo Classic NSGA-II | 1.0748 [1.0711, 1.0783] | 0.0237 | 0.0018 | 516 | 0.0000 | 1.0000 |
| 3 | Hybrid Memetic NSGA-II + Local Search | 1.0719 [1.0680, 1.0754] | 0.0249 | 0.0021 | 445 | 0.0000 | 1.0000 |
| 4 | Optuna Multi-Objective TPE (MOTPE) | 1.0105 [1.0053, 1.0133] | 0.0624 | 0.0107 | 1658602 | 0.0000 | 1.0000 |
| 5 | Hybrid Optuna MOTPE + NSGA-III Reference Directions | 1.0074 [1.0013, 1.0124] | 0.0636 | 0.0058 | 258789 | 0.0000 | 1.0000 |
| 6 | Hybrid Quantum-Inspired Circular Memetic (HQ-CCMO) | 0.9973 [0.9926, 1.0018] | 0.0929 | 0.1165 | 219 | 0.0000 | 1.0000 |
| 7 | Optuna NSGA-II Sampler | 0.9841 [0.9686, 0.9945] | 0.0720 | 0.0854 | 83805 | 0.0000 | 1.0000 |
| 8 | Optuna CMA-ES (Tchebycheff decomposition) | 0.9569 [0.9504, 0.9611] | 0.0876 | 0.0540 | 263133 | 0.0000 | 1.0000 |
| 9 | Hybrid CMA-ES + Metropolis Simulated Annealing | 0.9383 [0.9328, 0.9461] | 0.0960 | 0.0588 | 125344 | 0.0000 | 1.0000 |
| 10 | Greedy Heuristic Baseline | 0.9122 [0.9122, 0.9122] | 0.1407 | 0.0029 | 94 | n/a | n/a |
| 11 | Circular Permutation & Cyclic Coordinate (CCMO) | 0.9096 [0.9096, 0.9096] | 0.1547 | 0.0000 | 203 | 0.0000 | 0.0000 |
| 12 | Quantum-Inspired Evolutionary Algorithm (QIEA) | 0.8804 [0.8735, 0.8890] | 0.0983 | 0.1571 | 219 | 0.0000 | 0.0000 |

Hybrid GA + Graph Blast-Radius Decomposition has the highest median hypervolume (1.0908, IQR [1.0728, 1.0985]) across 30 independent runs with an identical budget of 3000 evaluations per run. The gap to the runner-up PyMoo Classic NSGA-II (median HV 1.0748) is statistically significant (Holm-adjusted Mann-Whitney p = 0.001236, A12 of runner-up vs best = 0.257).

Kruskal-Wallis across all algorithms: p = 1.18e-67. 9 algorithm(s) have significantly higher HV than the greedy baseline after Holm correction (alpha = 0.05): Hybrid GA + Graph Blast-Radius Decomposition, PyMoo Classic NSGA-II, Hybrid Memetic NSGA-II + Local Search, Optuna Multi-Objective TPE (MOTPE), Hybrid Optuna MOTPE + NSGA-III Reference Directions, Hybrid Quantum-Inspired Circular Memetic (HQ-CCMO), Optuna NSGA-II Sampler, Optuna CMA-ES (Tchebycheff decomposition), Hybrid CMA-ES + Metropolis Simulated Annealing.

## Ablation (HQ-CCMO, one component removed at a time)

| Model | Variant | HV median [Q1, Q3] | ΔHV vs M0 | Holm p vs M0 | A12 vs M0 | Verdict |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| M0 | M0: Full HQ-CCMO | 0.9973 [0.9926, 1.0018] | 0.00% | n/a | n/a | Reference configuration |
| M1 | M1: w/o Quantum exploration | 0.9833 [0.9800, 0.9938] | -1.40% | 0.0000 | 0.1822 | Removing this component significantly LOWERS HV |
| M2 | M2: w/o Circular coordinate descent | 0.8559 [0.8454, 0.8634] | -14.18% | 0.0000 | 0.0000 | Removing this component significantly LOWERS HV |
| M3 | M3: w/o Memetic Pareto local search | 1.0010 [0.9964, 1.0060] | 0.36% | 0.0451 | 0.6511 | Removing this component significantly RAISES HV |
| M4 | M4: w/o Graph blast-radius guidance | 0.9261 [0.9234, 0.9345] | -7.14% | 0.0000 | 0.0000 | Removing this component significantly LOWERS HV |
| M5 | M5: w/o Multi-objective search | 0.8184 [0.8134, 0.8219] | -17.94% | 0.0000 | 0.0000 | Removing this component significantly LOWERS HV |

## Figures

![Hypervolume per optimizer](figures/optimizer_hv.svg)

![Median CPU time per run (log scale)](figures/optimizer_cpu_time.svg)

![Convergence](figures/optimizer_convergence.svg)

![Ablation M0–M5](figures/ablation_hv.svg)


Files: `results.json` (raw service output), `payload.json` (exact input), `tables/*.csv` (blank = not measured).
