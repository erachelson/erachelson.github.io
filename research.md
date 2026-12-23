---
layout: default
title: Research
description: The questions I keep coming back to in reinforcement learning, machine learning and optimization.
---
# Research

Most of my work is about **sequential decision making**: how can a machine learn to take good decisions, one after another, in a world it doesn't fully understand?

That puts me at the crossroads of reinforcement learning (RL), machine learning and mathematical optimization. I enjoy going back and forth between theory, algorithms and [real problems](/projects). Here are the questions I keep coming back to.

### What makes a learned behaviour generalize?

An agent that masters one task can fail completely when the background changes colour. I'd like to understand why, and what can be carried over from one task to the next.

- [Look where you look!](https://arxiv.org/abs/2209.09203) (NeurIPS 2022): helping agents focus on what matters in an image, so they cope with visual changes.
- [Lipschitz lifelong reinforcement learning](https://arxiv.org/abs/2001.05411) (AAAI 2021): when two tasks are close, so are their solutions. This makes it possible to transfer knowledge safely.

### How do you decide well when the world isn't what you expected?

Models are wrong and environments drift. Preparing for the worst is safe, but often far too cautious.

- [Time-constrained robust MDPs](https://arxiv.org/abs/2406.08395) (NeurIPS 2024): being robust without being paranoid, by accounting for how disturbances evolve over time.
- [Non-stationary Markov decision processes](https://arxiv.org/abs/1904.10090) (NeurIPS 2019): planning in a world that keeps changing.

### Can we learn more with less?

This was the theme of RELOAD (*Reinforcement Learning on a Diet*), my [ANITI](https://aniti.univ-toulouse.fr/) research chair: less data, less computation, and a better understanding of what is really needed.

- [Large batch experience replay](https://arxiv.org/abs/2110.01528) (ICML 2022): choosing which past experiences are worth learning from.
- [When, where, and how to add new neurons to ANNs](https://arxiv.org/abs/2202.08539) (AutoML 2022): growing a network as it learns, rather than starting big.

### Can learning make optimization better?

Many organisations solve similar optimization problems day after day. It seems a pity to start from scratch every time. This question has followed me since my time at EDF R&D.

- [A Markov decision process for variable selection in Branch & Bound](https://arxiv.org/abs/2510.19348) (NeurIPS 2025): teaching a solver to make better choices.
- [Planning in Branch-and-Bound](https://abfariah.github.io/publication/planbb) (AAAI 2026): letting it learn how its own search unfolds, so it can think ahead.

---

More papers on the [publications page](/publications).
