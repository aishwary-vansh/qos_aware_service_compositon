# Results on Real QoS Data: QWS 2.0 and WS-DREAM

All numbers come from `results/qws/tables/` and `results/wsdream/tables/`. Those tables
are built from the per-run files in `results/<dataset>/raw/`. Every setting uses 30
instances with fixed seeds (150 in E8), and every instance is also solved exactly with
the MILP.

The study enforces **two** end-to-end constraints: latency and reliability. Cost, which
Topic 27 names, is not modelled, because neither dataset records a price (see §5).

To reproduce everything (about 2 minutes per dataset):

```bash
python scripts/download_data.py
```

```bash
python experiments/run_experiments.py --dataset qws
```

```bash
python experiments/run_experiments.py --dataset wsdream
```

```bash
python experiments/make_figures.py --dataset qws
```

```bash
python experiments/make_figures.py --dataset wsdream
```

The whole-dataset experiment (E7) has its own script, which takes about 1 minute per dataset:

```bash
python experiments/run_full_dataset.py --dataset qws
```

```bash
python experiments/run_full_dataset.py --dataset wsdream
```

## 1. Data

| | QWS 2.0 | WS-DREAM (dataset 1) |
|---|---|---|
| Services used | 2,507 (none dropped) | 5,577 (248 dropped: valid for under 50 % of users) |
| Latency | Response Time, measured (ms) | Response time seen by one user, measured (ms) |
| Reliability | Reliability column, measured (0.33–0.89) | Share of 339 users with a valid call (0.50–1.00) |

**Do the attributes conflict?** Across all services, latency and reliability are only
weakly related (Spearman ρ = −0.06 on QWS, −0.22 on WS-DREAM; slower services are
slightly less reliable). Within one task, though, the fastest candidate is not the most
reliable one in 98 % of tasks on QWS and 94 % on WS-DREAM (N = 10, M = 20, 30
instances). So the two constraints do pull against each other near the limit.

**Instances.** N × M distinct services are drawn without replacement and split at random
into N tasks. Neither dataset labels services by function, so the split cannot follow
functions. On WS-DREAM, each instance is built for one random user, using only the
services that user observed successfully.

**Feasibility limit.** For N = 10 and M = 20, the critical tightness τ\* averaged 0.963
on QWS (range 0.942–0.975) and 0.993 on WS-DREAM (range 0.987–0.997). All 30 instances
were solvable at every absolute level up to τ = 0.9 on both datasets. The constraints
therefore bind only at very high tightness, which is why the main experiments use
relative tightness ρ = τ / τ\*.

## 2. Did we solve Problem Statement 27?

| Requirement in the problem statement | Where it is met |
|---|---|
| Composite services must satisfy multiple QoS constraints simultaneously | Latency and reliability are hard end-to-end limits enforced together |
| Latency + cost + reliability (research gap) | **Partly:** latency and reliability only; cost is not modelled because neither dataset has a price |
| Model candidate services with QoS vectors | Every candidate is a real service with a (latency, reliability) vector from QWS 2.0 or WS-DREAM |
| Implement a greedy composer | Greedy-Local (baseline) and Greedy-Repair (`qos/composers/greedy.py`) |
| Implement a GA-based composer | GA with Deb's rules or penalty, and a GA+Greedy hybrid (`qos/composers/ga.py`) |
| Compare success rate under different constraint tightness | E1 (absolute τ and relative ρ), E4, E5, E8 below |
| Compare solution quality under different constraint tightness | Gap to the exact MILP optimum, E1 to E3 and E7 below |
| Tool: custom Java/Python model | Python model, 71 unit tests |

Every element of the proposed solution is implemented and evaluated on two real QoS
datasets, with one stated deviation: **cost is not modelled.** The report says so in its
threats to validity. WS-DREAM reliability is an observed success ratio, used as a proxy.

## 3. Results

### E1: Success rate vs relative tightness (N = 10, M = 20)

| ρ | QWS: Greedy-Local / Greedy-Repair / GA / GA+Greedy / Random | WS-DREAM: same order |
|---|---|---|
| 0.50–0.85 | 1.00 / 1.00 / 1.00 / 1.00 / 1.00 | 1.00 / 1.00 / 1.00 / 1.00 / 1.00 |
| 0.90 | 1.00 / 1.00 / 1.00 / 1.00 / 0.87 | 1.00 / 1.00 / 1.00 / 1.00 / 1.00 |
| 0.95 | 1.00 / 1.00 / 1.00 / 1.00 / 0.03 | 1.00 / 1.00 / 1.00 / 1.00 / 0.97 |
| 0.98 | 1.00 / 1.00 / 1.00 / 1.00 / 0.00 | 1.00 / 1.00 / 1.00 / 1.00 / 0.60 |
| **1.00** | 0.03 / **0.90** / **0.87** / **0.97** / 0.00 | 0.27 / **1.00** / **1.00** / **1.00** / 0.00 |

