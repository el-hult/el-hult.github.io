---
title: "Akta kurvan! — Building a game with AI agents (Part 1)"
date: 2026-12-22 12:01:00 +0100
tags: ['rust', 'game-dev', 'agentic-dev', 'reinforcement-learning','akta-kurvan']
---

This is part 1 of a six-part series about building `akta kurvan!`, a Rust clone of [Achtung, die Kurve!](https://en.wikipedia.org/wiki/Achtung,_die_Kurve!), and training bots with reinforcement learning to play it. The code is on [GitLab](https://gitlab.com/dirrelito/aktakurvan). I have been sitting on the completed project for several months, and in the end I decided to be a little sloppy with the quality of the blog posts, because the alternative was me never getting them out.

If you want to play the game, clone the repository and run

```
cargo run -p akta-kurvan --release
```

The project had two goals. First, to get hands-on with reinforcement learning (RL) in a setting where I could understand all the moving parts. Second, to explore how far agentic AI development could take the project. I started this in spring 2026, using Claude Code.

This post covers the first theme in the series: developing a game engine and overall architecture.



## Documentation strategy

A known failure mode of agentic workflows is that agents expand the app over time, adding worthless features. Requirements documentation is a way to ground them against that. I worked as a requirements analyst many years ago, so this made sense to me.

The requirements should be functional and avoid technical specifications. In principle, an agent should be able to regenerate the whole game at will. It may then make different technical choices, but still arrive at essentially the same game. The repository includes the requirements in a single markdown file in the `requirements` folder.

Some choices are not requirements, but still steer implementation. I keep an architectural decision record (ADR) for this. Whenever the agent asked about a choice, or I corrected it on something that was not really a requirement, it went into the ADR. Sometimes written by me, sometimes by the agent. Letting the agent write had risks: it often picked the wrong level of abstraction or added rationale that was incorrect or went stale immediately. Manual management of the ADR was better for me.

Claude Code also has its own memory system, and a few times its memory files contradicted the requirements or the ADR. Stating in `CLAUDE.md` that there *was* a requirements folder and an ADR resolved that.

With these ideas in place, I described my game as requirements, pointing to reference art, and let Claude do its work.

## Tech stack

An early ADR decision was the tech stack. To get a fast game engine, I decided to develop in Rust. For the user interface, I let Claude choose a framework. It picked macroquad. Simple, and good enough. It is a wrapper around OpenGL, so proven technology.

The project is a Cargo workspace with three crates:

| Crate | Purpose |
|-------|---------|
| `engine` | Pure game logic. No graphics, no ML dependencies. |
| `app` | GUI via macroquad. Renders the game, handles input. |
| `rl` | Reinforcement learning using candle. |

I wanted the `app` crate to run regardless of how the models were trained, so for inference there are plain vectors and hand-rolled matrix operations. For small MLPs that turned out to be perfectly fine, and `app` needs no heavy ML dependencies.

For some time, I was unsure whether I'd train in Rust or Python, but either way the training code would need thousands of headless games per second. A clean engine crate with zero graphics dependencies made that possible. Passing the RNG explicitly makes games reproducible too. But how should the learning code integrate with the `engine` crate?

I settled on doing the training in Rust, using candle, after considering Python and FFI. It seemed like Rust would be a little bit faster than Python+PyTorch. This training is the `rl` crate.

Why candle and not some other deep learning library? I have tried libtorch (the C++ library that powers PyTorch) for Rust before, but its API is not great and installation is a bit tricky. I considered targeting Metal directly via MLX, but the Rust bindings are quite immature. In my own early comparisons, candle trained at roughly the same speed as libtorch on small CNNs and MLPs, despite being optimized for inference.

All final bots were trained on CPU. Early, I benchmarked and profiled CPU vs GPU, and found GPU was slower for my small neural networks. Even on a unified memory machine like my MacBook Pro M1 Max, the CPU/GPU sync overhead is significant! For small nets, pure CPU was fastest. For moderate-size nets and large batch sizes, GPU started to be comparable (but not faster), so both options are available in the code. The benchmarks themselves were quick one-off binaries that Claude wrote in minutes. That was maybe the biggest gain from agentic coding throughout the project: writing small programs against libraries I am not familiar with. It was effortless.

On top of the Rust code, a few small Python programs handle plotting and experiment orchestration. With `uv`, each script declares its own dependencies inline. Bash and gnuplot would have worked, but I like Python for this higher-level glue.

## Bug hunting with agents

The first gameplay bug I found was a classic. In Achtung die kurve, you are snakes, and you are to go around the map and be the last player to crash. You may crash into walls and into other players' tails. My buggy game ended immediately because players collided with themselves on the first tick. The game did not distinguish the head of the snake and the body that is 'places down' as it goes around. Logic bugs like this one, or acute-angle collisions with float precision problems, were surprisingly hard for Claude to resolve. I ended up having Gemini debug the collision detection, by copy-pasting the code into its chat interface. Different agents have different strengths — and the accumulated Claude Code context may itself have been part of the problem. A clean slate seemed to help.

The deeper issue is that the game logic is abstract while the rendered UI is a stylized version of it. A collision looks obvious in the rendered image, but not at all obvious from the raw game state. Bridging that gap for the agent matters, so I added a headless renderer that dumps a round to an image file the agent can inspect. That way, the agent can see what I see.

## Testing, and visual regressions

How do you test a game? Unit tests cover the engine logic — collision detection, gap timing, scoring rules. That part is straightforward. But how do you test that the *rendering* is correct?

I ended up designing screenshot regression tests. A dedicated binary (`screenshot-test`) constructs game states from fixed seeds, runs them for a known number of ticks, captures the GPU framebuffer via macroquad's `get_screen_data()`, and saves PNGs. The test suite compares these against committed "golden" images. If a rendering change produces different pixels, the test fails.

The golden images are platform-specific — different GPUs may produce slightly different pixels — and you can't run the tests in a headless CI container without a virtual display. Fine for single-machine development, but not a universal solution.

Everything runs from a git pre-commit hook, together with `cargo fmt` and `cargo clippy`. In a corporate setting I would have put this in CI, but for me a local hook was simpler and just as effective.

## An architectural issue — live score updates

Quite late in development I realized that scores only updated at the *end* of each round, instead of as players got eliminated during it. I tried to fix it by hand, but it was hard: the architecture the agent had built, on top of my vague requirements wording, fought against it.

So I discussed the requirements wording with the agent first, locked that in, and let it implement. It worked, via an ugly hack. I'm not happy with it, but I was on the last stretch of the project at that point.

It also led to a debate about two players dying on the same game tick (the game runs in discrete time). The agent argued neither should get a point. That felt wrong to me, so now it is random who gets it.

## A first bot: 'Heuristic'

I implemented a heuristic bot that only considers three options: (1) run straight, (2) turn right as hard as it can, (3) turn left as hard as it can. Assuming all opponents stand still, which option survives the longest? Take that one. Simple, and enough to play-test the game against.

I went back and forth on how much bot logic belongs in `engine` versus `app` and `rl`. In the end all perception (ray casting and such) lives in the engine, and so does the heuristic bot. Every other bot is implemented twice, once in `app` and once in `rl`, since I may want different libraries for training and for inference.

## Conclusions

### What I learned

**Manage requirements and ADR manually, and point the agent to it.** Having a consistent contract between me and the agent, over time, that I own, was a life saver.

**Let the agent see what you see.** A headless renderer that dumps a round to an image made rendering bugs visible to the agent.

**Try a fresh agent when one is stuck.** The collision bugs were solved by a different model with a clean context.

**Expect nasty code.** An agent wrote it, and an agent has to maintain it. It feels like supervising master's students: they want me to check their code, but don't see how horrible it is to read. You have to develop the skill of asking the questions that expose the mistakes, and back it up with testing and tooling.

### What's next

At this point I had a working game and a heuristic bot. The bot is decent, and I sometimes lose to it, but its lack of planning shows. In the [next post]({% post_url 2026-12-22-aktakurvan-rl-training %}), we train a deep learning model that beats it, at least on the training metric.
