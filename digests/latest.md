# What's New

Papers discovered in the run at **2026-12-22 02:56 UTC**.

**New this run:** 5

[Dashboard](../docs/index.html) · [Back to Home](../README.md)

---

## Vision-Language-Action Models (1)

### [Can NVIDIA Alpamayo2-Edge-Robotics Replace Nav2? Lessons from Testing a Vision-Language-Action Model for Indoor Navigation](https://arxiv.org/abs/2612.31680)

**Authors:** Pablo Valle, Paola Roggero, Julio Sebastian Zevallos, Miren Illarramendi, Shaukat Ali et al. (6 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO, cs.SE | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.31680) | [PDF](https://arxiv.org/pdf/2612.31680)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models aim to guide autonomous robots directly from RGB observations and natural-language instructions without requiring prebuilt maps. NVIDIA recently introduced Alpamayo 2 Edge for Robotics and reported strong results on indoor route-following and object-goal navigation benchmarks. However, independent closed-loop evaluations comparing foundation VLA navigation against conventional modular stacks in realistic robotic setups remain limited. To this end, this paper presents an empirical comparison of zero-shot Alpamayo, Alpamayo wrapped with a reactive LiDAR safety...

</details>

<details>
<summary>Share</summary>

```
Can NVIDIA Alpamayo2-Edge-Robotics Replace Nav2? Lessons from Testing a Vision-Language-Action Model for Indoor Navigation

Vision-Language-Action (VLA) models aim to guide autonomous robots directly from RGB observations and natural-language instructions without requiring prebuilt maps.

arXiv: https://arxiv.org/abs/2612.31680

#VLA #robotics
```

</details>

---

## World Models (4)

### [Learning Action-Conditioned World Model through Point Trajectory Forecasting](https://arxiv.org/abs/2612.31674)

**Authors:** Yuanbin Man, Miao Yin

**Published:** 2026-12-18 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.31674) | [PDF](https://arxiv.org/pdf/2612.31674)

<details>
<summary>Abstract</summary>

Predicting how the dynamic world evolves in response to robotic actions is fundamental to policy learning and evaluation. In particular, accurate wrist-view prediction is essential for fine-gained manipulation. While recent video world models have explored joint prediction of external and wrist views, maintaining their geometric and temporal consistency remains challenging, as wrist-mounted cameras undergo continuous viewpoint changes during robotic manipulation, unlike fixed external cameras. Consequently, existing approaches often suffer from cross-view inconsistency, geometric drift, and bl...

</details>

<details>
<summary>Share</summary>

```
Learning Action-Conditioned World Model through Point Trajectory Forecasting

Predicting how the dynamic world evolves in response to robotic actions is fundamental to policy learning and evaluation.

arXiv: https://arxiv.org/abs/2612.31674

#worldmodels #robotics
```

</details>

---

### [Planning with Value-Aware Learned Goals for Hierarchical Reinforcement Learning](https://arxiv.org/abs/2612.31641)

**Authors:** M. Okan Araz, Haldun Balim, Na Li

**Published:** 2026-12-18 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.31641) | [PDF](https://arxiv.org/pdf/2612.31641)

<details>
<summary>Abstract</summary>

Hierarchical reinforcement learning (HRL) decomposes long-horizon decision making across temporal scales, with a high-level policy periodically specifying goals and a low-level controller realizing them through primitive actions. Departing from the conventional use of learned goal-conditioned policies for low-level control, we introduce Value-Aware Latent-Space Planning (VALP), a novel low-level policy-free framework that combines reinforcement learning for strategic decision making with world model-based planning for closed-loop control. VALP learns a compact, value-aware latent space that pr...

</details>

<details>
<summary>Share</summary>

```
Planning with Value-Aware Learned Goals for Hierarchical Reinforcement Learning

Hierarchical reinforcement learning (HRL) decomposes long-horizon decision making across temporal scales, with a high-level policy periodically specifying goals and a low-level controller realizing them through primit...

arXiv: https://arxiv.org/abs/2612.31641

#worldmodels #robotics
```

</details>

---

### [UniTra: Learning Unified Transition Representations for Latent World Models](https://arxiv.org/abs/2612.31430)

**Authors:** Chensheng Wang, Yunfan Li, Boyun Li, Peng Hu, Yuanbiao Gou et al. (6 authors)

**Published:** 2026-12-18 | **Categories:** cs.LG, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.31430) | [PDF](https://arxiv.org/pdf/2612.31430)

<details>
<summary>Abstract</summary>

World models commonly learn forward dynamics by predicting future states from current states and actions. Yet the same interaction can also be formulated through inverse dynamics, which infers the action from the initial and resulting states, and backward dynamics, which infers the initial state from the action and resulting state. These formulations capture different environment dynamics underlying the same interaction, raising the question of whether they reveal a shared underlying dynamical structure. To answer this question, we propose UniTra, a transition-centric representation learning f...

</details>

<details>
<summary>Share</summary>

```
UniTra: Learning Unified Transition Representations for Latent World Models

World models commonly learn forward dynamics by predicting future states from current states and actions.

arXiv: https://arxiv.org/abs/2612.31430

#worldmodels #robotics
```

</details>

---

### [CadenceKV: Efficient Long-Horizon Robotic World Modeling via Predictive KV Cache Offloading](https://arxiv.org/abs/2612.31771)

**Authors:** Yangming Zhang, Siyi Wu, Yuanbin Man, Miao Yin

**Published:** 2026-12-19 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.31771) | [PDF](https://arxiv.org/pdf/2612.31771)

<details>
<summary>Abstract</summary>

Robotic world models support planning by predicting how a scene will change as a robot acts. A longer attention window lets the model use earlier observations to keep its predictions consistent over time. It also requires a larger key-value (KV) cache. Offloading older KV states to host memory saves GPU memory, but fetching them only after each layer computes its attention query can stall generation. We introduce CadenceKV, a training-free framework for predictive KV offloading in autoregressive video diffusion. Its multi-timescale predictor uses attention scores from the preceding chunk to pr...

</details>

<details>
<summary>Share</summary>

```
CadenceKV: Efficient Long-Horizon Robotic World Modeling via Predictive KV Cache Offloading

Robotic world models support planning by predicting how a scene will change as a robot acts.

arXiv: https://arxiv.org/abs/2612.31771

#worldmodels #robotics
```

</details>

---