- **Greedy-Local** (best service per task) meets both limits up to ρ = 0.98 and fails
  only at ρ = 1.
- **Random search** collapses from ρ = 0.95 on QWS. On WS-DREAM it falls to 60 % at
  ρ = 0.98 and 0 % at ρ = 1.
- **Greedy-Repair, the GA and GA+Greedy** stay at 100 % up to ρ = 0.98 on both datasets.
- **At the feasibility limit (ρ = 1)** the differences on 30 instances rest on one to
  four instances and are not significant.

### E1: Solution quality

Mean optimality gap (%) over successful runs:

| ρ | QWS: Greedy-Repair / GA / GA+Greedy / Random | WS-DREAM |
|---|---|---|
| ≤ 0.90 | 0.000 / 0.000 / 0.000 / 6.5–6.6 | 0.000 / 0.000 / 0.000 / 1.9 |
| 0.95 | 0.000 / 0.000 / 0.000 / 4.7 | 0.000 / 0.000 / 0.000 / 1.7 |
| 0.98 | 0.000 / 0.000 / 0.000 / – | 0.000 / 0.000 / 0.000 / 1.4 |

With two constraints, the three main composers return the optimum (mean gap below
0.001 %) whenever they succeed up to ρ = 0.98.

Paired Wilcoxon signed-rank tests on normalised quality at ρ = 1 (ties dropped, not
corrected for multiple comparisons; "–" means too few non-tied pairs to test):

| Comparison | QWS | WS-DREAM |
|---|---|---|
| GA+Greedy vs Greedy-Repair | better on 2, worse on 0; – | 1 vs 0; – |
| GA vs Greedy-Repair | 1 vs 4; p = 0.44 | 0 vs 1; – |
| λ = 1 vs GA (Deb) | 5 vs 1; p = 0.25 | 2 vs 1; – |

### E1: Runtime per instance (N = 10, M = 20)

Range of the mean wall-clock time over all ρ levels, measured with 10 parallel workers
(see Limitations):

| Composer | QWS | WS-DREAM |
|---|---|---|
| Greedy-Local | 0.1–0.2 ms | 0.1 ms |
| Greedy-Repair | 0.2–0.3 ms | 0.2–0.3 ms |
| Random (30,000 samples) | 8–9 ms | 8–9 ms |
| MILP (exact) | 4.5–10.5 ms | 5.2–8.1 ms |
| GA+Greedy | 19–21 ms | 20–21 ms |
| GA | 27–30 ms | 28–32 ms |

### E2/E3: Scalability at ρ = 0.95

- **Success.** Greedy-Repair, the GA and GA+Greedy keep 100 % success for
  N ∈ {5, 10, 20, 40} and M ∈ {10, 20, 50, 100} on both datasets. So does Greedy-Local
  at this tightness.
  - Random fails for N ≥ 20 on QWS (7 % at N = 10). On WS-DREAM it falls to 53 % at
    N = 40.
- **Quality.** Greedy-Repair and GA+Greedy stay at the optimum. The GA's mean gap is at
  most 0.002 %.
- **Runtime at N = 40:**

| Composer | QWS | WS-DREAM |
|---|---|---|
| Greedy-Repair | 0.2 ms | 0.2 ms |
| MILP | 23 ms | 18 ms |
| GA+Greedy | 27 ms | 28 ms |
| GA | 85 ms | 97 ms |

### E4: Single constraints vs both together

Each subset's own critical tightness τ\*_S, found by bisection with the MILP
(`E4_critical`):

| Subset | QWS τ\*_S mean | WS-DREAM τ\*_S mean |
|---|---|---|
| Latency only | 1.000 | 1.000 |
| Reliability only | 1.000 | 1.000 |
| Latency + reliability | **0.963** | **0.993** |

A single attribute never binds: picking each task's own best service attains that
attribute's best aggregate. Only the combination limits feasibility.

Success at the joint limit (1.0 × τ\*):

| | Greedy-Local | Greedy-Repair | GA | GA+Greedy |
|---|---|---|---|---|
| QWS, latency only | 13 % | 100 % | 100 % | 100 % |
| QWS, reliability only | 90 % | 100 % | 100 % | 100 % |
| QWS, both | 3 % | 90 % | 87 % | 97 % |
| WS-DREAM, latency only | 30 % | 100 % | 100 % | 100 % |
| WS-DREAM, reliability only | 97 % | 100 % | 100 % | 100 % |
| WS-DREAM, both | 27 % | 100 % | 100 % | 100 % |

Greedy-Local fails mainly on latency in both datasets: 90 % of its failures with both
constraints break the latency limit on QWS, and 95 % on WS-DREAM.

