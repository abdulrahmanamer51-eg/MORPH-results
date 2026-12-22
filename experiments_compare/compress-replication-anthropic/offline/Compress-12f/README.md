# RQ1 — optimizer benchmark and HQ-CCMO ablation — Compress-12f

Problem: round-1 smells of the closed-loop experiment (Defects4J Compress-12f checkout (93 of 428 scanned files exist there, + 4 checkout-only files; 97 Java files in src/main/java); exported from experiments_compare/compress-replication-anthropic/runs/c019).

| Field | Value |
| :-- | :-- |
| Smells (decision variables) | 485 |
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
| 1 | Hybrid GA + Graph Blast-Radius Decomposition | 1.1144 [1.1078, 1.1167] | 0.0080 | 0.0024 | 2367 | 0.0006 | 1.0000 |
| 2 | PyMoo Classic NSGA-II | 1.1111 [1.1090, 1.1147] | 0.0120 | 0.0021 | 2133 | 0.0006 | 1.0000 |
| 3 | Hybrid Memetic NSGA-II + Local Search | 1.1097 [1.1069, 1.1140] | 0.0130 | 0.0024 | 2359 | 0.0006 | 1.0000 |
| 4 | Hybrid Optuna MOTPE + NSGA-III Reference Directions | 1.0560 [1.0522, 1.0576] | 0.0534 | 0.0041 | 871227 | 0.0006 | 1.0000 |
| 5 | Optuna Multi-Objective TPE (MOTPE) | 1.0528 [1.0515, 1.0530] | 0.0573 | 0.0092 | 5455984 | 0.0006 | 1.0000 |
| 6 | Optuna NSGA-II Sampler | 1.0402 [1.0353, 1.0424] | 0.0687 | 0.0916 | 271711 | 0.0006 | 1.0000 |
| 7 | Optuna CMA-ES (Tchebycheff decomposition) | 1.0328 [1.0316, 1.0344] | 0.0705 | 0.0467 | 469391 | 0.0006 | 1.0000 |
| 8 | Hybrid CMA-ES + Metropolis Simulated Annealing | 1.0236 [1.0228, 1.0255] | 0.0774 | 0.0438 | 250977 | 0.0014 | 0.9000 |
| 9 | Greedy Heuristic Baseline | 1.0214 [1.0214, 1.0214] | 0.0940 | 0.0030 | 266 | n/a | n/a |
| 10 | Hybrid Quantum-Inspired Circular Memetic (HQ-CCMO) | 0.9739 [0.9704, 0.9758] | 0.1088 | 0.0869 | 1375 | 0.0006 | 0.0000 |
| 11 | Quantum-Inspired Evolutionary Algorithm (QIEA) | 0.9681 [0.9594, 0.9749] | 0.0975 | 0.1416 | 1391 | 0.0006 | 0.0000 |
| 12 | Circular Permutation & Cyclic Coordinate (CCMO) | 0.9539 [0.9539, 0.9539] | 0.1461 | 0.4717 | 1164 | 0.0002 | 0.0000 |

Hybrid GA + Graph Blast-Radius Decomposition has the highest median hypervolume (1.1144, IQR [1.1078, 1.1167]) across 10 independent runs with an identical budget of 3000 evaluations per run. The gap to the runner-up PyMoo Classic NSGA-II (median HV 1.1111) is NOT statistically significant (Holm-adjusted Mann-Whitney p = 0.5461, A12 of runner-up vs best = 0.400).

Kruskal-Wallis across all algorithms: p = 1.946e-19. 8 algorithm(s) have significantly higher HV than the greedy baseline after Holm correction (alpha = 0.05): Hybrid GA + Graph Blast-Radius Decomposition, PyMoo Classic NSGA-II, Hybrid Memetic NSGA-II + Local Search, Hybrid Optuna MOTPE + NSGA-III Reference Directions, Optuna Multi-Objective TPE (MOTPE), Optuna NSGA-II Sampler, Optuna CMA-ES (Tchebycheff decomposition), Hybrid CMA-ES + Metropolis Simulated Annealing.

## Ablation (HQ-CCMO, one component removed at a time)

| Model | Variant | HV median [Q1, Q3] | ΔHV vs M0 | Holm p vs M0 | A12 vs M0 | Verdict |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| M0 | M0: Full HQ-CCMO | 0.9739 [0.9704, 0.9758] | 0.00% | n/a | n/a | Reference configuration |
| M1 | M1: w/o Quantum exploration | 0.9545 [0.9530, 0.9567] | -1.98% | 0.0012 | 0.0100 | Removing this component significantly LOWERS HV |
| M2 | M2: w/o Circular coordinate descent | 0.9419 [0.9364, 0.9499] | -3.28% | 0.0013 | 0.0200 | Removing this component significantly LOWERS HV |
| M3 | M3: w/o Memetic Pareto local search | 0.9782 [0.9747, 0.9799] | 0.45% | 0.0624 | 0.7900 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M4 | M4: w/o Graph blast-radius guidance | 0.9839 [0.9811, 0.9859] | 1.03% | 0.0023 | 0.9500 | Removing this component significantly RAISES HV |
| M5 | M5: w/o Multi-objective search | 0.9749 [0.9673, 0.9777] | 0.11% | 0.6232 | 0.5700 | No significant HV difference vs M0 (component contribution not demonstrated) |

## Figures

![Hypervolume per optimizer](figures/optimizer_hv.svg)

![Median CPU time per run (log scale)](figures/optimizer_cpu_time.svg)

![Convergence](figures/optimizer_convergence.svg)

![Ablation M0–M5](figures/ablation_hv.svg)


Files: `results.json` (raw service output), `payload.json` (exact input), `tables/*.csv` (blank = not measured).
