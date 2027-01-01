---
layout: page
permalink: /projects/
title: projects
description:
nav: true
---

# **RL Post-Training** for Planning (RLVR, MOPD)

We use open-weight models and open training pipelines to study why reasoning
models got better at planning. In [Experts, Generalists, or Distillation?](../assets/pdf/correa-et-al-arxiv2026b.pdf)
([arXiv](https://arxiv.org/abs/2612.36734)), we compare three reinforcement
learning post-training recipes: per-domain experts, a jointly trained
generalist, and multi-teacher on-policy distillation (MOPD). Generalist and
distilled models outperform the experts in all tested comparisons. In
[Can LLMs Plan Without PDDL Post-Training?](../assets/pdf/correa-et-al-arxiv2026a.pdf)
([arXiv](https://arxiv.org/abs/2612.25471)), we show that LLMs can improve
substantially in planning without PDDL-specific post-training.

<br>

# **Automated Research Agents** for Planning

We study how far off-the-shelf AI agents can automate the research and
engineering cycle in automated planning. In
[Automating Planning Research with AI Agents](../assets/pdf/correa-et-al-arxiv2027.pdf)
([arXiv](https://arxiv.org/abs/2612.48240)), three human–agent workflows built
three complete planners from scratch: **Hadar** for hierarchical task network
planning, **Orion** for cost-optimal classical planning, and **Altair** for
agile classical planning. Each planner surpasses the strongest published
planners in its area. See also our earlier experiment where coding agents
[improved Powerlifted on their own]({% post_url 2026-06-17-autoresearch-powerlifted %}).

<br>

# **LeanPlan**: Optimal Planning with Admissibility Proofs

[LeanPlan](https://arxiv.org/abs/2610.08246) combines LLM-generated heuristics
with machine-checked proofs of their admissibility, so the heuristics can be
used for optimal planning.

<br>

# **Property-Guided** LLM Program Synthesis

Instead of ranking candidate programs by a numeric score, we check each
candidate against a formally defined property and return a concrete
counterexample to the LLM when the property is violated. On PDDL planning
domains, this generates seven times fewer programs per domain on average than
the best prior generation method, and it solves more tasks without search.
Published at **NeurIPS 2026**
([paper](../assets/pdf/pereira-et-al-arxiv2026.pdf),
[arXiv](https://arxiv.org/abs/2605.16142)).

<br>

# **LLM-Generated Heuristics** for Planning

We use LLMs to generate Python heuristic functions for classical planning,
studying how to integrate LLM-generated code into planning systems while
preserving formal correctness guarantees. Published at **NeurIPS 2025**
([paper](../assets/pdf/correa-et-al-neurips2025.pdf),
[code](https://zenodo.org/records/17400964)). We extended the approach to
hierarchical task network planning at **NeurIPS 2026**
([paper](../assets/pdf/meneguzzi-et-al-arxiv2026.pdf)), and we track frontier
models on our [leaderboard](/leaderboard/).

<br>

# **Lifted Planning and Grounding** (Ph.D. work)

[Powerlifted](https://github.com/abcorrea/powerlifted) is a heuristic-search
planner that plans directly over PDDL representations, without *grounding* the
task. Related infrastructure:
[htg-domains](https://github.com/abcorrea/htg-domains/) (hard-to-ground
benchmark domains),
[grounders for planning](https://github.com/abcorrea/asp-grounding-planning)
(with a [Fast Downward integration](https://github.com/abcorrea/downward-new-grounder)),
and [CounterAction](https://github.com/abcorrea/counteraction) (counting
actions without grounding).