### E5: GA constraint handling at ρ = 1

| | Deb's rules | Penalty λ = 1 | λ = 10 | λ = 100 | GA+Greedy |
|---|---|---|---|---|---|
| QWS success | 0.87 | 0.93 | 0.87 | 0.90 | **0.97** |
| WS-DREAM success | 1.00 | 1.00 | 0.97 | 0.97 | 1.00 |

At ρ = 0.90 and 0.95, all variants reach 100 %. At the limit, the differences lie within
the ±16 pp interval of 30 runs. Over the 150 instances of E8 at ρ = 1, λ = 1 leads Deb's
rules on QWS (95 % against 88 %, 21 vs 8 better instances, p = 0.009) but not on
WS-DREAM (97 % against 96 %, p = 0.30). Deb's rules therefore remain the default.

### E8: The 150-instance sweep at the feasibility edge

The band ρ ∈ {0.98, 0.99, 1.0} repeated over 150 instances (`--limit-runs 150`,
`E8_limit`):

| ρ | QWS: Greedy-Local / Greedy-Repair / GA / λ=1 / GA+Greedy / Random | WS-DREAM: same order |
|---|---|---|
| 0.98 | 0.90 / 1.00 / 1.00 / 1.00 / 1.00 / 0.00 | 1.00 / 1.00 / 1.00 / 1.00 / 1.00 / 0.59 |
| 0.99 | 0.60 / 1.00 / 1.00 / 1.00 / 1.00 / 0.00 | 1.00 / 1.00 / 1.00 / 1.00 / 1.00 / 0.06 |
| **1.00** | 0.11 / **0.84** / **0.88** / **0.95** / **0.90** / 0.00 | 0.38 / **1.00** / **0.96** / **0.97** / **1.00** / 0.00 |

Paired Wilcoxon tests on normalised quality at ρ = 1 (150 paired instances):

| Comparison | QWS | WS-DREAM |
|---|---|---|
| λ=1 vs GA | 21 vs 8 better; p = 0.009 | 11 vs 6; p = 0.30 |
| GA vs Greedy-Repair | 18 vs 17; p = 0.33 | 1 vs 10; p = 0.003 (Greedy-Repair better) |
| GA+Greedy vs Greedy-Repair | 10 vs 0; p = 0.002 | 2 vs 0; – |

### E9: Skewed utility weights (ρ ∈ {0.95, 1.0})

One weight raised to 0.7, the other 0.3, on the same 30 instances as E1. Success at ρ = 1:

| Weights | QWS: GR / GA / G+G | WS-DREAM: GR / GA / G+G |
|---|---|---|
| w_L = .7 | 0.83 / 0.87 / 0.97 | 1.00 / 1.00 / 1.00 |
| w_R = .7 | 0.90 / 0.87 / 0.97 | 0.97 / 1.00 / 1.00 |
| (equal, E1) | 0.90 / 0.87 / 0.97 | 1.00 / 1.00 / 1.00 |

Greedy-Repair's success at the limit moves by up to 7 pp, because repair follows the
utility, not the constraints. GA+Greedy and the GA do not change. All mean gaps stay
below 0.04 %. At ρ = 0.95 every core composer succeeds on every instance.

### E6: GA convergence (N = 20, M = 30, ρ = 0.95)

| Generation | 10 | 25 | 50 | 100 | 300 |
|---|---|---|---|---|---|
| QWS: runs with a feasible solution | 10 % | 100 % | 100 % | 100 % | 100 % |
| QWS: mean U/U\* | 0.096 | 0.981 | 0.995 | 0.9995 | 1.0000 |
| WS-DREAM: runs with a feasible solution | 100 % | 100 % | 100 % | 100 % | 100 % |
| WS-DREAM: mean U/U\* | 0.987 | 0.996 | 0.9985 | 0.9997 | 1.0000 |
| GA+Greedy (both): mean U/U\* | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |

### E7: Whole-dataset instances

Each instance puts almost the whole dataset into one composition problem: 2,500 of the
2,507 QWS services, or 5,500 of the 5,577 WS-DREAM services observed by one user. There
are 30 random task splits per shape at ρ ∈ {0.90, 0.95, 0.98, 1.0}, which is 240
instances per dataset. Tables: `results/<dataset>/tables/E7_full_summary.md`.

| Shape | Compositions | τ\* mean (range) |
|---|---|---|
| QWS 10 × 250 | about 10^24 | 0.981 (0.977–0.986) |
| QWS 50 × 50 | about 10^85 | 0.976 (0.974–0.978) |
| WS-DREAM 10 × 550 | about 10^27 | 0.999 (0.998–1.000) |
| WS-DREAM 50 × 110 | about 10^102 | 0.998 (0.997–0.999) |

