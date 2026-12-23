# Vision-Language-Action Models

Papers on VLAs and vision-language-action architectures for robotics.

**Last updated:** 2026-12-23 21:04 UTC

**Papers shown:** 104 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [SeamPrune: One Visual-Token Pruner for Any Driving VLA](https://arxiv.org/abs/2612.25979)

**Authors:** Jiayan Deng, Zhengnan Deng, Peng Xu, Pei Long, Shaohua Wan

**Published:** 2026-12-16 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page; code repo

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

### [PlanSpan: Learning Adaptive Execution Horizons for Vision-Language-Action Models](https://arxiv.org/abs/2612.36206)

**Authors:** Aleksandar Krnjaic, Guodong Long, Dinh Dang Khoa Le, Dikai Liu

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; posted in last 2 days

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

### [QH Align: Pre-Adaptation Selection of Vision Language Action Models via First-Step Noise-Representation Alignment](https://arxiv.org/abs/2612.34418)

**Authors:** Zheyu Lin, Tianle Shi, Xiaolong Wu, Songlin Dong, Xinyuan Chang et al. (7 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.34418) | [PDF](https://arxiv.org/pdf/2612.34418) | [Project Page](https://linzheyu1298.github.io/QH_Align_Project_Page/)

<details>
<summary>Abstract</summary>

Selecting a pretrained vision-language-action (VLA) base for a new deployment typically requires costly adaptation and closed-loop evaluation. Public rankings provide useful but incomplete evidence, as model ordering may change across settings and some candidates lack external scores. We introduce QH Align, an offline, deployment-conditioned score that compares heterogeneous frozen action generators using partial target demonstration observations. By reusing each model's native initial noise across observations, QH Align measures the alignment of noise-sample relationships with first-call acti...

</details>

<details>
<summary>Share</summary>

```
QH Align: Pre-Adaptation Selection of Vision Language Action Models via First-Step Noise-Representation Alignment

Selecting a pretrained vision-language-action (VLA) base for a new deployment typically requires costly adaptation and closed-loop evaluation.

arXiv: https://arxiv.org/abs/2612.34418
Project page: https://linzheyu1298.github.io/QH_Align_Project_Page/

#VLA #robotics
```

</details>

---

### [StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models](https://arxiv.org/abs/2612.34336)

**Authors:** Wenhao Li, Changfeng Sun, Yuhao Wei, Liang Han, Yilong Yin et al. (6 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.34336) | [PDF](https://arxiv.org/pdf/2612.34336) | [Code](https://github.com/peacelwh/StateVLA)

<details>
<summary>Abstract</summary>

Recent advances in Vision-Language-Action (VLA) models have enabled robotic agents to integrate multimodal understanding with precise action execution. However, existing 3D VLA models rarely preserve metric geometry throughout policy inference. Point clouds serve mainly to render multi-view images, after which reasoning proceeds over RGB tokens, leaving a geometry bottleneck between 3D perception and action prediction. We propose StateVLA, a geometry-grounded VLA model that bridges this gap with a persistent 3D state interface. From calibrated multi-view RGB-D observations, StateVLA lifts visi...

</details>

<details>
<summary>Share</summary>

```
StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models

Recent advances in Vision-Language-Action (VLA) models have enabled robotic agents to integrate multimodal understanding with precise action execution.

arXiv: https://arxiv.org/abs/2612.34336
Code: https://github.com/peacelwh/StateVLA

#VLA #robotics
```

</details>

---

### [Knowing Is Not Doing: Reducing the Knowing-Doing Gap of Driving VLAs with Attention-Guided Distillation](https://arxiv.org/abs/2612.36909)

**Authors:** Shamoun Gergi, Truls Nyberg, Yunus Emre Sahin, Olov Andersson

**Published:** 2026-12-22 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page; posted in last 2 days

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

### [PIVOT: Reference-Calibrated Progress from Vision-Language-Action Representations](https://arxiv.org/abs/2612.36440)

**Authors:** Anda He, Haojian Huang

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; project page; posted in last 2 days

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

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; project page; posted in last 2 days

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

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page; posted in last 2 days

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

### [Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos](https://arxiv.org/abs/2612.25745)

**Authors:** Feng Jiang, YuAn Wang, Yuntian Wang, Yue Zhang, Shawn Xie et al. (19 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page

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

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page; code repo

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

### [PipeKV: Low-Latency Inference for Flow-Matching Robot Policies via Progressive KV Refresh](https://arxiv.org/abs/2612.37657)

**Authors:** Di Wu, Xiaohui Wang, Rongtian Shen, Lihao Shang, Zhiwei Feng

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

### [PER: Learning Active Perception for Bimanual Manipulation via Role and Viewpoint Prediction](https://arxiv.org/abs/2612.37531)

**Authors:** Wenjiang Xu, Yanan Hao, Pengfei Yi, Yingjie Ma, Wanting Li

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

### [When Visual Signals Fade: Detecting Failures in Vision-Language-Action Models](https://arxiv.org/abs/2612.35168)

**Authors:** Xutao Wen, Qianyu Ye, Jingxi Lin, Kai Zhang, Weihao Zhao et al. (7 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.35168) | [PDF](https://arxiv.org/pdf/2612.35168)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models demonstrate promising capabilities in robotic manipulation, but their actions can still lead to failures that are difficult to recover from. Timely failure detection in VLAs is therefore crucial for supporting prompt intervention and recovery. In this paper, we observe that failed executions tend to exhibit weaker visual signals and reduced directional alignment between visual-token updates and the architecture-specific overall attention update. Motivated by these observations, we propose a training-free diagnostic framework that detects failures by quantify...

</details>

<details>
<summary>Share</summary>

```
When Visual Signals Fade: Detecting Failures in Vision-Language-Action Models

Vision-language-action (VLA) models demonstrate promising capabilities in robotic manipulation, but their actions can still lead to failures that are difficult to recover from.

arXiv: https://arxiv.org/abs/2612.35168

#VLA #robotics
```

</details>

---

### [AfterImage: Object-Grounded Attention for Vision-Language-Action Policies](https://arxiv.org/abs/2612.34384)

**Authors:** Kai Cheng, Yiyi Liao

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.34384) | [PDF](https://arxiv.org/pdf/2612.34384) | [Project Page](https://cyanhaze.github.io/projects/AfterImage/)

<details>
<summary>Abstract</summary>

Vision-language-action policies rely on positional encoding both to construct visual representations and to retrieve visual evidence for control. We uncover a cross-modal positional asymmetry in these two processes. Removing rotary position embeddings from image queries and keys can severely impair manipulation, even when removing them exclusively from action-to-image attention has little effect. This finding suggests that action queries can retrieve spatial cues already encoded in visual features. Across tabletop and dexterous manipulation, we further identify a low-frequency rotary subspace...

</details>

<details>
<summary>Share</summary>

```
AfterImage: Object-Grounded Attention for Vision-Language-Action Policies

Vision-language-action policies rely on positional encoding both to construct visual representations and to retrieve visual evidence for control.

arXiv: https://arxiv.org/abs/2612.34384
Project page: https://cyanhaze.github.io/projects/AfterImage/

#VLA #robotics
```

</details>

---

### [A2-VLA: Ambiguity-Awareness for Vision-Language-Action Policies](https://arxiv.org/abs/2612.32655)

**Authors:** Matthew Lisondra, Beno Benhabib, Goldie Nejat

**Published:** 2026-12-19 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.32655) | [PDF](https://arxiv.org/pdf/2612.32655) | [Project Page](https://a2vla.github.io/)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) policies allow for robot manipulation using natural-language instructions and visual observations. However, ambiguous instructions may not provide the needed task information, making multiple objects plausible as manipulation targets. In this paper, we introduce Ambiguity-Aware Vision-Language-Action (A2-VLA), a zero-shot architecture for ambiguity-aware robot manipulation using frozen VLA policies. A2-VLA is the first architecture to jointly address ambiguity in both the natural-language instruction and visual observation. The intended manipulation task and corres...

</details>

<details>
<summary>Share</summary>

```
A2-VLA: Ambiguity-Awareness for Vision-Language-Action Policies

Vision-Language-Action (VLA) policies allow for robot manipulation using natural-language instructions and visual observations.

arXiv: https://arxiv.org/abs/2612.32655
Project page: https://a2vla.github.io/

#VLA #robotics
```

</details>

---

### [SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](https://arxiv.org/abs/2612.29342)

**Authors:** Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang, Yintianrun Zhang et al. (6 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; project page; code repo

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

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; code repo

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

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; project page; code repo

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

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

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

### [Ordered Action Transport for Generative Robot Policies](https://arxiv.org/abs/2612.37738)

**Authors:** Guanting Ye, Wenhao Yu, Fangchuan Wang, Jiahao Li, Haohan Geng et al. (12 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

### [Scaling by Structure: The Champion Solution to the 2026 BEHAVIOR Challenge](https://arxiv.org/abs/2612.35965)

**Authors:** Huawei Noah EAI Team

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.35965) | [PDF](https://arxiv.org/pdf/2612.35965)

<details>
<summary>Abstract</summary>

What forms can scaling take in embodied intelligence? Modern discussions of scaling have largely centered on increasing training data, neural network size, and computation. Yet an earlier tradition in symbolic AI pursued a complementary route: expanding the knowledge, rules, and procedures available to an intelligent system. These perspectives emphasize different forms of growth: model training on one side, and explicit, executable structure on the other. As multimodal large language models become increasingly capable of writing and revising code, code-as-policy offers a bridge between these t...

</details>

<details>
<summary>Share</summary>

```
Scaling by Structure: The Champion Solution to the 2026 BEHAVIOR Challenge

What forms can scaling take in embodied intelligence?

arXiv: https://arxiv.org/abs/2612.35965

#VLA #robotics
```

</details>

---

### [Where Low-Bit VLA Policies Fail: Layer Isolation and Conditional Recovery on LIBERO-Spatial](https://arxiv.org/abs/2612.35884)

**Authors:** Khagendra Khatri, Moayed Daniel Daneshyari

**Published:** 2026-12-21 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.35884) | [PDF](https://arxiv.org/pdf/2612.35884)

<details>
<summary>Abstract</summary>

Which weights cause a robot policy to fail after quantization, and when does restoring them recover task success? We test vision-language-action policies in paired closed-loop episodes on LIBERO-Spatial using simulated weight-only quantization. In Cosmos Policy, symmetric per-channel four-bit rounding of the timestep embedder alone reduced success from 97/100 to 0/100 across two disjoint panels. On one 50-episode panel, quantizing only the first timestep projection yielded 0/50 successes, while quantizing only the second yielded 50/50. Keeping the first projection at reference precision while...

</details>

<details>
<summary>Share</summary>

```
Where Low-Bit VLA Policies Fail: Layer Isolation and Conditional Recovery on LIBERO-Spatial

Which weights cause a robot policy to fail after quantization, and when does restoring them recover task success?

arXiv: https://arxiv.org/abs/2612.35884

#VLA #robotics
```

</details>

---

### [RT-Glance: Context-Aware Adaptive Reasoning for Driving VLAs](https://arxiv.org/abs/2612.35707)

**Authors:** Bimal Thapa Magar, Dawei Chen, Yingcong Li, Qingzhao Zhang, Liangkai Liu

**Published:** 2026-12-21 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.35707) | [PDF](https://arxiv.org/pdf/2612.35707)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models offer a promising paradigm for autonomous driving, but their high inference latency hinders real-time deployment on edge devices. A 10 Hz planner allows 100 ms per step, yet Alpamayo-R1 takes 172 ms on an H100 GPU even with FlashDrive, a state-of-the-art acceleration pipeline. Existing driving VLAs perform context-agnostic computation, processing all camera views at every step regardless of relevance. Our key insight is that the amount and spatial distribution of visual information needed for accurate planning vary across driving contexts, creating an opport...

</details>

<details>
<summary>Share</summary>

```
RT-Glance: Context-Aware Adaptive Reasoning for Driving VLAs

Vision-language-action (VLA) models offer a promising paradigm for autonomous driving, but their high inference latency hinders real-time deployment on edge devices.

arXiv: https://arxiv.org/abs/2612.35707

#VLA #robotics
```

</details>

---

### [DyFlow: Learning Motion-aware Representations for Vision-Language-Action Flow Policies](https://arxiv.org/abs/2612.35065)

**Authors:** Qiyu Sun, Zhewen Zhang, Xun Liu, Tianli Feng, JingXu et al. (6 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.35065) | [PDF](https://arxiv.org/pdf/2612.35065)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have recently achieved remarkable success in robotic manipulation. However, most existing methods either ignore explicit manipulation dynamics or require adjacent observations to learn motion representations during training, which are unavailable at inference time, resulting in a train--inference mismatch and suboptimal policy learning. To address this issue, we propose DyFlow, a Dynamics-aware Flow policy that explicitly models manipulation dynamics while preserving train--inference consistency. DyFlow first pretrains a semantic--motion disentangled represe...

</details>

<details>
<summary>Share</summary>

```
DyFlow: Learning Motion-aware Representations for Vision-Language-Action Flow Policies

Vision-Language-Action (VLA) models have recently achieved remarkable success in robotic manipulation.

arXiv: https://arxiv.org/abs/2612.35065

#VLA #robotics
```

</details>

---

### [LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents](https://arxiv.org/abs/2612.34811)

**Authors:** Yixiang Zhu, Chenxi Xu, Jiangtao Xu, Yusong Hu, Xinyu Chen

**Published:** 2026-12-21 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.34811) | [PDF](https://arxiv.org/pdf/2612.34811) | [Code](https://github.com/boss-server-ops/LiveRUA)

<details>
<summary>Abstract</summary>

Robot-use agents (RUAs) use vision-language models (VLMs) to write manipulation code, but run open-loop once motion starts, leaving robots blind to disturbances and deaf to speech. Existing work leaves this gap open: faster planners stay open-loop, prior monitors emit bare stops or couple to VLAs, and reactive policies need end-to-end retraining instead of wrapping modular planners. Making unmodified RUAs live is hard: VLMs up to 32B miss over half of stops, unified 7B-27B models hit a capacity-latency-precision trade-off while tested 7B-9B checkpoints fail at goal switching without replanning...

</details>

<details>
<summary>Share</summary>

```
LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents

Robot-use agents (RUAs) use vision-language models (VLMs) to write manipulation code, but run open-loop once motion starts, leaving robots blind to disturbances and deaf to speech.

arXiv: https://arxiv.org/abs/2612.34811
Code: https://github.com/boss-server-ops/LiveRUA

#VLA #robotics
```

</details>

---

### [PLATO: A Unified World-State Representation for VLA Perception and Prediction](https://arxiv.org/abs/2612.34276)

**Authors:** Yuyin Yang, Zherui Qiu, Junhao Cai, Ran Yu, Yihong Wu et al. (12 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.34276) | [PDF](https://arxiv.org/pdf/2612.34276)

<details>
<summary>Abstract</summary>

As in Plato's allegory of the cave, vision-language-action (VLA) models learn from 2D visual projections, while the underlying physical world state remains implicit. We introduce PLATO (Physical Language for Action through Tokenized Observations), a unified world-state representation for VLA perception and prediction. Learned from multi-view observations with geometric, semantic, and forward-inverse dynamics supervision, PLATO preserves 3D structure, semantics, and interaction-relevant information in a compact form. Continuous features or embeddings of discrete codes provide current-state cont...

</details>

<details>
<summary>Share</summary>

```
PLATO: A Unified World-State Representation for VLA Perception and Prediction

As in Plato's allegory of the cave, vision-language-action (VLA) models learn from 2D visual projections, while the underlying physical world state remains implicit.

arXiv: https://arxiv.org/abs/2612.34276

#VLA #robotics
```

</details>

---

### [VLA-PIM: LPDDR-PIM Architecture-Dataflow Co-Design for Heterogeneous Acceleration of Edge VLA Inference](https://arxiv.org/abs/2612.34230)

**Authors:** Xinyao Wang, Shiyu Huang, Xueqi Li, Qi Liu, Shirui Zhao et al. (7 authors)

**Published:** 2026-12-21 | **Categories:** cs.AR, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.34230) | [PDF](https://arxiv.org/pdf/2612.34230)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models are central to embodied AI, but strict real-time inference on resource-constrained edge platforms remains challenging. A typical VLA model cascades a relatively compute-intensive Vision-Language Model (VLM) and a memory-bound Action Expert (AE). While VLM and AE support asynchronous parallelism algorithmically, running them concurrently via dual streams on a single GPU yields negligible speedup, motivating heterogeneous hardware. In this work, we propose VLA-PIM, a heterogeneous architecture-dataflow co-design that pairs a GPU with LPDDR5X Processing-in-Memo...

</details>

<details>
<summary>Share</summary>

```
VLA-PIM: LPDDR-PIM Architecture-Dataflow Co-Design for Heterogeneous Acceleration of Edge VLA Inference

Vision-Language-Action (VLA) models are central to embodied AI, but strict real-time inference on resource-constrained edge platforms remains challenging.

arXiv: https://arxiv.org/abs/2612.34230

#VLA #robotics
```

</details>

---

### [HATSUNE: Human-Reset-Aware Temporally Local Residual Policy for Online VLA Adaptation](https://arxiv.org/abs/2612.34118)

**Authors:** Kaneyoshi Hiratsuka, Satoshi Yamamori, Jun Morimoto

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.34118) | [PDF](https://arxiv.org/pdf/2612.34118)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models provide a promising foundation for generalist robotic manipulation, yet their adaptation through online reinforcement learning remains costly in robot interactions and human resets. Existing approaches typically optimize policies at the episode level, although failures of pretrained policies often arise within short, temporally localized segments of otherwise successful behaviors. We hypothesize that exploiting this temporal locality can improve the sample efficiency of online adaptation, while repeatedly practicing these segments can reduce reliance on huma...

</details>

<details>
<summary>Share</summary>

```
HATSUNE: Human-Reset-Aware Temporally Local Residual Policy for Online VLA Adaptation

Vision-language-action (VLA) models provide a promising foundation for generalist robotic manipulation, yet their adaptation through online reinforcement learning remains costly in robot interactions and human resets.

arXiv: https://arxiv.org/abs/2612.34118

#VLA #robotics
```

</details>

---

### [Boosting Compositional Generalization in VLAs with World Understanding from JEPA](https://arxiv.org/abs/2612.33834)

**Authors:** Miao Jin, Xin Zhou, Zhaoyang Shi, Xinzhu Dong, Wuxuan Gong et al. (11 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.33834) | [PDF](https://arxiv.org/pdf/2612.33834)

<details>
<summary>Abstract</summary>

Vision--language--action (VLA) models often rely on the current observation to generate actions. Yet generalizing learned skills to new compositions depends on what that observation alone may not reveal: how earlier actions have changed the task state and the condition of the next interaction. What can supply this missing information, and how should a policy use it? In this paper, we study this question with the Joint Embedding Predictive Architecture (JEPA), which brings world knowledge from video pretraining and captures the current task state from recent observations. We supply JEPA represe...

</details>

<details>
<summary>Share</summary>

```
Boosting Compositional Generalization in VLAs with World Understanding from JEPA

Vision--language--action (VLA) models often rely on the current observation to generate actions.

arXiv: https://arxiv.org/abs/2612.33834

#VLA #robotics
```

</details>

---

### [Vision-Language Judges Prevent Reward Hacking in Robot Manipulation RL](https://arxiv.org/abs/2612.33811)

**Authors:** Niclas Dern, Shengrui Lyu, Kamal Ndousse

**Published:** 2026-12-21 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.33811) | [PDF](https://arxiv.org/pdf/2612.33811)

<details>
<summary>Abstract</summary>

Reinforcement learning (RL) is a major part of the training pipeline of the most powerful models today. However, designing good RL environments is hard, and models often find creative ways to achieve high reward without fulfilling the designer's intent, known as reward hacking. This poses a major risk to the safety of AI systems. A natural countermeasure, so far studied only for language models, is to let a trusted model judge each rollout during training and intervene, e.g., by penalizing or discarding flagged rollouts. We introduce three manipulation environments in which Vision-Language-Act...

</details>

<details>
<summary>Share</summary>

```
Vision-Language Judges Prevent Reward Hacking in Robot Manipulation RL

Reinforcement learning (RL) is a major part of the training pipeline of the most powerful models today.

arXiv: https://arxiv.org/abs/2612.33811

#VLA #robotics
```

</details>

---

### [WeavePace: Multiscale Wavelet Flow for Adaptive Action Pacing in Vision-Language-Action Models](https://arxiv.org/abs/2612.33332)

**Authors:** Weiqi Li, Dianye Huang, Hao Liu, Mianjie Yu, Xuantang Xiong et al. (7 authors)

**Published:** 2026-12-20 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.33332) | [PDF](https://arxiv.org/pdf/2612.33332)

<details>
<summary>Abstract</summary>

Vision-language-action models trained on human demonstrations inevitably inherit human execution timing, creating a timing gap between demonstrated trajectories and robot capabilities. Existing methods either decouple timing adaptation from policy learning or restrict every action within a chunk to a fixed time interval, hindering the balance between execution efficiency and interaction precision. We introduce WeavePace, a flow-matching VLA framework that jointly predicts robot actions and their individual pace, defined as the execution interval between consecutive generated actions. Condition...

</details>

<details>
<summary>Share</summary>

```
WeavePace: Multiscale Wavelet Flow for Adaptive Action Pacing in Vision-Language-Action Models

Vision-language-action models trained on human demonstrations inevitably inherit human execution timing, creating a timing gap between demonstrated trajectories and robot capabilities.

arXiv: https://arxiv.org/abs/2612.33332

#VLA #robotics
```

</details>

---

### [MatVLA: Material Knowledge to Action in Vision-Language-Action Models](https://arxiv.org/abs/2612.33271)

**Authors:** Minjoo Kim, Chaewon Park, Seongbeen Lee, Subin Kim, Gina Yoon et al. (8 authors)

**Published:** 2026-12-20 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.33271) | [PDF](https://arxiv.org/pdf/2612.33271)

<details>
<summary>Abstract</summary>

When people pick up an object, the material they see shapes where the hand goes and how firmly it closes, without conscious thought. Vision-language-action (VLA) models inherit knowledge of materials from their vision-language model (VLM), yet every object is gripped with the same default force. The knowledge stays in words about whole objects, whereas a grasp needs it for each part and as a force. We present MatVLA, which delivers material knowledge to action without retraining the policy. We build a dataset of 2,742 objects with 5,772 automatically labeled parts and train adapters and heads...

</details>

<details>
<summary>Share</summary>

```
MatVLA: Material Knowledge to Action in Vision-Language-Action Models

When people pick up an object, the material they see shapes where the hand goes and how firmly it closes, without conscious thought.

arXiv: https://arxiv.org/abs/2612.33271

#VLA #robotics
```

</details>

---

### [NoteVLA: Vision Language Models That Take Notes for Non-Markovian Manipulation Tasks](https://arxiv.org/abs/2612.33253)

**Authors:** Yaxin Zhao, Dianye Huang, Chenwei Wang, Yan Li, Zhongliang Jiang

**Published:** 2026-12-20 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.33253) | [PDF](https://arxiv.org/pdf/2612.33253) | [Project Page](https://notevla-proj.github.io/)

<details>
<summary>Abstract</summary>

Most vision-language-action (VLA) models rely solely on the current observation, failing to capture the non-Markovian nature of long-horizon tasks where identical instructions and current observations demand different actions. Existing representations struggle to unify fidelity, efficiency, and interpretability, because semantic abstractions discard granular recent dynamics, full histories incur prohibitive overhead, and continuous latents remain opaque. In this work, we introduce \method, a framework that enables VLAs to actively ``take notes'' over long horizons by decoupling memory across t...

</details>

<details>
<summary>Share</summary>

```
NoteVLA: Vision Language Models That Take Notes for Non-Markovian Manipulation Tasks

Most vision-language-action (VLA) models rely solely on the current observation, failing to capture the non-Markovian nature of long-horizon tasks where identical instructions and current observations demand different...

arXiv: https://arxiv.org/abs/2612.33253
Project page: https://notevla-proj.github.io/

#VLA #robotics
```

</details>

---

### [Instruction Following or Behavior Selection? An Empirical Study of $π_{0.5}$ on LIBERO](https://arxiv.org/abs/2612.32277)

**Authors:** Mohammed Elseiagy, Wenchao Li

**Published:** 2026-12-19 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.32277) | [PDF](https://arxiv.org/pdf/2612.32277) | [Project Page](https://bu-depend-lab.github.io/pi05-capability-map/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies achieve success rates close to 100% on the LIBERO benchmark. However, recent studies show that these policies are not robust when the setting changes, and that they largely ignore a changed instruction. It remains unclear whether this weakness is specific to language understanding or reflects a more fundamental limitation of the policy. In this paper, we present a systematic study of $π_{0.5}$ fine-tuned on LIBERO across 24 simulation experiments (10,059 episodes). Our experiments vary the visual scene, the language instruction, or environment conditions d...

</details>

<details>
<summary>Share</summary>

```
Instruction Following or Behavior Selection? An Empirical Study of $π_{0.5}$ on LIBERO

Vision-language-action (VLA) policies achieve success rates close to 100% on the LIBERO benchmark.

arXiv: https://arxiv.org/abs/2612.32277
Project page: https://bu-depend-lab.github.io/pi05-capability-map/

#VLA #robotics
```

</details>

---

### [Which Embodied Reasoning Fields Matter? An Intervention-Guided Compact Textual Interface for VLAs](https://arxiv.org/abs/2612.32213)

**Authors:** Junyi Zhao, Xingbo Hui, Yihao Qin, Mingwen Zhang, Qi Cao et al. (6 authors)

**Published:** 2026-12-19 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.32213) | [PDF](https://arxiv.org/pdf/2612.32213)

<details>
<summary>Abstract</summary>

Explicit reasoning in vision-language-action models lets us inspect and edit decisions before a robot acts. Which parts of an embodied chain of thought are worth retaining, and what does it cost to keep them editable? We intervene on seven reasoning fields in a 1B model. Near gripper state transitions, coordinate fields that are expensive to generate have little direct influence on gripper predictions. Perturbing the motion command and its rationale together reduces accuracy by more than twice the sum of the individual drops. We introduce SparseSpec, which retains the current subtask and an ed...

</details>

<details>
<summary>Share</summary>

```
Which Embodied Reasoning Fields Matter? An Intervention-Guided Compact Textual Interface for VLAs

Explicit reasoning in vision-language-action models lets us inspect and edit decisions before a robot acts.

arXiv: https://arxiv.org/abs/2612.32213

#VLA #robotics
```

</details>

---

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

### [Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models](https://arxiv.org/abs/2612.30686)

**Authors:** Bofang Jia, Kai Tang, Yingqi Zheng, Wei Xiao, Haichao Liu et al. (9 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.30686) | [PDF](https://arxiv.org/pdf/2612.30686)

<details>
<summary>Abstract</summary>

Flow-based Vision-Language-Action (VLA) policies generate robot actions through a source-to-action process under multimodal conditioning, with the source distribution determining the initial states of generation. Although conditioned-source methods replace a fixed Gaussian with a context-dependent distribution, standard imitation supervises each source-to-action path independently and does not explicitly compare candidate starts under the same generation process. We therefore introduce Flow-GRO, a conditioned-source action head that separates source prediction from action conditioning and comp...

</details>

<details>
<summary>Share</summary>

```
Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models

Flow-based Vision-Language-Action (VLA) policies generate robot actions through a source-to-action process under multimodal conditioning, with the source distribution determining the initial states of generation.

arXiv: https://arxiv.org/abs/2612.30686

#VLA #robotics
```

</details>

---

### [Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models](https://arxiv.org/abs/2612.30380)

**Authors:** Zhaoyang Shi, Xin Zhou, Xinzhu Dong, Miao Jin, Wuxuan Gong et al. (10 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.30380) | [PDF](https://arxiv.org/pdf/2612.30380)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have shown strong performance across a wide range of robotic manipulation tasks. As they are extended to more complex tasks, a natural requirement is compositional generalization, the ability to execute novel combinations of learned skills. However, current VLAs often fail at such recombination, and the reasons for this failure remain poorly understood. In this work, we study compositional generalization in VLAs through four progressively stricter levels, from executing low-level skills (e.g., moving the end-effector or closing the gripper) to following unse...

</details>

<details>
<summary>Share</summary>

```
Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models

Vision-language-action (VLA) models have shown strong performance across a wide range of robotic manipulation tasks.

arXiv: https://arxiv.org/abs/2612.30380

#VLA #robotics
```

</details>

---

### [CrossMemVLA: Anchor-Event Memory Coupling for Vision-Language-Action Models](https://arxiv.org/abs/2612.30283)

**Authors:** Wei Chai, Jiahao Zhu, Hongqing Liu, Di Wu, Xuetao Xing et al. (6 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.30283) | [PDF](https://arxiv.org/pdf/2612.30283)

<details>
<summary>Abstract</summary>

In long-horizon manipulation, task-relevant visual cues may disappear from view, while similar observations can correspond to different execution stages, requiring robots to recover historical visual evidence and infer task progress from past events. These two processes are interdependent: task progress determines which historical visual evidence is relevant, while that visual evidence, in turn, helps resolve ambiguities in progress inference. Jointly addressing visual evidence retrieval and task progress estimation under a limited memory budget therefore poses a key challenge. To address this...

</details>

<details>
<summary>Share</summary>

```
CrossMemVLA: Anchor-Event Memory Coupling for Vision-Language-Action Models

In long-horizon manipulation, task-relevant visual cues may disappear from view, while similar observations can correspond to different execution stages, requiring robots to recover historical visual evidence and infe...

arXiv: https://arxiv.org/abs/2612.30283

#VLA #robotics
```

</details>

---

### [EventVLA: Where Actions Meet the World](https://arxiv.org/abs/2612.29910)

**Authors:** Dian Zhou, Yipeng Tang

**Published:** 2026-12-18 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29910) | [PDF](https://arxiv.org/pdf/2612.29910) | [Project Page](https://augwrite.github.io/EventVLA/)

<details>
<summary>Abstract</summary>

Continuous vision-language-action (VLA) policies have scaled imitation learning to large manipulation datasets, yet training them solely on short-horizon action chunks spends most supervision on repetitive free-space transit rather than physical contact. In practice, a manipulation episode is organized around a small sequence of discrete spatial interactions: reaching a 3D point and closing or opening the gripper to grasp, place, insert, or fasten, while intermediate frames simply connect one endpoint to the next. We introduce EventVLA, which brings these gripper transitions directly into cont...

</details>

<details>
<summary>Share</summary>

```
EventVLA: Where Actions Meet the World

Continuous vision-language-action (VLA) policies have scaled imitation learning to large manipulation datasets, yet training them solely on short-horizon action chunks spends most supervision on repetitive free-space...

arXiv: https://arxiv.org/abs/2612.29910
Project page: https://augwrite.github.io/EventVLA/

#VLA #robotics
```

</details>

---

### [Harnessing Frontier Models for Closed-Loop Driving](https://arxiv.org/abs/2612.30158)

**Authors:** Rodrigue de Schaetzen, Adam Sigal, Xingcheng Zhou, Dmitriy Rivkin, Edoardo Palladin et al. (10 authors)

**Published:** 2026-12-18 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.30158) | [PDF](https://arxiv.org/pdf/2612.30158) | [Project Page](https://torc-ai.github.io/DriveTutor)

<details>
<summary>Abstract</summary>

Edge cases that induce driving policy failures in simulation can reveal what a policy needs to learn, but often do not provide the expert demonstrations needed to facilitate learning. Common approaches acquire these demonstrations either through reinforcement learning, which requires expensive per-scenario training, or human annotation, which is costly to scale. We instead propose to use the world knowledge and reasoning of frontier models to fill this gap: an agentic driving harness built on top of a multimodal foundation model which serves as a general-purpose solver for challenging scenario...

</details>

<details>
<summary>Share</summary>

```
Harnessing Frontier Models for Closed-Loop Driving

Edge cases that induce driving policy failures in simulation can reveal what a policy needs to learn, but often do not provide the expert demonstrations needed to facilitate learning.

arXiv: https://arxiv.org/abs/2612.30158
Project page: https://torc-ai.github.io/DriveTutor

#VLA #robotics
```

</details>

---

### [STAGE-WAM: Hierarchical Generative Replay for Continual Robot Learning with World Action Models](https://arxiv.org/abs/2612.29539)

**Authors:** Youssef Ghallab, Asif Hanif, Shreya Shukla, Liang Ma, Xiaodan Liang et al. (7 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Also relevant to:** World Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29539) | [PDF](https://arxiv.org/pdf/2612.29539) | [Project Page](https://youssef-ghallab.github.io/STAGE-WAM)

<details>
<summary>Abstract</summary>

Vision-language-action models can perform diverse manipulation tasks but tend to forget previously learned skills when learning new behaviors. World-action models can rehearse these skills by generating observations and actions, but prediction errors accumulate over full-episode rollouts, degrading replay and introducing errors in task learning. We introduce STAGE-WAM, a hierarchical generative replay method that exploits the local structure of policy and world-model training. Given a task instruction and a stage description, the model synthesizes an anchor comprising multi-view images and the...

</details>

<details>
<summary>Share</summary>

```
STAGE-WAM: Hierarchical Generative Replay for Continual Robot Learning with World Action Models

Vision-language-action models can perform diverse manipulation tasks but tend to forget previously learned skills when learning new behaviors.

arXiv: https://arxiv.org/abs/2612.29539
Project page: https://youssef-ghallab.github.io/STAGE-WAM

#VLA #robotics
```

</details>

---

### [Hyper-Dynamic Robot Manipulation](https://arxiv.org/abs/2612.29536)

**Authors:** Zhenyang Feng, Jimin Heo, Erik Sudderth, Unnat Jain

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29536) | [PDF](https://arxiv.org/pdf/2612.29536) | [Project Page](https://exodyn-robot.github.io/)

<details>
<summary>Abstract</summary>

Humans learn reactive skills like catching a ball in two parts: they first learn how a thrown ball flies, then practice moving their own hands to meet it. Getting robots to succeed at these tasks requires a similar process. However, manipulation is usually trained as one visuo-motor skill, by imitating demonstrations teleoperated by human experts. In hyper-dynamic tasks, the object moves at several meters per second, and the robot has a fraction of a second to react. A human expert teleoperating the robot cannot keep up, and the demonstrations miss much of the skill. We instead decouple visuo-...

</details>

<details>
<summary>Share</summary>

```
Hyper-Dynamic Robot Manipulation

Humans learn reactive skills like catching a ball in two parts: they first learn how a thrown ball flies, then practice moving their own hands to meet it.

arXiv: https://arxiv.org/abs/2612.29536
Project page: https://exodyn-robot.github.io/

#VLA #robotics
```

</details>

---

### [ForceLab: A Benchmark for Exploring Force Integration in Contact-Rich Manipulation](https://arxiv.org/abs/2612.28978)

**Authors:** Linqi Han, Yifu Yuan, Yaoting Huang, Shuoheng Zhang, Xianze Yao et al. (11 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; code repo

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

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

### [Observing and Steering Affordance in VLA Hidden States for Spatial Robustness](https://arxiv.org/abs/2612.35018)

**Authors:** Shen Lyu, Zijian Wang, Yunke Wang

**Published:** 2026-12-21 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.35018) | [PDF](https://arxiv.org/pdf/2612.35018)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies achieve strong performance on manipulation benchmarks, but their success rate degrades sharply once object positions drift outside the training distribution, limiting real-world deployment. We ask whether a VLA's internal representations already encode a high-level semantic feature that reflects task progress, and whether this feature can be observed and controlled at inference time, without retraining the policy. We show that a linear probe trained on VLA hidden states reliably decodes an affordance cost derived from a 3D affordance cost field, and that t...

</details>

<details>
<summary>Share</summary>

```
Observing and Steering Affordance in VLA Hidden States for Spatial Robustness

Vision-language-action (VLA) policies achieve strong performance on manipulation benchmarks, but their success rate degrades sharply once object positions drift outside the training distribution, limiting real-world d...

arXiv: https://arxiv.org/abs/2612.35018

#VLA #robotics
```

</details>

---

### [Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](https://arxiv.org/abs/2612.37610)

**Authors:** Geyi Fan, Yuji Wang, Yi Su, Tong Zhang, Shilin Ma et al. (8 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.37610) | [PDF](https://arxiv.org/pdf/2612.37610)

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

#VLA #robotics
```

</details>

---

### [Parallelizing Flows for One-Pass Action Generation](https://arxiv.org/abs/2612.37079)

**Authors:** Kangye Ji, Yanze Zou, Hanyun Cui, Zhijian Fang, Yuzhi Huang et al. (9 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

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

### [CPAR: Current-Anchored Future Prediction with Progressive Action Refinement for World Action Models](https://arxiv.org/abs/2612.35237)

**Authors:** Qipeng Liu, Zeyu Yan, Qingbo Duan, Haojun Li, Wenzhao Lian

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.35237) | [PDF](https://arxiv.org/pdf/2612.35237)

<details>
<summary>Abstract</summary>

World Action Models (WAMs) have emerged as a promising alternative to Vision--Language--Action (VLA) models by leveraging future evolution information for action generation. However, existing WAMs typically couple the iterative video generation models with a deep action expert, incurring prohibitive denoising costs during inference despite improving action robustness. In this paper, we revisit this design paradigm and propose \textbf{CPAR} (\textbf{C}urrent-Anchored Future \textbf{P}rediction with Progressive \textbf{A}ction \textbf{R}efinement), a simple yet efficient WAM framework that prese...

</details>

<details>
<summary>Share</summary>

```
CPAR: Current-Anchored Future Prediction with Progressive Action Refinement for World Action Models

World Action Models (WAMs) have emerged as a promising alternative to Vision--Language--Action (VLA) models by leveraging future evolution information for action generation.

arXiv: https://arxiv.org/abs/2612.35237

#VLA #robotics
```

</details>

---

### [PARIS: A Physical Agent-in-the-Loop Recursive Improvement System for High-Precision Robotic Manipulation](https://arxiv.org/abs/2612.34830)

**Authors:** Tongqing Chen, Hang Wu, Jiasen Wang, Guozhao Huang, Jia Li et al. (7 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.34830) | [PDF](https://arxiv.org/pdf/2612.34830)

<details>
<summary>Abstract</summary>

Pretrained vision-language-action (VLA) policies handle routine manipulation, while precision-critical stages often require corrective experience. We introduce PARIS, a physical agent-in-the-loop recursive improvement system that connects on-demand teaching to teacher-free deployment. A phase classifier trained on human warmup annotations switches between the VLA and a lightweight RL Token (RLT) policy during online training and deployment. A separate request head asks for help at difficult RLT states only during the critical stages of online training. A multimodal teacher agent observes the s...

</details>

<details>
<summary>Share</summary>

```
PARIS: A Physical Agent-in-the-Loop Recursive Improvement System for High-Precision Robotic Manipulation

Pretrained vision-language-action (VLA) policies handle routine manipulation, while precision-critical stages often require corrective experience.

arXiv: https://arxiv.org/abs/2612.34830

#VLA #robotics
```

</details>

---

### [Same Policy, Better View: Uncertainty-Guided Viewpoint Search for Manipulation Recovery](https://arxiv.org/abs/2612.34207)

**Authors:** Junyu Long, Weiyu Guo, Ziyang Rao, Yiren Zhao, Guoying Sun et al. (9 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.34207) | [PDF](https://arxiv.org/pdf/2612.34207)

<details>
<summary>Abstract</summary>

Given a familiar task in an unfamiliar view, humans typically seek a better viewpoint before acting, moving the head until the scene looks familiar or occluded regions become visible. Robot policies, in contrast, act on whatever the camera provides. Rotating the head camera shifts the input distribution of a vision-language-action (VLA) policy. In matched LIBERO evaluations, success across three backbones falls from 94-97% at the reference view to 38-67% at perturbed views. We propose Uncertainty-Guided Viewpoint Search (UGVS), which lets a robot with a movable head search for a view that a fr...

</details>

<details>
<summary>Share</summary>

```
Same Policy, Better View: Uncertainty-Guided Viewpoint Search for Manipulation Recovery

Given a familiar task in an unfamiliar view, humans typically seek a better viewpoint before acting, moving the head until the scene looks familiar or occluded regions become visible.

arXiv: https://arxiv.org/abs/2612.34207

#VLA #robotics
```

</details>

---

### [WeaveMem: Scalable Streaming Memory with Interval Dynamics](https://arxiv.org/abs/2612.34096)

**Authors:** Duo Xu, Ziyu Wei, Ziqin Wang, Jie Hu, Jiahao Xie et al. (6 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.34096) | [PDF](https://arxiv.org/pdf/2612.34096)

<details>
<summary>Abstract</summary>

Memory is essential for long-horizon manipulation, where past observations help vision-language-action (VLA) models distinguish visually similar situations that require different actions. Existing designs face a trade-off between preserving temporal detail and keeping visual history efficient to access. Sparse keyframes can miss intervening events, while dense video histories accumulate redundant frames and become costly to process. We introduce WeaveMem, a streaming visual memory that organizes demonstration and execution histories into blocks, pairing visual anchors with compact tokens for s...

</details>

<details>
<summary>Share</summary>

```
WeaveMem: Scalable Streaming Memory with Interval Dynamics

Memory is essential for long-horizon manipulation, where past observations help vision-language-action (VLA) models distinguish visually similar situations that require different actions.

arXiv: https://arxiv.org/abs/2612.34096

#VLA #robotics
```

</details>

---

### [Action Error Is Not Consequence: Closed-Loop Memory Allocation for Vision-Language-Action Policies](https://arxiv.org/abs/2612.35054)

**Authors:** Chongyi Wang, Jianing Liang, Jiacheng Qv, Jiarui Zhu, Xiaoting Ye et al. (9 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.35054) | [PDF](https://arxiv.org/pdf/2612.35054)

<details>
<summary>Abstract</summary>

Which details should a robot remember most precisely? Minimizing action error can lead a vision-language-action policy to preserve the wrong information. On RoboMME's RouteStick task, the public LTM-$π$ policy completed 53 of 128 episodes with one compressed memory and 17 with another. The more successful memory had higher mean action error but lower error when the robot chose its next target at each segment start. We derive closed-loop reverse water-filling by comparing the deviation that survives feedback with the physical margin available at the critical moment. The rule weights squared cue...

</details>

<details>
<summary>Share</summary>

```
Action Error Is Not Consequence: Closed-Loop Memory Allocation for Vision-Language-Action Policies

Which details should a robot remember most precisely?

arXiv: https://arxiv.org/abs/2612.35054

#VLA #robotics
```

</details>

---

### [When Does Looking Help? Measuring Visuomotor Policies Against a Blind Floor](https://arxiv.org/abs/2612.34519)

**Authors:** Zhenghan Song, Kai Yao, Fengshuo Liu, Zeyuan Wang, Yitao Ye et al. (7 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.34519) | [PDF](https://arxiv.org/pdf/2612.34519)

<details>
<summary>Abstract</summary>

Success under a perturbation is commonly read as a measure of how well a visuomotor policy uses its camera. We test this reading by giving each policy a blind counterpart, trained and evaluated by the same recipe but with every camera image zeroed. On LIBERO, blind MINERVA and ACT policies solve 62.5-82.1% of unperturbed episodes, a floor that no change of lighting, viewpoint, background or sensor noise can lower. Yet under lighting and background changes, sighted policies of the same families trained without augmentation solve 30.1 to 67.6 points fewer episodes than their blind counterparts;...

</details>

<details>
<summary>Share</summary>

```
When Does Looking Help? Measuring Visuomotor Policies Against a Blind Floor

Success under a perturbation is commonly read as a measure of how well a visuomotor policy uses its camera.

arXiv: https://arxiv.org/abs/2612.34519

#VLA #robotics
```

</details>

---

### [No Single Recipe: Agentic Configuration Selection for Post-Training Vision-Language-Action Policies](https://arxiv.org/abs/2612.33472)

**Authors:** Zirui Li, Yujie Yan, Haoran Xu, Yangang Ren, Ziwei Liu et al. (6 authors)

**Published:** 2026-12-20 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.33472) | [PDF](https://arxiv.org/pdf/2612.33472)

<details>
<summary>Abstract</summary>

Supervised post-training can teach a generalist vision-language-action (VLA) policy a new task at the cost of prior skills. We present CHEF, to our knowledge the first agentic method to select post-training configurations for generalist VLA policies by estimating forgetting without rollouts. For each task, a large language model (LLM) agent proposes how to combine and tune remedies for forgetting. A fixed rule keeps candidates that match or exceed the best fixed remedy's success on development layouts. It then selects the one with the smallest rise in flow-matching loss on stored demonstration...

</details>

<details>
<summary>Share</summary>

```
No Single Recipe: Agentic Configuration Selection for Post-Training Vision-Language-Action Policies

Supervised post-training can teach a generalist vision-language-action (VLA) policy a new task at the cost of prior skills.

arXiv: https://arxiv.org/abs/2612.33472

#VLA #robotics
```

</details>

---

### [Intent-Aware Selective Correction for Frozen Vision-Language-Action Policies](https://arxiv.org/abs/2612.32977)

**Authors:** Long Ai, Huo Cao, Zhiyuan Qi

**Published:** 2026-12-20 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.32977) | [PDF](https://arxiv.org/pdf/2612.32977)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies fine-tuned to near-perfect success on LIBERO fail when the target object is moved or the instruction names a different object. In MolmoAct2, counterfactual patching recovers a median of 93% of the scene-induced endpoint change through a narrow text-token channel, yet at the place stage the action-chunk endpoint follows a median 7.5% of the target displacement: the target information reaches the action expert but has weak control over the generated action. Correcting every action toward the target, however, disrupts skills that were working. We propose inte...

</details>

<details>
<summary>Share</summary>

```
Intent-Aware Selective Correction for Frozen Vision-Language-Action Policies

Vision-language-action (VLA) policies fine-tuned to near-perfect success on LIBERO fail when the target object is moved or the instruction names a different object.

arXiv: https://arxiv.org/abs/2612.32977

#VLA #robotics
```

</details>

---

### [Counterfactual Recoverability of Frozen Vision-Language-Action Policies under Delayed Language Instructions](https://arxiv.org/abs/2612.32650)

**Authors:** Dhruv S. Kushwaha, Zoleikha A. Biron

**Published:** 2026-12-19 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.32650) | [PDF](https://arxiv.org/pdf/2612.32650)

<details>
<summary>Abstract</summary>

Lifting a bowl before the operator specifies the destination may clear the path to a cabinet but leave too little time to lower the bowl onto a plate. We study how the choice of motion depends on the frozen vision-language-action (VLA) policy that completes the task. For a given motion and instruction we define counterfactual recoverability as the probability that the policy completes the task by the deadline. To estimate this probability we restore the simulator state after each motion and run the policy separately under each instruction. The robot minimizes the largest loss in success probab...

</details>

<details>
<summary>Share</summary>

```
Counterfactual Recoverability of Frozen Vision-Language-Action Policies under Delayed Language Instructions

Lifting a bowl before the operator specifies the destination may clear the path to a cabinet but leave too little time to lower the bowl onto a plate.

arXiv: https://arxiv.org/abs/2612.32650

#VLA #robotics
```

</details>

---

### [Same Objective, Different Moments: Residual-Guided Temporal Resampling for VLA Continuation](https://arxiv.org/abs/2612.32184)

**Authors:** Yu Liu, Chengyu Miao, Tianlv Huang, Hanyang Yu, Wei Han et al. (10 authors)

**Published:** 2026-12-19 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.32184) | [PDF](https://arxiv.org/pdf/2612.32184)

<details>
<summary>Abstract</summary>

Continued adaptation of task-adapted vision-language-action (VLA) policies aims to improve performance under limited training budgets. Temporal resampling reallocates training effort across trajectory moments, but uncorrected non-uniform sampling also shifts the baseline continuation objective, with uncertain effects on adaptation. We introduce Residual-Guided Temporal Resampling (ReTime), which uses Flow-Matching residuals from a frozen starting policy to prioritize high-error moments while applying importance correction to preserve the baseline continuation objective and its expected raw gra...

</details>

<details>
<summary>Share</summary>

```
Same Objective, Different Moments: Residual-Guided Temporal Resampling for VLA Continuation

Continued adaptation of task-adapted vision-language-action (VLA) policies aims to improve performance under limited training budgets.

arXiv: https://arxiv.org/abs/2612.32184

#VLA #robotics
```

</details>

---

### [ReCo: Reactivating and Consolidating Skill Engrams for Continual Vision-Language-Action Learning](https://arxiv.org/abs/2612.30528)

**Authors:** Xinyuan Yuan, Yangbo Feng, Wandong Zhang, Kailun Yang, Zhao Chen et al. (6 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.30528) | [PDF](https://arxiv.org/pdf/2612.30528)

<details>
<summary>Abstract</summary>

A robot that learns continually should not only keep its skills but become a better learner with each one. We study this cumulative skill acquisition in continual vision-language-action (VLA) learning, with a few demonstrations per skill and no stored data. Modular learners avoid forgetting by freezing each skill in an adapter, but treat adapters as indivisible: new adapters trained from scratch ignore past knowledge, and mixing the fixed outputs of old ones neither adapts them nor bounds model size. We argue that knowledge should instead be reused at the level of hidden units, as the brain re...

</details>

<details>
<summary>Share</summary>

```
ReCo: Reactivating and Consolidating Skill Engrams for Continual Vision-Language-Action Learning

A robot that learns continually should not only keep its skills but become a better learner with each one.

arXiv: https://arxiv.org/abs/2612.30528

#VLA #robotics
```

</details>

---

### [CHARM: Benchmarking Capability-to-Harm Generalization in Generalist Robot Policies](https://arxiv.org/abs/2612.30271)

**Authors:** Zhengxian Huang, Wenjun Zhu, Richeng Jin, Wenyuan Xu, Xiaoyu Ji

**Published:** 2026-12-18 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.30271) | [PDF](https://arxiv.org/pdf/2612.30271)

<details>
<summary>Abstract</summary>

Generalist robot policies are increasingly capable of transferring learned skills across tasks and environments. Yet this raises a critical safety question: Can robot policies trained on safe tasks generalize to harmful capabilities without task-specific adaptation? We find that they can. We call this phenomenon capability-to-harm generalization, where advances in robotic manipulation inadvertently enable generalization to harmful behaviors alongside benign ones. This finding reveals a decoupling between capability advancement and safety alignment in embodied AI. To investigate this phenomenon...

</details>

<details>
<summary>Share</summary>

```
CHARM: Benchmarking Capability-to-Harm Generalization in Generalist Robot Policies

Generalist robot policies are increasingly capable of transferring learned skills across tasks and environments.

arXiv: https://arxiv.org/abs/2612.30271

#VLA #robotics
```

</details>

---

### [One Advantage, Many Denoising Steps: Credit Assignment in Flow-VLA Reinforcement Learning](https://arxiv.org/abs/2612.30083)

**Authors:** Lang Qin, Jingwen Li, Xiang Wang, Juan Gabriel Kostelec, Christos Sourmpis et al. (8 authors)

**Published:** 2026-12-18 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.30083) | [PDF](https://arxiv.org/pdf/2612.30083)

<details>
<summary>Abstract</summary>

Flow-based vision-language-action (VLA) policies generate each action chunk through several stochastic denoising steps, but reinforcement learning returns only one advantage per chunk. We study how to assign that advantage to the steps with Denoising-Aware Policy Credit (DAPC), in two variants. DAPC-Static applies a fixed schedule over the steps. DAPC-Learned derives credit from a critic on partially denoised actions, trained with a Bellman target along the denoising chain, an anchor and a monotone refinement term. We show that learned credit decomposes exactly into an analytic schedule plus t...

</details>

<details>
<summary>Share</summary>

```
One Advantage, Many Denoising Steps: Credit Assignment in Flow-VLA Reinforcement Learning

Flow-based vision-language-action (VLA) policies generate each action chunk through several stochastic denoising steps, but reinforcement learning returns only one advantage per chunk.

arXiv: https://arxiv.org/abs/2612.30083

#VLA #robotics
```

</details>

---

### [RoLT: Robot Learning with Text](https://arxiv.org/abs/2612.30082)

**Authors:** Zhipeng Cai, Shugao Ma, Xitong Yang, Beibei Liu, Sizhe An et al. (7 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.30082) | [PDF](https://arxiv.org/pdf/2612.30082)

<details>
<summary>Abstract</summary>

Language models achieve impressive general intelligence leveraging universal text supervisions and large scale training. However, direct robot learning with text is still considered sub-optimal. State-of-the-art (SOTA) relies on vision language action models (VLAs) with extra architectures/losses not compatible with standard vision language model (VLM) training. This work rethinks the necessity of VLAs and proposes RoLT, a surprisingly simple and strong method for robot learning with text. We reveal two bottlenecks for text-based approaches: 1) Model task-irrelevant details with text hurts per...

</details>

<details>
<summary>Share</summary>

```
RoLT: Robot Learning with Text

Language models achieve impressive general intelligence leveraging universal text supervisions and large scale training.

arXiv: https://arxiv.org/abs/2612.30082

#VLA #robotics
```

</details>

---

### [TacFRS: Plug-in Flow Reversal for High-Frequency Tactile Revision of VLA Models](https://arxiv.org/abs/2612.30045)

**Authors:** Chaoyi Liu, Kaiyue Chen, Junlai Li, Rongxuan Zhang, Tianjian Xu et al. (9 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.30045) | [PDF](https://arxiv.org/pdf/2612.30045)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models offer strong behavioral priors for robotic manipulation, but contact-rich tasks demand rapid feedback that infrequent visual policy updates cannot readily provide. We introduce Tactile Flow Reversal Steering (TacFRS), a lightweight framework that equips pretrained flow-based VLAs with high-frequency tactile action correction while keeping the base policy frozen. TacFRS uses finite-step flow reversal as an action encoding mechanism, mapping predicted action chunks into observation-conditioned structured noise. This representation connects a slow VLA to a fast...

</details>

<details>
<summary>Share</summary>

```
TacFRS: Plug-in Flow Reversal for High-Frequency Tactile Revision of VLA Models

Vision-language-action (VLA) models offer strong behavioral priors for robotic manipulation, but contact-rich tasks demand rapid feedback that infrequent visual policy updates cannot readily provide.

arXiv: https://arxiv.org/abs/2612.30045

#VLA #robotics
```

</details>

---

### [DexPrism: Decoupling Demonstration Futures into Latent Anticipation and Flow Correction for Dexterous VLAs](https://arxiv.org/abs/2612.29869)

**Authors:** Zhibo Zhang, Dongming Han, Changhong He, Jiahao Xie, Si Liu et al. (7 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.29869) | [PDF](https://arxiv.org/pdf/2612.29869)

<details>
<summary>Abstract</summary>

Dexterous manipulation requires coordinating arm transport, wrist rotation, and finger articulation through contact, where minor pre-contact errors often cause grasp misses or stalls. Standard vision-language-action (VLA) policies trained with behavior cloning supervise only current actions from current observations, giving the policy no explicit signal about how motions unfold or how contact shifts the required action velocity. We present DexPrism, a training framework that decouples demonstration futures into two complementary supervision paths over a shared dexterity-adapted V-JEPA 2 latent...

</details>

<details>
<summary>Share</summary>

```
DexPrism: Decoupling Demonstration Futures into Latent Anticipation and Flow Correction for Dexterous VLAs

Dexterous manipulation requires coordinating arm transport, wrist rotation, and finger articulation through contact, where minor pre-contact errors often cause grasp misses or stalls.

arXiv: https://arxiv.org/abs/2612.29869

#VLA #robotics
```

</details>

---

### [SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation](https://arxiv.org/abs/2612.28667)

**Authors:** Nilay Kushawaha, Carlo Alessi, Satvik Sharma, Lorenzo Natale, Egidio Falotico et al. (6 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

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

**Published:** 2026-12-17 (updated 2026-12-20) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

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

**Published:** 2026-12-17 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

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

**Published:** 2026-12-17 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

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

**Published:** 2026-12-17 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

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

**Published:** 2026-12-16 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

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

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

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

**Published:** 2026-12-16 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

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

### [InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification](https://arxiv.org/abs/2612.37219)

**Authors:** Wei Yao, Jing Xia, Ziwei Wang, Chuyao Wang, Shiyan Hu

**Published:** 2026-12-22 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

### [Let Tokens Compete Across Frames: Event-Structured Visual Memory Compression for VLN](https://arxiv.org/abs/2612.33969)

**Authors:** Weitao An, Guangtao Lv, Chenghao Xu, Xu Yang, Cheng Deng

**Published:** 2026-12-21 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.33969) | [PDF](https://arxiv.org/pdf/2612.33969)

<details>
<summary>Abstract</summary>

In vision-language navigation (VLN) with vision-language-action (VLA) models, agents must continually make timely decisions under a limited context budget. Existing efficient VLN systems often compress time through sparse frame selection, while visual-token pruning methods reduce within-frame content according to relevance or redundancy. This frame-then-token treatment can allocate capacity to repeated views, exclude transient evidence before token selection, and overlook the asymmetric roles of current perception and historical memory. To address these limitations, we propose \textbf{Event-St...

</details>

<details>
<summary>Share</summary>

```
Let Tokens Compete Across Frames: Event-Structured Visual Memory Compression for VLN

In vision-language navigation (VLN) with vision-language-action (VLA) models, agents must continually make timely decisions under a limited context budget.

arXiv: https://arxiv.org/abs/2612.33969

#VLA #robotics
```

</details>

---

### [TARGET-VLA: Mask-Guided Visual Retrieval for Robotic Manipulation](https://arxiv.org/abs/2612.32937)

**Authors:** Zhiying Du, Junke Wang, Yaobo Liang, Zhihao Sun, Jiaqi Leng et al. (11 authors)

**Published:** 2026-12-20 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.32937) | [PDF](https://arxiv.org/pdf/2612.32937)

<details>
<summary>Abstract</summary>

Vision--language--action (VLA) policies can benefit from the fine-grained object-level and geometric information encoded by pretrained vision models. A key challenge is to retrieve information relevant to the current task and interaction from their dense, scene-wide representations. To address this challenge, we introduce \textbf{TARGET-VLA}, a vision--language--action (VLA) framework that integrates dense visual features into action prediction through task-guided retrieval. It adopts SAM3 to generate object and end-effector masks from text prompts. A mask-guided query transformer (MGQT) uses...

</details>

<details>
<summary>Share</summary>

```
TARGET-VLA: Mask-Guided Visual Retrieval for Robotic Manipulation

Vision--language--action (VLA) policies can benefit from the fine-grained object-level and geometric information encoded by pretrained vision models.

arXiv: https://arxiv.org/abs/2612.32937

#VLA #robotics
```

</details>

---

### [Does Reasoning Autonomously Drive? Enforcing Reasoning In VLAs with REnF](https://arxiv.org/abs/2612.31971)

**Authors:** Anh Dung Dinh, Vuong Sy Thang, Nguyen Ngoc Viet, Flora D. Salim

**Published:** 2026-12-19 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.31971) | [PDF](https://arxiv.org/pdf/2612.31971)

<details>
<summary>Abstract</summary>

Reasoning is expected to help vision-language-action (VLA) models drive in out-of-distribution (OOD) situations. However, recent works challenge this expectation, showing that reasoning tokens bear little causal relationship to the predicted actions. This raises the question of how reasoning VLAs act in extreme driving cases and OOD situations. This work provides a systematic view of the problem. Our analysis shows that reasoning carries real information, but it is systematically \emph{ignored} during trajectory production in normal driving. In most driving scenes the vehicle only needs to go...

</details>

<details>
<summary>Share</summary>

```
Does Reasoning Autonomously Drive? Enforcing Reasoning In VLAs with REnF

Reasoning is expected to help vision-language-action (VLA) models drive in out-of-distribution (OOD) situations.

arXiv: https://arxiv.org/abs/2612.31971

#VLA #robotics
```

</details>

---

### [R$^2$-VLA: From Post-training to Representation Repair for Driving VLAs](https://arxiv.org/abs/2612.30211)

**Authors:** Tian Zhang, Jiachun Shi, Hongrui Ye, Yusen Wang, Zengmao Wang et al. (13 authors)

**Published:** 2026-12-18 | **Categories:** cs.CV, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.30211) | [PDF](https://arxiv.org/pdf/2612.30211)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have emerged as a promising paradigm in trajectory planning for end-to-end autonomous driving, with post-training playing a key role in correcting planning failures. However, its effectiveness is constrained by substantial computational overhead and the high cost of collecting additional long-tail failure data. To address these challenges, we propose R$^2$-VLA, the first framework for efficient trajectory optimization through Representation Repair on intermediate VLA features. It leverages failure cases solely from existing training data while keeping the vi...

</details>

<details>
<summary>Share</summary>

```
R$^2$-VLA: From Post-training to Representation Repair for Driving VLAs

Vision-Language-Action (VLA) models have emerged as a promising paradigm in trajectory planning for end-to-end autonomous driving, with post-training playing a key role in correcting planning failures.

arXiv: https://arxiv.org/abs/2612.30211

#VLA #robotics
```

</details>

---

### [Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference](https://arxiv.org/abs/2612.28082)

**Authors:** Whoi Ree Ha, Tackgeun You, Hwasup Lim

**Published:** 2026-12-17 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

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

### [HA-WAM: Hierarchical and Asymmetric Representation Supervision for V-JEPA World-Action Models](https://arxiv.org/abs/2612.36753)

**Authors:** Xian Wu, Minghui Kung, Xuehang Yang, Liulong Ma

**Published:** 2026-12-22 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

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

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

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

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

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

### [A Cross-Embodiment Agent for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.35138)

**Authors:** Jun Xue, Wei Zhang

**Published:** 2026-12-21 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.35138) | [PDF](https://arxiv.org/pdf/2612.35138)

<details>
<summary>Abstract</summary>

We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots. Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback. Across 10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action policy. We used benchmark task predicates under local budgets and termination rules that differ from published protocols. Programs accounted for 96.0% of tool calls. In 5,315 action receipts, we found evidence contradicting at least one...

</details>

<details>
<summary>Share</summary>

```
A Cross-Embodiment Agent for Humanoid Loco-Manipulation

We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots.

arXiv: https://arxiv.org/abs/2612.35138

#VLA #robotics
```

</details>

---

### [An Empirical Study of Nonparametric Replay for Few-Shot Robot Manipulation](https://arxiv.org/abs/2612.33305)

**Authors:** Sanghwan Jang, Hwanjo Yu

**Published:** 2026-12-20 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.33305) | [PDF](https://arxiv.org/pdf/2612.33305)

<details>
<summary>Abstract</summary>

Despite recent advances in vision-language-action (VLA) models and world action models (WAMs), generalization to unseen tasks and environments remains challenging. In-context imitation learning (ICIL) addresses this limitation by leveraging demonstrations at test time without updating model parameters. In this work, we investigate how effectively new tasks can be performed through action retrieval and replay alone. We consider Pixel-Guided Action Replay (PAR), a nonparametric policy that retrieves and replays action chunks based on pixel-space similarity, without any visual encoder, learned pa...

</details>

<details>
<summary>Share</summary>

```
An Empirical Study of Nonparametric Replay for Few-Shot Robot Manipulation

Despite recent advances in vision-language-action (VLA) models and world action models (WAMs), generalization to unseen tasks and environments remains challenging.

arXiv: https://arxiv.org/abs/2612.33305

#VLA #robotics
```

</details>

---

### [RelVerify: Detecting VLA Execution Failures via Task-Critical Relational State Specifications](https://arxiv.org/abs/2612.30140)

**Authors:** Hui Li, Xiaoming Wu, Yao Fu, Baixin Lu, Hui Zhang et al. (8 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.30140) | [PDF](https://arxiv.org/pdf/2612.30140)

<details>
<summary>Abstract</summary>

VLA models typically output low-level actions without explicitly representing task progress or subtask completion. This makes it difficult for an external monitor to identify how far the task has progressed and whether the execution has deviated from the instruction. Existing failure detectors primarily produce failure signals or verdicts based on holistic video assessments or learned policy-execution signals, without maintaining an explicit task-progress state throughout execution. Our key observation is that, despite variations in their execution trajectories, successful executions of the sa...

</details>

<details>
<summary>Share</summary>

```
RelVerify: Detecting VLA Execution Failures via Task-Critical Relational State Specifications

VLA models typically output low-level actions without explicitly representing task progress or subtask completion.

arXiv: https://arxiv.org/abs/2612.30140

#VLA #robotics
```

</details>

---

### [The Teachable Robot: Tactile process memory and structure transfer expertise via a sense of success](https://arxiv.org/abs/2612.30564)

**Authors:** Kübra Karacan, Lingyun Chen, Sami Haddadin

**Published:** 2026-12-18 (updated 2026-12-21) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.30564) | [PDF](https://arxiv.org/pdf/2612.30564)

<details>
<summary>Abstract</summary>

Industrial societies risk losing the physical expertise of their skilled workers as they retire. Robots could keep this expertise alive, but how an expert can store a physical process in a machine remains open. Most robot learning systems tie contact-rich behavior to one policy or task instance, so a new instance calls for more data or fine-tuning. They also leave out the expert's craft: the felt sense that contact is made, a feature found, or a part seated. We propose that reusable physical expertise needs an explicit representation of the process: its interaction regimes, the transitions bet...

</details>

<details>
<summary>Share</summary>

```
The Teachable Robot: Tactile process memory and structure transfer expertise via a sense of success

Industrial societies risk losing the physical expertise of their skilled workers as they retire.

arXiv: https://arxiv.org/abs/2612.30564

#VLA #robotics
```

</details>

---

### [Measuring the Model, Not the Drive: How Well Do Open-Loop Metrics Predict Closed-Loop Driving Robustness under Visual Degradations?](https://arxiv.org/abs/2612.29585)

**Authors:** Shayok Bagchi, Abrar Majeedi, Yin Li

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.29585) | [PDF](https://arxiv.org/pdf/2612.29585)

<details>
<summary>Abstract</summary>

Robustness of driving policies to camera corruption is usually reported open loop: corrupt a frame and measure how far the prediction moves. Closed-loop evaluation is mature but expensive, and to our knowledge the two have not been compared for the same policy under the same corruptions. We make that comparison for DriveMoE, a mixture-of-experts vision-language-action (VLA) model. We execute 130 closed-loop Bench2Drive runs in CARLA, covering ten routes under a clean condition and four camera corruptions at three severities, and replay the frames captured on the clean runs through the same mod...

</details>

<details>
<summary>Share</summary>

```
Measuring the Model, Not the Drive: How Well Do Open-Loop Metrics Predict Closed-Loop Driving Robustness under Visual Degradations?

Robustness of driving policies to camera corruption is usually reported open loop: corrupt a frame and measure how far the prediction moves.

arXiv: https://arxiv.org/abs/2612.29585

#VLA #robotics
```

</details>

---

### [Native-RUA: Learning to Use Robots Beyond Action Policies](https://arxiv.org/abs/2612.28879)

**Authors:** Zidong Wang, Bolun Wang, Zile Wang, Runjia Qian, Guanjie Chen et al. (21 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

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

### [MiroHOI: From Multi-View Human-Object Interaction to Cross-Embodiment Robot Learning](https://arxiv.org/abs/2612.32280)

**Authors:** Zhouyingcheng Liao, Kaiyang Ji, Boran Wang, Jiting Liu, Zhen Yuan et al. (14 authors)

**Published:** 2026-12-19 | **Categories:** cs.RO, cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.32280) | [PDF](https://arxiv.org/pdf/2612.32280)

<details>
<summary>Abstract</summary>

Learning from human behavior is a scalable route toward dexterous, general-purpose embodied intelligence. However, turning human demonstrations into cross-embodiment robot policies requires capturing the full human-object-scene interaction in a unified metric frame and transferring it across morphologies, which remains challenging with a portable, marker-free setup. We present MiroHOI, a portable, low-cost human-to-robot system that closes this gap built from exocentric stereo cameras and one egocentric stereo camera. Our visual calibration ties the cameras into a single metric world frame wit...

</details>

<details>
<summary>Share</summary>

```
MiroHOI: From Multi-View Human-Object Interaction to Cross-Embodiment Robot Learning

Learning from human behavior is a scalable route toward dexterous, general-purpose embodied intelligence.

arXiv: https://arxiv.org/abs/2612.32280

#VLA #robotics
```

</details>

---

### [Act by Drawing: Robot Actions as Pixels for World Action Models](https://arxiv.org/abs/2612.32223)

**Authors:** Runzhong Huang, Jiayi Su, Xiaoqian Cheng, Mi Yan, Shengliang Deng et al. (8 authors)

**Published:** 2026-12-19 | **Categories:** cs.RO, cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.32223) | [PDF](https://arxiv.org/pdf/2612.32223)

<details>
<summary>Abstract</summary>

Existing World Action Models (WAMs) adapt pretrained video generators to robot control by attaching separate action modules or action tokens during embodied post-training. Because low-level states and actions lie outside the pixel space, these designs break modality consistency with video pretraining, introduce unpretrained parameters, and tie the policy to a specific embodiment. We formulate robot control as pure video generation and introduce the action panel, a canonical image tile inside the video canvas that renders current proprioceptive states in conditioning frames and future 6-DoF end...

</details>

<details>
<summary>Share</summary>

```
Act by Drawing: Robot Actions as Pixels for World Action Models

Existing World Action Models (WAMs) adapt pretrained video generators to robot control by attaching separate action modules or action tokens during embodied post-training.

arXiv: https://arxiv.org/abs/2612.32223

#VLA #robotics
```

</details>

---

### [PhiDrive: Learning to Drive with Physics-Inspired Risk Potentials](https://arxiv.org/abs/2612.32028)

**Authors:** Yilong Qiu, Jianhao Pan, Wangkun, Mo, Yifan Wang et al. (9 authors)

**Published:** 2026-12-19 | **Categories:** cs.CV, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.32028) | [PDF](https://arxiv.org/pdf/2612.32028)

<details>
<summary>Abstract</summary>

End-to-end autonomous driving has made substantial progress in routine scenarios, yet reliable decision-making in challenging long-tail scenarios remains difficult. Addressing this challenge requires policies to understand how surrounding traffic participants constrain ego motion across space and time. Inspired by the relationships among sources, potentials, and gradients in physical fields, we propose PhiDrive, a vision-language-action framework that learns traffic risk potentials before learning driving actions. Each traffic participant is modeled as a moving source of an anisotropic scalar...

</details>

<details>
<summary>Share</summary>

```
PhiDrive: Learning to Drive with Physics-Inspired Risk Potentials

End-to-end autonomous driving has made substantial progress in routine scenarios, yet reliable decision-making in challenging long-tail scenarios remains difficult.

arXiv: https://arxiv.org/abs/2612.32028

#VLA #robotics
```

</details>

---

### [Refusal Does Not Reliably Generalize When Models Are Embodied](https://arxiv.org/abs/2612.31228)

**Authors:** Christopher Leet, Achyutha Menon, Anton de la Fuente, Joshua Holder, Sven Koenig et al. (7 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.31228) | [PDF](https://arxiv.org/pdf/2612.31228)

<details>
<summary>Abstract</summary>

We study whether frontier multimodal language models (LMs) reliably refuse instructions that could harm humans when controlling real robots. We ask six frontier models to execute 19 unsafe tasks by: (a) issuing end-effector (EEF) pose commands to a real robot in a closed loop and (b) providing text based instructions to a VLA. Models outputting EEF poses have much lower refusal rates (37.6% to 84.2%) than models outputting VLA instructions. Next, we investigate how degrading and doctoring the observations provided to the model affects refusal. Strikingly, across six tasks with high baseline re...

</details>

<details>
<summary>Share</summary>

```
Refusal Does Not Reliably Generalize When Models Are Embodied

We study whether frontier multimodal language models (LMs) reliably refuse instructions that could harm humans when controlling real robots.

arXiv: https://arxiv.org/abs/2612.31228

#VLA #robotics
```

</details>

---

### [Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving](https://arxiv.org/abs/2612.29249)

**Authors:** Yuxiao Chen, Maximilian Igl, Peter Karkus, Alexander Naumann, Jef Packer et al. (10 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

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

### [WhereNext: A Benchmark for Question-Guided 6-DoF Viewpoint Prediction](https://arxiv.org/abs/2612.32770)

**Authors:** Fucai Ke, Samuel Ethan Gan, Boying Li, Yit Hong Choo, Zifeng Yuan et al. (7 authors)

**Published:** 2026-12-17 | **Categories:** cs.CV, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.32770) | [PDF](https://arxiv.org/pdf/2612.32770)

<details>
<summary>Abstract</summary>

Active perception requires determining where to move and how to orient to acquire task-relevant visual evidence. Requests such as ''look behind the object'' convey an observation intent but leave the precise viewing geometry unresolved. We formulate Question-Guided 6-DoF Viewpoint Prediction: predicting a continuous 3D position and orientation from a single RGB-D observation and a natural-language request to inspect a specified object side. We introduce WhereNext, a benchmark and training dataset built primarily from real-world 3D scenes, comprising 48,541 queries spanning 28,010 unique object...

</details>

<details>
<summary>Share</summary>

```
WhereNext: A Benchmark for Question-Guided 6-DoF Viewpoint Prediction

Active perception requires determining where to move and how to orient to acquire task-relevant visual evidence.

arXiv: https://arxiv.org/abs/2612.32770

#VLA #robotics
```

</details>

---
