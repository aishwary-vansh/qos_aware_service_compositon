# QoS-Aware Service Composition — Viva Study Guide

## 1. Paper at a glance

**Title:** QoS-Aware Service Composition under Latency and Reliability Constraints

**Core question:** Given a sequential workflow with several candidate services for every task, how do we choose one service per task so that the complete workflow meets both a latency limit and a reliability requirement, while maximizing overall quality?

**Main methods compared:** Greedy-Local, Greedy-Repair, a Genetic Algorithm (GA), GA+Greedy, Random search, and an exact mixed-integer linear program (MILP) used as a reference.

**Datasets:** QWS 2.0 and WS-DREAM.

**Main conclusion:** Greedy-Repair is very fast and performs well until the constraints approach the feasibility boundary. A GA or the GA+Greedy hybrid can help find feasible solutions near that boundary, especially on QWS. Meeting latency and reliability together is harder than enforcing either one by itself.

---

## 2. The problem in everyday language

Consider an online shopping workflow:

1. Authenticate a user.
2. Check inventory.
3. Process payment.
4. Send confirmation.

There may be multiple cloud services that can perform each step. The services differ in their Quality of Service (QoS): for example, one service may respond quickly but fail more often, while another may be more reliable but slower.

The composer must select exactly one service for each task. The complete workflow must meet two end-to-end requirements:

- Total latency must be no more than a specified maximum.
- End-to-end reliability must be at least a specified minimum.

Among choices that meet both requirements, the paper seeks the highest overall utility.

### Why this is not a simple local choice

Choosing the fastest service for every task may make the workflow unreliable. Choosing the most reliable service for every task may make it too slow. The choices have to be considered together across the workflow.

---

## 3. Formal problem statement and notation

The paper models a workflow with:

- `N` sequential tasks.
- `M` candidate services for each task.
- `l_ij`: latency of candidate `j` for task `i`.
- `r_ij`: reliability of candidate `j` for task `i`.
- `a_i`: the candidate selected for task `i`.
- `a = (a_1, ..., a_N)`: the complete composition.

There are `M^N` possible compositions, because each of the `N` tasks has `M` choices.

### End-to-end latency

For sequential tasks, their durations add:

`L(a) = sum_i l_(i,a_i)`

### End-to-end reliability

If every step must succeed, and the step successes are independent, the probability that every step succeeds is the product of the individual reliabilities:

`R(a) = product_i r_(i,a_i)`

Taking the logarithm converts the product into a sum:

`log R(a) = sum_i log(r_(i,a_i))`

This transformation is useful for optimization and avoids working directly with a product of many probabilities.

### Constraints

A composition is feasible when both conditions hold:

`L(a) <= L_max`

`R(a) >= R_min`

### Objective

Among feasible compositions, maximize a combined utility `U(a)` based on latency quality and reliability quality.

### Assumptions behind the model

- The workflow is sequential, so latency is summed.
- Every task must succeed for the overall workflow to succeed.
- Task successes are treated as independent when multiplying reliability values.
- The benchmark datasets do not label service functions, so candidate services are grouped into tasks at random in the experiments.

---

## 4. Utility: how latency and reliability are combined

Latency and reliability have different units. Milliseconds cannot be directly added to a probability. The paper first normalizes each aggregate attribute to a score from 0 to 1, with 1 representing the best value.

For latency:

`L_hat = (L_w - L(a)) / (L_w - L_b)`

- `L_b` is the best aggregate latency achievable when optimizing latency alone.
- `L_w` is the worst aggregate latency achievable when optimizing latency alone in the opposite direction.
- Since lower latency is better, lower `L(a)` gives a higher normalized score.

For reliability:

`R_hat = (log R(a) - log R_w) / (log R_b - log R_w)`

- `R_b` and `R_w` are the best and worst aggregate reliability values.
- The logarithms make the reliability aggregate additive.

The normalized scores are combined with a weighted average:

`U(a) = w_L * L_hat + w_R * R_hat`

