# RQ1 — optimizer benchmark and HQ-CCMO ablation — Lang-1f

Problem: round-1 smells of the closed-loop experiment (n/a; exported from experiments_out/lang-thesis-gpu/runs/c001).

| Field | Value |
| :-- | :-- |
| Smells (decision variables) | 676 |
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
| 1 | Hybrid GA + Graph Blast-Radius Decomposition | 1.0956 [1.0925, 1.0959] | 0.0031 | 0.0021 | 2844 | 0.0006 | 1.0000 |
| 2 | Greedy Heuristic Baseline | 1.0813 [1.0813, 1.0813] | 0.0164 | 0.0021 | 313 | n/a | n/a |
| 3 | PyMoo Classic NSGA-II | 1.0733 [1.0703, 1.0778] | 0.0234 | 0.0023 | 1336 | 0.0006 | 0.0000 |
| 4 | Hybrid Memetic NSGA-II + Local Search | 1.0705 [1.0668, 1.0765] | 0.0252 | 0.0026 | 2281 | 0.0006 | 0.0000 |
| 5 | Hybrid Optuna MOTPE + NSGA-III Reference Directions | 1.0581 [1.0566, 1.0593] | 0.0368 | 0.0033 | 1360445 | 0.0006 | 0.0000 |
| 6 | Optuna Multi-Objective TPE (MOTPE) | 1.0550 [1.0545, 1.0556] | 0.0392 | 0.0085 | 8122305 | 0.0006 | 0.0000 |
| 7 | Optuna CMA-ES (Tchebycheff decomposition) | 1.0344 [1.0331, 1.0363] | 0.0540 | 0.0468 | 839250 | 0.0006 | 0.0000 |
| 8 | Hybrid CMA-ES + Metropolis Simulated Annealing | 1.0263 [1.0259, 1.0274] | 0.0603 | 0.0490 | 598313 | 0.0006 | 0.0000 |
| 9 | Optuna NSGA-II Sampler | 1.0194 [1.0164, 1.0233] | 0.0575 | 0.0824 | 348922 | 0.0006 | 0.0000 |
| 10 | Quantum-Inspired Evolutionary Algorithm (QIEA) | 0.9782 [0.9731, 0.9858] | 0.0788 | 0.1376 | 1281 | 0.0006 | 0.0000 |
| 11 | Hybrid Quantum-Inspired Circular Memetic (HQ-CCMO) | 0.9741 [0.9708, 0.9803] | 0.0879 | 0.0931 | 1250 | 0.0006 | 0.0000 |
| 12 | Circular Permutation & Cyclic Coordinate (CCMO) | 0.7577 [0.7577, 0.7577] | 0.2456 | 0.0000 | 1055 | 0.0002 | 0.0000 |

Hybrid GA + Graph Blast-Radius Decomposition has the highest median hypervolume (1.0956, IQR [1.0925, 1.0959]) across 10 independent runs with an identical budget of 3000 evaluations per run. The gap to the runner-up Greedy Heuristic Baseline (median HV 1.0813) is statistically significant (Holm-adjusted Mann-Whitney p = 0.0007025, A12 of runner-up vs best = 0.000).

Kruskal-Wallis across all algorithms: p = 6.325e-20. 1 algorithm(s) have significantly higher HV than the greedy baseline after Holm correction (alpha = 0.05): Hybrid GA + Graph Blast-Radius Decomposition.

## Ablation (HQ-CCMO, one component removed at a time)

| Model | Variant | HV median [Q1, Q3] | ΔHV vs M0 | Holm p vs M0 | A12 vs M0 | Verdict |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| M0 | M0: Full HQ-CCMO | 0.9741 [0.9708, 0.9803] | 0.00% | n/a | n/a | Reference configuration |
| M1 | M1: w/o Quantum exploration | 0.9569 [0.9526, 0.9583] | -1.76% | 0.0022 | 0.0300 | Removing this component significantly LOWERS HV |
| M2 | M2: w/o Circular coordinate descent | 0.9604 [0.9530, 0.9758] | -1.40% | 0.1859 | 0.3200 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M3 | M3: w/o Memetic Pareto local search | 0.9837 [0.9754, 0.9901] | 0.99% | 0.1129 | 0.7800 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M4 | M4: w/o Graph blast-radius guidance | 0.9827 [0.9752, 0.9860] | 0.88% | 0.1280 | 0.7500 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M5 | M5: w/o Multi-objective search | 0.9606 [0.9566, 0.9642] | -1.38% | 0.0144 | 0.1100 | Removing this component significantly LOWERS HV |

## Figures

![Hypervolume per optimizer](figures/optimizer_hv.svg)

![Median CPU time per run (log scale)](figures/optimizer_cpu_time.svg)

![Convergence](figures/optimizer_convergence.svg)

![Ablation M0–M5](figures/ablation_hv.svg)


Files: `results.json` (raw service output), `payload.json` (exact input), `tables/*.csv` (blank = not measured).
