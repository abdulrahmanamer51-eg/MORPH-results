# RQ1 — optimizer benchmark and HQ-CCMO ablation — Codec-14f

Problem: round-1 smells of the closed-loop experiment (Defects4J Codec-14f checkout (57 of 90 scanned files exist there; 57 Java files in src/main/java); exported from experiments_compare/codec-replication-anthropic/runs/c001).

| Field | Value |
| :-- | :-- |
| Smells (decision variables) | 307 |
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
| 1 | Hybrid GA + Graph Blast-Radius Decomposition | 1.1234 [1.1216, 1.1251] | 0.0051 | 0.0021 | 2305 | 0.0006 | 1.0000 |
| 2 | PyMoo Classic NSGA-II | 1.1163 [1.1127, 1.1201] | 0.0098 | 0.0021 | 2250 | 0.0006 | 1.0000 |
| 3 | Hybrid Memetic NSGA-II + Local Search | 1.1150 [1.1105, 1.1192] | 0.0107 | 0.0024 | 2273 | 0.0006 | 1.0000 |
| 4 | Hybrid Optuna MOTPE + NSGA-III Reference Directions | 1.0875 [1.0851, 1.0967] | 0.0289 | 0.0040 | 562125 | 0.1153 | 0.7000 |
| 5 | Greedy Heuristic Baseline | 1.0856 [1.0856, 1.0856] | 0.0414 | 0.0036 | 156 | n/a | n/a |
| 6 | Optuna Multi-Objective TPE (MOTPE) | 1.0820 [1.0805, 1.0829] | 0.0374 | 0.0080 | 3382063 | 0.0006 | 0.0000 |
| 7 | Optuna NSGA-II Sampler | 1.0748 [1.0720, 1.0778] | 0.0571 | 0.0771 | 174969 | 0.0006 | 0.0000 |
| 8 | Optuna CMA-ES (Tchebycheff decomposition) | 1.0683 [1.0654, 1.0696] | 0.0484 | 0.0381 | 87844 | 0.0006 | 0.0000 |
| 9 | Hybrid CMA-ES + Metropolis Simulated Annealing | 1.0607 [1.0559, 1.0630] | 0.0544 | 0.0391 | 46664 | 0.0006 | 0.0000 |
| 10 | Quantum-Inspired Evolutionary Algorithm (QIEA) | 1.0330 [1.0312, 1.0356] | 0.0870 | 0.1065 | 1336 | 0.0006 | 0.0000 |
| 11 | Hybrid Quantum-Inspired Circular Memetic (HQ-CCMO) | 1.0189 [1.0097, 1.0207] | 0.0977 | 0.0851 | 1445 | 0.0006 | 0.0000 |
| 12 | Circular Permutation & Cyclic Coordinate (CCMO) | 0.9178 [0.9178, 0.9178] | 0.1707 | 0.3860 | 1234 | 0.0002 | 0.0000 |

Hybrid GA + Graph Blast-Radius Decomposition has the highest median hypervolume (1.1234, IQR [1.1216, 1.1251]) across 10 independent runs with an identical budget of 3000 evaluations per run. The gap to the runner-up PyMoo Classic NSGA-II (median HV 1.1163) is statistically significant (Holm-adjusted Mann-Whitney p = 0.005795, A12 of runner-up vs best = 0.130).

Kruskal-Wallis across all algorithms: p = 9.825e-20. 3 algorithm(s) have significantly higher HV than the greedy baseline after Holm correction (alpha = 0.05): Hybrid GA + Graph Blast-Radius Decomposition, PyMoo Classic NSGA-II, Hybrid Memetic NSGA-II + Local Search.

## Ablation (HQ-CCMO, one component removed at a time)

| Model | Variant | HV median [Q1, Q3] | ΔHV vs M0 | Holm p vs M0 | A12 vs M0 | Verdict |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| M0 | M0: Full HQ-CCMO | 1.0189 [1.0097, 1.0207] | 0.00% | n/a | n/a | Reference configuration |
| M1 | M1: w/o Quantum exploration | 1.0021 [0.9990, 1.0028] | -1.65% | 0.0022 | 0.0300 | Removing this component significantly LOWERS HV |
| M2 | M2: w/o Circular coordinate descent | 1.0210 [1.0163, 1.0236] | 0.20% | 0.2809 | 0.7000 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M3 | M3: w/o Memetic Pareto local search | 1.0226 [1.0195, 1.0239] | 0.35% | 0.1921 | 0.7500 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M4 | M4: w/o Graph blast-radius guidance | 1.0147 [1.0100, 1.0196] | -0.42% | 0.6776 | 0.4400 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M5 | M5: w/o Multi-objective search | 0.9941 [0.9865, 1.0028] | -2.43% | 0.0023 | 0.0400 | Removing this component significantly LOWERS HV |

## Figures

![Hypervolume per optimizer](figures/optimizer_hv.svg)

![Median CPU time per run (log scale)](figures/optimizer_cpu_time.svg)

![Convergence](figures/optimizer_convergence.svg)

![Ablation M0–M5](figures/ablation_hv.svg)


Files: `results.json` (raw service output), `payload.json` (exact input), `tables/*.csv` (blank = not measured).