where `w_L + w_R = 1`. The main experiments use equal weights: `w_L = w_R = 0.5`. Additional experiments raise one weight to 0.7 and set the other to 0.3.

**Key distinction:** Utility measures how desirable a solution is; constraints determine whether the solution is allowed. The goal is to maximize utility subject to feasibility.

Because the normalized aggregates are additive across tasks, utility can also be written as a sum of per-service utility contributions. This is useful for the algorithms and MILP.

---

## 5. Why the problem is hard

With `N` tasks and `M` choices per task, a brute-force method must consider `M^N` compositions. For 10 tasks and 20 candidates per task:

`20^10`, approximately `10^13` compositions.

The paper frames this as a multi-choice, multi-constraint knapsack-type problem, which is NP-hard in general. The practical challenge is that local service choices interact through the end-to-end latency and reliability limits.

---

## 6. Constraint tightness and relative tightness

To test algorithms under increasingly strict requirements, the authors define absolute tightness `tau`, between 0 and 1.

- `tau = 0`: constraints are loose enough that every composition is feasible.
- Increasing `tau`: constraints become stricter.
- `tau = 1`: bounds reach the best aggregate value for each attribute when that attribute is optimized individually.

Each instance has a **critical tightness** `tau*`: the strictest setting at which at least one feasible composition still exists. The authors find it using the exact solver and bisection, to approximately `10^-3` accuracy.

They then use **relative tightness**:

`rho = tau / tau*`

- `rho = 0.95`: constraints are at 95% of that instance's feasibility boundary.
- `rho = 1`: the instance is at the boundary of feasibility.
- `rho > 1`: the instance is infeasible.

This is more comparable than using the same absolute `tau` for every instance, because different instances have different feasibility limits.

---

## 7. Algorithms

### 7.1 Greedy-Local

For every task, independently select the service with the highest utility contribution.

- Fast: `O(NM)` to examine the candidates.
- Simple baseline.
- Does not consider end-to-end constraints while choosing.
- Can return an infeasible composition.

### 7.2 Greedy-Repair

Greedy-Repair begins with the Greedy-Local choices and tries to fix any constraint violations.

**Repair phase:**

1. Consider replacing the chosen service for one task with another candidate.
2. Estimate how much each swap reduces total constraint violation.
3. Estimate how much utility the swap costs.
4. Choose a swap with a high violation-reduction-to-utility-loss ratio.
5. Repeat until feasible, until no helpful single swap exists, or until the step limit is reached.

**Improvement phase:** Once feasible, repeatedly apply the feasible single swap with the largest positive utility gain.

Each swap changes one task's contribution, so the method can score all `NM` possible service choices in `O(NM)` per step. Each loop is capped at `10NM` steps.

**Weakness:** It can reach a dead end. No one-service swap may reduce violation, even though a sequence of swaps could lead to a feasible composition.

### 7.3 Genetic Algorithm (GA)

A composition is represented as an integer chromosome of length `N`, with one gene (candidate index) per task. Every chromosome therefore represents a valid selection of one service per task, although it may violate the QoS limits.

The GA repeatedly:

1. Starts with a population of candidate compositions.
2. Selects parent pairs through tournament selection.
3. Applies uniform crossover with probability `p_c`.
4. Mutates genes with probability `p_m` by resetting them to another candidate.
5. Keeps elite candidates and repeats for more generations.

The paper's settings are:

| Setting | Value |
|---|---:|
| Population | 100 |
| Maximum generations | 300 |
| Tournament size | 3 |
| Crossover | Uniform, probability 0.9 |
| Mutation | Random reset, probability `1/N` per gene |
| Elites | 2 |
| Early stopping | Stop after 80 generations without improvement |

#### Constraint ranking in the GA

The default uses Deb's feasibility rules:

1. A feasible candidate ranks above an infeasible one.
2. Between feasible candidates, higher utility ranks higher.
3. Between infeasible candidates, lower constraint violation ranks higher.

