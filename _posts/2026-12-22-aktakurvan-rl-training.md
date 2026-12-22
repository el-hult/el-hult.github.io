---
title: "Akta kurvan! — Training the first RL bot (Part 2)"
date: 2026-12-22 12:02:00 +0100
tags: ['rust', 'reinforcement-learning', 'ppo', 'machine-learning', 'agentic-dev', 'akta-kurvan']
---

This is part 2 of a six-part series about building `akta kurvan!`, a Rust clone of [Achtung, die Kurve!](https://en.wikipedia.org/wiki/Achtung,_die_Kurve!), and training bots with reinforcement learning to play it. The code is on [GitLab](https://gitlab.com/dirrelito/aktakurvan). In the [previous post]({% post_url 2026-12-22-aktakurvan-building-the-game %}), I built the game and a heuristic bot. In this post, we teach a neural network to play.

The goal is to train a bot that beats the heuristic on average, even if not by a large margin. In less than 1 hour of training on my MacBook Pro M1 Max.

## How to akta kurvan: tactics and strategy

Having an intuition about the problem and possible solutions helps a lot. Large networks rarely solve problems efficiently; they require a lot of data and compute to work okay.
How does one akta kurvan well? 

One needs tactics. These are small-scale, local, mostly reactive decisions. Don't run into walls or trails. If there are gaps to escape a narrow passage, take it. If you are running in parallel to a player, and they are ahead, get some distance to them. If you are ahead of them, steer out in front of them to kill them off.
If you are locked in an area and cannot escape, spiral slowly inwards. This is spatially local reasoning that helps you survive.

To succeed more reliably, you need some strategy. You plan your game and interact with opponents.
Think of *region claiming*. By boxing in an area with a solid trail you can prevent opponents from accessing parts of the board. When region claiming, you must consider the opponent movements. If you create a wall and the opponent gets inside, they might claim parts of the region and you are now boxed into a very small area with them. You are worse off than when you started. 
Another idea is the *wall hugging*. This idea is that you can last longer in an area if you stay at the outside border all the time. This is not general advice, since the diagonal across the area is faster, e.g. if you want to stop an opponent.
Thirdly think of  *adaptive play*. If you know the opponent is aggressive, region claiming may be more important. If they are defensive, you can spend more time wall hugging and don't have to worry about them invading your space. If their reactions are slow, you can cut ahead to kill them actively.
All these strategic decisions need large-area perception and reasoning.

The emphasis shifts with player count. In a 1v1 match, strategies like region claiming matter a lot. If you get a good initial claim, there is nothing the opponent can do and you win easily. In a 6 player game, it is hard to establish a good perimeter, and winning requires safe navigation in crowded areas. Random factors, like starting positions and gap timing have large impact. The game becomes less about planning and more about exploiting whatever situation emerges.

## How to RL?

Reinforcement learning (RL) is quite mature by now. Much in the standard literature, like Sutton & Barto's book[^sutton], is about single player environments, and tabular methods (finite state and action space). Akta kurvan can be considered a single player game, where opponents act at the same time as you. But state space is not finite. What can we do?

I've spent some time with Monte Carlo Tree Search (MCTS) variants before — for tic-tac-toe, ultimate tic-tac-toe, Connect 4, and Hex. These are perfect information games with 'manageable' state spaces, and MCTS variants are excellent at them. Akta kurvan, when you think about it in discrete time, is kind of similar. All game state is visible. There are tiny random elements but these are rare enough that you could treat the game as effectively perfect-information.

Why not use tabular RL? The state space makes it impossible. Even a coarse discretization — say, 100 positions × 36 headings × 2 gap states per player, times 6 players — gives something like 10^40 states. You can't put that in a table. You need function approximation: a neural network that maps observations to actions without enumerating every state.

So why not use MCTS? First, the branching factor is enormous. Each of up to 6 players independently chooses to steer left/straight/right every 2 ticks. That's 3^6 = 729 joint actions per step, and games run for thousands of steps. The search tree explodes. Second, we need real-time inference. In a board game, you can think for seconds per move. In Akta kurvan, the bot needs to produce an action every ~33ms. With 6 players thinking serially, that thinking time is only 5.5ms per player. There's no time for tree search.



This makes actor-critic methods sensible. You have some function approximation that produces a policy $$\pi$$ (the 'actor') and one that estimates the state value function $$V$$ (the 'critic'). The value network estimates long-term return from a state, providing a good training signal. Both are differentiable, so you can train with gradient descent.

PPO (Proximal Policy Optimization) seemed like a good fit. I found three strong arguments for it. It is 1) simple to implement (one actor-critic network, one training loop, no tree search), 2) battle-tested (it's what OpenAI used for their DOTA agent and what many large language model reinforcement with human feedback pipelines use today), and 3) on-policy (collect experience, update, throw it away; off-policy methods are harder in my experience).

The compute budget on a solo laptop project is finite. I'd rather spend it on features and observation spaces than on getting a fancier algorithm to converge.

If you've done MCTS for board games or optimal control (LQR, MPC), the concepts in PPO have direct analogues. This section is a compressed overview — enough to follow the rest of the series. For a proper treatment, see the PPO paper[^ppo], the GAE paper[^gae], or OpenAI's Spinning Up[^spinup] for a practical walkthrough. Sutton & Barto[^sutton] cover the foundations of RL.

### The setup

The agent observes state $$s$$, takes action $$a$$, receives reward $$r$$, transitions to state $$s'$$. A policy $$\pi(a\mid s)$$ maps states to action probabilities — this is the controller. 
A value function $$V(s)$$ estimates the expected sum of future rewards from state $$s$$ — this is called cost-to-go in optimal control, but called *return* in reinforcement learning. The action-value function $$Q(s,a) = \mathbb{E}[r + \gamma r' + \gamma^2 r'' + \ldots \mid s, a]$$ measures how good a specific action is in a given state, as the expected discounted total future reward.

In textbook optimal control, like linear-quadratic regulators, you have a known system model and compute the optimal controller analytically from it. Here, the dynamics are specified in the Rust code for the game engine, and it is not obvious how to exploit that. Instead, we learn both the controller (policy) and the cost-to-go (value function) by playing games and observing what happens.

### Policy gradient

The core idea of on-policy RL: collect a batch of trajectories by running the current policy, then adjust the policy to make good actions more likely. 
"Good" is measured by the advantage function

$$A(s,a) = Q(s,a) − V(s).$$

Positive advantage means "better than expected." The policy gradient pushes the policy toward positive-advantage actions.

This is where PPO differs from vanilla policy gradient like REINFORCE. REINFORCE uses the raw return as the signal, which has high variance. The value function $$V(s)$$ acts as a baseline, so the advantage has reduced variance.

### GAE: estimating the advantage

We don't know the true advantage, because both $$Q(s,a)$$ and $$V(s)$$ are only observed through sampling. We estimate it from the collected trajectories using Generalized Advantage Estimation (GAE)[^gae]. GAE computes an exponentially-weighted average of n-step advantage estimates:

$$ \hat{A}_t = \delta_t + (\gamma \lambda )\delta_{t+1} + (\gamma \lambda)^2\delta_{t+2} + ... $$

where $$\delta_t = r_t + \gamma V(s_{t+1}) − V(s_t)$$ is the one-step TD error, $$\gamma$$ is the discount factor (how much we care about the future), and $$\lambda$$ controls the bias-variance trade-off.

If you've done receding-horizon control: $$\gamma$$ is like the horizon length (how far ahead you plan), and $$\lambda$$ is like the weighting between short-term accuracy and long-term reach. High $$\lambda$$ (≈0.95–0.99) gives low bias but high variance — you're using long trajectories that include a lot of noise. Low $$\lambda$$ (≈0.8) gives higher bias but lower variance — you're mostly trusting the value function's one-step prediction. I took $$\lambda=0.95$$ and $$\gamma=0.99$$ as a starting point.

### The clipped objective

PPO's key innovation is to constrain how much the policy can change in a single update. Without this, a batch of lucky outcomes could dramatically shift the policy. This is the "proximal" in Proximal Policy Optimization: stay close to the previous policy. The loss function that we should minimize:

$$ L_{\pi} = -\min( r_t · \hat{A}_t,  \text{clip}(r_t, 1−ε, 1+ε) · \hat{A}_t ) $$

where $$r_t = \pi_{new}(a\mid s) / \pi_{old}(a\mid s)$$ is the probability ratio between the new and old policy (different $$r$$ from before!!). The clip (with ε=0.2 typically) prevents $$r_t$$ from moving too far from 1.0 — the new policy has no incentive to move more than 20% away from the old one on any given action.

The above assumes a value function has been estimated. We train it by minimizing the MSE between predicted and observed return:

$$L_V = (V(s) - R)^2$$

where $$R$$ is the actual discounted return observed from state $$s$$. We also add an entropy bonus $$H(\pi)$$ to encourage exploration — without it, the policy tends to commit to a single action too early. The total loss combines all three terms:

$$ L = L_{\pi} + c_1 · L_V − c_2 · H(\pi) $$

The coefficients $$c_1$$ and $$c_2$$ control the balance. I used $$c_1=1.0$$ and $$c_2=0.01$$ after some playing around.

### The training loop

One PPO update is

1. Run the current policy in $$N$$ parallel environments for $$K$$ steps and collect $$(s, a, r)$$ tuples into a buffer
2. Compute advantages using GAE, producing tuples $$(s, a, r, \hat{A})$$.
3. Shuffle the buffer and do minibatch gradient descent on the loss $$L$$
4. Throw away the buffer

Run some evaluation program every $$M$$ updates to monitor the training progress.
Repeat the update loop until you are satisfied.

## Designing the agent

In practice, we don't collect the game state $$s$$ into a buffer. We cannot really enter the full game state into a neural network in minibatches anyways. Instead, we transform the game state into an *observation*, or a vector/tensor of some sort. In famous papers like the DQN Atari paper[^mnih], the observations are just the pixels on the screen for the last few drawn frames, stacked into a tensor. But this calls for quite large vision models. With a simpler observation model, we might lose information, violating the fundamental RL assumption of Markov decision processes, but at the same time buying us something that is practical and feasible.

### Ray-based observations

The original design planned 23 inputs: player position, heading, gap status, plus sensory rays reporting normalized distance to the nearest obstacle in each direction. This is a common approach for navigation problems.

I abandoned this quickly. Rays give you distance-to-wall in fixed world-frame directions. The bot steers with left/right/straight. Translating "obstacle 40 pixels away at 73 degrees" into "I should turn left" requires the network to first learn trigonometry — which heading direction each ray corresponds to, and how that relates to the three available actions. That's a lot of learning budget spent on something I could just encode directly.

### Three arc clearances

So I took a step back, and thought that the agent is good enough for now if it can replicate the heuristic bot and then some more. So let's start with the heuristic bot observation model. I simulated three arcs: what happens if I turn hard-left, go straight, or turn hard-right? Each arc returns a clearance value — how many game steps until I hit something.

A linear network with weights near identity basically works and produces something similar to the heuristic bot.

This got the first successful training run. Very quickly the bot learned to avoid walls. But that is as far as it gets. This limited observation model can get you on par with the heuristic bot, but not really exceed it. There is no room for strategy, and even many tactics are impossible with this limited perception.

### The ConvNet detour

I tried CNNs based on a low-resolution image of the game screen in greyscale (occupied vs free space), rotated and centered on the agent under training. Two architectures: a 4-layer ConvNet and a slimmed 2-layer version.

I abandoned this for one main reason: CNN backprop on my MacBook M1 was *painfully* slow. Even with Metal acceleration, the convolution backward pass dominated training time vastly. An MLP with similar parameter count trained much faster.

We could revisit this idea later if we want more training time, but I scrapped it for now.

### Final attempt: handcrafted features

I settled for handcrafting features. Starting with the 3 clearance arcs, plus a lot more in the same style. All is player-centered and forward-is-up.

| Feature group | Count | What it captures |
|---------------|-------|-----------------|
| Arc clearances | 48 | 24 directions × 2 metrics (first-hit distance, gap-after-hit) |
| Ring/sector summaries | 96 | 6 rings × 8 sectors × 2 channels (trail density, opponent density) |
| Wall/position features | 20 | Distance to walls, heading relative to walls, position |
| Opponent slots | 70 | 5 opponents × 14 features (relative position, heading, alive, gap status) |
| Self/timing | 9 | Gap timer, tick count, arc balance, gap progress |

The 24 arc directions are multiples of the turn rate, so they sample the space of reachable trajectories, not arbitrary angles.
These features are fast to compute and encode the game state in a way that's directly useful for decision-making.

How do these features relate to the tactics/strategy distinction from earlier? The features operate at multiple spatial scales. Arc clearances are local — they tell you what's immediately ahead along reachable trajectories. These directly support tactics: don't crash, dodge trails, thread gaps. Ring/sector summaries cover a wider range — the outermost ring extends to 800 pixels, covering most of the board. 
In principle, this is enough information to support some strategy — the bot could notice that one sector is mostly empty and steer toward it (region claiming), or that the area ahead is filling up and it should spiral tighter. It is not clear to me at this stage if the observation model supports more elaborate strategy.

### Visualizing what the bot sees

It's easy to lose track of what the bot actually perceives. I built a dedicated feature visualizer (`cargo run -p akta-kurvan --bin feat-viz`) that renders the live game board side-by-side with the bot's observation. 

{% include image name="game_vs_perception.png" alt="Game state vs bot perception" caption="Left: the game as rendered — four players with colored trails. Right: the same moment decomposed into the five feature groups that form the bot's 243-dimensional input, all in the bot's egocentric frame (forward=up). <strong>Arc clearances</strong> (48): probe paths in 24 directions, color-coded by clearance (green=safe, red=blocked). <strong>Ring/sectors</strong> (96): trail occupancy and opponent density in 6 concentric rings × 8 directional sectors, sampled directly in world space. <strong>Opponent features</strong> (70): per-opponent direction, distance, heading, and status for up to 5 slots. <strong>Wall/position + self</strong> (29): wall distances, arena position, gap status, arc balance. Everything the bot &quot;knows&quot; comes from these numbers." %}

This tool was great for debugging the observation space. Several times, features that looked correct in unit tests turned out to be wrong when visualized — a rotated grid that was off by one cell, arc clearances that didn't match the actual trail layout, opponent features that pointed the wrong direction. The visualizer made these errors immediately obvious.

## Training setup

### Evaluation metric

I used a scaled win rate for evaluation. If you're playing against 5 opponents and you finish third, your score is 3/5 = 0.6. Last alive = 1.0. First to die = 0.0. A bot at heuristic level scores about 0.5 against other heuristic bots.

My target was 0.80 across all opponent counts (from 1 to 5 opponents). In a 1v1, that means winning 80% of the time. In a 1v5, it means systematically outlasting 4 out of 5 opponents. Either way, decisively better than heuristic.

The metric is noisy — individual readings swing ±0.10–0.15. I tracked an exponential moving average and used the *worst-case* score across opponent counts (the minimax) as the criterion.

Only rewarding wins (a 'sparse reward') makes learning very slow[^ng]. So the reward given to the agents is the scaled win *plus* a survival reward: +0.001 per tick the bot is alive. This means it is always worth it to survive a little more. The survival reward technically incentivizes delaying a win. In practice this doesn't happen — actually winning *now* is better than *maybe* winning later. The general idea of changing the reward to aid learning is called reward shaping. I did not pursue it further.

### Five opponents from the start

We train against five heuristic opponents from the first update. No curriculum, no ramping up. Three reasons: (i) stationarity, meaning the state distribution stays consistent, (ii) feature coverage, meaning all five opponent slots in the observation vector get training signal, and (iii) simplicity, because curriculum learning introduces its own failure modes.  We'll revisit curriculum learning in a later post.

### Time budget

The training time budget was 1 hour on my M1 Max — try an idea in the morning, see results well before lunch. This was formative in other design decisions.

## Training observability

To observe training progress, I considered tensorboard, and I briefly thought about building a custom Rust monitoring UI. I settled on the simplest thing: CSV export + external tooling.

The training loop appends one row per PPO update to a CSV file: loss components, entropy, explained variance, evaluation scores, wall-clock time. Standard columns, standard format.

For visualization, I wrote `plot.py` — a single-file script using `uv` inline script metadata:

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.11"
# dependencies = ["flask", "plotly", "pandas", "kaleido"]
# ///
```

Run `./plot.py training.csv` and it opens a browser with auto-refreshing Plotly charts. The script polls the CSV for changes every 2 seconds and redraws.

This choice was not just for simplicity. I was developing with Claude Code, and CSV is the most token-efficient format for an AI agent to read training progress. `head -20 training.csv` gives Claude enough context to diagnose a stalled run. A binary tensorboard log or a custom protocol would be opaque to the agent. When your development workflow involves an LLM reading your training metrics, you want the most standard, text-based format possible.

The CSV logs several diagnostics per PPO update: loss components, entropy, clip fraction, explained variance. The two I watch most are perplexity (exp(entropy) — the effective number of actions the policy considers; 1 means the policy always picks the same action, 3 means uniform over the three actions; it should decline slowly, not collapse towards 1) and explained variance (how well the value function predicts returns; should climb toward 1). A healthy run has perplexity declining slowly, explained variance climbing, and clip fraction below about 0.15. When something goes wrong, these diagnostics point you toward the right knob:

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Entropy crashes to near zero | LR too high or ENT_COEF too low | Lower LR, raise ENT_COEF |
| Clip fraction > 0.3 | Policy updates too aggressive | Lower LR or increase minibatch size |
| Explained variance stuck at 0 | Value function not learning | Check feature quality, raise VF_COEF |
| Score improves then collapses | Policy committed too early | Raise ENT_COEF, lower LR |
| Score plateaus but entropy is fine | Capacity or feature bottleneck | Try larger network or better features |

## Practical notes on compute

### Why single-threaded CPU?

Most computation is on CPU — game simulation, heuristic opponents, and for small networks, even the forward/backward pass. GPU dispatch and multi-threaded synchronization both introduce overhead that exceeds the speedup for models this small. I tried both; neither helped.

Larger models or distributed setups like the one described in the DeepNash paper[^deepnash] — separate rollout workers, replay buffer, GPU learner — could change this equation. But that architecture requires off-policy learning, since the replay buffer holds data from older policies. PPO can't use stale data. Switching to off-policy would mean rewriting the entire training loop, and for a laptop project where training takes hours, on-policy is the right call. This balance is fragile though — when I later added self-play with neural network opponents, the CPU bottleneck became severe. Post 5 touches on this.

### Batching, truncation, frame skip

The training loop runs $$N$$ parallel game environments in lock-step, batching all observations into a single forward pass. This amortizes GPU dispatch overhead by a factor of $$N$$.

The agent acts every 2 game ticks (FRAME_SKIP=2)[^mnih], with actions repeated and rewards summed over skipped frames. Consecutive ticks rarely require different decisions, so this halves inference cost for free.

Games are truncated at 4096 ticks to prevent one long-running environment from starving the batch. The downside is a small bias in advantage estimation — rewards beyond 4k ticks are never observed.

### Rollout design: fresh starts

Standard PPO keeps environments alive across rollout boundaries — mid-episode state carries over, giving temporal diversity within each batch. Synchronized resets (all environments starting together) hurt sample efficiency[^staggered]. I do it anyway: every rollout starts all environments from scratch. This makes pause/resume trivial — no game state to serialize — at the cost of correlated early-rollout data.

To compensate, rollout length adapts: it starts at 128 steps per environment and grows by 50% whenever fewer than 70% of environments complete an episode. This also means the number of gradient steps per update grows as the bot improves, which aligns with recent findings that batch size should scale with policy stability[^abs].

### Framework and optimizer

I benchmarked [candle](https://github.com/huggingface/candle) (Hugging Face's pure-Rust ML framework) against [tch-rs](https://github.com/LaurentMazare/tch-rs) (Rust bindings to libtorch). They were roughly the same speed across forward pass, backward pass, and rollout, and candle doesn't require a global libtorch installation.

For the optimizer, I tried Schedule-Free RAdam[^schedulefree], Polyak step-size, and Muon before settling on AdamW with a fixed learning rate. None helped enough to justify the complexity. Sometimes the boring thing works.

## Results

A linear policy — 243 inputs, 3 outputs, no hidden layers — trained for 5 minutes on CPU:

```sh
cargo run -p rl --release -- --name linear_blog --config rl/configs/linear.json \
    --cpu --curriculum fixed --opp-count 5 --lr 5e-4 --time 300 --force
```

{% include image name="training_linear.png" alt="Linear bot training curves" %}

The eval scores settle around 0.5–0.6 across opponent counts. On this metric, that's marginally better than the heuristic bot (which scores 0.50 against itself by definition). Not impressive — but it proves the features carry useful signal. A linear combination of 243 handcrafted features is enough to slightly outperform a 200-step lookahead.

The diagnostics are healthy: entropy declines gradually to ~0.8 (the policy is specializing but not collapsing), clip fraction is low (~0.02), explained variance reaches ~0.6. This is a well-behaved training run — it just doesn't have the capacity to go further.

Next, two hidden layers of 32 ReLU units each — still CPU-only, trained for 1 hour:

```sh
cargo run -p rl --release -- --name mlp_blog --config rl/configs/simple.json \
    --cpu --curriculum fixed --opp-count 5 --lr 1e-4 --time 3600 --force
```

{% include image name="training_mlp.png" alt="Simple MLP training curves" %}

The MLP clearly outperforms the linear model. Eval scores reach 0.67–0.73 across opponent counts, with a minimax around 0.67 — and still trending upward when training stops. On this metric, the bot decisively beats the heuristic, outlasting most opponents in every setting. (Post 6 tests this head-to-head, with a less flattering result.)

The diagnostics show a healthier value function than the linear model: explained variance reaches ~0.8, clip fraction is low (~0.03), and perplexity settles around 2.0.

The key observation: the eval curves are still climbing when we stop at 1 hour. The bot hasn't converged. More training time, or a better architecture, could push it further. But how do we know which architecture to try? Two hidden layers of 32 units is an arbitrary choice — maybe 3 layers of 64 would be better, or a different activation function, or skip connections. Each experiment takes an hour. We can't try them all.


## Conclusions

### What I learned

**Don't over-engineer the algorithm.** PPO with default-ish hyperparameters works. A simple observation model worked. And a simple MLP worked. If this establishes a baseline, we can maybe improve later on. But don't do too complex things too early.

**CSV logging was great!** Every tool reads CSV. Every LLM reads it. I experienced policy collapse at one point, and it was observable through the perplexity plot. Some ML is just trial and error, and simple logging helps you find it.

**100 evaluation games is too few.** Individual eval readings swung ±0.10–0.15. You cannot optimize with a too noisy metric.

**Watch your agents.** At one point, the bot trained against weaker opponents than it faced in the UI due to a configuration mismatch. The bug arose because Claude Code cannot hold the full code base in context, and likes local modification of the code base. Keep contexts short, use planning tools, and prefer shared abstractions over duplicated logic.

### What's next

With this MLP done, I can continue to look for a *good* MLP. There is a trade-off in training time and skill, so we need a bit of systematic search to hit that sweet spot. Before searching, I need to know how much two training runs can differ by chance alone. That is the topic of the [next post]({% post_url 2026-12-22-aktakurvan-training-noise %}).

## References

[^sutton]: Sutton & Barto, *Reinforcement Learning: An Introduction*, 2nd ed., 2018. The textbook. Chapters 1–6 for foundations, chapter 13 for policy gradient methods. [Available free online](http://incompleteideas.net/book/the-book.html).
[^ppo]: Schulman et al., *Proximal Policy Optimization Algorithms*, 2017. Short, readable, and the algorithm section is essentially pseudocode.
[^gae]: Schulman et al., *High-Dimensional Continuous Control Using Generalized Advantage Estimation*, 2015. Explains the λ trade-off in detail.
[^spinup]: OpenAI, *Spinning Up in Deep RL*, 2018. Practical tutorial with working code. The PPO page is the best single resource for getting started. [spinningup.openai.com](https://spinningup.openai.com).
[^mnih]: Mnih et al., *Playing Atari with Deep Reinforcement Learning*, 2013. Introduced frame skip (action repeat) for the same reason I use it — reduce decision frequency without losing information.
[^ng]: Ng et al., *Policy Invariance Under Reward Transformations*, 1999. The theory behind reward shaping. My survival reward is essentially a potential-based shaping term.
[^schedulefree]: Defazio & Mishchenko, *The Road Less Scheduled*, 2024.
[^deepnash]: Perolat et al., *Mastering the Game of Stratego with Model-Free Multiagent Reinforcement Learning*, Science, 2022.
[^staggered]: Bharthulwar et al., *Staggered Environment Resets Improve Massively Parallel On-Policy Reinforcement Learning*, 2025.
[^abs]: Park, *Scalable Reinforcement Learning via Adaptive Batch Scaling*, 2026.
