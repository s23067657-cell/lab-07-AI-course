# JUSTIFICATION — which route, and why

All numbers below were printed by my own notebook (`lab07_three_routes.ipynb`) and are also in `results.json`. Unless stated otherwise: the Lecture 11.1 shop (capacity 10, price 500, unit cost 300, holding cost 40, shortage cost 100), γ = 0.95, scored by the exact expected discounted return in an endless shop from the starting stock of 5, ten seeds (0 to 9), Q-learning with 100,000 days. Money is in tenge.

## 1. What was held identical

**What I wrote and what was supplied.** I wrote three functions: `bellman_backup` (value iteration's backup, `q = reward + gamma * (p_next @ v).T`), `epsilon_greedy` (with probability ε a uniformly random order among those that fit, otherwise the best-looking legal order) and `q_update` (moves only `Q(s, a)` towards `r + gamma * max Q(s', ·)`, with the maximum taken over legal orders only and the future never zeroed). The shop, the drivers (`run_value_iteration`, `run_q_learning`, the sweep), the scoring (`score_policy`) and the comparison (`compare_strategies`) were supplied. `check_bellman_backup` passed ("all three tests passed") and `check_q_learning` passed ("all tests passed"). They test small hand-computed cases (for example Q(2, 1) moving from 10 to 18.7), that ε = 0 picks the best legal order, that ε = 1 only draws legal orders, and that the update changes one entry only. They do not test that Q-learning converges on the whole shop or that my backup is fast; the full runs are what show that.

**What was the same for all three routes.** The same shop in each comparison (Part 3 with fee 0, Part 4b with fee 200), γ = 0.95, the same scoring rule (`score_policy`, exact value with no simulation noise), and the same ten seeds for the two routes that use randomness (the notebook cell defining `SEEDS`, and the `compare_strategies` outputs). Value iteration needs no seeds: it ran once.

**What was not the same.** The days each route used. In Part 3 and Part 4b the sweep used 33,000 days, Q-learning 100,000 days and value iteration none (it reads the transition table). So the first two comparisons give the routes different amounts of experience. Part 4c is the comparison with equal days, and even there the sweep needs at least 2 episodes per level, so at 1,000 and 3,000 days it used 2,200 days, and at the other budgets it used 9,900, 29,700 and 99,000 days.

## 2. Why each route behaves as it does

**Order-up-to sweep.** Principle: it searches a family of policies with one parameter, "top the shelf up to S", and returns the best member. Without a delivery fee I expected the optimal policy to be in this family, and the run confirmed it: at fee 0 the sweep picked level 4 in every run and scored 8,460.2, equal to the optimum (regret 0.0). With a fee the optimal policy is no longer of this form: value iteration's policy was "order up to 6 when stock ≤ 2" at fee 200 and "order up to 7 when stock ≤ 1" at fee 400. These have two parameters (when to order, and how far to fill), and a one-parameter family cannot express them. The sweep's best level stayed at 4 at every fee (0, 50, 100, 200, 300, 400), and its regret grew from 0.0 to 54.3, 352.1, 983.3, 1,896.2 and 2,864.5. It stops applying whenever the best policy has a different shape than the family; more days do not fix this (its regret at fee 200 was 983.3 at both 30,000 and 100,000 days).

**Value iteration.** Principle: the Bellman optimality backup is a contraction with factor γ, so repeating it converges to the unique optimal value function, and the greedy policy for it is optimal. I expected an exact optimum with no noise, and the run showed it: 386 sweeps and 25,476 backups at fee 0 (24,882 backups at fee 200), 0 days of experience, sd 0.0, and it is the reference the regrets are measured from. It stops applying when its model is not the true shop: it needs the transition table `p_next` and the rewards. If the demand were mis-estimated, its "optimal" policy would be optimal for a different shop, and its regret against the real shop would be above 0. My notebook gave it the exact table, so my numbers do not show this effect.

**Q-learning.** Principle: it replaces the expectation over the next stock by one sampled day (a sampled backup), and it is off-policy, because the target uses the maximum over next orders whatever order was tried. In the tabular case it approaches the optimal Q when every (state, order) pair keeps being tried and the step size shrinks suitably; here ε = 0.2 keeps exploring and the step size is alpha / (1 + n / 50) with alpha = 0.5 (I did not change alpha, the half-life or ε). With a finite number of days it only approximates it, so I expected a small gap and variation across seeds. The run showed this: at fee 0, mean regret 39.2 and sd 41.5 (min 8,341.5, max 8,460.2); at fee 200, mean regret 86.2 and sd 108.2 (min 5,691.6, max 6,044.3). It stops working well when it has too few days (at fee 200 and 1,000 days its mean regret was 641.8 with sd 355.3) or when too many states are visited too rarely.

## 3. What was measured

**Conditions.** Scoring: exact expected discounted return, endless shop, γ = 0.95, start stock 5. Seeds 0 to 9 for Q-learning and for the sweep's simulation. Q-learning: step size alpha / (1 + n / 50) with alpha = 0.5 and half-life 50, ε = 0.2, default settings. Budgets in 4c: 1,000, 3,000, 10,000, 30,000 and 100,000 days. The notebook and `results.json` hold the code and the numbers needed to reproduce them.

**Lecture shop (fee 0), Q-learning 100,000 days, ten seeds.**

| Route | Mean score | sd | min | max | Mean regret | Days | Backups |
|---|---|---|---|---|---|---|---|
| Order-up-to sweep | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 33,000 | 0 |
| Value iteration | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 0 | 25,476 |
| Q-learning | 8,421.0 | 41.5 | 8,341.5 | 8,460.2 | 39.2 | 100,000 | 100,000 |

**Fee table (4a): regret of the best order-up-to rule, from my value iteration.**

| Fee K | Optimum | Best order-up-to | Level | Regret | Optimal policy |
|---|---|---|---|---|---|
| 0 | 8,460.2 | 8,460.2 | 4 | 0.0 | up to 4 when stock ≤ 3 |
| 50 | 7,670.1 | 7,615.7 | 4 | 54.3 | up to 5 when stock ≤ 2 |
| 100 | 7,123.3 | 6,771.2 | 4 | 352.1 | up to 5 when stock ≤ 2 |
| 200 | 6,065.5 | 5,082.2 | 4 | 983.3 | up to 6 when stock ≤ 2 |
| 300 | 5,289.4 | 3,393.2 | 4 | 1,896.2 | up to 6 when stock ≤ 1 |
| 400 | 4,568.7 | 1,704.2 | 4 | 2,864.5 | up to 7 when stock ≤ 1 |

**Why fee 200.** In my table 4a it is the first fee where the sweep's regret (983.3, which is about 16 % of the optimum of 6,065.5 by my own calculation) is much larger than the spread of Q-learning in Part 3 (sd 41.5), so the gap cannot be read as noise, and the shop is still clearly profitable (optimum 6,065.5). At fees 50 and 100 the sweep's regret (54.3 and 352.1) is closer to the learner's noise, and at 300 and 400 the shop earns much less.

**Fee 200, Q-learning 100,000 days, ten seeds.**

| Route | Mean score | sd | min | max | Mean regret | Days | Backups |
|---|---|---|---|---|---|---|---|
| Order-up-to sweep | 5,082.2 | 0.0 | 5,082.2 | 5,082.2 | 983.3 | 33,000 | 0 |
| Value iteration | 6,065.5 | 0.0 | 6,065.5 | 6,065.5 | 0.0 | 0 | 24,882 |
| Q-learning | 5,979.3 | 108.2 | 5,691.6 | 6,044.3 | 86.2 | 100,000 | 100,000 |

Even the worst Q-learning seed (5,691.6) scored above the sweep (5,082.2).

**Equal days at fee 200 (4c), ten seeds.**

| Days | Q-learning regret mean / sd / max | Sweep episodes | Sweep days used | Sweep regret mean / max |
|---|---|---|---|---|
| 1,000 | 641.8 / 355.3 / 1,424.8 | 2 | 2,200 | 1,004.2 / 1,192.5 |
| 3,000 | 351.4 / 221.3 / 747.6 | 2 | 2,200 | 1,004.2 / 1,192.5 |
| 10,000 | 204.6 / 203.2 / 687.3 | 9 | 9,900 | 1,004.2 / 1,192.5 |
| 30,000 | 46.2 / 40.5 / 135.5 | 27 | 29,700 | 983.3 / 983.3 |
| 100,000 | 86.2 / 108.2 / 373.9 | 90 | 99,000 | 983.3 / 983.3 |

The notebook printed that Q-learning's mean regret was below the sweep's at all five budgets.

**Why regret, and why the same seeds.** With a fee the scores depend strongly on the shop (they fall from 8,460.2 at fee 0 to 4,568.7 at fee 400 for the optimum), and the scale of a score is not comparable between shops, while regret (optimum minus score, in tenge) measures how much a manager loses against the best possible policy in the same shop, and a percentage of a score is not meaningful when scores can be low or negative. The same ten seeds for the randomised routes mean the routes face the same random streams, so a difference between routes is not caused by one route getting luckier demand.

## 4. The choice, and what would reverse it

**Recommendation.** For a shop manager who knows the shop's rules (the demand distribution, prices and the delivery fee, so that the transition table and rewards can be written down), I recommend **value iteration**. This manager spends no days on learning: in my run it used 0 days of experience and about 25,000 backups (0.02 s per run at fee 200), and it gives the exact optimum. At fee 200 it earns 983.3 tenge more than the best order-up-to rule (6,065.5 against 5,082.2, about 16 % more by my calculation) and 86.2 tenge more than the average Q-learning run after 100,000 days (6,065.5 against 5,979.3). Its policy ("order up to 6 when stock ≤ 2") is also easy to explain to a manager.

**What one day costs.** In a real shop a day is a day: 100,000 days is about 274 years (README), 30,000 days is about 82 years by my arithmetic, and even 1,000 days is nearly three years. A manager cannot buy experience at the rates my simulator gives away. The days Q-learning used in my runs are simulated, which is the reason a manager who has the table should not pay for them.

**Alternatives it beat.** The order-up-to sweep: it was equal to value iteration at fee 0 and lost by 983.3 tenge at fee 200, and by more at higher fees. Q-learning: it needed 100,000 days to get regret 86.2 (mean) at fee 200 and its spread was large (sd 108.2, worst seed 5,691.6), while value iteration has no spread.

**What would change the recommendation.**
- *No delivery fee, no model:* at fee 0 the sweep reached the optimum (regret 0.0) with no model and no learning, so it is the simplest and best choice there.
- *No model of the shop, only days that pass:* then value iteration cannot be run, and the choice is between the sweep and Q-learning. At fee 200 Q-learning's mean regret was below the sweep's at every budget I tried (for example 351.4 against 1,004.2 at 3,000 days), but its spread is large (sd 221.3, worst seed 747.6 at 3,000 days), and at 1,000 days its worst seed (1,424.8) was worse than the sweep's worst (1,192.5). With a fee and enough days I would choose Q-learning; with very few days or no fee, the sweep.
- *A wrong or drifting demand model:* value iteration's optimum would be for the wrong shop, and a learner that uses real days would become preferable. My notebook did not test this.
- *Small fee:* at fee 50 the sweep's regret was 54.3, so a manager might accept the sweep to avoid the work of building a model.

## 5. What this comparison cannot settle

- **One shop, one fee for the three-route comparison.** All three routes were compared at fee 0 and at fee 200 only. The fee table in 4a ran only the sweep and value iteration. I did not vary demand, prices, capacity or γ, and the shop is invented.
- **Ten seeds.** Ten runs give a rough picture of the spread. Q-learning's sd (41.5 at fee 0, 108.2 at fee 200) is big compared with some of the differences I would like to claim. For example, Q-learning's mean regret was 46.2 at 30,000 days and 86.2 at 100,000 days: this difference is smaller than the spread between seeds (sd 40.5 and 108.2), so I do not claim that more days made it worse, only that more days did not clearly make it better.
- **Settings of the learner not varied.** I used the defaults for alpha (0.5), half-life (50) and ε (0.2). Another setting could change Q-learning's results, and the README warns that a constant step size behaves differently. I did not test it.
- **What the score does not include.** The score measures the final greedy policy, not what the shop lost while Q-learning explored (a fifth of its orders were random with ε = 0.2), and Q-learning's simulated days are free here.
- **Value iteration was given the exact model.** A real manager would have an estimate, so my regret of 0.0 for value iteration is the best case.
- **How this tempers section 4.** The ranking "value iteration first" rests on the true table being known; the ranking between the sweep and Q-learning at fee 200 is clear in the mean at all budgets but not in the worst case at 1,000 days. To make it more reliable I would run more seeds (for example 50), several fees through all three routes, a few settings of alpha and ε, and value iteration with a deliberately wrong demand distribution to see how much regret a mis-estimated model costs.

## 6. AI-use declaration

I used Claude (Anthropic's chat assistant) during this assignment. It helped me with: (1) drafting the structure and wording of `DECOMPOSITION.md`, which I then checked against the task and the template; (2) suggesting code for the three functions I had to write (`bellman_backup`, `epsilon_greedy`, `q_update`), where it also fixed an argument-order error I had after my first attempt failed with a TypeError (the driver calls `choose_action(q, state, epsilon, mask, rng)`); (3) explaining how to read the notebook's output tables and suggesting that fee 200 would be a good choice for Part 4b; and (4) drafting this `JUSTIFICATION.md` from the numbers on my screenshots. I ran every cell of the notebook myself in Google Colab, both checks passed in my own run, and every number in this document is one that my notebook printed, or an obvious calculation from printed numbers (percentages, ratios, 274 years from the README, 82 years and "nearly three years" from my own arithmetic). I read the explanations of the principles in section 2 and I can explain them myself: the Bellman backup is a contraction with factor γ; Q-learning is a sampled, off-policy version of the same backup; and the sweep searches only one family of policies. I did not use any other AI tool.
