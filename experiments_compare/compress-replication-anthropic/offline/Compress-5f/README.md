# RQ1 — optimizer benchmark and HQ-CCMO ablation — Compress-5f

Problem: round-1 smells of the closed-loop experiment (Defects4J Compress-5f checkout (59 of 428 scanned files exist there, + 3 checkout-only files; 62 Java files in src/main/java); exported from experiments_compare/compress-replication-anthropic/runs/c001).

| Field | Value |
| :-- | :-- |
| Smells (decision variables) | 373 |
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
| 1 | Hybrid GA + Graph Blast-Radius Decomposition | 1.1365 [1.1296, 1.1394] | 0.0073 | 0.0019 | 2469 | 0.0006 | 1.0000 |
| 2 | PyMoo Classic NSGA-II | 1.1292 [1.1234, 1.1329] | 0.0139 | 0.0022 | 2211 | 0.0006 | 1.0000 |
| 3 | Hybrid Memetic NSGA-II + Local Search | 1.1280 [1.1214, 1.1304] | 0.0148 | 0.0024 | 2266 | 0.0006 | 1.0000 |
| 4 | Hybrid Optuna MOTPE + NSGA-III Reference Directions | 1.0896 [1.0854, 1.0925] | 0.0479 | 0.0036 | 731609 | 0.0006 | 1.0000 |
| 5 | Optuna Multi-Objective TPE (MOTPE) | 1.0883 [1.0870, 1.0889] | 0.0504 | 0.0093 | 4065539 | 0.0006 | 1.0000 |
| 6 | Optuna NSGA-II Sampler | 1.0835 [1.0795, 1.0885] | 0.0518 | 0.0862 | 210797 | 0.0006 | 1.0000 |
| 7 | Optuna CMA-ES (Tchebycheff decomposition) | 1.0730 [1.0713, 1.0740] | 0.0626 | 0.0421 | 148586 | 0.0006 | 1.0000 |
| 8 | Hybrid CMA-ES + Metropolis Simulated Annealing | 1.0652 [1.0648, 1.0671] | 0.0687 | 0.0439 | 80227 | 0.0006 | 1.0000 |
| 9 | Greedy Heuristic Baseline | 1.0500 [1.0500, 1.0500] | 0.0871 | 0.0059 | 188 | n/a | n/a |
| 10 | Quantum-Inspired Evolutionary Algorithm (QIEA) | 1.0362 [1.0355, 1.0386] | 0.0910 | 0.1037 | 1391 | 0.0006 | 0.0000 |
| 11 | Hybrid Quantum-Inspired Circular Memetic (HQ-CCMO) | 1.0234 [1.0199, 1.0266] | 0.1022 | 0.0774 | 1469 | 0.0006 | 0.0000 |
| 12 | Circular Permutation & Cyclic Coordinate (CCMO) | 0.8659 [0.8659, 0.8659] | 0.2210 | 0.0000 | 1211 | 0.0002 | 0.0000 |

Hybrid GA + Graph Blast-Radius Decomposition has the highest median hypervolume (1.1365, IQR [1.1296, 1.1394]) across 10 independent runs with an identical budget of 3000 evaluations per run. The gap to the runner-up PyMoo Classic NSGA-II (median HV 1.1292) is NOT statistically significant (Holm-adjusted Mann-Whitney p = 0.128, A12 of runner-up vs best = 0.260).

Kruskal-Wallis across all algorithms: p = 1.518e-19. 8 algorithm(s) have significantly higher HV than the greedy baseline after Holm correction (alpha = 0.05): Hybrid GA + Graph Blast-Radius Decomposition, PyMoo Classic NSGA-II, Hybrid Memetic NSGA-II + Local Search, Hybrid Optuna MOTPE + NSGA-III Reference Directions, Optuna Multi-Objective TPE (MOTPE), Optuna NSGA-II Sampler, Optuna CMA-ES (Tchebycheff decomposition), Hybrid CMA-ES + Metropolis Simulated Annealing.

## Ablation (HQ-CCMO, one component removed at a time)

| Model | Variant | HV median [Q1, Q3] | ΔHV vs M0 | Holm p vs M0 | A12 vs M0 | Verdict |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| M0 | M0: Full HQ-CCMO | 1.0234 [1.0199, 1.0266] | 0.00% | n/a | n/a | Reference configuration |
| M1 | M1: w/o Quantum exploration | 1.0075 [1.0056, 1.0138] | -1.54% | 0.0031 | 0.0500 | Removing this component significantly LOWERS HV |
| M2 | M2: w/o Circular coordinate descent | 1.0286 [1.0266, 1.0299] | 0.51% | 0.0772 | 0.8000 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M3 | M3: w/o Memetic Pareto local search | 1.0286 [1.0265, 1.0303] | 0.51% | 0.0772 | 0.8000 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M4 | M4: w/o Graph blast-radius guidance | 1.0240 [1.0205, 1.0271] | 0.07% | 0.7337 | 0.5500 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M5 | M5: w/o Multi-objective search | 0.9977 [0.9951, 1.0028] | -2.51% | 0.0009 | 0.0000 | Removing this component significantly LOWERS HV |

## Figures

![Hypervolume per optimizer](figures/optimizer_hv.svg)

![Median CPU time per run (log scale)](figures/optimizer_cpu_time.svg)

![Convergence](figures/optimizer_convergence.svg)

![Ablation M0–M5](figures/ablation_hv.svg)


Files: `results.json` (raw service output), `payload.json` (exact input), `tables/*.csv` (blank = not measured).
