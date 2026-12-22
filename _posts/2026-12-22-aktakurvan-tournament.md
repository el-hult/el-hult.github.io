---
title: "Akta kurvan! — The Grand Tournament (Part 6)"
date: 2026-12-22 12:06:00 +0100
tags: ['rust', 'reinforcement-learning', 'evaluation', 'weng-lin', 'agentic-dev', 'akta-kurvan']
---

This is the sixth and last part of a series about building `akta kurvan!`, a Rust clone of [Achtung, die Kurve!](https://en.wikipedia.org/wiki/Achtung,_die_Kurve!), and training bots with reinforcement learning to play it. The code is on [GitLab](https://gitlab.com/dirrelito/aktakurvan). In the [previous post]({% post_url 2026-12-22-aktakurvan-self-play %}), I trained bots with self-play. Their scores against the heuristic didn't tell me whether they were better players in general. Now it's time to put all the bots in the same game and see how they compare.

The question this post answers is: **after all of that training, what do we actually have?**

## Why a tournament at all?

The evaluation metric I used throughout training — the fraction of opponents outlasted, minimized over opponent counts — was a reasonable proxy for skill. It was useful for curriculum decisions and for spotting stalled runs. But it measures each bot against the *same fixed opponent* (the heuristic) only. A bot can be good at beating the heuristic and still be vulnerable to a different playstyle. Training evaluations tell you about progress on a specific task.

There is also the noise problem from post 3. Individual training evaluations are noisy, and to get stable estimates I needed many more games, against a variety of opponents.

The tournament addresses both: put every bot in the same all-vs-all competition, play enough rounds that the noise averages out, and use a rating system that handles multiplayer games.

## Why Weng-Lin?

The most common skill metric is the Elo system. Each player has a score, called their Elo. When winning it goes up, when losing it goes down. The amount it changes by is determined by the Elo difference between you and your opponent. It is only defined for single-opponent games like chess and tennis.
But Akta kurvan! has up to 6 players at once, with a placement order (first to die through last alive), not a win/lose outcome.

You could force Elo to work by splitting each game into all pairwise comparisons: if A finishes above B, that counts as a win for A over B. But those comparisons aren't independent games. They're correlated observations from the same round.

Weng-Lin[^wenglin] handles multiplayer games directly. It treats the full placement order of a game as one observation. Each bot has a rating and an uncertainty, and after each game the update uses the whole placement order, with the uncertainty shrinking as more games are played.

The uncertainty is useful. Instead of a point estimate like "bot A has Elo 1523", you get something like "bot A has rating 25.4, with a 95% interval of 24.7–26.1" (rating ± 2 × uncertainty). When two intervals don't overlap, I treat the difference as clear. When they overlap, it doesn't mean the bots are equal, only that this tournament can't separate them.

The implementation uses the [`skillratings`](https://crates.io/crates/skillratings) crate, which supports Weng-Lin with multiple teams.

## Tournament design

The tournament structure is:

- **All bots in one pool.** Each round is a 6-player game drawn from the full pool.
- **Round-robin scheduling.** In each cycle, the bots are randomly shuffled and split into lobbies of 6, so every bot plays once per cycle.
- **500 cycles.** With 54 bots, that's 9 lobbies per cycle and 4,500 rounds in total. Each bot plays exactly 500 games.
- **Same game config as training**, except `start_countdown_ticks: 0` to skip the pre-round delay. Rounds are capped at 4,096 ticks; bots still alive at the cap share the top placement.
- **Greedy play.** The ML bots always take their highest-scoring action. The heuristic plays as usual.

The tournament runs as its own binary, headless and in pure Rust:

```sh
cargo run -p rl --release --bin tournament -- --rounds-per-bot 500
```

No GPU is needed; inference for these small networks is fast on CPU. All 4,500 rounds finished in about 45 minutes.

## The bots

The tournament includes 54 bots from every stage of the project. Rather than choosing a small set, I let the tournament pick up every checkpoint in `bots/`, plus the final checkpoint of every run in `experiments/`, `selfplay/` and `training/`.

| Group | Bots | Architecture | Training |
|-------|------|-------------|----------|
| Heuristic (post 1) | 1 | hand-coded | — |
| Early RL bots (post 2) | 4 | linear, [32, 32] ReLU | PPO vs heuristic |
| Hyperparameter search (post 4) | 32 | [128]⁴ Swish/SwiGLU | PPO vs heuristic, 2–6 h |
| Self-play fine-tuning (post 5) | 8 (+1 duplicate) | [128]⁴ Swish | post 4 winner + self-play, 6 h |
| AktaZero (post 5) | 8 | [128]⁴ Swish | self-play from scratch, 12 h |

The early RL group contains the two bots from post 2 (`linear_blog`, 5 minutes, and `mlp_blog`, 1 hour) plus two older bots with the same architectures that were lying in `bots/` (`linear`, `simple_mlp`). The search group contains all 32 candidates, each at the point where it stopped: 2, 4, or 6 hours. One fine-tuned bot, sp6, ended up in the tournament twice — once from `selfplay/` and once as a copy in `bots/`. The two files are byte-identical. I left it in as an accidental check of the tournament's noise.

## Results

Here is a selection of the 54 ratings, with representatives from each group:

| Rank | Bot | Group | Rating | 95% interval |
|------|-----|-------|--------|--------|
| 1 | `sp8` | Self-play fine-tuning | 28.6 | 27.3–29.9 |
| 3 | `sha_swish_fix_lr5e-05_g0.999_s1` | Hyperparameter search | 28.5 | 27.2–29.8 |
| 6 | `spz4` | AktaZero | 27.9 | 26.6–29.1 |
| 13 | `sha_swish_fix_lr5e-05_g0.99_s1` | Post 4 winner | 26.8 | 25.5–28.1 |
| 50 | `simple_mlp` | Early RL (older) | 21.5 | 20.2–22.8 |
| 51 | `heuristic` | Hand-coded | 20.2 | 18.9–21.5 |
| 52 | `mlp_blog` | Post 2 MLP | 20.2 | 18.9–21.5 |
| 54 | `linear_blog` | Post 2 linear | 17.0 | 15.6–18.4 |

The ratings fall into rough tiers:

**Top (about 27–29).** All eight fine-tuned self-play bots, one search candidate, and the best AktaZero bot. The ten bots in this tier have overlapping intervals, so their order within it isn't meaningful.

**Middle (about 22–27).** The rest of the search candidates and the AktaZero bots, mixed together.

**Bottom (about 17–22).** The early RL bots and the heuristic.

The duplicated sp6 landed at ranks 10 and 11, a small fraction of a rating point apart. That is consistent with the intervals, and a useful reminder that neighbouring ranks are not real differences.

### What the tournament shows

**Self-play fine-tuning gives the strongest bots, consistently.** All eight fine-tuned bots are in the top tier, well above the heuristic. They also all rate above their starting point, the post 4 winner, though for each individual bot the intervals overlap with it. One caveat: the fine-tuned bots also got more training, about 4.5 hours of a 6-hour run. Without a control run that continued training the post 4 winner against the heuristic only, I can't say how much of the gain comes from self-play and how much from the extra training.

**The post 2 MLP doesn't beat the heuristic.** During training, it improved steadily on the evaluation metric. In the tournament it rates the same as the heuristic. The training metric was measuring how well it beat one opponent, not how well it plays in general. The post 2 linear bot is clearly below the heuristic.

**AktaZero varies a lot between runs.** The eight AktaZero bots are spread across the top and middle tiers. The best one is in the top tier, the worst is below many search candidates that had less training time.

**Scores against the heuristic are a weak guide to tournament strength.** The post 4 search picked `sha_swish_fix_lr5e-05_g0.99_s1` as its winner. In the tournament it ranks 13th. The search candidate at rank 3 is the same configuration with γ = 0.999 — a run the search pruned after 4 hours, because its score against the heuristic had dropped. Similarly, post 5's ordering by heuristic score doesn't carry over: the best fine-tuned bot by that measure (sp7) is 4th here, and the best AktaZero bot here (spz4) was in the bottom half of its table. Within the search candidates, heuristic score and tournament rating are correlated, but only moderately. Across all ML bots, the correlation is weak.

## Compute

All training ran on an M1 Max, mostly with 8 runs in parallel. For the runs in this series:

| Stage | Wall-clock time | Best rating |
|-----|-----------|-------------|
| Heuristic (post 1) | — | 20.2 |
| Post 2 bots | about 1 h | 20.2 |
| Seed experiment (post 3) | about 4 h | — |
| Hyperparameter search (post 4) | about 14 h | 28.5 |
| Self-play fine-tuning (post 5) | 6 h (on top of the search) | 28.6 |
| AktaZero (post 5) | 12 h | 27.9 |

On top of that came development runs and false starts that I didn't track, so this is a lower bound.

The largest jump came with the search stage: the best bot went from heuristic level to the top tier. That stage changed three things at once: the larger `[128]⁴` network, which I chose because post 3's seed experiment favoured a larger network; 2–6 hours of training; and the selection by the search. I can't separate them. The search's own pick ranked 13th, so the selection itself probably contributed less than the network and the training time. Self-play fine-tuning added little at the top, but it lifted all eight runs into the top tier, which makes it the most reliable step, with the caveat about extra training time above. AktaZero used twice the time of fine-tuning and gave weaker, more variable results — though it started from nothing.

If I were budgeting compute for a similar project, I'd train a larger network for longer first, use a cheap search mainly to drop bad configurations, then fine-tune the result, and not train from scratch when a good starting point exists.

## What kind of play did the bots learn?

In post 2, I distinguished between tactics (don't crash, use gaps, mind the turning radius) and strategy (region claiming, wall hugging, adapting to opponents).

From watching games, my impression is that all the ML bots learned decent tactics. They rarely crash into walls, they use gaps, and they respect their turning radius. That is what the reward directly encourages: a small reward per tick alive, and a reward for each opponent that dies.

Strategy is mostly absent. The bots don't systematically claim areas or cut off space. They occasionally make aggressive moves, like cutting in front of a nearby opponent, but these look more like learned reflexes than planning.

This fits the observation space and the reward. The features describe the bot's surroundings (arc clearances, ring/sector densities) but not the global structure of the board, and the reward is about surviving, not controlling space. Training was also dominated by 5-opponent games, where the board fills up quickly and tactics matter more than planning.

## Training metrics vs tournament results

The main lesson from the tournament is that the training metric and the tournament rating measure different things.

The training metric measures how many *heuristic* opponents a bot outlasts. Optimizing it produces bots that are good against the heuristic. The tournament shows that this only partly transfers to playing against other ML bots: the post 2 MLP is the clearest example, and the search's own winner ranking 13th is another. Self-play bots are trained against ML opponents, and they do best here.

This is a general point. If you evaluate only against one opponent, you measure how well your bot does against that opponent. A tournament against varied opponents is a better measure of general skill.

The game size also differs. The training metric takes the minimum over 1 to 5 opponents, while every tournament game has 6 players. Some of the gap between the two may come from that.

## What worked

Some choices held up across the whole project.

**The engine/app/rl split.** Keeping game logic in a dependency-free `engine` crate made it easy to run many games during training without rendering. The GUI in `app` stays light and compiles fast.

**Handcrafted features.** The handcrafted observation space was the right call for this hardware. The features are fast to compute and capture most of the relevant structure. In the tournament, a linear policy on those features ends up below the heuristic, but a deeper MLP on the same features, with search and self-play, ends up well above it.

**CSV logging.** Every training metric went into a CSV file. That made training inspectable at any point, by me and by the AI agent. When a run behaved unexpectedly, I could give the CSV to the agent and get a diagnosis. Structured text formats work well when an LLM is part of the workflow. These posts were also checked against those CSVs.

**SHA for hyperparameter search.** Successive Halving dropped clearly bad configurations early and spent most of the compute on the promising ones. It didn't reliably pick the best configuration, though: the tournament prefers a candidate it pruned. With noisy evaluations, SHA is a good filter, not a good selector.

## On agentic development

This whole project was developed with Claude Code as the main coding assistant. Looking back across the series, a few patterns stand out.

**Agentic development is very good for getting started in unfamiliar territory.** Getting a macroquad GUI working, benchmarking candle against tch-rs, implementing Weng-Lin ratings, setting up the safetensors format — all of this went much faster than it would have without an agent. Things I'd never touched before became accessible.

**The agent needs anchors.** The requirements document and ADR from post 1 were essential. Without them, the agent would drift: adding features nobody asked for, making architectural decisions that contradicted earlier ones, or optimizing things that didn't matter. Written constraints that the agent could refer to kept the project coherent across many sessions.

**Supervision is necessary.** The agent's code was often functionally correct but architecturally awkward. The CSV column-ordering bug — wrong values in the wrong columns, plausible-looking numbers, only caught by cross-checking the CSV spec against the training curves — is a good example. An agent can produce code that looks right and passes local tests while containing a systematic error. The way to catch these is to design for inspectability: CSV logs, unit tests on game mechanics, regression tests on bot behaviour.

**The agent doesn't notice when something feels off.** There were moments in training where the curves looked plausible but felt wrong — entropy dropping faster than it should, a suspiciously high win rate against one opponent. Those intuitions came from prior experience with RL. The agent could carry out the debugging steps I asked for, but it didn't start them on its own. Judging what is surprising was still my job.

## Conclusions

### What I learned

Looking back at the whole project — game development, training, hyperparameter search, self-play, and evaluation — a few things stand out.

**Run the tournament earlier.** I used training evaluation scores as the main metric in the search and the self-play comparisons. They were noisy and tied to the heuristic. A quick tournament after each training phase would have given clearer answers. The tournament is cheap — under an hour for all 54 bots.

**Select bots by tournament, not by peak eval.** A single high evaluation is mostly noise. If you need to pick a checkpoint, compare final (or periodic) checkpoints head-to-head.

**Separate self-play from extra training.** The self-play stage added both a new kind of opponent and more training time. A control run, continuing the post 4 winner against the heuristic only, would have told them apart.

**Accept the training ceiling earlier.** At some point in an RL project on consumer hardware, the next real improvement needs more compute or a different approach. It's better to recognize that and spend the effort on evaluation and analysis.

### Series recap

If you want a shortcut back to the different parts, here it is:

1. **[Building the game]({% post_url 2026-12-22-aktakurvan-building-the-game %})** — Rust, macroquad, engine/app/rl architecture, the heuristic bot, collision detection bugs
2. **[Training the first RL bot]({% post_url 2026-12-22-aktakurvan-rl-training %})** — PPO, observation space iterations, five opponents from the start, profiling CPU/GPU, first bot that beats the heuristic in training evaluation
3. **[Training noise]({% post_url 2026-12-22-aktakurvan-training-noise %})** — Seed variance, evaluation noise, why individual eval readings can't be trusted
4. **[Hyperparameter search]({% post_url 2026-12-22-aktakurvan-hyperparameter-search %})** — Successive Halving over a single candidate pool, and how much the seeds matter
5. **[Self-play]({% post_url 2026-12-22-aktakurvan-self-play %})** — Opponent pools, fine-tuning the search winner with self-play, and training from scratch (AktaZero)
6. **This post** — the tournament, Weng-Lin ratings, retrospective

The code is on [GitLab](https://gitlab.com/dirrelito/aktakurvan). A few of the bots are in `bots/` as safetensors files, including one of the self-play bots — load them and play against them in the GUI. The tournament runner is `cargo run -p rl --release --bin tournament -- --rounds-per-bot 500`.


### Outlook

I managed to train an RL bot with self-play. On a laptop. That was cool! And the best bot sits comfortably above the handwritten bot in competitions. But there is a ceiling, visible both in the training curves and in the tournament: the top tier is tightly packed.

If I were to push further, the most promising direction seems to be a different observation space. The current bots see handcrafted features — arc clearances, ring/sector densities, gap timing — but not the board itself. A model that sees the board could learn spatial patterns that the features miss: territory, opponent trajectories, gap timing relative to the board geometry.

Such a model would be larger, and training it would need a dedicated GPU and longer training time. Combined with game simulation spread over all CPU cores, feeding experience to the GPU trainer, the training loop would be much faster.

None of that was in scope for this project. The goal was "can I train something better than a hand-coded bot on my laptop", and the answer is yes, by a clear margin.

## References

[^wenglin]: Weng & Lin, *A Bayesian Approximation Method for Online Ranking*, Journal of Machine Learning Research, 2011. The rating system used in the tournament.
