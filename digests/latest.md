# What's New

Papers discovered in the run at **2026-12-29 04:03 UTC**.

**New this run:** 25

[Dashboard](../docs/index.html) · [Back to Home](../README.md)

---

## Egocentric Data (1)

### [JoyBench 1.0: A Benchmark and Paired Egocentric Dataset for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2612.41875)

**Authors:** Dongjiang Li, Chenshuo Wang, Yang Zhang, Zimu Han, Wenshuo Zhou et al. (18 authors)

**Published:** 2026-12-25 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric dataset" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.41875) | [PDF](https://arxiv.org/pdf/2612.41875)

<details>
<summary>Abstract</summary>

Long-horizon robotic manipulation requires coordinating sequential interactions across diverse objects, evolving physical states, and multiple work areas, yet existing benchmarks rarely unify scalable, reproducible simulation with real-world egocentric human demonstrations. Leveraging JD Cloud's real-world scenarios and resources, we introduce JoyBench, a simulation benchmark paired with a large-scale egocentric dataset for long-horizon household manipulation. JoyBench defines 20 multistage tasks spanning fixed-base, single-room mobile, and cross-room mobile manipulation. To support scalable d...

</details>

<details>
<summary>Share</summary>

```
JoyBench 1.0: A Benchmark and Paired Egocentric Dataset for Long-Horizon Robotic Manipulation

Long-horizon robotic manipulation requires coordinating sequential interactions across diverse objects, evolving physical states, and multiple work areas, yet existing benchmarks rarely unify scalable, reproducible si...

arXiv: https://arxiv.org/abs/2612.41875

#egocentric #robotlearning
```

</details>

---

## Vision-Language-Action Models (11)

### [Don't Wait for the Brain: Latency-Aware Plan Prefetching and Re-grounding for Hierarchical VLA Agents](https://arxiv.org/abs/2612.41960)

**Authors:** Junyan Liu, Cheng Peng, Song Hu, Kun Zou, Peijie Huang et al. (8 authors)