The authors also test static penalties, where fitness is `U - lambda*V`, with different penalty strengths.

### 7.4 GA+Greedy

This hybrid seeds the GA's initial population with Greedy-Repair's and Greedy-Local's results. It also keeps the best composition found so far. This gives the GA a useful starting solution while allowing it to search more broadly.

### 7.5 Optimal-MILP

The exact reference model uses binary variables `x_ij`:

- `x_ij = 1` if candidate `j` is chosen for task `i`.
- `x_ij = 0` otherwise.

It maximizes total utility subject to:

- Exactly one candidate being chosen for every task.
- The latency constraint.
- The reliability constraint in log space.

The model is linear because both total latency and log reliability are sums. The paper solves it with HiGHS through SciPy. The solver's default relative gap is 0.01%, so the reported reference optimum has that small numerical tolerance. The authors say unit tests compare the solver with brute-force enumeration.

### 7.6 Random search

Random search tests 30,000 uniformly sampled compositions and returns the best one found. It is a baseline for how well uninformed sampling works.

---

## 8. Datasets and implementation

### QWS 2.0

- 2,507 real web services.
- Nine QoS attributes are available.
- The paper uses measured Response Time as latency and measured Reliability.

### WS-DREAM

- The original dataset contains response times and throughputs measured by 339 users on 5,825 services.
- Invalid invocations are marked `-1`.
- Each experimental instance uses one randomly selected user's measured response time.
- Reliability is estimated as the share of users with a valid measurement.
- Services valid for fewer than half of users are removed, leaving 5,577 services.

### Instance construction

The datasets do not label service functions. For each instance, the authors draw `N*M` distinct services without replacement, then randomly split them among `N` tasks. The main settings use equal latency and reliability weights.

### Implementation notes

The authors use a custom Python model rather than CloudSim because they are selecting from known QoS values, not simulating data-center resources. The paper reports fixed random seeds, dataset checksums, array-based GA evaluation, and 71 unit tests.

---

## 9. Experimental design and metrics

Most experiments use `N = 10` tasks and `M = 20` candidates. The paper varies:

- Absolute and relative constraint tightness.
- Number of tasks and number of candidates.
- Whether latency, reliability, or both are constrained.
- GA constraint-handling approach.
- GA convergence over generations.
- Utility weights.
- Problem size up to almost the whole dataset.

The standard settings use 30 instances per point. The near-boundary band is also repeated on 150 instances because success rates from only 30 instances have substantial uncertainty.

### Metrics

- **Success rate:** Fraction of solvable instances where a composer returns a feasible composition.
- **Optimality gap:** `(U* - U) / U*` over successful runs, where `U*` is the MILP reference utility.
- **Runtime:** Wall-clock time per instance.

The paper uses paired Wilcoxon signed-rank tests for solution quality comparisons. The paper notes that p-values are not adjusted for multiple comparisons.

---

## 10. Main results

### Feasibility boundary

For `N = 10`, `M = 20`, mean critical tightness for both constraints together is:

- QWS 2.0: `tau* = 0.963` (range 0.942–0.975).
- WS-DREAM: `tau* = 0.993` (range 0.987–0.997).

The QWS instances therefore reach their feasibility limit at a lower absolute tightness than WS-DREAM instances.

### Success near the boundary

In the 30-instance main results at `rho = 1`:

| Composer | QWS success | WS-DREAM success |
|---|---:|---:|
| Greedy-Repair | 90% | 100% |
| GA | 87% | 100% |
| GA+Greedy | 97% | 100% |

The 150-instance repeat at `rho = 1` reports:

| Composer | QWS success | WS-DREAM success |
|---|---:|---:|
| Greedy-Repair | 84% | 100% |
| GA | 88% | 96% |
| GA+Greedy | 90% | 100% |
| GA with penalty `lambda=1` | 95% | 97% |

