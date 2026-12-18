# Vision-Language-Action Models

Papers on VLAs and vision-language-action architectures for robotics.

**Last updated:** 2026-12-18 20:19 UTC

**Papers shown:** 95 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [SeamPrune: One Visual-Token Pruner for Any Driving VLA](https://arxiv.org/abs/2612.25979)

**Authors:** Jiayan Deng, Zhengnan Deng, Peng Xu, Pei Long, Shaohua Wan

**Published:** 2026-12-16 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★★★

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.25979) | [PDF](https://arxiv.org/pdf/2612.25979) | [Project Page](https://yanyeoo.github.io/) | [Code](https://github.com/Yanyeoo/SeamPrune)

<details>
<summary>Abstract</summary>

Driving vision-language-action models spend their inference on thousands of visual tokens. Most existing pruning methods read attention to decide which tokens to drop, which means those language-model layers are already paid; while a fixed rule at the vision-language interface avoids that cost, it does not travel as a trained scorer. SeamPrune learns the score at that interface. An 18,561-parameter MLP reads 14 width-free statistics (11 on single-frame layouts), trained once by distilling a fixed layer-12 attention row; at test time no language-model layer runs before the cut. On all 11,576 NA...

</details>

<details>
<summary>Share</summary>

```
SeamPrune: One Visual-Token Pruner for Any Driving VLA

Driving vision-language-action models spend their inference on thousands of visual tokens.

arXiv: https://arxiv.org/abs/2612.25979
Project page: https://yanyeoo.github.io/
Code: https://github.com/Yanyeoo/SeamPrune

#VLA #robotics
```

</details>

---

### [DriveDistill: A Unified Distillation Framework for Real-Time Autonomous Driving with Vision-Language-Action Models](https://arxiv.org/abs/2612.21380)

**Authors:** Xiangyu Huang, Zhenlin Hua, Qiaoan Shen, Han Zhou, Shounak Sural et al. (6 authors)

**Published:** 2026-12-14 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★★★★

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.21380) | [PDF](https://arxiv.org/pdf/2612.21380) | [Project Page](https://drivedistill.github.io/) | [Code](https://github.com/jehrenstonemann/DriveDistill)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models enable autonomous driving with interpretable language reasoning, yet their computational demands hinder real-time deployment. We introduce DriveDistill, a unified distillation framework that preserves driving and reasoning capabilities in lightweight student models while decoupling time-critical action prediction from optional post-hoc language generation. Validated across two structurally distinct VLAs, SimLingo and OmniDrive, DriveDistill achieves 4.5x and 8.1x faster vision-language inference, respectively, while accelerating vision-only driving by up to...

</details>

<details>
<summary>Share</summary>

```
DriveDistill: A Unified Distillation Framework for Real-Time Autonomous Driving with Vision-Language-Action Models

Vision-Language-Action (VLA) models enable autonomous driving with interpretable language reasoning, yet their computational demands hinder real-time deployment.

arXiv: https://arxiv.org/abs/2612.21380
Project page: https://drivedistill.github.io/
Code: https://github.com/jehrenstonemann/DriveDistill

#VLA #robotics
```

</details>

---

### [Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos](https://arxiv.org/abs/2612.25745)

**Authors:** Feng Jiang, YuAn Wang, Yuntian Wang, Yue Zhang, Shawn Xie et al. (19 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page; posted in last 2 days

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.25745) | [PDF](https://arxiv.org/pdf/2612.25745) | [Project Page](https://fffstrong.github.io/Web-VLA/)

<details>
<summary>Abstract</summary>

Generalist Vision-Language-Action (VLA) models remain bottlenecked by manipulation data scale and diversity: robot-aligned sources such as teleoperation, handheld interfaces, and curated egocentric recordings ease domain alignment but face high collection cost and limited scene coverage, whereas open Internet videos offer rich objects, scenes, and skills yet consist largely of uncontrolled third-person footage, challenging action supervision extraction and cross-viewpoint, cross-embodiment transfer. We present Web-VLA to systematically investigate whether third-person-rich in-the-wild Internet...

</details>

<details>
<summary>Share</summary>

```
Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos

Generalist Vision-Language-Action (VLA) models remain bottlenecked by manipulation data scale and diversity: robot-aligned sources such as teleoperation, handheld interfaces, and curated egocentric recordings ease dom...

arXiv: https://arxiv.org/abs/2612.25745
Project page: https://fffstrong.github.io/Web-VLA/

#VLA #robotics
```

</details>

---

### [Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation](https://arxiv.org/abs/2612.26742)

**Authors:** Xingping Chen, Zihao Mo, Yimin Chen, Yu Lu, Zhanghui Kuang et al. (6 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.26742) | [PDF](https://arxiv.org/pdf/2612.26742) | [Project Page](https://legend717.github.io/astra-guide-vla-website/)

<details>
<summary>Abstract</summary>

Robot manipulation often requires information from past observations to guide current actions. We present a self-evolving harness that combines GPT-6 Astra with the official RoboMME GroundSG vision-language-action model (VLA) for memory-dependent manipulation. Astra reasons over task history to determine subgoals and delegates their execution to the VLA. To balance execution autonomy with supervision, Astra assigns execution budgets that specify the maximum number of control steps before the next review, selects robot-state monitors that can trigger earlier review, and directly intervenes when...

</details>

<details>
<summary>Share</summary>

```
Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation

Robot manipulation often requires information from past observations to guide current actions.

arXiv: https://arxiv.org/abs/2612.26742
Project page: https://legend717.github.io/astra-guide-vla-website/

#VLA #robotics
```

</details>

---

### [Where Does Cluttered Manipulation Stand? A Six-Paradigm SOTA Audit on FetchBench++](https://arxiv.org/abs/2612.25782)

**Authors:** Yixuan Zhou, Tianyu Huang, Hesheng Wang

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.25782) | [PDF](https://arxiv.org/pdf/2612.25782) | [Project Page](https://irmvlab.github.io/fetchbench-leaderboard/) | [Code](https://github.com/IRMVLab/fetchbench-protocol)

<details>
<summary>Abstract</summary>

How reliably can robots retrieve objects from cluttered shelves, drawers, and deep bins without collisions? We audit six manipulation paradigms on 52 FetchBench tasks in 74 runs, including 64 open-source runs on NVIDIA GeForce RTX 4090 GPUs and 10 local runs (five pairs) with computer-use agents powered by two cloud model families. We measure strictly collision-free retrieval (StrictCF) using exact triangle-mesh checks with FCL. With partial point clouds and no ground-truth grasps, the best open-source modular pipeline, GraspGen + VAMP RRT-Connect, solves 21.2% of tasks (11/52). Given oracle g...

</details>

<details>
<summary>Share</summary>

```
Where Does Cluttered Manipulation Stand? A Six-Paradigm SOTA Audit on FetchBench++

How reliably can robots retrieve objects from cluttered shelves, drawers, and deep bins without collisions?

arXiv: https://arxiv.org/abs/2612.25782
Project page: https://irmvlab.github.io/fetchbench-leaderboard/
Code: https://github.com/IRMVLab/fetchbench-protocol

#VLA #robotics
```

</details>

---

### [SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](https://arxiv.org/abs/2612.29342)

**Authors:** Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang, Yintianrun Zhang et al. (6 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in abstract; project page; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29342) | [PDF](https://arxiv.org/pdf/2612.29342) | [Project Page](https://dagroup-pku.github.io/SwiftWAM/) | [Code](https://github.com/DAGroup-PKU/SwiftWAM)

<details>
<summary>Abstract</summary>

While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference latency that hinders high-frequency closed-loop control on consumer GPUs. To find the most efficient form of a WAM, we present SwiftWAM (and its low-latency asynchronous variant SwiftWAM-Async), a minimal latent flow-matching WAM trained from scratch on frozen compact visual features. At each step, SwiftWAM advances d...

</details>

<details>
<summary>Share</summary>

```
SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation

While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution.

arXiv: https://arxiv.org/abs/2612.29342
Project page: https://dagroup-pku.github.io/SwiftWAM/
Code: https://github.com/DAGroup-PKU/SwiftWAM

#VLA #robotics
```

</details>

---

### [DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising](https://arxiv.org/abs/2612.29037)

**Authors:** Yuanhao Guo, Junhao Tan, Hejun Zhang, Boxuan Dong, Bin Xiao et al. (8 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29037) | [PDF](https://arxiv.org/pdf/2612.29037) | [Code](https://github.com/iPPLab/DirectAct)

<details>
<summary>Abstract</summary>

Flow-matching action experts in world action models (WAMs) and vision-language-action models (VLAs) typically generate action chunks through iterative denoising. Can direct prediction reduce computation while preserving control performance? We introduce DirectAct, a deterministic approach that preserves the architecture of both the conditioning backbone and the action expert. We set the projected action content embeddings to zero and directly supervise the full action chunk using robot demonstrations. DirectAct requires a single forward pass, with no noise sampling, velocity integration, or te...

</details>

<details>
<summary>Share</summary>

```
DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising

Flow-matching action experts in world action models (WAMs) and vision-language-action models (VLAs) typically generate action chunks through iterative denoising.

arXiv: https://arxiv.org/abs/2612.29037
Code: https://github.com/iPPLab/DirectAct

#VLA #robotics
```

</details>

---

### [GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation](https://arxiv.org/abs/2612.26856)

**Authors:** GigaBrain Team, Angen Ye, Guan Huang, Hengyu Zhong, Kai Liu et al. (14 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in abstract; project page; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.26856) | [PDF](https://arxiv.org/pdf/2612.26856) | [Project Page](https://gigaai.cc/blog/gigabrain-r0) | [Code](https://github.com/open-gigaai/giga-brain-r0)

<details>
<summary>Abstract</summary>

Precise robotic manipulation requires adapting learned skills to the poses, contacts, and execution errors encountered in deployment. We present GigaBrain-R0, a flexible and effective online reinforcement learning framework for precise robotic manipulation that supports both Human-in-the-Loop (HIL) and Agent-in-the-Loop (AIL), with AIL enabling Recursive Self-Improvement (RSI). For robotic RSI, we use a fixed GPT-6 Astra supervisor to assess task outcomes, reset the scene and robot arm, and handle unexpected states, enabling continuous experience collection and autonomous evolution. GigaBrain-...

</details>

<details>
<summary>Share</summary>

```
GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation

Precise robotic manipulation requires adapting learned skills to the poses, contacts, and execution errors encountered in deployment.

arXiv: https://arxiv.org/abs/2612.26856
Project page: https://gigaai.cc/blog/gigabrain-r0
Code: https://github.com/open-gigaai/giga-brain-r0

#VLA #robotics
```

</details>

---

### [Demonstration-Free VLA Adaptation by Inferring Actions from Task-Agnostic Probing](https://arxiv.org/abs/2612.25949)

**Authors:** Donghyun Shin, Jimin Ryu, Byeonghwi Kim, Yejun Kim, Seongwon Cho et al. (6 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.25949) | [PDF](https://arxiv.org/pdf/2612.25949) | [Project Page](https://donghyun1228.github.io/projects/probe/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies degrade under different deployment configurations such as repositioned cameras or reoriented robot bases even when tasks remain unchanged. Adapting to new configurations often requires new demonstrations. Some demonstration-free methods instead train auxiliary predictors that adapt the policy's representations while leaving the task action expert unchanged. To address these, we propose Probing-Based Environment Adaptation for VLAs (ProBE), which combines policy-based inverse dynamics learning from task-agnostic probing with task-preserving layer regulariza...

</details>

<details>
<summary>Share</summary>

```
Demonstration-Free VLA Adaptation by Inferring Actions from Task-Agnostic Probing

Vision-language-action (VLA) policies degrade under different deployment configurations such as repositioned cameras or reoriented robot bases even when tasks remain unchanged.

arXiv: https://arxiv.org/abs/2612.25949
Project page: https://donghyun1228.github.io/projects/probe/

#VLA #robotics
```

</details>

---

### [What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models](https://arxiv.org/abs/2612.23105)

**Authors:** Shuai Liu, Jiawei Gu, Li Siyao, Lingdong Kong, Jingkang Yang et al. (6 authors)

**Published:** 2026-12-14 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.23105) | [PDF](https://arxiv.org/pdf/2612.23105) | [Project Page](https://choiszt.github.io/context-for-vla)

<details>
<summary>Abstract</summary>

In agentic robotic systems, a vision-language model (VLM) planner can call a vision-language-action (VLA) model as a tool to execute instructions. This division of labor raises a natural question: what should the VLM tell the VLA? Existing work shows that added text can help, but bundles text cues, phrasings, and training recipes together without isolating what actually matters. To uncover the properties of context conditioning in VLAs, we decompose context into four levels (perception, knowledge, memory, and prediction) and vary one factor at a time across six VLA families and three benchmark...

</details>

<details>
<summary>Share</summary>

```
What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models

In agentic robotic systems, a vision-language model (VLM) planner can call a vision-language-action (VLA) model as a tool to execute instructions.

arXiv: https://arxiv.org/abs/2612.23105
Project page: https://choiszt.github.io/context-for-vla

#VLA #robotics
```

</details>

---

### [ForceLab: A Benchmark for Exploring Force Integration in Contact-Rich Manipulation](https://arxiv.org/abs/2612.28978)

**Authors:** Linqi Han, Yifu Yuan, Yaoting Huang, Shuoheng Zhang, Xianze Yao et al. (11 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.28978) | [PDF](https://arxiv.org/pdf/2612.28978) | [Code](https://github.com/Linqi-Han/ForceLab)

<details>
<summary>Abstract</summary>

Force/torque feedback complements vision and helps robots regulate contact in manipulation. Yet varying observation and control settings across studies hinder comparing policy force integration. We introduce ForceLab, an eight-task simulation benchmark spanning stable holding, contact sensing and regulation, constrained assembly, and sustained sliding contact. It unifies visual, force/torque, and action interfaces with matched demonstrations, training budgets, and evaluation. We compare force encoding and fusion architectures and study the role of force history. On four representative tasks, f...

</details>

<details>
<summary>Share</summary>

```
ForceLab: A Benchmark for Exploring Force Integration in Contact-Rich Manipulation

Force/torque feedback complements vision and helps robots regulate contact in manipulation.

arXiv: https://arxiv.org/abs/2612.28978
Code: https://github.com/Linqi-Han/ForceLab

#VLA #robotics
```

</details>

---

### [COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks](https://arxiv.org/abs/2612.27404)

**Authors:** Jin Hyeon Kim, Seonghu Jeon, Hyunkoo Lee, Tongmin Kim, Junsu Kim et al. (23 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.27404) | [PDF](https://arxiv.org/pdf/2612.27404) | [Project Page](https://worv-ai.github.io/COOK-E/)

<details>
<summary>Abstract</summary>

Are current embodied policies ready to collaborate with real humans? While reliable human-robot collaboration (HRC) requires the joint evaluation of robot manipulation, planning, communication, and latency, existing benchmarks typically evaluate these capabilities in human-free environments, with scripted partners, or in simplified setups, and they neglect inference latency. Consequently, the ability of current embodied policies to collaborate with humans in practice remains unclear. We introduce COOK-E (COllaborative Open Kitchen-Evaluation), an HRC benchmark comprising five long-horizon kitc...

</details>

<details>
<summary>Share</summary>

```
COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks

Are current embodied policies ready to collaborate with real humans?

arXiv: https://arxiv.org/abs/2612.27404
Project page: https://worv-ai.github.io/COOK-E/

#VLA #robotics
```

</details>

---

### [Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation](https://arxiv.org/abs/2612.26675)

**Authors:** Zhonghao Yan, Hao Chen, Nuowei Han, Di Wu, Xuheng Zhang et al. (8 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.26675) | [PDF](https://arxiv.org/pdf/2612.26675) | [Project Page](https://zzzyzh.github.io/reopd.github.io/)

<details>
<summary>Abstract</summary>

In vision-language-action (VLA) post-training, reinforcement learning (RL) with sparse rewards can penalize valid intermediate actions in failed trajectories, slowing early convergence. On-policy distillation (OPD) provides dense teacher guidance but does not directly optimize task success and can constrain later improvements. We propose Reinforced On-Policy Distillation (ReOPD), which dynamically shifts priority from teacher guidance to environmental feedback and retains secondary credits only when they favor the same policy update direction as the leading signal. This supports rapid initial...

</details>

<details>
<summary>Share</summary>

```
Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation

In vision-language-action (VLA) post-training, reinforcement learning (RL) with sparse rewards can penalize valid intermediate actions in failed trajectories, slowing early convergence.

arXiv: https://arxiv.org/abs/2612.26675
Project page: https://zzzyzh.github.io/reopd.github.io/

#VLA #robotics
```

</details>

---

### [LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving](https://arxiv.org/abs/2612.25945)

**Authors:** Jinhyung Kim, Dowon Kim, Jung Min Lee, Gunhee Lee, Hyunmin Lee et al. (8 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.25945) | [PDF](https://arxiv.org/pdf/2612.25945)

<details>
<summary>Abstract</summary>

In real-world robot deployment, objects are often in motion and the same task repeats, so a policy must act on targets that move. Existing tabletop benchmarks for vision-language-action models mostly run in worlds that hold still. We present LIBERO-Belt, a simulated benchmark that extends LIBERO along two time axes to measure where current models stand. Objects, or their goal container, ride a conveyor belt at controlled speeds, and multi-instance scenes demand repeated cycles under an instruction that does not state the count. Every policy runs as an asynchronous server and is charged its mea...

</details>

<details>
<summary>Share</summary>

```
LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving

In real-world robot deployment, objects are often in motion and the same task repeats, so a policy must act on targets that move.

arXiv: https://arxiv.org/abs/2612.25945

#VLA #robotics
```

</details>

---

### [ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation](https://arxiv.org/abs/2612.25728)

**Authors:** Litao Liu, Qi Zhang, Sixu Lin, Yunpeng Qing, Haoran Zhang et al. (9 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.25728) | [PDF](https://arxiv.org/pdf/2612.25728) | [Project Page](https://ru-arcl.github.io/ADAPT-M/)

<details>
<summary>Abstract</summary>

Conditional variational autoencoder (CVAE) action heads enable single-pass continuous action generation, but have largely been replaced in recent vision-language-action (VLA) systems by diffusion, flow-matching, or discrete-token heads. ACT-style CVAE heads deploy a fixed, observation-independent latent prior, creating a train-inference mismatch. We propose ADAPT-M, a CVAE action head with an adaptive prior that predicts latent statistics from deployable observations. For a fixed posterior and decoder, the expected posterior-prior Kullback-Leibler (KL) divergence splits into an irreducible con...

</details>

<details>
<summary>Share</summary>

```
ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation

Conditional variational autoencoder (CVAE) action heads enable single-pass continuous action generation, but have largely been replaced in recent vision-language-action (VLA) systems by diffusion, flow-matching, or di...

arXiv: https://arxiv.org/abs/2612.25728
Project page: https://ru-arcl.github.io/ADAPT-M/

#VLA #robotics
```

</details>

---

### [Knowing Where to Go: Generalizing Mobile Manipulation to Unseen Environments from a Single Video](https://arxiv.org/abs/2612.24470)

**Authors:** Albert Wilcox, Carl Brander, Isar Meijer, Animesh Garg, Marc Pollefeys et al. (6 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.24470) | [PDF](https://arxiv.org/pdf/2612.24470) | [Project Page](https://pairlab.github.io/know-where-to-go)

<details>
<summary>Abstract</summary>

A key limitation of current vision-language-action models (VLAs) for mobile manipulation is that even policies that reliably perform a task in familiar environments often fail to generalize to unseen multi-room layouts. We find that providing these policies with oracle spatial guidance largely prevents this degradation. Motivated by this observation, we propose a hierarchical approach in which a high-level policy infers spatial guidance from a single video tour of an unfamiliar environment, enabling a frozen VLA to reuse its navigation and manipulation skills in new layouts. Specifically, we s...

</details>

<details>
<summary>Share</summary>

```
Knowing Where to Go: Generalizing Mobile Manipulation to Unseen Environments from a Single Video

A key limitation of current vision-language-action models (VLAs) for mobile manipulation is that even policies that reliably perform a task in familiar environments often fail to generalize to unseen multi-room layouts.

arXiv: https://arxiv.org/abs/2612.24470
Project page: https://pairlab.github.io/know-where-to-go

#VLA #robotics
```

</details>

---

### [Realtime-VLA TURBO: Unlocking Faster-than-Demonstration Execution Without Retraining](https://arxiv.org/abs/2612.24127)

**Authors:** Silong Zhang, Wenyi Tan, Tiancai Wang, Yucheng Zhao

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.24127) | [PDF](https://arxiv.org/pdf/2612.24127) | [Project Page](https://dexmal.github.io/realtime-vla-turbo/)

<details>
<summary>Abstract</summary>

Faster inference alone does not guarantee faster task completion on real robots. We present Realtime-VLA TURBO, a systems framework that accelerates the physical execution of vision-language-action (VLA) policies without speed-specific training. Specifically, TURBO stabilizes visual observations across speeds via fixed exposure and dense sampling, adapts chunk pacing from demonstration motion statistics without altering waypoint positions or order, and tracks timed references with feedforward control. On a real-world three-pen pick-and-place task, TURBO completed all 30 trials (100% success) i...

</details>

<details>
<summary>Share</summary>

```
Realtime-VLA TURBO: Unlocking Faster-than-Demonstration Execution Without Retraining

Faster inference alone does not guarantee faster task completion on real robots.

arXiv: https://arxiv.org/abs/2612.24127
Project page: https://dexmal.github.io/realtime-vla-turbo/

#VLA #robotics
```

</details>

---

### [STAR: Stratified Invariance and Action Refinement Empower Tiny Policies to Rival Billion-Parameter VLAs](https://arxiv.org/abs/2612.23995)

**Authors:** Yukun Zuo, Xinyuan Yuan, Wandong Zhang, Kailun Yang, Zhao Chen et al. (6 authors)

**Published:** 2026-12-15 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.23995) | [PDF](https://arxiv.org/pdf/2612.23995) | [Project Page](https://hnu-zlab.github.io/STAR/)

<details>
<summary>Abstract</summary>

Billion-parameter vision-language-action (VLA) models demand server GPUs yet degrade under visual shifts, while sub-million-parameter policies fail under appearance changes despite distillation, and augmentation leaves intra-group collapse and action drift unresolved. We present STAR (STratified invariance and Action Refinement), learning robustness from clean demonstrations alone by using each clean view to teach its online-corrupted copy. Stratified Invariance Distillation (SID) aligns clean and corrupted pre-fusion features with task-camera-stratified variance and covariance penalties to pr...

</details>

<details>
<summary>Share</summary>

```
STAR: Stratified Invariance and Action Refinement Empower Tiny Policies to Rival Billion-Parameter VLAs

Billion-parameter vision-language-action (VLA) models demand server GPUs yet degrade under visual shifts, while sub-million-parameter policies fail under appearance changes despite distillation, and augmentation leave...

arXiv: https://arxiv.org/abs/2612.23995
Project page: https://hnu-zlab.github.io/STAR/

#VLA #robotics
```

</details>

---

### [SIFT-VLA: Attention-Map-Free Relevance-Diversity Pruning for FlashAttention-Compatible Vision-Language-Action Inference](https://arxiv.org/abs/2612.23894)

**Authors:** Woo-Jin Wang, Eun-Sol Park, Seong-Jun Kim, Su-Min Kim, Yong-Goo Shin

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.23894) | [PDF](https://arxiv.org/pdf/2612.23894) | [Code](https://github.com/KU-AIVS/SIFT-VLA)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models incur substantial inference cost from repeatedly processing dense visual-token sequences during closed-loop control. Visual-token pruning reduces this burden by removing redundant tokens before subsequent processing, yet many task-aware methods rely on explicit attention maps to determine which tokens should be retained. Accessing these maps can require their materialization during inference, limiting compatibility with implementations such as FlashAttention. This tension motivates task-aware token selection that does not depend on explicit attention-map ext...

</details>

<details>
<summary>Share</summary>

```
SIFT-VLA: Attention-Map-Free Relevance-Diversity Pruning for FlashAttention-Compatible Vision-Language-Action Inference

Vision-language-action (VLA) models incur substantial inference cost from repeatedly processing dense visual-token sequences during closed-loop control.

arXiv: https://arxiv.org/abs/2612.23894
Code: https://github.com/KU-AIVS/SIFT-VLA

#VLA #robotics
```

</details>

---

### [Can an Optimizer Agent Replace a Learning-Rate Sweep? A Diagnostic Study of Agent-in-the-Loop Optimization for VLA Post-Training](https://arxiv.org/abs/2612.22083)

**Authors:** Zirui Li, Ziwei Liu, Chen Lv

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.22083) | [PDF](https://arxiv.org/pdf/2612.22083) | [Code](https://github.com/lzrbit/opal-vla-study)

<details>
<summary>Abstract</summary>

Agent-in-the-loop optimizers let a coding agent rewrite the optimizer while a model trains, and have been reported to match or improve on fixed recipes not tuned for the target setting when models are trained from scratch. We ask whether this carries over to vision-language-action (VLA) post-training, where runs are short, the model is pretrained, and the goal is closed-loop task success. We fine-tune $π_{0.5}$ with LoRA for 6,000 updates on the four LIBERO suites using the official, unmodified OPAL package, and evaluate every run on the same 500 paired episodes per suite. Started from a defau...

</details>

<details>
<summary>Share</summary>

```
Can an Optimizer Agent Replace a Learning-Rate Sweep? A Diagnostic Study of Agent-in-the-Loop Optimization for VLA Post-Training

Agent-in-the-loop optimizers let a coding agent rewrite the optimizer while a model trains, and have been reported to match or improve on fixed recipes not tuned for the target setting when models are trained from scr...

arXiv: https://arxiv.org/abs/2612.22083
Code: https://github.com/lzrbit/opal-vla-study

#VLA #robotics
```

</details>

---

### [Beyond Force History: Coupled Force-Displacement Encoding and Active Probing for Contact-Rich VLAs](https://arxiv.org/abs/2612.21396)

**Authors:** Xuyu Fan, Jiaqi Fan, Jiarui Zhang, Xu Li, Yili Fu

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.21396) | [PDF](https://arxiv.org/pdf/2612.21396) | [Code](https://github.com/fanxuyu02/CoFD)

<details>
<summary>Abstract</summary>

Robots rely on force feedback for manipulation when contact is hard to observe. Yet policies interpreting force history in isolation overlook end-effector motion under load. Initial resistance buildup and end-travel jams can generate nearly identical short force trajectories despite requiring opposite actions. For a button-pressing robot, releasing before the click fails the press, while pushing a jammed button risks damaging the mechanism. To address this, we develop a vision-language-action (VLA) policy that relates the force a robot feels to the motion it achieves. Starting at contact onset...

</details>

<details>
<summary>Share</summary>

```
Beyond Force History: Coupled Force-Displacement Encoding and Active Probing for Contact-Rich VLAs

Robots rely on force feedback for manipulation when contact is hard to observe.

arXiv: https://arxiv.org/abs/2612.21396
Code: https://github.com/fanxuyu02/CoFD

#VLA #robotics
```

</details>

---

### [PLAMI: Efficient Robot Agents for Long-Horizon Manipulation](https://arxiv.org/abs/2612.19034)

**Authors:** Sara Pieri, Paul Pacaud, Josef Sivic, Shizhe Chen, Cordelia Schmid

**Published:** 2026-12-11 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.19034) | [PDF](https://arxiv.org/pdf/2612.19034) | [Project Page](https://www.di.ens.fr/willow/research/plami/)

<details>
<summary>Abstract</summary>

Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery. General-purpose agents offer complementary reasoning and adaptation capabilities, yet direct robot control incurs substantial inference overhead. Combining these approaches requires an effective interface for coordinating execution, feedback, and recovery. We introduce PLAMI, an agentic framework that PLAns, Monitors, and Intervenes with a frozen VLA policy. It delegates subtasks to the policy and constructs structured execution reports and compact visual s...

</details>

<details>
<summary>Share</summary>

```
PLAMI: Efficient Robot Agents for Long-Horizon Manipulation

Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery.

arXiv: https://arxiv.org/abs/2612.19034
Project page: https://www.di.ens.fr/willow/research/plami/

#VLA #robotics
```

</details>

---

### [SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation](https://arxiv.org/abs/2612.28667)

**Authors:** Nilay Kushawaha, Carlo Alessi, Satvik Sharma, Lorenzo Natale, Egidio Falotico et al. (6 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.28667) | [PDF](https://arxiv.org/pdf/2612.28667)

<details>
<summary>Abstract</summary>

Control and manipulation with soft robots remain challenging because their complex deformations are difficult to model, and mechanically transparent proprioceptive sensors are difficult to integrate. To address these challenges, we intro- duce SOFT-VLA, a compact multimodal policy that predicts sequences of pneumatic pressure changes from visual obser- vations, task-specific goals, and previous pressure commands. The framework requires no proprioceptive feedback, physical markers, embedded sensors, or explicit robot model. We train and evaluate SOFT-VLA in MuJoCo using a two-module AM I- Suppo...

</details>

<details>
<summary>Share</summary>

```
SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation

Control and manipulation with soft robots remain challenging because their complex deformations are difficult to model, and mechanically transparent proprioceptive sensors are difficult to integrate.

arXiv: https://arxiv.org/abs/2612.28667

#VLA #robotics
```

</details>

---

### [Graph2Act-VLA: Enhancing Long-Horizon Manipulation with Object-Centric Graph Representations of Stage Goals](https://arxiv.org/abs/2612.28606)

**Authors:** Shuai Shao, Yao Li, Chenxi Li, Yuxuan Xiao, WeiKai Shi et al. (6 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.28606) | [PDF](https://arxiv.org/pdf/2612.28606)

<details>
<summary>Abstract</summary>

Recent Vision-Language-Action (VLA) models have explored intermediate subgoal representations to guide action generation in long-horizon manipulation. However, existing representations face a fundamental trade-off: semantic subtasks provide concise task descriptions but lack explicit object-state and spatial constraints at the subgoal stage, whereas subgoal images capture complete target object configurations but introduce task-irrelevant background information. To address these limitations, we propose Graph2Act-VLA, a VLA model that learns object-centric stage goals to guide coarse-to-fine ac...

</details>

<details>
<summary>Share</summary>

```
Graph2Act-VLA: Enhancing Long-Horizon Manipulation with Object-Centric Graph Representations of Stage Goals

Recent Vision-Language-Action (VLA) models have explored intermediate subgoal representations to guide action generation in long-horizon manipulation.

arXiv: https://arxiv.org/abs/2612.28606

#VLA #robotics
```

</details>

---

### [One Space, Dynamically Many Detectors: OOD and Few-Shot Detection of Adversarial Inputs to VLA Policies, Toward Self-Evolving Robot Defenses](https://arxiv.org/abs/2612.28459)

**Authors:** Jonathan Brokman, Sindhu Padakandla, Roman Vainshtein

**Published:** 2026-12-17 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.28459) | [PDF](https://arxiv.org/pdf/2612.28459)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies are vulnerable to adversarial patches, pixel perturbations, malicious instructions, and backdoor triggers. Attacks arising mid-execution are particularly dangerous, as they can induce irreversible physical damage. Existing defences face a trade-off: out-of-distribution (OOD) detectors can identify unseen threats, while supervised detectors recognise known attacks but require labelled data, maintenance, and deployment delays. We propose a unified detection framework operating in the policy's internal activation space, enabling immediate adaptation to newly...

</details>

<details>
<summary>Share</summary>

```
One Space, Dynamically Many Detectors: OOD and Few-Shot Detection of Adversarial Inputs to VLA Policies, Toward Self-Evolving Robot Defenses

Vision-language-action (VLA) policies are vulnerable to adversarial patches, pixel perturbations, malicious instructions, and backdoor triggers.

arXiv: https://arxiv.org/abs/2612.28459

#VLA #robotics
```

</details>

---

### [KART: Key-Value Adapter for Rig Transfer to Generalize a Driving VLA Across Vehicle Platforms](https://arxiv.org/abs/2612.28003)

**Authors:** HyunSeo Jang, Seung-Hyun Kong

**Published:** 2026-12-17 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.28003) | [PDF](https://arxiv.org/pdf/2612.28003)

<details>
<summary>Abstract</summary>

A vision-language-action driving model on another vehicle observes the road through a different camera rig. This study investigated how much the released Alpamayo 2 Edge degrades in closed loop when only the camera rig changes, and whether it can be adapted without target-vehicle recordings. At the reported inference latency, its scene score on validation scenes decreased from 0.953 (passenger-vehicle rig) to 0.775 (truck rig) and 0.698 (bus rig). Neither image reprojection nor supervised fine-tuning improved closed-loop driving. KART, a key-value adapter for rig transfer, adds a low-rank corr...

</details>

<details>
<summary>Share</summary>

```
KART: Key-Value Adapter for Rig Transfer to Generalize a Driving VLA Across Vehicle Platforms

A vision-language-action driving model on another vehicle observes the road through a different camera rig.

arXiv: https://arxiv.org/abs/2612.28003

#VLA #robotics
```

</details>

---

### [Outcome or Process? Rethinking Supervision for Flow-Matching VLA Policies](https://arxiv.org/abs/2612.27871)

**Authors:** Zesen Wang, Ruixiao Zhu, Wei Chen, Ruihao Xiao, Xinhai Sun

**Published:** 2026-12-17 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.27871) | [PDF](https://arxiv.org/pdf/2612.27871)

<details>
<summary>Abstract</summary>

Flow-matching vision-language-action (VLA) policies generate actions through a solver trajectory, repeatedly evaluating a conditional velocity field at its intermediate states. This raises a fundamental question for policy distillation: should a student imitate a sampled teacher action, or the field that generates it? Distilling the teacher's final action chunk yields conditional flow-matching targets, but a single action chunk does not uniquely specify the teacher's local field or its intermediate computation. We study this choice with Path-wise Velocity Distillation (PVD), which regresses th...

</details>

<details>
<summary>Share</summary>

```
Outcome or Process? Rethinking Supervision for Flow-Matching VLA Policies

Flow-matching vision-language-action (VLA) policies generate actions through a solver trajectory, repeatedly evaluating a conditional velocity field at its intermediate states.

arXiv: https://arxiv.org/abs/2612.27871

#VLA #robotics
```

</details>

---

### [ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation](https://arxiv.org/abs/2612.27334)

**Authors:** Naman Shah, Yejin Kim, Rohun Tripathi, Sumeet Batra, Xinyu Zhang et al. (28 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.27334) | [PDF](https://arxiv.org/pdf/2612.27334)

<details>
<summary>Abstract</summary>

Evidence on how well robot foundation models generalize, or why they fail, is often inconclusive. Real-world evaluations rarely vary camera viewpoints, object layouts, or task structure independently, and the training data of most large robot models is not available for auditing. Simulation benchmarks are reproducible, but they rarely provide large-scale training data or control over how that data is generated. This paper presents ToyBlocks, a simulation framework for contact-rich and non-prehensile manipulation of semantically annotated blocks, in which one symbolic task specification drives...

</details>

<details>
<summary>Share</summary>

```
ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation

Evidence on how well robot foundation models generalize, or why they fail, is often inconclusive.

arXiv: https://arxiv.org/abs/2612.27334

#VLA #robotics
```

</details>

---

### [Kernel-Guided Optimal Transport for Visual Token Compression in Vision-Language-Action Policies](https://arxiv.org/abs/2612.26459)

**Authors:** Haoyuan Guan, Yue Cao, Haojia Gao, Guanqiu Guo, Bokui Chen et al. (7 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.26459) | [PDF](https://arxiv.org/pdf/2612.26459)

<details>
<summary>Abstract</summary>

Vision-language-action policies process long visual sequences each time they predict a new action chunk. Many tokens describe the same surface and add to prediction cost, while a few patches carry distinct cues about the end effector or target. We propose KGOT-VLA, a training-free method that compresses visual tokens at the input to a frozen policy's language backbone. It probes current visual features with time-aligned action queries from the last prediction adopted by the controller. A joint affinity kernel combines visual similarity and query responses to select complementary anchors and gu...

</details>

<details>
<summary>Share</summary>

```
Kernel-Guided Optimal Transport for Visual Token Compression in Vision-Language-Action Policies

Vision-language-action policies process long visual sequences each time they predict a new action chunk.

arXiv: https://arxiv.org/abs/2612.26459

#VLA #robotics
```

</details>

---

### [Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs](https://arxiv.org/abs/2612.25825)

**Authors:** Yusei Koen, Taiki Miyanishi, Yuta Oshima, Shu Morikuni, Daichi Azuma et al. (7 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.25825) | [PDF](https://arxiv.org/pdf/2612.25825)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models perform strongly across diverse language-conditioned manipulation tasks but remain sensitive to camera viewpoint changes. Recent 3D-aware augmentation methods address this challenge by generating observations from novel viewpoints through learned view synthesis or 3D reconstruction. However, generating these views is computationally expensive and requires additional pretrained models. To address these limitations, we propose SHARP (Simple Homography Augmentation for Robust Policies), a lightweight view-augmentation method that improves VLA robustness to unse...

</details>

<details>
<summary>Share</summary>

```
Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs

Vision-Language-Action (VLA) models perform strongly across diverse language-conditioned manipulation tasks but remain sensitive to camera viewpoint changes.

arXiv: https://arxiv.org/abs/2612.25825

#VLA #robotics
```

</details>

---

### [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](https://arxiv.org/abs/2612.24999)

**Authors:** Yunsong Zhou, Kailin Li, Xiaosong Jia, Xuekun Jiang, Hangxu Liu et al. (26 authors)

**Published:** 2026-12-15 (updated 2026-12-17) | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.24999) | [PDF](https://arxiv.org/pdf/2612.24999) | [Project Page](https://sage-physicalai.github.io/dexmanip_survey.github.io/)

<details>
<summary>Abstract</summary>

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and exis...

</details>

<details>
<summary>Share</summary>

```
Hierarchical Policy Learning for Dexterous Manipulation: Status and Future

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embod...

arXiv: https://arxiv.org/abs/2612.24999
Project page: https://sage-physicalai.github.io/dexmanip_survey.github.io/

#VLA #robotics
```

</details>

---

### [Camera is All You Need: Teaching VLA Contact-rich Manipulation without Force Sensors](https://arxiv.org/abs/2612.24864)

**Authors:** Wenrui Xie, Ziyu Wan, Jialong Li, Davide Tateo, Maj Stenmark et al. (7 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.24864) | [PDF](https://arxiv.org/pdf/2612.24864)

<details>
<summary>Abstract</summary>

Vision-language-action models (VLAs) have become remarkably capable at visually guided manipulation, yet they still struggle with contact-rich tasks such as insertion and pressing, which depend on how hard the robot presses as well as where it moves. The usual remedy is to add force/torque sensors or tactile skins and feed their readings to the policy, adding cost and hardware. We argue that the force is already in the demonstrations. On a compliant arm, pressing means commanding a position the arm cannot reach, so the demonstrations record a small contact offset between the commanded and the...

</details>

<details>
<summary>Share</summary>

```
Camera is All You Need: Teaching VLA Contact-rich Manipulation without Force Sensors

Vision-language-action models (VLAs) have become remarkably capable at visually guided manipulation, yet they still struggle with contact-rich tasks such as insertion and pressing, which depend on how hard the robot p...

arXiv: https://arxiv.org/abs/2612.24864

#VLA #robotics
```

</details>

---

### [PHASE: History-Aware Perception for Memory-Dependent Robot Manipulation](https://arxiv.org/abs/2612.24579)

**Authors:** Zhiwei Yang, Qingda Hu, Wanruo Zhang, Bingqian Wu, Shanshuai Yuan et al. (12 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.24579) | [PDF](https://arxiv.org/pdf/2612.24579) | [Project Page](https://phase-policy.github.io/)

<details>
<summary>Abstract</summary>

In memory-dependent manipulation, the same view can arise at different stages of a task and call for different actions, which vision-language-action (VLA) policies acting on the present observation cannot tell apart. Inspired by one-shot perceptual learning in humans, where a single glimpse of a clear image reshapes how visual cortex represents an ambiguous one, we present PHASE (Perception with History-Aware State Encoding), which treats memory as a context of perception rather than as extra content for a planner or action model. A frozen auxiliary encoder writes the past once into a compact...

</details>

<details>
<summary>Share</summary>

```
PHASE: History-Aware Perception for Memory-Dependent Robot Manipulation

In memory-dependent manipulation, the same view can arise at different stages of a task and call for different actions, which vision-language-action (VLA) policies acting on the present observation cannot tell apart.

arXiv: https://arxiv.org/abs/2612.24579
Project page: https://phase-policy.github.io/

#VLA #robotics
```

</details>

---

### [Agent-Guided Ensemble Planning: nuReasoning Challenge 2026 1st Place Solution](https://arxiv.org/abs/2612.24279)

**Authors:** Weicheng Zheng, Qiao Sun, Bin Zhang, Baoyun Wang, Wenbo Wang et al. (8 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.24279) | [PDF](https://arxiv.org/pdf/2612.24279) | [Code](https://github.com/Tsinghua-MARS-Lab/AgenticDrive)

<details>
<summary>Abstract</summary>

Autonomous driving is multimodal, and modern end-to-end planners, including vision-language-action (VLA) models that write plans as text, output trajectory distributions; yet a vehicle executes one plan, so the core problem is extracting the best one. Pointwise averaging is the natural start: the mean minimizes expected squared error, and averaging across diverse models cancels errors that extra samples from one model cannot. When samples split into distinct maneuvers, such as turning left or right, however, the mean is an unsafe compromise. A coding agent with tools judges such scenes well bu...

</details>

<details>
<summary>Share</summary>

```
Agent-Guided Ensemble Planning: nuReasoning Challenge 2026 1st Place Solution

Autonomous driving is multimodal, and modern end-to-end planners, including vision-language-action (VLA) models that write plans as text, output trajectory distributions; yet a vehicle executes one plan, so the core p...

arXiv: https://arxiv.org/abs/2612.24279
Code: https://github.com/Tsinghua-MARS-Lab/AgenticDrive

#VLA #robotics
```

</details>

---

### [KA-VLA: A Kinematics-Aware Vision-Language-Action Model for Cross-Embodiment Transfer](https://arxiv.org/abs/2612.22208)

**Authors:** Bing Huang, Xin Deng, Liulong Ma, Yunfan Fu, Bo Li et al. (7 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.22208) | [PDF](https://arxiv.org/pdf/2612.22208)

<details>
<summary>Abstract</summary>

Learning from diverse robot embodiments requires VLA models to capture both shared manipulation skills and embodiment-specific kinematics, making effective representations of robot structure important for policy learning and cross-embodiment generalization. We propose KA-VLA, a kinematics-aware vision-language-action model that explicitly conditions action generation on robot morphology. At its core is a structure encoder that uses the Product-of-Exponentials (POE) formulation to encode diverse robot kinematics in a shared latent space. Pretrained on synthetic embodiments with forward and inve...

</details>

<details>
<summary>Share</summary>

```
KA-VLA: A Kinematics-Aware Vision-Language-Action Model for Cross-Embodiment Transfer

Learning from diverse robot embodiments requires VLA models to capture both shared manipulation skills and embodiment-specific kinematics, making effective representations of robot structure important for policy learn...

arXiv: https://arxiv.org/abs/2612.22208

#VLA #robotics
```

</details>

---

### [ActAlign: Action-Aware Representation Alignment for Generalizable Vision-Language-Action Models](https://arxiv.org/abs/2612.21677)

**Authors:** Yiyuan Yang, Guodong Long, Xiangpeng Yang, Dikai Liu, Qinghua Lu et al. (6 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.21677) | [PDF](https://arxiv.org/pdf/2612.21677)

<details>
<summary>Abstract</summary>

Inspired by the success of vision-language models (VLMs), vision-language-action models (VLAs) have been proposed to extend pretrained VLMs to embodied decision-making with action prediction heads by training on robot data. However, generalization remains a key challenge for VLAs, particularly under out-of-domain distribution shifts. Existing methods mainly exploit the inherited visual-language understanding ability of VLMs for object- or semantic-level generalization, but often struggle with action-related generalization, such as variations in robot initial states and camera views. We attribu...

</details>

<details>
<summary>Share</summary>

```
ActAlign: Action-Aware Representation Alignment for Generalizable Vision-Language-Action Models

Inspired by the success of vision-language models (VLMs), vision-language-action models (VLAs) have been proposed to extend pretrained VLMs to embodied decision-making with action prediction heads by training on robot...

arXiv: https://arxiv.org/abs/2612.21677

#VLA #robotics
```

</details>

---

### [Turning Actions Against Policies: Adversarial 3D Objects for Vision-Language-Action Models](https://arxiv.org/abs/2612.21649)

**Authors:** Wenxuan Wang, Wenhao He, Congqi Cao, Xuelin Qian

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.21649) | [PDF](https://arxiv.org/pdf/2612.21649)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models couple visual perception with robotic control, making their actions vulnerable to adversarial changes in workspace appearance. We study adversarial 3D textures on a fixed carrier placed in the robot's workspace, where only the surface texture is optimized to disrupt closed-loop manipulation. This setting presents two challenges: maximizing action deviations does not necessarily produce opposing control decisions, while surrogate-rendered observations can introduce discrepancies in policy evaluation and native rendering lacks texture gradients. To specify exp...

</details>

<details>
<summary>Share</summary>

```
Turning Actions Against Policies: Adversarial 3D Objects for Vision-Language-Action Models

Vision-language-action (VLA) models couple visual perception with robotic control, making their actions vulnerable to adversarial changes in workspace appearance.

arXiv: https://arxiv.org/abs/2612.21649

#VLA #robotics
```

</details>

---

### [One Set, Every Step: Horizon-Resolved Token Pruning for Vision-Language-Action Models](https://arxiv.org/abs/2612.21026)

**Authors:** Jing Li, Hongyu Qu, Rongxing Ding, Xudong Wang, Lu Jin et al. (7 authors)

**Published:** 2026-12-13 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.21026) | [PDF](https://arxiv.org/pdf/2612.21026)

<details>
<summary>Abstract</summary>

Action-chunk vision-language-action (VLA) models predict multiple future actions per inference, yet dense visual tokens remain costly during closed-loop control. Existing pruning methods typically select a shared token set based on global or aggregate relevance, overlooking individual future steps. Our analysis shows that visual relevance is highly similar across nearby steps but becomes less similar as the step gap grows, while global rankings miss some step-specific high-relevance tokens. To address this gap, we introduce HorizonPrune, a training-free, horizon-resolved visual token pruning f...

</details>

<details>
<summary>Share</summary>

```
One Set, Every Step: Horizon-Resolved Token Pruning for Vision-Language-Action Models

Action-chunk vision-language-action (VLA) models predict multiple future actions per inference, yet dense visual tokens remain costly during closed-loop control.

arXiv: https://arxiv.org/abs/2612.21026

#VLA #robotics
```

</details>

---

### [Stage-Wise Deterministic Inference for Vision-Language-Action Models](https://arxiv.org/abs/2612.20552)

**Authors:** Zhenyuan Zhou, Ao Zhou, Shiju Zhao, Yihan Xiao, Maocheng Zuo et al. (9 authors)

**Published:** 2026-12-13 | **Categories:** cs.RO, cs.DC, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.20552) | [PDF](https://arxiv.org/pdf/2612.20552)

<details>
<summary>Abstract</summary>

Batched inference improves the efficiency of vision-language-action (VLA) models in shared serving, parallel evaluation, and policy-learning rollouts. However, changes in batch context can affect tensor shapes and kernel selection, altering the order of floating-point accumulation. Action outputs can therefore differ even when request inputs and sampling noise remain fixed, leading to divergent robot trajectories and changes in task outcomes. To address this reproducibility issue, we propose stage-wise deterministic inference (Stage). Stage groups and pads requests at independently selected fi...

</details>

<details>
<summary>Share</summary>

```
Stage-Wise Deterministic Inference for Vision-Language-Action Models

Batched inference improves the efficiency of vision-language-action (VLA) models in shared serving, parallel evaluation, and policy-learning rollouts.

arXiv: https://arxiv.org/abs/2612.20552

#VLA #robotics
```

</details>

---

### [Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data](https://arxiv.org/abs/2612.19892)

**Authors:** Renming Huang, Junxi Lai, Cewu Lu, Panpan Cai

**Published:** 2026-12-12 (updated 2026-12-16) | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.19892) | [PDF](https://arxiv.org/pdf/2612.19892) | [Project Page](https://renming-huang.github.io/EgoMINT/)

<details>
<summary>Abstract</summary>

Training a foundational vision-language-action (VLA) policy across robot demonstrations, human demonstrations, and unlabeled egocentric videos faces embodiment mismatch and asymmetric supervision. Under this heterogeneity, exact trajectories rarely transfer, whereas abstract behaviors do. To this end, we introduce Ego-MINT, trained on 11,128 h of heterogeneous robot and human data. Ego-MINT maps human hands to virtual parallel-jaw grippers, anchors actions in the initial head-camera frame, and encodes videos and actions into a shared coarse-to-fine behavior vocabulary via latent alignment and...

</details>

<details>
<summary>Share</summary>

```
Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data

Training a foundational vision-language-action (VLA) policy across robot demonstrations, human demonstrations, and unlabeled egocentric videos faces embodiment mismatch and asymmetric supervision.

arXiv: https://arxiv.org/abs/2612.19892
Project page: https://renming-huang.github.io/EgoMINT/

#VLA #robotics
```

</details>

---

### [IndoorUAV-v2: Benchmarking Indoor Vision-Language UAV Navigation at Larger Scale and Higher Fidelity](https://arxiv.org/abs/2612.20084)

**Authors:** Yu Liu, Bosijin Zhang, Hubert Lim, Xu Liu, Xida Liu et al. (7 authors)

**Published:** 2026-12-12 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.20084) | [PDF](https://arxiv.org/pdf/2612.20084) | [Project Page](https://valyentinee.github.io/IndoorUAV-v2/)

<details>
<summary>Abstract</summary>

Enabling UAVs to follow natural-language instructions and navigate safely through complex indoor environments remains a challenge. Although IndoorUAV provides an initial benchmark for indoor aerial vision-language navigation (VLN), its limited scene diversity and data scale, together with the absence of collision and aerodynamic modeling, restrict realistic training and evaluation. This paper introduces IndoorUAV-v2, a large-scale benchmark that combines diverse realistic indoor environments with physics-based flight simulation. Specifically, 10,000 indoor scenes are reconstructed using 2D Gau...

</details>

<details>
<summary>Share</summary>

```
IndoorUAV-v2: Benchmarking Indoor Vision-Language UAV Navigation at Larger Scale and Higher Fidelity

Enabling UAVs to follow natural-language instructions and navigate safely through complex indoor environments remains a challenge.

arXiv: https://arxiv.org/abs/2612.20084
Project page: https://valyentinee.github.io/IndoorUAV-v2/

#VLA #robotics
```

</details>

---

### [EASE: Guiding Vision-Language-Action Model Quantization with Execution-Aware Sensitivity](https://arxiv.org/abs/2612.19715)

**Authors:** Xingyu Liu, Xinqi Chen, Yipu Zhang, Jiawei Liang, Zhaohui Chen et al. (7 authors)

**Published:** 2026-12-12 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.19715) | [PDF](https://arxiv.org/pdf/2612.19715)

<details>
<summary>Abstract</summary>

Post-training quantization (PTQ) offers a practical way to reduce the deployment cost of vision-language-action (VLA) models. When uniform low precision cannot preserve control fidelity, mixed-precision PTQ relies on sensitivity estimation to identify which layers should retain higher precision. Existing sensitivity criteria mainly measure internal numerical distortion or action-level deviation, overlooking how quantization perturbations propagate through robot execution and affect downstream task performance. Consequently, these criteria can yield precision allocations that substantially degr...

</details>

<details>
<summary>Share</summary>

```
EASE: Guiding Vision-Language-Action Model Quantization with Execution-Aware Sensitivity

Post-training quantization (PTQ) offers a practical way to reduce the deployment cost of vision-language-action (VLA) models.

arXiv: https://arxiv.org/abs/2612.19715

#VLA #robotics
```

</details>

---

### [Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot](https://arxiv.org/abs/2612.18668)

**Authors:** Thinker Team, Peng Gao, Jichao Jiao, Wenhao Li, Chen Liao et al. (13 authors)

**Published:** 2026-12-11 (updated 2026-12-15) | **Categories:** cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.18668) | [PDF](https://arxiv.org/pdf/2612.18668) | [Project Page](https://thinkercosmos.ubtrobot.com/thinker-rsi/)

<details>
<summary>Abstract</summary>

Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned mo...

</details>

<details>
<summary>Share</summary>

```
Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot

Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience.

arXiv: https://arxiv.org/abs/2612.18668
Project page: https://thinkercosmos.ubtrobot.com/thinker-rsi/

#VLA #robotics
```

</details>

---

### [Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference](https://arxiv.org/abs/2612.28082)

**Authors:** Whoi Ree Ha, Tackgeun You, Hwasup Lim

**Published:** 2026-12-17 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.28082) | [PDF](https://arxiv.org/pdf/2612.28082)

<details>
<summary>Abstract</summary>

Diffusion-based vision-language-action (VLA) models incur substantial computation and data movement during iterative action generation, challenging real-time robot control. Identifying reusable computation across these iterations is difficult because reuse boundaries depend on model-specific attention and conditioning mechanisms. We introduce VLA-DPS, a dependency-guided partitioning and scheduling framework for accelerating VLA inference without approximating the original computation. Starting from annotated inputs, VLA-DPS propagates dependencies through a captured dataflow graph to extract...

</details>

<details>
<summary>Share</summary>

```
Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference

Diffusion-based vision-language-action (VLA) models incur substantial computation and data movement during iterative action generation, challenging real-time robot control.

arXiv: https://arxiv.org/abs/2612.28082

#VLA #robotics
```

</details>

---

### [CP-VLA: Coding Prior-Guided Visual Token Pruning for Efficient Vision-Language-Action Models](https://arxiv.org/abs/2612.22363)

**Authors:** Lei Xiong, Zihao Ren, Jinyu Qiu, Shi Lei, Feiyu Chen et al. (7 authors)

**Published:** 2026-12-14 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.22363) | [PDF](https://arxiv.org/pdf/2612.22363)

<details>
<summary>Abstract</summary>

Robotic manipulation with vision-language-action (VLA) models requires efficient inference over multimodal inputs, yet processing dense visual tokens increases computational cost. Existing training-free pruning methods often rely on model-internal computations, such as attention statistics or feature similarity, to estimate token importance. Meanwhile, visual signals must be compressed via a video codec before being fed into VLA models. Video codecs such as High Efficiency Video Coding (HEVC) encode spatial structure through coding unit (CU) partitions, providing a potential signal for token s...

</details>

<details>
<summary>Share</summary>

```
CP-VLA: Coding Prior-Guided Visual Token Pruning for Efficient Vision-Language-Action Models

Robotic manipulation with vision-language-action (VLA) models requires efficient inference over multimodal inputs, yet processing dense visual tokens increases computational cost.

arXiv: https://arxiv.org/abs/2612.22363

#VLA #robotics
```

</details>

---

### [MCL-VLA: Multiple Choice Driving with Vision-Language-Action Models](https://arxiv.org/abs/2612.17896)

**Authors:** Amaia Cardiel, Monika Wysoczańska, Sara Meziane, Ellington Kirby, Éloi Zablocki et al. (7 authors)

**Published:** 2026-12-11 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.17896) | [PDF](https://arxiv.org/pdf/2612.17896)

<details>
<summary>Abstract</summary>

A driving policy must commit to one trajectory at every step, often in ambiguous scenes where several behaviors are valid (e.g., braking now or a bit later). Most driving vision-language-action models (VLAs) predict this trajectory directly, imitating one expert per frame. The alternatives then stay implicit: the model does not compare them before acting, and its choice cannot be inspected. Prior work makes them explicit only in part. Chain-of-thought models can reason about alternatives but still regress a single action. Anchor-based planners score a large vocabulary of trajectories, fixed of...

</details>

<details>
<summary>Share</summary>

```
MCL-VLA: Multiple Choice Driving with Vision-Language-Action Models

A driving policy must commit to one trajectory at every step, often in ambiguous scenes where several behaviors are valid (e.g., braking now or a bit later).

arXiv: https://arxiv.org/abs/2612.17896

#VLA #robotics
```

</details>

---

### [Native-RUA: Learning to Use Robots Beyond Action Policies](https://arxiv.org/abs/2612.28879)

**Authors:** Zidong Wang, Bolun Wang, Zile Wang, Runjia Qian, Guanjie Chen et al. (21 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.28879) | [PDF](https://arxiv.org/pdf/2612.28879)

<details>
<summary>Abstract</summary>

Robot manipulation requires precise motion and the ability to revise a plan when the scene changes or a motion fails. Vision-language-action (VLA) and world-action models (WAMs) learn short-horizon actions. Robot-use agents extend pretrained vision-language models (VLMs) to multi-turn control, often delegating perception and grasping to external modules or producing step-level actions with limited access to calibrated 3D geometry. We present \textbf{Native-RUA}, an open-weight VLM post-trained to write executable Python subgoals from RGB views and robot state. The VLM localizes targets in 2D,...

</details>

<details>
<summary>Share</summary>

```
Native-RUA: Learning to Use Robots Beyond Action Policies

Robot manipulation requires precise motion and the ability to revise a plan when the scene changes or a motion fails.

arXiv: https://arxiv.org/abs/2612.28879

#VLA #robotics
```

</details>

---

### [GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?](https://arxiv.org/abs/2612.28344)

**Authors:** Wenhui Huang, Tianyu Li, Yuman Gao, Daoyuan Zhu, Jianfei Yang

**Published:** 2026-12-17 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.28344) | [PDF](https://arxiv.org/pdf/2612.28344)

<details>
<summary>Abstract</summary>

Recent work has shown that robot-use agents (RUA) can develop policies for gripper-based manipulation through online exploration and recursive self-improvement (RSI). Yet it remains unclear how far RUA can reach in dexterous manipulation across embodiments. A central challenge is that coordinating multiple fingers for stable manipulation requires physical knowledge of each dexterous hand, which varies across embodiments, and inference of contact states that vision alone cannot reliably reveal. To bridge this gap, we present GrimoDex, a physically grounded RUA framework for cross-embodiment dex...

</details>

<details>
<summary>Share</summary>

```
GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?

Recent work has shown that robot-use agents (RUA) can develop policies for gripper-based manipulation through online exploration and recursive self-improvement (RSI).

arXiv: https://arxiv.org/abs/2612.28344

#VLA #robotics
```

</details>

---

### [EffectVLA: Grounding Action Representations through Effect Prediction](https://arxiv.org/abs/2612.25986)

**Authors:** Menglin Zou, Zhirui Sun, Qin Wan, Xuetao Xing, Huaxia Xia

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.25986) | [PDF](https://arxiv.org/pdf/2612.25986)

<details>
<summary>Abstract</summary>

Recent vision-language-action (VLA) models leverage future prediction to enhance robotic manipulation. However, many existing approaches predict future observations from vision-language representations, leaving the relationship between actions and the resulting environmental changes largely implicit. We introduce EffectVLA, a framework that grounds action representations through action-conditioned effect prediction. Rather than directly predicting future observations, EffectVLA predicts action-induced changes in latent visual space from the internal representations of the action expert, explic...

</details>

<details>
<summary>Share</summary>

```
EffectVLA: Grounding Action Representations through Effect Prediction

Recent vision-language-action (VLA) models leverage future prediction to enhance robotic manipulation.

arXiv: https://arxiv.org/abs/2612.25986

#VLA #robotics
```

</details>

---

### [Improving Generalist Policies via Contrastive Flow at Test-Time](https://arxiv.org/abs/2612.27445)

**Authors:** Dwip Dalal, Chahit Jain, Aditya Potnis, Paul Pamichev, Yanlin Chen et al. (7 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.27445) | [PDF](https://arxiv.org/pdf/2612.27445)

<details>
<summary>Abstract</summary>

Generalist robot policies often generate actions that follow the action distribution learned in the training scenes, even when the current observation differs. We make an interesting observation: such a policy already localizes the action-relevant visual regions in its text-to-vision attention, yet the generated actions remain under-conditioned on those regions. To ground the actions in these regions, we propose ContrastFlow, a test-time method that needs no additional training and no auxiliary models. ContrastFlow masks the attended visual tokens to obtain a negative reference from the policy...

</details>

<details>
<summary>Share</summary>

```
Improving Generalist Policies via Contrastive Flow at Test-Time

Generalist robot policies often generate actions that follow the action distribution learned in the training scenes, even when the current observation differs.

arXiv: https://arxiv.org/abs/2612.27445

#VLA #robotics
```

</details>

---

### [Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention](https://arxiv.org/abs/2612.24820)

**Authors:** Guiyi Wu, Zhuzi Cheng, Siyuan Xu

**Published:** 2026-12-15 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.24820) | [PDF](https://arxiv.org/pdf/2612.24820)

<details>
<summary>Abstract</summary>

Early failure detection for frozen vision-language-action (VLA) policies remains a key challenge for enabling timely intervention by upper-level robot-use agents (RUAs), as existing monitors rely on monotonic accumulation or time-varying conformal bands that drift or destabilize across unseen tasks. In contrast, sequential change-point detection naturally accumulates sustained anomalies while resetting after transient false scares. Motivated by this, we propose ReSET (Resetting Sequential Evidence Testing), a lightweight causal monitor that tracks ordered action-chunk evolution using only bina...

</details>

<details>
<summary>Share</summary>

```
Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention

Early failure detection for frozen vision-language-action (VLA) policies remains a key challenge for enabling timely intervention by upper-level robot-use agents (RUAs), as existing monitors rely on monotonic accumula...

arXiv: https://arxiv.org/abs/2612.24820

#VLA #robotics
```

</details>

---

### [Learning What Not to See: Saliency-Guided Counterfactual Recomposition for Robust Vision-Language-Action Policies](https://arxiv.org/abs/2612.24176)

**Authors:** Lei Zhao, Yongsheng Zhao, Ji Ge, Han Gao, Gongxin Yao et al. (12 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.24176) | [PDF](https://arxiv.org/pdf/2612.24176)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies are fine-tuned on demonstrations recorded in tidy workspaces, yet often fail among clutter, unfamiliar surfaces and changing light. We argue that this failure is one of \emph{underspecification}: clean demonstrations say little about which visual content the action should ignore, so nothing prevents the policy from depending on it. We introduce \emph{Saliency-Guided Counterfactual Recomposition} (\method), which imposes the missing invariance through interventions chosen by the policy itself. The gradient of the action loss, a by-product of the training ba...

</details>

<details>
<summary>Share</summary>

```
Learning What Not to See: Saliency-Guided Counterfactual Recomposition for Robust Vision-Language-Action Policies

Vision-language-action (VLA) policies are fine-tuned on demonstrations recorded in tidy workspaces, yet often fail among clutter, unfamiliar surfaces and changing light.

arXiv: https://arxiv.org/abs/2612.24176

#VLA #robotics
```

</details>

---

### [A Few Minutes of Robot Motion Make Location Words Usable for a VLA](https://arxiv.org/abs/2612.23524)

**Authors:** Zhengcheng Shen, Florian Fleckner, Volodymyr Shcherbyna, Jiaming Wang, Jens Lambrecht et al. (6 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.23524) | [PDF](https://arxiv.org/pdf/2612.23524)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies fine-tuned on LIBERO-Object clear nearly every benchmark episode, yet each target item starts at almost the same table coordinate across its demonstrations, so a policy can memorize where to go without locating what to pick. When object positions swap, the released SimVLA and VLA-Adapter-Pro solve none of 400 test episodes, and SimVLA drives back to the target's training spot in 90.8% of trials (route replay). We address this shortcut without new human demonstrations by pairing two low-cost remedies. First, our location inputs give the policy gripper-relat...

</details>

<details>
<summary>Share</summary>

```
A Few Minutes of Robot Motion Make Location Words Usable for a VLA

Vision-language-action (VLA) policies fine-tuned on LIBERO-Object clear nearly every benchmark episode, yet each target item starts at almost the same table coordinate across its demonstrations, so a policy can memori...

arXiv: https://arxiv.org/abs/2612.23524

#VLA #robotics
```

</details>

---

### [AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](https://arxiv.org/abs/2612.22959)

**Authors:** Wenrui Bao, Anh Dao, Chetan Choudhary, Huanrui Yang, Di Wu et al. (6 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.AI, cs.CL | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.22959) | [PDF](https://arxiv.org/pdf/2612.22959)

<details>
<summary>Abstract</summary>

Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end policies are not. However, this robustness comes from calling the LLM at every step, which makes them expensive and slow. We ask whether the LLM is actually needed at every step. To answer this, we split a task into atomic actions (atoms), short motions with one checkable effect. We find that executing an atom requires...

</details>

<details>
<summary>Share</summary>

```
AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots

Agentic robots have rapidly gained traction in robot manipulation.

arXiv: https://arxiv.org/abs/2612.22959

#VLA #robotics
```

</details>

---

### [Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs](https://arxiv.org/abs/2612.22954)

**Authors:** Wenxuan Hu, Zhiguo Zeng

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.22954) | [PDF](https://arxiv.org/pdf/2612.22954)

<details>
<summary>Abstract</summary>

Dual-system robot architectures pair a slow planner (System 2) that knows what to manipulate and where it is with a fast vision-language-action (VLA) policy (System 1) that knows how. VLAs fine-tuned from a few demonstrations fail when an object is moved from its demonstrated position, yet current interfaces carry no coordinate frame, require training the low-level policy, or take the skill away from it. We propose a geometric interface. Once per episode, System 2 sends the identities of the grasped object and the placement target and their offsets from the demonstrated positions. System 1 is...

</details>

<details>
<summary>Share</summary>

```
Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs

Dual-system robot architectures pair a slow planner (System 2) that knows what to manipulate and where it is with a fast vision-language-action (VLA) policy (System 1) that knows how.

arXiv: https://arxiv.org/abs/2612.22954

#VLA #robotics
```

</details>

---

### [Progress-aware Visual Token Pruning for Efficient Vision-Language-Action Manipulation](https://arxiv.org/abs/2612.22290)

**Authors:** Wentao Huang, Jie Liu, Joaquin Vanschoren

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.22290) | [PDF](https://arxiv.org/pdf/2612.22290)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have shown great promise for embodied AI, yet repeatedly processing hundreds of visual tokens during robot execution incurs substantial computational overhead. Existing pruning methods reduce this cost by retaining task-relevant visual tokens and discarding irrelevant ones. However, the retention priority of task-relevant evidence changes with execution progress, particularly in long-horizon manipulation involving multiple subtasks. To address this issue, we introduce ProgPrune, a training-free method that adapts visual-token pruning to execution progress. S...

</details>

<details>
<summary>Share</summary>

```
Progress-aware Visual Token Pruning for Efficient Vision-Language-Action Manipulation

Vision-language-action (VLA) models have shown great promise for embodied AI, yet repeatedly processing hundreds of visual tokens during robot execution incurs substantial computational overhead.

arXiv: https://arxiv.org/abs/2612.22290

#VLA #robotics
```

</details>

---

### [Emerge-Harness: Harnessing Skill-Specialized VLA for Robot Use Agent System](https://arxiv.org/abs/2612.22178)

**Authors:** Peixuan Song, Qingchi Yu, Yezhen Wang, Ruping Chen, Samith Va et al. (14 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.22178) | [PDF](https://arxiv.org/pdf/2612.22178)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models trained on task-level demonstrations must jointly capture task intentions and diverse local manipulation behaviors, making it difficult to explicitly organize, invoke, and selectively improve individual skills.We propose Skill4Harness, a Robot Use Agent (RUA) system that organizes robot capabilities into callable, skill-specific harnesses, each backed by a dedicated VLA expert. Central to our approach is restructuring task-level demonstrations into skill segments with explicit temporal boundaries and semantic labels, which serve as the training data for the...

</details>

<details>
<summary>Share</summary>

```
Emerge-Harness: Harnessing Skill-Specialized VLA for Robot Use Agent System

Vision-Language-Action (VLA) models trained on task-level demonstrations must jointly capture task intentions and diverse local manipulation behaviors, making it difficult to explicitly organize, invoke, and selective...

arXiv: https://arxiv.org/abs/2612.22178

#VLA #robotics
```

</details>

---

### [Policy-Conditioned Agentic Teaching: LLMs as Teachers that Improve VLA Performance at the Competence Frontier](https://arxiv.org/abs/2612.21809)

**Authors:** Shengkai Sun, Baobin Zhang, Zonghao Guo, Wanting Li, Zhengtai Xie et al. (7 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.21809) | [PDF](https://arxiv.org/pdf/2612.21809)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies often struggle to generalize beyond their training demonstrations, whereas large language model (LLM) agents can now solve manipulation scenes in simulation through structured tool calls. However, existing data generation pipelines ignore the learner, and policy-as-a-tool frameworks assist only at execution time without improving the policy itself. We introduce Policy-Conditioned Agentic Teaching (PCAT), an iterative paradigm in which an LLM teacher adapts demonstration collection to the student policy's rollouts and evolving capabilities. We instantiate P...

</details>

<details>
<summary>Share</summary>

```
Policy-Conditioned Agentic Teaching: LLMs as Teachers that Improve VLA Performance at the Competence Frontier

Vision-language-action (VLA) policies often struggle to generalize beyond their training demonstrations, whereas large language model (LLM) agents can now solve manipulation scenes in simulation through structured too...

arXiv: https://arxiv.org/abs/2612.21809

#VLA #robotics
```

</details>

---

### [GET-VLA: Grounded Execution Tokens for Compact Vision-Language-Action Policies](https://arxiv.org/abs/2612.21757)

**Authors:** Iok Tong Lei, Ying Jie Yap, Zhidong Deng

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.21757) | [PDF](https://arxiv.org/pdf/2612.21757)

<details>
<summary>Abstract</summary>

A task instruction stays the same while a robot's next action changes with the scene. How should a compact policy learn an action-conditioning representation that retains the task goal and captures information relevant to subsequent observations? We introduce Grounded Execution Tokens (GET), a continuous execution interface jointly shaped by task discrimination and spatial future-feature prediction. Both objectives supervise the same observation-and-instruction-conditioned tokens used for action generation, coupling task information and predictive learning to control through a compact represen...

</details>

<details>
<summary>Share</summary>

```
GET-VLA: Grounded Execution Tokens for Compact Vision-Language-Action Policies

A task instruction stays the same while a robot's next action changes with the scene.

arXiv: https://arxiv.org/abs/2612.21757

#VLA #robotics
```

</details>

---

### [BitVLA on an Edge FPGA: Ternary Vision-Language-Action Inference End to End](https://arxiv.org/abs/2612.23092)

**Authors:** Sangram Rout

**Published:** 2026-12-14 | **Categories:** cs.AR, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.23092) | [PDF](https://arxiv.org/pdf/2612.23092)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models turn camera images and an instruction into robot actions, and are usually served on GPUs. Ternary (1.58-bit) weights make edge FPGAs a plausible target. We run BitVLA, a 2.82-billion-parameter ternary VLA, end to end on an AMD Kria KV260 board. Four fabric engines stream the ternary matrices from DDR, and an integer attention unit of our own serves both the language model and the vision encoder. The method rests on three rules. Every build must return its baseline's output bytes on the board. Every change of arithmetic becomes a new baseline, tied through a...

</details>

<details>
<summary>Share</summary>

```
BitVLA on an Edge FPGA: Ternary Vision-Language-Action Inference End to End

Vision-language-action (VLA) models turn camera images and an instruction into robot actions, and are usually served on GPUs.

arXiv: https://arxiv.org/abs/2612.23092

#VLA #robotics
```

</details>

---

### [CAPE-VLA: Correntropy-Based Progressive Robust Learning for Continuous-Action VLA Models](https://arxiv.org/abs/2612.21666)

**Authors:** Dakai Wang, Shuanghao Bai, Lei Xing, Haoran Zhang, Wanqi Zhou et al. (7 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.21666) | [PDF](https://arxiv.org/pdf/2612.21666)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models remain vulnerable to multi-source perturbations, including visual degradation, action disturbances, and environmental changes, which can impair closed-loop execution during deployment. Training with heterogeneous perturbations introduces two challenges: complex perturbations may interfere with nominal skill acquisition, while extreme residuals may dominate optimization under quadratic objectives. We propose CAPE-VLA, a training framework that jointly regulates perturbation exposure and residual influence. Action-Chunk Maximum Correntropy Criterion (AC-MCC) a...

</details>

<details>
<summary>Share</summary>

```
CAPE-VLA: Correntropy-Based Progressive Robust Learning for Continuous-Action VLA Models

Vision-Language-Action (VLA) models remain vulnerable to multi-source perturbations, including visual degradation, action disturbances, and environmental changes, which can impair closed-loop execution during deployment.

arXiv: https://arxiv.org/abs/2612.21666

#VLA #robotics
```

</details>

---

### [Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains](https://arxiv.org/abs/2612.21441)

**Authors:** Yunpeng Wang, Zhuorui Yao, Zhongze Wu, Hongyan Xu, Yichao Cao et al. (8 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.21441) | [PDF](https://arxiv.org/pdf/2612.21441)

<details>
<summary>Abstract</summary>

Quadrupedal mobile manipulation on stairs and ramps requires coordinated body placement and arm motion. Traversable terrain can restrict the arm workspace, while arm motion changes support demands. Terrain must therefore inform joint task-action generation as well as locomotion command tracking. We present Cross-Terrain VLA for language-conditioned retrieval, transport, and object interaction, using terrain geometry as shared context for locomotion and manipulation. Adaptive terrain-clue extraction uses depth and proprioception to select height-map regions and aggregate their features. Locomot...

</details>

<details>
<summary>Share</summary>

```
Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains

Quadrupedal mobile manipulation on stairs and ramps requires coordinated body placement and arm motion.

arXiv: https://arxiv.org/abs/2612.21441

#VLA #robotics
```

</details>

---

### [Which VLAs Learn a Grasp That Transfers to New Object Positions?](https://arxiv.org/abs/2612.21161)

**Authors:** Zhengcheng Shen, Florian Fleckner, Jiaming Wang, Van Minh Do, Volodymyr Shcherbyna et al. (8 authors)

**Published:** 2026-12-13 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.21161) | [PDF](https://arxiv.org/pdf/2612.21161)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models are commonly evaluated end to end, where one policy must locate the target, reach it, grasp it, and complete the task. When such a policy fails under a distribution shift, the final score does not reveal which part of this chain failed. For instance, on the position swap of LIBERO-PRO, eight policies that achieve 96.8 to 100% on LIBERO-Object fall to 0 to 18%, and this collapse does not show whether their grasping ability itself fails to generalize. To isolate this ability, we introduce Sketch, a modular evaluation harness that grounds the target, moves the...

</details>

<details>
<summary>Share</summary>

```
Which VLAs Learn a Grasp That Transfers to New Object Positions?

Vision-language-action (VLA) models are commonly evaluated end to end, where one policy must locate the target, reach it, grasp it, and complete the task.

arXiv: https://arxiv.org/abs/2612.21161

#VLA #robotics
```

</details>

---

### [SemAct-VLA: Causal Mask-to-Action Tuning for Online Target Rebinding](https://arxiv.org/abs/2612.21044)

**Authors:** Haozhe Wang, Jintao Cheng, Yipu Zhang, Shiyang Chen, Bohan Guo et al. (7 authors)

**Published:** 2026-12-13 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.21044) | [PDF](https://arxiv.org/pdf/2612.21044)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies encode the manipulation target implicitly inside a language-conditioned action process. Consequently, updating an instruction after motion has begun may change the recognized phrase without revising the object that the policy is already acting toward. We introduce SemAct-VLA, which externalizes the active target as a mutable open-vocabulary mask binding and causally tunes the VLA Action Expert to obey this binding. Training first anchors complete manipulation skill with successful trajectories, then uses exact-state post-switch trajectories that pair updat...

</details>

<details>
<summary>Share</summary>

```
SemAct-VLA: Causal Mask-to-Action Tuning for Online Target Rebinding

Vision-language-action (VLA) policies encode the manipulation target implicitly inside a language-conditioned action process.

arXiv: https://arxiv.org/abs/2612.21044

#VLA #robotics
```

</details>

---

### [AVATAR: Accelerating Flow-Based Action Policies via Adaptive Velocity Allocation across Trajectory and Refinement](https://arxiv.org/abs/2612.20857)

**Authors:** Xikang Guan, Yanqi Bao, Peiyang Wang, Zhengqing Chen, Jing Huo

**Published:** 2026-12-13 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.20857) | [PDF](https://arxiv.org/pdf/2612.20857) | [Project Page](https://xxkkxxx.github.io/AVATAR-Project/)

<details>
<summary>Abstract</summary>

Dense iterative inference in flow-based action policies introduces substantial latency at each replanning cycle, posing a major challenge for responsive robotic manipulation. Prior acceleration methods mainly focus on denoising redundancy along integration time and remain limited in three aspects: dependence on task- or model-specific training data, limited explicit adaptation, and largely overlooked action-time redundancy. To address these limitations, we explicitly analyze structured redundancy along integration time and action time, and propose AVATAR, a training-free adaptive caching frame...

</details>

<details>
<summary>Share</summary>

```
AVATAR: Accelerating Flow-Based Action Policies via Adaptive Velocity Allocation across Trajectory and Refinement

Dense iterative inference in flow-based action policies introduces substantial latency at each replanning cycle, posing a major challenge for responsive robotic manipulation.

arXiv: https://arxiv.org/abs/2612.20857
Project page: https://xxkkxxx.github.io/AVATAR-Project/

#VLA #robotics
```

</details>

---

### [APXInf-RACE: An Efficient Robot-Use Agent System via Cloud-Edge Collaboration from Routing Policy Search to Execution](https://arxiv.org/abs/2612.20788)

**Authors:** Jinhao Li, Xiaotian Qiu, Shan Huang, Jinchen Han, Chenxi He et al. (9 authors)

**Published:** 2026-12-13 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.20788) | [PDF](https://arxiv.org/pdf/2612.20788) | [Code](https://github.com/RLinf/APXinf-robo)

<details>
<summary>Abstract</summary>

Cloud-based foundation models have become a powerful reasoning backbone for robot-use agents (RUA), but repeated API calls incur substantial costs and latency. Model collaboration offers a promising alternative by delegating routine decisions to a smaller model while invoking cloud big models when needed. Existing collaboration methods follow two main strategies. (1) Generate-then-verify methods use edge models to generate candidate responses for cloud verification, incurring additional computation from sampling multiple candidates. (2) Route-then-generate methods use a dedicated router to sel...

</details>

<details>
<summary>Share</summary>

```
APXInf-RACE: An Efficient Robot-Use Agent System via Cloud-Edge Collaboration from Routing Policy Search to Execution

Cloud-based foundation models have become a powerful reasoning backbone for robot-use agents (RUA), but repeated API calls incur substantial costs and latency.

arXiv: https://arxiv.org/abs/2612.20788
Code: https://github.com/RLinf/APXinf-robo

#VLA #robotics
```

</details>

---

### [Reshaping Action Flow: Behavior Correction for Flow-Matching Vision-Language-Action Policies](https://arxiv.org/abs/2612.19798)

**Authors:** Yu-Jung Lin, Yi-Lun Lin, Chi-Pin Huang, Yu-Chiang Frank Wang

**Published:** 2026-12-12 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.19798) | [PDF](https://arxiv.org/pdf/2612.19798)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have shown remarkable capability across diverse manipulation tasks. After deployment, however, a pretrained policy may encounter situations unseen during training, such as an unexpected obstacle that requires a change in its usual behavior. Existing approaches either intervene at inference time, leaving the policy unchanged, or fine-tune it on new demonstrations, which can disrupt its original capabilities. In this paper, we propose a localized behavior correction framework for flow-matching VLA policies. Given correction demonstrations, our framework learns...

</details>

<details>
<summary>Share</summary>

```
Reshaping Action Flow: Behavior Correction for Flow-Matching Vision-Language-Action Policies

Vision-language-action (VLA) models have shown remarkable capability across diverse manipulation tasks.

arXiv: https://arxiv.org/abs/2612.19798

#VLA #robotics
```

</details>

---

### [Learning Where to Look: Privileged Observation-Goal Distillation for Active VLA Manipulation](https://arxiv.org/abs/2612.19612)

**Authors:** Jingzhou You, Cong Wan, Renbin Zhu, SongLin Dong, Zeyu Guo et al. (13 authors)

**Published:** 2026-12-12 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.19612) | [PDF](https://arxiv.org/pdf/2612.19612)

<details>
<summary>Abstract</summary>

Existing vision-language-action (VLA) policies primarily rely on passive visual observations, which may lack the evidence required for manipulation when targets are occluded or outside the field of view. We propose Privileged Observation-Goal Distillation (POGD), a framework that equips pretrained VLA policies with active wrist-camera viewpoint adjustment. During training, a teacher uses privileged RGB-D and geometric information to predict observation goals, while a student learns to infer these goals from wrist images, proprioception, and motion history through demonstration supervision and...

</details>

<details>
<summary>Share</summary>

```
Learning Where to Look: Privileged Observation-Goal Distillation for Active VLA Manipulation

Existing vision-language-action (VLA) policies primarily rely on passive visual observations, which may lack the evidence required for manipulation when targets are occluded or outside the field of view.

arXiv: https://arxiv.org/abs/2612.19612

#VLA #robotics
```

</details>

---

### [Robotic Reward-R1: RL-Based Reward Model Training for World-Model-Driven VLA Policy](https://arxiv.org/abs/2612.19314)

**Authors:** Ming Liu, Liwen Wang, Yunbei Zhang, Jingru Cheng, Huiyuan Chen et al. (6 authors)

**Published:** 2026-12-11 (updated 2026-12-16) | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.19314) | [PDF](https://arxiv.org/pdf/2612.19314)

<details>
<summary>Abstract</summary>

We present Robotic Reward-R1, a video-language reward model that reasons before it scores and that replaces the task-specific success classifier in world-model-based policy optimization without any in-domain reward training. Learned world models let Vision-Language-Action (VLA) policies improve by reinforcement learning in imagination, but the reward is still a classifier trained on labeled frames of each target task suite, and this classifier stops working outside the suite it was trained on. Robotic Reward-R1 is a vision-language model trained with Group Relative Policy Optimization (GRPO) t...

</details>

<details>
<summary>Share</summary>

```
Robotic Reward-R1: RL-Based Reward Model Training for World-Model-Driven VLA Policy

We present Robotic Reward-R1, a video-language reward model that reasons before it scores and that replaces the task-specific success classifier in world-model-based policy optimization without any in-domain reward tr...

arXiv: https://arxiv.org/abs/2612.19314

#VLA #robotics
```

</details>

---

### [Residual Velocity Steering: Adapting Frozen Flow VLAs Beyond Demonstrations](https://arxiv.org/abs/2612.18383)

**Authors:** Xinghua Guo, Tianxiao Bao, Xinrong Zheng, Mengyuan Zhang, Shibo He

**Published:** 2026-12-11 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.18383) | [PDF](https://arxiv.org/pdf/2612.18383)

<details>
<summary>Abstract</summary>

A few demonstrations often cover only a small part of the workspace in which a robot must act. We study whether a frozen vision-language-action (VLA) policy can use these demonstrations to correct its actions while continuing to respond to the current scene. We introduce Residual Velocity Steering (RVS), a training-free, inversion-free adaptation method for flow-based policies. For each demonstrated action chunk, RVS constructs a straight path between the chunk and a fixed noise sample. At each denoising step, it stores the difference between the known path velocity and the velocity predicted...

</details>

<details>
<summary>Share</summary>

```
Residual Velocity Steering: Adapting Frozen Flow VLAs Beyond Demonstrations

A few demonstrations often cover only a small part of the workspace in which a robot must act.

arXiv: https://arxiv.org/abs/2612.18383

#VLA #robotics
```

</details>

---

### [Beyond Task Success in Language-Conditioned Robotics](https://arxiv.org/abs/2612.18169)

**Authors:** Margareta A. Kulcsar, Ege Gursoy, Raffaella Bernardi, Alessandro Suglia, Stefania Bracci et al. (9 authors)

**Published:** 2026-12-11 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.18169) | [PDF](https://arxiv.org/pdf/2612.18169)

<details>
<summary>Abstract</summary>

Natural language offers a way to connect human intentions with robot actions. Understanding this connection requires examining how instructions are represented and translated into behavior. We bring together two empirical studies that examine this process in learned policies and language-guided control. The first investigates language grounding after finetuning vision-language-action models (VLAs) on a pick-up task using simulated and real-robot demonstrations. Instruction words can become shortcuts to recorded motions, including when the attribute they describe is irrelevant to the required m...

</details>

<details>
<summary>Share</summary>

```
Beyond Task Success in Language-Conditioned Robotics

Natural language offers a way to connect human intentions with robot actions.

arXiv: https://arxiv.org/abs/2612.18169

#VLA #robotics
```

</details>

---

### [Man in the Middle of the Robot: Action-in-Transit Attacks on Chunked Remote Vision-Language-Action Inference](https://arxiv.org/abs/2612.17963)

**Authors:** Yichiet Aun, Yu Liang Lai, Juan Meng, Shengbang Zhou, Fan Li et al. (6 authors)

**Published:** 2026-12-11 (updated 2026-12-17) | **Categories:** cs.RO, cs.CR | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.17963) | [PDF](https://arxiv.org/pdf/2612.17963)

<details>
<summary>Abstract</summary>

Remote vision-language-action (VLA) inference transmits action chunks that robots execute before receiving further policy feedback, exposing control to interference between prediction and execution. Whereas prior VLA attacks target model inputs, weights or training data, we evaluate five action-in-transit attacks -- delay, selective holding, replay, bounded modification, and message dropping -- on SmolVLA and $π_0$ in LIBERO across 1,740 retained closed-loop episodes. We distinguish time-delay attacks available to an on-path adversary under transport layer security (TLS) from content attacks r...

</details>

<details>
<summary>Share</summary>

```
Man in the Middle of the Robot: Action-in-Transit Attacks on Chunked Remote Vision-Language-Action Inference

Remote vision-language-action (VLA) inference transmits action chunks that robots execute before receiving further policy feedback, exposing control to interference between prediction and execution.

arXiv: https://arxiv.org/abs/2612.17963

#VLA #robotics
```

</details>

---

### [Gesture-in-the-Loop: Continuous and Compositional Human-Robot Interaction with Vision-Language-Action Policies](https://arxiv.org/abs/2612.17870)

**Authors:** Deng Liang, Jiayin Deng, Gongxin Yao, Ji Ge, Yongsheng Zhao et al. (9 authors)

**Published:** 2026-12-11 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.17870) | [PDF](https://arxiv.org/pdf/2612.17870)

<details>
<summary>Abstract</summary>

Executing a predefined task for a human is fundamentally different from interacting continuously with one. Despite advances in vision-language-action (VLA) models, how learned behaviors can be composed and adapted as human intentions and physical conditions evolve during execution remains underexplored. We introduce Gesture-in-the-Loop (GiL), a paradigm in which natural human gestures provide ongoing visual guidance to VLA policies, enabling online interaction switching under semantic dynamics and dynamic interaction matching under physical dynamics. Through atomic-to-compositional learning, u...

</details>

<details>
<summary>Share</summary>

```
Gesture-in-the-Loop: Continuous and Compositional Human-Robot Interaction with Vision-Language-Action Policies

Executing a predefined task for a human is fundamentally different from interacting continuously with one.

arXiv: https://arxiv.org/abs/2612.17870

#VLA #robotics
```

</details>

---

### [Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation](https://arxiv.org/abs/2612.19032)

**Authors:** Juncheng Mu, Chengyu Bai, Longfei Li, Chenxiao Zhang, Youliang Zhang et al. (15 authors)

**Published:** 2026-12-11 (updated 2026-12-17) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.19032) | [PDF](https://arxiv.org/pdf/2612.19032) | [Project Page](https://visual-thought-action-model.github.io/)

<details>
<summary>Abstract</summary>

Powerful general-purpose video foundation models offer a promising source of transferable manipulation knowledge beyond costly robot demonstrations. Yet visual instruction following does not directly translate into effective closed-loop robot control. We introduce Visual Thought Action (VTA), an agentic framework that grounds pretrained video priors in robot manipulation through visual thought, a dense spatiotemporal representation capturing both what to accomplish and how to accomplish it. VTA organizes manipulation into agent-defined semantic subtasks, each imagined as a coherent visual even...

</details>

<details>
<summary>Share</summary>

```
Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation

Powerful general-purpose video foundation models offer a promising source of transferable manipulation knowledge beyond costly robot demonstrations.

arXiv: https://arxiv.org/abs/2612.19032
Project page: https://visual-thought-action-model.github.io/

#VLA #robotics
```

</details>

---

### [Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies](https://arxiv.org/abs/2612.19947)

**Authors:** Zerui Yang, Quan Xue, Weikang Guo, Haolin Ruan, Chaorui Zhang et al. (11 authors)

**Published:** 2026-12-12 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.19947) | [PDF](https://arxiv.org/pdf/2612.19947)

<details>
<summary>Abstract</summary>

A robot policy can solve a task and then undo its own work. Standard manipulation benchmarks hide this failure by ending an episode as soon as the simulator detects success. We disable this automatic termination and evaluate four pretrained vision-language-action (VLA) policies across 90 tasks. On Meta-World MT50, SmolVLA reaches the goal in 52.6% of episodes but retains it in only 26.8% at the standard horizon. On LIBERO, the gap between goal attainment and retention reaches 12.0-15.1 percentage points (pp) for pi0.5, pi0, and OpenVLA-OFT at twice the standard horizon. Success lasting fewer t...

</details>

<details>
<summary>Share</summary>

```
Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies

A robot policy can solve a task and then undo its own work.

arXiv: https://arxiv.org/abs/2612.19947

#VLA #robotics
```

</details>

---

### [ArcheOne-3D: Grounding Any 3D Object in the Wild](https://arxiv.org/abs/2612.19038)

**Authors:** Dingkang Liang, Sifan Tu, Yilin Zhao, Luofei Tan, Xin Zhou et al. (8 authors)

**Published:** 2026-12-11 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.19038) | [PDF](https://arxiv.org/pdf/2612.19038) | [Code](https://github.com/ArcheOne-AI/ArcheOne-3D)

<details>
<summary>Abstract</summary>

Multimodal large language models (MLLMs) have established a general-purpose interface for visual-language understanding, enabling strong performance across various vision tasks. However, most existing MLLMs remain fundamentally 2D-centric. These paradigms are insufficient for spatial intelligence systems that must interact with the physical world, where instructions should relate to objects in 3D. We present ArcheOne-3D, a 3D-native MLLM that extends the MLLM paradigm from 2D image-language understanding to instruction-guided 3D object grounding. Given an image and a natural-language instructi...

</details>

<details>
<summary>Share</summary>

```
ArcheOne-3D: Grounding Any 3D Object in the Wild

Multimodal large language models (MLLMs) have established a general-purpose interface for visual-language understanding, enabling strong performance across various vision tasks.

arXiv: https://arxiv.org/abs/2612.19038
Code: https://github.com/ArcheOne-AI/ArcheOne-3D

#VLA #robotics
```

</details>

---

### [Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving](https://arxiv.org/abs/2612.29249)

**Authors:** Yuxiao Chen, Maximilian Igl, Peter Karkus, Alexander Naumann, Jef Packer et al. (10 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.29249) | [PDF](https://arxiv.org/pdf/2612.29249)

<details>
<summary>Abstract</summary>

End-to-end driving policies are mostly trained by behavior cloning (BC) with human data. When such a policy drives on its own, small mistakes can take it into states its demonstrations rarely cover, and errors compound. Closed-loop training addresses this mismatch but remains rare for two reasons: scalable infrastructure is lacking, and the training recipe is tricky, especially for flow-matching (FM) action heads widely used by the strongest driving policies. We address both. First, we build a scalable, model-agnostic closed-loop training infrastructure, supporting the high throughput needed f...

</details>

<details>
<summary>Share</summary>

```
Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving

End-to-end driving policies are mostly trained by behavior cloning (BC) with human data.

arXiv: https://arxiv.org/abs/2612.29249

#VLA #robotics
```

</details>

---

### [Think, SteerACT, and Verify: Orchestrating Intent-Driven Robot Systems in Real Time](https://arxiv.org/abs/2612.24688)

**Authors:** Qianpu Sun, Jiajun Li, Ying Li, Ning Chen, He Zhang et al. (7 authors)

**Published:** 2026-12-15 (updated 2026-12-16) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.24688) | [PDF](https://arxiv.org/pdf/2612.24688)

<details>
<summary>Abstract</summary>

End-to-end robot foundation models, such as vision-language-action (VLA) and world action models (WAMs), face two bottlenecks in long-horizon manipulation. First, fine-tuning pretrained backbones on robot data causes catastrophic forgetting. Second, jointly training vision, language, and action in one model creates prohibitive data demands. Meanwhile, existing hierarchical or modular pipelines remain cumbersome, relying on heavy VLA/WAM controllers or complex external toolchains with high latency. To address these limitations, we present Think, SteerACT, and Verify (TSV), a lightweight dual-ti...

</details>

<details>
<summary>Share</summary>

```
Think, SteerACT, and Verify: Orchestrating Intent-Driven Robot Systems in Real Time

End-to-end robot foundation models, such as vision-language-action (VLA) and world action models (WAMs), face two bottlenecks in long-horizon manipulation.

arXiv: https://arxiv.org/abs/2612.24688

#VLA #robotics
```

</details>

---

### [CHIMERA: Compact Hybrid Intelligence for Precise Long-Horizon Robotic Assembly](https://arxiv.org/abs/2612.24612)

**Authors:** Kei Suzuki, Alexander Schperberg, Jing Liu, Toshiaki Koike-Akino

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.24612) | [PDF](https://arxiv.org/pdf/2612.24612)

<details>
<summary>Abstract</summary>

Recent advances in Vision-Language-Action (VLA) models have demonstrated promising capabilities in robotic manipulation. However, accomplishing long-horizon tasks involving precision-critical and contact-rich manipulation remains challenging, particularly under limited computational resources. We present CHIMERA (Compact Hybrid Intelligence for Multi-skill Efficient Robotic Autonomy), a framework for long-horizon robotic assembly. CHIMERA integrates three complementary components: (i) a hybrid architecture that orchestrates both learned policies and model-based control through high-level reaso...

</details>

<details>
<summary>Share</summary>

```
CHIMERA: Compact Hybrid Intelligence for Precise Long-Horizon Robotic Assembly

Recent advances in Vision-Language-Action (VLA) models have demonstrated promising capabilities in robotic manipulation.

arXiv: https://arxiv.org/abs/2612.24612

#VLA #robotics
```

</details>

---

### [Internalizing Sensorimotor Foresight Without Goal Images: Brain-Inspired Goal-Free Predictive JEPA Approaches Calibrated Visual Subgoal Ceilings](https://arxiv.org/abs/2612.24257)

**Authors:** Tim Yu, Lin Xuhan, Senhua Zhu, Siyuan Nong, Pengcheng Yu

**Published:** 2026-12-15 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.24257) | [PDF](https://arxiv.org/pdf/2612.24257)

<details>
<summary>Abstract</summary>

Explicit visual subgoal conditioning improves multi-stage vision-language-action (VLA) manipulation over global language alone, yet retrieving or generating goal images at deployment adds latency, causes stage-switch encoding spikes, and degrades under layout drift. Inspired by biological sensorimotor control, we pair top-down prefrontal stage framing with internalized predictive coding so skilled action proceeds without online goal templates. Across 24 simulated RoboMemArena tasks (seed 42, paired evaluation), we test how closely goal-free internalized foresight approaches calibrated visual-s...

</details>

<details>
<summary>Share</summary>

```
Internalizing Sensorimotor Foresight Without Goal Images: Brain-Inspired Goal-Free Predictive JEPA Approaches Calibrated Visual Subgoal Ceilings

Explicit visual subgoal conditioning improves multi-stage vision-language-action (VLA) manipulation over global language alone, yet retrieving or generating goal images at deployment adds latency, causes stage-switch...

arXiv: https://arxiv.org/abs/2612.24257

#VLA #robotics
```

</details>

---

### [From Visual Priors to Actions: Vision-First Language-Conditioned Manipulation](https://arxiv.org/abs/2612.24082)

**Authors:** Zijian Song, Jinyang Xiao, Dianmo Sheng, Jiaze Li, Zhenlong Yuan et al. (7 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.24082) | [PDF](https://arxiv.org/pdf/2612.24082)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models connect language instructions, visual observations, and robot actions, yet reliable manipulation still depends on representations that preserve fine-grained object structure and spatial relations. We study a vision-first language-conditioned policy in which pretrained Vision Transformers (ViTs) serve as the principal policy workspace, while language provides task-level conditioning. We instantiate this design with DINO-v3 and PE-Spatial, which provide dense correspondence and spatially structured visual features, respectively. A standard Mixture-of-Transform...

</details>

<details>
<summary>Share</summary>

```
From Visual Priors to Actions: Vision-First Language-Conditioned Manipulation

Vision-Language-Action (VLA) models connect language instructions, visual observations, and robot actions, yet reliable manipulation still depends on representations that preserve fine-grained object structure and spa...

arXiv: https://arxiv.org/abs/2612.24082

#VLA #robotics
```

</details>

---

### [Lumo-2-PT: Post-Training Lumo-2 for Fine-Grained Language Control](https://arxiv.org/abs/2612.23741)

**Authors:** Yongxin Zhang, Xiaodong Ma, Shuai Song, Yipeng Liu, Zihao Zhan et al. (10 authors)

**Published:** 2026-12-15 (updated 2026-12-16) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.23741) | [PDF](https://arxiv.org/pdf/2612.23741)

<details>
<summary>Abstract</summary>

We present Lumo-2-PT (PT stands for post-training), a vision-language-action (VLA) policy that follows fine-grained manipulation instructions one movement at a time. A human can specify the gripper, object and destination for the next movement in fine-grained natural language, e.g., "Use the left gripper to place the held black can on the right side of the middle layer of the black storage rack." Moreover, a large language model (LLM) planner can use the same interface to direct the robot over a longer task. Post-training a VLA to follow such instructions reliably is challenging. Fine-tuning o...

</details>

<details>
<summary>Share</summary>

```
Lumo-2-PT: Post-Training Lumo-2 for Fine-Grained Language Control

We present Lumo-2-PT (PT stands for post-training), a vision-language-action (VLA) policy that follows fine-grained manipulation instructions one movement at a time.

arXiv: https://arxiv.org/abs/2612.23741

#VLA #robotics
```

</details>

---

### [Predicting Semantic Latents for Robust and Efficient World-Action Models](https://arxiv.org/abs/2612.24777)

**Authors:** Yiming Gong, Peter Schaldenbrand, Sandeep Zachariah, Kaihua Chen, Tarasha Khurana et al. (6 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.24777) | [PDF](https://arxiv.org/pdf/2612.24777)

<details>
<summary>Abstract</summary>

World-Action Models (WAMs) adapt pretrained video generative models for robot control by jointly predicting future pixels and actions. But pixel generation can be sensitive to nuisance factors such as lighting and appearance that are irrelevant to robot control. We argue that pixel generation is the right pre-training objective because it scales well and teaches models general priors about dynamics, but the wrong post-training objective because sensitivity to nuisance factors can reduce policy robustness. We introduce Semantic Latent Action Post-Training (SLAP), a pipeline for post-training vi...

</details>

<details>
<summary>Share</summary>

```
Predicting Semantic Latents for Robust and Efficient World-Action Models

World-Action Models (WAMs) adapt pretrained video generative models for robot control by jointly predicting future pixels and actions.

arXiv: https://arxiv.org/abs/2612.24777

#VLA #robotics
```

</details>

---

### [GazeSafe: A Multi-Arm Simulation Benchmark for Gaze-Guided Heavy-Load Assistance](https://arxiv.org/abs/2612.23479)

**Authors:** Trong-Thang Pham, Phu Loc Nguyen, Hao Vo, Ngo Xuan Cuong, Anh Nguyen et al. (7 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.23479) | [PDF](https://arxiv.org/pdf/2612.23479)

<details>
<summary>Abstract</summary>

Helping a person hold a heavy load changes standard robot safety. Unlike tabletop tasks where idling is safe, pausing under a suspended battery tray or engine shield drops the part onto the human worker, while early motion pinches hands. Because people look at a fastener before reaching, wearable eye gaze signals when to brace and which arms must wait. We introduce GazeSafe, a physics-based benchmark for gaze-guided multi-arm safety across seven industrial workspaces (two to four arms, 5 to 34 kilogram loads) with 7,000 training demonstrations, 700 unseen trials, perturbations, and camera cont...

</details>

<details>
<summary>Share</summary>

```
GazeSafe: A Multi-Arm Simulation Benchmark for Gaze-Guided Heavy-Load Assistance

Helping a person hold a heavy load changes standard robot safety.

arXiv: https://arxiv.org/abs/2612.23479

#VLA #robotics
```

</details>

---

### [Collective Robot Learning through Shared Motor Experience](https://arxiv.org/abs/2612.22644)

**Authors:** Zhekai Duan, Kevin Ziyang Xie, Xiangyu Wen, Shikai Geng, Ziyue Xu et al. (8 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.22644) | [PDF](https://arxiv.org/pdf/2612.22644)

<details>
<summary>Abstract</summary>

Deploying generalist vision-language-action (VLA) policies across diverse environments continually generates valuable robot data, from policy rollouts to newly collected demonstrations, yet this experience is largely wasted because multi-view camera videos capture private spaces or are costly to transmit and store centrally. Federated learning (FL) avoids centralizing raw data, but parameter averaging degrades when heterogeneous clients specialize to distinct scenes and tasks. This raises a central question: how can we enable effective federated learning across heterogeneous robot clients with...

</details>

<details>
<summary>Share</summary>

```
Collective Robot Learning through Shared Motor Experience

Deploying generalist vision-language-action (VLA) policies across diverse environments continually generates valuable robot data, from policy rollouts to newly collected demonstrations, yet this experience is largely...

arXiv: https://arxiv.org/abs/2612.22644

#VLA #robotics
```

</details>

---

### [Emerge-ICL: A Unified Interaction Context for Robot Use Agent System](https://arxiv.org/abs/2612.22199)

**Authors:** Ziyang Chen, Longfei Li, Fan Du, Qingchi Yu, Xinrun Xu et al. (12 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.22199) | [PDF](https://arxiv.org/pdf/2612.22199)

<details>
<summary>Abstract</summary>

A pretrained vision-language-action (VLA) policy may propose transporting an object even when the preceding grasp fails. A robot-use agent therefore needs to check what happened before deciding how to execute the next action. We introduce RUA-ICL, a framework that uses reference examples and the robot's execution history to guide these decisions. Its unified interaction context records what the robot observes, what action is proposed, what is executed, and what happens afterward. Reference examples show how actions unfold across a task, while online history provides evidence of progress and fa...

</details>

<details>
<summary>Share</summary>

```
Emerge-ICL: A Unified Interaction Context for Robot Use Agent System

A pretrained vision-language-action (VLA) policy may propose transporting an object even when the preceding grasp fails.

arXiv: https://arxiv.org/abs/2612.22199

#VLA #robotics
```

</details>

---

### [Vision-Grounded Metric Primitives for Precise and Compositional Robotic Manipulation](https://arxiv.org/abs/2612.21781)

**Authors:** Zhongben Gong, Zicheng Huang, Kangwen Sun, Xiaoqun Wu, Mingyang Zhou et al. (6 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.21781) | [PDF](https://arxiv.org/pdf/2612.21781)

<details>
<summary>Abstract</summary>

Robotic manipulation requires both flexible instruction understanding and precise geometric execution, from numerical placement constraints and object-attribute comparisons to ordered multi-step operations. Despite advances in vision-language-action (VLA) models, satisfying explicit metric and compositional constraints remains challenging. We introduce VGMP (Vision-Grounded Metric Primitives), a framework for closed-loop manipulation that reconstructs object-centric geometry from calibrated multi-view RGB-D observations using visual semantic priors and instance segmentation. Each primitive rec...

</details>

<details>
<summary>Share</summary>

```
Vision-Grounded Metric Primitives for Precise and Compositional Robotic Manipulation

Robotic manipulation requires both flexible instruction understanding and precise geometric execution, from numerical placement constraints and object-attribute comparisons to ordered multi-step operations.

arXiv: https://arxiv.org/abs/2612.21781

#VLA #robotics
```

</details>

---

### [Reasoning, Planning, Action: Physical-structured reasoning and dynamic planning for Articulated Object Manipulation Policy Learning](https://arxiv.org/abs/2612.21448)

**Authors:** Yixuan Han, Dan Wang, Xinrui Cui

**Published:** 2026-12-14 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.21448) | [PDF](https://arxiv.org/pdf/2612.21448)

<details>
<summary>Abstract</summary>

Manipulating articulated objects requires knowing what to manipulate, how it moves, and further, how it moves over time. Existing Vision-Language-Action (VLA) policies face challenges in articulated object manipulation due to the lack of physical articulation reasoning. In this work, we introduce ArtVLA, a VLA framework that improves the success rate and robustness of articulated-object manipulation policies. To achieve this, we first conduct Structured Articulation Reasoning to recover part-level location and semantics from 2D observations, and then estimate the articulation parameters of the...

</details>

<details>
<summary>Share</summary>

```
Reasoning, Planning, Action: Physical-structured reasoning and dynamic planning for Articulated Object Manipulation Policy Learning

Manipulating articulated objects requires knowing what to manipulate, how it moves, and further, how it moves over time.

arXiv: https://arxiv.org/abs/2612.21448

#VLA #robotics
```

</details>

---

### ["Subtask Is All You Need" (and some more): A Subtask-Conditioned Control DiT for Robot Manipulation on VLABench](https://arxiv.org/abs/2612.20742)

**Authors:** Amrit Lal Singh, Smarak Kanjilal

**Published:** 2026-12-13 (updated 2026-12-17) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.20742) | [PDF](https://arxiv.org/pdf/2612.20742)

<details>
<summary>Abstract</summary>

Manipulation needs two different capabilities: knowing what objects are and what an instruction asks for, and moving a gripper precisely in a closed loop. Vision-language-action models get both from one large network fine-tuned end to end, and agentic systems keep a frontier language model inside the loop of every task. We separate the two. A frontier vision-language model, prompted with a short library of training examples, does the knowledge work once per episode: from the first image and the instruction it writes a typed plan whose subtasks each name a step kind, an object and a destination...

</details>

<details>
<summary>Share</summary>

```
"Subtask Is All You Need" (and some more): A Subtask-Conditioned Control DiT for Robot Manipulation on VLABench

Manipulation needs two different capabilities: knowing what objects are and what an instruction asks for, and moving a gripper precisely in a closed loop.

arXiv: https://arxiv.org/abs/2612.20742

#VLA #robotics
```

</details>

---

### [Phoenix: Cooperative CPU-GPU Scheduling with Automatic Deadline Discovery for Reliable Physical AI Pipelines](https://arxiv.org/abs/2612.19468)

**Authors:** Vlad-Petru Nitu, Konstantinos Kanellopoulos, Spiros Galanopoulos, Harsh Songara, Ganesh Ananthanarayanan et al. (8 authors)

**Published:** 2026-12-11 | **Categories:** cs.OS, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.19468) | [PDF](https://arxiv.org/pdf/2612.19468)

<details>
<summary>Abstract</summary>

A Physical AI system executes deadline-based pipelines, where missing deadlines might lead to task failure. On a heterogeneous CPU-GPU system shared with other workloads, scheduling decides whether a pipeline meets its deadline. Protecting every pipeline poses two key challenges. First, the deadline of a pipeline depends on the robot, the task, and the scene, yet existing deadline-aware schedulers require the developer to set it manually. Second, enforcing a deadline requires coordination, yet CPU and GPU schedulers work independently and rely on fixed priorities, which favor one pipeline over...

</details>

<details>
<summary>Share</summary>

```
Phoenix: Cooperative CPU-GPU Scheduling with Automatic Deadline Discovery for Reliable Physical AI Pipelines

A Physical AI system executes deadline-based pipelines, where missing deadlines might lead to task failure.

arXiv: https://arxiv.org/abs/2612.19468

#VLA #robotics
```

</details>

---

### [A Generalist via Latent Actions for Real-World Robot Manipulation](https://arxiv.org/abs/2612.18079)

**Authors:** Jung Min Lee, Kyuhwan Shim, Dowon Kim, Jisung Kim, Sihaeng Lee et al. (8 authors)

**Published:** 2026-12-11 (updated 2026-12-17) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.18079) | [PDF](https://arxiv.org/pdf/2612.18079)

<details>
<summary>Abstract</summary>

To assist humans and perform tasks on their behalf, robots must be capable of reliable manipulation across diverse real-world environments. Although vision-language-action (VLA) models have shown promising results toward generalist robot manipulation, they require large-scale action-labeled data, which remain expensive to collect. We introduce GLA, a VLA model pretrained on 14.1k hours of heterogeneous videos using latent action supervision. To this end, we develop MVP-LAM v2, an extension of MVP-LAM that extracts effective training signals from heterogeneous videos. MVP-LAM v2 learns task-rel...

</details>

<details>
<summary>Share</summary>

```
A Generalist via Latent Actions for Real-World Robot Manipulation

To assist humans and perform tasks on their behalf, robots must be capable of reliable manipulation across diverse real-world environments.

arXiv: https://arxiv.org/abs/2612.18079

#VLA #robotics
```

</details>

---

### [Grounding Dexterous World Action Models in Physical Representations](https://arxiv.org/abs/2612.24998)

**Authors:** Chaojian Shi, Xulan Qiu, Hangxu Liu, Kaipeng Fang, Xuekun Jiang et al. (10 authors)

**Published:** 2026-12-15 (updated 2026-12-16) | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.24998) | [PDF](https://arxiv.org/pdf/2612.24998)

<details>
<summary>Abstract</summary>

World action models (WAMs) learn robot policies from the physical priors of video generators by jointly predicting future videos and actions, yet leave the correspondence between the two to be learned implicitly. This suffices for parallel grippers, whose actions translate almost directly into visible motion, but breaks down for dexterous hands, where pixels reflect an action only through hand-object interaction and finger articulation, two processes that images expose only partially. Our key insight is that dexterous video-action correspondence can be physically factorized along these two pro...

</details>

<details>
<summary>Share</summary>

```
Grounding Dexterous World Action Models in Physical Representations

World action models (WAMs) learn robot policies from the physical priors of video generators by jointly predicting future videos and actions, yet leave the correspondence between the two to be learned implicitly.

arXiv: https://arxiv.org/abs/2612.24998

#VLA #robotics
```

</details>

---

### [WeaveVLA: Should Long-Horizon Robot Policies Keep Their Weights Fixed?](https://arxiv.org/abs/2612.24678)

**Authors:** Guodong Du, Wanyu Lin

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.24678) | [PDF](https://arxiv.org/pdf/2612.24678)

<details>
<summary>Abstract</summary>

In long-horizon household manipulation, geometry and contact conditions change even when the skill instruction stays the same. We ask whether adapting weights to the current context improves control over shared static adapters. WeaveVLA fuses the skill instruction, camera images, and robot state before the vision-language Transformer. Two hypernetworks use this shared context to generate the LoRA parameters for the vision-language and action modules of a frozen backbone. We train the hypernetworks through action supervision. Each action query refreshes these parameters once, and all sampling s...

</details>

<details>
<summary>Share</summary>

```
WeaveVLA: Should Long-Horizon Robot Policies Keep Their Weights Fixed?

In long-horizon household manipulation, geometry and contact conditions change even when the skill instruction stays the same.

arXiv: https://arxiv.org/abs/2612.24678

#VLA #robotics
```

</details>

---

### [InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation](https://arxiv.org/abs/2612.21930)

**Authors:** InSpatio Team, Bo Xu, Buqing Nie, Chupeng Liu, Guofeng Zhang et al. (21 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.21930) | [PDF](https://arxiv.org/pdf/2612.21930)

<details>
<summary>Abstract</summary>

Simulation scales robot manipulation data with compute rather than human labor. Given a task scene and a privileged-state planning expert, demonstrations can be generated in parallel without per-trajectory teleoperation. We introduce InSpatio-R2S2R, an open-source real-to-sim-to-real system for developing manipulation policies in simulation and deploying them zero-shot on physical robots. The system automatically estimates arm base poses and camera extrinsics to build calibrated workcell twins, and converts real objects into physics-checked simulation assets from a few photos. It also offers a...

</details>

<details>
<summary>Share</summary>

```
InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation

Simulation scales robot manipulation data with compute rather than human labor.

arXiv: https://arxiv.org/abs/2612.21930

#VLA #robotics
```

</details>

---

### [Learning from Expert Takeovers: Adaptive Single-Stage Post-Training for Closed-Loop Autonomous Driving](https://arxiv.org/abs/2612.17955)

**Authors:** Deqing Liu, Yinfeng Gao, Xueyi Liu, Yiqing Zhang, Xun Yang et al. (13 authors)

**Published:** 2026-12-11 (updated 2026-12-15) | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.17955) | [PDF](https://arxiv.org/pdf/2612.17955)

<details>
<summary>Abstract</summary>

End-to-end driving policies trained on fixed demonstrations suffer from closed-loop distribution shift, where small errors can lead to unseen safety-critical states. Expert takeover data offer targeted corrections for these failures without unsafe trial and error. However, effectively exploiting these data remains challenging: methods based on preference learning lack active exploration, and pipelines that sequentially apply supervised fine-tuning (SFT) and reinforcement learning (RL) are costly and sensitive to SFT initialization. We therefore propose \textbf{Takeover-Driven Supervised-Reinfo...

</details>

<details>
<summary>Share</summary>

```
Learning from Expert Takeovers: Adaptive Single-Stage Post-Training for Closed-Loop Autonomous Driving

End-to-end driving policies trained on fixed demonstrations suffer from closed-loop distribution shift, where small errors can lead to unseen safety-critical states.

arXiv: https://arxiv.org/abs/2612.17955

#VLA #robotics
```

</details>

---
