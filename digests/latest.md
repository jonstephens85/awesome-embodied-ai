# What's New

Papers discovered in the run at **2026-12-29 22:00 UTC**.

**New this run:** 39

[Dashboard](../docs/index.html) · [Back to Home](../README.md)

---

## Egocentric Data (4)

### [TouchOrPose: Auditing Whether Vision-to-Touch Models See Force or Only Hand Pose](https://arxiv.org/abs/2612.44071)

**Authors:** Zhuoyu Wu, Wenhui Ou, Yixing Zhang, Dongjun Wu, Xuhong Qiu et al. (13 authors)

**Published:** 2026-12-28 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "egocentric video" in abstract; project page; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.44071) | [PDF](https://arxiv.org/pdf/2612.44071) | [Project Page](https://reaganwu.github.io/TouchOrPose) | [Code](https://github.com/ReaganWu/TouchOrPose)

<details>
<summary>Abstract</summary>

Robots increasingly learn from human video, which shows how hands move but not how hard they press. Vision-to-touch models promise to supply this missing signal by predicting pressure from egocentric video. Yet it is unclear whether what they predict is touch at all. Pressure is correlated with hand pose, since a closed hand usually presses, so a model can score well by reading pose alone. Current metrics cannot tell the difference: on EgoTouch, one constant map per hand earns 66% of the best model's overlap score. We present TouchOrPose, a diagnostic benchmark that tests whether predicted tou...

</details>

<details>
<summary>Share</summary>

```
TouchOrPose: Auditing Whether Vision-to-Touch Models See Force or Only Hand Pose

Robots increasingly learn from human video, which shows how hands move but not how hard they press.

arXiv: https://arxiv.org/abs/2612.44071
Project page: https://reaganwu.github.io/TouchOrPose
Code: https://github.com/ReaganWu/TouchOrPose

#egocentric #robotlearning
```

</details>

---

### [Video Diffusion Models as Critics: Learning 3D Hand Reconstruction from Unlabeled Video](https://arxiv.org/abs/2612.43640)

**Authors:** Zhexin Liang, Yuxi Wang, Wenqi Ouyang, Xingang Pan

**Published:** 2026-12-27 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.43640) | [PDF](https://arxiv.org/pdf/2612.43640) | [Project Page](https://zhexinliang.github.io/CriticHand_page/)

<details>
<summary>Abstract</summary>

We propose CriticHand, a method for learning 3D hand reconstruction from unlabeled video by exploiting the spatial understanding of video diffusion models. Existing hand reconstruction models rely heavily on large-scale datasets acquired with specialized capture systems or annotated through costly manual effort and optimization. Annotation inaccuracies and differences across capture setups can limit their generalization. We show that a frozen video diffusion model conditioned on the predicted hands can serve as a differentiable critic that is sensitive to both the 2D location and the depth of...

</details>

<details>
<summary>Share</summary>

```
Video Diffusion Models as Critics: Learning 3D Hand Reconstruction from Unlabeled Video

We propose CriticHand, a method for learning 3D hand reconstruction from unlabeled video by exploiting the spatial understanding of video diffusion models.

arXiv: https://arxiv.org/abs/2612.43640
Project page: https://zhexinliang.github.io/CriticHand_page/

#egocentric #robotlearning
```

</details>

---

### [Gamma-Zero ($γ_0$): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.44265)

**Authors:** Jiakun Zheng, Zehao Yu, Feng Jian, Jiyuan Shi, Chenjia Bai et al. (6 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44265) | [PDF](https://arxiv.org/pdf/2612.44265)

<details>
<summary>Abstract</summary>

Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects. Learning such coordination across diverse tasks and environments remains challenging, particularly given the cost of collecting large-scale whole-body demonstrations. In this report, we present $γ_0$, a coarse-to-fine world-action model for humanoid whole-body loco-manipulation. Our approach builds on the observation that the same hand-object interaction can be realized through different whole-body motions. This flexibility allows us to lea...

</details>

<details>
<summary>Share</summary>

```
Gamma-Zero ($γ_0$): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation

Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects.

arXiv: https://arxiv.org/abs/2612.44265

#egocentric #robotlearning
```

</details>

---

### [EgoTUI: Egocentric Tactile Universal Interface from Human to Humanoid](https://arxiv.org/abs/2612.44148)

**Authors:** Junhang Wei, Wenjia Li, Chaofan Zhang, Ziming Dou, Wenkai Xie et al. (15 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric human" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44148) | [PDF](https://arxiv.org/pdf/2612.44148)

<details>
<summary>Abstract</summary>

Egocentric human video scales dexterous manipulation data collection yet lacks the high-dimensional tactile sensing needed for contact-rich tasks. Parallel-jaw grippers and bulky visuotactile sensors make data collection with bare hands unfeasible, whereas tactile gloves and exoskeletons provide only sparse or scalar tactile measurements while obscuring hand appearance. EgoTUI is an egocentric vision-tactile infrastructure designed to acquire high-dimensional tactile signals without compromising egocentric visual observation or human-robot hardware parity. EgoTUI centers on the Imprint Tactile...

</details>

<details>
<summary>Share</summary>

```
EgoTUI: Egocentric Tactile Universal Interface from Human to Humanoid

Egocentric human video scales dexterous manipulation data collection yet lacks the high-dimensional tactile sensing needed for contact-rich tasks.

arXiv: https://arxiv.org/abs/2612.44148

#egocentric #robotlearning
```

</details>

---

## Vision-Language-Action Models (18)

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

## World Models (17)

### [Do Physical World Models Get Interventions Right? Exact Counterfactual Tests in Fission and Fusion](https://arxiv.org/abs/2612.43794)

**Authors:** Bahumanya R G, Samrendra Roy, Kazuma Kobayashi, Syed Bahauddin Alam

**Published:** 2026-12-27 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.43794) | [PDF](https://arxiv.org/pdf/2612.43794) | [Code](https://github.com/bahumanyarg11/ICWM)

<details>
<summary>Abstract</summary>

World models are often selected by forecast error on held-out trajectories, yet are used to predict what happens when actions change. We test that second ability directly. Two physical simulators, a fission-reactor model and the TORAX tokamak transport code, allow exact replay from any saved state, giving the true response to any completed intervention. Across up to ten model families, forecast error and relative intervention-effect error rank models identically for new sequences from the training distribution (Kendall $τ_b=1.00$ on both simulators). For single-step, sustained and out-of-range...

</details>

<details>
<summary>Share</summary>

```
Do Physical World Models Get Interventions Right? Exact Counterfactual Tests in Fission and Fusion

World models are often selected by forecast error on held-out trajectories, yet are used to predict what happens when actions change.

arXiv: https://arxiv.org/abs/2612.43794
Code: https://github.com/bahumanyarg11/ICWM

#worldmodels #robotics
```

</details>

---

### [Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE](https://arxiv.org/abs/2612.43772)

**Authors:** Yanzuo Lu, Ronglai Zuo, Shuiyang Mao, Wei Liu, Stefanos Zafeiriou et al. (6 authors)

**Published:** 2026-12-27 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in abstract; 2 distinct keyword hits; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.43772) | [PDF](https://arxiv.org/pdf/2612.43772) | [Code](https://github.com/mvp-ai-lab/Relay-Forcing)

<details>
<summary>Abstract</summary>

Most recent works on interactive world models distill offline teachers into few-step streaming students through Distribution Matching Distillation (DMD). However, this distillation is heterogeneous, as DMD must not only reduce steps but also address exposure bias and adapt bidirectional attention over a full clip to causal or windowed attention for generating video chunk by chunk. To resolve this mismatch, we introduce Relay Forcing, which pretrains a relay teacher in the streaming regime of the student so that DMD is homogeneous and focuses on reducing steps. In each window, our relay DiT att...

</details>

<details>
<summary>Share</summary>

```
Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE

Most recent works on interactive world models distill offline teachers into few-step streaming students through Distribution Matching Distillation (DMD).

arXiv: https://arxiv.org/abs/2612.43772
Code: https://github.com/mvp-ai-lab/Relay-Forcing

#worldmodels #robotics
```

</details>

---

### [DexTacMimic: Toward Long-Horizon Dexterous Manipulation via Touch World Modeling](https://arxiv.org/abs/2612.43260)

**Authors:** Yibiao Hu, Haoyu Zhao, Xudong Wang, Weiguang Zhao, Xun Xu et al. (9 authors)

**Published:** 2026-12-27 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.43260) | [PDF](https://arxiv.org/pdf/2612.43260) | [Project Page](https://hybdxxw.github.io/DexTacMimic/)

<details>
<summary>Abstract</summary>

Visuomotor imitation policies learn complex manipulation skills from demonstrations, yet they must infer grasp stability from images and proprioception. When the fingers obscure the object, a policy may miss the onset of slip and continue to the next stage after losing its grasp. Changes in fingertip forces can reveal slip before the object visibly moves, giving the hand time to respond. We present DexTacMimic, a visuotactile framework for long-horizon bimanual dexterous manipulation that uses touch to correct grasps and track task progress. The Visuotactile Action Policy adjusts wrist and fin...

</details>

<details>
<summary>Share</summary>

```
DexTacMimic: Toward Long-Horizon Dexterous Manipulation via Touch World Modeling

Visuomotor imitation policies learn complex manipulation skills from demonstrations, yet they must infer grasp stability from images and proprioception.

arXiv: https://arxiv.org/abs/2612.43260
Project page: https://hybdxxw.github.io/DexTacMimic/

#worldmodels #robotics
```

</details>

---

### [CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback](https://arxiv.org/abs/2612.44518)

**Authors:** Jiaxin Bai, Jiaxuan Xiong, Weizhi Fei, Hao Shi, Hongjun Xu et al. (15 authors)

**Published:** 2026-12-28 | **Categories:** cs.LG, cs.CL | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.44518) | [PDF](https://arxiv.org/pdf/2612.44518) | [Code](https://github.com/HKBU-KnowComp/CodeWM-RL)

<details>
<summary>Abstract</summary>

An executable world model is a program that simulates how an environment responds to actions, so that a planner can use it to act. We train small open models to write such programs from a short log of random play, but standard fine-tuning and reinforcement learning fall short for three reasons. First, exact replay of the log favors shortcut programs that ignore rare interactions such as picking up a key. Second, reinforcement learning improves the prediction of state changes but harms the prediction of rewards, which random play rarely reveals. Third, more accurate transition prediction does n...

</details>

<details>
<summary>Share</summary>

```
CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback

An executable world model is a program that simulates how an environment responds to actions, so that a planner can use it to act.

arXiv: https://arxiv.org/abs/2612.44518
Code: https://github.com/HKBU-KnowComp/CodeWM-RL

#worldmodels #robotics
```

</details>

---

### [MimicDuo: Co-Designed Differentiable Physics and Policy Learning for General Humanoid Motion Tracking in Minutes](https://arxiv.org/abs/2612.45358)

**Authors:** Yufei Jia, Zhanxiang Cao, Simiao Wang, Zifan Wang, Meng Li et al. (9 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.45358) | [PDF](https://arxiv.org/pdf/2612.45358) | [Project Page](https://mimicduo.github.io)

<details>
<summary>Abstract</summary>

Training one whole-body humanoid tracking policy on a hundred thousand motions involves two time scales: pose error is local and correctable as it appears, while falls often stem from yaw or gait-phase drift begun seconds earlier. Short-window differentiable simulation gives accurate gradients but cannot see such drift, so existing methods screen the library with a learned world model. Finding drift needs only full-clip forward rollouts, and correcting it only short-window gradients: the state the policy reaches, not the gradient, should cross the long horizon. The simulator must sweep the lib...

</details>

<details>
<summary>Share</summary>

```
MimicDuo: Co-Designed Differentiable Physics and Policy Learning for General Humanoid Motion Tracking in Minutes

Training one whole-body humanoid tracking policy on a hundred thousand motions involves two time scales: pose error is local and correctable as it appears, while falls often stem from yaw or gait-phase drift begun sec...

arXiv: https://arxiv.org/abs/2612.45358
Project page: https://mimicduo.github.io

#worldmodels #robotics
```

</details>

---

### [Perceive, Remember, Respond: Towards Interactive Streaming Video Generation](https://arxiv.org/abs/2612.43209)

**Authors:** Haoran Jia, Qingyu Shi, Ziye Li, Haiyi Qiu, Jinrong Zhang et al. (18 authors)

**Published:** 2026-12-24 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.43209) | [PDF](https://arxiv.org/pdf/2612.43209) | [Project Page](https://haoran-jia.github.io/Awesome-Interactive-Streaming-Video-Generation/)

<details>
<summary>Abstract</summary>

Interactive streaming video generation produces visual output incrementally within a closed loop. Users or agents can act on the output available so far, and the resulting control signals and environmental observations can influence subsequent frames. Our work examines how models and runtime systems jointly support closed-loop interaction. We trace how systems interpret asynchronous inputs for online control, generate video causally from the information available, retain and retrieve scene state beyond the local context window, and schedule computation for real-time feedback. Generation and pl...

</details>

<details>
<summary>Share</summary>

```
Perceive, Remember, Respond: Towards Interactive Streaming Video Generation

Interactive streaming video generation produces visual output incrementally within a closed loop.

arXiv: https://arxiv.org/abs/2612.43209
Project page: https://haoran-jia.github.io/Awesome-Interactive-Streaming-Video-Generation/

#worldmodels #robotics
```

</details>

---

### [Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](https://arxiv.org/abs/2612.44398)

**Authors:** Genmo Team

**Published:** 2026-12-28 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44398) | [PDF](https://arxiv.org/pdf/2612.44398)

<details>
<summary>Abstract</summary>

World models promise scalable robot learning by predicting how actions change the physical world, but frontier video generators distort unfamiliar robot embodiments, lose consistency across synchronized camera views, lack action and state interfaces, and remain too slow for real-time control. We show that scaling causal next-frame prediction yields a generalist world model for simulation and emergent zero-shot robot control. We introduce Mochi 2, a 45-billion-parameter sparse mixture-of-experts model trained on video that includes egocentric and robot video and covers more than 70 human and ro...

</details>

<details>
<summary>Share</summary>

```
Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence

World models promise scalable robot learning by predicting how actions change the physical world, but frontier video generators distort unfamiliar robot embodiments, lose consistency across synchronized camera views,...

arXiv: https://arxiv.org/abs/2612.44398

#worldmodels #robotics
```

</details>

---

### [The Laboratory as a World Model: An Agentic Physical AI Platform for Science](https://arxiv.org/abs/2612.43759)

**Authors:** Kaize Wu, Binxu Li, Kelsey Fu, Runchuan "Ricky" Feng, Di Yin et al. (14 authors)

**Published:** 2026-12-24 | **Categories:** cs.AI, cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.43759) | [PDF](https://arxiv.org/pdf/2612.43759)

<details>
<summary>Abstract</summary>

Laboratory protocols specify what should happen, but the evidence of what happened is often split across video recordings, instrument logs and experimental readouts. Here we introduce LabWM, a physical AI platform that links these records to instrument control and robotic manipulation. Instrument telemetry and standard operating procedures ground the Lab Ontology in recorded events. Multimodal recordings and telemetry capture the laboratory scene, hand and object motion, and instrument state in a dynamic 4D world model. Agents act through LabWM-IDE, which combines instrument computer use and s...

</details>

<details>
<summary>Share</summary>

```
The Laboratory as a World Model: An Agentic Physical AI Platform for Science

Laboratory protocols specify what should happen, but the evidence of what happened is often split across video recordings, instrument logs and experimental readouts.

arXiv: https://arxiv.org/abs/2612.43759

#worldmodels #robotics
```

</details>

---

### [When Do World Models Get "What If" Right? Auditing Self-Imagined Interventions via Checkpoint-Forked Rung-2 CATE](https://arxiv.org/abs/2612.44547)

**Authors:** Junichiro Niimi

**Published:** 2026-12-28 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44547) | [PDF](https://arxiv.org/pdf/2612.44547)

<details>
<summary>Abstract</summary>

World models aim to simulate "what if" futures under interventions, yet standard benchmarks grade only factual trajectories -- missing models that forecast realized paths accurately while misjudging unforeseen exogenous interventions. We introduce a checkpoint-forked Rung-2 CATE audit for model-in-the-loop agents: freezing a pretrained agent's environment state, internal state, observation context, and RNG at step $t$, we fork paired futures under exogenous $W_t \in \{0,1\}$ across disjoint seeds -- paired with calibrated reference forks and forced-action probes -- to grade the agent's own zer...

</details>

<details>
<summary>Share</summary>

```
When Do World Models Get "What If" Right? Auditing Self-Imagined Interventions via Checkpoint-Forked Rung-2 CATE

World models aim to simulate "what if" futures under interventions, yet standard benchmarks grade only factual trajectories -- missing models that forecast realized paths accurately while misjudging unforeseen exogeno...

arXiv: https://arxiv.org/abs/2612.44547

#worldmodels #robotics
```

</details>

---

### [Harnessing General Foundation Models as World Models](https://arxiv.org/abs/2612.44233)

**Authors:** Zongtan Li, Peng Shu, Hanqi Jiang, Tianming Liu

**Published:** 2026-12-28 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44233) | [PDF](https://arxiv.org/pdf/2612.44233)

<details>
<summary>Abstract</summary>

A foundation model can forecast the effects of an action, but repeated calls make it costly to compare many actions. We present a harness for physical prediction from structured observations. It uses past errors and task rules to choose a local program, a frozen foundation model or a blend. It can also expand its program library by testing new proposals on past interactions. Across five models on 36 simulated systems, the harness skipped 37 of 108 calls per model and used 23% to 34% fewer inference tokens than direct prediction. Mean scores rose for all five models. After revising the tools, w...

</details>

<details>
<summary>Share</summary>

```
Harnessing General Foundation Models as World Models

A foundation model can forecast the effects of an action, but repeated calls make it costly to compare many actions.

arXiv: https://arxiv.org/abs/2612.44233

#worldmodels #robotics
```

</details>

---

### [Knowing Without Expecting: V-JEPA 2 Encodes What Agents Believe but Does Not Predict With It](https://arxiv.org/abs/2612.44217)

**Authors:** Yigui Feng, Junhan Sun, Mingzhe Liu, Yaojie Shen, Zhengxian Chen

**Published:** 2026-12-28 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44217) | [PDF](https://arxiv.org/pdf/2612.44217)

<details>
<summary>Abstract</summary>

Video world models that predict in a learned latent space are surprised by physically impossible events, much as infants are. Because natural video is full of agents and frozen encoders yield strong semantic probes, intuitive psychology might be expected to emerge too. Instead, we find knowing without expecting. On mirror-symmetric violation-of-expectation stimuli modeled on infant tasks, V-JEPA 2's surprise (ViT-L, -H and -g, in 2D and 3D) ignores goals and beliefs, favoring familiar locations over goals (side-controlled AUC 0.09-0.37) and showing no false-belief effect (0.35-0.46); the same...

</details>

<details>
<summary>Share</summary>

```
Knowing Without Expecting: V-JEPA 2 Encodes What Agents Believe but Does Not Predict With It

Video world models that predict in a learned latent space are surprised by physically impossible events, much as infants are.

arXiv: https://arxiv.org/abs/2612.44217

#worldmodels #robotics
```

</details>

---

### [Sci-Universe: Scaling Verifiable Scientific Environments via Trajectory Rewinding](https://arxiv.org/abs/2612.43389)

**Authors:** Yuxuan Cai, Jie Zhou, Yutao Yang, Zhilong Ge, Xinzhi Wang et al. (31 authors)

**Published:** 2026-12-27 | **Categories:** cs.CY, cs.AI, cs.SE | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.43389) | [PDF](https://arxiv.org/pdf/2612.43389)

<details>
<summary>Abstract</summary>

Autonomous scientific agents need executable, deterministically verifiable environments pairing a researcher's specification, a pre-task workspace, and offline checks. Unlike software engineering, where public pull requests provide issues, repositories, and tests, computational science relies on specialized empirical data and brittle toolchains that resist a priori synthesis and rarely include tests. Scalable pipelines fail under this gap: forward synthesis constructs fully synthetic sandboxes, whereas lossy trace reuse substitutes language world models or compromises offline isolation, verbat...

</details>

<details>
<summary>Share</summary>

```
Sci-Universe: Scaling Verifiable Scientific Environments via Trajectory Rewinding

Autonomous scientific agents need executable, deterministically verifiable environments pairing a researcher's specification, a pre-task workspace, and offline checks.

arXiv: https://arxiv.org/abs/2612.43389

#worldmodels #robotics
```

</details>

---

### [Gamification Is All You Need](https://arxiv.org/abs/2612.45075)

**Authors:** Bill X. Huang, Hui Xie, Jinxin Yao, Xinzhou Wang, Jianquan Wei

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.45075) | [PDF](https://arxiv.org/pdf/2612.45075)

<details>
<summary>Abstract</summary>

We propose a cloud robotics architecture based on a persistent multiplayer world shared by human teachers and AI agents. HARIX Cloud Brain maintains the digital-twin world model. The super-agent plays the game as the robot apprentice and controls the robot's digital twin. The human teacher acts as mentor and can take over the same avatar to demonstrate or correct a motion. The cloud computing platform runs the world and configures groups of large models to work together. The Robot Connect Unit (RCU) maintains an onboard digital twin, checks requests and maps approved motions to reference traje...

</details>

<details>
<summary>Share</summary>

```
Gamification Is All You Need

We propose a cloud robotics architecture based on a persistent multiplayer world shared by human teachers and AI agents.

arXiv: https://arxiv.org/abs/2612.45075

#worldmodels #robotics
```

</details>

---

### [The Shipwrecked Sailor's Challenge: 15 Questions that Spatial Mapping Theories Should Support](https://arxiv.org/abs/2612.44923)

**Authors:** Paria Mehrani, Markus D. Solbach, John K. Tsotsos

**Published:** 2026-12-28 | **Categories:** cs.RO, cs.CV, q-bio.NC | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44923) | [PDF](https://arxiv.org/pdf/2612.44923)

<details>
<summary>Abstract</summary>

There is great interest recently in world models, specifically, the ways in which intelligent systems represent the external world and use that representation to reason, plan, act and affect real environments. Tolman's seminal cognitive map had the same intent and spawned a wealth of ideas. We examine here a spatial model-focussed literature on this topic, human, rodent, and machine, from a different vantage point than seen previously. We imagine a realistic scenario where no model or map of the spatial environment is available and consider the questions one might ask of a spatial map if one i...

</details>

<details>
<summary>Share</summary>

```
The Shipwrecked Sailor's Challenge: 15 Questions that Spatial Mapping Theories Should Support

There is great interest recently in world models, specifically, the ways in which intelligent systems represent the external world and use that representation to reason, plan, act and affect real environments.

arXiv: https://arxiv.org/abs/2612.44923

#worldmodels #robotics
```

</details>

---

### [MXI-Heft: Outcome-Driven Dexterous Control from Incomplete Intents](https://arxiv.org/abs/2612.44851)

**Authors:** Yang Li, Wenyuan Sheng, Hao Zhou, Zhehan Li, Feng Yan et al. (7 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.44851) | [PDF](https://arxiv.org/pdf/2612.44851)

<details>
<summary>Abstract</summary>

A dexterous intent never specifies how the fingers should contact the object, often omits the finger motion, and is accompanied by an object state that is refreshed intermittently and with error. We argue that a dexterous controller should be trained and judged by what happens to the object, so that it completes what the intent leaves out. We present Heft, a single tactile policy that encodes a hand-object intent as a discrete action code and closes the feedback loop at every control step using proprioception and touch. Heft is trained through a learned world model that predicts per-link conta...

</details>

<details>
<summary>Share</summary>

```
MXI-Heft: Outcome-Driven Dexterous Control from Incomplete Intents

A dexterous intent never specifies how the fingers should contact the object, often omits the finger motion, and is accompanied by an object state that is refreshed intermittently and with error.

arXiv: https://arxiv.org/abs/2612.44851

#worldmodels #robotics
```

</details>

---

### [Ananke-WorldModel via Contractive 4D Lorentz Dynamics](https://arxiv.org/abs/2612.43483)

**Authors:** Zhongping Ji

**Published:** 2026-12-27 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.43483) | [PDF](https://arxiv.org/pdf/2612.43483)

<details>
<summary>Abstract</summary>

Visual planners use learned dynamics to predict the outcomes of candidate action sequences in embedding space. Over long rollouts, these predictions can be highly anisotropic. In our experiments, the covariance condition numbers of baseline models range from $10^5$ to nearly $10^7$ at step 50. We introduce \textbf{Ananke-WorldModel} (\textbf{Ananke-WM}), a joint-embedding predictive world model that represents visual features as points on a product of unit hyperboloids $(\HH^3)^K$, each with a separate log radius. Given recent observations and actions, a causal Transformer predicts a rotation...

</details>

<details>
<summary>Share</summary>

```
Ananke-WorldModel via Contractive 4D Lorentz Dynamics

Visual planners use learned dynamics to predict the outcomes of candidate action sequences in embedding space.

arXiv: https://arxiv.org/abs/2612.43483

#worldmodels #robotics
```

</details>

---

### [CounterPhys: Benchmarking Physical Intuition in Multi-Mechanism Counterfactual Video Reasoning](https://arxiv.org/abs/2612.43170)

**Authors:** Lijing Luo, Ruizhe Zhou, Kun Xiang, Quanlin Chen, Zijun Wang et al. (13 authors)

**Published:** 2026-12-24 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.43170) | [PDF](https://arxiv.org/pdf/2612.43170)

<details>
<summary>Abstract</summary>

Evaluating intuitive physics in multimodal foundation models is essential for assessing their readiness for embodied intelligence and world modeling. However, existing benchmarks often rely on simplified scenes, narrow physical rules, and coarse video-level judgments. We introduce CounterPhys, a counterfactual video benchmark comprising 1,000 instances (5,000 videos) across ten physical scenario categories in diverse everyday environments. CounterPhys evaluates two complementary dimensions of physical understanding: Intuitive Physical Causality, assessing whether models identify physically jus...

</details>

<details>
<summary>Share</summary>

```
CounterPhys: Benchmarking Physical Intuition in Multi-Mechanism Counterfactual Video Reasoning

Evaluating intuitive physics in multimodal foundation models is essential for assessing their readiness for embodied intelligence and world modeling.

arXiv: https://arxiv.org/abs/2612.43170

#worldmodels #robotics
```

</details>

---