The percentages differ between the 30-instance and 150-instance runs because they use different samples. The broader pattern is that feasibility becomes more difficult at the boundary, and the hybrid improves on Greedy-Repair for QWS in these reported comparisons.

Up to `rho = 0.98`, the core methods achieved 100% success in the main standard-size sweep on both datasets.

### Solution quality and runtime

- The main composers match the MILP reference utility in the reported sweeps up to `rho = 0.98`.
- Greedy-Repair takes under 1 ms per instance in the main results.
- GA and GA+Greedy take tens of milliseconds.
- Random search is farther from the reference when it succeeds, and often struggles to find feasible compositions near the boundary.

### Scaling

The authors vary task count up to 40 and candidate count up to 100. At `rho = 0.95`, Greedy-Repair, GA, and GA+Greedy retain 100% success across the reported sizes. Greedy-Repair remains very fast. Random search degrades as the task count grows, particularly on QWS.

### Whole-dataset instances

The paper also creates instances with nearly all dataset services in one problem. Up to `rho = 0.98`, Greedy-Repair and GA+Greedy solve all the reported instances. At `rho = 1`, performance drops, especially for the plain GA.

### One constraint versus both

When only latency is constrained, choosing the best-latency candidate at every task reaches that attribute's individual best aggregate. Similarly, choosing each task's most reliable service reaches the individual reliability best. Thus the single-attribute critical tightness is 1 by construction.

With both constraints together, the critical tightness is below 1: 0.963 on QWS and 0.993 on WS-DREAM. This supports the finding that the conflict between latency and reliability creates the hard part.

### Utility weights

Raising one attribute's weight to 0.7 changes some success rates near the boundary, especially for Greedy-Repair on QWS. GA+Greedy remains strong in the reported weight experiments. Overall, the quality conclusions remain similar, but the ranking near the feasibility limit can depend on weights.

---

## 11. Interpretation and practical takeaway

- **Greedy-Repair** is a good first choice when very low runtime matters and constraints are not extremely close to infeasibility.
- **GA** explores more broadly, but costs more runtime.
- **GA+Greedy** combines a fast initial solution with evolutionary search and can help near the boundary.
- **MILP** is a useful reference and is practical at the sizes tested in this paper.

The paper suggests a practical two-stage strategy: run Greedy-Repair first, and use the GA when repair fails.

---

## 12. Limitations and threats to validity

These points are useful in a viva because they show what the paper's results do—and do not—establish.

1. **Random task grouping:** The datasets do not label service functions, so services are assigned to tasks randomly. The experiments do not represent a specific real workflow's functional constraints.
2. **Sequential workflows only:** The model sums latency. It does not evaluate parallel branches, where latency may be determined by the longest branch, or loops.
3. **Reliability assumptions:** The product model assumes independent step success. WS-DREAM reliability is an observed valid-measurement ratio used as a proxy.
4. **Limited attributes:** The paper focuses on latency and reliability. It does not model price or all QoS attributes available in every dataset.
5. **Fixed GA settings:** The GA parameters are fixed rather than tuned in a separate systematic study.
6. **Boundary uncertainty:** Feasibility success rates are harder to estimate near the limit. The authors repeat some results on 150 instances to reduce this concern.
7. **Runtime environment:** The paper says parallel workers competed for CPU, so absolute runtime values may be upper bounds; relative comparisons are more informative.
8. **MILP solver tolerance:** The reference uses the solver's default 0.01% relative gap, so it is numerically near-optimal rather than mathematically exact to infinite precision.

---

## 13. Suggested presentation structure

### Slide 1 — Motivation
Introduce a workflow with multiple services per task. Explain the latency–reliability trade-off.

### Slide 2 — Problem statement
Define tasks, candidates, selected composition, total latency, end-to-end reliability, and the two constraints.

### Slide 3 — Objective and normalization
Explain why latency and reliability need normalization, then show the weighted utility.

### Slide 4 — Why it is hard
Show the `M^N` search space and explain why locally best services can violate global limits.

