# Results: Every Graph Explained

This file explains every graph in the project: what is plotted, how to read it, what it shows,
and why it matters. All numbers come from `results/<dataset>/tables/*.csv` (two constraints:
latency and reliability).

The same graph often appears in up to three places:

- **Slides:** `QoS-Aware Service Composition.pptx`, slide numbers 11–17.
- **Report:** `report/report.pdf`, figure numbers Fig. 1–7.
- **Full result figures:** `results/qws/figures/` and `results/wsdream/figures/` (fig1–fig9).

Each section below lists where its graph appears.

---

## Terms Used in Every Graph

| Term | Meaning |
|---|---|
| **Success rate** | Share of solvable instances where a composer returns a workflow that meets both limits. 100 % = it never failed. |
| **Optimality gap** | (U\* − U) / U\*: how far the composer's utility is below the exact optimum U\*. 0 % = it found the optimum. |
| **τ (absolute tightness)** | Where the limits sit between the worst (τ = 0) and best (τ = 1) possible totals. |
| **τ\* (critical tightness)** | The tightest τ that still has at least one valid workflow, found with the exact solver. |
| **ρ = τ / τ\* (relative tightness)** | ρ = 1 is exactly the edge of feasibility. Every instance with ρ ≤ 1 is solvable. |
| **Core composers** | Greedy-Repair, GA and GA+Greedy: the methods being compared. |
| **Baselines** | Greedy-Local (ignores the limits) and Random (best of 30,000 samples). |
| **Default setting** | N = 10 tasks, M = 20 candidates, 30 instances per point. |

---

## 1. Success vs Absolute Tightness τ

**Where:** `results/<dataset>/figures/fig1_solved_vs_absolute_tightness.png`

**Axes:** x = absolute tightness τ from 0 to 0.9. y = share of instances solved. Grey bars = share of
instances that are solvable at all (from the exact solver).

**How to read:** if a composer's line sits on top of the grey bar, it solves everything that can be
solved.

**What it shows:**
- All 30 instances are solvable at every τ up to 0.9 on both datasets.
- Every composer solves 100 % at every level, except Random, which drops to 23 % at τ = 0.9 on QWS.
- The sweep stops at τ = 0.9, which is below the feasibility edge (τ\* = 0.963 on QWS, 0.993 on
  WS-DREAM), so the hard region is never reached.

**Why it matters:** this is the motivation for relative tightness. A fixed τ is too easy on one
instance and impossible on another, so we measure tightness relative to each instance's own edge
(ρ). The remaining graphs use ρ.

---

## 2. Success Rate vs Relative Tightness ρ (main result)

**Where:** slide 11 · report Fig. 1 · `fig2_success_vs_relative_tightness.png`

**Axes:** x = ρ from 0.5 to 1.0. y = success rate. One line per composer; QWS and WS-DREAM side by
side.

**How to read:** a line at 100 % means the composer never failed at that tightness. Watch where each
line leaves the top.

**What it shows:**

| ρ | Greedy-Local | Greedy-Repair | GA | GA+Greedy | Random |
|---|---|---|---|---|---|
| ≤ 0.85 | 100 / 100 | 100 / 100 | 100 / 100 | 100 / 100 | 100 / 100 |
| 0.95 | 100 / 100 | 100 / 100 | 100 / 100 | 100 / 100 | **3** / 97 |
| 0.98 | 100 / 100 | 100 / 100 | 100 / 100 | 100 / 100 | **0** / 60 |
| **1.00** | **3 / 27** | 90 / 100 | 87 / 100 | **97 / 100** | 0 / 0 |

(success %, QWS / WS-DREAM)

- The three core composers overlap at 100 % up to ρ = 0.98, so their lines sit on top of each other.
- Differences appear only at the feasibility edge, ρ = 1.
- Random collapses early on QWS. Greedy-Local is fine until ρ = 1, then fails almost always on QWS.

**Why it matters:** the problem becomes hard only very close to the limit. Away from it, even
simple methods work.

