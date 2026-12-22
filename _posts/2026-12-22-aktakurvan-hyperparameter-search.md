---
title: "Akta kurvan! — Finding good hyperparameters (Part 4)"
date: 2026-12-22 12:04:00 +0100
tags: ['rust', 'reinforcement-learning', 'hyperparameter-search', 'ppo', 'machine-learning', 'akta-kurvan']
---

This is part 4 of a six-part series about building `akta kurvan!`, a Rust clone of [Achtung, die Kurve!](https://en.wikipedia.org/wiki/Achtung,_die_Kurve!), and training bots with reinforcement learning to play it. The code is on [GitLab](https://gitlab.com/dirrelito/aktakurvan). In the [previous post]({% post_url 2026-12-22-aktakurvan-training-noise %}), I measured training noise and found that a single run can be misleading — between-seed variance persists well above the eval noise floor, making it hard to rank similar configurations. Now it is time to actually search for good settings.

My goal is a configuration that trains okay within 6 hours and reliably beats the heuristic. Not the optimal hyperparameters, just something that works.

## Why not just tune manually?

After post 2's simple MLP, I had a list of things to try. Bigger networks, different activations, different learning rates, different curriculum strategies. Each takes 1–6 hours to form an opinion on.

Manual tuning has some problems. You try something, it looks good, you explore from there. You commit to a direction early based on noisy evidence. You also tend to try things sequentially, and the new idea gets more time than the baseline, or vice versa. You end up with results that are hard to compare. It is the optimizer's curse and the explore-exploit tension from post 3 again.

What I wanted:

1. Every configuration gets the same initial training budget
2. Bad ideas are dropped early, promising ones get more compute
3. A ranked list at the end

## Choosing a search method

Post 3 showed that the noise floor is high and the signal is weak. That makes methods that rely on clean evaluations less attractive. I considered three frameworks:

**Bayesian optimization** (BO, Gaussian processes, TPE[^bergstra_tpe]) models the relationship between hyperparameters and scores, then proposes promising points. This works well when evaluations are cheap and relatively clean. Multi-fidelity variants[^klein_bohb] (BOHB, Fabolas) use cheap, partially trained runs to guide which ones to train fully. That requires the early score to predict the late score. In supervised learning, loss curves are often smooth enough for this to work. RL training curves are messier — they plateau, dip, and sometimes collapse — and post 3 showed that early performance is a weak predictor of later performance. So I gave up on this.

**Random search**[^bergstra] is the safe default, with no assumptions about the objective landscape. But with 8 CPU cores and a 6-hour training budget, I can afford about 8 full-budget runs overnight. Random search over a 4-dimensional space with 8 samples won't cover much.

**Successive Halving** (SHA)[^jamieson] is a middle ground. It starts with many candidates on a cheap budget, prunes the worst, and reinvests in the survivors. It doesn't extrapolate; it just asks "who is doing well now?" and bets that they keep doing well. Post 3 suggests that bet is imperfect: a configuration that looks good after 2 hours might plateau while a slow starter overtakes it. I decided to try it.

## Successive Halving: the algorithm

The idea is simple:

1. Start with N candidates.
2. Train each for a budget B (wall time, FLOPs, or whatever you budget with).
3. Score them all, keep the top 50%, discard the rest.
4. Go to 2 if you still have too many candidates. Otherwise, go to 5.
5. Train the remaining candidates to the full budget and rank them by final score.

In total, the first round costs the most, since all candidates are trained. But each candidate is cheap, and bad ideas are dropped early.

My rung budget $$B$$ was 2 hours of wall time (7200 seconds). After each rung, I scored each candidate on its minimax score (the minimum eval score across opponent counts, as in post 3), averaged over the last 30 minutes before the rung cutoff. If a run overshot the cutoff slightly, only data up to the cutoff counts. Averaging over a window reduces eval noise. The window length is a flag (`--score-window`, 1800 seconds by default).

The implementation is in `rl/run_sha.py`. The runner keeps 8 training processes going in parallel, reads their CSVs to score them, and prunes.

```sh
./rl/run_sha.py --rung-secs 7200 --stop-at 8
```

One practical detail: macOS will sleep the machine during long runs, which pauses training without warning. I added a `caffeinate -i` wrapper that re-execs the script under a macOS power-management hold. I lost one overnight run to sleep before adding it.

## The candidate pool

I defined a single pool of 32 candidates upfront. The pool is a full factorial grid over four axes, with the architecture fixed at `[128, 128, 128, 128]` — four hidden layers of 128 units, wider and deeper than the `[32, 32]` from post 2. Post 3's seed experiment favoured the larger network, with less spread between seeds and a slightly higher final score, so I went larger still.

| Axis | Values |
|------|--------|
| **Activation** | Swish, SwiGLU |
| **Curriculum** | Fixed (5 opponents), Adaptive-mix (3–5 opponents) |
| **Learning rate** | 5×10⁻⁵, 1×10⁻⁴ |
| **Discount factor γ** | 0.99, 0.999 |
| **Seeds** | 2 per configuration |

The adaptive-mix curriculum samples the opponent count per episode between 3 and 5, weighted towards the counts where the bot's recent training score is low.

Everything else was fixed: clip ε = 0.2, entropy coefficient 0.01, eval every 600 seconds with 200 games per opponent count.

That is fewer games than post 3 recommends, and it's a compute trade-off. In the seed experiment, the time limit counted only training, and evaluation came on top. Here the rung budget is wall-clock time including evaluation, so every evaluation takes time from training. With 200 games every 10 minutes, evaluation takes about 3% of the wall time. The 30-minute scoring window holds three evaluations, so a score is based on about 600 games per opponent count.

Why two seeds? Post 3 showed that different seeds can end up at genuinely different policies. Two seeds per configuration won't remove that noise, but they give a rough check on how much of a difference between candidates is due to the configuration and how much is seed.

Why these axes? I expected activation and curriculum to have the largest effects. Learning rate and γ are continuous knobs where a 2× change can matter, so I picked two values each that bracket the range I expected to work. With 2 × 2 × 2 × 2 configurations × 2 seeds = 32 candidates, the grid fits an overnight run on 8 CPU cores.

## Results

After two rounds of halving (32 → 16 → 8), the 8 remaining candidates were trained to the full 6 hours. All of them were scored the same way, over the last 30 minutes of training:

| Rank | Activation | Curriculum | lr | γ | Seed | Score |
|------|------------|------------|----|---|------|-------|
| 1 | Swish | Fixed | 5e-5 | 0.99 | 1 | 0.810 |
| 2 | Swish | Adaptive | 5e-5 | 0.99 | 0 | 0.777 |
| 3 | SwiGLU | Fixed | 5e-5 | 0.99 | 1 | 0.776 |
| 4 | Swish | Fixed | 1e-4 | 0.99 | 1 | 0.756 |
| 5 | SwiGLU | Adaptive | 5e-5 | 0.999 | 0 | 0.746 |
| 6 | Swish | Adaptive | 1e-4 | 0.999 | 0 | 0.746 |
| 7 | Swish | Adaptive | 1e-4 | 0.99 | 1 | 0.743 |
| 8 | Swish | Adaptive | 1e-4 | 0.99 | 0 | 0.740 |

The winner was **Swish activation, fixed curriculum (5 opponents), lr = $$5×10^{-5}$$, $$γ = 0.99$$**, with a minimax score of 0.81 — slightly above the 0.80 target from post 2.

{% include image name="sha_curves.png" alt="SHA learning curves" caption="Minimax eval score over training time for all 32 candidates. Top 10 highlighted. Curves are smoothed (rolling mean of 4 evaluations). The dashed green line marks the 0.80 target." %}

## What the top 8 tell us

There are some patterns in the table. The top four all use γ = 0.99, the top three all use lr = 5×10⁻⁵, six of the eight use Swish, and fixed and adaptive curricula are mixed throughout. I wouldn't read too much into these. The table only contains the candidates that survived pruning, the differences between neighbouring ranks are small, and each row is a single run.

One possible reading of the γ pattern: with γ = 0.99 the bot discounts the future more, and in a game where death comes suddenly and eventually always comes, a shorter horizon may simply be easier to learn. I haven't tested that.

The seeds say more than the configurations do. The eight finalists come from seven different configurations. Only one configuration — Swish, adaptive, lr = 1×10⁻⁴, γ = 0.99 — has both seeds in the final, and those two runs ended up with almost the same score. For the other six, only one of the two seeds made it. That includes the winner: its configuration's other seed did not reach the final.

So a large part of what decides whether a run ends up in the top 8 is the seed, not the configuration. This is consistent with post 3. With one surviving run per configuration in most cases, I can't separate the effect of the configuration from the effect of the seed. A different pair of seeds would quite likely give a different winner. What I can say is that the winning configuration is capable of producing a good bot in 6 hours, which was the goal.

## The winner's training curves

{% include image name="training_winner.png" alt="Winner training curves" caption="Training curves for the winning configuration (Swish, fixed opp=5, lr = 5×10⁻⁵, γ = 0.99), showing the same panels as the post 2 MLP for comparison." %}

Compared to post 2's simple MLP (1 hour, `[32, 32]`, minimax 0.67):

- **Eval scores**: roughly 0.8–0.9 across opponent counts, vs 0.67–0.73. The spread across opponent counts is fairly small, so the bot didn't just learn to win the easy games.
- **Explained variance**: around 0.87, up from 0.80. The critic is better calibrated. Some return variance remains unexplained, which is expected given the randomness in spawn positions, gap timing, and opponent behavior.
- **Entropy**: around 0.5, down from 0.70. The policy is more decisive but hasn't collapsed. With 3 actions (left/straight/right) the maximum entropy is ln(3) ≈ 1.1, so the policy still has real uncertainty about which action to take. That seems reasonable, since the right turn depends on context.
- **Clip fraction**: around 0.05, up from 0.03. Updates push a bit harder against the PPO trust region, but well within the normal range.
- **Game length**: eval ticks drop a lot for 1-opponent games as training progresses. The bot learns to hunt and eliminate its single opponent rather than just survive. The effect is visible with 2 opponents too, but goes away with more. The reward explains why: each eliminated opponent gives a reward of 1/k (k = number of opponents), so in 1v1 a kill is worth a full unit of reward, much more than the small per-tick survival reward. With γ = 0.99, a quick kill is worth more than a long survival. This may also be overfitting to the heuristic in 1v1 — the bot could be exploiting how the heuristic behaves in open space, and those short wins might not carry over to stronger opponents.

The bot scores around 0.8 or above everywhere, mostly because it is good at not dying. That's tactics (wall avoidance, gap use, reading trails), not strategy (region claiming, modelling opponents). Self-play, in the next post, is where opponent-aware strategy might emerge.

## Conclusions

### What I learned

**Two seeds are not enough.** Two seeds per configuration was the minimum, and the top 8 show that it doesn't let me rank similar configurations. Four seeds would help, at the cost of halving the grid or doubling the wall time.

**Set the rung length based on what you can distinguish.** Post 3's seed experiment suggested about 30 minutes for a small network and about 2 hours for the `[64, 64, 64]` network, so I used 2-hour rungs. That was long enough to drop clearly bad candidates, and short enough to fit 32 candidates overnight. But the `[128]⁴` network is larger still and slower to converge, so a 3-hour first rung would probably give a more reliable first cut.

**Budget your compute for the question you're asking.** The search took about 14 hours on 8 cores. What came out of it is a configuration that works, and a clear picture of how much seeds matter. It did not give a reliable ranking of the configurations. If you just want something that beats a fixed opponent on your training metric, train the `[32, 32]` from post 2 for an hour and move on. Post 6 shows that this is not the same as a stronger player. Systematic search is useful when you want more confidence in the answer, and even then you need enough seeds to get it.

### What's next

The search found a configuration that trains a bot that beats the heuristic across all opponent counts in 6 hours. But the bot is trained only against heuristics, so it is optimized for exploiting heuristic weaknesses, not for playing well in general.

To push further, more hyperparameter search doesn't look like the best path. The finalists are close to each other, and seed noise is as large as the differences between them. The bottleneck is probably elsewhere: observation design, reward shaping, or training against stronger opponents.

That last option — training against stronger opponents — is the subject of the [next post]({% post_url 2026-12-22-aktakurvan-self-play %}). What happens when we start self-play from this trained base? Do successive generations keep improving?

## References

[^jamieson]: Jamieson & Talwalkar, *Non-stochastic Best Arm Identification and Hyperparameter Optimization*, AISTATS, 2016.
[^bergstra_tpe]: Bergstra et al., *Algorithms for Hyper-Parameter Optimization*, NeurIPS, 2011. Introduces TPE.
[^bergstra]: Bergstra & Bengio, *Random Search for Hyper-Parameter Optimization*, JMLR, 2012. Shows that random search is more efficient than grid search when only a few hyperparameters matter.
[^klein_bohb]: Falkner et al., *BOHB: Robust and Efficient Hyperparameter Optimization at Scale*, ICML, 2018. Combines Bayesian optimization with Hyperband for multi-fidelity search.
