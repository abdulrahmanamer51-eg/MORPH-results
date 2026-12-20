# RQ1 — optimizer benchmark and HQ-CCMO ablation — Lang-5f

Problem: round-1 smells of the closed-loop experiment (n/a; exported from experiments_out/lang-thesis-gpu/runs/c031).

| Field | Value |
| :-- | :-- |
| Smells (decision variables) | 684 |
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
| 1 | Hybrid GA + Graph Blast-Radius Decomposition | 1.0957 [1.0940, 1.0963] | 0.0042 | 0.0020 | 2375 | 0.0006 | 1.0000 |
| 2 | Greedy Heuristic Baseline | 1.0802 [1.0802, 1.0802] | 0.0180 | 0.0021 | 438 | n/a | n/a |
| 3 | PyMoo Classic NSGA-II | 1.0738 [1.0710, 1.0760] | 0.0231 | 0.0024 | 2172 | 0.0006 | 0.0000 |
| 4 | Hybrid Memetic NSGA-II + Local Search | 1.0714 [1.0689, 1.0732] | 0.0250 | 0.0027 | 2344 | 0.0006 | 0.0000 |
| 5 | Hybrid Optuna MOTPE + NSGA-III Reference Directions | 1.0569 [1.0563, 1.0577] | 0.0365 | 0.0034 | 1188641 | 0.0006 | 0.0000 |
| 6 | Optuna Multi-Objective TPE (MOTPE) | 1.0553 [1.0544, 1.0558] | 0.0385 | 0.0082 | 7456867 | 0.0006 | 0.0000 |
| 7 | Optuna CMA-ES (Tchebycheff decomposition) | 1.0297 [1.0274, 1.0309] | 0.0586 | 0.0498 | 1086594 | 0.0006 | 0.0000 |
| 8 | Hybrid CMA-ES + Metropolis Simulated Annealing | 1.0231 [1.0215, 1.0262] | 0.0636 | 0.0511 | 535492 | 0.0006 | 0.0000 |
| 9 | Optuna NSGA-II Sampler | 1.0211 [1.0158, 1.0242] | 0.0615 | 0.0851 | 372367 | 0.0006 | 0.0000 |
| 10 | Quantum-Inspired Evolutionary Algorithm (QIEA) | 0.9700 [0.9558, 0.9781] | 0.0862 | 0.1412 | 1391 | 0.0006 | 0.0000 |
| 11 | Hybrid Quantum-Inspired Circular Memetic (HQ-CCMO) | 0.9563 [0.9541, 0.9656] | 0.0939 | 0.1018 | 1375 | 0.0006 | 0.0000 |
| 12 | Circular Permutation & Cyclic Coordinate (CCMO) | 0.5336 [0.5336, 0.5336] | 0.3513 | 0.0000 | 1133 | 0.0002 | 0.0000 |

Hybrid GA + Graph Blast-Radius Decomposition has the highest median hypervolume (1.0957, IQR [1.0940, 1.0963]) across 10 independent runs with an identical budget of 3000 evaluations per run. The gap to the runner-up Greedy Heuristic Baseline (median HV 1.0802) is statistically significant (Holm-adjusted Mann-Whitney p = 0.0007025, A12 of runner-up vs best = 0.000).

Kruskal-Wallis across all algorithms: p = 7.615e-20. 1 algorithm(s) have significantly higher HV than the greedy baseline after Holm correction (alpha = 0.05): Hybrid GA + Graph Blast-Radius Decomposition.

## Ablation (HQ-CCMO, one component removed at a time)

| Model | Variant | HV median [Q1, Q3] | ΔHV vs M0 | Holm p vs M0 | A12 vs M0 | Verdict |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| M0 | M0: Full HQ-CCMO | 0.9563 [0.9541, 0.9656] | 0.00% | n/a | n/a | Reference configuration |
| M1 | M1: w/o Quantum exploration | 0.9292 [0.9271, 0.9334] | -2.83% | 0.0016 | 0.0200 | Removing this component significantly LOWERS HV |
| M2 | M2: w/o Circular coordinate descent | 0.9557 [0.9445, 0.9638] | -0.06% | 1.0000 | 0.4400 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M3 | M3: w/o Memetic Pareto local search | 0.9652 [0.9605, 0.9707] | 0.93% | 0.3637 | 0.7100 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M4 | M4: w/o Graph blast-radius guidance | 0.9782 [0.9755, 0.9828] | 2.29% | 0.0113 | 0.9000 | Removing this component significantly RAISES HV |
| M5 | M5: w/o Multi-objective search | 0.9609 [0.9569, 0.9626] | 0.48% | 1.0000 | 0.5400 | No significant HV difference vs M0 (component contribution not demonstrated) |

## Figures

![Hypervolume per optimizer](figures/optimizer_hv.svg)

![Median CPU time per run (log scale)](figures/optimizer_cpu_time.svg)

![Convergence](figures/optimizer_convergence.svg)

![Ablation M0–M5](figures/ablation_hv.svg)


Files: `results.json` (raw service output), `payload.json` (exact input), `tables/*.csv` (blank = not measured).
