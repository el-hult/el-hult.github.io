---
title: "Akta kurvan! — When can you trust a training run? (Part 3)"
date: 2026-12-22 12:03:00 +0100
tags: ['rust', 'reinforcement-learning', 'hyperparameter-search', 'statistics', 'agentic-dev', 'akta-kurvan']
---

This is part 3 of a six-part series about building `akta kurvan!`, a Rust clone of [Achtung, die Kurve!](https://en.wikipedia.org/wiki/Achtung,_die_Kurve!), and training bots with reinforcement learning to play it. The code is on [GitLab](https://gitlab.com/dirrelito/aktakurvan). In the [previous post]({% post_url 2026-12-22-aktakurvan-rl-training %}), I got a simple MLP that beats the heuristic bot on the training metric. The eval curves were still climbing at the end — more training or a better architecture could push further. But which architecture? Which hyperparameters?

Before I could answer that, I had to answer a prior question: when can you even compare two training runs?

## The noise problem

My first attempt at hyperparameter search was Successive Halving (SHA)[^jamieson]: start with many candidates, train each for a short rung, prune the bottom half, repeat. I ran a grid of 92 configurations (different architectures, curricula and learning rates) for 10 minutes each and ranked them. The ranking was meaningless.

The between-group spread (variation across different architectures and hyperparameters) was 0.086. The within-group spread (variation across curriculum×lr combinations within the same architecture family) was 0.084. At 10 minutes, the architecture family explained essentially none of the spread. That alone doesn't prove the ranking was noise, but the seed experiment below shows that at this point seed differences dominate.

In hindsight it was clear enough. At 10 minutes of training, the bot has seen maybe 60 PPO updates. The weights are still close to their random initialization. Two runs of the *same* config with different random seeds will look as different as two runs of *different* configs. There's no signal to prune on.

## Three sources of noise

Training runs are noisy for (at least) three distinct reasons:

**Initialization noise.** Neural network weights start random (Kaiming uniform in my case). Different initial weights → different early optimization trajectories → different performance at any fixed training time. This is the dominant noise source early in training and shrinks as policies converge to similar solutions.

**Training noise.** Stochastic gradient descent, random game outcomes (starting positions, gap timing), random opponent behavior. Each PPO update uses a different batch of experience. This adds jitter throughout training but doesn't cause persistent divergence between runs.

**Evaluation noise.** Each evaluation plays $$m$$ games per opponent count by default. With $$m=100$$ Bernoulli-ish trials at success rate $$p \approx 0.7$$, the standard error is $$\sqrt{p(1-p)/m} \approx 0.046$$, giving a 95% confidence interval of $$\pm 0.09$$. That's huge — two evaluations of the *same* policy can differ a lot just from game randomness. Since we take the minimum across 5 opponent counts (the evaluation metric), we reduce the variance by a bit, but not dramatically so. We will use $$m=500$$ to improve the situation somewhat. The actual score is not Bernoulli, so the variance here is an upper bound.

Trying to rank candidates based on this signal after a short run of training seems hopeless. We need longer than my initial 10-minute attempt. But how long?

## Quantifying the noise: the seed experiment

To find when signal emerges from noise, I ran the same configuration 8 times, with different weight initialization and different training randomness each time. I did this for two different architectures.

```sh
./rl/seed_variance.py run --config rl/configs/simple.json --n-seeds 8 --time 7200 \
    --out-dir experiments/seed_variance_simple
./rl/seed_variance.py run --config rl/configs/bigger.json --n-seeds 8 --time 7200 \
    --out-dir experiments/seed_variance_bigger
./rl/seed_variance.py analyze --dirs experiments/seed_variance_simple \
    experiments/seed_variance_bigger
```

All 8 seeds per config train in parallel on separate CPU cores — 2 hours each.

{% include image name="seed_variance.png" alt="Seed variance across 8 seeds of the simple MLP, and comparison with a larger network" caption="Five panels. Two configs: simple [32, 32] ReLU and bigger [64, 64, 64] Swish. Panel (1), at the top, shows eight eval curves overlaid for the simple config. (2) shows the between-seed variance estimate for the simple model, compared to the eval noise floor computed by bootstrapping. (3) and (4) are the same for the bigger model. (5) shows the moving window average for both models, with noise estimates." %}

For the simpler model, the between-seed variance shrinks after 10 minutes, but never goes away. For the larger networks, the noise takes even longer to go away, but it becomes smaller over time. The noise decomposition panels (2) and (4) show why.

The insight is we need a lot of time for the between-run noise to stop dominating. My 10-minute SHA rungs were fundamentally too short — at that point, seed differences swamp any signal from hyperparameters. For the smaller model 30 minutes might do. For the larger architecture, 2 hours would be good. The eval noise remains even when the networks improve. Ranking similar configurations is very hard.

The comparison panel (bottom) reveals a second finding. The [64, 64, 64] Swish network starts slower — it trails the simple MLP for the first hour as its larger parameter space takes longer to organize. But it catches up and finishes slightly higher. By 2 hours, its between-seed std band is noticeably tighter than the smaller network's. The larger network converges to more similar solutions across different initializations.

This fits loosely with the overparameterization literature. Du et al.[^du_overparameterized] proved that gradient descent from random initialization reaches a global minimum of the training loss when the network is wide enough, for fully connected networks, ResNets and convolutional ResNets. That result is about supervised training loss, not RL, but I think it gives the right intuition. A larger network and longer training time is better than many runs of small networks.

## What this means for hyperparameter search

The seed experiment reveals a tension at the core of hyperparameter search for RL: a multi-armed bandit problem with the explore-exploit tradeoff.[^hyperband] Each configuration is an arm, pulling it means training for another rung, with noisy reward. Evaluating more configurations (exploring) leaves less training time per configuration, making it harder to identify the best one (exploiting). When you select the best-performing configuration from noisy evaluations, the winner's observed score is biased upward. This is the optimizer's curse[^smith_winkler]: the more options you compare, the more likely the top scorer got there partly by luck. Andrew Gelman calls this "the blessing and curse of the leverage of quantitative methods"[^gelman_curse]. You gained the power to search systematically, but that same power means your selection is systematically overoptimistic.

This isn't specific to any one search algorithm. Bayesian optimization with a Gaussian process surrogate from frameworks like Optuna is pretty popular. Do they solve it? The surrogate can model noise, but with short runs it is modelling scores that don't predict final performance. Random search with early stopping? Same issue — when do you stop? SHA with short rungs? Pruning decisions are coin flips. The explore-exploit tradeoff is fundamental.

This exercise leaves me with a new insight. I cannot find the true best hyperparameters with the compute I have. But that's okay. The goal isn't the optimal configuration — it's a configuration that works well enough and that I can train in a reasonable time. From above I learned that I can probably detect large effects, but I can't reliably rank similar configurations. I can weed out the worst offenders, but not find the best in a set of acceptable candidates.

## Conclusions

### What I learned

**Run a seed experiment before any hyperparameter search.** Before trying to optimize, we must know that we are optimizing for a stable target. Otherwise, we chase noise.

**Work out the eval noise before choosing the game count.** The standard error calculation above takes a minute and shows that 100 games per opponent count is too few. I increased it to 500 for the seed experiment. That isn't free: evaluating 500 games every 2 minutes added more than a third on top of the 2 hours of training.

**Smooth the curve.** A windowed average over several evaluations is less noisy than a single evaluation point.

**Score by wall-clock time if that is what you optimize for.** A large network gets fewer gradient updates in the same wall-clock time than a small one. Scoring by time, not update count, lets architectures compete on equal footing.

### What's next

The seed experiment tells me what signal I can extract and what's noise. In the [next post]({% post_url 2026-12-22-aktakurvan-hyperparameter-search %}), I'll use this to design a hyperparameter search — picking a method that works within these noise constraints and my compute budget.

## References

[^jamieson]: Jamieson & Talwalkar, *Non-stochastic Best Arm Identification and Hyperparameter Optimization*, AISTATS, 2016. The theoretical foundation for Successive Halving.
[^hyperband]: Li et al., *Hyperband: A Novel Bandit-Based Approach to Hyperparameter Optimization*, JMLR, 2018. Runs multiple SHA brackets to hedge against the wrong rung length.
[^smith_winkler]: Smith & Winkler, *The Optimizer's Curse: Skepticism and Postdecision Surprise in Decision Analysis*, Management Science, 2006. When selecting the best from noisy evaluations, the winner's true value is systematically lower than observed.
[^gelman_curse]: Gelman, *The Optimizer's Curse*, Statistical Modeling blog, July 2026. https://statmodeling.stat.columbia.edu/2026/07/01/the-optimizers-curse/
[^du_overparameterized]: Du et al., *Gradient Descent Finds Global Minima of Deep Neural Networks*, ICML, 2019. Shows that gradient descent from random initialization finds a global minimum of the training loss in sufficiently over-parameterized fully connected networks, ResNets and convolutional ResNets.
