# Vision-Language-Action Models

Papers on VLAs and vision-language-action architectures for robotics.

**Last updated:** 2026-12-29 22:00 UTC

**Papers shown:** 67 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [NUDGE: Efficient Structured Action Correction for Vision-Language-Action Models under Latency](https://arxiv.org/abs/2612.38437)

**Authors:** Youngjin Hong, Tian Xie, Mingen Li, Hantao Ye, Ross Worobel et al. (8 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★★★★

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.38437) | [PDF](https://arxiv.org/pdf/2612.38437) | [Project Page](https://hongyoungjin.github.io/nudge_website/) | [Code](https://github.com/Hongyoungjin/nudge)

<details>
<summary>Abstract</summary>

Vision-language-action models bring about inference delays that can leave commands based on earlier observations, which leads to a temporal mismatch with the current robot state. We present NUDGE, an efficient per-step action corrector that adjusts delayed VLA commands using current robot state, visual feedback, and recent action history, without any language or VLA hidden features. Rather than predicting an arbitrary action offset, it learns a bounded transform around the VLA's nominal action. We also regularize deviation from the nominal action to prevent action correction from competing wit...

</details>

<details>
<summary>Share</summary>

```
NUDGE: Efficient Structured Action Correction for Vision-Language-Action Models under Latency

Vision-language-action models bring about inference delays that can leave commands based on earlier observations, which leads to a temporal mismatch with the current robot state.

arXiv: https://arxiv.org/abs/2612.38437
Project page: https://hongyoungjin.github.io/nudge_website/
Code: https://github.com/Hongyoungjin/nudge

#VLA #robotics
```

</details>

---

### [S$^2$Ctrl: Speculative Steering for Non-Blocking VLA Control](https://arxiv.org/abs/2612.45130)

**Authors:** Chujie Wang, Yuhao Pan, Sibo He, Zien Wang, Wenchao Xu et al. (7 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.45130) | [PDF](https://arxiv.org/pdf/2612.45130) | [Project Page](https://chujie-wang.github.io/S2Ctrl/)

<details>
<summary>Abstract</summary>

General-purpose vision-language models (VLMs) offer strong semantic understanding and reasoning, yet their high inference latency and potential for harmful interventions limit their deployment in real-time robot control. We introduce S$^2$Ctrl, a speculative steering framework for non-blocking vision-language-action (VLA) control. While the VLA continuously executes actions, S$^2$Ctrl employs an independent VLM for asynchronous lookahead reasoning and a lightweight Cross-Temporal Semantic Alignment (CTSA) module to selectively apply external steering signals based on the current execution stat...

</details>

<details>
<summary>Share</summary>

```
S$^2$Ctrl: Speculative Steering for Non-Blocking VLA Control

General-purpose vision-language models (VLMs) offer strong semantic understanding and reasoning, yet their high inference latency and potential for harmful interventions limit their deployment in real-time robot control.

arXiv: https://arxiv.org/abs/2612.45130
Project page: https://chujie-wang.github.io/S2Ctrl/

#VLA #robotics
```

</details>

---

### [PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps](https://arxiv.org/abs/2612.43639)

**Authors:** Dongyoon Hwang, Dongjin Kim, Byungkun Lee, Kyungmin Lee, Dohyun Lee et al. (8 authors)

**Published:** 2026-12-27 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.43639) | [PDF](https://arxiv.org/pdf/2612.43639) | [Project Page](https://godnpeter.github.io/PointmapVLA-projectpage/)

<details>
<summary>Abstract</summary>

Vision-language-action models (VLAs) often struggle with precise manipulation because image observations do not directly provide the metric 3D geometry of the physical environment. We introduce PointmapVLA, the first VLA pretrained at scale with robot-centric pointmaps for joint 3D spatial understanding and robot control. Because pretrained VLM backbones lack a prior for interpreting pointmaps, we jointly pretrain on pointmap-augmented robot demonstrations and 3D spatial VQA, supervising 3D grounding, metric localization, and spatial relation reasoning alongside action prediction. To support t...

</details>

<details>
<summary>Share</summary>

```
PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps

Vision-language-action models (VLAs) often struggle with precise manipulation because image observations do not directly provide the metric 3D geometry of the physical environment.

arXiv: https://arxiv.org/abs/2612.43639
Project page: https://godnpeter.github.io/PointmapVLA-projectpage/

#VLA #robotics
```

</details>

---

### [MidRobo: Verifiable Data Synthesis and Mid-Training for Embodied Coding Agents](https://arxiv.org/abs/2612.43021)

**Authors:** Hengyu Shi, Cuijie Xu, Yaqing Sheng, Junhao Su, Tianyang Han et al. (13 authors)

**Published:** 2026-12-26 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.43021) | [PDF](https://arxiv.org/pdf/2612.43021) | [Project Page](https://humyushi.github.io/MidRobo/) | [Code](https://github.com/HumyuShi/MidRobo)

<details>
<summary>Abstract</summary>

Pre-trained multimodal foundation models excel at visual reasoning and coding, making executable code a natural hardware-agnostic interface for robot control. Yet general pre-training involves no physical robot interaction. Models are rarely trained to map visual observations into closed-loop 3D action trajectories or adapt to execution feedback, leaving a wide distribution gap before physical manipulation. Existing Vision-Language-Action (VLA) models and open-weight robot agents largely rely on teacher distillation or in-domain post-training coupled to target evaluation setups to cross this g...

</details>

<details>
<summary>Share</summary>

```
MidRobo: Verifiable Data Synthesis and Mid-Training for Embodied Coding Agents

Pre-trained multimodal foundation models excel at visual reasoning and coding, making executable code a natural hardware-agnostic interface for robot control.

arXiv: https://arxiv.org/abs/2612.43021
Project page: https://humyushi.github.io/MidRobo/
Code: https://github.com/HumyuShi/MidRobo

#VLA #robotics
```

</details>

---

### [WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454)

**Authors:** Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo et al. (9 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.41454) | [PDF](https://arxiv.org/pdf/2612.41454) | [Code](https://github.com/iPPLab/WAM-vs-VLA)

<details>
<summary>Abstract</summary>

Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA and W-WAM, on the same robot demonstrations and training schedules. Following Fast-WAM, W-WAM predict...

</details>

<details>
<summary>Share</summary>

```
WAM Beats VLA on Most Tasks in a Controlled Comparison

Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data.

arXiv: https://arxiv.org/abs/2612.41454
Code: https://github.com/iPPLab/WAM-vs-VLA

#VLA #robotics
```

</details>

---

### [PlanSpan: Learning Adaptive Execution Horizons for Vision-Language-Action Models](https://arxiv.org/abs/2612.36206)

**Authors:** Aleksandar Krnjaic, Guodong Long, Dinh Dang Khoa Le, Dikai Liu

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.36206) | [PDF](https://arxiv.org/pdf/2612.36206) | [Project Page](https://alek5k.github.io/plan_span/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have demonstrated strong performance in robotic manipulation, yet the conditions under which a given execution horizon maximises task success are an open research question. The execution horizon sets how many actions the robot takes before incorporating a new observation, resulting in a trade-off between timely corrections at short horizons and coordinated motion with less frequent inference at long horizons. State-of-the-art methods for adapting VLA execution horizons often use visual or motion cue heuristics derived from demonstrations to predict a horizon...

</details>

<details>
<summary>Share</summary>

```
PlanSpan: Learning Adaptive Execution Horizons for Vision-Language-Action Models

Vision-language-action (VLA) models have demonstrated strong performance in robotic manipulation, yet the conditions under which a given execution horizon maximises task success are an open research question.

arXiv: https://arxiv.org/abs/2612.36206
Project page: https://alek5k.github.io/plan_span/

#VLA #robotics
```

</details>

---

### [Knowing Is Not Doing: Reducing the Knowing-Doing Gap of Driving VLAs with Attention-Guided Distillation](https://arxiv.org/abs/2612.36909)

**Authors:** Shamoun Gergi, Truls Nyberg, Yunus Emre Sahin, Olov Andersson

**Published:** 2026-12-22 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.36909) | [PDF](https://arxiv.org/pdf/2612.36909) | [Project Page](https://gergi.tech/rawd)

<details>
<summary>Abstract</summary>

Recent driving vision-language-action models (VLAs) are trained to predict explicit spatiotemporal information about their surroundings. However, our analysis reveals that this knowledge does not always translate into safe actions. For example, in roughly one-third of Qwen-Drive's NAVSIM navtest collisions, its planned trajectory intersects its own forecasts of surrounding vehicles. This suggests that the VLA's scene representation contains collision-relevant information that its action expert does not reliably act on. We demonstrate this knowing-doing gap for two recent VLAs with different ty...

</details>

<details>
<summary>Share</summary>

```
Knowing Is Not Doing: Reducing the Knowing-Doing Gap of Driving VLAs with Attention-Guided Distillation

Recent driving vision-language-action models (VLAs) are trained to predict explicit spatiotemporal information about their surroundings.

arXiv: https://arxiv.org/abs/2612.36909
Project page: https://gergi.tech/rawd

#VLA #robotics
```

</details>

---

### [Paidex: Dense Interaction Caption is All You Need](https://arxiv.org/abs/2612.44304)

**Authors:** Primotion Team, Shiyi Liang, Xinpan Meng, Tong Lin, Haisen He et al. (16 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.44304) | [PDF](https://arxiv.org/pdf/2612.44304) | [Project Page](https://primotion-ai.github.io/Paidex/)

<details>
<summary>Abstract</summary>

What limits the scalability of dexterous manipulation pretraining from egocentric human demonstrations? A single task description can span many hand movements, allowing a policy to predict actions from visual cues alone. More videos may reinforce these shortcuts and limit generalization. We introduce Paidex, a vision-language-action model pretrained on approximately 200,000 hours of egocentric human demonstrations. We align hand trajectories with automatically generated Dense Interaction Captions describing the scene and each hand's actions and targets. These captions distinguish actions withi...

</details>

<details>
<summary>Share</summary>

```
Paidex: Dense Interaction Caption is All You Need

What limits the scalability of dexterous manipulation pretraining from egocentric human demonstrations?

arXiv: https://arxiv.org/abs/2612.44304
Project page: https://primotion-ai.github.io/Paidex/

#VLA #robotics
```

</details>

---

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

### [PIVOT: Reference-Calibrated Progress from Vision-Language-Action Representations](https://arxiv.org/abs/2612.36440)

**Authors:** Anda He, Haojian Huang

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.36440) | [PDF](https://arxiv.org/pdf/2612.36440) | [Project Page](https://anda-he.github.io/PIVOT-Web/)

<details>
<summary>Abstract</summary>

Fine-grained task-progress estimation is central to process reward modeling for robot manipulation: feedback must recognize milestones such as securing a grasp and distinguish continued holding from an object slipping. Existing progress estimators often track the broad temporal arc of an execution yet struggle to separate visually similar states with markedly different task progress. We introduce PIVOT, which constructs fine-grained progress feedback from frozen vision-language-action (VLA) representations using a single successful demonstration. Its core mechanism combines the task stage infe...

</details>

<details>
<summary>Share</summary>

```
PIVOT: Reference-Calibrated Progress from Vision-Language-Action Representations

Fine-grained task-progress estimation is central to process reward modeling for robot manipulation: feedback must recognize milestones such as securing a grasp and distinguish continued holding from an object slipping.

arXiv: https://arxiv.org/abs/2612.36440
Project page: https://anda-he.github.io/PIVOT-Web/

#VLA #robotics
```

</details>

---

### [Raiden: Multi-Modal Data Collection and Digital-Twin Policy Evaluation for Bimanual YAMs](https://arxiv.org/abs/2612.36361)

**Authors:** TRI Raiden Team, Anthony Liang, Isabella Huang, Shun Iwase, Muhammad Zubair Irshad et al. (28 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.36361) | [PDF](https://arxiv.org/pdf/2612.36361) | [Project Page](https://raiden.tri.global)

<details>
<summary>Abstract</summary>

Progress in robot learning relies on collecting demonstrations and evaluating policies, and both demand substantial engineering effort before producing results. We present Raiden, an open-source toolkit for bimanual YAM arms that lowers this cost on both sides. For data collection, it handles camera calibration, multi-modal perception, and teleoperation. For evaluation, it provides policy serving, controlled initial conditions, scoring, and statistically rigorous comparisons. We also present its counterpart, Raiden-Sim, which runs the same pipeline unchanged on a digital twin of the station, s...

</details>

<details>
<summary>Share</summary>

```
Raiden: Multi-Modal Data Collection and Digital-Twin Policy Evaluation for Bimanual YAMs

Progress in robot learning relies on collecting demonstrations and evaluating policies, and both demand substantial engineering effort before producing results.

arXiv: https://arxiv.org/abs/2612.36361
Project page: https://raiden.tri.global

#VLA #robotics
```

</details>

---

### [MemSeek: Learning Whole-Body Search and Spatial-Memory Recall for Humanoid VLAs](https://arxiv.org/abs/2612.36166)

**Authors:** Daesol Cho, Wontaek Kim, Donghoon Baek, Jeongeun Park, Jinwoong Park et al. (17 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.36166) | [PDF](https://arxiv.org/pdf/2612.36166) | [Project Page](https://dscho1234.github.io/MemSeek/)

<details>
<summary>Abstract</summary>

Everyday tasks are often partially observable, and people handle them by finding unobserved objects through active perception and returning to observed ones through spatial memory. However, prior robot policies focus on only one of the two. We hypothesize that coordinating visual search and memory-guided return within one vision-language-action (VLA) policy improves task performance over either ability alone. Coordinating the two is challenging because the same body and gaze motions draw on different information: the current image during search and the memory of an object outside the image dur...

</details>

<details>
<summary>Share</summary>

```
MemSeek: Learning Whole-Body Search and Spatial-Memory Recall for Humanoid VLAs

Everyday tasks are often partially observable, and people handle them by finding unobserved objects through active perception and returning to observed ones through spatial memory.

arXiv: https://arxiv.org/abs/2612.36166
Project page: https://dscho1234.github.io/MemSeek/

#VLA #robotics
```

</details>

---

### [PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377)

**Authors:** Chongyu Fan, Gaowen Liu, Ramana Rao Kompella, Sijia Liu

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.45377) | [PDF](https://arxiv.org/pdf/2612.45377)

<details>
<summary>Abstract</summary>

Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control. End-to-end policies, i.e., vision-language-action models (VLAs) and world-action models (WAMs), entangle 3D geometry and kinematics inside their weights and degrade under spatial perturbations. Frontier-model agents incur high API costs and latency. Compact vision-language model (VLM) agents rely on external SAM 3 detectors and auxiliary VLAs, or discretize outputs into coarse step tokens. We introduce PodeRUA, a robot-use agent (RUA) built on code at every stage...

</details>

<details>
<summary>Share</summary>

```
PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents

Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control.

arXiv: https://arxiv.org/abs/2612.45377

#VLA #robotics
```

</details>

---

### [CAPO: Real-World Reinforcement Learning for VLA via Corrective Adjoint Policy Optimization](https://arxiv.org/abs/2612.44465)

**Authors:** Guojin Zhong, Weiyao Zhang, Xingyao Lin, Tianyi Lu, Shengqi Xu et al. (8 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44465) | [PDF](https://arxiv.org/pdf/2612.44465)

<details>
<summary>Abstract</summary>

Human-in-the-Loop Reinforcement Learning (HiL-RL) offers a practical route for adapting Vision-Language-Action (VLA) models through real-world interaction guided by human interventions. Yet effectively leveraging these interventions remains challenging, their corrective signals must first support informative value learning and then be translated into effective updates of the VLA's multi-step flow policy. To address these challenges, we propose Corrective Adjoint Policy Optimization (CAPO), a real-world RL framework that couples Corrective Value Learning (CVL) with Adjoint-based Policy Optimiza...

</details>

<details>
<summary>Share</summary>

```
CAPO: Real-World Reinforcement Learning for VLA via Corrective Adjoint Policy Optimization

Human-in-the-Loop Reinforcement Learning (HiL-RL) offers a practical route for adapting Vision-Language-Action (VLA) models through real-world interaction guided by human interventions.

arXiv: https://arxiv.org/abs/2612.44465

#VLA #robotics
```

</details>

---

### [ACA: Adaptive Action Chunking for Efficient Vision-Language-Action Asynchronous Inference](https://arxiv.org/abs/2612.44403)

**Authors:** Sifan Zhou, Ao Li, Hongbo Gao, Yicheng Tang, Yumeng Ji et al. (11 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44403) | [PDF](https://arxiv.org/pdf/2612.44403)

<details>
<summary>Abstract</summary>

In real-time vision-language-action (VLA) execution, adaptive action chunking determines not only how long the robot executes without new feedback, but also the time window available to hide the latency of the next asynchronous inference. Given the selected chunk length, the inference start time must be carefully scheduled: starting too early leads to stale observations and premature results that remain buffered until handover, whereas starting too late risks delaying the next prediction and stalling robot execution. We present ACA, a training-free framework for Adaptive Action Chunking for VL...

</details>

<details>
<summary>Share</summary>

```
ACA: Adaptive Action Chunking for Efficient Vision-Language-Action Asynchronous Inference

In real-time vision-language-action (VLA) execution, adaptive action chunking determines not only how long the robot executes without new feedback, but also the time window available to hide the latency of the next as...

arXiv: https://arxiv.org/abs/2612.44403

#VLA #robotics
```

</details>

---

### [XMan-VLA: Training and Execution Recipesfor Everyday Humanoid Manipulation](https://arxiv.org/abs/2612.44350)

**Authors:** Guodong Zhang, Fangyu Sun, Ao Shen, Tengyu Hou, Zhongyuan Liu et al. (13 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44350) | [PDF](https://arxiv.org/pdf/2612.44350)

<details>
<summary>Abstract</summary>

Adapting a pretrained vision-language-action (VLA) model to a humanoid requires the robot to coordinate its body, identify the requested object, and recover from errors during execution. We present XMan-VLA, a three-stage system for autonomous drink retrieval on the AgiBot X2. First, we align the policy to X2's kinematics using language-conditioned motion data without images. Second, we fine-tune it on robot demonstrations with target-region supervision, action-validity masks, and a kinematic loss. Third, we align action chunks with observation timestamps, incorporate expert corrections throug...

</details>

<details>
<summary>Share</summary>

```
XMan-VLA: Training and Execution Recipesfor Everyday Humanoid Manipulation

Adapting a pretrained vision-language-action (VLA) model to a humanoid requires the robot to coordinate its body, identify the requested object, and recover from errors during execution.

arXiv: https://arxiv.org/abs/2612.44350

#VLA #robotics
```

</details>

---

### [RoboNCAP: Would Your Robot Brake for a Hand? Contact, Recovery and Indirect Risk in Robot Manipulation](https://arxiv.org/abs/2612.44596)

**Authors:** Hai Yang, Anqing Jiang, Wenliang Su, Han Wang, Shuo Wang et al. (9 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.44596) | [PDF](https://arxiv.org/pdf/2612.44596) | [Project Page](https://blog.yanghai.xyz/RoboNCAP-Project/)

<details>
<summary>Abstract</summary>

A robot can finish a task by pushing past a hand. It can also turn on a stove without touching the hand resting on the burner. We introduce RoboNCAP, a simulation protocol that adapts three ideas from automotive safety assessment to manipulation: standardized encounters, paired controls and a rating limited by the weakest area. We ask whether a robot brakes for a hand, resumes work after the hand leaves, and avoids hazards mediated by objects or appliances. In RoboNCAP Mini, all 594 eligible path encounters across eight unshielded vision-language-action policies involved contact; we attributed...

</details>

<details>
<summary>Share</summary>

```
RoboNCAP: Would Your Robot Brake for a Hand? Contact, Recovery and Indirect Risk in Robot Manipulation

A robot can finish a task by pushing past a hand.

arXiv: https://arxiv.org/abs/2612.44596
Project page: https://blog.yanghai.xyz/RoboNCAP-Project/

#VLA #robotics
```

</details>

---

### [Depth-Only Adaptation of a Pretrained Vision-Language-Action Model via Paired RGB-Depth Images](https://arxiv.org/abs/2612.44319)

**Authors:** Yechan Seo, Jae Hun Hwang, Hong-In Won

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44319) | [PDF](https://arxiv.org/pdf/2612.44319)

<details>
<summary>Abstract</summary>

Can a robot policy trained on color images perform the same tasks using depth images alone? We use paired color (RGB) and depth images to adapt the visual encoder of $π_{0.5}$, a vision-language-action model already trained on the LIBERO tasks. For each patch of a depth image, the new encoder learns to reproduce the feature vector that the original encoder assigns to the corresponding color patch. This training uses no action labels and leaves the language and action components unchanged. In 2,000 matched simulation trials, the success rates are 96.3% for depth alone and 96.2% for RGB. With im...

</details>

<details>
<summary>Share</summary>

```
Depth-Only Adaptation of a Pretrained Vision-Language-Action Model via Paired RGB-Depth Images

Can a robot policy trained on color images perform the same tasks using depth images alone?

arXiv: https://arxiv.org/abs/2612.44319

#VLA #robotics
```

</details>

---

### [FARVLA: A Force-Aligned Real2Sim2Real Pipeline with Residual Reinforcement Learning for Force-Aware VLA Models](https://arxiv.org/abs/2612.43532)

**Authors:** Jiawei Gu, Yao Li, Shikun Lyu, Yuxuan Xiao, Yanyong Zhang

**Published:** 2026-12-27 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.43532) | [PDF](https://arxiv.org/pdf/2612.43532)

<details>
<summary>Abstract</summary>

Force-aware vision-language-action (VLA) models learn contact-rich manipulation from demonstrations, but collecting additional real-world interactions for reinforcement learning (RL) is costly. Training in simulation offers a way to refine these policies, yet discrepancies between simulated and real force feedback hinder transfer. We present FARVLA, a Real2Sim2Real framework that trains a gated residual policy entirely in simulation. We replay real demonstrations in simulation and train domain-specific encoders to predict future real forces and align trends across paired trajectories. A force-...

</details>

<details>
<summary>Share</summary>

```
FARVLA: A Force-Aligned Real2Sim2Real Pipeline with Residual Reinforcement Learning for Force-Aware VLA Models

Force-aware vision-language-action (VLA) models learn contact-rich manipulation from demonstrations, but collecting additional real-world interactions for reinforcement learning (RL) is costly.

arXiv: https://arxiv.org/abs/2612.43532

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

### [WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models](https://arxiv.org/abs/2612.41035)

**Authors:** Hankyeol Kim, Jinwoo Park, Woojun Lee, Jaeik Park, Pilsung Kang

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.41035) | [PDF](https://arxiv.org/pdf/2612.41035)

<details>
<summary>Abstract</summary>

In Weight Space Programming, a large language model writes a program that computes a weight update. To assess the potential of this approach for efficient and stable robot learning, we test how well edits transfer across tasks and which skills the robot retains. We study a program that edits one visual projection in a vision-language-action policy. It uses the projection's original output on a clean image as the target for a perturbed image of the same state. Our experiments with SmolVLA and X-VLA on LIBERO and Meta-World distinguish reuse of the editing rule from reuse of the update itself. U...

</details>

<details>
<summary>Share</summary>

```
WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models

In Weight Space Programming, a large language model writes a program that computes a weight update.

arXiv: https://arxiv.org/abs/2612.41035

#VLA #robotics
```

</details>

---

### [$η_0$: On the Emergence of Robot Use Capabilities in Agentic Models](https://arxiv.org/abs/2612.40976)

**Authors:** Yifei Zhang, Zezheng Huai, Jinhao Wu, Yitong Chen, Yubang Wang et al. (26 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.40976) | [PDF](https://arxiv.org/pdf/2612.40976) | [Code](https://github.com/OpenMOSS/OpenETA)

<details>
<summary>Abstract</summary>

We introduce $η_0$ (ETA0), a 27B agentic model for robot use. In the ETA System, $η_0$ controls simulated and physical robots through a shared interface called OpenETA. Given a goal, the model decides what to measure and how to move the robot, then uses the result of each motion to revise its plan. To study which capabilities emerge from simulated experience alone, we fine-tune the base model directly on 2,083 successful trajectories from 38 LIBERO tasks. This raises success on 24 RoboCasa kitchen tasks from 25.0% to 50.4%. On a physical Franka arm, the simulation-only variant finds a block mo...

</details>

<details>
<summary>Share</summary>

```
$η_0$: On the Emergence of Robot Use Capabilities in Agentic Models

We introduce $η_0$ (ETA0), a 27B agentic model for robot use.

arXiv: https://arxiv.org/abs/2612.40976
Code: https://github.com/OpenMOSS/OpenETA

#VLA #robotics
```

</details>

---

### [SuTaR: Surrogate-Guided Tactile Residual Learning for Vision-Language-Action Models](https://arxiv.org/abs/2612.40558)

**Authors:** Bo Yin, Jingyun Chang, Yifan Chen, Kaiyou Song

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.40558) | [PDF](https://arxiv.org/pdf/2612.40558)

<details>
<summary>Abstract</summary>

Adapting pretrained vision-language-action (VLA) models to contact-rich manipulation with limited tactile demonstrations remains challenging. Action-level supervision provides only indirect guidance on how tactile features should modify the policy's predictions. We introduce Surrogate-Guided Tactile Residual Learning (SuTaR), a post-training method that constructs explicit supervision for tactile residuals. SuTaR reuses a frozen pretrained tactile encoder and integrates its features through lightweight adapters that add contact-conditioned residuals to intermediate action-expert features. Duri...

</details>

<details>
<summary>Share</summary>

```
SuTaR: Surrogate-Guided Tactile Residual Learning for Vision-Language-Action Models

Adapting pretrained vision-language-action (VLA) models to contact-rich manipulation with limited tactile demonstrations remains challenging.

arXiv: https://arxiv.org/abs/2612.40558

#VLA #robotics
```

</details>

---

### [GRAM: Geometric Relational Action Model for Robotic Manipulation](https://arxiv.org/abs/2612.40603)

**Authors:** Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue, Jiawang Bai et al. (8 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.40603) | [PDF](https://arxiv.org/pdf/2612.40603) | [Project Page](https://xpeng-robotics.github.io/gram/)

<details>
<summary>Abstract</summary>

Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided. To address this limitation, we propose a Geometric Relational Action Model (GRAM), a unified model that integrates geometric perception, relational modeling, and action proposal generation. Building on geometric f...

</details>

<details>
<summary>Share</summary>

```
GRAM: Geometric Relational Action Model for Robotic Manipulation

Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics.

arXiv: https://arxiv.org/abs/2612.40603
Project page: https://xpeng-robotics.github.io/gram/

#VLA #robotics
```

</details>

---

### [MARLIN-VLA: Motion-Aware Representation Learning with Intermediate-Layer Networks for Disturbed Docking](https://arxiv.org/abs/2612.39048)

**Authors:** Qiulin Ding, Yue Jin, Aoming Liang, Wenkang Ji, Dashuai Chen et al. (11 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.39048) | [PDF](https://arxiv.org/pdf/2612.39048)

<details>
<summary>Abstract</summary>

Vision-language-action models show strong capabilities in manipulation tasks, but they struggle with fine manipulation when targets undergo wind disturbances. Docking manipulation is a representative and challenging task. This paper introduces MARLIN-VLA to address this challenge through two complementary mechanisms. A simulated event-like motion map injects temporal motion cues from causal RGB inputs. Intermediate hidden-layer auxiliary supervision anchors physical docking geometry. In simulation, MARLIN-VLA improves strict docking success from 23.1% to 46.9% on OpenVLA-OFT, from 11.1% to 27....

</details>

<details>
<summary>Share</summary>

```
MARLIN-VLA: Motion-Aware Representation Learning with Intermediate-Layer Networks for Disturbed Docking

Vision-language-action models show strong capabilities in manipulation tasks, but they struggle with fine manipulation when targets undergo wind disturbances.

arXiv: https://arxiv.org/abs/2612.39048

#VLA #robotics
```

</details>

---

### [PipeKV: Low-Latency Inference for Flow-Matching Robot Policies via Progressive KV Refresh](https://arxiv.org/abs/2612.37657)

**Authors:** Di Wu, Xiaohui Wang, Rongtian Shen, Lihao Shang, Zhiwei Feng

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.37657) | [PDF](https://arxiv.org/pdf/2612.37657) | [Project Page](https://wu-didi.github.io/PipeKV/)

<details>
<summary>Abstract</summary>

Real-time robotic manipulation requires rapid action updates, yet the inference latency of vision-language-action (VLA) policies and world-action models (WAMs) constrains closed-loop responsiveness. To address this limitation, we propose PipeKV, a progressive KV refresh framework for robotic policies built on a decoupled architecture comprising a conditional backbone and an action expert, where conditioning information is conveyed through layer-wise key-value (KV) caches. PipeKV leverages historical KV caches to initiate the action expert before the current observation has been fully encoded,...

</details>

<details>
<summary>Share</summary>

```
PipeKV: Low-Latency Inference for Flow-Matching Robot Policies via Progressive KV Refresh

Real-time robotic manipulation requires rapid action updates, yet the inference latency of vision-language-action (VLA) policies and world-action models (WAMs) constrains closed-loop responsiveness.

arXiv: https://arxiv.org/abs/2612.37657
Project page: https://wu-didi.github.io/PipeKV/

#VLA #robotics
```

</details>

---

### [Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](https://arxiv.org/abs/2612.37610)

**Authors:** Geyi Fan, Yuji Wang, Yi Su, Tong Zhang, Shilin Ma et al. (8 authors)

**Published:** 2026-12-22 (updated 2026-12-23) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.37610) | [PDF](https://arxiv.org/pdf/2612.37610) | [Project Page](https://geyi-fan.github.io/Talk2Switch/)

<details>
<summary>Abstract</summary>

When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic systems remain limited in accounting for interaction history and physical constraints. We introduce Talk2Switch, a benchmark comprising LIBERO-Goal-Switch for non-reset task switching and Audio-Switch for spoken interaction. We define Instruction Success Rate (Instr. SR), measuring whether the revised goal is achieved and...

</details>

<details>
<summary>Share</summary>

```
Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent

When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment.

arXiv: https://arxiv.org/abs/2612.37610
Project page: https://geyi-fan.github.io/Talk2Switch/

#VLA #robotics
```

</details>

---

### [PER: Learning Active Perception for Bimanual Manipulation via Role and Viewpoint Prediction](https://arxiv.org/abs/2612.37531)

**Authors:** Wenjiang Xu, Yanan Hao, Pengfei Yi, Yingjie Ma, Wanting Li

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.37531) | [PDF](https://arxiv.org/pdf/2612.37531) | [Project Page](https://hea1or.github.io/PER/)

<details>
<summary>Abstract</summary>

Vision--language--action (VLA) policies predict robot actions from visual feedback and language instructions. On common bimanual robot platforms, task-relevant regions often occupy few pixels in the distant head-camera view. As the arms move, these regions can also become occluded or fall outside the wrist cameras' fields of view. We propose PER, a bimanual VLA framework that integrates active perception and manipulation. During single-arm manipulation, PER assigns the other arm to observation so that its wrist camera follows the manipulating gripper and provides close-up views of task-relevan...

</details>

<details>
<summary>Share</summary>

```
PER: Learning Active Perception for Bimanual Manipulation via Role and Viewpoint Prediction

Vision--language--action (VLA) policies predict robot actions from visual feedback and language instructions.

arXiv: https://arxiv.org/abs/2612.37531
Project page: https://hea1or.github.io/PER/

#VLA #robotics
```

</details>

---

### [Learning to Generalize across Visual Domains for Vision-Language-Action Models](https://arxiv.org/abs/2612.37227)

**Authors:** Haoyu Zhang, Yiyang Chen, Yuwei Wu, Mingyang Gao, Guoxi Zhang et al. (10 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.37227) | [PDF](https://arxiv.org/pdf/2612.37227)

<details>
<summary>Abstract</summary>

While Vision-Language-Action (VLA) models excel at mapping multimodal inputs to complex robotic actions within their training distributions, their success drops sharply under novel visual shifts (e.g., altered lighting or shifted camera poses), where fine-tuning requires costly target-domain data or gradient updates that hinder rapid deployment. To address this, we present COMET, a COndition-aware METa-learning framework that adapts VLA models to out-of-distribution visual domains. Specifically, we optimize a hypernetwork end-to-end across diverse visual domains using the action objective of t...

</details>

<details>
<summary>Share</summary>

```
Learning to Generalize across Visual Domains for Vision-Language-Action Models

While Vision-Language-Action (VLA) models excel at mapping multimodal inputs to complex robotic actions within their training distributions, their success drops sharply under novel visual shifts (e.g., altered lightin...

arXiv: https://arxiv.org/abs/2612.37227

#VLA #robotics
```

</details>

---

### [Alignment-Keyed Replay: Retrieving by Execution Phase to Specialize Vision-Language-Action Models](https://arxiv.org/abs/2612.36454)

**Authors:** Mateo Andrés Valcárcel Ríos, Eleni Dimitra Papadopoulou, Gabriel Esteban Quiñones Morales, Akira Tatsuya Shigemori, Mariana Isabel Cifuentes Robledo et al. (6 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.36454) | [PDF](https://arxiv.org/pdf/2612.36454)

<details>
<summary>Abstract</summary>

When a robot specializes a pretrained policy by replaying past experience, the replayed samples should match what the robot is doing, not merely what it sees. A recent experience-replay method for vision-language-action (VLA) models retrieves stored samples by cosine similarity between frozen visual embeddings, so frames from different stages of a manipulation that look alike, such as approaching an object and retreating from it, can retrieve each other. We propose phase-aware replay, which changes only the key that ranks replay candidates. To separate the stage of execution from appearance, a...

</details>

<details>
<summary>Share</summary>

```
Alignment-Keyed Replay: Retrieving by Execution Phase to Specialize Vision-Language-Action Models

When a robot specializes a pretrained policy by replaying past experience, the replayed samples should match what the robot is doing, not merely what it sees.

arXiv: https://arxiv.org/abs/2612.36454

#VLA #robotics
```

</details>

---

### [Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting](https://arxiv.org/abs/2612.36153)

**Authors:** Donghwan Kim, Taewook Kang, Hyeonbeom Choi, Jonghyun Choi, Tae-Kyun Kim

**Published:** 2026-12-22 | **Categories:** cs.CV, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.36153) | [PDF](https://arxiv.org/pdf/2612.36153)

<details>
<summary>Abstract</summary>

Test-time scaling (TTS) has recently emerged as a powerful paradigm for improving Vision-Language-Action (VLA) models without requiring expensive fine-tuning. However, existing TTS approaches typically rely on training external verifiers or are strictly limited to autoregressive action decoders. To address these limitations, we introduce Likelihood-Based Visual Prompting (LVP), a training-free, verifier-free test-time scaling framework and reveal that generalist VLA policies can serve as their own inherent verifiers. LVP first projects action candidates directly into the 2D image space via per...

</details>

<details>
<summary>Share</summary>

```
Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting

Test-time scaling (TTS) has recently emerged as a powerful paradigm for improving Vision-Language-Action (VLA) models without requiring expensive fine-tuning.

arXiv: https://arxiv.org/abs/2612.36153

#VLA #robotics
```

</details>

---

### [From VLA to WAM: Rethinking Hardware Architecture Design for Embodied AI](https://arxiv.org/abs/2612.43411)

**Authors:** Zeyu Guo, He Zhu, Yihang Fu, Yilai Chen, Hao Lou et al. (16 authors)

**Published:** 2026-12-27 | **Categories:** cs.AR, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.43411) | [PDF](https://arxiv.org/pdf/2612.43411)

<details>
<summary>Abstract</summary>

Embodied AI is emerging as a key enabler of intelligent systems that interact with the physical world. As embodied AI evolves from vision-language-action (VLA) models to world-action models (WAMs), an important architectural question arises: which hardware architecture could remain effective as these workloads evolve? In this paper, we characterize six VLAs and nine WAMs on two generations of mobile SoCs, Nvidia Jetson AGX Orin and Thor. Despite their diverse inference workflows, both model families exhibit predominantly memory-bound execution due to limited weight reuse in their dominant matr...

</details>

<details>
<summary>Share</summary>

```
From VLA to WAM: Rethinking Hardware Architecture Design for Embodied AI

Embodied AI is emerging as a key enabler of intelligent systems that interact with the physical world.

arXiv: https://arxiv.org/abs/2612.43411

#VLA #robotics
```

</details>

---

### [Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games](https://arxiv.org/abs/2612.43281)

**Authors:** Benedikt Schink, Matin Urdu, Arian Urdu, Wayne Chi, Stephanie Milani et al. (11 authors)

**Published:** 2026-12-27 | **Categories:** cs.LG, cs.AI, cs.CL | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.43281) | [PDF](https://arxiv.org/pdf/2612.43281)

<details>
<summary>Abstract</summary>

Agents are rapidly acquiring capabilities towards embodied, real-world tasks where they must act in real-time, leveraging past experience towards use in unfamiliar environments. Video games provide a challenging, human-curated suite of environments. Current gaming benchmarks use popular games, which makes the amount of overlap with frontier models' training data unclear. We introduce Generalist Gaming Agents (GG Agents), a real-time continual learning benchmark consisting of 100 real-time games across more than 10 genres. These games were selected as the hardest games from each genre from a pr...

</details>

<details>
<summary>Share</summary>

```
Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games

Agents are rapidly acquiring capabilities towards embodied, real-world tasks where they must act in real-time, leveraging past experience towards use in unfamiliar environments.

arXiv: https://arxiv.org/abs/2612.43281

#VLA #robotics
```

</details>

---

### [MoEAD: Efficient Heterogeneous Behavior Mixture-of-Experts for Real-Time End-to-End Diffusion Driving](https://arxiv.org/abs/2612.43201)

**Authors:** Runxi Zhang, Hengke Chen, Wenlong Liao, Hui Xue, Wenhao Li et al. (6 authors)

**Published:** 2026-12-23 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.43201) | [PDF](https://arxiv.org/pdf/2612.43201) | [Code](https://github.com/COOWAI/MoEAD)

<details>
<summary>Abstract</summary>

The computational and memory demands of billion-parameter vision-language-action (VLA) foundation models create a growing efficiency gap for real-time autonomous driving. We investigate how architectural specialization and shared computation can improve planning performance without scaling model size. We propose MoEAD, an efficient heterogeneous mixture-of-experts framework for end-to-end diffusion driving. With only 12.56M trainable parameters atop a frozen ResNet-34 backbone, MoEAD combines a shared diffusion base with four behavior-specific experts through per-trajectory Top-2 routing, gene...

</details>

<details>
<summary>Share</summary>

```
MoEAD: Efficient Heterogeneous Behavior Mixture-of-Experts for Real-Time End-to-End Diffusion Driving

The computational and memory demands of billion-parameter vision-language-action (VLA) foundation models create a growing efficiency gap for real-time autonomous driving.

arXiv: https://arxiv.org/abs/2612.43201
Code: https://github.com/COOWAI/MoEAD

#VLA #robotics
```

</details>

---

### [ReTranDrive: A Reinforced Transition-Aware Framework for Vision-Language-Action Autonomous Driving](https://arxiv.org/abs/2612.38559)

**Authors:** Rongjing Wang, Ji Song, Hao Chen, Yanghui Lin, Liang Zheng et al. (7 authors)

**Published:** 2026-12-23 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.38559) | [PDF](https://arxiv.org/pdf/2612.38559) | [Code](https://github.com/AFARI-Research/ReTranDrive)

<details>
<summary>Abstract</summary>

Autonomous driving policies are commonly optimized by evaluating the quality of each predicted plan in isolation, despite being executed through continuous replanning. This formulation overlooks a distinct aspect of sequential decision-making: the quality of transitions between consecutive plans. As a result, a planner can produce individually high-quality trajectories while exhibiting unstable behavior over time, repeatedly altering its intended motion without a corresponding change in the scene. The missing ingredient is an explicit objective over inter-plan transitions, capturing whether su...

</details>

<details>
<summary>Share</summary>

```
ReTranDrive: A Reinforced Transition-Aware Framework for Vision-Language-Action Autonomous Driving

Autonomous driving policies are commonly optimized by evaluating the quality of each predicted plan in isolation, despite being executed through continuous replanning.

arXiv: https://arxiv.org/abs/2612.38559
Code: https://github.com/AFARI-Research/ReTranDrive

#VLA #robotics
```

</details>

---

### [AlphaBrain 2.0: A Brain-Inspired Embodied Foundation Model with Ultra-Long Memory and Safe Control](https://arxiv.org/abs/2612.45040)

**Authors:** AI2 Robotics XLab Team

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.45040) | [PDF](https://arxiv.org/pdf/2612.45040)

<details>
<summary>Abstract</summary>

Scaling generalist vision-language-action (VLA) foundation models to diverse robots and long-horizon real-world tasks requires more than raw data volume. Existing policies remain constrained by noisy, unaligned multi-source trajectories that cap pretraining quality, closed language-only interfaces isolated from planning agents, and stateless or linearly growing history mechanisms that break down over extended horizons. We propose AlphaBrain 2.0, an embodied foundation model pairing a vision-language backbone with a geometry-aware flow-matching action expert via two-stage pretraining. First, to...

</details>

<details>
<summary>Share</summary>

```
AlphaBrain 2.0: A Brain-Inspired Embodied Foundation Model with Ultra-Long Memory and Safe Control

Scaling generalist vision-language-action (VLA) foundation models to diverse robots and long-horizon real-world tasks requires more than raw data volume.

arXiv: https://arxiv.org/abs/2612.45040

#VLA #robotics
```

</details>

---

### [Giving LLM Agents a Body: Zero-Shot Whole-Body Operation of Humanoid Robots](https://arxiv.org/abs/2612.43096)

**Authors:** Yan Gong, Zheng Chu, Hari Mohan Pandey, Jingrui Hou

**Published:** 2026-12-27 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.43096) | [PDF](https://arxiv.org/pdf/2612.43096)

<details>
<summary>Abstract</summary>

LLM agents such as Codex and OpenCode live in the world of software. We extend them into the physical world by giving them a body. An off-the-shelf command-line (CLI) agent can then operate a full humanoid robot: it walks, squats, and uses both hands to finish household tasks, with no robot training and no task-specific code. What makes this possible is Agent2Body, an operating platform between the agent and a whole-body controller. It offers short commands that move the whole body, images and distances on demand, and a receipt after every motion that says how far the robot moved, what is stil...

</details>

<details>
<summary>Share</summary>

```
Giving LLM Agents a Body: Zero-Shot Whole-Body Operation of Humanoid Robots

LLM agents such as Codex and OpenCode live in the world of software.

arXiv: https://arxiv.org/abs/2612.43096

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

### [MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs](https://arxiv.org/abs/2612.41128)

**Authors:** Yifan Chang, Jiangnan Shao, Xiaofeng Wang, Guosheng Zhao, Xinyu Zhou et al. (10 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.41128) | [PDF](https://arxiv.org/pdf/2612.41128)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have recently achieved remarkable progress through large-scale pretraining followed by supervised fine-tuning and reinforcement learning, particularly with the emergence of flow-based policies. However, existing post-training methods primarily optimize individual manipulation tasks and struggle to extend to multi-task settings. A promising direction is On-Policy Distillation (OPD), which enables continual policy improvement from student-generated trajectories, but adapting OPD to flow-based VLA models remains an open challenge. In this paper, we propose MF-O...

</details>

<details>
<summary>Share</summary>

```
MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs

Vision-language-action (VLA) models have recently achieved remarkable progress through large-scale pretraining followed by supervised fine-tuning and reinforcement learning, particularly with the emergence of flow-bas...

arXiv: https://arxiv.org/abs/2612.41128

#VLA #robotics
```

</details>

---

### [EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation](https://arxiv.org/abs/2612.40587)

**Authors:** Zhian Su, Wei Yu, Yicheng Ma, Xidan Zhang, Weijie Kong et al. (6 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.40587) | [PDF](https://arxiv.org/pdf/2612.40587)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models acquire broad semantic and visuomotor priors from large-scale robot data, yet adapting them to novel manipulation tasks remains challenging when only a single demonstration is available. In particular, a generalist VLA may recognize task-relevant objects and reuse familiar motor skills while still failing to infer the precise three-dimensional configurations required for successful execution. We introduce a hierarchical framework for one-shot VLA adaptation that integrates EQUIKEY, an object-centric SE(3)-equivariant keypose predictor, with EQUIKEY-VLA, a pr...

</details>

<details>
<summary>Share</summary>

```
EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation

Vision-Language-Action (VLA) models acquire broad semantic and visuomotor priors from large-scale robot data, yet adapting them to novel manipulation tasks remains challenging when only a single demonstration is avail...

arXiv: https://arxiv.org/abs/2612.40587

#VLA #robotics
```

</details>

---

### [Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving](https://arxiv.org/abs/2612.40282)

**Authors:** Xin Li, Changmook Kang

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.40282) | [PDF](https://arxiv.org/pdf/2612.40282)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models provide a unified framework for autonomous driving, yet existing approaches often rely on implicit attention to fuse latent world states with ego-motion information, without explicitly modeling their planning-relevant interactions. We propose Polarity-Aware Interactive Routing (PAIR), an ego-conditioned interaction module that models dynamic-geometry interactions across multiple future horizons and softly routes them through Stable, Conflict, and Fade polarity branches to construct compact planner-facing interaction tokens. We integrate PAIR into a latent-re...

</details>

<details>
<summary>Share</summary>

```
Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving

Vision-Language-Action (VLA) models provide a unified framework for autonomous driving, yet existing approaches often rely on implicit attention to fuse latent world states with ego-motion information, without explici...

arXiv: https://arxiv.org/abs/2612.40282

#VLA #robotics
```

</details>

---

### [Virtual Hand: Test-Time Grasp Canonicalization for Sim-Trained VLAs in Precision Insertion](https://arxiv.org/abs/2612.40013)

**Authors:** Kai Pei, Jiaqi Shan, Boyu Yang, Chencheng Wu, Siqi Zhang et al. (8 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.40013) | [PDF](https://arxiv.org/pdf/2612.40013)

<details>
<summary>Abstract</summary>

Simulation offers scalable demonstrations for precision insertion, but vision-language-action (VLA) policies fine-tuned on them face two sim-to-real gaps, namely an appearance gap and an in-hand offset that long parts amplify until insertion fails. An intuitive fix rotates the gripper to align the part with the socket. However, it fails even in simulation, since the rotated gripper is out-of-distribution. Grasp randomization requires new training data and retraining, and in simulation its success drops to 34% at a $45^\circ$ in-hand tilt, beyond the randomized range. We propose Virtual Hand, w...

</details>

<details>
<summary>Share</summary>

```
Virtual Hand: Test-Time Grasp Canonicalization for Sim-Trained VLAs in Precision Insertion

Simulation offers scalable demonstrations for precision insertion, but vision-language-action (VLA) policies fine-tuned on them face two sim-to-real gaps, namely an appearance gap and an in-hand offset that long parts...

arXiv: https://arxiv.org/abs/2612.40013

#VLA #robotics
```

</details>

---

### [Ordered Action Transport for Generative Robot Policies](https://arxiv.org/abs/2612.37738)

**Authors:** Guanting Ye, Wenhao Yu, Fangchuan Wang, Jiahao Li, Haohan Geng et al. (12 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.37738) | [PDF](https://arxiv.org/pdf/2612.37738)

<details>
<summary>Abstract</summary>

Generative robot policies, including vision-language-action models (VLAs) and world-action models (WAMs), generate an action chunk by jointly refining a sequence of action tokens, one per future action. These tokens inherit rotary position encoding (RoPE), which relates two tokens by how many steps apart they are. However, existing positional encodings represent action-token relations primarily by their positions in the sequence, overlooking the motion induced by the actions are taken and in what order. We propose Action-Transport RoPE (AT-RoPE), which advances the encoding at each step by a r...

</details>

<details>
<summary>Share</summary>

```
Ordered Action Transport for Generative Robot Policies

Generative robot policies, including vision-language-action models (VLAs) and world-action models (WAMs), generate an action chunk by jointly refining a sequence of action tokens, one per future action.

arXiv: https://arxiv.org/abs/2612.37738

#VLA #robotics
```

</details>

---

### [ForceSteer: Force-Guided Noise and Compliance Steering for Real-World VLA Reinforcement Learning](https://arxiv.org/abs/2612.37085)

**Authors:** Yuxuan Xiao, Changtong Chen, Yao Li, Shuai Shao, Weikai Shi et al. (10 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.37085) | [PDF](https://arxiv.org/pdf/2612.37085)

<details>
<summary>Abstract</summary>

Recent work leverages effective reinforcement learning (RL) strategies to further improve pretrained Vision-Language-Action (VLA) models by steering action noise. However, applying such approaches to contact-rich manipulation faces three practical challenges. First, vision-only noise steering lacks explicit force/torque feedback to capture fine-grained contact dynamics that are important for action noise initialization. Second, directly steering action noise across high-dimensional action spaces and temporal horizons leads to inefficient exploration. Third, low-frequency action chunk generatio...

</details>

<details>
<summary>Share</summary>

```
ForceSteer: Force-Guided Noise and Compliance Steering for Real-World VLA Reinforcement Learning

Recent work leverages effective reinforcement learning (RL) strategies to further improve pretrained Vision-Language-Action (VLA) models by steering action noise.

arXiv: https://arxiv.org/abs/2612.37085

#VLA #robotics
```

</details>

---

### [GameLoop: Recurrent Decision Model for Real-Time Visual Game Control](https://arxiv.org/abs/2612.44595)

**Authors:** Jiacheng Sui, Zhongxu Sun, Zhicheng Liu, Wenlin Liu, Ting-Bing Xu et al. (12 authors)

**Published:** 2026-12-28 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44595) | [PDF](https://arxiv.org/pdf/2612.44595)

<details>
<summary>Abstract</summary>

Real-time visual control requires balancing deliberate reasoning against strict reaction budgets. Existing vision-language-action (VLA) policies face a sharp trade-off: autoregressive controllers suffer serial decoding bottlenecks, whereas fixed-depth parallel policies spend uniform compute regardless of ambiguity. We present GameLoop, a 1B recurrent VLA controller pairing a weight-shared Loop Transformer with a schema-portable, non-autoregressive grouped pointer readout to predict multi-step action chunks in parallel at each loop. High-confidence Loop-1 actions lock individually and guide Loo...

</details>

<details>
<summary>Share</summary>

```
GameLoop: Recurrent Decision Model for Real-Time Visual Game Control

Real-time visual control requires balancing deliberate reasoning against strict reaction budgets.

arXiv: https://arxiv.org/abs/2612.44595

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

### [Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections](https://arxiv.org/abs/2612.41273)

**Authors:** Jiho Choi, Vijay Kumar BG, Sparsh Garg, Hyunjung Shim, Manmohan Chandraker et al. (6 authors)

**Published:** 2026-12-24 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.41273) | [PDF](https://arxiv.org/pdf/2612.41273)

<details>
<summary>Abstract</summary>

Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation. We study budgeted agentic verification, where an agent adaptively selects experiments to answer behavioral questions and accumulates experience across sessions. Although failure rates vary across conditions, discrepancies between prior estimates and observations may recur across related maneuvers. Building on this insight, we introduce TestDrive, a self-evolving verification agent that utilizes observed driving outcomes to learn action-level corrections to priors e...

</details>

<details>
<summary>Share</summary>

```
Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections

Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation.

arXiv: https://arxiv.org/abs/2612.41273

#VLA #robotics
```

</details>

---

### [RoboFlywheel: Towards a Data-Centric Foundation for Embodied AI](https://arxiv.org/abs/2612.44705)

**Authors:** Bo Zhao, Chaojian Li, Cong Yan, Ding Pan, Feiran Wu et al. (34 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44705) | [PDF](https://arxiv.org/pdf/2612.44705)

<details>
<summary>Abstract</summary>

As embodied intelligence cycles through new model architectures and training paradigms, one question remains fundamental: what makes embodied data effective? We present RoboFlywheel, an open, reproducible, and continuously evolving data-centric foundation for embodied AI research. It aggregates over 156,500 hours of multi-source embodied data, including 11,179.94 hours of exclusive data contributed by eight leading industry partners, and characterizes its diversity across embodiments, tasks, scenes, skills, and collection modalities. A modular processing framework standardizes action represent...

</details>

<details>
<summary>Share</summary>

```
RoboFlywheel: Towards a Data-Centric Foundation for Embodied AI

As embodied intelligence cycles through new model architectures and training paradigms, one question remains fundamental: what makes embodied data effective?

arXiv: https://arxiv.org/abs/2612.44705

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

### [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](https://arxiv.org/abs/2612.40796)

**Authors:** Zikang Zhou, Chantong Wang, Hongxin Chen, Liang Zhong, Yangxin Wu et al. (24 authors)

**Published:** 2026-12-24 (updated 2026-12-25) | **Categories:** cs.AI, cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Also relevant to:** Egocentric Data, World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.40796) | [PDF](https://arxiv.org/pdf/2612.40796)

<details>
<summary>Abstract</summary>

While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action models, world-action models, and action-conditioned world models. Beneath this fragmentation lies a foundational question: what learning objective and architecture make Physical AI scalable? Just as language-centric next-token prediction underpins MLLMs, this research explores the same rationale for physical intelligence, i.e., action-centric learning. Through self-supervised next-latent prediction over physical intera...

</details>

<details>
<summary>Share</summary>

```
ORIGIN-0: Embracing Action-Centric Physical AI Pretraining

While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action models, world-action models, and action...

arXiv: https://arxiv.org/abs/2612.40796

#VLA #robotics
```

</details>

---

### [R3M-WAM: Rethinking End-to-End Memory Supervision for History-Dependent Robotic Manipulation](https://arxiv.org/abs/2612.40741)

**Authors:** Yiqi Deng, Jiafeng Xu, Haoming Xu, Xiaowen Chang, Xiurui Guo et al. (7 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.40741) | [PDF](https://arxiv.org/pdf/2612.40741)

<details>
<summary>Abstract</summary>

Robotic manipulation is inherently partially observable: similar observations may require different actions depending on interaction history. Many existing vision-language-action (VLA) and world-action model (WAM) policies learn action generation primarily through action-denoising objectives (e.g., diffusion or flow matching), and memory-augmented extensions often inherit these objectives when fine-tuned end-to-end. However, policies trained with these objectives may fit the aggregate action distribution associated with similar observations without adequately resolving history-dependent action...

</details>

<details>
<summary>Share</summary>

```
R3M-WAM: Rethinking End-to-End Memory Supervision for History-Dependent Robotic Manipulation

Robotic manipulation is inherently partially observable: similar observations may require different actions depending on interaction history.

arXiv: https://arxiv.org/abs/2612.40741

#VLA #robotics
```

</details>

---

### [STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model](https://arxiv.org/abs/2612.40330)

**Authors:** Chang Liu, Sibo Tian, Jiuzhou Lei, Xiao Liang, Minghui Zheng

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.40330) | [PDF](https://arxiv.org/pdf/2612.40330)

<details>
<summary>Abstract</summary>

Robotic manipulation in industrial practice, such as disassembly of end-of-life (EoL) products, must handle product variation and perform precise, contact-rich operations. Vision-language-action (VLA) policies perform well in familiar scenes, but they generalize poorly to unseen products and configurations. While frontier models such as GPT-6.2 Astra can generalize and control robots directly, they are slow, costly, and inaccurate for high-precision tasks. Recent work uses frontier models to harness other post-trained policies or applies recursive self-improvement (RSI) to advance direct contr...

</details>

<details>
<summary>Share</summary>

```
STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model

Robotic manipulation in industrial practice, such as disassembly of end-of-life (EoL) products, must handle product variation and perform precise, contact-rich operations.

arXiv: https://arxiv.org/abs/2612.40330

#VLA #robotics
```

</details>

---

### [What Should We Collect Next? Budget-Aware Data Mixture Allocation for Policy Hill Climbing](https://arxiv.org/abs/2612.39999)

**Authors:** Xinyuan Liu, Ransalu Senanayake

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.39999) | [PDF](https://arxiv.org/pdf/2612.39999)

<details>
<summary>Abstract</summary>

Robot policies are often improved through hill climbing, an iterative process of collecting new demonstration data, updating the policy, and evaluating it. Each hill-climbing step typically has a limited collection budget, and some demonstrations cost substantially more to obtain than others. Collecting data uniformly across available demonstration sources can be inefficient. Sources may differ in task type, demonstrator proficiency, or collection environment (simulation vs. real world). Tasks may improve at different rates and plateau at different performance levels, while demonstration sourc...

</details>

<details>
<summary>Share</summary>

```
What Should We Collect Next? Budget-Aware Data Mixture Allocation for Policy Hill Climbing

Robot policies are often improved through hill climbing, an iterative process of collecting new demonstration data, updating the policy, and evaluating it.

arXiv: https://arxiv.org/abs/2612.39999

#VLA #robotics
```

</details>

---

### [Parallelizing Flows for One-Pass Action Generation](https://arxiv.org/abs/2612.37079)

**Authors:** Kangye Ji, Yanze Zou, Hanyun Cui, Zhijian Fang, Yuzhi Huang et al. (9 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.37079) | [PDF](https://arxiv.org/pdf/2612.37079)

<details>
<summary>Abstract</summary>

Flow-based robot policies generate high-quality actions, yet iterative denoising bottlenecks their closed-loop responsiveness. Existing methods accelerate generation by reducing computation, sacrificing either generality or quality. We instead scale test-time computation within a single forward pass, denoising multiple timesteps in parallel. Such parallelism, however, conflicts with the sequential nature of denoising. Our key insight is to amortize the sequential denoising process across replanning steps, enabling the parallel computation of successive action chunks within each forward pass. I...

</details>

<details>
<summary>Share</summary>

```
Parallelizing Flows for One-Pass Action Generation

Flow-based robot policies generate high-quality actions, yet iterative denoising bottlenecks their closed-loop responsiveness.

arXiv: https://arxiv.org/abs/2612.37079

#VLA #robotics
```

</details>

---

### [Driving-OPD: Learning Complementary Driving Experts with Reward Variance-Aware RL and On-Policy Distillation](https://arxiv.org/abs/2612.38396)

**Authors:** Zhiqi Xia, Yihuan Wang, Jinlong Hu, Yikang Zhou, Congliang Li et al. (10 authors)

**Published:** 2026-12-23 (updated 2026-12-24) | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.38396) | [PDF](https://arxiv.org/pdf/2612.38396)

<details>
<summary>Abstract</summary>

Reinforcement learning (RL) is increasingly adopted for post-training of Vision-Language-Action (VLA) models in end-to-end autonomous driving. However, existing approaches mainly optimize a single policy, leaving the effect of different RL treatments on driving capabilities underexplored. Under structured driving rewards, we find that GRPO's variance-dependent scaling changes the relative optimization emphasis across rollout groups. Motivated by this, we introduce reward-variance-aware RL, which explores different treatments of variance-dependent scaling to induce complementary driving special...

</details>

<details>
<summary>Share</summary>

```
Driving-OPD: Learning Complementary Driving Experts with Reward Variance-Aware RL and On-Policy Distillation

Reinforcement learning (RL) is increasingly adopted for post-training of Vision-Language-Action (VLA) models in end-to-end autonomous driving.

arXiv: https://arxiv.org/abs/2612.38396

#VLA #robotics
```

</details>

---

### [InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification](https://arxiv.org/abs/2612.37219)

**Authors:** Wei Yao, Jing Xia, Ziwei Wang, Chuyao Wang, Shiyan Hu

**Published:** 2026-12-22 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.37219) | [PDF](https://arxiv.org/pdf/2612.37219)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have been widely adopted for robotic manipulation, yet processing large numbers of visual tokens incurs substantial computational overhead. Visual token pruning offers a promising approach to improving inference efficiency. \rev{Beyond reducing token count, efficient VLA inference requires maximizing information gain for action prediction under constrained visual token budgets.} In this paper, we introduce InfoGainVLA, an action guided multi-view sparsification framework that adaptively exploits visual information across camera views. With the VLA backbone f...

</details>

<details>
<summary>Share</summary>

```
InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification

Vision-language-action (VLA) models have been widely adopted for robotic manipulation, yet processing large numbers of visual tokens incurs substantial computational overhead.

arXiv: https://arxiv.org/abs/2612.37219

#VLA #robotics
```

</details>

---

### [Auriga-Atom: Hierarchical Composition of Deliberative Planners and Action Models for Bimanual Manipulation](https://arxiv.org/abs/2612.40608)

**Authors:** Chengcheng Wang, Yuheng Shi, Jinjing Zhao, Yutong Wang, Siyu Xu et al. (17 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.40608) | [PDF](https://arxiv.org/pdf/2612.40608)

<details>
<summary>Abstract</summary>

Generalist bimanual manipulation faces a sharp trade-off between deliberative vision-language planners, which verify long-horizon plans and millimeter tolerances at high prefill cost, and reactive action models (spanning vision-language-action, world action, and visuomotor policies), which execute compliant contact fluently yet drift across tight clearances and sequential stages. We extend the Auriga harness into a four-layer hierarchical control architecture that composes frozen System 2 planners with frozen System 1 action models through three weight-decoupled interfaces: structured conditio...

</details>

<details>
<summary>Share</summary>

```
Auriga-Atom: Hierarchical Composition of Deliberative Planners and Action Models for Bimanual Manipulation

Generalist bimanual manipulation faces a sharp trade-off between deliberative vision-language planners, which verify long-horizon plans and millimeter tolerances at high prefill cost, and reactive action models (spann...

arXiv: https://arxiv.org/abs/2612.40608

#VLA #robotics
```

</details>

---

### [HA-WAM: Hierarchical and Asymmetric Representation Supervision for V-JEPA World-Action Models](https://arxiv.org/abs/2612.36753)

**Authors:** Xian Wu, Minghui Kung, Xuehang Yang, Liulong Ma

**Published:** 2026-12-22 | **Categories:** cs.AI, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.36753) | [PDF](https://arxiv.org/pdf/2612.36753)

<details>
<summary>Abstract</summary>

World-action models (WAMs) built on native V-JEPA latents predict future visual states in a pretrained predictive representation space and couple these predictions to action generation, without pixel-level reconstruction. The representation space, however, is fixed by upstream self-supervised pretraining, and whether downstream training should supplement it with complementary visual information---and where such information should enter---remains open. We study training-only auxiliary supervision from frozen VAE and DINO teachers in a native V-JEPA WAM, guided by two design principles: reconstr...

</details>

<details>
<summary>Share</summary>

```
HA-WAM: Hierarchical and Asymmetric Representation Supervision for V-JEPA World-Action Models

World-action models (WAMs) built on native V-JEPA latents predict future visual states in a pretrained predictive representation space and couple these predictions to action generation, without pixel-level reconstruct...

arXiv: https://arxiv.org/abs/2612.36753

#VLA #robotics
```

</details>

---

### [CoMeBench: A Contract-Structured Benchmark for Memory-Dependent Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.36576)

**Authors:** Tianjiao Liang, Yu Huang, Kexin Zhang, Chenghao Sun, Ziyang Dong et al. (9 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.36576) | [PDF](https://arxiv.org/pdf/2612.36576)

<details>
<summary>Abstract</summary>

Humanoid loco-manipulation extends robotic interaction beyond fixed workspaces, enabling everyday tasks that span multiple locations and stages. A task-level success rate alone cannot distinguish a wrong choice of destination from the loss of an object on the way there. Evaluating these failures requires specifying what information a decision depends on and what physical conditions each skill must satisfy. We introduce CoMeBench, a hierarchical benchmark for humanoid loco-manipulation that incorporates explicit planning and execution semantics. We formalize primitive skills as contracts and co...

</details>

<details>
<summary>Share</summary>

```
CoMeBench: A Contract-Structured Benchmark for Memory-Dependent Humanoid Loco-Manipulation

Humanoid loco-manipulation extends robotic interaction beyond fixed workspaces, enabling everyday tasks that span multiple locations and stages.

arXiv: https://arxiv.org/abs/2612.36576

#VLA #robotics
```

</details>

---

### [HomeBody: A Humanoid That Explores, Remembers, and Acts on Its Own](https://arxiv.org/abs/2612.36163)

**Authors:** Gio Huh, Cayden Gu, Takara E. Truong, Justin Gu, C. Karen Liu et al. (6 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.36163) | [PDF](https://arxiv.org/pdf/2612.36163)

<details>
<summary>Abstract</summary>

We introduce HomeBody, a platform that enables humanoids to perform open-ended tasks in unfamiliar environments. Our method combines off-the-shelf frontier vision-language models (VLMs), self-collected scene context, and reusable robot skills to support generalization across tasks and environments without task-specific training or human intervention. HomeBody acquires spatial and semantic context through autonomous exploration and reconstruction. It draws on this understanding across tasks, composing robot skills for each goal and adapting its plan through execution feedback. We demonstrate th...

</details>

<details>
<summary>Share</summary>

```
HomeBody: A Humanoid That Explores, Remembers, and Acts on Its Own

We introduce HomeBody, a platform that enables humanoids to perform open-ended tasks in unfamiliar environments.

arXiv: https://arxiv.org/abs/2612.36163

#VLA #robotics
```

</details>

---

### [Trust Region Q-Adjoint Matching on Product Manifolds for Genarative Reinforcement Learning](https://arxiv.org/abs/2612.38580)

**Authors:** Wuhao Wang, Aoxiang Liu, Zhiyong Chen

**Published:** 2026-12-23 | **Categories:** cs.AI, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.38580) | [PDF](https://arxiv.org/pdf/2612.38580)

<details>
<summary>Abstract</summary>

With Riemannian flow matching, a vision-language-action policy can learn end-effector rotations directly on the rotation group. Improving such a policy through reinforcement learning requires a way to use its rotational flow as the reference for critic-guided updates. Direct application of Euclidean Q-adjoint matching poses two difficulties. Its Gaussian sampling rule depends on the probability path used during training, and its backward equation omits the rotation of the frame in which angular velocities are expressed. In this article, we extend trust-region Q-adjoint matching to products of...

</details>

<details>
<summary>Share</summary>

```
Trust Region Q-Adjoint Matching on Product Manifolds for Genarative Reinforcement Learning

With Riemannian flow matching, a vision-language-action policy can learn end-effector rotations directly on the rotation group.

arXiv: https://arxiv.org/abs/2612.38580

#VLA #robotics
```

</details>

---
