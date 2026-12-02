# World Models

Papers on world models for robotics, video prediction, interactive simulation, and planning.

**Last updated:** 2026-12-02 17:06 UTC

**Papers shown:** 141 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation](https://arxiv.org/abs/2611.41757)

**Authors:** Chengzhi Wang, Yuke Zhao, Zanyang Huang, Zeyu Zhang, Shiyuan Zhang et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★★★

**Why surfaced:** "world model" in title; project page; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41757) | [PDF](https://arxiv.org/pdf/2611.41757) | [Project Page](https://alibaba-damo-academy.github.io/WorldOlympiad/#v2) | [Code](https://github.com/alibaba-damo-academy/WorldOlympiad)

<details>
<summary>Abstract</summary>

Evaluating embodied world models requires assessing physical plausibility, 3D geometry, and instruction-aligned behavior across diverse simulators, embodiments, and rollout modes. Existing benchmarks rely on fixed task sets or passive-video judges, which cannot generate new physics-verified tasks or reliably adapt them across incompatible model interfaces--where subtle setup or conversion errors can bias evaluation scores. Meanwhile, prior motion metrics discretize rollouts: action-chunk metrics require explicit action heads and matched control rates, whereas frame judges and 2D tracks cannot...

</details>

<details>
<summary>Share</summary>

```
WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation

Evaluating embodied world models requires assessing physical plausibility, 3D geometry, and instruction-aligned behavior across diverse simulators, embodiments, and rollout modes.

arXiv: https://arxiv.org/abs/2611.41757
Project page: https://alibaba-damo-academy.github.io/WorldOlympiad/#v2
Code: https://github.com/alibaba-damo-academy/WorldOlympiad

#worldmodels #robotics
```

</details>

---

### [Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729)

**Authors:** Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun et al. (11 authors)

**Published:** 2026-11-30 (updated 2026-12-01) | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41729) | [PDF](https://arxiv.org/pdf/2611.41729) | [Project Page](https://chenhongjin811.github.io/NavCWM/)

<details>
<summary>Abstract</summary>

Embodied navigation requires spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning. Yet current video world models often couple spatial state with visual appearance in pixel or latent rollouts, where mode collapse and limited cross-domain generalization remain persistent challenges. We introduce Navigation Code World Model (NavCWM), a training-free framework that decouples semantic path planning from visual rendering through executable 3D scene code. Given historical egocentric observations and a language instruction, its code front e...

</details>

<details>
<summary>Share</summary>

```
Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering

Embodied navigation requires spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning.

arXiv: https://arxiv.org/abs/2611.41729
Project page: https://chenhongjin811.github.io/NavCWM/

#worldmodels #robotics
```

</details>

---

### [SE-JEPA: Self-Evolving Latent World Models](https://arxiv.org/abs/2611.39434)

**Authors:** Chen Lin, Tu Yiyang, Jiacheng Zhou, Haotian Pu, Bin Li et al. (8 authors)

**Published:** 2026-11-29 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.39434) | [PDF](https://arxiv.org/pdf/2611.39434) | [Project Page](https://celveen.github.io/SE-JEPA-Page) | [Code](https://github.com/Celveen/SE-JEPA)

<details>
<summary>Abstract</summary>

We propose SE-JEPA, a framework that turns deployment experience into reusable predictive knowledge, enabling world models to learn continually under recurring environmental changes. The method decouples fast within-episode adaptation from cross-episode learning, building predictive capabilities by replaying observed interaction trajectories rather than directly inheriting episode-specific weight updates. SE-JEPA automatically groups predictively compatible trajectories into predictive domains and trains a separate slow predictor for each domain in a fixed representation space. Prediction erro...

</details>

<details>
<summary>Share</summary>

```
SE-JEPA: Self-Evolving Latent World Models

We propose SE-JEPA, a framework that turns deployment experience into reusable predictive knowledge, enabling world models to learn continually under recurring environmental changes.

arXiv: https://arxiv.org/abs/2611.39434
Project page: https://celveen.github.io/SE-JEPA-Page
Code: https://github.com/Celveen/SE-JEPA

#worldmodels #robotics
```

</details>

---

### [CrashDojo: Accident-Grounded World Models as Closed-Loop Safety Examiners for Autonomous Driving Planners](https://arxiv.org/abs/2611.35682)

**Authors:** Bowen Jing, Haoyun Tang, Ruiyang Hao, Chenchen Ge, Weitao Zhou et al. (6 authors)

**Published:** 2026-11-26 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.35682) | [PDF](https://arxiv.org/pdf/2611.35682) | [Project Page](https://crashdojo.github.io) | [Code](https://github.com/HaoyunT/CrashDojo)

<details>
<summary>Abstract</summary>

Evaluating autonomous-driving planners requires safety-critical traffic interactions that are rarely encountered in recorded data. Guided traffic generators can induce collisions and adapt to ego responses, but a collision objective alone does not fully specify the interaction being tested: which actor initiates the conflict, what maneuver it performs, and how strongly it intervenes. Accident evidence can inform these choices, yet closed-loop execution introduces a further challenge: fixed trajectories cannot adapt to the ego response, while unconstrained replanning may alter the intended mane...

</details>

<details>
<summary>Share</summary>

```
CrashDojo: Accident-Grounded World Models as Closed-Loop Safety Examiners for Autonomous Driving Planners

Evaluating autonomous-driving planners requires safety-critical traffic interactions that are rarely encountered in recorded data.

arXiv: https://arxiv.org/abs/2611.35682
Project page: https://crashdojo.github.io
Code: https://github.com/HaoyunT/CrashDojo

#worldmodels #robotics
```

</details>

---

### [Long-Horizon Planning with Latent World Models via Graph Anchors](https://arxiv.org/abs/2611.34509)

**Authors:** Syed Nazmus Sakib, Abdul Monaf Chowdhury, Peizhen Li, Nafiul Haque, Chandak Chakma et al. (8 authors)

**Published:** 2026-11-25 (updated 2026-12-01) | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.34509) | [PDF](https://arxiv.org/pdf/2611.34509) | [Project Page](https://syed-nazmus-sakib.github.io/graph-anchors/) | [Code](https://github.com/syed-nazmus-sakib/graph-anchors)

<details>
<summary>Abstract</summary>

Latent world models plan in a compact latent space by predicting the outcomes of actions. Their planners judge a plan by the latent distance between its predicted end state and the goal image. We show that this distance fails in two distinct ways. First, it loses directional signal a few steps from the goal, causing distant goals to fail. Second, it weighs the robot arm over the manipulated object, causing manipulation to fail at contact. We measure both failures directly on recorded data by asking whether a lower latent distance corresponds to true progress toward the goal. Across five enviro...

</details>

<details>
<summary>Share</summary>

```
Long-Horizon Planning with Latent World Models via Graph Anchors

Latent world models plan in a compact latent space by predicting the outcomes of actions.

arXiv: https://arxiv.org/abs/2611.34509
Project page: https://syed-nazmus-sakib.github.io/graph-anchors/
Code: https://github.com/syed-nazmus-sakib/graph-anchors

#worldmodels #robotics
```

</details>

---

### [Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models](https://arxiv.org/abs/2611.40749)

**Authors:** Jingyu Hu, Haoxuan Cao, Zeyu Zhang, Mingju Gao, Hao Tang

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40749) | [PDF](https://arxiv.org/pdf/2611.40749) | [Project Page](https://aigeeksgroup.github.io/Code2RSI) | [Code](https://github.com/AIGeeksGroup/Code2RSI)

<details>
<summary>Abstract</summary>

Generative models have shown promise in constructing interactive world. However, these worlds can appear visually plausible and exhibit desired outcomes without faithfully modeling the underlying physical interactions that produce them. This gap between visual plausibility and satisfaction of task requirements remains a challenge for reliable Real-to-Sim. We present Code2RSI, an agentic framework that structures world construction around task-specific agent harnesses, each connecting world programs with domain-specific tools, observations and feedback. Code2RSI enables recursive self-improveme...

</details>

<details>
<summary>Share</summary>

```
Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models

Generative models have shown promise in constructing interactive world.

arXiv: https://arxiv.org/abs/2611.40749
Project page: https://aigeeksgroup.github.io/Code2RSI
Code: https://github.com/AIGeeksGroup/Code2RSI

#worldmodels #robotics
```

</details>

---

### [Reading Uncertainty from Frozen World Models for Visual Planning](https://arxiv.org/abs/2611.41027)

**Authors:** Shicheng Yin, Hao Li, Kaixuan Yin, Yang Liu

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41027) | [PDF](https://arxiv.org/pdf/2611.41027) | [Code](https://github.com/HCPLab-SYSU/RU-WM)

<details>
<summary>Abstract</summary>

A frozen visual world model makes one deterministic prediction for each candidate action, and this prediction is imperfect. Two candidates can therefore look equally successful in the prediction, but one may fail. A cost that scores only the predicted outcome cannot tell them apart. For example, a coordinate keypoint cost can rank a grasp that leaves a block on the table above one that lifts it. We train a readout network on rollouts of the frozen model. Given a prediction, it outputs a heatmap of where each query point will actually be. We rank candidates by the overlap between predicted and...

</details>

<details>
<summary>Share</summary>

```
Reading Uncertainty from Frozen World Models for Visual Planning

A frozen visual world model makes one deterministic prediction for each candidate action, and this prediction is imperfect.

arXiv: https://arxiv.org/abs/2611.41027
Code: https://github.com/HCPLab-SYSU/RU-WM

#worldmodels #robotics
```

</details>

---

### [LeMémoire: Memory-Conditioned JEPA World Models for Planning in Changing Worlds](https://arxiv.org/abs/2611.38780)

**Authors:** Sadman Rakib Pinon, Adamo Orsini, Linlian Jiang, Zhixiang Chi, Jacob Kingi et al. (7 authors)

**Published:** 2026-11-28 | **Categories:** cs.LG, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.38780) | [PDF](https://arxiv.org/pdf/2611.38780) | [Project Page](https://sadmanpinon.github.io/lememoire/)

<details>
<summary>Abstract</summary>

JEPA world models plan by predicting the consequences of actions in a learned latent space. However, the dynamics of an environment often depend on factors the agent cannot observe, such as friction or the response of its actuators. Because these models predict from only a few recent frames, they cannot distinguish environments that differ only in these factors, and their plans degrade under dynamics shifts. We propose LeMémoire, a JEPA world model that plans by conditioning its predictor on a memory of every transition it has executed in its current world, kept across episodes. As the agent a...

</details>

<details>
<summary>Share</summary>

```
LeMémoire: Memory-Conditioned JEPA World Models for Planning in Changing Worlds

JEPA world models plan by predicting the consequences of actions in a learned latent space.

arXiv: https://arxiv.org/abs/2611.38780
Project page: https://sadmanpinon.github.io/lememoire/

#worldmodels #robotics
```

</details>

---

### [World Models on Segmentation Features enable Mask-Guided Planning](https://arxiv.org/abs/2612.01651)

**Authors:** Lorenzo Bianchi, Luca Barsellotti, Fabrizio Falchi, Nicola Messina, Fabio Carrara

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01651) | [PDF](https://arxiv.org/pdf/2612.01651) | [Project Page](https://lorebianchi98.github.io/SAM-WM/)

<details>
<summary>Abstract</summary>

Latent world models typically rely on full RGB goal images to guide trajectory optimization, an assumption that is impractical in real-world scenarios and highly sensitive to task-irrelevant visual shifts. In this work, we show that mask-based visual planning offers a robust and practical alternative, provided the optimization landscape is guided by an informative geometric cost function. By employing distance-aware formulations like Generalized Intersection over Union (gIoU), the planner receives continuous, non-local optimization signals across the scene to drive effective trajectory search....

</details>

<details>
<summary>Share</summary>

```
World Models on Segmentation Features enable Mask-Guided Planning

Latent world models typically rely on full RGB goal images to guide trajectory optimization, an assumption that is impractical in real-world scenarios and highly sensitive to task-irrelevant visual shifts.

arXiv: https://arxiv.org/abs/2612.01651
Project page: https://lorebianchi98.github.io/SAM-WM/

#worldmodels #robotics
```

</details>

---

### [CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling](https://arxiv.org/abs/2612.01376)

**Authors:** Anirudhh Ramesh

**Published:** 2026-12-01 | **Categories:** cs.AI, cs.CV, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in abstract; project page; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01376) | [PDF](https://arxiv.org/pdf/2612.01376) | [Project Page](https://anirudhhramesh.github.io/counterstrike/) | [Code](https://github.com/AnirudhhRamesh/CounterStrike-Dataset)

<details>
<summary>Abstract</summary>

Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete. Modeling these interactions requires synchronized observations: an action that changes the shared environment should be reflected consistently across viewpoints. Existing data collection approaches present challenges. Internet videos are difficult to synchronize, recording human participants is hard to scale, and scripted bots do not capture human behavior. We introduce CounterStrike-25K, a dataset of ~25,000 player-view hours of professional Counter-S...

</details>

<details>
<summary>Share</summary>

```
CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling

Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete.

arXiv: https://arxiv.org/abs/2612.01376
Project page: https://anirudhhramesh.github.io/counterstrike/
Code: https://github.com/AnirudhhRamesh/CounterStrike-Dataset

#worldmodels #robotics
```

</details>

---

### [Reciprocal World Models: Mutual Refinement of Planning and Imagination](https://arxiv.org/abs/2611.41827)

**Authors:** Yifei Dong, Fengyi Wu, Yetong Sha, Lingdong Kong, Wei Chow et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41827) | [PDF](https://arxiv.org/pdf/2611.41827) | [Code](https://github.com/F1y1113/RecWM)

<details>
<summary>Abstract</summary>

World models support decision-making by predicting the consequences of actions. In sequential action-then-observation generation, however, the action remains fixed as its imagined outcome unfolds, preventing emerging visual evidence from revising that decision. To address this, we introduce the Reciprocal World Model (RecWM), which enables planning and imagination to refine each other within a rollout step. RecWM jointly generates reasoning, actions, and observations through masked discrete diffusion. To support reciprocal refinement, two-stage training first develops action-conditioned observ...

</details>

<details>
<summary>Share</summary>

```
Reciprocal World Models: Mutual Refinement of Planning and Imagination

World models support decision-making by predicting the consequences of actions.

arXiv: https://arxiv.org/abs/2611.41827
Code: https://github.com/F1y1113/RecWM

#worldmodels #robotics
```

</details>

---

### [SupplyChain-JEPA: Pretraining a Predictive World Model for Supply Chain Operations](https://arxiv.org/abs/2611.40608)

**Authors:** Haoting Zhang, Yunduan Lin, Donglin Zhan, Tong Wang, Chung-Piaw Teo

**Published:** 2026-11-30 | **Categories:** cs.AI, cs.LG, math.OC | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40608) | [PDF](https://arxiv.org/pdf/2611.40608) | [Code](https://github.com/htizhang/SupplyChain-JEPA)

<details>
<summary>Abstract</summary>

Supply chain decisions depend on operating conditions that records show in part. Stockouts censor demand, tracking reports arrive late, and order logs record the plan that was executed. Within a specific application, recovering the missing information is costly, and logs do not contain the outcomes of actions that were not taken. Other processes and simulators often record what a specific application hides. Combining these sources calls for one model. We propose SupplyChain-JEPA, a predictive world model pretrained on operational datasets and simulators. A common record format, which uses conc...

</details>

<details>
<summary>Share</summary>

```
SupplyChain-JEPA: Pretraining a Predictive World Model for Supply Chain Operations

Supply chain decisions depend on operating conditions that records show in part.

arXiv: https://arxiv.org/abs/2611.40608
Code: https://github.com/htizhang/SupplyChain-JEPA

#worldmodels #robotics
```

</details>

---

### [LiND-JEPA: Structured Linear-Nonlinear Dynamics for Latent World Models](https://arxiv.org/abs/2611.40543)

**Authors:** Hongxu Shen, Xiaoyu Liu, Yuyang Jiang, Yongqi Zhang, Jian Sun et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40543) | [PDF](https://arxiv.org/pdf/2611.40543) | [Code](https://github.com/shenhongxu123/LiND-JEPA)

<details>
<summary>Abstract</summary>

Joint-embedding predictive architectures (JEPAs) provide a framework for learning world models and planning from visual observations in the learned latent space. A key design choice is how to structure latent representations and model their temporal evolution during predictive rollouts. In this work, we introduce LiND-JEPA, which partitions the latent space into two jointly learned subspaces with Linear and Nonlinear Dynamics. An action-conditioned linear map predicts the evolution of one subspace, while a causal Transformer models history-dependent dynamics in the other. The two branches are...

</details>

<details>
<summary>Share</summary>

```
LiND-JEPA: Structured Linear-Nonlinear Dynamics for Latent World Models

Joint-embedding predictive architectures (JEPAs) provide a framework for learning world models and planning from visual observations in the learned latent space.

arXiv: https://arxiv.org/abs/2611.40543
Code: https://github.com/shenhongxu123/LiND-JEPA

#worldmodels #robotics
```

</details>

---

### [Swerve, Don't Wait: In-Flight Action Response for Interactive World Models](https://arxiv.org/abs/2611.40351)

**Authors:** Moxu Duan, Mengfei Gu, Jingwen Fu, Yuwang Wang

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40351) | [PDF](https://arxiv.org/pdf/2611.40351) | [Project Page](https://paprikkam9.github.io/swerve-project/)

<details>
<summary>Abstract</summary>

Interactive video world models generate video chunk by chunk, causing a critical latency bottleneck: actions arriving mid-generation (in-flight actions) are delayed until the next chunk. Existing training-free updates fail to effectively alter the current chunk's trajectory, while trained correctors lack generalization across different backbones and novel actions. We uncover denoising inertia as the root cause of this failure: in few-step samplers, the first denoising step largely dictates the action trajectory (persistence), while later steps read little of the action (resistance) and mainly...

</details>

<details>
<summary>Share</summary>

```
Swerve, Don't Wait: In-Flight Action Response for Interactive World Models

Interactive video world models generate video chunk by chunk, causing a critical latency bottleneck: actions arriving mid-generation (in-flight actions) are delayed until the next chunk.

arXiv: https://arxiv.org/abs/2611.40351
Project page: https://paprikkam9.github.io/swerve-project/

#worldmodels #robotics
```

</details>

---

### [DexIC: Dexterous Humanoid Agile Object Interaction Control and Skill Composition via World Models](https://arxiv.org/abs/2612.01123)

**Authors:** Dongting Li, Shilong Tao, Tianyi Zhang, Jie Hu, Zipeng Ye et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01123) | [PDF](https://arxiv.org/pdf/2612.01123) | [Project Page](https://ldt29.github.io/DexIC/)

<details>
<summary>Abstract</summary>

Humanoid object interaction demands tightly coupled control of whole-body balance, articulated fingers, and object dynamics alongside consistent inter-skill transitions. We present DexIC, a unified framework combining differentiable robot-finger-object world-model control with statically checked, LLM-authored skill composition. Our transition model jointly predicts coupled robot, finger, and object states, optimizing policies via shared forward kinematics and contact-aware proximity and thumb-finger opposition objectives. For reset-free long-horizon execution, we introduce a verified skill reg...

</details>

<details>
<summary>Share</summary>

```
DexIC: Dexterous Humanoid Agile Object Interaction Control and Skill Composition via World Models

Humanoid object interaction demands tightly coupled control of whole-body balance, articulated fingers, and object dynamics alongside consistent inter-skill transitions.

arXiv: https://arxiv.org/abs/2612.01123
Project page: https://ldt29.github.io/DexIC/

#worldmodels #robotics
```

</details>

---

### [Physical AI through Touch: From Embodied Perception and Learning to Foundation and World Models for Robotic Manipulation](https://arxiv.org/abs/2612.00636)

**Authors:** Mohsen Kaboli

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.00636) | [PDF](https://arxiv.org/pdf/2612.00636)

<details>
<summary>Abstract</summary>

Robotic manipulation requires the acquisition and regulation of physical interactions under uncertainty. This review develops an interaction-centric perspective on Physical AI in which tactile observations are generated by embodied actions, rather than treated as independent measurements of object identity. We connect contact mechanics and heterogeneous sensing with physical observability, interactive and predictive perception, sensorimotor learning, grasping, dexterous manipulation, foundation models and world models. We distinguish transferable representations from transferable policies, sen...

</details>

<details>
<summary>Share</summary>

```
Physical AI through Touch: From Embodied Perception and Learning to Foundation and World Models for Robotic Manipulation

Robotic manipulation requires the acquisition and regulation of physical interactions under uncertainty.

arXiv: https://arxiv.org/abs/2612.00636

#worldmodels #robotics
```

</details>

---

### [Dexify: Dexterous Hand-Object Retargeting Made Easy with a Differentiable World Model](https://arxiv.org/abs/2611.41056)

**Authors:** Tenghui Wang, Kaiwen Song, Kerui Ren, Xijie Yang, Xinzhe Wang et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; posted in last 2 days

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41056) | [PDF](https://arxiv.org/pdf/2611.41056) | [Project Page](https://sanbens.github.io/dexify/)

<details>
<summary>Abstract</summary>

Data for dexterous robot hands is scarce. Human hand-object interactions are a promising source: they are easy to collect at scale from egocentric video. But existing methods for converting them into robot data either ignore physics or are inefficient, requiring per-clip optimization or costly model-free reinforcement learning. We present Dexify, one policy that turns recorded human hand-object interactions into physically feasible robot-hand trajectories in simulation, making them a more practical source of dexterous-hand data. The policy is trained by backpropagating through a differentiable...

</details>

<details>
<summary>Share</summary>

```
Dexify: Dexterous Hand-Object Retargeting Made Easy with a Differentiable World Model

Data for dexterous robot hands is scarce.

arXiv: https://arxiv.org/abs/2611.41056
Project page: https://sanbens.github.io/dexify/

#worldmodels #robotics
```

</details>

---

### [WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception](https://arxiv.org/abs/2611.41697)

**Authors:** Yutian Zhang, Siyuan Ma, Runhan Huang, Hanyu Zhu, Yudong Gao et al. (12 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2611.41697) | [PDF](https://arxiv.org/pdf/2611.41697)

<details>
<summary>Abstract</summary>

Humanoid robots deployed for whole-body manipulation should improve from their own experience rather than wait for offline retraining. Achieving such recursive self-improvement (RSI) on humanoids requires accumulating and reusing verified experience across deployments, anticipating the physical consequences of whole-body actions before committing to them, and actively acquiring missing observations before contact. We present \textbf{WB-RSI}, an agentic self-evolving framework for humanoid loco-manipulation built around an evolving agentic harness that unifies experience memory, reusable skills...

</details>

<details>
<summary>Share</summary>

```
WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception

Humanoid robots deployed for whole-body manipulation should improve from their own experience rather than wait for offline retraining.

arXiv: https://arxiv.org/abs/2611.41697

#worldmodels #robotics
```

</details>

---

### [RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797)

**Authors:** Siyuan Hu, Haiwen Diao, Kairui Hu, Weichen Fan, Ziwei Liu

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41797) | [PDF](https://arxiv.org/pdf/2611.41797) | [Project Page](https://vlm-as-policy.github.io/RoMA)

<details>
<summary>Abstract</summary>

Everyday world knowledge, coding, 2D grounding, and mathematics already give vision-language models (VLMs) the capabilities to model 3D physical scenes in code and infer 3D geometry from RGB images. We introduce RoMA, showing that VLMs can turn these native capabilities into both an agentic world model and an end-to-end robot policy. (i) VLM as agentic world model: a VLM coding agent synthesizes 5,000 executable simulation environments, each with an automatically verified success check, enabling RoMA-27B to train with zero external robot data or human demonstrations. (ii) VLM as robot policy:...

</details>

<details>
<summary>Share</summary>

```
RoMA: VLM as Universal Robot Policy via Environment Scaling

Everyday world knowledge, coding, 2D grounding, and mathematics already give vision-language models (VLMs) the capabilities to model 3D physical scenes in code and infer 3D geometry from RGB images.

arXiv: https://arxiv.org/abs/2611.41797
Project page: https://vlm-as-policy.github.io/RoMA

#worldmodels #robotics
```

</details>

---

### [Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model](https://arxiv.org/abs/2611.41771)

**Authors:** Matthias Heyrman, Marco Hutter

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41771) | [PDF](https://arxiv.org/pdf/2611.41771) | [Code](https://github.com/leggedrobotics/terrain-grounded-imagination)

<details>
<summary>Abstract</summary>

Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to calculate state transitions at every time step. A world model is a learned, differentiable transition function that requires fewer simulator steps to learn, and model-based reinforcement learning uses it to reduce collection time. Typically, such a model would also have to predict the environment that the robot walks on and the resulting perceptive inputs for the policy. However, the terrain is generated before training and is therefore already known in simulation. We present ter...

</details>

<details>
<summary>Share</summary>

```
Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model

Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to calculate state transitions at every time step.

arXiv: https://arxiv.org/abs/2611.41771
Code: https://github.com/leggedrobotics/terrain-grounded-imagination

#worldmodels #robotics
```

</details>

---

### [Four Logged Interactions for Control of New Shapes: A Frozen Vision-Language Model Meets Latent World Models](https://arxiv.org/abs/2611.41017)

**Authors:** Shicheng Yin, Yueyang Ou, Chen Ming Chun, Kaixuan Yin, Yang Liu

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41017) | [PDF](https://arxiv.org/pdf/2611.41017) | [Code](https://github.com/HCPLab-SYSU/PREP)

<details>
<summary>Abstract</summary>

We study how a frozen vision-language model uses a small record of physical experience to control objects beyond those in the record. PREP turns four logged action sequences into forecasting exchanges with outcome feedback, freezes the transcript, and reuses it for direct goal-image control. On 350 PushObj episodes, adding this record to Claude Opus 5.5 raises success from 12.9% to 65.4%, with unchanged weights and control queries. On three shapes excluded from task-specific data, success reaches 62.7%, versus 14.7-28.7% for DINO-WM, LeWM, and JEPA-WM trained on 20,000 trajectories. The strong...

</details>

<details>
<summary>Share</summary>

```
Four Logged Interactions for Control of New Shapes: A Frozen Vision-Language Model Meets Latent World Models

We study how a frozen vision-language model uses a small record of physical experience to control objects beyond those in the record.

arXiv: https://arxiv.org/abs/2611.41017
Code: https://github.com/HCPLab-SYSU/PREP

#worldmodels #robotics
```

</details>

---

### [Measuring the Planner in Latent World Model Evaluation](https://arxiv.org/abs/2611.41001)

**Authors:** Kaixuan Yin, Yanshen Xie, Shicheng Yin, Peng Zou, Yang Liu

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41001) | [PDF](https://arxiv.org/pdf/2611.41001) | [Code](https://github.com/HCPLab-SYSU/RM-CEM)

<details>
<summary>Abstract</summary>

Latent world models such as DINO-WM, DDP-WM, and JEPA-WMs are ranked by how often planning with them succeeds on Push-T, Wall, and PointMaze, yet a failed episode may be the planner's rather than the model's. We bound the planner's share: a planner that uses only the model, its cost, and the evaluation budget can only avoid failures that the model does not force. Such a planner follows from how these models are trained. They read actions in blocks of five, and their training actions vary mostly from block to block, while the released cross-entropy method (CEM) samples every action independentl...

</details>

<details>
<summary>Share</summary>

```
Measuring the Planner in Latent World Model Evaluation

Latent world models such as DINO-WM, DDP-WM, and JEPA-WMs are ranked by how often planning with them succeeds on Push-T, Wall, and PointMaze, yet a failed episode may be the planner's rather than the model's.

arXiv: https://arxiv.org/abs/2611.41001
Code: https://github.com/HCPLab-SYSU/RM-CEM

#worldmodels #robotics
```

</details>

---

### [Coarse Intent, Fine Physics: Returning Latent Forecasts to a Planning Agent](https://arxiv.org/abs/2611.40988)

**Authors:** Kaixuan Yin, Shicheng Yin, Yueyang Ou, Hao Li, Weixing Chen et al. (7 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40988) | [PDF](https://arxiv.org/pdf/2611.40988) | [Code](https://github.com/HCPLab-SYSU/CIFP)

<details>
<summary>Abstract</summary>

A visual agent can decide which side of an object to push and which way it should turn, but it may misjudge where contact will actually carry the object. A learned world model predicts that motion, yet it is usually consulted only through an optimiser's cost, out of the agent's sight. We instead return the model's forecasts to the agent. A correspondence readout turns the frozen world model's predicted features into the motion of points the agent marks on the object, drawn over the current image with a cloud of nearby outcomes; the agent revises its actions and commits exactly the plan it prev...

</details>

<details>
<summary>Share</summary>

```
Coarse Intent, Fine Physics: Returning Latent Forecasts to a Planning Agent

A visual agent can decide which side of an object to push and which way it should turn, but it may misjudge where contact will actually carry the object.

arXiv: https://arxiv.org/abs/2611.40988
Code: https://github.com/HCPLab-SYSU/CIFP

#worldmodels #robotics
```

</details>

---

### [Slow-Feature Goal Scoring for Planning and Steering Manipulation Policies with World Models](https://arxiv.org/abs/2611.40497)

**Authors:** Linh-Co Bui, George Pippos, Feras Dayoub

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.40497) | [PDF](https://arxiv.org/pdf/2611.40497)

<details>
<summary>Abstract</summary>

End-to-end trained World models (WMs) with isotropic Gaussian regularisation yield latents effective for decoding scene-centric features but not for goal-planning, limiting the effectiveness of latent predictive control (MPC) for robotic manipulation. We show that latent distance is more useful for planning once projected into the slow latent space using a deterministic, label-free function. This post-training projection of latents improves MPC and allows test-time world model steering (WMS) of manipulation policies, which raises success by 7.2 percentage points across 15 policy-task pairs acr...

</details>

<details>
<summary>Share</summary>

```
Slow-Feature Goal Scoring for Planning and Steering Manipulation Policies with World Models

End-to-end trained World models (WMs) with isotropic Gaussian regularisation yield latents effective for decoding scene-centric features but not for goal-planning, limiting the effectiveness of latent predictive contr...

arXiv: https://arxiv.org/abs/2611.40497

#worldmodels #robotics
```

</details>

---

### [Myodyssey: A Muscle-Driven Motion Generalist Trained through a Differentiable Musculoskeletal World Model](https://arxiv.org/abs/2611.40448)

**Authors:** Yifei Yuan, Xianlian Zhou

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40448) | [PDF](https://arxiv.org/pdf/2611.40448) | [Project Page](https://fitz-yuan.github.io/Myodyssey/)

<details>
<summary>Abstract</summary>

Generalist motion-tracking policies trained on hundreds of hours of motion capture reproduce diverse human movements with humanoid robots and torque-driven characters. However, extending this capability to musculoskeletal models remains costly because of their more complex joint structures and muscle geometry, together with the need to control hundreds of redundant muscles. We present Myodyssey, a muscle-driven motion generalist for a 354-muscle full-body model, trained through a differentiable musculoskeletal world model. The world model computes muscle forces and joint torques analytically u...

</details>

<details>
<summary>Share</summary>

```
Myodyssey: A Muscle-Driven Motion Generalist Trained through a Differentiable Musculoskeletal World Model

Generalist motion-tracking policies trained on hundreds of hours of motion capture reproduce diverse human movements with humanoid robots and torque-driven characters.

arXiv: https://arxiv.org/abs/2611.40448
Project page: https://fitz-yuan.github.io/Myodyssey/

#worldmodels #robotics
```

</details>

---

### [Closed-form Action Projection for Constrained World Model Planning in Robotics](https://arxiv.org/abs/2611.38921)

**Authors:** Hasan Taha Bagci, Jieyi Bi, Fatma Elif Yalcindag, Xiang Zhou, Emre Koyuncu et al. (6 authors)

**Published:** 2026-11-28 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.38921) | [PDF](https://arxiv.org/pdf/2611.38921) | [Project Page](https://cap-wm.github.io/)

<details>
<summary>Abstract</summary>

Physical control systems face hard constraints at every manipulation step, such as strict bounds on contact force and velocity. However, existing reward-driven reinforcement learning struggles to enforce these limits. This challenge is compounded in practice because constraint satisfaction depends not only on the high-level predicted action, but also on the low-level controller's live state during execution. To bridge this gap, we introduce CAP (Closed-form Action Projection), a modular layer that imposes hard, state-dependent action constraints on learned policies and world-model planners. At...

</details>

<details>
<summary>Share</summary>

```
Closed-form Action Projection for Constrained World Model Planning in Robotics

Physical control systems face hard constraints at every manipulation step, such as strict bounds on contact force and velocity.

arXiv: https://arxiv.org/abs/2611.38921
Project page: https://cap-wm.github.io/

#worldmodels #robotics
```

</details>

---

### [PseudoWorld: 3D Pseudo-Supervision for Semantic Occupancy World Models](https://arxiv.org/abs/2611.37459)

**Authors:** Nicolas Schischka, Rohit Mohan, Abhinav Valada

**Published:** 2026-11-27 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37459) | [PDF](https://arxiv.org/pdf/2611.37459) | [Project Page](https://pseudoworld.cs.uni-freiburg.de)

<details>
<summary>Abstract</summary>

3D semantic occupancy world models provide rich semantic and spatial scene understanding of the environment evolution. However, their training typically requires expensive human-labeled 3D semantic annotations derived from LiDAR data. Existing approaches that avoid manual 3D annotations rely on 2D supervision, which provides only indirect constraints on 3D geometry and therefore underperforms. We propose PseudoWorld, a novel framework that leverages foundation models to generate 3D semantic pseudo-labels from posed multi-view images, enabling semantic occupancy world model training without hum...

</details>

<details>
<summary>Share</summary>

```
PseudoWorld: 3D Pseudo-Supervision for Semantic Occupancy World Models

3D semantic occupancy world models provide rich semantic and spatial scene understanding of the environment evolution.

arXiv: https://arxiv.org/abs/2611.37459
Project page: https://pseudoworld.cs.uni-freiburg.de

#worldmodels #robotics
```

</details>

---

### [A World Model for Assembly Sequence Planning](https://arxiv.org/abs/2611.35251)

**Authors:** Xilun Chen, Roozbeh Mottaghi

**Published:** 2026-11-25 (updated 2026-12-01) | **Categories:** cs.RO | **Relevance:** ★★★☆☆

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

### [WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130)

**Authors:** Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang, Jinan Zhang, Linchao Zhu

**Published:** 2026-11-25 (updated 2026-12-01) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.34130) | [PDF](https://arxiv.org/pdf/2611.34130) | [Code](https://github.com/chuziyuan139/WorldPhy)

<details>
<summary>Abstract</summary>

World models are increasingly used in robotics to improve the performance of embodied models. Compared with general-purpose video generation, robotics places more stringent requirements on world models. Generated videos must satisfy fine-grained physical constraints on robot motion and object interactions. However, existing world model benchmarks can overlook robotics specific physical details and struggle to assess them accurately. To address this problem, we introduce WorldPhy, a world model benchmark for accurate, fine-grained evaluation of physical plausibility in robotics. Our benchmark c...

</details>

<details>
<summary>Share</summary>

```
WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics

World models are increasingly used in robotics to improve the performance of embodied models.

arXiv: https://arxiv.org/abs/2611.34130
Code: https://github.com/chuziyuan139/WorldPhy

#worldmodels #robotics
```

</details>

---

### [DexUnity: Towards Unified Cross-Embodiment World Models for Dexterous Manipulation](https://arxiv.org/abs/2612.01411)

**Authors:** Junbin Xie, Kaixi Zhou, Zhuo Li, Mingyue Zhou, Ruibing Hou et al. (7 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Egocentric Data

**Links:** [arXiv](https://arxiv.org/abs/2612.01411) | [PDF](https://arxiv.org/pdf/2612.01411)

<details>
<summary>Abstract</summary>

Action-conditioned video world models predict future visual observations given candidate actions, offering a promising paradigm for robotic planning and learning. In dexterous manipulation, accurate prediction requires capturing fine-grained finger coordination, since subtle changes in hand kinematics can alter hand-object contacts and subsequent object motion. Collecting diverse demonstrations with dexterous robotic hands at scale remains costly. Egocentric human videos offer abundant examples of finger coordination and hand-object interactions, while robot demonstrations ground predictions i...

</details>

<details>
<summary>Share</summary>

```
DexUnity: Towards Unified Cross-Embodiment World Models for Dexterous Manipulation

Action-conditioned video world models predict future visual observations given candidate actions, offering a promising paradigm for robotic planning and learning.

arXiv: https://arxiv.org/abs/2612.01411

#worldmodels #robotics
```

</details>

---

### [EvoGauss: A Multimodal Structured Gaussian Evolution World Model For Occupancy Forecasting and Planning](https://arxiv.org/abs/2612.00716)

**Authors:** Kanglin Ning, Xingtao Wang, Wenrui Li, Kaiyuan Dong, Yu Gong et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.00716) | [PDF](https://arxiv.org/pdf/2612.00716)

<details>
<summary>Abstract</summary>

Occupancy-based world models connect three-dimensional scene understanding with future prediction and planning for autonomous driving. Current methods have two limitations: limited perception quality leaves scene initialization incomplete, while the lack of explicit local rigidity constraints permits structural drift during prediction. We propose EvoGauss a multimodal structured Gaussian evolution world model that addresses scene initialization and predictive consistency within a unified framework. EvoGauss reuses semantic Gaussians and encoder features from camera--LiDAR perception, then recu...

</details>

<details>
<summary>Share</summary>

```
EvoGauss: A Multimodal Structured Gaussian Evolution World Model For Occupancy Forecasting and Planning

Occupancy-based world models connect three-dimensional scene understanding with future prediction and planning for autonomous driving.

arXiv: https://arxiv.org/abs/2612.00716

#worldmodels #robotics
```

</details>

---

### [GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524)

**Authors:** Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu et al. (13 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41524) | [PDF](https://arxiv.org/pdf/2611.41524) | [Project Page](https://lty2226262.github.io/genone/)

<details>
<summary>Abstract</summary>

Multi-camera video generation is essential for driving world models. However, existing methods typically generate a separate video representation for each camera, repeatedly synthesizing overlapping scene content while requiring additional mechanisms to maintain cross-view consistency, which introduces substantial redundancy and computational overhead. We present GenOne, a \textit{generate once, render multiple views} framework that replaces separate camera-specific video representations with a compact, unified global scene-token representation. By representing shared scene content only once,...

</details>

<details>
<summary>Share</summary>

```
GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation

Multi-camera video generation is essential for driving world models.

arXiv: https://arxiv.org/abs/2611.41524
Project page: https://lty2226262.github.io/genone/

#worldmodels #robotics
```

</details>

---

### [BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334)

**Authors:** Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang

**Published:** 2026-11-26 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.36334) | [PDF](https://arxiv.org/pdf/2611.36334) | [Project Page](https://jiangchaokang.github.io/boschdreams-7v-report)

<details>
<summary>Abstract</summary>

Closed-loop validation of autonomous driving requires surround-camera video streams that preserve 3D geometric coherence across overlapping views, remain visually stable over multi-minute rollouts, respond faithfully to counterfactual maneuvers, and run at real-time sensor rates. We present BoschDreams-7V, a controllable seven-camera world model that decouples physical state evolution from neural sensor synthesis. An explicit 3D simulator advances traffic dynamics and projects HDMap vectors and oriented 3D bounding boxes into each calibrated camera. This lets a 28-block causal Diffusion Transf...

</details>

<details>
<summary>Share</summary>

```
BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving

Closed-loop validation of autonomous driving requires surround-camera video streams that preserve 3D geometric coherence across overlapping views, remain visually stable over multi-minute rollouts, respond faithfully...

arXiv: https://arxiv.org/abs/2611.36334
Project page: https://jiangchaokang.github.io/boschdreams-7v-report

#worldmodels #robotics
```

</details>

---

### [ShowNow: Fine-Grained Speculative Streaming for Responsive World Models](https://arxiv.org/abs/2611.34693)

**Authors:** Yiren Song, Guian Fang, Mike Zheng Shou

**Published:** 2026-11-25 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.34693) | [PDF](https://arxiv.org/pdf/2611.34693) | [Code](https://github.com/showlab/ShowNow)

<details>
<summary>Abstract</summary>

Interactive world models must generate video continuously while responding promptly to user actions. Real-time throughput alone leaves input latency unresolved: coarse generation blocks delay action updates, and generation after input adds work to the response path. We introduce ShowNow, a fine-grained speculative streaming framework that uses computation available during playback to prepare action-conditioned futures before input arrives. Single-latent commitment enables frequent decisions, while configurable preparation covers one to eight actions. We construct a matched multi-future dataset...

</details>

<details>
<summary>Share</summary>

```
ShowNow: Fine-Grained Speculative Streaming for Responsive World Models

Interactive world models must generate video continuously while responding promptly to user actions.

arXiv: https://arxiv.org/abs/2611.34693
Code: https://github.com/showlab/ShowNow

#worldmodels #robotics
```

</details>

---

### [Most of the Way There: Turning a Strong Video Prior into an Action-Conditioned World Model](https://arxiv.org/abs/2611.34435)

**Authors:** Zanyi Wang, Xia Chen, Liu Liu, Xianglong Guo, Dengyang Jiang et al. (9 authors)

**Published:** 2026-11-25 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.34435) | [PDF](https://arxiv.org/pdf/2611.34435) | [Project Page](https://xmz111.github.io/Dianjing/)

<details>
<summary>Abstract</summary>

Modern video generators excel at producing visually plausible futures guided by text and image prompts. Yet their emphasis on semantic plausibility does not guarantee fidelity to the physical consequences of specific actions. Action-conditioned world models (ACWMs), in contrast, aim to simulate how the world responds to robot actions, enabling scalable policy evaluation and improvement without costly real-world rollouts. The challenge is not merely to generate a plausible future, but to predict what follows from a specific physical action. As video priors grow stronger, we ask how little adapt...

</details>

<details>
<summary>Share</summary>

```
Most of the Way There: Turning a Strong Video Prior into an Action-Conditioned World Model

Modern video generators excel at producing visually plausible futures guided by text and image prompts.

arXiv: https://arxiv.org/abs/2611.34435
Project page: https://xmz111.github.io/Dianjing/

#worldmodels #robotics
```

</details>

---

### [Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation](https://arxiv.org/abs/2612.01845)

**Authors:** Shuyang Hao, Shuaijun Liu, Chenglong Zhang, Feiyang You, Ningxin Su

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.01845) | [PDF](https://arxiv.org/pdf/2612.01845)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models excel in robotic manipulation but often lack the explicit 3D physical foresight required for complex interactions. While integrating world models enables the anticipation of future states, unconditionally forecasting the entire global scene inherently dilutes a model's representational capacity, yielding imprecise spatial priors. In reality, physical interactions are strictly skill-dependent: the spatial geometric focus required to pick up an object differs drastically from the planar dynamics needed to push it. To address this, we propose Anticipating Physi...

</details>

<details>
<summary>Share</summary>

```
Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation

Vision-Language-Action (VLA) models excel in robotic manipulation but often lack the explicit 3D physical foresight required for complex interactions.

arXiv: https://arxiv.org/abs/2612.01845

#worldmodels #robotics
```

</details>

---

### [ShiftWM-Bench: Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts](https://arxiv.org/abs/2612.01237)

**Authors:** Xu-Jing Ye, Yuan-Gen Wang

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.01237) | [PDF](https://arxiv.org/pdf/2612.01237)

<details>
<summary>Abstract</summary>

Pretrained latent world models are typically evaluated under fixed within-episode dynamics, although changes during execution can invalidate the action-outcome relationships used for planning. We introduce ShiftWM-Bench, a benchmark of four task-specific, state-triggered dynamics changes in manipulation and navigation, with event timing and response parameters hidden from the planner. We study a planning stack with two complementary components and no test-time parameter updates. Proposal Shift combines latent retrieval, cross-entropy method (CEM) initialization, and reliability-weighted action...

</details>

<details>
<summary>Share</summary>

```
ShiftWM-Bench: Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts

Pretrained latent world models are typically evaluated under fixed within-episode dynamics, although changes during execution can invalidate the action-outcome relationships used for planning.

arXiv: https://arxiv.org/abs/2612.01237

#worldmodels #robotics
```

</details>

---

### [MetaBioFab: towards a world model for self-building and self-planning biofoundries](https://arxiv.org/abs/2612.01229)

**Authors:** Yuan Gao, Tong Si

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.01229) | [PDF](https://arxiv.org/pdf/2612.01229)

<details>
<summary>Abstract</summary>

Autonomous science calls for AI that can help design the laboratories in which it experiments. Building biofoundries and translating scientific goals into executable workflows draw on scarce expertise spanning biology, automation and systems integration. A laboratory world model could help AI reason from scientific goals to the capabilities a facility would need (self-building), and from a proposed configuration to executable experimental plans (self-planning). We developed MetaBioFab as a step toward this vision. It uses a shared executable model to generate and rehearse experimental plans an...

</details>

<details>
<summary>Share</summary>

```
MetaBioFab: towards a world model for self-building and self-planning biofoundries

Autonomous science calls for AI that can help design the laboratories in which it experiments.

arXiv: https://arxiv.org/abs/2612.01229

#worldmodels #robotics
```

</details>

---

### [Same Goal, Wrong Plan-Goal-Image Attacks on World-Model Planning](https://arxiv.org/abs/2612.00695)

**Authors:** Hyungmin Kim, Jinhyeok Jang, Min-Gyu Kim

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.00695) | [PDF](https://arxiv.org/pdf/2612.00695)

<details>
<summary>Abstract</summary>

Why would a robot reject a plan that would reach its target? A visual world-model planner scores plans by comparing their predicted outcomes with a goal image. A successful plan can lead a failing one by only a small margin. A barely noticeable change to the goal image can reverse that choice, but the final outcome does not reveal the plan left behind. We replay recorded candidates to find which ones reach the target. Using their predictions and replay outcomes, we perturb only the goal used for scoring. With the same plans and predictions, the planner chooses a failure in about two thirds of...

</details>

<details>
<summary>Share</summary>

```
Same Goal, Wrong Plan-Goal-Image Attacks on World-Model Planning

Why would a robot reject a plan that would reach its target?

arXiv: https://arxiv.org/abs/2612.00695

#worldmodels #robotics
```

</details>

---

### [Tactile-Based Robotic Object Manipulation: From Contact Perception and Sensorimotor Learning to Embodied Tactile Intelligence](https://arxiv.org/abs/2612.00432)

**Authors:** Mohsen Kaboli

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.00432) | [PDF](https://arxiv.org/pdf/2612.00432)

<details>
<summary>Abstract</summary>

Robotic object manipulation in unstructured environments requires intelligent systems to perceive, interpret, and regulate physical interactions under uncertainty. Although significant advances in visual perception and robot learning have improved manipulation capabilities, vision alone cannot reliably characterize local contact conditions, friction, compliance, incipient slip, internal object dynamics, or physical interactions under occlusion. Tactile sensing provides complementary information that enables robots to infer object properties, estimate interaction states, adapt manipulation stra...

</details>

<details>
<summary>Share</summary>

```
Tactile-Based Robotic Object Manipulation: From Contact Perception and Sensorimotor Learning to Embodied Tactile Intelligence

Robotic object manipulation in unstructured environments requires intelligent systems to perceive, interpret, and regulate physical interactions under uncertainty.

arXiv: https://arxiv.org/abs/2612.00432

#worldmodels #robotics
```

</details>

---

### [Rethinking Planning Recovery in Quantized Latent World Models](https://arxiv.org/abs/2611.40265)

**Authors:** Chunzheng Li, Jin Wang, Siao Liu, Zesheng Jia, Daqi Liu et al. (7 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.40265) | [PDF](https://arxiv.org/pdf/2611.40265)

<details>
<summary>Abstract</summary>

Low-bit weight quantization reduces the storage and transfer costs of latent world models for planning (LWM-P), but can substantially degrade their closed-loop planning performance. Yet the extent to which this degradation can be recovered across different world models remains unclear. Moreover, closed-loop success rates alone offer limited insight into the sources of planning degradation, motivating more controlled analysis of quantization-induced distortions. We first investigate recoverability through post-training calibration, showing that combining local reconstruction with global full-pr...

</details>

<details>
<summary>Share</summary>

```
Rethinking Planning Recovery in Quantized Latent World Models

Low-bit weight quantization reduces the storage and transfer costs of latent world models for planning (LWM-P), but can substantially degrade their closed-loop planning performance.

arXiv: https://arxiv.org/abs/2611.40265

#worldmodels #robotics
```

</details>

---

### [BFA-WAM: Bridging Future Motion and Robot Action Generation](https://arxiv.org/abs/2611.38496)

**Authors:** Fengyuan Liu, Fu Rong, Shaoyu Chen, Hui Sun, Qian Zhang et al. (6 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.38496) | [PDF](https://arxiv.org/pdf/2611.38496) | [Project Page](https://bfa-wam.github.io/)

<details>
<summary>Abstract</summary>

World action models (WAMs) use predictive world representations to guide robotic action generation. However, appearance-oriented prediction supervises motion only indirectly, while token-wise attention does not explicitly turn world information into shared modulation of action-layer updates. We introduce BFA-WAM, a framework that combines explicit future-motion supervision with world-conditioned action refinement. RGB-flow fusion (RFF) allows action queries to attend jointly to current RGB features and flow-supervised future features, linking anticipated displacement to visible objects and the...

</details>

<details>
<summary>Share</summary>

```
BFA-WAM: Bridging Future Motion and Robot Action Generation

World action models (WAMs) use predictive world representations to guide robotic action generation.

arXiv: https://arxiv.org/abs/2611.38496
Project page: https://bfa-wam.github.io/

#worldmodels #robotics
```

</details>

---

### [Peeled Depth as a Unified Action Interface for Dexterous World Models](https://arxiv.org/abs/2611.36535)

**Authors:** Alara Dirik, Rolandos Alexandros Potamias, Stefanos Zafeiriou

**Published:** 2026-11-26 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.36535) | [PDF](https://arxiv.org/pdf/2611.36535) | [Project Page](https://alaradirik.github.io/hoiworld/)

<details>
<summary>Abstract</summary>

Emerging dexterous world models predict how a scene evolves under hand-object interaction, but are driven by hand trajectories alone. Hand trajectories offer fine-grained control, but the natural command is often what should happen to the object. We present HOIWorld, a flexible dexterous world model that can be driven by bimanual hand trajectories, 6-DoF object trajectories, or both, and imagines whatever the action leaves unspecified. Our key idea is a geometric action compiler that renders scene, camera, and action into a hybrid control video, in which the controlled hands or objects appear...

</details>

<details>
<summary>Share</summary>

```
Peeled Depth as a Unified Action Interface for Dexterous World Models

Emerging dexterous world models predict how a scene evolves under hand-object interaction, but are driven by hand trajectories alone.

arXiv: https://arxiv.org/abs/2611.36535
Project page: https://alaradirik.github.io/hoiworld/

#worldmodels #robotics
```

</details>

---

### [Aegis-VLA: Reliability-Gated Action Refinement via a Trajectory World Model for Dynamic Object Manipulation](https://arxiv.org/abs/2611.33993)

**Authors:** Lennox Wei, Jiaqi Yao, Shixin Sun, Yuanzheng Zhang, Jianhua Han et al. (8 authors)

**Published:** 2026-11-25 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2611.33993) | [PDF](https://arxiv.org/pdf/2611.33993)

<details>
<summary>Abstract</summary>

Dynamic object manipulation requires maintaining spatial and temporal alignment with targets that continue to move during inference and execution. Although future prediction can inform action correction, an accurate forecast does not establish whether modifying an existing action would be beneficial. We present Aegis-VLA, a world-model-guided vision-language-action (VLA) framework that generates predictive action corrections and separately determines whether and how strongly to apply them. A Trajectory World Model combines kinematic extrapolation with learned residual dynamics to predict objec...

</details>

<details>
<summary>Share</summary>

```
Aegis-VLA: Reliability-Gated Action Refinement via a Trajectory World Model for Dynamic Object Manipulation

Dynamic object manipulation requires maintaining spatial and temporal alignment with targets that continue to move during inference and execution.

arXiv: https://arxiv.org/abs/2611.33993

#worldmodels #robotics
```

</details>

---

### [$μ$MPC: Microsecond-Scale Nonlinear and World Model Control from Edge to GPU via Koopman-Linearized Precompilation](https://arxiv.org/abs/2611.34597)

**Authors:** Devesh Nath, Glen Chou

**Published:** 2026-11-25 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.34597) | [PDF](https://arxiv.org/pdf/2611.34597) | [Project Page](https://www.deveshnath.com/projects/micrompc/)

<details>
<summary>Abstract</summary>

We present $μ$MPC, a fast model predictive control (MPC) framework that reduces online computation using learned Koopman-linearized dynamics. By precomputing finite-horizon control-to-output maps, $μ$MPC eliminates lifted-state trajectories, yielding an action-only Koopman-Compiled QP (KC-QP) with $Hn_u$ decision variables, independent of lifted dimension. A fixed, precomputed primal operator enables efficient primal-dual iterations using only matrix-vector products and projections, accommodating changing goals and constraints without refactorization. This efficiency also enables control-aware...

</details>

<details>
<summary>Share</summary>

```
$μ$MPC: Microsecond-Scale Nonlinear and World Model Control from Edge to GPU via Koopman-Linearized Precompilation

We present $μ$MPC, a fast model predictive control (MPC) framework that reduces online computation using learned Koopman-linearized dynamics.

arXiv: https://arxiv.org/abs/2611.34597
Project page: https://www.deveshnath.com/projects/micrompc/

#worldmodels #robotics
```

</details>

---

### [DuoWM:Integrating Dual 6-DoF Visual Flows into Action-Conditioned Drone World Model](https://arxiv.org/abs/2611.33779)

**Authors:** Zixuan Li, Kangyao Huang, Meng Xu, Wan Tian, Xiaoyu Tang et al. (11 authors)

**Published:** 2026-11-25 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.33779) | [PDF](https://arxiv.org/pdf/2611.33779)

<details>
<summary>Abstract</summary>

Action-conditioned video world models generate future observations from an initial frame and a camera trajectory, but often fail to align camera commands with visual dynamics or represent full 6-DoF scene transformations. We present DuoWM, a first-person drone video world model with two complementary visual conditions. Action flow projects future camera positions and orientations into each target frame, while Object flow forward-warps the initial observation and overlays local 6-DoF transformations to ground the induced scene motion. We further introduce transform-aware pretraining, which pair...

</details>

<details>
<summary>Share</summary>

```
DuoWM:Integrating Dual 6-DoF Visual Flows into Action-Conditioned Drone World Model

Action-conditioned video world models generate future observations from an initial frame and a camera trajectory, but often fail to align camera commands with visual dynamics or represent full 6-DoF scene transformati...

arXiv: https://arxiv.org/abs/2611.33779

#worldmodels #robotics
```

</details>

---

### [What do elite plans tell us? Matched controls for visual world-model planning](https://arxiv.org/abs/2612.00814)

**Authors:** Alexandre Cassimiro Andreani

**Published:** 2026-12-01 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.00814) | [PDF](https://arxiv.org/pdf/2612.00814)

<details>
<summary>Abstract</summary>

A visual planner keeps the action sequences with the lowest predicted cost for its next round of search. Does learning to rank plans on opposite sides of that cutoff help an agent reach its goal? In Wall, we tested whether the agent could navigate when a doorway moved (adaptation) and still solve tasks with the doorway in its original position (retention). In a pilot, ranking across the cutoff (frontier ranking) solved eight more adaptation tasks than uniform ranking and one more than multistep regression alone. We then tested 64 new tasks, 32 per layout. Regression solved more adaptation task...

</details>

<details>
<summary>Share</summary>

```
What do elite plans tell us? Matched controls for visual world-model planning

A visual planner keeps the action sequences with the lowest predicted cost for its next round of search.

arXiv: https://arxiv.org/abs/2612.00814

#worldmodels #robotics
```

</details>

---

### [GRAVITY: Physically Grounded Audio-Visual Object Removal](https://arxiv.org/abs/2612.00215)

**Authors:** Zijun Cui, Weiguo Pian, Kai Wang, Saksham Singh Kushwaha, Sayan Nag et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.SD | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.00215) | [PDF](https://arxiv.org/pdf/2612.00215) | [Project Page](https://zijuncui.com/GRAVITY/)

<details>
<summary>Abstract</summary>

Removing an object from interactions changes the state of the world, and a different state leads to a different future: other objects could take new paths, contact new objects of different materials, and make new sounds. Recent video object removal methods begin to delete an object together with some of its effects: if a hand were deleted, the balloon it held would float up. However, these models fail when the removal leads to new contacts with different objects, and they do not generate the sounds of these new contacts. We introduce physically grounded audio-visual object removal, a new task...

</details>

<details>
<summary>Share</summary>

```
GRAVITY: Physically Grounded Audio-Visual Object Removal

Removing an object from interactions changes the state of the world, and a different state leads to a different future: other objects could take new paths, contact new objects of different materials, and make new sounds.

arXiv: https://arxiv.org/abs/2612.00215
Project page: https://zijuncui.com/GRAVITY/

#worldmodels #robotics
```

</details>

---

### [Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds](https://arxiv.org/abs/2611.41277)

**Authors:** Anbang Wang, Jiahao Lu, Yongsen Mao, Hongli Xu, Weilong Yan et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41277) | [PDF](https://arxiv.org/pdf/2611.41277) | [Project Page](https://aawangas.github.io/ref-renderer/)

<details>
<summary>Abstract</summary>

Code world models, where coding agents or 3D programs construct a scene and explore it along a camera path, require specifying both how a world evolves across views and what each instance looks like. Existing renderers guide layout and camera motion with geometric proxies (such as depth maps, 3D boxes, or coarse meshes), assuming that the opening frame and text suffice to define appearance. This assumption breaks once exploration uncovers regions outside the initial view: newly emerging objects are absent from the opening frame, and neither coarse geometry nor text can specify exact visual ide...

</details>

<details>
<summary>Share</summary>

```
Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds

Code world models, where coding agents or 3D programs construct a scene and explore it along a camera path, require specifying both how a world evolves across views and what each instance looks like.

arXiv: https://arxiv.org/abs/2611.41277
Project page: https://aawangas.github.io/ref-renderer/

#worldmodels #robotics
```

</details>

---

### [PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative](https://arxiv.org/abs/2611.40807)

**Authors:** Yakun Cui, Bocheng Zeng, Wangchenhui Wu, Hang Du, Baijia Yu et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.40807) | [PDF](https://arxiv.org/pdf/2611.40807)

<details>
<summary>Abstract</summary>

Video generators serve as world models and supply training data for embodied agents. A falling ball can look convincing even when it accelerates at the wrong rate. When qualitative and quantitative tests use different scenes, it is hard to separate errors in the physics from differences in scene difficulty. PhysQ2QBench tests physical consistency at five levels on the same controlled scenes, from qualitative behavior to numerical agreement. Its 594 inputs support 1,231 evaluation samples across 23 tasks in six physics families, including optics, electromagnetism and thermal physics, with a sep...

</details>

<details>
<summary>Share</summary>

```
PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative

Video generators serve as world models and supply training data for embodied agents.

arXiv: https://arxiv.org/abs/2611.40807

#worldmodels #robotics
```

</details>

---

### [ActListen: Acoustic World Models for 3D LiDAR Sound-Source Segmentation](https://arxiv.org/abs/2611.38645)

**Authors:** Haozhuang Chi, Soumyaratna Debnath, Haoyu Li, Taorui Wang, Chen Lv et al. (6 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV, cs.SD | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.38645) | [PDF](https://arxiv.org/pdf/2611.38645) | [Project Page](https://empactlab.github.io/ActListen/)

<details>
<summary>Abstract</summary>

Sound source grounding connects acoustic observations to the physical objects producing them. LiDAR provides precise 3D geometry, wide spatial coverage, and illumination-independent sensing, yet its potential for sound source grounding remains largely unexplored. To address this gap, we introduce AudLiSeg, the first benchmark for audio-prompted LiDAR segmentation, comprising 4,800 indoor observations across 52 HM3D scenes and 1,700 outdoor observations on KITTI/SemanticKITTI, with four-channel spatial audio, multi-pose sensing, and point-level active-source annotations. Consequently, we propos...

</details>

<details>
<summary>Share</summary>

```
ActListen: Acoustic World Models for 3D LiDAR Sound-Source Segmentation

Sound source grounding connects acoustic observations to the physical objects producing them.

arXiv: https://arxiv.org/abs/2611.38645
Project page: https://empactlab.github.io/ActListen/

#worldmodels #robotics
```

</details>

---

### [EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization](https://arxiv.org/abs/2611.37129)

**Authors:** Haiyan Qin, Rui Wan, Jinchen Han, Shulin Zeng, Guohao Dai et al. (7 authors)

**Published:** 2026-11-27 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; 2 distinct keyword hits; code repo

**Also relevant to:** Vision-Language-Action Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37129) | [PDF](https://arxiv.org/pdf/2611.37129) | [Code](https://github.com/qhy991/EngineTailor)

<details>
<summary>Abstract</summary>

Production inference frameworks such as vLLM and SGLang span models, devices, schedulers, and workloads. Their breadth creates a large, coupled optimization surface: retrieving editable fragments does not give a coding agent a coherent view of the complete execution path or a change's end-to-end effects. EngineTailor instead provides each model-device-workload target with a minimal but complete inference engine. It excludes unrelated serving functionality while retaining the target's complete execution and verification path. A Manager Agent turns measured bottlenecks into bounded tasks for fre...

</details>

<details>
<summary>Share</summary>

```
EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization

Production inference frameworks such as vLLM and SGLang span models, devices, schedulers, and workloads.

arXiv: https://arxiv.org/abs/2611.37129
Code: https://github.com/qhy991/EngineTailor

#worldmodels #robotics
```

</details>

---

### [Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932)

**Authors:** Yihang Luo, Zunnan Xu, Shangchen Zhou, Yushi Lan, Kang Liao et al. (15 authors)

**Published:** 2026-11-27 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37932) | [PDF](https://arxiv.org/pdf/2611.37932) | [Project Page](https://mundo-world-model.github.io/)

<details>
<summary>Abstract</summary>

World models simulate how environments evolve under actions and physical conditions. Existing video models capture rich appearance and motion priors, but implicit scene states limit direct control over the objects and physical properties that determine an interaction. We present Mundo, a customizable world model that represents objects and their physical properties in an editable, executable scene program. Given context views of a scene, a vision-language agent recovers the object layout and refines it through automatic visual verification and numerical fitting. The program separates spatial l...

</details>

<details>
<summary>Share</summary>

```
Mundo: Towards Customizable World Models

World models simulate how environments evolve under actions and physical conditions.

arXiv: https://arxiv.org/abs/2611.37932
Project page: https://mundo-world-model.github.io/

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

### [WorldUAV: Scaling UAV Data Synthesis via World Models](https://arxiv.org/abs/2611.33682)

**Authors:** Xuewen Liu, Mengjuan Chen, Jing Zhang, Mengzhe Shen, Zekun Xu et al. (10 authors)

**Published:** 2026-11-25 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.33682) | [PDF](https://arxiv.org/pdf/2611.33682) | [Project Page](https://bienluky.github.io/WorldUAV/)

<details>
<summary>Abstract</summary>

UAV detection and tracking remain constrained by the scarcity of high-quality training data. Existing game-engine-based synthetic UAV data suffer from a substantial synthetic-to-real gap, while the high cost of manually collected real-world UAV data limits dataset scale. Therefore, we introduce WorldUAV, a high-quality UAV dataset constructed through an efficient framework powered by world models. Specifically, WorldUAV directly integrates UAVs into readily available real-world videos, naturally preserving realistic backgrounds, illumination, and scene dynamics. Leveraging the spatiotemporal p...

</details>

<details>
<summary>Share</summary>

```
WorldUAV: Scaling UAV Data Synthesis via World Models

UAV detection and tracking remain constrained by the scarcity of high-quality training data.

arXiv: https://arxiv.org/abs/2611.33682
Project page: https://bienluky.github.io/WorldUAV/

#worldmodels #robotics
```

</details>

---

### [VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591)

**Authors:** Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina

**Published:** 2026-11-25 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.33591) | [PDF](https://arxiv.org/pdf/2611.33591) | [Project Page](https://research.nvidia.com/labs/sil/projects/vivaworld/)

<details>
<summary>Abstract</summary>

Long-horizon video generation is key to interactive world modeling, physical intelligence, and spatial reasoning, yet maintaining geometric consistency and accurate camera control remains challenging without 3D grounding. We introduce \textbf{VivaWorld}, a framework for generating geometry- and view-consistent long videos from an image. We first construct a compositional hybrid 3D representation that combines reconstructed point clouds, which preserve observed scene geometry and appearance, with generated textured meshes, which provide complete object geometry across $360^\circ$ novel views. W...

</details>

<details>
<summary>Share</summary>

```
VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors

Long-horizon video generation is key to interactive world modeling, physical intelligence, and spatial reasoning, yet maintaining geometric consistency and accurate camera control remains challenging without 3D ground...

arXiv: https://arxiv.org/abs/2611.33591
Project page: https://research.nvidia.com/labs/sil/projects/vivaworld/

#worldmodels #robotics
```

</details>

---

### [DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation](https://arxiv.org/abs/2612.00916)

**Authors:** Yuheng Zhao, Jianshu Hu, Zhiyuan Guan, Shujia Li, Yutong Ban

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Egocentric Data

**Links:** [arXiv](https://arxiv.org/abs/2612.00916) | [PDF](https://arxiv.org/pdf/2612.00916)

<details>
<summary>Abstract</summary>

Latent world models have manifested great potential in enhancing policies' performance on various kinds of gripper-based manipulation tasks with world dynamic priors gained through pretraining over colossal egocentric data, but extending their success to dexterous manipulation tasks remains challenging because the coarse-grained nature of latent feature representations makes it difficult to fully model the fine details of interactions between dexterous hands and objects. To better incorporate object-awareness into action generation, we introduce DexLaWAM, a geometry-supervised latent world-act...

</details>

<details>
<summary>Share</summary>

```
DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation

Latent world models have manifested great potential in enhancing policies' performance on various kinds of gripper-based manipulation tasks with world dynamic priors gained through pretraining over colossal egocentric...

arXiv: https://arxiv.org/abs/2612.00916

#worldmodels #robotics
```

</details>

---

### [Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning](https://arxiv.org/abs/2612.01869)

**Authors:** Marc Höftmann, Jan Robine, Stefan Harmeling

**Published:** 2026-12-01 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.01869) | [PDF](https://arxiv.org/pdf/2612.01869)

<details>
<summary>Abstract</summary>

A single goal image shows both task-relevant information and incidental visual details, although many visually different outcomes may solve the same task. We extend LeWorldModel (LeWM) to plan toward sets of successful outcomes by separating predictive representations from goal-specific cost evaluation. We freeze the encoder and action-conditioned latent dynamics and learn a goal projector, used as either a linear map or a nonlinear network. The distance between a projected latent vector and the mean of projected goal examples defines the planning cost. Training combines compactness of success...

</details>

<details>
<summary>Share</summary>

```
Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning

A single goal image shows both task-relevant information and incidental visual details, although many visually different outcomes may solve the same task.

arXiv: https://arxiv.org/abs/2612.01869

#worldmodels #robotics
```

</details>

---

### [AeroOcc: Geometry-Aware 4D Occupancy Generation for Aerial World Modeling](https://arxiv.org/abs/2612.01672)

**Authors:** Jianqiang Xiao, Zhengyang Han, Xiang Deng, Zhekai Zhang, Changfeng Sun et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.01672) | [PDF](https://arxiv.org/pdf/2612.01672)

<details>
<summary>Abstract</summary>

Three-dimensional semantic occupancy provides a structured representation of scene geometry, free space, and unobserved regions, offering a promising foundation for unmanned aerial vehicle (UAV) motion planning. However, onboard sensors provide only partial observations, motivating generative models that learn the spatiotemporal distribution of aerial occupancy as a foundation for future predictive world models. Existing 4D occupancy generation methods target autonomous driving, whose planar motion and constrained viewpoints differ from aerial environments. To address this gap, we introduce Ae...

</details>

<details>
<summary>Share</summary>

```
AeroOcc: Geometry-Aware 4D Occupancy Generation for Aerial World Modeling

Three-dimensional semantic occupancy provides a structured representation of scene geometry, free space, and unobserved regions, offering a promising foundation for unmanned aerial vehicle (UAV) motion planning.

arXiv: https://arxiv.org/abs/2612.01672

#worldmodels #robotics
```

</details>

---

### [Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents](https://arxiv.org/abs/2612.00978)

**Authors:** Shan You, Fei Wang, Wenhao Li, Ruixuan Zhang, Feng Lv et al. (26 authors)

**Published:** 2026-12-01 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.00978) | [PDF](https://arxiv.org/pdf/2612.00978)

<details>
<summary>Abstract</summary>

General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging. World-action models (WAMs) can bridge this gap, but physical capability alone does not make them reliably accessible to an agent. We identify steerability as a core WAM requirement in agentic systems: correctly executing the current instruction across temporal granularities and under instruction updates. Pretraining steerable WAMs at scale faces two challenges: episode-level supervision rarely covers multi-granularity instructions, and missing action labels and embodime...

</details>

<details>
<summary>Share</summary>

```
Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents

General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging.

arXiv: https://arxiv.org/abs/2612.00978

#worldmodels #robotics
```

</details>

---

### [ReKAP: Residual Koopman Adaptation of Pretrained World Models](https://arxiv.org/abs/2612.00711)

**Authors:** Yinhong Qin, Sriram S. K. S. Narayanan, Umesh Vaidya, Luyang Zhao

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.00711) | [PDF](https://arxiv.org/pdf/2612.00711)

<details>
<summary>Abstract</summary>

A pretrained world model can become inaccurate when a robot changes policy, encounters new terrain, or carries an unknown load. Retraining the world model can be costly, raising two research questions: when is lightweight online correction sufficient to adapt a pretrained world model, and when does improved prediction translate into better robot performance? To explore these questions, we introduce a compact error-feedback predictor that is fitted by ridge regression and adapted using recursive least squares, with corrected states fed back into the model's recurrent history. Our experiments fi...

</details>

<details>
<summary>Share</summary>

```
ReKAP: Residual Koopman Adaptation of Pretrained World Models

A pretrained world model can become inaccurate when a robot changes policy, encounters new terrain, or carries an unknown load.

arXiv: https://arxiv.org/abs/2612.00711

#worldmodels #robotics
```

</details>

---

### [LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903)

**Authors:** Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41903) | [PDF](https://arxiv.org/pdf/2611.41903)

<details>
<summary>Abstract</summary>

Anticipating how actions and cameras reshape the observed world is central to embodied intelligence. Joint embodied 4D world models achieve this by predicting future appearance and 3D geometry, serving as learned simulators for policy training and data generation. Video diffusion Transformers have become the mainstream backbone for such models, but face two challenges in robotics. First, joint appearance-geometry generation increases both parameters and latency with depth, making deployment on robots costly. Second, generalized camera-action control remains challenging, as actions and cameras...

</details>

<details>
<summary>Share</summary>

```
LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control

Anticipating how actions and cameras reshape the observed world is central to embodied intelligence.

arXiv: https://arxiv.org/abs/2611.41903

#worldmodels #robotics
```

</details>

---

### [ForeSay: Reading World-Model Predictions with Language](https://arxiv.org/abs/2611.41120)

**Authors:** Yanshen Xie, Shicheng Yin, Kaixuan Yin, Yang Liu

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41120) | [PDF](https://arxiv.org/pdf/2611.41120)

<details>
<summary>Abstract</summary>

Goal-image planners built on action-conditioned world models score each predicted outcome by its feature distance to a goal image. For a frozen V-JEPA 2-AC predictor, we ask what changes when its predicted features are compared with the same goal image in another space, and whether sentences can then take the place of goal images. To answer both questions, we map these features into SigLIP's image-text space with ForeSay, a head trained on demonstration frames without text or task-outcome labels. In rearranged LIBERO layouts, a held object must go into a basket without displacing the basket or...

</details>

<details>
<summary>Share</summary>

```
ForeSay: Reading World-Model Predictions with Language

Goal-image planners built on action-conditioned world models score each predicted outcome by its feature distance to a goal image.

arXiv: https://arxiv.org/abs/2611.41120

#worldmodels #robotics
```

</details>

---

### [GOALPOST: Where Does the Planning Gain from Test-Time Adaptation Come From?](https://arxiv.org/abs/2611.41101)

**Authors:** Peng Zou, Shicheng Yin, Ziang Ni, Kaixuan Yin, Xiyuan Zhang et al. (7 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41101) | [PDF](https://arxiv.org/pdf/2611.41101)

<details>
<summary>Abstract</summary>

Test-time adaptation, a gradient step on recent prediction errors after each replan, raises the success of latent world models at reaching goals by 25.4 points on PushObj. One explanation is that the adapted model better predicts how the outcome changes with the action. However, on the planner's candidates, its predictions improve mostly in a shared shift, a change common to all candidates, and barely in how they differ between candidates. Under a latent goal-reaching cost, this shift has the same effect as moving the goal. GOALPOST, our closed-loop diagnostic, adds this shift to the frozen mo...

</details>

<details>
<summary>Share</summary>

```
GOALPOST: Where Does the Planning Gain from Test-Time Adaptation Come From?

Test-time adaptation, a gradient step on recent prediction errors after each replan, raises the success of latent world models at reaching goals by 25.4 points on PushObj.

arXiv: https://arxiv.org/abs/2611.41101

#worldmodels #robotics
```

</details>

---

### [Planning as Likelihood Evaluation: A Score-Based Theory of Joint-Embedding World Models](https://arxiv.org/abs/2611.39990)

**Authors:** Junyi Hu, Zhewen He, Shuaihang Yuan, Haomian Huang, Jiazhao Liang et al. (7 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39990) | [PDF](https://arxiv.org/pdf/2611.39990)

<details>
<summary>Abstract</summary>

Joint-embedding world models predict the future in representation space, and a robot plans with them by scoring imagined outcomes against a goal. The score is written by hand: a distance between the latent rolled out to the horizon and the goal latent. It treats an implausible goal like a likely one, sees the goal at one fixed scale, accepts only image goals, and costs a rollout per candidate. We take a different view of the same model. Under denoising score matching, the predictor's objective at a goal bounds the negative log-likelihood of that goal under the candidate actions, and the hand-w...

</details>

<details>
<summary>Share</summary>

```
Planning as Likelihood Evaluation: A Score-Based Theory of Joint-Embedding World Models

Joint-embedding world models predict the future in representation space, and a robot plans with them by scoring imagined outcomes against a goal.

arXiv: https://arxiv.org/abs/2611.39990

#worldmodels #robotics
```

</details>

---

### [Online World-Model-Boosted Planning for Multi-Agent Quadruped Soccer](https://arxiv.org/abs/2611.39423)

**Authors:** Hanzhong Zhong, Dongjie Zhu, Yu Chen, Xiang Li

**Published:** 2026-11-29 | **Categories:** cs.RO, cs.MA | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39423) | [PDF](https://arxiv.org/pdf/2611.39423)

<details>
<summary>Abstract</summary>

Learning coordinated behaviors in multi-agent systems remains challenging due to delayed scoring events, strong inter-agent coupling, and large joint action spaces, which make model-free exploration highly sample-inefficient. We study this problem in multi-quadruped robot soccer, which is a representative and commonly-used benchmark. Specifically, each robot selects among pretrained repositioning, dribbling, and kicking skills together with continuous command parameters while competing against mobile opponents through self-play. We propose an online model-based multi-agent reinforcement learni...

</details>

<details>
<summary>Share</summary>

```
Online World-Model-Boosted Planning for Multi-Agent Quadruped Soccer

Learning coordinated behaviors in multi-agent systems remains challenging due to delayed scoring events, strong inter-agent coupling, and large joint action spaces, which make model-free exploration highly sample-inef...

arXiv: https://arxiv.org/abs/2611.39423

#worldmodels #robotics
```

</details>

---

### [Amortizing Object-Trajectory Tracking with a Differentiable Contact World Model](https://arxiv.org/abs/2611.39343)

**Authors:** Zhewen He, Junyi Hu, Jiazhao Liang, Haomian Huang, Shuaihang Yuan et al. (6 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39343) | [PDF](https://arxiv.org/pdf/2611.39343)

<details>
<summary>Abstract</summary>

Teaching a robot arm a large library of contact-rich skills typically requires repeated model-free reinforcement learning, whose cost grows with every new task. We cast manipulation as object-trajectory imitation, where a single policy must make an object follow a target 6-DoF trajectory, and ask whether one differentiable world model can amortize policy learning across tens of thousands of such trajectories. We introduce ObjMimic, whose contact-patch world model operates on partial point clouds and couples contacts through friction-cone-constrained impulses. A learned reliability gate control...

</details>

<details>
<summary>Share</summary>

```
Amortizing Object-Trajectory Tracking with a Differentiable Contact World Model

Teaching a robot arm a large library of contact-rich skills typically requires repeated model-free reinforcement learning, whose cost grows with every new task.

arXiv: https://arxiv.org/abs/2611.39343

#worldmodels #robotics
```

</details>

---

### [Recursive Self-Models for Efficient and Long-Horizon JEPA Planning](https://arxiv.org/abs/2611.39342)

**Authors:** Zhewen He, Junyi Hu, Jiazhao Liang, Haomian Huang, Zhenhua Li et al. (7 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39342) | [PDF](https://arxiv.org/pdf/2611.39342)

<details>
<summary>Abstract</summary>

Latent world models plan by searching for actions whose imagined outcome approaches a goal, but this signal is reliable only a few steps ahead. Hierarchical planners extend reach by proposing subgoals with a coarser world model, yet the lower-level planner often cannot reach those subgoals. We argue that the upper level should model where its own lower-level planner lands when pursuing a subgoal, rather than how the world evolves under abstract actions. We call this a self-model, and the resulting recursive planner RS-JEPA. Since reach can only be measured by execution, the self-improvement lo...

</details>

<details>
<summary>Share</summary>

```
Recursive Self-Models for Efficient and Long-Horizon JEPA Planning

Latent world models plan by searching for actions whose imagined outcome approaches a goal, but this signal is reliable only a few steps ahead.

arXiv: https://arxiv.org/abs/2611.39342

#worldmodels #robotics
```

</details>

---

### [ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation](https://arxiv.org/abs/2611.39215)

**Authors:** Jingxing Li, Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan

**Published:** 2026-11-29 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39215) | [PDF](https://arxiv.org/pdf/2611.39215)

<details>
<summary>Abstract</summary>

3D Gaussian Splatting is moving from view synthesis into robotics, where online Gaussian world models let manipulation policies act on the predicted motion of objects. Fitting and reading tens of thousands of Gaussians at every step is costly, so these models need pruning, but existing pruning criteria were designed for rendering: they rank a Gaussian by its contribution to the image. A robot is judged by whether its task succeeds, not by how the scene renders. We show that the rendering quality of a pruned world model does not decide the success of the policy that reads it, and we redesign th...

</details>

<details>
<summary>Share</summary>

```
ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation

3D Gaussian Splatting is moving from view synthesis into robotics, where online Gaussian world models let manipulation policies act on the predicted motion of objects.

arXiv: https://arxiv.org/abs/2611.39215

#worldmodels #robotics
```

</details>

---

### [Tiny Dreamer: Lightweight World Models for RGB UAV Control](https://arxiv.org/abs/2611.38471)

**Authors:** Mengzhao Li, Zijing Zhang, Ruixin Wang, Muhan Lyu, Jifeng Hu et al. (9 authors)

**Published:** 2026-11-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.38471) | [PDF](https://arxiv.org/pdf/2611.38471)

<details>
<summary>Abstract</summary>

Vision-based UAV control requires temporal reasoning within limited onboard computing budgets, while actuator mismatch complicates the prediction of action outcomes. We present Tiny Dreamer, a lightweight world-model framework designed to reduce online computation and improve policy learning under actuator variation. A Dynamic Routing Network (DRNet) adaptively activates directional, local, and spectral branches with low-rank channel mixing, while a causal Transformer summarizes RGB and command history. Actuator-Conditioned Imagination (ACI) conditions a few-step latent generator on thrust gai...

</details>

<details>
<summary>Share</summary>

```
Tiny Dreamer: Lightweight World Models for RGB UAV Control

Vision-based UAV control requires temporal reasoning within limited onboard computing budgets, while actuator mismatch complicates the prediction of action outcomes.

arXiv: https://arxiv.org/abs/2611.38471

#worldmodels #robotics
```

</details>

---

### [PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning](https://arxiv.org/abs/2611.38268)

**Authors:** PAN Team, Jiuhai Chen, Mingkai Deng, Zeyu Feng, Yi Gu et al. (31 authors)

**Published:** 2026-11-27 | **Categories:** cs.LG, cs.AI, cs.CL | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; 2 distinct keyword hits; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.38268) | [PDF](https://arxiv.org/pdf/2611.38268)

<details>
<summary>Abstract</summary>

Physical intelligence, the understanding of the physical world necessary for acting within it, requires a model grounded in an "Aristotelian" world of observable consequences, rather than only a "Platonic" world of abstract representations. Such a world model must simulate how actions change the world by reasoning about conceptual (e.g., what happens) and perceptual information (e.g., what it looks like) to produce predictions that can be checked against observations, letting an agent reason about the outcomes of its choices before acting. We build PAN 2, an open-source world model for these r...

</details>

<details>
<summary>Share</summary>

```
PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning

Physical intelligence, the understanding of the physical world necessary for acting within it, requires a model grounded in an "Aristotelian" world of observable consequences, rather than only a "Platonic" world of ab...

arXiv: https://arxiv.org/abs/2611.38268

#worldmodels #robotics
```

</details>

---

### [Apollo World: Building Driveable Worlds at Scale](https://arxiv.org/abs/2611.36445)

**Authors:** Chao Ban, Yangyang Chang, Kai Cheng, Yu Guo, Baicheng Li et al. (30 authors)

**Published:** 2026-11-26 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.36445) | [PDF](https://arxiv.org/pdf/2611.36445) | [Project Page](https://apollogo.com/apolloworld)

<details>
<summary>Abstract</summary>

Autonomous driving requires experience with rare and unfamiliar situations, as well as interactions that change in response to the vehicle's actions. Driving logs provide an essential foundation, but each recording captures only one realization of a scene: one route, one set of conditions, and one sequence of interactions. To model how these interactions unfold under different driving decisions, we introduce Apollo World, an agentic multimodal world model for autonomous driving. Apollo World builds an Agentic World in which traffic participants are modeled as interacting AI-driven agents. Each...

</details>

<details>
<summary>Share</summary>

```
Apollo World: Building Driveable Worlds at Scale

Autonomous driving requires experience with rare and unfamiliar situations, as well as interactions that change in response to the vehicle's actions.

arXiv: https://arxiv.org/abs/2611.36445
Project page: https://apollogo.com/apolloworld

#worldmodels #robotics
```

</details>

---

### [Was the Model Given the Right Action? Auditing and Repairing Action Interfaces in Navigation World Models](https://arxiv.org/abs/2611.34739)

**Authors:** Ajmain Istiak Apon, Md Mehedi Hasan, Sejuti Rahman

**Published:** 2026-11-25 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.34739) | [PDF](https://arxiv.org/pdf/2611.34739)

<details>
<summary>Abstract</summary>

World models are evaluated by predicting future observations from actions. These evaluations assume that actions are prepared the same way as during training, but an unchecked mismatch can make a model appear less accurate than it is. We audit this assumption in Navigation World Models (NWM) and find three interacting differences between its training and rollout code. Correcting the inputs, without retraining, reduces mean visual prediction error by 42%, measured with DreamSim on the RECON navigation dataset. The correction also changes the ranking of NWM checkpoints in an exploratory analysis...

</details>

<details>
<summary>Share</summary>

```
Was the Model Given the Right Action? Auditing and Repairing Action Interfaces in Navigation World Models

World models are evaluated by predicting future observations from actions.

arXiv: https://arxiv.org/abs/2611.34739

#worldmodels #robotics
```

</details>

---

### [Motion Beyond Pixels: Learning Future Visual Representations for Object-Centric Dynamics](https://arxiv.org/abs/2611.34644)

**Authors:** Chengzhi Zhao, Juelin Li, Zhennan Wang, Sheng Wang, Zhuoman Liu et al. (10 authors)

**Published:** 2026-11-25 (updated 2026-11-26) | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.34644) | [PDF](https://arxiv.org/pdf/2611.34644) | [Project Page](https://motionrep.github.io/)

<details>
<summary>Abstract</summary>

Many embodied world models predict future states in latent spaces optimized for RGB reconstruction, which do not explicitly prioritize object-level semantics and geometry relevant to motion generation. We present MotionRep, a visual representation world model that jointly generates future DINO representations and 3D object flow, coupling semantic and geometric information with object-centric dynamics. To make high-dimensional DINO features amenable to generative modeling, we introduce DINO-VAE, which combines temporal and channel compression with latent regularization to produce compact latent...

</details>

<details>
<summary>Share</summary>

```
Motion Beyond Pixels: Learning Future Visual Representations for Object-Centric Dynamics

Many embodied world models predict future states in latent spaces optimized for RGB reconstruction, which do not explicitly prioritize object-level semantics and geometry relevant to motion generation.

arXiv: https://arxiv.org/abs/2611.34644
Project page: https://motionrep.github.io/

#worldmodels #robotics
```

</details>

---

### [Co-World Model for Human-Video-to-Robot Transfer via Co-Constructed Shared Latent Dynamics](https://arxiv.org/abs/2611.34302)

**Authors:** Xuetao Li, Xuan Jiang, Chen Liu, Zhongrui Rao, Yu Ling et al. (8 authors)

**Published:** 2026-11-25 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.34302) | [PDF](https://arxiv.org/pdf/2611.34302)

<details>
<summary>Abstract</summary>

Human videos are abundant and cheap to obtain, whereas robot trajectories remain scarce and costly, making zero-shot skill transfer from a single human demonstration an appealing route to scalable robot learning. Existing methods, however, either retarget human-specific geometry or match only static visual goals, and thus stumble over the cross-embodiment dynamics mismatch and the ungrounded action execution. We present the Co-World Model (CoWM), a predictive framework jointly optimized from paired yet unsynchronized human and robot streams. To bridge the cross-embodiment dynamics gap, CoWM di...

</details>

<details>
<summary>Share</summary>

```
Co-World Model for Human-Video-to-Robot Transfer via Co-Constructed Shared Latent Dynamics

Human videos are abundant and cheap to obtain, whereas robot trajectories remain scarce and costly, making zero-shot skill transfer from a single human demonstration an appealing route to scalable robot learning.

arXiv: https://arxiv.org/abs/2611.34302

#worldmodels #robotics
```

</details>

---

### [Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models](https://arxiv.org/abs/2611.34288)

**Authors:** Guangyu Liu, Hanzhang Wang, Huijia Zhang, Hanbei Zhan, Linjie Hu et al. (9 authors)

**Published:** 2026-11-25 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.34288) | [PDF](https://arxiv.org/pdf/2611.34288)

<details>
<summary>Abstract</summary>

Embodied world models aim to predict future interactions that are both visually realistic and physically consistent. Yet explicit 3D motion prediction alone does not guarantee that object structure and contact relationships are preserved. Beyond motion prediction, 3D representations provide an explicit state space for imposing structural and physical constraints. Building on this insight, we introduce RehearsalWorld, an editable robot world model driven by 3D Interaction Rehearsal (3DIR). Given an initial RGB-D observation and robot actions, Interaction-Consistent Rehearsal (ICR) uses a pretra...

</details>

<details>
<summary>Share</summary>

```
Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models

Embodied world models aim to predict future interactions that are both visually realistic and physically consistent.

arXiv: https://arxiv.org/abs/2611.34288

#worldmodels #robotics
```

</details>

---

### [Beyond the Happy Path: Generalizing Robot World Models from Simulated Failures](https://arxiv.org/abs/2611.33925)

**Authors:** Zhiyue Zhao, Mingyu Liu, Bolin Zhang, Liyang Li, Guangyu Huang et al. (10 authors)

**Published:** 2026-11-25 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.33925) | [PDF](https://arxiv.org/pdf/2611.33925)

<details>
<summary>Abstract</summary>

Robot world models are increasingly used to evaluate and plan policies, yet robot training data are dominated by successful demonstrations. Off the happy path, when a grasp is misaligned or mistimed and the object is pushed, tilted, or slips, their predictions break down. Across five pretrained action-conditioned models, object-motion error is at most 10.4% lower than that of a static baseline that copies the first frame, and two models are worse than this baseline. We present WorldReforge, which teaches world models what happens when manipulation goes wrong. We construct the Reforge dataset o...

</details>

<details>
<summary>Share</summary>

```
Beyond the Happy Path: Generalizing Robot World Models from Simulated Failures

Robot world models are increasingly used to evaluate and plan policies, yet robot training data are dominated by successful demonstrations.

arXiv: https://arxiv.org/abs/2611.33925

#worldmodels #robotics
```

</details>

---

### [ContextWorld: Benchmarking In-Context Dynamics Adaptation in Latent World Models](https://arxiv.org/abs/2612.01530)

**Authors:** Guo An, Yuhao Yan, Zijing Wu, Honghua Dong, Yurong Ling

**Published:** 2026-12-01 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.01530) | [PDF](https://arxiv.org/pdf/2612.01530)

<details>
<summary>Abstract</summary>

Latent world models learn environment dynamics to predict future states from visual observations and action sequences. These dynamics are not always fixed, and interaction history can help models adapt their predictions to different conditions. Yet low prediction error does not necessarily indicate that models have learned to adapt from interaction history. We introduce ContextWorld, a benchmark for evaluating in-context dynamics adaptation in action-conditioned latent world models without weight updates. ContextWorld uses paired counterfactual evaluations that vary interaction histories while...

</details>

<details>
<summary>Share</summary>

```
ContextWorld: Benchmarking In-Context Dynamics Adaptation in Latent World Models

Latent world models learn environment dynamics to predict future states from visual observations and action sequences.

arXiv: https://arxiv.org/abs/2612.01530

#worldmodels #robotics
```

</details>

---

### [Code World Models: Architectures, Capabilities, and Evaluation](https://arxiv.org/abs/2612.01249)

**Authors:** Yuqi Li, Zike Wu, Junming Liu, Huiran Duan, Jizhong Xiao et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.01249) | [PDF](https://arxiv.org/pdf/2612.01249)

<details>
<summary>Abstract</summary>

Code world models couple executable representations with generative video: programs determine selected world transitions, while learned generators depict their consequences. Their central design choice is which responsibilities to assign to code. This review organizes that choice into six roles: rules and discrete state, physical and kinematic simulation, scene and layout proxies, verification and gating, persistence and memory, and world authoring. We compare how existing systems implement these roles and distinguish them from interface design and operating horizon. Relative to learned-transi...

</details>

<details>
<summary>Share</summary>

```
Code World Models: Architectures, Capabilities, and Evaluation

Code world models couple executable representations with generative video: programs determine selected world transitions, while learned generators depict their consequences.

arXiv: https://arxiv.org/abs/2612.01249

#worldmodels #robotics
```

</details>

---

### [FaB-Fly: Foresight and Backtracking for Aerial Vision-and-Language Navigation](https://arxiv.org/abs/2612.01211)

**Authors:** Masanari Oi, Taiki Miyanishi, Nakamasa Inoue, Daisuke Oba, Naoaki Okazaki

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.01211) | [PDF](https://arxiv.org/pdf/2612.01211)

<details>
<summary>Abstract</summary>

In aerial vision-and-language navigation, an unmanned aerial vehicle (UAV) follows natural-language instructions specifying landmarks and movement relative to them. Recent memory-based hierarchical approaches retrieve candidate landmark locations from memory and use a planner to select successive targets. However, several locations may match the same landmark description, so the planner must assess whether flying to each candidate would satisfy the instruction. If the UAV moves on after arrival without checking whether its flight followed the instruction, an incorrect choice can lead to furthe...

</details>

<details>
<summary>Share</summary>

```
FaB-Fly: Foresight and Backtracking for Aerial Vision-and-Language Navigation

In aerial vision-and-language navigation, an unmanned aerial vehicle (UAV) follows natural-language instructions specifying landmarks and movement relative to them.

arXiv: https://arxiv.org/abs/2612.01211

#worldmodels #robotics
```

</details>

---

### [FastCWM: Streaming Code World Models That Learn from Their Own Renders](https://arxiv.org/abs/2612.01144)

**Authors:** Hao Wu, Fan Zhang, Yuqi Li, Yizhou Zhao, Yingli Tian et al. (9 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.01144) | [PDF](https://arxiv.org/pdf/2612.01144)

<details>
<summary>Abstract</summary>

Code world models combine executable scene programs with video diffusion for physically structured simulation, yet existing pipelines compile full scripts before offline rendering. Consequently, mid-stream user edits take minutes and force full prefix recomputation, while open-loop execution prevents the code policy from learning from rendered frames. We introduce FastCWM, a chunk-synchronized code world model that allows users to steer a simulation in seconds without re-rendering prefix history and learns from its own rendered feedback. At each $17$-frame causal chunk, a code agent emits comp...

</details>

<details>
<summary>Share</summary>

```
FastCWM: Streaming Code World Models That Learn from Their Own Renders

Code world models combine executable scene programs with video diffusion for physically structured simulation, yet existing pipelines compile full scripts before offline rendering.

arXiv: https://arxiv.org/abs/2612.01144

#worldmodels #robotics
```

</details>

---

### [Retail Merchandise Planning using Reinforcement Learning](https://arxiv.org/abs/2612.00913)

**Authors:** Ankur Verma, Namrata Gupta, Siddharth Shahi, Ankit Raj, Vasu Bhanderi et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.00913) | [PDF](https://arxiv.org/pdf/2612.00913)

<details>
<summary>Abstract</summary>

Retail planning often treats demand forecasting, inventory, and pricing in silos, even though decisions in one function affect outcomes in the others. We present an integrated planning framework that connects these functions in a single decision system. Each function keeps its own model but exposes a small set of sanctioned, probabilistic actions. Neural network demand models and Operations Research simulations form a probabilistic world model of how planning choices may affect business outcomes. A Reinforcement Learning agent uses this model to evaluate interconnected decisions over time, acc...

</details>

<details>
<summary>Share</summary>

```
Retail Merchandise Planning using Reinforcement Learning

Retail planning often treats demand forecasting, inventory, and pricing in silos, even though decisions in one function affect outcomes in the others.

arXiv: https://arxiv.org/abs/2612.00913

#worldmodels #robotics
```

</details>

---

### [Linearize the World: A Linear-Quadratic Control Framework for World Models](https://arxiv.org/abs/2612.00552)

**Authors:** Ziheng Cheng, Xin Guo, Fanghan Liu, Qinxin Yan

**Published:** 2026-11-30 | **Categories:** math.OC, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.00552) | [PDF](https://arxiv.org/pdf/2612.00552)

<details>
<summary>Abstract</summary>

World models enable image-goal control by predicting the effects of candidate actions. This paper introduces a Linear-Quadratic World Model (LQ-WM), which jointly learns a visual encoder and latent dynamics from RGB observations and executed actions. In LQ-WM, the latent dynamics is affine in the current physical action at each fixed history. In the training process, it combines multistep latent prediction, RGB reconstruction and prediction, and Gaussian regularization of the latent representations. At inference, it solves a model-based control problem to find successful executed actions. As t...

</details>

<details>
<summary>Share</summary>

```
Linearize the World: A Linear-Quadratic Control Framework for World Models

World models enable image-goal control by predicting the effects of candidate actions.

arXiv: https://arxiv.org/abs/2612.00552

#worldmodels #robotics
```

</details>

---

### [Large Language and Vision-Language Models as World Models: A Survey](https://arxiv.org/abs/2612.00190)

**Authors:** Azmine Toushik Wasi, Sadia Tasnim Meem, Riashat Islam, Md Rizwan Parvez

**Published:** 2026-11-30 | **Categories:** cs.LG, cs.CL, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.00190) | [PDF](https://arxiv.org/pdf/2612.00190)

<details>
<summary>Abstract</summary>

Recent advances have reframed Artificial Intelligence (AI) around world models, internal simulators that predict environmental dynamics and support general intelligence. This review surveys Large Language Models (LLMs) and Vision-Language Models (VLMs) not merely as text or vision processors, but as predictive systems capable of modeling state, causality, and dynamics. We organize the literature with a dual taxonomy: a theoretical taxonomy covering pixel-space generative simulators, latent-space predictive architectures, neuro-symbolic and code-coupled models, autoregressive foundation models,...

</details>

<details>
<summary>Share</summary>

```
Large Language and Vision-Language Models as World Models: A Survey

Recent advances have reframed Artificial Intelligence (AI) around world models, internal simulators that predict environmental dynamics and support general intelligence.

arXiv: https://arxiv.org/abs/2612.00190

#worldmodels #robotics
```

</details>

---

### [GOLeWM: Learning Object-Centric World Models with Joint Global and Slot Prediction](https://arxiv.org/abs/2611.41536)

**Authors:** Adriano Donninelli, Emanuele Panizon

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41536) | [PDF](https://arxiv.org/pdf/2611.41536)

<details>
<summary>Abstract</summary>

Joint-Embedding predictive architectures (JEPAs) provide an efficient framework for learning world models by predicting how latent representations change in response to actions. In many such models, the learned representation summarizes the scene, leaving individual entities and interactions implicit. Object-centric encoders make individual objects explicit, but often rely on image or feature reconstruction during training. In this work, we introduce GOLeWM (Global and Object-centric LeWorldModel), a framework that jointly learns object-centric representations and their action-conditioned dyna...

</details>

<details>
<summary>Share</summary>

```
GOLeWM: Learning Object-Centric World Models with Joint Global and Slot Prediction

Joint-Embedding predictive architectures (JEPAs) provide an efficient framework for learning world models by predicting how latent representations change in response to actions.

arXiv: https://arxiv.org/abs/2611.41536

#worldmodels #robotics
```

</details>

---

### [Supervise Relations, Not Answers: Relational State Identification for Spatial World Models](https://arxiv.org/abs/2611.41228)

**Authors:** Yihao Hu, Pan Wang, Yitong Lin, Xianglong Zeng, Deyuan Liu et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41228) | [PDF](https://arxiv.org/pdf/2611.41228)

<details>
<summary>Abstract</summary>

Spatial answers do not uniquely determine the world they describe: two visual histories can agree on when a sink and a plant appeared together but not on which way the observer turned. Trained on one answer at a time, a model can therefore merge histories that other questions must tell apart, which we call query-induced state aliasing. We instead cast spatial representation learning as relational state identification: a representation should keep every distinction that a family of grounded operations needs. WorldIDE, an 8B vision-language model fine-tuned on four complementary relation familie...

</details>

<details>
<summary>Share</summary>

```
Supervise Relations, Not Answers: Relational State Identification for Spatial World Models

Spatial answers do not uniquely determine the world they describe: two visual histories can agree on when a sink and a plant appeared together but not on which way the observer turned.

arXiv: https://arxiv.org/abs/2611.41228

#worldmodels #robotics
```

</details>

---

### [Contingency Planning with Latent World Models under Irreversible Outcomes](https://arxiv.org/abs/2611.38195)

**Authors:** Abdul Monaf Chowdhury, Syed Nazmus Sakib, Ahanaf Hasan Ariq, Chandak Chakma, Nafiul Haque et al. (7 authors)

**Published:** 2026-11-27 | **Categories:** cs.AI, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.38195) | [PDF](https://arxiv.org/pdf/2611.38195)

<details>
<summary>Abstract</summary>

Latent world models plan in a compact latent space by predicting the outcomes of actions. However, these planners typically judge a plan by one deterministic rollout and its latent distance to the goal. When the environment is stochastic and some outcomes are irreversible, this fails. The rollout averages the possible outcomes and hides the risk, the distance ignores whether the goal is still reachable, and a fixed action sequence cannot react to new observations. To address this, we introduce Contingent Latent Planning (CoLaP). CoLaP keeps the world model frozen and trains from offline data w...

</details>

<details>
<summary>Share</summary>

```
Contingency Planning with Latent World Models under Irreversible Outcomes

Latent world models plan in a compact latent space by predicting the outcomes of actions.

arXiv: https://arxiv.org/abs/2611.38195

#worldmodels #robotics
```

</details>

---

### [FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](https://arxiv.org/abs/2611.37049)

**Authors:** Ziyuan Zhao, Yuxuan Wu, Gus Xia

**Published:** 2026-11-27 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.37049) | [PDF](https://arxiv.org/pdf/2611.37049)

<details>
<summary>Abstract</summary>

Current video generation models can produce high-quality, game-style videos from text prompts. Game world models build on this by injecting action control into video backbones, turning generative models into interactive game simulators. While such works move toward playable world models, maintaining consistency with underlying game rules remains a key challenge, which is crucial for human gameplay. Recent works typically address this by explicitly modeling rule-based states. However, these methods depend on deterministic logic programmed by humans or LLM agents, or on full-parameter joint fine...

</details>

<details>
<summary>Share</summary>

```
FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation

Current video generation models can produce high-quality, game-style videos from text prompts.

arXiv: https://arxiv.org/abs/2611.37049

#worldmodels #robotics
```

</details>

---

### [World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003)

**Authors:** Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li

**Published:** 2026-11-27 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37003) | [PDF](https://arxiv.org/pdf/2611.37003) | [Project Page](https://xmw666.github.io/world-r0-pages/)

<details>
<summary>Abstract</summary>

World models support video generation, action generation, and 3D scene generation, but these tasks often rely on different visual representations. Existing methods adapt foundation representations separately for each task, hindering a unified, reusable interface and potentially discarding information. We propose World-R0, a general-purpose world representation that supports causal updates and serves as a unified interface across world-modeling tasks. We compare representation adaptation strategies and develop a simple yet effective post-training approach based on asymmetric distillation. A cau...

</details>

<details>
<summary>Share</summary>

```
World-R0: A Unified Representation for World Modeling

World models support video generation, action generation, and 3D scene generation, but these tasks often rely on different visual representations.

arXiv: https://arxiv.org/abs/2611.37003
Project page: https://xmw666.github.io/world-r0-pages/

#worldmodels #robotics
```

</details>

---

### [WorldOcc: A Real-Time Occupancy Simulator Towards Closed-Loop Evaluation with Diverse and Learnable Traffic Behaviors](https://arxiv.org/abs/2611.36881)

**Authors:** Cong Feng, Jiakai Wang, Haozheng Wang, Pu Feng, Xuesong Bai et al. (7 authors)

**Published:** 2026-11-27 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.36881) | [PDF](https://arxiv.org/pdf/2611.36881)

<details>
<summary>Abstract</summary>

Closed-loop simulation for autonomous driving has garnered widespread attention in recent years, yet, to our knowledge, no occupancy simulator is at once real-time, high-fidelity, long-horizon, and able to exercise diverse, learnable traffic. This shortfall stems largely from the prevailing practice of building occupancy simulators on a learned world model, which entangles scene evolution with the decision making of traffic participants (i.e., actors). We therefore rethink whether an occupancy simulator must rely on a learned world model, and propose WorldOcc, an occupancy simulator that is fa...

</details>

<details>
<summary>Share</summary>

```
WorldOcc: A Real-Time Occupancy Simulator Towards Closed-Loop Evaluation with Diverse and Learnable Traffic Behaviors

Closed-loop simulation for autonomous driving has garnered widespread attention in recent years, yet, to our knowledge, no occupancy simulator is at once real-time, high-fidelity, long-horizon, and able to exercise di...

arXiv: https://arxiv.org/abs/2611.36881

#worldmodels #robotics
```

</details>

---

### [Planning with Expected Free Energy in Learned World Models](https://arxiv.org/abs/2611.36588)

**Authors:** Wouter W. L. Nuijten, Bert de Vries

**Published:** 2026-11-26 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.36588) | [PDF](https://arxiv.org/pdf/2611.36588)

<details>
<summary>Abstract</summary>

An agent that learns a model of its environment from scratch has to choose which data to collect. When the reward is sparse, the reward is no help with that choice until the agent has found the goal. Active inference adds a reason to explore: the expected free energy (EFE) of a plan combines a preference over observations with the information that the plan is expected to give about the agent's model, in one functional. So far, EFE-based planners have explored only in models whose structure the agent is given, and most active inference agents with learned neural models train policy networks or...

</details>

<details>
<summary>Share</summary>

```
Planning with Expected Free Energy in Learned World Models

An agent that learns a model of its environment from scratch has to choose which data to collect.

arXiv: https://arxiv.org/abs/2611.36588

#worldmodels #robotics
```

</details>

---

### [ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent](https://arxiv.org/abs/2611.36517)

**Authors:** Jiahao Lu, Shicheng Fang, Jiajun Chen, Chuanyuan Tan, Chunbiao Feng et al. (9 authors)

**Published:** 2026-11-26 (updated 2026-11-30) | **Categories:** cs.AI, cs.CL | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.36517) | [PDF](https://arxiv.org/pdf/2611.36517)

<details>
<summary>Abstract</summary>

Frontier AAA games provide a challenging testbed for artificial general intelligence (AGI), requiring agents to master diverse skills, interact with dynamic environments in real time, and pursue complex objectives over extended temporal horizons. While recent game agents have demonstrated promising capabilities in small-scale games and isolated segments of AAA titles, sustained gameplay remains challenging due to highly state-dependent action semantics and the tension between real-time responsiveness and long-horizon reasoning. To address these challenges, we introduce ZETA (Zeroth Embodied Ta...

</details>

<details>
<summary>Share</summary>

```
ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent

Frontier AAA games provide a challenging testbed for artificial general intelligence (AGI), requiring agents to master diverse skills, interact with dynamic environments in real time, and pursue complex objectives ove...

arXiv: https://arxiv.org/abs/2611.36517

#worldmodels #robotics
```

</details>

---

### [Fewer Steps, Better Plans: Sampling Variance in Flow-Matching Navigation World Models](https://arxiv.org/abs/2611.36153)

**Authors:** Po-Heng Chen, Maks Ovsjanikov, Leonidas Guibas, Chi-Que Pan, Ming-Hsuan Yang

**Published:** 2026-11-26 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.36153) | [PDF](https://arxiv.org/pdf/2611.36153)

<details>
<summary>Abstract</summary>

Navigation world models use one backbone and one dense multi-step sampler both to generate future frames and to rank candidate plans. We ask whether planning needs the capacity and integration accuracy that generation does. To answer this within one training run, we train MatNWM, whose feed-forward layers nest four granularities, alongside an identically trained monolithic baseline. Using MatNWM as a controlled probe, we find that the two tasks have asymmetric demands. Visual realism requires full granularity and many neural function evaluations (NFEs). In contrast, planning ranks candidates b...

</details>

<details>
<summary>Share</summary>

```
Fewer Steps, Better Plans: Sampling Variance in Flow-Matching Navigation World Models

Navigation world models use one backbone and one dense multi-step sampler both to generate future frames and to rank candidate plans.

arXiv: https://arxiv.org/abs/2611.36153

#worldmodels #robotics
```

</details>

---

### [From Watching to Playing: Auto-Playing Video Games with a Self-Constructed Code World Model](https://arxiv.org/abs/2611.35702)

**Authors:** Yao Tong, Jiaxin Qi, Yan Cui, Yuhua Zheng, Jianqiang Huang

**Published:** 2026-11-26 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.35702) | [PDF](https://arxiv.org/pdf/2611.35702)

<details>
<summary>Abstract</summary>

Vision-language model (VLM) agents can play video games by selecting actions from successive screenshots, but calling a VLM at each decision step incurs prohibitive time and token costs. Compiling a VLM's game knowledge into reusable code would amortize these costs, yet raw visual gameplay entangles autonomous physics with player actions, obscuring the transition dynamics a compiled model needs. To address both challenges, we present PlaySmith, an agent harness that constructs three modules from visual gameplay. First, a visual Observer detects game objects and tracks them across frames with p...

</details>

<details>
<summary>Share</summary>

```
From Watching to Playing: Auto-Playing Video Games with a Self-Constructed Code World Model

Vision-language model (VLM) agents can play video games by selecting actions from successive screenshots, but calling a VLM at each decision step incurs prohibitive time and token costs.

arXiv: https://arxiv.org/abs/2611.35702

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

### [Not all world models can doubt: how training objective and architecture shape epistemic uncertainty in JEPA and RSSM world models](https://arxiv.org/abs/2611.34830)

**Authors:** Simon Baur, Wojciech Samek, Jackie Ma

**Published:** 2026-11-25 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.34830) | [PDF](https://arxiv.org/pdf/2611.34830)

<details>
<summary>Abstract</summary>

World models predict how an environment responds to actions, so that candidate actions can be evaluated before execution. Executed actions, or decisions, taken in this manner are only as reliable as the model's predictive capabilities, and predictions in turn are only reliable within the model's experience. Epistemic uncertainty (EU) is the signal that marks where that experience ends. In this work we offer an extensive empirical study on how training objectives and architectures shape epistemic uncertainty of world models. More precisely, we present a controlled comparison of post-hoc EU (las...

</details>

<details>
<summary>Share</summary>

```
Not all world models can doubt: how training objective and architecture shape epistemic uncertainty in JEPA and RSSM world models

World models predict how an environment responds to actions, so that candidate actions can be evaluated before execution.

arXiv: https://arxiv.org/abs/2611.34830

#worldmodels #robotics
```

</details>

---

### [WhatIf: Counterfactual World Models over Action-Grounded Causal Graphs for Robotic Manipulation](https://arxiv.org/abs/2611.33745)

**Authors:** Xu Yang, Kailai Sun, Qianchuan Zhao

**Published:** 2026-11-25 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.33745) | [PDF](https://arxiv.org/pdf/2611.33745)

<details>
<summary>Abstract</summary>

World models predict what happens under an action, but choosing between actions requires comparing their outcomes in the same physical situation. Factual transitions alone determine action-wise marginal futures and average effects, but not individual effects or the probability that switching actions causes harm. We introduce WhatIf, a counterfactual world model for manipulation that couples candidate futures through shared latent physics and transition noise inferred from factual history. Each candidate action induces a sparse object-factor causal graph describing the physical pathways it acti...

</details>

<details>
<summary>Share</summary>

```
WhatIf: Counterfactual World Models over Action-Grounded Causal Graphs for Robotic Manipulation

World models predict what happens under an action, but choosing between actions requires comparing their outcomes in the same physical situation.

arXiv: https://arxiv.org/abs/2611.33745

#worldmodels #robotics
```

</details>

---

### [GameWeaver: Joint Video-Camera Diffusion for Automated Game World-Model Data Production](https://arxiv.org/abs/2611.33734)

**Authors:** Lifan Jiang, Yifan Huang, Jixuan Zhang, Peifeng Wang, Yuying Ma et al. (8 authors)

**Published:** 2026-11-25 (updated 2026-11-30) | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.33734) | [PDF](https://arxiv.org/pdf/2611.33734)

<details>
<summary>Abstract</summary>

Recent advances in world models for game interaction and control have increased the demand for large-scale gameplay videos paired with camera trajectories. However, capturing synchronized camera trajectories often requires game-specific pipelines, limiting scalability. We therefore propose GameWeaver, a unified diffusion framework that automatically produces paired video--camera data through three complementary tasks: camera pose estimation from observed video, video generation along a prescribed camera trajectory, and joint video--camera generation from a reference image and text. First, each...

</details>

<details>
<summary>Share</summary>

```
GameWeaver: Joint Video-Camera Diffusion for Automated Game World-Model Data Production

Recent advances in world models for game interaction and control have increased the demand for large-scale gameplay videos paired with camera trajectories.

arXiv: https://arxiv.org/abs/2611.33734

#worldmodels #robotics
```

</details>

---

### [UnloadBench: A Closed-Loop, Ground-Truth-Free Benchmark for Robotic Truck Unloading and Depalletizing](https://arxiv.org/abs/2612.02100)

**Authors:** Haohua Que, Yishan Wang, Haojia Gao, Mingkai Liu, Qian Zhang et al. (10 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.02100) | [PDF](https://arxiv.org/pdf/2612.02100)

<details>
<summary>Abstract</summary>

Robotic truck unloading and depalletizing lack a common benchmark: perception is scored on photo datasets, and manufacturers report pick rates on private sites. We introduce UnloadBench, to our knowledge the first benchmark in which complete systems for these tasks, from perception to motion, unload mixed loads in closed loop. A system drives a replaceable robot through frozen physics scenes using sensor streams, proprioception and the shipment manifest, without ground truth. Only simulator-verified outcomes enter the score. A benchmark-side ledger counts delivered, disturbed and damaged items...

</details>

<details>
<summary>Share</summary>

```
UnloadBench: A Closed-Loop, Ground-Truth-Free Benchmark for Robotic Truck Unloading and Depalletizing

Robotic truck unloading and depalletizing lack a common benchmark: perception is scored on photo datasets, and manufacturers report pick rates on private sites.

arXiv: https://arxiv.org/abs/2612.02100

#worldmodels #robotics
```

</details>

---

### [AdjointMimic: Hybrid Physics-Neural Adjoints for Generalizable Musculoskeletal Motion Imitation](https://arxiv.org/abs/2612.00517)

**Authors:** Pingchuan Ma, Yifan Li, Zhi Tu, Mayank Darbari, Zhen Tan et al. (6 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.00517) | [PDF](https://arxiv.org/pdf/2612.00517)

<details>
<summary>Abstract</summary>

Musculoskeletal humanoids have many muscles actuating far fewer joints, resulting in a high-dimensional, underdetermined control problem that makes efficient and generalizable policy learning challenging. Learned world models enable efficient first-order optimization through differentiable dynamics predictions. However, forward-prediction training does not directly constrain their derivatives, and inaccurate gradients can limit generalization to unseen motions. Alternatively, differentiable simulators provide high-fidelity physics-based gradients and improve generalization, but their backward...

</details>

<details>
<summary>Share</summary>

```
AdjointMimic: Hybrid Physics-Neural Adjoints for Generalizable Musculoskeletal Motion Imitation

Musculoskeletal humanoids have many muscles actuating far fewer joints, resulting in a high-dimensional, underdetermined control problem that makes efficient and generalizable policy learning challenging.

arXiv: https://arxiv.org/abs/2612.00517

#worldmodels #robotics
```

</details>

---

### [HoloMotion-2 Technical Report](https://arxiv.org/abs/2611.41643)

**Authors:** Liu Liu, Xihan Ma, Lulu Cao, Xuyuan Miao, Bo Zhang et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41643) | [PDF](https://arxiv.org/pdf/2611.41643)

<details>
<summary>Abstract</summary>

Achieving general purpose humanoid control requires moving beyond rigid, single format tracking interfaces to serve diverse upstream systems, from teleoperators and motion planners to high level embodied agents. This calls for a universal wholebody controller capable of executing any command spanning spatially and temporally sparse pose targets, task level goals, and ultimately multimodal instructions such as natural language. However, mapping such under-specified commands to physically viable whole body motion is severely under constrained and multimodal. Toward this vision, we present HoloMo...

</details>

<details>
<summary>Share</summary>

```
HoloMotion-2 Technical Report

Achieving general purpose humanoid control requires moving beyond rigid, single format tracking interfaces to serve diverse upstream systems, from teleoperators and motion planners to high level embodied agents.

arXiv: https://arxiv.org/abs/2611.41643

#worldmodels #robotics
```

</details>

---

### [Ninety-Six Percent Correct: What an Evaluator's Agreement with Reality Guarantees About Decision Regret](https://arxiv.org/abs/2611.41627)

**Authors:** Michele Viola

**Published:** 2026-11-30 | **Categories:** cs.LG, cs.RO, stat.ML | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41627) | [PDF](https://arxiv.org/pdf/2611.41627)

<details>
<summary>Abstract</summary>

Simulators, world models, translation metrics and language-model judges stand in for expensive real outcomes. Their agreement with those outcomes is usually reported as one correlation, and read as license to choose: SIMPLER's repository offers its simulator, validated by a correlation and a mean maximum rank violation (MMRV), as a source of metrics for checkpoint selection. We ask what that number guarantees about the decisions made with the evaluator: which policy to use on each task (routing), and which policy to deploy (deployment). A statistic's guarantee is the largest regret, the real s...

</details>

<details>
<summary>Share</summary>

```
Ninety-Six Percent Correct: What an Evaluator's Agreement with Reality Guarantees About Decision Regret

Simulators, world models, translation metrics and language-model judges stand in for expensive real outcomes.

arXiv: https://arxiv.org/abs/2611.41627

#worldmodels #robotics
```

</details>

---

### [FlowOpt Policy: Learning to Optimize Actions with Flows](https://arxiv.org/abs/2611.40804)

**Authors:** Augustinos D. Saravanos, Oswin So, Chuchu Fan

**Published:** 2026-11-30 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.40804) | [PDF](https://arxiv.org/pdf/2611.40804)

<details>
<summary>Abstract</summary>

Model-based planning requires repeatedly solving complex non-convex optimization problems over action sequences. Sampling-based optimizers are most commonly used, yet their handcrafted updates cannot exploit structure shared across planning instances. From a complementary perspective, expressive generative policies produce action sequences directly without optimizing them over the planning horizon using a predictive model. We bridge these two paradigms by introducing FlowOpt Policy, which casts the optimization of action sequences as a learned transport problem. Rather than reweighting candida...

</details>

<details>
<summary>Share</summary>

```
FlowOpt Policy: Learning to Optimize Actions with Flows

Model-based planning requires repeatedly solving complex non-convex optimization problems over action sequences.

arXiv: https://arxiv.org/abs/2611.40804

#worldmodels #robotics
```

</details>

---

### [Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking](https://arxiv.org/abs/2611.40248)

**Authors:** Jinkun Cao, Shibo Zhao, Adam Setapen, Guanya Shi, Karen Liu et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI, cs.GR | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.40248) | [PDF](https://arxiv.org/pdf/2611.40248)

<details>
<summary>Abstract</summary>

Whole-body motion trackers turn human motion into commands for humanoid robots, and have become a core tool for teleoperation and data collection. In this work, we present Holosoma-Tracker, an open, reproducible, and deployable whole-body tracker for the Unitree G1. Holosoma-Tracker is open, as it is trained exclusively on public motion data, about 850 hours from five datasets, and the tracker is released with its code, checkpoints, and evaluation protocol. It is reproducible, as a single fixed protocol evaluates our trackers and nine released baselines under the same conditions. It is deploya...

</details>

<details>
<summary>Share</summary>

```
Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking

Whole-body motion trackers turn human motion into commands for humanoid robots, and have become a core tool for teleoperation and data collection.

arXiv: https://arxiv.org/abs/2611.40248

#worldmodels #robotics
```

</details>

---

### [Persistence Floors: What Copying the Last Frame Already Scores in World-Model Evaluation](https://arxiv.org/abs/2611.39709)

**Authors:** Michael Surazhsky, Yuval Elovici, Ronen Brafman

**Published:** 2026-11-29 | **Categories:** cs.LG, cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.39709) | [PDF](https://arxiv.org/pdf/2611.39709)

<details>
<summary>Abstract</summary>

World models are routinely evaluated by how closely their predictions match the future: latent error, variance explained, LPIPS and SSIM of decoded frames. Every such number has a trivial reference that is rarely reported, which is the score obtained by copying the most recent observation forward. We measure this persistence floor on four released world models: DINO-WM, an independent retrain of it, JEPA-WM and LeWM. Each is scored with its own code, on its own validation split, with prediction and floor computed in one pass. The floor is high, and copying alone clears an absolute 0.5 threshol...

</details>

<details>
<summary>Share</summary>

```
Persistence Floors: What Copying the Last Frame Already Scores in World-Model Evaluation

World models are routinely evaluated by how closely their predictions match the future: latent error, variance explained, LPIPS and SSIM of decoded frames.

arXiv: https://arxiv.org/abs/2611.39709

#worldmodels #robotics
```

</details>

---

### [From Robot Execution Traces to Monitoring Graphs: Combining VLMs and LLMs for Interpretable Skill Monitoring](https://arxiv.org/abs/2611.39018)

**Authors:** Alex Mitrevski, Karinne Ramirez-Amaro, Emmanuel Dean

**Published:** 2026-11-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39018) | [PDF](https://arxiv.org/pdf/2611.39018)

<details>
<summary>Abstract</summary>

Semantic representations of robot behaviour, such as those using logical representations, are commonly used for task description, planning, and execution monitoring; however, the process of executing individual skills, now usually done with learning-based skill representations, is typically opaque. This is a challenge when failures occur during execution, as it can be difficult to understand what the robot was actually trying to achieve. In this paper, we present a skill execution monitoring system whose objective is the extraction of interpretable, robot-agnostic execution monitors in the for...

</details>

<details>
<summary>Share</summary>

```
From Robot Execution Traces to Monitoring Graphs: Combining VLMs and LLMs for Interpretable Skill Monitoring

Semantic representations of robot behaviour, such as those using logical representations, are commonly used for task description, planning, and execution monitoring; however, the process of executing individual skills...

arXiv: https://arxiv.org/abs/2611.39018

#worldmodels #robotics
```

</details>

---

### [Nothing to Disagree About: Ensemble Disagreement as an Uncertainty Estimate in Frozen-Feature World Models](https://arxiv.org/abs/2611.38748)

**Authors:** Faraz Khan, Harun Šiljak

**Published:** 2026-11-28 | **Categories:** cs.RO, cs.AI, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38748) | [PDF](https://arxiv.org/pdf/2611.38748)

<details>
<summary>Abstract</summary>

A robot acting through a learned world model must decide when to stop trusting it, and that decision matters most in the case it was never shown. World models built on frozen self-supervised encoders, a common substrate for robot planning, predict point estimates, so the only uncertainty signal their architecture leaves available is the disagreement of an ensemble of latent dynamics predictors. They never decode back to pixels, so the estimate and the error it should anticipate both live in a learned space, and whether one tracks the other in the physical world has not, to our knowledge, been...

</details>

<details>
<summary>Share</summary>

```
Nothing to Disagree About: Ensemble Disagreement as an Uncertainty Estimate in Frozen-Feature World Models

A robot acting through a learned world model must decide when to stop trusting it, and that decision matters most in the case it was never shown.

arXiv: https://arxiv.org/abs/2611.38748

#worldmodels #robotics
```

</details>

---

### [DexWM-Bench: Evaluating Fine-Grained Control and Interaction Fidelity for Dexterous World Models](https://arxiv.org/abs/2611.38699)

**Authors:** Xinyi Chen, Bin Wang, Zhongxi Chen, Haotian Liang, Kailin Li et al. (7 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38699) | [PDF](https://arxiv.org/pdf/2611.38699)

<details>
<summary>Abstract</summary>

World models for dexterous manipulation promise to support planning and policy learning by predicting the consequences of robot actions. Their utility depends on faithfully capturing fine-grained finger motions and hand-object interactions, where small control differences can change manipulation outcomes. However, existing evaluation methods provide limited systematic coverage of these dynamics. To address this gap, we introduce DexWM-Bench, a dedicated benchmark that evaluates dexterous world models along three complementary dimensions, namely fine-grained control accuracy, interaction fideli...

</details>

<details>
<summary>Share</summary>

```
DexWM-Bench: Evaluating Fine-Grained Control and Interaction Fidelity for Dexterous World Models

World models for dexterous manipulation promise to support planning and policy learning by predicting the consequences of robot actions.

arXiv: https://arxiv.org/abs/2611.38699

#worldmodels #robotics
```

</details>

---

### [PAWN: Progress-Aware World Action Models for UAV Vision-and-Language Navigation](https://arxiv.org/abs/2611.38696)

**Authors:** Hengxing Cai, Jinhan Dong, Changhao Nai, Yijie Rao, Jue Hou et al. (8 authors)

**Published:** 2026-11-28 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.38696) | [PDF](https://arxiv.org/pdf/2611.38696)

<details>
<summary>Abstract</summary>

Unmanned Aerial Vehicle (UAV) Vision-and-Language Navigation (VLN) requires agents to autonomously complete navigation tasks in environments following natural language instructions. Existing methods generate action sequences directly from current observations and instructions, lacking modeling of action execution consequences --- before execution, the model can neither anticipate changes in visual state nor evaluate the impact of different candidate sequences on navigation progress, thereby limiting further improvements in navigation performance. To address this, we propose PAWN, a Progress-Aw...

</details>

<details>
<summary>Share</summary>

```
PAWN: Progress-Aware World Action Models for UAV Vision-and-Language Navigation

Unmanned Aerial Vehicle (UAV) Vision-and-Language Navigation (VLN) requires agents to autonomously complete navigation tasks in environments following natural language instructions.

arXiv: https://arxiv.org/abs/2611.38696

#worldmodels #robotics
```

</details>

---

### [Temporally Abstract Bisimulation in Learned World Models](https://arxiv.org/abs/2611.38427)

**Authors:** William Huang, Benjamin Freed, Howie Choset

**Published:** 2026-11-28 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38427) | [PDF](https://arxiv.org/pdf/2611.38427)

<details>
<summary>Abstract</summary>

Agents capable of building temporally abstract representations of their environment through skills have been shown to perform better when planning over extended time horizons. Similarly, agents that filter high-dimensional observations into control-relevant state abstractions can plan more efficiently by discarding distracting information. Existing methods have largely explored both forms of abstraction in isolation. We discover that there exists a synergistic relationship between the two: when an agent plans over skills, a more aggressive state abstraction is possible because the skills can a...

</details>

<details>
<summary>Share</summary>

```
Temporally Abstract Bisimulation in Learned World Models

Agents capable of building temporally abstract representations of their environment through skills have been shown to perform better when planning over extended time horizons.

arXiv: https://arxiv.org/abs/2611.38427

#worldmodels #robotics
```

</details>

---

### [LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening](https://arxiv.org/abs/2611.37632)

**Authors:** Halid A. Kadi, John Oyekan, Kasim Terzic

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.37632) | [PDF](https://arxiv.org/pdf/2611.37632)

<details>
<summary>Abstract</summary>

Manipulating cloth is a grand challenge in robotics: its many degrees of freedom yield an enormous state-action space that makes learning-based control extremely difficult to train. We present a goal-conditioned recurrent state-space model (GC-RSSM) that learns the latent dynamics of pick-and-place garment manipulation. Unlike the velocity- and position-controlled settings in which latent world models are usually studied, high-level pick-and-place is quasi-static: consecutive observations are not temporally continuous, and each transition is a single large deformation. We first show that a lat...

</details>

<details>
<summary>Share</summary>

```
LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening

Manipulating cloth is a grand challenge in robotics: its many degrees of freedom yield an enormous state-action space that makes learning-based control extremely difficult to train.

arXiv: https://arxiv.org/abs/2611.37632

#worldmodels #robotics
```

</details>

---

### [Can Visual World Models See Force?](https://arxiv.org/abs/2611.34422)

**Authors:** Felix Tristram, Benjamin D. Killeen, Nassir Navab

**Published:** 2026-11-25 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2611.34422) | [PDF](https://arxiv.org/pdf/2611.34422)

<details>
<summary>Abstract</summary>

World models and vision-language-action policy models are increasingly proposed as foundations for robot manipulation. They predict how scenes evolve and which actions to take, yet successful manipulation depends not solely on following observable trajectories but also on the hidden variable of interaction force. Neurophysiology has shown that humans possess a visual prior for this hidden variable, motivating us to ask the question: Do the representations of visual foundation models also capture the forces involved in an interaction? We define force awareness as the ability of representations...

</details>

<details>
<summary>Share</summary>

```
Can Visual World Models See Force?

World models and vision-language-action policy models are increasingly proposed as foundations for robot manipulation.

arXiv: https://arxiv.org/abs/2611.34422

#worldmodels #robotics
```

</details>

---

### [GeoSCope: Grounded, Stable and Controllable Driving World Models](https://arxiv.org/abs/2611.41463)

**Authors:** Marius Kästingschäfer, Sudhanshu Mittal, Sebastian Bernhard, Thomas Brox

**Published:** 2026-11-25 | **Categories:** cs.CV, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.41463) | [PDF](https://arxiv.org/pdf/2611.41463)

<details>
<summary>Abstract</summary>

Generative driving world models produce realistic video but lack grounding in a real location. Conditioned on their own predictions, they modify road layout and surrounding structures, causing long-horizon rollouts to diverge from the recorded scene. A policy evaluated in such rollouts is effectively tested on a different scene than the one recorded. We propose GeoSCope, a method that grounds driving world models in the geometry of a real route using only a single monocular recording. A dynamics-aware SLAM pipeline reconstructs a static 3D map of the route, which is rendered at the camera pose...

</details>

<details>
<summary>Share</summary>

```
GeoSCope: Grounded, Stable and Controllable Driving World Models

Generative driving world models produce realistic video but lack grounding in a real location.

arXiv: https://arxiv.org/abs/2611.41463

#worldmodels #robotics
```

</details>

---

### [CARE-WM: Same-Horizon Self-Conditioning with Constraint-Adaptive Regularization for Latent World Models](https://arxiv.org/abs/2611.34054)

**Authors:** Yuchen Lin, Kai Zhao

**Published:** 2026-11-25 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.34054) | [PDF](https://arxiv.org/pdf/2611.34054)

<details>
<summary>Abstract</summary>

Planning with latent world models requires both accurate multi-step predictions and latent distances that reflect physical proximity to the goal. However, models are typically trained on ground-truth observations but must rely on their own imaginations during planning, while closer latent distances do not necessarily correspond to better task outcomes. Existing methods resort to auxiliary training objectives or additional task-cost readouts, which respectively incur extra training overhead or leave the latent geometry itself misaligned with task cost. We introduce CARE-WM, a drop-in training m...

</details>

<details>
<summary>Share</summary>

```
CARE-WM: Same-Horizon Self-Conditioning with Constraint-Adaptive Regularization for Latent World Models

Planning with latent world models requires both accurate multi-step predictions and latent distances that reflect physical proximity to the goal.

arXiv: https://arxiv.org/abs/2611.34054

#worldmodels #robotics
```

</details>

---

### [Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution](https://arxiv.org/abs/2611.40667)

**Authors:** Huanlin Gao, Yantao Li, Shuting Liu, Xueqiang Guo, Xinpei Su et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.40667) | [PDF](https://arxiv.org/pdf/2611.40667)

<details>
<summary>Abstract</summary>

Diffusion and flow-matching models generate images, video, audio, 3D content, world models, and text, but iterative inference is costly. Fewer model evaluations or sparser attention often yield smaller end-to-end gains than their computational savings suggest, and methods that work well in one task may transfer poorly to another. This survey reviews over 300 methods and organizes acceleration for continuous models into five categories: sampling and trajectory optimization, efficient attention and sparsity, caching and computation reuse, model compression and low-precision computation, and syst...

</details>

<details>
<summary>Share</summary>

```
Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution

Diffusion and flow-matching models generate images, video, audio, 3D content, world models, and text, but iterative inference is costly.

arXiv: https://arxiv.org/abs/2611.40667

#worldmodels #robotics
```

</details>

---

### [ActTrail: Action-Faithful Video World Modeling with Predicted Point Trajectories](https://arxiv.org/abs/2611.40621)

**Authors:** Ao Tian, Yibo Qiu, Shu'ang Sun, Mingzhai Sun

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.40621) | [PDF](https://arxiv.org/pdf/2611.40621)

<details>
<summary>Abstract</summary>

Video world models enable robots to anticipate action consequences, yet visually realistic predictions can still depict motion that differs from actual execution. We introduce ActTrail, which predicts cumulative 2D displacements for a dense set of initial-frame points from an initial RGB image and an action sequence. This translates low-dimensional robot controls into explicit multi-step motion guidance for video generation. Point tracks and adjacent-frame optical flow extracted from training videos provide complementary supervision for cumulative displacement and stepwise motion, respectively...

</details>

<details>
<summary>Share</summary>

```
ActTrail: Action-Faithful Video World Modeling with Predicted Point Trajectories

Video world models enable robots to anticipate action consequences, yet visually realistic predictions can still depict motion that differs from actual execution.

arXiv: https://arxiv.org/abs/2611.40621

#worldmodels #robotics
```

</details>

---

### [Acting on Recorded Events: Agentic Viewpoint Authoring via Dynamic Target Grounding and Correction](https://arxiv.org/abs/2611.40544)

**Authors:** Longjun Luo, Weilong Yan, Hongbin Xu, Gang Xu, Liangqiong Qu et al. (7 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.40544) | [PDF](https://arxiv.org/pdf/2611.40544)

<details>
<summary>Abstract</summary>

4D world models can synthesize new views of the same event along a specified camera trajectory. Choosing that trajectory from a filming instruction requires understanding what the viewer should see and when it matters. We study intent-driven viewpoint authoring, in which users take a monocular recording and a filming instruction as input and produce a camera trajectory with a new video of the same event. In our pipeline, an agent grounds each stage of the instruction in dynamic targets tracked through the recording. At each key moment, it specifies what the camera should follow and where it sh...

</details>

<details>
<summary>Share</summary>

```
Acting on Recorded Events: Agentic Viewpoint Authoring via Dynamic Target Grounding and Correction

4D world models can synthesize new views of the same event along a specified camera trajectory.

arXiv: https://arxiv.org/abs/2611.40544

#worldmodels #robotics
```

</details>

---

### [Learning Control-Oriented World Models for Fluid-Solid Interaction](https://arxiv.org/abs/2611.39513)

**Authors:** Kangrui Zhang, Runze Zhang, Ruihong Cen, Yuchen He, Bo Ren

**Published:** 2026-11-29 | **Categories:** cs.LG, cs.GR | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.39513) | [PDF](https://arxiv.org/pdf/2611.39513)

<details>
<summary>Abstract</summary>

Learning control policies for coupled fluid-solid systems is important for a wide range of applications, but remains computationally expensive. Model-free reinforcement learning requires extensive simulator interactions, while differentiable simulation requires solver-specific derivatives, introducing implementation challenges and computational overhead. We introduce FSI-WM, an online model-based reinforcement learning framework that jointly learns a compact differentiable world model and a control policy from black-box simulator interactions. Rather than learning detailed fluid-solid dynamics...

</details>

<details>
<summary>Share</summary>

```
Learning Control-Oriented World Models for Fluid-Solid Interaction

Learning control policies for coupled fluid-solid systems is important for a wide range of applications, but remains computationally expensive.

arXiv: https://arxiv.org/abs/2611.39513

#worldmodels #robotics
```

</details>

---

### [GenLPO: Generation-Informed Local Preference Optimization for Driving World Models](https://arxiv.org/abs/2611.38965)

**Authors:** Xunheng Kuang, Zongshun Tian, Mengfan Yuan, Congqi Cao, Yating Yu et al. (7 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38965) | [PDF](https://arxiv.org/pdf/2611.38965)

<details>
<summary>Abstract</summary>

Driving world models enable controllable synthesis of evolving traffic scenes for autonomous driving. While preference optimization offers a promising way to refine these models, video-level comparisons do not explicitly distinguish regions needing refinement, and random local selection ignores discrepancies in generated content. In generated driving scenes, object mismatches involving dynamic traffic participants and cross-frame geometric inconsistencies in static surroundings provide complementary cues for targeted region selection. Therefore, we propose GenLPO, a localized preference optimi...

</details>

<details>
<summary>Share</summary>

```
GenLPO: Generation-Informed Local Preference Optimization for Driving World Models

Driving world models enable controllable synthesis of evolving traffic scenes for autonomous driving.

arXiv: https://arxiv.org/abs/2611.38965

#worldmodels #robotics
```

</details>

---

### [LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture](https://arxiv.org/abs/2611.38945)

**Authors:** Jiasong Feng, Chen Liu, Zhanjie Zhang, Yimeng Li, Mofan Zhou et al. (7 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.38945) | [PDF](https://arxiv.org/pdf/2611.38945)

<details>
<summary>Abstract</summary>

Joint video-LiDAR generation is essential for multimodal driving world models to simulate dynamic scenes with consistent visual and geometric observations. However, existing approaches either compromise modality-specific modeling through shared generative backbones or limit cross-modal interaction by relying on intermediate scene representations. We propose LandV, an asymmetric dual-stream multimodal world model for autonomous driving that preserves modality-specific LiDAR and Video generation while enabling effective cross-modal interaction through explicit constraints on geometric correspond...

</details>

<details>
<summary>Share</summary>

```
LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture

Joint video-LiDAR generation is essential for multimodal driving world models to simulate dynamic scenes with consistent visual and geometric observations.

arXiv: https://arxiv.org/abs/2611.38945

#worldmodels #robotics
```

</details>

---

### [Scaling to Adapt: Amortized In-Context Dynamics Adaptation in Visual World Models](https://arxiv.org/abs/2611.38657)

**Authors:** Yuhao Yan, Honghua Dong, Guo An, Zijing Wu, Qi Tian

**Published:** 2026-11-28 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38657) | [PDF](https://arxiv.org/pdf/2611.38657)

<details>
<summary>Abstract</summary>

Changes in dynamics can alter the consequences of an action without being evident from the current observation. Visual world models therefore need to adapt when deployment dynamics differ from those seen during training. We study this adaptation from an amortized perspective: predictive pretraining learns to use a set of world transitions as context to infer dynamics, and deployment reuses this capability with frozen weights. In two controlled environments, we select model sizes and training-data amounts by training loss at fixed compute budgets, then evaluate context benefits on unseen combin...

</details>

<details>
<summary>Share</summary>

```
Scaling to Adapt: Amortized In-Context Dynamics Adaptation in Visual World Models

Changes in dynamics can alter the consequences of an action without being evident from the current observation.

arXiv: https://arxiv.org/abs/2611.38657

#worldmodels #robotics
```

</details>

---

### [Multitask Adaptation of World Model with Capabilities Retention](https://arxiv.org/abs/2611.38492)

**Authors:** Zeyu Shen, Zheyuan Zhang, Yifan Yin, Jennie Si

**Published:** 2026-11-28 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38492) | [PDF](https://arxiv.org/pdf/2611.38492)

<details>
<summary>Abstract</summary>

Recent advances in world modeling have enabled generalist agents to learn diverse tasks across embodiments within a single model, suggesting a path toward foundation models for continuous control. However, joint training on all desired tasks is not always feasible, as limited resources constrain access to collected data and simulation environments at a given time. An important goal is therefore to adapt trained multitask agents to newly accessible tasks while retaining their existing capabilities. We propose MACR, short for Multitask world model Adaptation with Capability Retention, a framewor...

</details>

<details>
<summary>Share</summary>

```
Multitask Adaptation of World Model with Capabilities Retention

Recent advances in world modeling have enabled generalist agents to learn diverse tasks across embodiments within a single model, suggesting a path toward foundation models for continuous control.

arXiv: https://arxiv.org/abs/2611.38492

#worldmodels #robotics
```

</details>

---

### [Escaping the One-Step Trap: Temporal Shortcuts and Stopped-Option Semigroups for Jumpy World Models](https://arxiv.org/abs/2611.38266)

**Authors:** Haomin Luo, Ersha Li

**Published:** 2026-11-27 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38266) | [PDF](https://arxiv.org/pdf/2611.38266)

<details>
<summary>Abstract</summary>

Standard world models simulate the future one primitive action at a time, spending fixed test-time compute on short-term physics rather than long-horizon decisions. Jumpy world models escape this one-step trap by predicting an option's multi-step outcome in $O(1)$ evaluations, unifying denoising shortcuts with option-semigroup composition across physical time. We formalize this as a five-tuple stopped-option semigroup separating skill stopping from episode termination, conditioning readouts jointly on the realized endpoint, and composing jumps ($h + h \to 2h$). Across 319 models and 770,000+ e...

</details>

<details>
<summary>Share</summary>

```
Escaping the One-Step Trap: Temporal Shortcuts and Stopped-Option Semigroups for Jumpy World Models

Standard world models simulate the future one primitive action at a time, spending fixed test-time compute on short-term physics rather than long-horizon decisions.

arXiv: https://arxiv.org/abs/2611.38266

#worldmodels #robotics
```

</details>

---

### [Which World-Model Errors Matter for Training Language Agents?](https://arxiv.org/abs/2611.36982)

**Authors:** Yuchen Mao, Zhihao Wen, Yiwen Zhao, Sijie Dong, Yimin Wang et al. (11 authors)

**Published:** 2026-11-27 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.36982) | [PDF](https://arxiv.org/pdf/2611.36982)

<details>
<summary>Abstract</summary>

Language agents can practice in text world models instead of slow real environments, but simulated feedback is often wrong, and checking it by execution gives up the savings. Which errors are worth checking? Not necessarily the likeliest mislabels. Group-relative learners such as GRPO score each attempt against its peers, so errors differ sharply in how much they change the learning signal. In WebShop, executable and simulated feedback prove complementary. After a short executable warm-up, mixing them ends above either alone, while executing 40% fewer groups than executable training. Replay sh...

</details>

<details>
<summary>Share</summary>

```
Which World-Model Errors Matter for Training Language Agents?

Language agents can practice in text world models instead of slow real environments, but simulated feedback is often wrong, and checking it by execution gives up the savings.

arXiv: https://arxiv.org/abs/2611.36982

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

### [WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions](https://arxiv.org/abs/2611.34730)

**Authors:** Ahmed Hatem, Caoliwen Wang, Robert Hoang, Siyuan Chen, Spencer Szabados et al. (12 authors)

**Published:** 2026-11-25 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.34730) | [PDF](https://arxiv.org/pdf/2611.34730)

<details>
<summary>Abstract</summary>

Video world models aim to create interactive physical worlds that capture how diverse materials move and interact. Yet material-dependent dynamics remain underexplored in controllable video generation, limiting reliable control in scenes with different materials. We present WorldInteract, a streaming video generation framework that decomposes cross-material interaction into material-dependent behavior generation and contact response computation. External pushes and contact impulses are expressed through a shared velocity-increment interface, allowing material behaviors learned from interaction...

</details>

<details>
<summary>Share</summary>

```
WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions

Video world models aim to create interactive physical worlds that capture how diverse materials move and interact.

arXiv: https://arxiv.org/abs/2611.34730

#worldmodels #robotics
```

</details>

---

### [Do We Still Need Reinforcement Learning When We Can Read the World Model?](https://arxiv.org/abs/2611.34656)

**Authors:** Mingchao Zhang, Miduo Cui, Kangze He, Yuanjun Li, Dapeng Li et al. (13 authors)

**Published:** 2026-11-25 | **Categories:** cs.LG, cs.AI, cs.MA | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.34656) | [PDF](https://arxiv.org/pdf/2611.34656)

<details>
<summary>Abstract</summary>

Reinforcement learning has achieved remarkable success in sequential decision-making, but learning effective policies often requires substantial interaction experience. Model-based reinforcement learning alleviates this dependence by leveraging world models, which are typically used to support planning or policy optimization. In this paper, we investigate an alternative paradigm in which autonomous LLM-based coding agents directly synthesize control policies by reasoning over readable world models. By examining environment source code, these agents translate environmental knowledge into execut...

</details>

<details>
<summary>Share</summary>

```
Do We Still Need Reinforcement Learning When We Can Read the World Model?

Reinforcement learning has achieved remarkable success in sequential decision-making, but learning effective policies often requires substantial interaction experience.

arXiv: https://arxiv.org/abs/2611.34656

#worldmodels #robotics
```

</details>

---

### [Normalizing Flows are Capable World Models](https://arxiv.org/abs/2611.33872)

**Authors:** Zijia Li, Yong-Hyun Park, Shusheng Yang, Jiatao Gu

**Published:** 2026-11-25 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.33872) | [PDF](https://arxiv.org/pdf/2611.33872)

<details>
<summary>Abstract</summary>

A world model lets an agent anticipate the consequences of its actions and use imagined futures to make decisions. We introduce Normalizing-Flow World Model (NFWM), which pairs an invertible observation encoder with an action-conditioned probabilistic predictor. Because the encoder is invertible, the predicted distribution over latent states defines a distribution over future observations. Maximizing the exact conditional likelihood of those observations therefore trains the representation and dynamics jointly. An agent can plan directly in the learned latent space and decode sampled trajector...

</details>

<details>
<summary>Share</summary>

```
Normalizing Flows are Capable World Models

A world model lets an agent anticipate the consequences of its actions and use imagined futures to make decisions.

arXiv: https://arxiv.org/abs/2611.33872

#worldmodels #robotics
```

</details>

---

### [Improving Building Energy Efficiency with an Indoor Environmental World Model and Counterfactual Adaptive Learning](https://arxiv.org/abs/2611.33764)

**Authors:** Xu Yang, Kailai Sun, Dianyu Zhong, Irfan Qaisar, Yu Yang et al. (7 authors)

**Published:** 2026-11-25 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.33764) | [PDF](https://arxiv.org/pdf/2611.33764)

<details>
<summary>Abstract</summary>

Optimizing indoor climate systems plays a critical role in achieving the United Nations' Sustainable Development Goals 11 and 13. However, indoor delayed thermodynamic responses and partial observability severely hinder existing reinforcement learning (RL) methods, which are primarily limited by implicit thermal inertia, occupancy dynamic prediction, and cumulative prediction errors during long-horizon rollouts. Thus, we propose a novel occupant-centric indoor climate control framework. It develops indoor environmental world models to predict future physical thermal baselines and dynamic occup...

</details>

<details>
<summary>Share</summary>

```
Improving Building Energy Efficiency with an Indoor Environmental World Model and Counterfactual Adaptive Learning

Optimizing indoor climate systems plays a critical role in achieving the United Nations' Sustainable Development Goals 11 and 13.

arXiv: https://arxiv.org/abs/2611.33764

#worldmodels #robotics
```

</details>

---

### [GeoTex: Geometry-as-Texture Encoding and History-Grounded 4D Occupancy Forecasting](https://arxiv.org/abs/2611.33693)

**Authors:** Shijun Guo, Yaming Yang, Haoran Xu, Wei Zhao, Ziyu Guan et al. (7 authors)

**Published:** 2026-11-25 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.33693) | [PDF](https://arxiv.org/pdf/2611.33693)

<details>
<summary>Abstract</summary>

4D occupancy forecasting models 3D scene evolution to support future prediction and scenario generation in autonomous-driving world models. Semantic occupancy abstracts image color and texture into discrete labels, leaving 3D voxel arrangements as the primary cues for distinguishing local shapes within each class. Existing methods borrow image-encoding frameworks to obtain compact latent representations through height channelization or plane factorization, but do not sufficiently model within-column height patterns and cross-column relations jointly before compression, weakening these geometri...

</details>

<details>
<summary>Share</summary>

```
GeoTex: Geometry-as-Texture Encoding and History-Grounded 4D Occupancy Forecasting

4D occupancy forecasting models 3D scene evolution to support future prediction and scenario generation in autonomous-driving world models.

arXiv: https://arxiv.org/abs/2611.33693

#worldmodels #robotics
```

</details>

---

### [Predicting Sight and Sound for Audio-Visual Perception, World Modeling and Intuitive Physics](https://arxiv.org/abs/2611.37579)

**Authors:** Angel Villar-Corrales, Phillip Rust, Or Tal, Revant Teotia, Dongyan Lin et al. (15 authors)

**Published:** 2026-11-27 | **Categories:** cs.CV, cs.RO, cs.SD | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.37579) | [PDF](https://arxiv.org/pdf/2611.37579)

<details>
<summary>Abstract</summary>

Sight and sound provide complementary supervision on a shared time axis. Yet, audio-visual (AV) self-supervised methods commonly encode the two streams separately and align them only per clip, and few benchmarks require integrating them; we address both gaps. We introduce JEP-AV, a joint-embedding predictive architecture whose single transformer encodes video, audio, or both over a shared time axis. It predicts a teacher's assignments to learned prototypes (ProtoLoss) within and across modalities, using token-level and 500 ms chunk-level targets. Building on JEP-AV, we explore world modeling o...

</details>

<details>
<summary>Share</summary>

```
Predicting Sight and Sound for Audio-Visual Perception, World Modeling and Intuitive Physics

Sight and sound provide complementary supervision on a shared time axis.

arXiv: https://arxiv.org/abs/2611.37579

#worldmodels #robotics
```

</details>

---

### [POINT: Robust Humanoid Tennis on Real-World Courts with Single-View Perception](https://arxiv.org/abs/2611.36413)

**Authors:** Yiming Ren, Yichuan Yu, Aoru Xue, Yujing Sun, Zhenxuan Wu et al. (10 authors)

**Published:** 2026-11-26 | **Categories:** cs.RO, cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.36413) | [PDF](https://arxiv.org/pdf/2611.36413)

<details>
<summary>Abstract</summary>

Humanoid tennis requires accurate 3D perception and coordinated whole-body control, yet existing systems rely heavily on motion-capture infrastructure, limiting their deployment on ordinary courts. We present POINT, a unified perception-to-action framework that enables reactive humanoid tennis using a single external LiDAR and onboard proprioception. To recover continuous 3D world states from sparse, asynchronous observations, POINT combines multimodal humanoid localization with physics-guided ball tracking, integrating proprioceptive motion, contact constraints, and bounce-aware trajectory re...

</details>

<details>
<summary>Share</summary>

```
POINT: Robust Humanoid Tennis on Real-World Courts with Single-View Perception

Humanoid tennis requires accurate 3D perception and coordinated whole-body control, yet existing systems rely heavily on motion-capture infrastructure, limiting their deployment on ordinary courts.

arXiv: https://arxiv.org/abs/2611.36413

#worldmodels #robotics
```

</details>

---

### [SeGo-WAM: Does Action Need Appearance? Semantics and Geometry Suffice](https://arxiv.org/abs/2611.35609)

**Authors:** Yu Liu, Jialiang Zhang, Haitao Lin, Ziyi Cai, Yanqi Bao et al. (10 authors)

**Published:** 2026-11-26 | **Categories:** cs.CV, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.35609) | [PDF](https://arxiv.org/pdf/2611.35609)

<details>
<summary>Abstract</summary>

World action models (WAMs) typically condition actions on appearance-dominated RGB features, conflating what the action reads with what the world model predicts. We ask whether action needs appearance. Inspired by the what and where pathways of primate vision, we hypothesize that action requires only current and predicted semantics and geometry, with appearance serving as a learning signal. We present SeGo-WAM, which represents appearance, semantics and geometry as RGB, DINOv3 and metric-depth latents in a shared video diffusion transformer with a dense, modality-routed mixture of experts. A v...

</details>

<details>
<summary>Share</summary>

```
SeGo-WAM: Does Action Need Appearance? Semantics and Geometry Suffice

World action models (WAMs) typically condition actions on appearance-dominated RGB features, conflating what the action reads with what the world model predicts.

arXiv: https://arxiv.org/abs/2611.35609

#worldmodels #robotics
```

</details>

---

### [A Simple Yet Effective Agent for Open-World Aerial Object Search](https://arxiv.org/abs/2611.34115)

**Authors:** Jitai Hao, Liangxing Yang, Zhenyang Li, Fan Liu, Qiang Huang et al. (6 authors)

**Published:** 2026-11-25 | **Categories:** cs.CV, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.34115) | [PDF](https://arxiv.org/pdf/2611.34115)

<details>
<summary>Abstract</summary>

Open-world aerial object search methods often rely on persistent spatial maps, learned world models, or task-specific policy training. To examine how far a minimal, training-free design can go, we introduce SimpleUAV, an agent built around a frozen, off-the-shelf vision-language model (VLM). SimpleUAV separates current-view target assessment from history-conditioned action selection, combining fresh candidate evidence with lightweight search context. Local geometry converts visual selections into bounded straight-line movements, depth-based checks halt blocked segments, and measured execution...

</details>

<details>
<summary>Share</summary>

```
A Simple Yet Effective Agent for Open-World Aerial Object Search

Open-world aerial object search methods often rely on persistent spatial maps, learned world models, or task-specific policy training.

arXiv: https://arxiv.org/abs/2611.34115

#worldmodels #robotics
```

</details>

---

### [From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling](https://arxiv.org/abs/2611.39936)

**Authors:** Haoran Shi, Zhixin Wu, Chenxi Zheng, Cheng Xu, Qiang Huang et al. (8 authors)

**Published:** 2026-11-29 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.39936) | [PDF](https://arxiv.org/pdf/2611.39936)

<details>
<summary>Abstract</summary>

Surgical world models predict future surgical observations from visual history and instrument actions, supporting surgical simulation and robot learning. However, existing approaches often prioritize instrument motion and visual fidelity, leaving the resulting tissue reactions implicit in video synthesis. We present SurgReact, a surgical world model that explicitly models tissue reactions before generating future video. Our key idea is to predict tissue responses as pointmaps, allowing deformation to be directly learned and supervised before appearance synthesis. SurgReact first forecasts inst...

</details>

<details>
<summary>Share</summary>

```
From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling

Surgical world models predict future surgical observations from visual history and instrument actions, supporting surgical simulation and robot learning.

arXiv: https://arxiv.org/abs/2611.39936

#worldmodels #robotics
```

</details>

---

### [WorldEdge: Persistent Task-Driven World Expansion](https://arxiv.org/abs/2611.38361)

**Authors:** Liantian Shan, Runyi Yang, Yang Zhang, Chuling Li, Yuqi Lin et al. (9 authors)

**Published:** 2026-11-27 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.38361) | [PDF](https://arxiv.org/pdf/2611.38361)

<details>
<summary>Abstract</summary>

Recent advances in 3D generation have enabled diverse and interactive environments, yet most approaches focus on constructing isolated scenes rather than persistent worlds that evolve across tasks. Supporting such worlds requires accommodating new task demands while preserving existing structures and the consequences of past interactions. We introduce WorldEdge, a framework for persistent task-driven world expansion that couples task generation, world construction, and optional execution feedback. Given the current world and its interaction history, WorldEdge generates feasible tasks that guid...

</details>

<details>
<summary>Share</summary>

```
WorldEdge: Persistent Task-Driven World Expansion

Recent advances in 3D generation have enabled diverse and interactive environments, yet most approaches focus on constructing isolated scenes rather than persistent worlds that evolve across tasks.

arXiv: https://arxiv.org/abs/2611.38361

#worldmodels #robotics
```

</details>

---

### [SocialDreamer: Imagining Social Futures for Individual Decision-Making](https://arxiv.org/abs/2611.37264)

**Authors:** Kailai Sun, Xiaochen Chang, Ziyou Zhang, Baotong Mi, Yunpeng Chai

**Published:** 2026-11-27 | **Categories:** cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.37264) | [PDF](https://arxiv.org/pdf/2611.37264)

<details>
<summary>Abstract</summary>

World models use imagined futures to guide action. However, in social environments, the same proposal can elicit different responses because participants have observed different events or interpret them in light of different beliefs and goals. We introduce SocialDreamer, an ego-centric world model that treats other participants' responses as both drivers of social change and evidence about hidden social states. From its interaction history, the ego agent maintains a distribution over structured state hypotheses that distinguish each participant's physical circumstances, available information,...

</details>

<details>
<summary>Share</summary>

```
SocialDreamer: Imagining Social Futures for Individual Decision-Making

World models use imagined futures to guide action.

arXiv: https://arxiv.org/abs/2611.37264

#worldmodels #robotics
```

</details>

---

### [CondUQ: Calibrated Conditional Uncertainty Quantification Using Distribution Matching](https://arxiv.org/abs/2611.33939)

**Authors:** Shizhuang Wang, Tianhao Wang, Xingqun Zhan

**Published:** 2026-11-25 | **Categories:** cs.LG, stat.ML | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.33939) | [PDF](https://arxiv.org/pdf/2611.33939)

<details>
<summary>Abstract</summary>

Many applications, especially reliability- and safety-critical ones, require accurate uncertainty quantification for the outputs of model- or learning-based measurement, estimation, and prediction systems. The errors of such systems often vary with factors such as input quality and operating conditions, and thus cannot be accurately described by a single Gaussian model. Although Gaussian mixture models and calibrated quantiles can approximate such error distributions, their unconditional forms do not capture how the error behavior depends on these factors. Hence, we propose condUQ, an approach...

</details>

<details>
<summary>Share</summary>

```
CondUQ: Calibrated Conditional Uncertainty Quantification Using Distribution Matching

Many applications, especially reliability- and safety-critical ones, require accurate uncertainty quantification for the outputs of model- or learning-based measurement, estimation, and prediction systems.

arXiv: https://arxiv.org/abs/2611.33939

#worldmodels #robotics
```

</details>

---
