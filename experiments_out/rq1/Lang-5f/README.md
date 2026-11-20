# RQ1 — optimizer benchmark and HQ-CCMO ablation — Lang-5f

Problem: round-1 smells of the closed-loop experiment (Defects4J Lang-5f checkout (107 of 264 scanned files exist there, + 1 checkout-only files; 108 Java files in src/main/java); exported from experiments_out/lang-thesis-gpu/runs/c031).

| Field | Value |
| :-- | :-- |
| Smells (decision variables) | 684 |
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
| 1 | Hybrid GA + Graph Blast-Radius Decomposition | 1.0883 [1.0804, 1.0956] | 0.0082 | 0.0021 | 531 | 0.0000 | 1.0000 |
| 2 | PyMoo Classic NSGA-II | 1.0748 [1.0707, 1.0772] | 0.0252 | 0.0019 | 539 | 0.0000 | 1.0000 |
| 3 | Hybrid Memetic NSGA-II + Local Search | 1.0722 [1.0674, 1.0760] | 0.0263 | 0.0021 | 438 | 0.0000 | 1.0000 |
| 4 | Optuna Multi-Objective TPE (MOTPE) | 1.0078 [1.0018, 1.0149] | 0.0713 | 0.0108 | 1719891 | 0.0000 | 1.0000 |
| 5 | Hybrid Optuna MOTPE + NSGA-III Reference Directions | 1.0074 [0.9989, 1.0134] | 0.0726 | 0.0056 | 262477 | 0.0000 | 1.0000 |
| 6 | Hybrid Quantum-Inspired Circular Memetic (HQ-CCMO) | 0.9993 [0.9956, 1.0033] | 0.0894 | 0.1190 | 219 | 0.0000 | 1.0000 |
| 7 | Optuna NSGA-II Sampler | 0.9685 [0.9619, 0.9875] | 0.0722 | 0.0862 | 84680 | 0.0000 | 1.0000 |
| 8 | Optuna CMA-ES (Tchebycheff decomposition) | 0.9529 [0.9473, 0.9568] | 0.0994 | 0.0557 | 247539 | 0.0000 | 1.0000 |
| 9 | Hybrid CMA-ES + Metropolis Simulated Annealing | 0.9350 [0.9293, 0.9394] | 0.1070 | 0.0613 | 127086 | 0.0000 | 1.0000 |
| 10 | Circular Permutation & Cyclic Coordinate (CCMO) | 0.9160 [0.9160, 0.9160] | 0.1450 | 0.0000 | 195 | 0.0000 | 1.0000 |
| 11 | Greedy Heuristic Baseline | 0.9106 [0.9106, 0.9106] | 0.1590 | 0.0028 | 94 | n/a | n/a |
| 12 | Quantum-Inspired Evolutionary Algorithm (QIEA) | 0.8784 [0.8666, 0.8865] | 0.1048 | 0.1594 | 234 | 0.0000 | 0.0333 |

Hybrid GA + Graph Blast-Radius Decomposition has the highest median hypervolume (1.0883, IQR [1.0804, 1.0956]) across 30 independent runs with an identical budget of 3000 evaluations per run. The gap to the runner-up PyMoo Classic NSGA-II (median HV 1.0748) is statistically significant (Holm-adjusted Mann-Whitney p = 3.368e-05, A12 of runner-up vs best = 0.188).

Kruskal-Wallis across all algorithms: p = 1.168e-67. 10 algorithm(s) have significantly higher HV than the greedy baseline after Holm correction (alpha = 0.05): Hybrid GA + Graph Blast-Radius Decomposition, PyMoo Classic NSGA-II, Hybrid Memetic NSGA-II + Local Search, Optuna Multi-Objective TPE (MOTPE), Hybrid Optuna MOTPE + NSGA-III Reference Directions, Hybrid Quantum-Inspired Circular Memetic (HQ-CCMO), Optuna NSGA-II Sampler, Optuna CMA-ES (Tchebycheff decomposition), Hybrid CMA-ES + Metropolis Simulated Annealing, Circular Permutation & Cyclic Coordinate (CCMO).

## Ablation (HQ-CCMO, one component removed at a time)

| Model | Variant | HV median [Q1, Q3] | ΔHV vs M0 | Holm p vs M0 | A12 vs M0 | Verdict |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| M0 | M0: Full HQ-CCMO | 0.9993 [0.9956, 1.0033] | 0.00% | n/a | n/a | Reference configuration |
| M1 | M1: w/o Quantum exploration | 0.9938 [0.9887, 0.9997] | -0.55% | 0.0234 | 0.3100 | Removing this component significantly LOWERS HV |
| M2 | M2: w/o Circular coordinate descent | 0.8551 [0.8392, 0.8639] | -14.43% | 0.0000 | 0.0000 | Removing this component significantly LOWERS HV |
| M3 | M3: w/o Memetic Pareto local search | 1.0017 [0.9986, 1.0064] | 0.24% | 0.3042 | 0.5778 | No significant HV difference vs M0 (component contribution not demonstrated) |
| M4 | M4: w/o Graph blast-radius guidance | 0.9286 [0.9218, 0.9363] | -7.08% | 0.0000 | 0.0000 | Removing this component significantly LOWERS HV |
| M5 | M5: w/o Multi-objective search | 0.8205 [0.8144, 0.8270] | -17.89% | 0.0000 | 0.0000 | Removing this component significantly LOWERS HV |

## Figures

![Hypervolume per optimizer](figures/optimizer_hv.svg)

![Median CPU time per run (log scale)](figures/optimizer_cpu_time.svg)

![Convergence](figures/optimizer_convergence.svg)

![Ablation M0–M5](figures/ablation_hv.svg)


Files: `results.json` (raw service output), `payload.json` (exact input), `tables/*.csv` (blank = not measured).