**Caution:** with 30 instances, one instance = 3.3 percentage points. The ρ = 1 differences
(90 / 87 / 97 %) rest on 1–4 instances and are not significant. Graph 3 fixes this.

---

## 3. Success at the Limit over 150 Instances (E8)

**Where:** slide 12 · report Fig. 3 (`limit_bars.pdf`)

**Axes:** one group of bars per composer. y = success at ρ = 1. Blue = QWS, green = WS-DREAM.

**What it shows:**

| Composer | QWS | WS-DREAM |
|---|---|---|
| Greedy-Local | 11 % | 38 % |
| Greedy-Repair | 84 % | 100 % |
| GA (Deb's rules) | 88 % | 96 % |
| GA, penalty λ = 1 | 95 % | 97 % |
| GA+Greedy | 90 % | 100 % |

At ρ ≤ 0.99, every core composer is at 100 % on both datasets.

Paired tests (same instances, Wilcoxon):

| Comparison | Instances better | p | Verdict |
|---|---|---|---|
| GA+Greedy vs Greedy-Repair, QWS | 10 vs 0 | 0.002 | **Significant**: hybrid better |
| GA vs Greedy-Repair, QWS | 18 vs 17 | 0.33 | Not significant |
| Greedy-Repair vs GA, WS-DREAM | 10 vs 1 | 0.003 | **Significant**: repair better |

**Why it matters:** this is the direct answer to Topic 27's "greedy vs GA" question. The plain GA is
not better than our greedy method. The hybrid, which seeds the GA with the greedy answer, is the most
reliable.

**Why bars here instead of lines:** only one tightness (ρ = 1) is shown, so the bars compare
composers side by side.

---

## 4. Solution Quality: Gap vs ρ and Gap Distribution

**Where:** `fig3_gap_vs_relative_tightness.png` and `fig5_gap_distribution.png`. Numbers are in
report Table IV.

**Axes:**
- **fig3:** x = ρ, y = mean optimality gap (%) over successful runs, with 95 % confidence intervals.
  A point appears only if the composer had at least 5 successes.
- **fig5:** box plots of the gap at ρ = 0.8, 0.9 and 0.95, one box per composer, symlog scale.

**What it shows:**
- Greedy-Repair, GA and GA+Greedy have a gap of 0.000 % at every ρ ≤ 0.98. They return the exact
  optimum.
- Random is the only composer with a visible gap: 6.5 % on QWS, 1.4–1.9 % on WS-DREAM, while it
  still succeeds.
- In fig5 the boxes of the core composers are flat at 0. Random's box sits clearly higher.

**Why it matters:** quality is not where the methods differ; success near the limit and speed are.
Being feasible is the hard part. Once a method is feasible, it is optimal.

---

## 5. Runtime vs ρ

**Where:** `fig4_runtime_vs_relative_tightness.png`. Ranges are in report Table IV.

**Axes:** x = ρ. y = mean runtime per instance (ms, log scale).

**What it shows:** the lines are almost flat. Runtime barely depends on tightness.

| Composer | Runtime (N = 10, M = 20) |
|---|---|
| Greedy-Local | 0.1 ms |
| Greedy-Repair | 0.2–0.3 ms |
| Exact MILP | 4.5–10.5 ms |
| Random | 8–9 ms |
| GA+Greedy | 19–21 ms |
| GA | 26–32 ms |

**Why it matters:** Greedy-Repair is about 100 times faster than the GA for the same quality.

**Caution:** runtimes were measured with 10 parallel workers, so they are upper bounds. A
single-worker re-run gave 0.5–0.95 times these values; the ranking does not change.

---

## 6. Runtime vs Workflow Size (scalability)

**Where:** slide 13 (QWS, linear scale) · report Fig. 4 (`runtime_tasks.pdf`, both datasets, log
scale) · `fig6_scalability.png` (four panels: runtime and gap vs N and vs M)

**Axes:** x = number of tasks N (5, 10, 20, 40) with M = 20, at ρ = 0.95. y = mean runtime (ms).
fig6 also plots against candidates M (10–100) and shows the gap.

**What it shows (QWS):**

| N | Greedy-Repair | MILP | GA+Greedy | GA |
|---|---|---|---|---|
| 5 | 0.2 ms | 5.9 ms | 18.0 ms | 20.5 ms |
| 10 | 0.3 ms | 10.0 ms | 19.1 ms | 28.4 ms |
| 20 | 0.2 ms | 13.5 ms | 21.8 ms | 44.7 ms |
| 40 | 0.2 ms | 23.1 ms | 27.1 ms | **85.4 ms** |

- WS-DREAM shows the same pattern; the GA reaches 97 ms at N = 40.
- All core composers keep 100 % success at every size, and the gap stays ≤ 0.002 %.
- Random fails for N ≥ 20 on QWS.

**How to read slide 13:** the GA line (orange) climbs steeply. The Greedy-Repair line (dark blue)
lies on the x-axis because 0.2 ms is too small to see on a 0–90 ms scale.

**Why it matters:** the GA's cost grows with workflow size; Greedy-Repair's does not. For larger
workflows, repair is the practical choice.

---

## 7. Whole-Dataset Instances (E7)

**Where:** slide 14 · report Fig. 5 (`e7_bars.pdf`)

**Axes:** four groups, one per problem size: QWS 10 × 250 and 50 × 50 (2,500 services); WS-DREAM
10 × 550 and 50 × 110 (5,500 services). Bars = Greedy-Repair, GA and GA+Greedy. y = success at ρ = 1.

**What it shows:**

| Size | Greedy-Repair | GA | GA+Greedy |
|---|---|---|---|
| QWS 10 × 250 | 90 % | 20 % | 93 % |
| QWS 50 × 50 | 83 % | **0 %** | 83 % |
| WS-DREAM 10 × 550 | 100 % | 83 % | 100 % |
| WS-DREAM 50 × 110 | 100 % | **40 %** | 100 % |

- At ρ ≤ 0.98, all three succeed on every instance. Repair and the hybrid are optimal; the GA's mean
  gap is at most 0.17 %.
- The exact MILP solved all 240 instances per dataset optimally, in at most 0.19 s (QWS) and 0.14 s
  (WS-DREAM).

**Why it matters:** with almost the whole dataset in one problem (up to about 10¹⁰² possible
workflows), a GA with a fixed budget collapses at the limit, while repair still works.

**Why the MILP stays fast:** only two constraints link the tasks, so the LP relaxation leaves at
most two tasks fractional. The solver barely needs to search.

---

## 8. Single Constraints vs Both Together

### 8a. Critical tightness per constraint

**Where:** slide 15. The same numbers are in report Table VII.

**Axes:** three groups of bars: latency only, reliability only, both limits. y = mean τ\*, from 0
to 1.

| | Latency only | Reliability only | Both limits |
|---|---|---|---|
| QWS | 1.000 | 1.000 | **0.963** |
| WS-DREAM | 1.000 | 1.000 | **0.993** |

**What it shows:** a single limit can always be pushed to its best possible value (τ\* = 1). Only
the two together lower the edge.

**Why τ\* = 1 for one constraint:** picking each task's best service for that attribute reaches the
best possible total, which is exactly the τ = 1 limit.

**Why it matters:** the difficulty comes from combining constraints, not from any one of them. It
also shows honestly that two constraints give a fairly easy problem, especially WS-DREAM (0.993).

### 8b. Composer success at the joint limit, per constraint subset

**Where:** report Fig. 2 (`constraint_combinations.pdf`) · `fig7_single_vs_multi_constraint.png`

**Axes:** x = which constraints are tightened (L = latency, R = reliability, L+R = both), each set to
the joint limit τ\*. Bars = success rate of each composer.

**What it shows:**
- With L only or R only, every core composer succeeds on every instance.
- With L+R, success falls to 90 / 100 % (Greedy-Repair), 87 / 100 % (GA) and 97 / 100 % (GA+Greedy),
  shown as QWS / WS-DREAM.
- Greedy-Local fails mostly on latency: 90 % of its joint failures on QWS and 95 % on WS-DREAM. With
  the latency constraint alone it succeeds on only 13 % and 30 %.

**Why it matters:** this confirms graph 8a from the composers' side. Only the combined constraint
separates the methods.

---

## 9. GA Convergence

**Where:** slide 16 (summary points) · report Fig. 7 (`convergence.pdf`) · `fig9_convergence.png`
(adds a second panel: feasible share of the population)

**Axes:** x = generation (0–300). y = best-so-far U/U\*, the fraction of the optimum reached. Runs
without any feasible workflow count as 0. Setting: N = 20, M = 30, ρ = 0.95, 30 instances.

**What it shows:**

| Generation | GA, QWS | GA, WS-DREAM | GA+Greedy (both) |
|---|---|---|---|
| 0 | 0.00 (no run feasible) | 0.74 | 1.00 |
| 10 | 0.10 | 0.99 | 1.00 |
| 25 | 0.98 (all runs feasible) | 1.00 | 1.00 |
| 50 | 0.995 | 0.998 | 1.00 |
| 200 | 1.000 | 1.000 | 1.00 |

- On QWS the plain GA spends about 25 generations just finding a feasible workflow.
- GA+Greedy is flat at 1.0, because its greedy seed is already optimal.
- fig9 panel (b): by generation 100, about 91 % (QWS) and 96 % (WS-DREAM) of the population is
  feasible.

**Why it matters:** the GA does reach the optimum, but slowly. The greedy seed removes the slow
start, which is why the hybrid is faster (19–21 ms) than the plain GA (26–32 ms).

**Why the QWS line starts at 0:** U/U\* is counted as 0 until a feasible workflow exists. The jump
between generations 10 and 25 is the moment the GA first finds feasible workflows.

---

## 10. GA Constraint Handling: Deb's Rules vs Penalties

**Where:** slide 17 · report Fig. 6 (`handling_bars.pdf`) · `fig8_constraint_handling.png` (adds
success and gap across ρ)

**Axes:** one group per method: Deb's rules, penalty λ = 1, 10, 100, and GA+Greedy for reference.
y = success at ρ = 1 (30 instances). Blue = QWS, green = WS-DREAM.

| Method | QWS | WS-DREAM |
|---|---|---|
| Deb's rules | 87 % | 100 % |
| Penalty λ = 1 | 93 % | 100 % |
| Penalty λ = 10 | 87 % | 97 % |
| Penalty λ = 100 | 90 % | 97 % |
| GA+Greedy | 97 % | 100 % |

**What it shows:**
- Every variant reaches 100 % at ρ = 0.9 and 0.95.
- At ρ = 1 the differences are 0–2 instances of 30, within the ±16 percentage-point confidence
  interval.
- Over 150 instances (E8), λ = 1 beat Deb's rules on QWS (21 vs 8, p = 0.009) but not on WS-DREAM
  (p = 0.30).

**Why it matters:** no penalty weight is consistently better, and penalties need tuning. Deb's
rules need no parameter, so they stay the default. The hybrid beats all of them.

**What Deb's rules are:** feasible beats infeasible; two feasible workflows compare by utility; two
infeasible ones compare by lower violation.

---

## One-Line Summary per Graph

| # | Graph | One-line message |
|---|---|---|
| 1 | Success vs τ | A fixed τ never reaches the hard region, so we use ρ. |
| 2 | Success vs ρ | All core methods are perfect up to ρ = 0.98; they differ only at the limit. |
| 3 | E8 at the limit | Hybrid best (p = 0.002); plain GA no better than repair, and worse on WS-DREAM. |
| 4 | Gap | Whenever a core method succeeds, it is optimal. |
| 5 | Runtime vs ρ | Repair 0.2 ms vs GA 26–32 ms: about 100× faster. |
| 6 | Runtime vs N | GA cost grows with size; repair stays flat. |
| 7 | Whole datasets | GA collapses at the limit on huge instances; repair and MILP hold. |
| 8 | Single vs both | One constraint never binds; difficulty comes from combining them. |
| 9 | Convergence | GA needs about 25 generations to become feasible; the greedy seed skips that. |
| 10 | Constraint handling | Penalties are not consistently better than Deb's rules. |
