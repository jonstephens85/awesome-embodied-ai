# What's New

Papers discovered in the run at **2026-11-30 03:01 UTC**.

**New this run:** 10

[Dashboard](../docs/index.html) · [Back to Home](../README.md)

---

## Vision-Language-Action Models (3)

### [What Transfers from Judging Grasps? Graded Action Assessment as Pre-Training for Vision-Language-Action Models](https://arxiv.org/abs/2611.35161)

**Authors:** Jayaraman J. Thiagarajan, Rushil Anirudh, Bharathan Balaji

**Published:** 2026-11-25 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.35161) | [PDF](https://arxiv.org/pdf/2611.35161)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies inherit their visual and spatial understanding from a pre-trained vision-language backbone, yet further pre-training with descriptive robot objectives such as embodied visual question answering yields little downstream benefit. We ask whether an evaluative objective, judging which of several nearby candidate actions is physically viable, transfers better. We introduce Action Assessment Pre-Training (AAPT), which trains a VLM to assess a scene and a candidate grasp, given as a 6-DoF pose and a gripper width, generate a physical reasoning trace about the con...

</details>

<details>
<summary>Share</summary>

```
What Transfers from Judging Grasps? Graded Action Assessment as Pre-Training for Vision-Language-Action Models

Vision-language-action (VLA) policies inherit their visual and spatial understanding from a pre-trained vision-language backbone, yet further pre-training with descriptive robot objectives such as embodied visual ques...

arXiv: https://arxiv.org/abs/2611.35161

#VLA #robotics
```

</details>

---

### [Benchmarking Without Teaching: Unlearnable Robotic Demonstrations for Vision-Language-Action Models](https://arxiv.org/abs/2611.35392)

**Authors:** Jiaming He, Shizhe Zhang, Jingsong Liang, Yi Yu, Chen Lv et al. (7 authors)

**Published:** 2026-11-26 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.35392) | [PDF](https://arxiv.org/pdf/2611.35392)

<details>
<summary>Abstract</summary>

A public benchmark for offline policy evaluation also exposes the same robot demonstrations to unauthorized training. Existing unlearnable examples can undermine training, but preserving the appearance of demonstrations does not ensure that frozen policies make comparable predictions on them. We introduce Mute to protect robot demonstrations for vision-language-action models while preserving their value as an offline benchmark. The method builds on an asymmetry between training and evaluation: a perturbation can be a shortcut for a learner even when it barely changes a frozen policy's predicti...

</details>

<details>
<summary>Share</summary>

```
Benchmarking Without Teaching: Unlearnable Robotic Demonstrations for Vision-Language-Action Models

A public benchmark for offline policy evaluation also exposes the same robot demonstrations to unauthorized training.

arXiv: https://arxiv.org/abs/2611.35392

#VLA #robotics
```

</details>

---

### [SteerUMI: Robot-Free Human-in-the-Loop Post-Training on Distributed UMI Devices](https://arxiv.org/abs/2611.35507)

**Authors:** Jiafeng Xu, Qi Li, Xinke Chai, Xiurui Guo, Xiaoqi Li et al. (15 authors)

**Published:** 2026-11-26 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.35507) | [PDF](https://arxiv.org/pdf/2611.35507)

<details>
<summary>Abstract</summary>

Adapting vision-language-action (VLA) models to a deployment requires demonstrations that cover the states the policy actually visits, yet robot-executed human-in-the-loop methods rely on costly physical policy rollouts. We present SteerUMI, a cloud-edge framework for robot-free, policy-guided post-training using distributed handheld Universal Manipulation Interface (UMI) devices. During collection, we take timestamp-aligned human--policy disagreement as a proxy for policy-specific challenging regions, referred to operationally as out-of-distribution (OOD) regions. Asynchronous evaluation prov...

</details>

<details>
<summary>Share</summary>

```
SteerUMI: Robot-Free Human-in-the-Loop Post-Training on Distributed UMI Devices

Adapting vision-language-action (VLA) models to a deployment requires demonstrations that cover the states the policy actually visits, yet robot-executed human-in-the-loop methods rely on costly physical policy rollouts.

arXiv: https://arxiv.org/abs/2611.35507

#VLA #robotics
```

</details>

---

## World Models (7)

### [A World Model for Assembly Sequence Planning](https://arxiv.org/abs/2611.35251)

**Authors:** Xilun Chen, Roozbeh Mottaghi

**Published:** 2026-11-25 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.35251) | [PDF](https://arxiv.org/pdf/2611.35251) | [Project Page](https://assembly-world-model.github.io/)

<details>
<summary>Abstract</summary>

This paper proposes a world model for planning assembly sequences for LEGO structures. The model predicts placement feasibility by looking ahead in a learned latent space, without invoking a physical simulator inside the look-ahead search. The primary technical challenge lies in judging whether committing to a placement leaves the remaining structure buildable, which requires reasoning over future steps. To address this, we represent the assembly with a multi-granularity heterogeneous graph, in which a master node aggregates the overall geometry of the assembled structure as a set of anchor to...

</details>

<details>
<summary>Share</summary>

```
A World Model for Assembly Sequence Planning

This paper proposes a world model for planning assembly sequences for LEGO structures.

arXiv: https://arxiv.org/abs/2611.35251
Project page: https://assembly-world-model.github.io/

#worldmodels #robotics
```

</details>

---

### [Predicting Pulse Responses in Water Radiolysis with Compact World Models](https://arxiv.org/abs/2611.35176)

**Authors:** Humza Nusrat, Omar Nusrat

**Published:** 2026-11-25 | **Categories:** physics.chem-ph, cs.AI, cs.CE | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.35176) | [PDF](https://arxiv.org/pdf/2611.35176) | [Code](https://github.com/hnusrat1/water-radiolysis-world-models)

<details>
<summary>Abstract</summary>

A world model that compresses a particle cloud must retain enough geometry to predict its response to an intervention. We tested which geometry transfers when the energy of a radiation track or the timing of a later molecular pulse changes. We trained at 200 eV per electron and predicted the change in seven species counts at 20 ns against repeated Geant4-DNA simulations of water radiolysis. At 400 eV, a model retaining each species' center and spread (600 bytes per branch, 4,377 weights) had 57% lower normalized mean squared error (NMSE) than equivariant pooling with C64 (608 bytes, 64,517 wei...

</details>

<details>
<summary>Share</summary>

```
Predicting Pulse Responses in Water Radiolysis with Compact World Models

A world model that compresses a particle cloud must retain enough geometry to predict its response to an intervention.

arXiv: https://arxiv.org/abs/2611.35176
Code: https://github.com/hnusrat1/water-radiolysis-world-models

#worldmodels #robotics
```

</details>

---

### [Toward Social World Models: Emergent Stories and Playable Cinematic Worlds](https://arxiv.org/abs/2611.35062)

**Authors:** Zoooo Team, Zeyu Zhang, Xianghao Kong, Songlin Yang, Longji Huang et al. (15 authors)

**Published:** 2026-11-25 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.35062) | [PDF](https://arxiv.org/pdf/2611.35062) | [Project Page](https://research.zoooo.ai/Zoooo-WM)

<details>
<summary>Abstract</summary>

We envision social world models that sustain persistent, evolving virtual societies, where autonomous characters accumulate experiences, develop relationships, and create stories that people can watch, enter, and influence. Realizing this vision requires preserving the social causes and consequences that connect events, relationships, and user actions over time. We present Zoooo-WM, a step toward this vision built around three key capabilities: long-horizon social evolution, explicit state control, and multi-agent interaction. These capabilities support continuously unfolding social histories...

</details>

<details>
<summary>Share</summary>

```
Toward Social World Models: Emergent Stories and Playable Cinematic Worlds

We envision social world models that sustain persistent, evolving virtual societies, where autonomous characters accumulate experiences, develop relationships, and create stories that people can watch, enter, and infl...

arXiv: https://arxiv.org/abs/2611.35062
Project page: https://research.zoooo.ai/Zoooo-WM

#worldmodels #robotics
```

</details>

---

### [VideoCoS: When Do Executable World States Help Video Reasoning and Generation?](https://arxiv.org/abs/2611.35375)

**Authors:** Shoubin Yu, Daeun Lee, Zun Wang, Han Lin, Yue Zhang et al. (6 authors)

**Published:** 2026-11-26 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.35375) | [PDF](https://arxiv.org/pdf/2611.35375) | [Project Page](https://videocos.github.io/)

<details>
<summary>Abstract</summary>

Video reasoning and generation often depend on the underlying world state, e.g., scene entities, their spatial layouts, and object and camera motion. We investigate whether and when representing this state as an executable program improves video reasoning, generation, and embodied planning. We introduce a unified read-write formulation that casts reasoning as state queries and generation as state edits, alongside Video Reasoning and Generation via Code States (VideoCoS), a decoupled agentic framework operating via Blender code. A perception-grounded codification agent first reconstructs a reus...

</details>

<details>
<summary>Share</summary>

```
VideoCoS: When Do Executable World States Help Video Reasoning and Generation?

Video reasoning and generation often depend on the underlying world state, e.g., scene entities, their spatial layouts, and object and camera motion.

arXiv: https://arxiv.org/abs/2611.35375
Project page: https://videocos.github.io/

#worldmodels #robotics
```

</details>

---

### [ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion](https://arxiv.org/abs/2611.35314)

**Authors:** Yingwei Song, Tony Zhu, Kelly Peng, Yuan Gao, Huanrui Yang

**Published:** 2026-11-25 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.35314) | [PDF](https://arxiv.org/pdf/2611.35314) | [Code](https://github.com/wrencanfly/ZenAttention)

<details>
<summary>Abstract</summary>

In long-video generation, streaming video diffusion models spend up to 58% of denoising time attending to a key-value (KV) cache of past frames at every step. Keeping both the cache and the attention computation in 4-bit precision would save substantial memory and time, yet existing methods achieve only one of the two: FP4 attention requantizes a bf16 cache at every call and loses 4-28% of high-frequency latent detail in streaming rollouts, whereas 4-bit KV caches dequantize back to bf16 before attention. We trace the quality drop of 4-bit attention on a cache to two causes: FP4 attention erro...

</details>

<details>
<summary>Share</summary>

```
ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion

In long-video generation, streaming video diffusion models spend up to 58% of denoising time attending to a key-value (KV) cache of past frames at every step.

arXiv: https://arxiv.org/abs/2611.35314
Code: https://github.com/wrencanfly/ZenAttention

#worldmodels #robotics
```

</details>

---

### [LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction](https://arxiv.org/abs/2611.36088)

**Authors:** Jiaming Wang, Yufei Chen, Jiangtao Wu, Zhiqi Bai, Ziming Pan et al. (14 authors)

**Published:** 2026-11-26 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.36088) | [PDF](https://arxiv.org/pdf/2611.36088)

<details>
<summary>Abstract</summary>

Short-term visual quality and action following offer limited evidence of whether an interactive world model remains reliable during extended use. We introduce LongWM-Bench, a benchmark of 300 tasks with target rollout durations of 60-180 seconds. Two task suites evaluate sustained control and revisit memory through combined inputs, repeated changes in control, and six families of trajectories with delayed and repeated revisits. We combine automatic visual and motion measurements with checklists tailored to each scene to assess visual quality, temporal consistency, revisit retention, physical a...

</details>

<details>
<summary>Share</summary>

```
LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction

Short-term visual quality and action following offer limited evidence of whether an interactive world model remains reliable during extended use.

arXiv: https://arxiv.org/abs/2611.36088

#worldmodels #robotics
```

</details>

---

### [Counterfactual Debugging the World Model Transfer Gap](https://arxiv.org/abs/2611.35226)

**Authors:** Mingxuan Li, Kai-Zhan Lee, Michael Dennis, Elias Bareinboim

**Published:** 2026-11-25 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.35226) | [PDF](https://arxiv.org/pdf/2611.35226)

<details>
<summary>Abstract</summary>

Policies achieving strong performance in simulators or learned world models can fail when deployed into the real environment. While there must be environmental differences that account for these failures, not all differences are equally responsible. A benign error of irrelevant visual details may co-exist with a failure to predict a single critical transition causing an inevitable catastrophic failure. In this paper, we introduce counterfactual debugging as an approach for world model transfer gap attribution to identify the time steps whose transition or reward errors are causally responsible...

</details>

<details>
<summary>Share</summary>

```
Counterfactual Debugging the World Model Transfer Gap

Policies achieving strong performance in simulators or learned world models can fail when deployed into the real environment.

arXiv: https://arxiv.org/abs/2611.35226

#worldmodels #robotics
```

</details>

---