**Published:** 2026-12-25 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.41960) | [PDF](https://arxiv.org/pdf/2612.41960) | [Code](https://github.com/liuforge/dont-wait-for-the-brain)

<details>
<summary>Abstract</summary>

Hierarchical robot agents pair a slow vision-language planner with a fast vision-language-action (VLA) policy. If the robot waits for each plan, planner latency multiplies completion time; if it plans ahead, cached plans carry stale coordinates and lookahead the planner does not yet know. We present a scheduler that needs no retraining of planner or VLA and requests plans before they are needed, chooses how far ahead to plan from the planner's lookahead accuracy, the remaining time and the latency, and re-grounds cached subgoals on the current image at adoption. A strong alternative is to sele...

</details>

<details>
<summary>Share</summary>

```
Don't Wait for the Brain: Latency-Aware Plan Prefetching and Re-grounding for Hierarchical VLA Agents

Hierarchical robot agents pair a slow vision-language planner with a fast vision-language-action (VLA) policy.

arXiv: https://arxiv.org/abs/2612.41960
Code: https://github.com/liuforge/dont-wait-for-the-brain

#VLA #robotics
```

</details>

---

### [CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object](https://arxiv.org/abs/2612.42946)

**Authors:** Sunny Raj, Sumit Kumar Jha

**Published:** 2026-12-26 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.42946) | [PDF](https://arxiv.org/pdf/2612.42946) | [Code](https://github.com/sunnyraj10411/CRANE)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models can perform many manipulation tasks from text prompts, but they need large demonstration datasets and fine-tuning for each robot and setting. They are often brittle when the robot, camera placement or scene changes. We present CRANE, a training-free alternative, in which an off-the-shelf vision-language model (VLM) controls a low-cost robot arm through an agent harness. The harness hides joint-level control behind a small set of high-level functions. The VLM plans the task, guides the gripper by visual feedback, and checks progress. Deterministic code handle...

</details>

<details>
<summary>Share</summary>

```
CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object

Vision-language-action (VLA) models can perform many manipulation tasks from text prompts, but they need large demonstration datasets and fine-tuning for each robot and setting.

arXiv: https://arxiv.org/abs/2612.42946
Code: https://github.com/sunnyraj10411/CRANE

#VLA #robotics
```

</details>

---

### [LIBERO-Lens: Benchmarking Vision-Language-Action Models under Lens Contamination](https://arxiv.org/abs/2612.42555)

**Authors:** Shangquan Sun, Ting Gong, Zhirui Liu, Jiangang Wang, Xinran Qin et al. (8 authors)

**Published:** 2026-12-26 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.42555) | [PDF](https://arxiv.org/pdf/2612.42555)

<details>
<summary>Abstract</summary>

Robot cameras look through lenses and covers that collect water drops, condensation, and dust. Such contamination stays on the lens for a whole episode and can differ between the external and the wrist camera, yet robustness benchmarks for vision-language-action (VLA) models perturb whole frames or the scene. We introduce LIBERO-Lens, a benchmark that adds seeded, lens-attached contamination to LIBERO while keeping its tasks, initial states, dynamics, and official success criterion. It renders raindrops, condensation, and dust at three severities with two separately implemented renderers, plus...

</details>

<details>
<summary>Share</summary>

```
LIBERO-Lens: Benchmarking Vision-Language-Action Models under Lens Contamination

Robot cameras look through lenses and covers that collect water drops, condensation, and dust.

arXiv: https://arxiv.org/abs/2612.42555

#VLA #robotics
```

</details>

---

### [Narua-0: An Agentic-Native Model for Embodied Navigation](https://arxiv.org/abs/2612.42510)

**Authors:** Xiao Liu, Yifan Du, Minghui Jia, Jianghao Leng, Xiongji Yang et al. (9 authors)

**Published:** 2026-12-26 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.42510) | [PDF](https://arxiv.org/pdf/2612.42510) | [Code](https://github.com/Evoverse-Lab/Narua-0)

<details>
<summary>Abstract</summary>

Agentic navigation offers a clear path toward general embodied navigation. Prior systems, however, still rely either on end-to-end vision-language-action (VLA) models trained on millions of samples or on closed frontier models hosted in the cloud that prevent onboard deployment. We introduce Narua-0, the first agentic-native navigation model built inside an embodied harness. Inside this harness, Narua-0 plans, observes, and recovers from errors without remote models or dense action prediction, while remaining compact enough for onboard deployment. To collect closed-loop supervision over long r...

</details>

<details>
<summary>Share</summary>

```
Narua-0: An Agentic-Native Model for Embodied Navigation

Agentic navigation offers a clear path toward general embodied navigation.

arXiv: https://arxiv.org/abs/2612.42510
Code: https://github.com/Evoverse-Lab/Narua-0

#VLA #robotics
```

</details>

---

### [TrajScale-VLA: Trajectory Aligned Scale Autoregressive Action Generation for Vision-Language-Action Models](https://arxiv.org/abs/2612.42222)

**Authors:** Feihong Zhang, Yinuo Wang, Shiqi Liu, Zeyu He, Maanping Shao et al. (14 authors)

**Published:** 2026-12-25 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.42222) | [PDF](https://arxiv.org/pdf/2612.42222)

<details>
<summary>Abstract</summary>

Autoregressive vision-language-action models (VLAs) rely on action tokenization to represent continuous trajectories as discrete sequences for prediction. A key challenge is that fine-grained action tokens preserve control precision but lead to long autoregressive sequences, while hierarchical tokenization can shorten decoding but does not inherently determine how trajectory information should be organized across scales. Existing tokenizers impose an ordering or multi-scale grouping on action tokens, but do not explicitly align each token group with the trajectory structure it is expected to r...

</details>

<details>
<summary>Share</summary>

```
TrajScale-VLA: Trajectory Aligned Scale Autoregressive Action Generation for Vision-Language-Action Models

Autoregressive vision-language-action models (VLAs) rely on action tokenization to represent continuous trajectories as discrete sequences for prediction.

arXiv: https://arxiv.org/abs/2612.42222

#VLA #robotics
```

</details>

---

### [Decoupled Counterfactual Action Distillation: Resolving the Debiasing-Manipulation Conflict in Vision-Language-Action Models](https://arxiv.org/abs/2612.41990)

**Authors:** Jinyi Li, Jingbo Wang, Xuemiao Xu, Zilai Wang, Yiyang Yao et al. (7 authors)

**Published:** 2026-12-25 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.41990) | [PDF](https://arxiv.org/pdf/2612.41990)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies achieve high in-distribution accuracy, yet often fall back on vision shortcuts under counterfactual instructions, executing familiar scene-specific behaviors instead of acting on the requested target. Uniform action-space guidance strengthens language conditioning, but creates a debiasing-manipulation conflict that corrupts gripper commands, inflates wrist rotation, and over-accelerates nominal reaches. We propose Decoupled Counterfactual Action Distillation (DeCAD), which combines expert imitation with bounded counterfactual targets on open-gripper frames...

</details>

<details>
<summary>Share</summary>

```
Decoupled Counterfactual Action Distillation: Resolving the Debiasing-Manipulation Conflict in Vision-Language-Action Models

Vision-language-action (VLA) policies achieve high in-distribution accuracy, yet often fall back on vision shortcuts under counterfactual instructions, executing familiar scene-specific behaviors instead of acting on...

arXiv: https://arxiv.org/abs/2612.41990

#VLA #robotics
```

</details>

---

### [FakeVLA: A Probe for Analyzing Visual Representations for Robot Actions](https://arxiv.org/abs/2612.42822)

**Authors:** Yaman Yeşilnur, Ahmet Eren Çolak, Aytaç Sekmen, Muhammet Ali Şentürk, Deniz Aynur et al. (9 authors)

**Published:** 2026-12-26 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.42822) | [PDF](https://arxiv.org/pdf/2612.42822) | [Code](https://github.com/romerhomerobotics/FakeVLA)

<details>
<summary>Abstract</summary>

Frozen vision encoders are commonly evaluated through downstream probes. In robotic manipulation, however, visual representations are typically evaluated within complete visuomotor policies, making it difficult to separate representation quality from downstream control. We propose FakeVLA, a framework for probing frozen visual representations through manipulation-specific tests connecting feature geometry to action selection. FakeVLA uses nearest-neighbor (NN) retrieval to select actions from demonstrations. We introduce Drift, the distance between the end-effector positions of demonstrations...

</details>

<details>
<summary>Share</summary>

```
FakeVLA: A Probe for Analyzing Visual Representations for Robot Actions

Frozen vision encoders are commonly evaluated through downstream probes.

arXiv: https://arxiv.org/abs/2612.42822
Code: https://github.com/romerhomerobotics/FakeVLA

#VLA #robotics
```

</details>

---

### [From Trial Counts to Evidence: Effective Sample Sizes and a Reporting Standard for Real-Robot VLA Benchmarks](https://arxiv.org/abs/2612.41997)

**Authors:** Zimo Li

**Published:** 2026-12-25 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.41997) | [PDF](https://arxiv.org/pdf/2612.41997)

<details>
<summary>Abstract</summary>

A robot benchmark reports a number of trials, and the reader supplies a binomial standard error. PhAIL v1.0 makes that inference checkable: four vision-language-action policies, four objects, one blind randomised protocol, with per-item placement timestamps released, so the clustering behind every reported rate can be measured rather than assumed. Measured per cell, a clustered rate carries 1.5-3.4 times fewer independent observations than its trial count: the intraclass correlation of "item completed by $τ$" within an episode is 0.09-0.34 at $τ= 60$ s (median 0.21), so a cell reporting 225-24...

</details>

<details>
<summary>Share</summary>

```
From Trial Counts to Evidence: Effective Sample Sizes and a Reporting Standard for Real-Robot VLA Benchmarks

A robot benchmark reports a number of trials, and the reader supplies a binomial standard error.

arXiv: https://arxiv.org/abs/2612.41997

#VLA #robotics
```

</details>

---

### [ThinkBackVLA: Reason What Broke, Return to the Familiar for Retraining-Free Adaptation to Compound Mid-Task Changes](https://arxiv.org/abs/2612.42533)

**Authors:** Tsung-Lung Yang

**Published:** 2026-12-26 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.42533) | [PDF](https://arxiv.org/pdf/2612.42533)

<details>
<summary>Abstract</summary>

A robot is reaching for the BBQ sauce when the bottle disappears and the basket is moved. A reasoning model can work out what to do: take the ketchup, use the new basket position. But can the robot then do it? We find that a correct thought is often not enough, and neither is moving the hand to the right place: a vision-language-action (VLA) policy still fails when the scene looks unfamiliar. ThinkBackVLA closes this gap without training. It splits a plan into four pieces (what, from where, how, to where), uses tracking and reasoning to find which ones broke, repairs only those, and then shows...

</details>

<details>
<summary>Share</summary>

```
ThinkBackVLA: Reason What Broke, Return to the Familiar for Retraining-Free Adaptation to Compound Mid-Task Changes

A robot is reaching for the BBQ sauce when the bottle disappears and the basket is moved.

arXiv: https://arxiv.org/abs/2612.42533

#VLA #robotics
```

</details>

---

### [Bringing $π_{0.5}$ to 60 Hz: Real-Time Inference for Dynamic Dexterous Manipulation](https://arxiv.org/abs/2612.42549)

**Authors:** Zhenchen Dong, Qiuyou Lian, Zaiyang Liu, Yide Liu

**Published:** 2026-12-26 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.42549) | [PDF](https://arxiv.org/pdf/2612.42549)

<details>
<summary>Abstract</summary>

Responding quickly to changes in tasks and objectives is a core capability of physical intelligence. It requires a model that can run inference and replan quickly, and a control system with the bandwidth to execute the fast trajectories the model plans. In this work, we bring $π_{0.5}$, the most popular open-source vision-language-action model, to a 60 Hz replanning rate on an NVIDIA RTX 5090, a readily available edge inference device. This work focuses on supervised fine-tuning (SFT) and inference optimization of a pretrained $π_{0.5}$ model. Real-time inference runs on a single consumer-grad...

</details>

<details>
<summary>Share</summary>

```
Bringing $π_{0.5}$ to 60 Hz: Real-Time Inference for Dynamic Dexterous Manipulation

Responding quickly to changes in tasks and objectives is a core capability of physical intelligence.

arXiv: https://arxiv.org/abs/2612.42549

#VLA #robotics
```

</details>

---

### [EvoPMG-Nav: Recursive Self-Improvement for Navigation over Physical Memory Graphs](https://arxiv.org/abs/2612.42242)

**Authors:** Fun Ken Zhu, Hanwen Liu, Jiaxuan Lu

**Published:** 2026-12-25 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.42242) | [PDF](https://arxiv.org/pdf/2612.42242)

<details>
<summary>Abstract</summary>

Deploying generalist robots across hospitals, offices, campuses, and warehouses from natural language demands vision-language-action (VLA) policies that operate without facility retraining. However, short visual context windows trap reactive VLA controllers in spatial amnesia once landmarks leave view and decision amnesia when obstacles block an approach angle. We present EvoPMG-Nav, a training-free spatial and decision memory architecture that equips frozen VLA policies with recursive self-improvement. Online, EvoPMG-Nav fuses RGB-D streams into a persistent 3D Physical Memory Graph, aligns c...

</details>

<details>
<summary>Share</summary>

```
EvoPMG-Nav: Recursive Self-Improvement for Navigation over Physical Memory Graphs

Deploying generalist robots across hospitals, offices, campuses, and warehouses from natural language demands vision-language-action (VLA) policies that operate without facility retraining.

arXiv: https://arxiv.org/abs/2612.42242

#VLA #robotics
```

</details>

---

## World Models (13)

### [ProxyAnything: Scalable Video-to-Proxy Synthesis for Code World Models](https://arxiv.org/abs/2612.42000)

**Authors:** Puyi Wang, Jihai Zhang, Guanjie Chen, Dongbin Zhang, Chaoda Zheng et al. (12 authors)

**Published:** 2026-12-25 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.42000) | [PDF](https://arxiv.org/pdf/2612.42000) | [Project Page](https://wangpuyi.github.io/ProxyAnything-page/) | [Code](https://github.com/wangpuyi/ProxyAnything)

<details>
<summary>Abstract</summary>

Code World Models use executable 3D programs to control video generation, but training their neural renderers requires large collections of videos paired with simplified renderings of the same scenes. For real footage, obtaining these proxies through 3D reconstruction is costly and error-prone. We show that a renderer can learn from proxies inferred directly from real footage and then follow proxies rendered by code, as both encode scene layout, object motion, and camera trajectories in a sequence of flat-shaded, low-poly views. We introduce ProxyAnything, a Video-to-Proxy model that learns pr...

</details>

<details>
<summary>Share</summary>

```
ProxyAnything: Scalable Video-to-Proxy Synthesis for Code World Models

Code World Models use executable 3D programs to control video generation, but training their neural renderers requires large collections of videos paired with simplified renderings of the same scenes.

arXiv: https://arxiv.org/abs/2612.42000
Project page: https://wangpuyi.github.io/ProxyAnything-page/
Code: https://github.com/wangpuyi/ProxyAnything

#worldmodels #robotics
```

</details>

---

### [POINSOT: A Five-Point View of Simulation-Only Training for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.42774)

**Authors:** Hongming Chen, Yudong Fan, Qize Yu, Xinhang Liu, Hongxi Wang et al. (18 authors)

**Published:** 2026-12-26 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Also relevant to:** Vision-Language-Action Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.42774) | [PDF](https://arxiv.org/pdf/2612.42774) | [Project Page](https://xiaodao-chen.github.io/poinsot/)

<details>
<summary>Abstract</summary>

Climbing stairs to retrieve an object requires a humanoid to coordinate foot placement with a precise reach. Such demonstrations are difficult to collect through whole-body teleoperation, particularly when the terrain or object placement changes. We present POINSOT, a Five-POINt Simulation-Only Training framework for fine-tuning humanoid vision-language-action (VLA) models entirely in simulation. A five-point target specifies the position and heading of the pelvis, the pose of each palm, and the position of each ankle. We use this representation both to generate demonstrations and to command t...

</details>

<details>
<summary>Share</summary>

```
POINSOT: A Five-Point View of Simulation-Only Training for Humanoid Loco-Manipulation

Climbing stairs to retrieve an object requires a humanoid to coordinate foot placement with a precise reach.

arXiv: https://arxiv.org/abs/2612.42774
Project page: https://xiaodao-chen.github.io/poinsot/

#worldmodels #robotics
```

</details>

---

### [When Can Local Planning Replace Search in World Models?](https://arxiv.org/abs/2612.42714)

**Authors:** Ashesh Kaji

**Published:** 2026-12-26 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.42714) | [PDF](https://arxiv.org/pdf/2612.42714) | [Code](https://github.com/ashesh8500/local-planning-world-models)

<details>
<summary>Abstract</summary>

Test-time planning in latent world models currently relies on broad zero-order sampling (CEM) or backpropagated multiple shooting (PALM), both of which face steep latency or memory walls as predictors and visual latents scale. A natural expectation is that as world models become more accurate, lightweight forward-only local refinement should replace broad search. We test when this transition occurs by studying Ray-GN, a forward-only Gauss-Newton planner requiring zero backpropagation, across 2D manipulation (PushT), 2D navigation (Wall), and 3D manipulation (RoboJEPA). We find that the gap bet...

</details>

<details>
<summary>Share</summary>

```
When Can Local Planning Replace Search in World Models?

Test-time planning in latent world models currently relies on broad zero-order sampling (CEM) or backpropagated multiple shooting (PALM), both of which face steep latency or memory walls as predictors and visual laten...

arXiv: https://arxiv.org/abs/2612.42714
Code: https://github.com/ashesh8500/local-planning-world-models

#worldmodels #robotics
```

</details>

---

### [Back to State: Explicit Physical State World Models for Continuous Control](https://arxiv.org/abs/2612.41525)

**Authors:** Youyuan Long, Gökhan Solak, Heng Zhang, Arash Ajoudani

**Published:** 2026-12-24 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.41525) | [PDF](https://arxiv.org/pdf/2612.41525) | [Project Page](https://longyouyuan.github.io/back-to-state/)

<details>
<summary>Abstract</summary>

Temporal difference learning for model predictive control (TD-MPC) and its recent variants achieve strong continuous control performance by learning task-oriented latent dynamics and performing short-horizon planning entirely in latent space. For state-based control, however, this removes the physical semantics from imagined trajectories and makes physical state predictions unavailable for deployment-time objectives. Prior work has attempted to recover explicit state predictions from latent world models, but reconstruction-based approaches can suffer substantial performance degradation on chal...

</details>

<details>
<summary>Share</summary>

```
Back to State: Explicit Physical State World Models for Continuous Control

Temporal difference learning for model predictive control (TD-MPC) and its recent variants achieve strong continuous control performance by learning task-oriented latent dynamics and performing short-horizon planning...

arXiv: https://arxiv.org/abs/2612.41525
Project page: https://longyouyuan.github.io/back-to-state/

#worldmodels #robotics
```

</details>

---

### [DexWAR: Reliable Dexterous Manipulation via World Model-Guided Action Refinement](https://arxiv.org/abs/2612.41909)

**Authors:** Changhong He, Xuetao Xing, Zhibo Zhang

**Published:** 2026-12-25 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.41909) | [PDF](https://arxiv.org/pdf/2612.41909)

<details>
<summary>Abstract</summary>

In contact-rich dexterous manipulation, world models enable action refinement before execution by predicting action consequences. However, existing world models primarily rely on visual predictions, which struggle to distinguish physically different interactions with similar visual appearances but distinct contact states and mechanical loads. Moreover, relating short-term predictions to eventual task success and using this relationship to refine action sequences remains challenging. To address these challenges, we propose DexWAR, a framework that uses a world model to guide action refinement f...

</details>

<details>
<summary>Share</summary>

```
DexWAR: Reliable Dexterous Manipulation via World Model-Guided Action Refinement

In contact-rich dexterous manipulation, world models enable action refinement before execution by predicting action consequences.

arXiv: https://arxiv.org/abs/2612.41909

#worldmodels #robotics
```

</details>

---

### [Tunnel Room: Probing What JEPA World Models Preserve](https://arxiv.org/abs/2612.42557)

**Authors:** Yash Dagade, Taj Gillin

**Published:** 2026-12-26 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.42557) | [PDF](https://arxiv.org/pdf/2612.42557)

<details>
<summary>Abstract</summary>

Joint-Embedding Predictive Architectures (JEPAs) learn representations that abstract away visual details unnecessary for prediction, but which information is preserved or discarded remains poorly understood. We introduce Tunnel Room, a controlled navigation benchmark that probes this question by making a small visual cue, such as color or shape, determine where a tunnel leads. We study LeWorldModel (LeWM) and find a consistent separation between learning where tunnels are and where they lead. On Tunnel Room Color, linear probes recover tunnel locations with mean $R^2 = .934$, but achieve only...

</details>

<details>
<summary>Share</summary>

```
Tunnel Room: Probing What JEPA World Models Preserve

Joint-Embedding Predictive Architectures (JEPAs) learn representations that abstract away visual details unnecessary for prediction, but which information is preserved or discarded remains poorly understood.

arXiv: https://arxiv.org/abs/2612.42557

#worldmodels #robotics
```

</details>

---

### [DSSF: Robust Latent State Construction for JEPA-Based Visual Planning](https://arxiv.org/abs/2612.42044)

**Authors:** Hongda Zhang, Yi Liu, Siao Liu, Ziqing Zhou, Chen Yuning et al. (8 authors)

**Published:** 2026-12-25 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.42044) | [PDF](https://arxiv.org/pdf/2612.42044)

<details>
<summary>Abstract</summary>

Latent world models based on the Joint-Embedding Predictive Architecture provide an efficient approach to dynamics modeling for visual planning by predicting future representations rather than reconstructing pixels. However, latent prediction primarily optimizes the predictability of visual information and does not guarantee that the retained factors are relevant to control. Consequently, task-irrelevant backgrounds and visual distractors may be encoded into the latent state, perturbing state prediction and goal matching when previously unseen visual distractors occur at test time. We propose...

</details>

<details>
<summary>Share</summary>

```
DSSF: Robust Latent State Construction for JEPA-Based Visual Planning

Latent world models based on the Joint-Embedding Predictive Architecture provide an efficient approach to dynamics modeling for visual planning by predicting future representations rather than reconstructing pixels.

arXiv: https://arxiv.org/abs/2612.42044

#worldmodels #robotics
```

</details>

---

### [Rank-JEPA: Relative Action Scoring with Latent Prediction Differences](https://arxiv.org/abs/2612.42507)

**Authors:** Ling Chen, Junhao Chen, Zhen Tian

**Published:** 2026-12-26 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.42507) | [PDF](https://arxiv.org/pdf/2612.42507)

<details>
<summary>Abstract</summary>

A world model can predict two grasps more accurately and still switch its preference to the one that misses. In joint-embedding predictive architectures (JEPAs), prediction error measures agreement with each action's outcome. Goal-based selection depends on the cost gap. Rank-JEPA scores changes in commands and predicted states relative to a policy proposal, using rollouts from a common start. On grasp pairs where H-JEPA reversed a correct ranking as both forecasts improved, Rank-JEPA ranked 77.8% correctly from the initial image, versus 67.3% for goal distance on the same forecasts. On Cube H...

</details>

<details>
<summary>Share</summary>

```
Rank-JEPA: Relative Action Scoring with Latent Prediction Differences

A world model can predict two grasps more accurately and still switch its preference to the one that misses.

arXiv: https://arxiv.org/abs/2612.42507

#worldmodels #robotics
```

</details>

---

### [3DProgramWorld: Learning Programmatic World Models for Dense 3D Dynamics](https://arxiv.org/abs/2612.41623)

**Authors:** Ali Bahri, Hongliang Li, Mehrdad Noori, Mahdi Beitollahi, Sobhan Hemati et al. (8 authors)

**Published:** 2026-12-25 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.41623) | [PDF](https://arxiv.org/pdf/2612.41623)

<details>
<summary>Abstract</summary>

Predicting 3D point motion under robot actions is essential for anticipating and planning physical interactions. Neural world models learn these dynamics implicitly from large-scale interaction data, including physical and geometric relationships that are already known. We instead study programmatic world models: executable programs that map 3D observations and robot actions to future point positions. We propose 3DProgramWorld, to our knowledge, the first such framework for dense, action-conditioned 3D dynamics. A large language model (LLM) leverages its physical knowledge to write the program...

</details>

<details>
<summary>Share</summary>

```
3DProgramWorld: Learning Programmatic World Models for Dense 3D Dynamics

Predicting 3D point motion under robot actions is essential for anticipating and planning physical interactions.

arXiv: https://arxiv.org/abs/2612.41623

#worldmodels #robotics
```

</details>

---

### [A Lyapunov-Based World Model Approach for Tracking-Aware Sensing-Assisted Vehicular Communication Under Random Traffic](https://arxiv.org/abs/2612.42367)

**Authors:** Elaheh Ataeebojd, Mehdi Monemi, Mehdi Rasti

**Published:** 2026-12-25 | **Categories:** cs.AI, eess.SP | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.42367) | [PDF](https://arxiv.org/pdf/2612.42367)

<details>
<summary>Abstract</summary>

Safety-critical vehicular services require sporadic packets to be delivered within strict deadlines. In sensing-assisted vehicular communication, this requires beams steered toward accurately tracked vehicles, whose tracks are refreshed only by the echoes of these beams. Tracking and communication are therefore tightly coupled, and this coupling becomes critical under random traffic and intermittent blockage. We formulate a joint scheduling and resource allocation problem that minimizes the conditional value-at-risk of the tracking errors together with a sensing overhead cost, subject to per-v...

</details>

<details>
<summary>Share</summary>

```
A Lyapunov-Based World Model Approach for Tracking-Aware Sensing-Assisted Vehicular Communication Under Random Traffic

Safety-critical vehicular services require sporadic packets to be delivered within strict deadlines.

arXiv: https://arxiv.org/abs/2612.42367

#worldmodels #robotics
```

</details>

---

### [SpecAhead: Lookahead Scheduling and Speculative Decoding for Fast Autoregressive Video Diffusion](https://arxiv.org/abs/2612.41851)

**Authors:** Ruiqiang Zhang, Zhenxin Zhu, Zhijian Huang, Xiuyuan Ma, Bing Wang et al. (9 authors)

**Published:** 2026-12-25 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.41851) | [PDF](https://arxiv.org/pdf/2612.41851)

<details>
<summary>Abstract</summary>

Autoregressive video diffusion models, the basis of interactive world models and streaming generation, generate a video frame by frame with a KV cache; even a four-step large model runs four denoising passes and a commit pass per frame. We present SpecAhead, in which a small Drafter drafts upcoming frames while a frozen large Target writes all the memory. After an anchor frame's first denoising step, Lookahead Scheduling predicts the drafting error of the next frames from the current anchor's difficulty estimate and a position prior and chooses how many to draft under a budget $λ$. Lockstep Sp...

</details>

<details>
<summary>Share</summary>

```
SpecAhead: Lookahead Scheduling and Speculative Decoding for Fast Autoregressive Video Diffusion

Autoregressive video diffusion models, the basis of interactive world models and streaming generation, generate a video frame by frame with a KV cache; even a four-step large model runs four denoising passes and a com...

arXiv: https://arxiv.org/abs/2612.41851

#worldmodels #robotics
```

</details>

---

### [Decoupling High-Frequency Kinematics from Open-Vocabulary Semantics for Egocentric Temporal Action Captioning](https://arxiv.org/abs/2612.41830)

**Authors:** Bingxi Liu, Hong Zhang

**Published:** 2026-12-25 | **Categories:** cs.CV, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.41830) | [PDF](https://arxiv.org/pdf/2612.41830)

<details>
<summary>Abstract</summary>

Generalist robotics policies rely on timestamped, non-overlapping action labels across untrimmed manipulation video corpora, requiring sub-second temporal partitioning and structured open-vocabulary semantics. Existing paradigms fail to deliver both: closed-set detectors localize accurately at high frame rates but use fixed taxonomies and overlapping proposals, whereas autoregressive VLM segmenters unlock open vocabularies but face a sampling-topology dilemma. Sliding-window decoding incurs cross-window overlap and heavy compute, while single-pass decoding forces temporal downsampling that ali...

</details>

<details>
<summary>Share</summary>

```
Decoupling High-Frequency Kinematics from Open-Vocabulary Semantics for Egocentric Temporal Action Captioning

Generalist robotics policies rely on timestamped, non-overlapping action labels across untrimmed manipulation video corpora, requiring sub-second temporal partitioning and structured open-vocabulary semantics.

arXiv: https://arxiv.org/abs/2612.41830

#worldmodels #robotics
```

</details>

---

### [WareVerse: From Seeing to Interacting via Digital Twin Refinement for Warehouse Humanoids](https://arxiv.org/abs/2612.41737)

**Authors:** Lingjun Zhao, Yanwei Du, Andrew Li, Yanyu Zhang, Patricio Vela et al. (7 authors)

**Published:** 2026-12-25 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.41737) | [PDF](https://arxiv.org/pdf/2612.41737)

<details>
<summary>Abstract</summary>

Deploying humanoids safely in warehouses requires digital twins with accurate appearance, geometry, and contact physics. However, existing real-to-sim pipelines primarily focus on visual fidelity, while metric geometry and contact dynamics remain insufficiently constrained by passive perception. We present WareVerse, a real2sim2real framework that progressively and actively constructs physically predictive warehouse digital twins at three levels. At the scene level, LiDAR-anchored bundle adjustment and geometry-grounded 3D Gaussian splatting establish photorealistic, metric reconstruction. At...

</details>

<details>
<summary>Share</summary>

```
WareVerse: From Seeing to Interacting via Digital Twin Refinement for Warehouse Humanoids

Deploying humanoids safely in warehouses requires digital twins with accurate appearance, geometry, and contact physics.

arXiv: https://arxiv.org/abs/2612.41737

#worldmodels #robotics
```

</details>

---
