---
title: "Akta kurvan! — Self-play (Part 5)"
date: 2026-12-22 12:05:00 +0100
tags: ['rust', 'reinforcement-learning', 'self-play', 'ppo', 'machine-learning', 'akta-kurvan']
---

This is part 5 of a six-part series about building `akta kurvan!`, a Rust clone of [Achtung, die Kurve!](https://en.wikipedia.org/wiki/Achtung,_die_Kurve!), and training bots with reinforcement learning to play it. The code is on [GitLab](https://gitlab.com/dirrelito/aktakurvan). In the [previous post]({% post_url 2026-12-22-aktakurvan-hyperparameter-search %}), I found a configuration that trains a bot that beats the heuristic. Now: can self-play push the bot further?

## Why self-play?

Post 4's winner — a `[128]⁴` Swish network trained with a fixed curriculum (5 opponents), lr = 5×10⁻⁵, γ = 0.99 — scores a minimax of about 0.81 against the heuristic bot. But "beats the heuristic" isn't the same as "plays well". The heuristic has clear weaknesses: it looks ahead along three fixed arcs (left, straight, right) and picks the one with the most free space, with no opponent modelling and no region claiming. A bot trained only against it can overfit to those weaknesses. This is the *best response* problem: the bot converges to the best counter-strategy for one specific opponent, which may be poor against anything else.

Self-play addresses this by training against snapshots of the bot's own past. If the bot discovers an exploit, later opponents in the pool will have it too, which pushes towards counter-strategies. This is the core loop behind AlphaGo[^alphago], AlphaZero[^alphazero], AlphaStar[^alphastar], and OpenAI Five[^five] — train against yourself, save snapshots, train against the snapshots.

The risks are well known. **Strategy cycling**: rock beats scissors beats paper beats rock, with no net progress. **Forgetting**: if old snapshots leave the pool, the bot may forget how to beat old playstyles. **Collapse**: bot and opponents converge to one narrow strategy and lose diversity. AlphaStar addressed these with Prioritized Fictitious Self-Play (PFSP) and distinct agent roles. OpenAI Five used a simpler scheme: 80% latest snapshot, 20% earlier ones. Both had large, growing pools and a lot of compute. On a laptop, the pool has to be bounded.

## Method

### Opponent pool

My implementation (`rl/src/pool_bot.rs`) keeps a fixed-size pool of weight snapshots. Every 10 PPO updates, the current actor's weights are added. When the pool is full, a random snapshot is evicted. With random eviction, the age of the snapshots in the pool follows a geometric distribution, so the pool keeps a mix of recent and old snapshots. FIFO eviction would keep only the most recent ones, which is the forgetting risk above. When fine-tuning, the pool starts with the starting checkpoint in it.

Opponent selection is PFSP-style: each snapshot tracks an EMA of how well the agent does against it, and snapshots are sampled with weight `1 - win_rate`. Snapshots the agent already beats are sampled less.

In a given game, all opponents are copies of the same snapshot. Pool bots also play greedily — they always take their highest-scoring action instead of sampling — so a given snapshot plays deterministically.

`PoolBot` is plain Rust inference on raw `f32` matrices, without candle. This matters for throughput: with 5 opponents and 32 parallel environments, that's 160 opponent forward passes per environment step.

The `--heuristic-frac` parameter sets the fraction of games played against heuristic bots instead of pool bots. With 0.5, about half the games are against heuristics and half against a snapshot. With 0.0, it is pure self-play.

### Experimental design

I ran two experiments.

**Fine-tuning.** Start from the post 4 winner and fine-tune with self-play for 6 hours. Does self-play improve an already-trained bot?

**AktaZero.** Train from random initialization with pure self-play for 12 hours. Can self-play alone, without ever seeing the heuristic, produce a strong bot?

Both experiments use a 2³ = 8 factorial grid with one run per configuration, but the axes differ.

**Fine-tuning** varies pool size, heuristic fraction, and discount factor, with lr fixed at 5×10⁻⁵:

| Axis | Values |
|------|--------|
| `pool_size` | 20, 100 |
| `heuristic_frac` | 0.0, 0.5 |
| `gamma` | 0.99, 0.999 |

Heuristic fraction controls the balance between the stable heuristic signal and the self-play signal. γ is interesting because 0.99 did well against the heuristic in post 4, but self-play might reward longer horizons.

**AktaZero** replaces heuristic fraction with learning rate, since `heuristic_frac` is always 0.0 here:

| Axis | Values |
|------|--------|
| `pool_size` | 20, 100 |
| `gamma` | 0.99, 0.999 |
| `lr` | 5×10⁻⁵, 1×10⁻⁴ |

Training from scratch against weak early opponents is a different regime from post 4, and a higher learning rate might help early on.

All other settings match the post 4 winner: `[128, 128, 128, 128]` Swish, fixed curriculum with 5 opponents, clip ε = 0.2.

The runs are managed by `rl/run_selfplay.py`, which runs all 16 with at most 8 in parallel. A single fine-tuning run (sp3: pool=20, heuristic_frac=0.5, γ=0.99) looks like this:

```sh
target/release/train \
    --name selfplay/sp3 \
    --resume bots/sha_swish_fix_lr5e-05_g0.99_s1_latest \
    --self-play \
    --pool-size 20 \
    --heuristic-frac 0.5 \
    --gamma 0.99 \
    --curriculum fixed \
    --opp-count 5 \
    --lr 5e-5 \
    --clip-epsilon 0.2 \
    --cpu \
    --time 21600
```

For AktaZero runs, drop `--resume`, add `--config rl/configs/sha_winner.json` (the `[128]⁴` Swish config) and `--force`, and set `--time 43200`.

### Evaluation metric

I rank configurations by an EMA (span 10) of `eval_min`, the minimum eval score across opponent counts. It's the same minimax metric as in post 4, but smoothed with an EMA over individual evaluations instead of a 30-minute window, and with 100 eval games per opponent count instead of 200. `run_selfplay.py` doesn't set the evaluation options, so the training binary's defaults applied: 100 games per opponent count, roughly every minute of training. The EMA over about 10 evaluations then rests on a similar number of games as post 4's 30-minute window. The tables report the EMA at the end of training.

The frequent evaluation has a cost. The time limit counts wall-clock time, and evaluation, including the pool eval below, took about a quarter of it. The 6-hour fine-tuning runs got about 4.5 hours of actual training, and the 12-hour AktaZero runs about 9.

For self-play, this metric doesn't have to increase steadily. Strategy cycling can cause temporary drops, and the score only measures performance against the heuristic.

The runs also log a *pool eval*: 50 games against opponents sampled from the run's own pool, the same way as during training. So it is PFSP-weighted towards the snapshots the agent struggles with, and for runs with `heuristic_frac` = 0.5 about half of those games are against heuristics. Each run also has its own pool. The pool eval is useful for seeing trends within a run, less so for comparing runs.

## Results: fine-tuning

| Name | pool | heur_frac | γ | EMA minimax | Updates |
|------|------|-----------|-------|-------------|---------|
| sp7  | 100  | 0.5       | 0.99  | **0.764** | 1065 |
| sp3  |  20  | 0.5       | 0.99  | 0.746 | 1072 |
| sp8  | 100  | 0.5       | 0.999 | 0.724 | 1064 |
| sp2  |  20  | 0.0       | 0.999 | 0.719 | 545 |
| sp1  |  20  | 0.0       | 0.99  | 0.717 | 545 |
| sp6  | 100  | 0.0       | 0.999 | 0.698 | 547 |
| sp4  |  20  | 0.5       | 0.999 | 0.691 | 1054 |
| sp5  | 100  | 0.0       | 0.99  | 0.676 | 540 |

{% include image name="sp_finetune_curves.png" alt="Fine-tune training curves" caption="EMA minimax against the heuristic (top) and pool eval (bottom) for the two mixed runs (heuristic_frac = 0.5, solid) and the two pure self-play runs (heuristic_frac = 0.0, dashed) with γ = 0.99. The dotted line marks the post 4 winner." %}

All runs start from the same checkpoint at around 0.8 and drop within the first half hour. The optimizer state is loaded on resume, so the drop isn't from resetting Adam; the training opponents changed, and the policy moves with them. By the end of the 6 hours, all eight are below where they started.

The mixed runs end up highest. Compare sp7 and sp5, which differ only in heuristic fraction: sp7 stays roughly level after the initial drop, while sp5 keeps declining against the heuristic even as its pool eval rises. Note that the mixed runs also do about twice as many PPO updates in the same time, since heuristic opponents are much cheaper to simulate than pool bots. So the heuristic fraction is confounded with compute.

For γ and pool size, there is no consistent pattern. Each configuration is a single run, and the differences are similar in size to the seed noise from posts 3 and 4.

The pool-size axis also tests something narrower than its name suggests. A snapshot is added every 10 updates, so the 20-slot pool fills after about 200 updates and from then on holds a random subset of 20 snapshots. The 100-slot pool never filled in the pure self-play fine-tuning runs (about 55 snapshots), filled only near the end of the mixed runs (around update 990 of about 1065), and filled after roughly 70–85% of training in the AktaZero runs. So for most of training, the comparison is between a random 20 snapshots and all snapshots so far, not between two full pools of different sizes.

## Results: AktaZero

| Name | pool | γ | lr | EMA minimax | Updates |
|------|------|-------|--------|-------------|---------|
| spz6 | 100  | 0.999 | 5×10⁻⁵ | **0.667** | 1197 |
| spz2 |  20  | 0.999 | 5×10⁻⁵ | 0.666 | 1173 |
| spz8 | 100  | 0.999 | 1×10⁻⁴ | 0.653 | 1186 |
| spz5 | 100  | 0.99  | 5×10⁻⁵ | 0.646 | 1384 |
| spz3 |  20  | 0.99  | 1×10⁻⁴ | 0.645 | 1257 |
| spz4 |  20  | 0.999 | 1×10⁻⁴ | 0.634 | 1147 |
| spz1 |  20  | 0.99  | 5×10⁻⁵ | 0.629 | 1464 |
| spz7 | 100  | 0.99  | 1×10⁻⁴ | 0.611 | 1426 |

{% include image name="sp_zero_curves.png" alt="From-scratch training curves" caption="EMA minimax against the heuristic (top) and pool eval (bottom) for the two best (solid) and two worst (dashed) AktaZero runs over 12 hours. All runs are pure self-play. The dotted line marks the post 4 winner." %}

The bots learn. They start near zero against the heuristic and reach the low-to-mid 0.6s after 12 hours, without ever having played it. Self-play alone teaches them to survive.

They don't get as good as the heuristic-trained bots, though. After 12 hours, they are around where the post 4 runs were after a couple of hours, or below.

The curves show an interesting crossover. The two γ = 0.99 runs (dashed) are ahead between roughly hours 2.5 and 6. The two γ = 0.999 runs (solid) catch up around hour 6–7 and then pull ahead. The top three runs in the table all use γ = 0.999. Most runs are still improving slowly at hour 12.

## Comparing the champions

The best fine-tuned bot is **sp7** (pool = 100, heuristic_frac = 0.5, γ = 0.99). The best AktaZero bot is **spz6** (pool = 100, γ = 0.999, lr = 5×10⁻⁵).

Neither beats the post 4 winner against the heuristic. That is expected to some degree: both were trained, partly or fully, against other opponents. Whether they are better players in general can only be tested head-to-head.

## Conclusions

### What I learned

**Don't judge self-play only by a fixed-opponent score.** It only measures performance against that opponent, and strategy cycling can cause temporary drops.

**Self-play needs a control run.** The fine-tuned bots got more training on top of the post 4 winner, and they also switched to self-play. To tell the two apart, I should have continued training the post 4 winner against the heuristic only, for the same time.

**Mixing in the heuristic also changes the compute.** The runs with half heuristic opponents ended highest against the heuristic. But heuristic opponents are cheaper to simulate, so those runs also did about twice as many PPO updates. I can't tell which of the two made the difference.

**One run per configuration says little.** The γ and pool-size differences are the same size as the seed noise from posts 3 and 4, so I can't say anything about them.

**Check what an axis actually compares.** With a snapshot every 10 updates, the 100-slot pool was not full for most of the training, so the pool-size axis compared "random 20" with "everything so far". That is a reasonable comparison, but I should have designed it as one.

### What's next

So far I've compared bots by `eval_min`, their worst-case score against the heuristic. That metric is specific to the heuristic opponent. A bot that scores well against the heuristic might still lose to a self-play bot. The pool eval doesn't solve this either, since each run evaluates against its own pool.

To know which bot is actually strongest, I need to put them all in the same game. In the [next post]({% post_url 2026-12-22-aktakurvan-tournament %}), I'll run a head-to-head tournament.

## References

[^alphago]: Silver et al., *Mastering the game of Go with deep neural networks and tree search*, Nature, 2016.
[^alphazero]: Silver et al., *Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm*, 2017.
[^alphastar]: Vinyals et al., *Grandmaster level in StarCraft II using multi-agent reinforcement learning*, Nature, 2019.
[^five]: Berner et al., *Dota 2 with Large Scale Deep Reinforcement Learning*, 2019.