Success rate at the feasibility limit (ρ = 1):

| Shape | Greedy-Repair | GA | GA+Greedy | Greedy-Local | Random |
|---|---|---|---|---|---|
| QWS 10 × 250 | 0.90 | 0.20 | 0.93 | 0.00 | 0.00 |
| QWS 50 × 50 | 0.83 | 0.00 | 0.83 | 0.00 | 0.00 |
| WS-DREAM 10 × 550 | 1.00 | 0.83 | 1.00 | 0.97 | 0.00 |
| WS-DREAM 50 × 110 | 1.00 | 0.40 | 1.00 | 0.70 | 0.00 |

**At ρ ≤ 0.98:**
- Greedy-Repair, GA+Greedy and Greedy-Local succeed in 100 % of instances; Greedy-Repair
  and GA+Greedy return the optimum.
- The GA also succeeds in 100 %, with a mean gap of at most 0.17 % (QWS) and 0.06 %
  (WS-DREAM).
- Random fails on QWS; on WS-DREAM 50 × 110 it falls to 43 % at ρ = 0.98.

**Mean runtime per instance:**

| Composer | QWS | WS-DREAM |
|---|---|---|
| Greedy-Repair | 0.2–1.4 ms | 0.2–0.5 ms |
| GA+Greedy | 24–39 ms | 21–38 ms |
| GA | 75–144 ms | 78–143 ms |
| MILP (exact) | 38–62 ms; slowest single solve 0.19 s | 64–111 ms; slowest 0.14 s |

**The MILP solved all 480 instances to optimality,** within HiGHS's default 0.01 % gap.
There are two reasons:
- **Only 2 QoS constraints link the tasks.** A basic solution of the LP relaxation then
  leaves at most 2 tasks split between candidates, so the solver needs very little
  branching.
- **Its "optimum" is within 0.01 % of the true optimum.** In 10 of 2,400 E7 composer
  runs (and 3 of 19,320 runs in the other experiments), a heuristic found a composition
  up to 0.0055 % better than the MILP's.

## 4. Main findings

1. **Combining the constraints is the source of difficulty.** No single constraint binds
   (its critical tightness is 1 by construction); the joint limit is 0.963 on QWS and
   0.993 on WS-DREAM (E4).
2. **With two constraints the problem is much easier than with three.** Every core
   composer is optimal up to ρ = 0.98, and on WS-DREAM Greedy-Repair and GA+Greedy solve
   every instance even at ρ = 1. The composers differ only at the exact limit on QWS.
3. **Greedy-Repair is the fastest optimal composer.** It takes 0.2–0.3 ms and reaches
   84 % (QWS) and 100 % (WS-DREAM) success at ρ = 1 over 150 instances.
4. **The plain GA does not beat Greedy-Repair.** At ρ = 1 it is not significantly
   better on QWS (p = 0.33) and is worse on WS-DREAM (p = 0.003), at about 100 times the
   runtime. On whole datasets (E7) its fixed budget is too small: 0–20 % on QWS and
   40–83 % on WS-DREAM at ρ = 1.
5. **GA+Greedy is the best default.** It never does worse than its greedy seed, reaches
   90–100 % at the limit, and beats Greedy-Repair on QWS (p = 0.002).
6. **Naive methods fail only at the edge.** Greedy-Local works up to ρ = 0.98 and fails
   at ρ = 1; Random collapses from ρ = 0.95 on QWS.
7. **Exact solving is practical for two QoS constraints, even on whole datasets.** The
   MILP was optimal in every instance, at most 0.19 s with up to 5,500 binary variables
   (E7). The case for heuristics is speed and settings a linear model cannot handle,
   not that the exact solver is too slow.

## 5. Limitations

- **Cost is not modelled.** Topic 27 names latency, cost and reliability. Neither
  dataset records a price; an earlier version used AWS EC2 prices by throughput tier as
  a proxy, which was removed (commit `b7591b2`).
- **WS-DREAM reliability is a proxy:** the share of users whose call returned a valid
  measurement.
- **Task grouping is random,** because the datasets do not label service functions.
- **Only sequential workflows** were tested.
- **Runtimes carry some noise:** they were measured with 10 parallel worker processes,
  which contend for CPU; a single-worker re-run of the ρ ≥ 0.95 sweep gave 0.5–0.95
  times the parallel runtimes. Relative comparisons are unaffected; absolute runtimes
  are upper bounds.
- **MILP tolerance:** "optimal" means within HiGHS's default 0.01 % relative gap, so
  reported optimality gaps are accurate to about ±0.01 %.
- **Only two QoS constraints:** with more, the MILP may slow down. This was not tested.
- **The report covers E1–E9 on both datasets** (7 pages, IEEE format).