### Slide 5 — Algorithms
Briefly compare Greedy-Local, Greedy-Repair, GA, GA+Greedy, and MILP.

### Slide 6 — Experimental setup
Introduce QWS 2.0, WS-DREAM, default `N=10`, `M=20`, metrics, and relative tightness.

### Slide 7 — Results
Show success near the limit, quality against MILP, and runtime differences.

### Slide 8 — Interpretation and limitations
Emphasize that combined constraints are harder; explain random grouping, sequential-only modeling, and reliability assumptions.

### Slide 9 — Conclusion
State the practical takeaway: Greedy-Repair is fast; GA+Greedy can help near the feasibility boundary.

---

## 14. Short talk track

> “This paper studies QoS-aware service composition. A sequential workflow has multiple tasks, and each task can be performed by several candidate services. We select one service per task so that the total latency stays below a limit and end-to-end reliability stays above a minimum. Among feasible compositions, we maximize a weighted utility based on normalized latency and reliability. We compare a local greedy method, a repair-based greedy method, a genetic algorithm, and a hybrid, using a mixed-integer linear program as the quality reference. We evaluate them on QWS 2.0 and WS-DREAM. The main result is that the core methods perform very well up to 98% of the instance-specific feasibility limit. Close to the boundary, some algorithms fail to find a feasible answer. Greedy-Repair is very fast, while the hybrid can improve success on difficult QWS instances. The results indicate that satisfying latency and reliability together is harder than enforcing either one alone.”

---

## 15. Likely viva questions and answers

### Q1. What is QoS-aware service composition?
It is the selection of one service for each workflow task while considering end-to-end quality attributes such as latency and reliability.

### Q2. Why does latency add?
The workflow tasks are sequential, so the total duration is the sum of the task durations.

### Q3. Why does reliability multiply?
The workflow succeeds only if all required steps succeed. Under an independence assumption, the probability that all steps succeed is the product of their individual probabilities.

### Q4. Why use log reliability?
It converts a product into a sum, which makes the reliability aggregate easier to normalize and include as a linear constraint.

### Q5. Why normalize latency and reliability?
They have different scales and units. Normalization maps them to comparable 0-to-1 scores before combining them with weights.

### Q6. Why can Greedy-Local return an infeasible answer?
It optimizes each task independently and does not account for the aggregate workflow constraints.

### Q7. Why can Greedy-Repair fail even if a feasible composition exists?
It only considers one-service swaps and can get stuck at a local dead end where no single swap reduces violation.

### Q8. What is the benefit of a GA?
It maintains a population and explores multiple regions of the search space through selection, crossover, and mutation. This broader search can help near tight constraints, at additional runtime cost.

### Q9. What is the benefit of GA+Greedy?
It starts with strong greedy solutions in the population and then explores further. It combines a good initial answer with broader search.

### Q10. What is the role of the MILP?
It provides a high-quality optimization reference for comparing heuristic utility and determines whether an instance is feasible.

### Q11. What does `rho = 1` mean?
It is the instance-specific feasibility boundary: at least one feasible composition exists at that setting, but the constraints cannot be tightened further while retaining feasibility.

### Q12. What is the paper's main contribution?
It implements and compares greedy, genetic, and hybrid composition methods using two measured QoS datasets, evaluates them as constraints tighten relative to the instance-specific feasibility boundary, and compares quality against an exact optimization reference.

### Q13. What are the main limitations?
Services are grouped into tasks randomly, only sequential workflows are tested, the reliability model relies on independence, and the GA settings are not systematically tuned.

### Q14. What could be done next?
Evaluate workflows with parallel branches and loops, use realistic function-to-service mappings, incorporate time-varying QoS, and compare more metaheuristics or tuned GA configurations.

---

## 16. One-sentence takeaway

**The paper shows that fast greedy repair and genetic search can select high-quality services under joint latency and reliability limits, but the combined constraints become challenging close to the feasibility boundary; greedy repair is fastest, while a seeded GA can improve robustness on some datasets.**
