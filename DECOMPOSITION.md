# DECOMPOSITION — the task in named parts, before any code

**Task.** Given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop changes, and recommend one route in writing.

## 1. The subproblems

| # | Subproblem | What it does |
|---|---|---|
| P1 | **Shop and scoring rule** (supplied) | Defines the shop (capacity, price, costs, demand, delivery fee K) and scores any policy by its exact expected discounted return from the starting stock, in an endless shop with γ = 0.95. It is the only judge of all routes. |
| P2 | **Route A: order-up-to sweep** | Simulates the shop for each order-up-to level S and keeps the level whose simulated policy looks best. It only needs to simulate the shop. |
| P3 | **Route B: value iteration** | Turns a value vector into one-step lookahead values (the Bellman backup, written by me) and repeats until the values stop moving. It needs the model (transition table and rewards). Its policy is the optimum used as reference. |
| P4 | **Route C: Q-learning** | Lives in the shop one day at a time. Chooses an order (epsilon-greedy, written by me) and updates one table entry from the observed day (written by me). It needs experience only. |
| P5 | **Comparison under one rule** | Runs P2, P3, P4 on the same shop, same γ, same scoring rule and the same ten seeds. Reports score, regret (optimum minus score, in tenge), spread across seeds, days used, backups and seconds. |
| P6 | **Change of one condition and equal budgets** | Repeats P5 with a delivery fee K > 0 that I choose, and then gives Q-learning and the sweep the same number of days (1,000 to 100,000). |
| P7 | **Recording and justification** | Writes results.json from the notebook and the written recommendation in JUSTIFICATION.md. |

**Overlap and completeness.** Each clause of the task belongs to exactly one subproblem: "obtain a policy by each of three routes" is P2, P3, P4; "score all three by one rule" is P1; the side-by-side run is P5; "change one condition of the shop" is P6; "recommend one route in writing" is P7. A reader can check completeness by walking through the task sentence by sentence, and can check that no part appears twice because only P1 scores a policy and only P5 compares the routes. The routes themselves never score or compare: each one only returns a policy.

**A smaller set?** P5 and P6 could be merged, because P6 is P5 run again on a changed shop. I keep them apart because they answer different questions: P5 asks which route is best on the lecture shop, P6 asks whether that answer survives a change of the shop and a limited number of days. I also keep the three routes apart, because each needs a different kind of information (a simulator, a model, experience), and that difference is what the comparison is about.

## 2. Inputs, outputs and data flow

Notation: S = number of stock levels (states), A = number of possible orders (actions), shapes as in the notebook.

| Subproblem | Input | Output |
|---|---|---|
| P1 Shop and scoring | shop parameters (capacity, prices, delivery fee K: float); a policy; γ: float | the model: `p_next` float array (A, S, S), `reward` float array (S, A), `mask` bool array (S, A) marking orders that fit; the score of a policy: float, tenge |
| P2 Sweep | simulator of the shop; levels S = 0..10 (ints); number of episodes: int; seed: int | best level: int; policy |
| P3 Value iteration | `p_next` (A, S, S), `reward` (S, A), `mask` (S, A), γ | my backup: `q` float array (S, A) from `v` float array (S,); the driver returns the converged policy, number of sweeps and backups, and its score (the optimum) |
| P4 Q-learning | simulator; γ; number of days: int; seed: int; step size alpha, half-life and epsilon (floats) | `q` float array (S, A) with -inf on orders that do not fit; policy; number of days and backups |
| P5 Comparison | policies from P2, P3, P4 for each seed; scores from P1 | table: mean score, sd, min, max across seeds, mean regret (tenge), env steps, backups, seconds per run |
| P6 Changed condition | the same inputs as P5 with K > 0; a list of day budgets | the same table at K; for each budget the regret of Q-learning (mean, sd, max) and of the sweep (mean, max), and the days the sweep really used |
| P7 Recording | tables from P5 and P6 | results.json; JUSTIFICATION.md |

**Data flow, in order.**
1. P1 defines the shop and exposes the model and the scoring function.
2. P3 takes the model and γ and returns the optimal policy. Its score is the optimum used for regret.
3. P2 and P4 take only the simulator (they must not read `p_next` or `reward`) and return their policies.
4. P1 scores every policy.
5. P5 turns the scores into regret and cost tables, over the same ten seeds.
6. P6 repeats steps 1 to 5 with K > 0 and with equal day budgets.
7. P7 takes only numbers printed by the notebook and writes them into results.json and JUSTIFICATION.md.

**Could someone implement one subproblem from this description alone?** Yes: each row states what goes in and what comes out, and the interface between routes and scoring is only "a policy over the S stock levels". What each subproblem does when something goes wrong:
- **P3 does not converge** within the driver's limit of sweeps: I report that and do not use its score as the optimum, because regret would not be defined.
- **A route returns an order that does not fit** (outside `mask`): the policy is invalid and must not be scored. My backup and my Q-learning functions only consider orders where `mask` is true.
- **P4 has not tried some (state, action) pairs** (their values stay at the starting value): the policy for those states is not learned. I report the number of days and do not call the policy converged.
- **A gap between two routes smaller than the spread across seeds** (sd): not treated as a finding.
- **The sweep needs more days than the budget** (it needs at least 2 episodes of every level): the table records the days it really used, and I say so.

## 3. Constraints, assumptions and the reason for the split

**Constraints, and which subproblem each bears on.**
- All routes (P2, P3, P4): same shop, same γ = 0.95, same scoring rule (P1), same ten seeds for the randomised routes. Only then are the scores comparable.
- P2 and P4 may use the simulator only; P3 may use the model but no simulated days.
- P4: Q-learning must not zero the future at the end of a 100-day episode (the calendar cut is truncation, not termination), and must only consider orders that fit.
- P6: the sweep and Q-learning get the same number of days; the sweep's minimum of 2 episodes per level may force it above the budget for the smallest budgets.
- P7: every number in the write-up must be printed by my own notebook; numpy only, no GPU, no API key.

**Assumptions, and where each matters.**
- The shop is stationary: demand does not change over time (P1, P3, P4).
- The model given to value iteration is the true model of the shop (P3, P5).
- Scoring in an endless shop with γ = 0.95 is what the manager cares about (P1).
- Ten seeds are enough to show the spread of the randomised routes (P5).
- Days are free in the simulator, while in a real shop a day costs a day (P2, P4, P6).
- The shop is invented, so conclusions about it are not conclusions about a real shop (P7).

**Why this split.** Splitting by route separates three different kinds of information (simulator, model, experience). Making scoring (P1) one shared subproblem, separate from the routes, means every difference in score comes from the route and not from the way it was measured.

**One alternative split I considered and rejected.** One subproblem per route, where each route trains, scores itself and reports its own result. I rejected it for two reasons. First, three separate scorers could differ in horizon, discounting or simulation noise, so a gap between routes could come from the measurement and not from the route. Second, the scoring and reporting logic would be written three times, which breaks the check that no part appears twice.

**The assumption that would hurt most if wrong.** That the model given to value iteration is the true model of the shop. If it were only an estimate, value iteration's "optimum" would be optimal for the wrong shop, the regret measured against it would not be the true regret, and my comparison would favour the model-based route over the routes that learn from days.
