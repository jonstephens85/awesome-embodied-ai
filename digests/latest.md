# What's New

Papers discovered in the run at **2027-01-01 02:18 UTC**.

**New this run:** 9

[Dashboard](../docs/index.html) · [Back to Home](../README.md)

---

## Egocentric Data (2)

### [OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control](https://arxiv.org/abs/2612.49308)

**Authors:** Zuojin Tang, Yunchuan Peng, Jingzhou You, Zeyu Guo, Yechi Liu et al. (27 authors)

**Published:** 2026-12-30 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; code repo; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Vision-Language-Action Models, World Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.49308) | [PDF](https://arxiv.org/pdf/2612.49308) | [Code](https://github.com/primotion-ai/OpenLAM)

<details>
<summary>Abstract</summary>

Latent action models (LAMs) infer actions from visual changes between video frames, enabling robot learning from unlabeled video. We introduce OpenLAM, a family of foundation models that learn a shared latent action space across embodiments. We pretrain OpenLAM on approximately 21,968 hours of egocentric human video, robot demonstrations, and simulated interactions without action labels. Given two frames, an encoder infers a continuous latent action that a decoder uses to reconstruct the second frame from the first. To study scaling, we train four models ranging from 1B to 14B parameters on th...

</details>

<details>
<summary>Share</summary>

```
OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control

Latent action models (LAMs) infer actions from visual changes between video frames, enabling robot learning from unlabeled video.

arXiv: https://arxiv.org/abs/2612.49308
Code: https://github.com/primotion-ai/OpenLAM

#egocentric #robotlearning
```

</details>

---

### [SHaRe: Stereo 3D Hand Reconstruction from Egocentric Videos in the Wild](https://arxiv.org/abs/2612.49221)

**Authors:** Xinhai Chang, Ziyi Zhao, Yang Bai, Tianle Chen, Tianyi Yang et al. (9 authors)

**Published:** 2026-12-30 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.49221) | [PDF](https://arxiv.org/pdf/2612.49221)

<details>
<summary>Abstract</summary>

Learning robot manipulation from egocentric human videos requires accurate metric 3D hand motion. Monocular methods remain limited by depth--scale ambiguity across unseen cameras and gloved hands, whereas tightly coupled stereo trackers bind to specific disparity backbones and offer no monocular fallback. In this work, we present SHaRe, a unified framework for online metric 3D hand reconstruction from stereo and monocular egocentric video. Rather than fusing matcher-specific stereo features, SHaRe interfaces through explicit metric depth maps combined with full-frame visual context and uncerta...

</details>

<details>
<summary>Share</summary>

```
SHaRe: Stereo 3D Hand Reconstruction from Egocentric Videos in the Wild

Learning robot manipulation from egocentric human videos requires accurate metric 3D hand motion.

arXiv: https://arxiv.org/abs/2612.49221

#egocentric #robotlearning
```

</details>

---

## Vision-Language-Action Models (4)

### [PiVLA: Physical-Interaction-aware Vision-Language-Action Policy for Force-Sensitive Manipulation](https://arxiv.org/abs/2612.49205)

**Authors:** Hongyu Lan, Chengxiao Dong, Alessio Caporali, Lei Zhang, Xingbang Tang et al. (14 authors)

**Published:** 2026-12-30 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.49205) | [PDF](https://arxiv.org/pdf/2612.49205) | [Project Page](https://pivla-robot.github.io/)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models produce semantically and geometrically correct motions, yet the same motion can crush or drop an object depending on grasp force. Recent force-aware VLAs treat force as an input or control target but do not represent what interaction a given context calls for. We present PiVLA, a VLA that learns an intermediate physical interaction representation: a dedicated token fusing vision, language, and contact, supervised by per-group distributions of safe demonstrated interaction and recurring interaction prototypes, and used to directly guide a flow-matching action...

</details>

<details>
<summary>Share</summary>

```
PiVLA: Physical-Interaction-aware Vision-Language-Action Policy for Force-Sensitive Manipulation

Vision-Language-Action (VLA) models produce semantically and geometrically correct motions, yet the same motion can crush or drop an object depending on grasp force.

arXiv: https://arxiv.org/abs/2612.49205
Project page: https://pivla-robot.github.io/

#VLA #robotics
```

</details>

---

### [A Budget-Adaptive Deployment Framework for On-Device Vision-Language-Action Models with Mixed Precision](https://arxiv.org/abs/2612.49644)

**Authors:** Seongjin Yun, Seungtae Hong, Jeong-Si Kim

**Published:** 2026-12-31 | **Categories:** cs.RO, cs.PF | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.49644) | [PDF](https://arxiv.org/pdf/2612.49644)

<details>
<summary>Abstract</summary>

As a software-defined mobile robot changes its mission, the memory budget for its vision-language-action policy changes. The policy should lose little success rate at any budget while its inference time should not change. However, the precision of the action module often follows a fixed rule although the suitable rule depends on the budget and the location of the sensitive layers in each policy. To address this problem, we propose a framework that co-designs bit allocation and on-device runtime for both requirements. The allocation needs no such rule and reserves memory for the layers with the...

</details>

<details>
<summary>Share</summary>

```
A Budget-Adaptive Deployment Framework for On-Device Vision-Language-Action Models with Mixed Precision

As a software-defined mobile robot changes its mission, the memory budget for its vision-language-action policy changes.

arXiv: https://arxiv.org/abs/2612.49644

#VLA #robotics
```

</details>

---

### [Generalization Across Reference Sequences in Transformer-Based Quadrotor Motor Control](https://arxiv.org/abs/2612.49425)

**Authors:** Zakaria Lemhaouri

**Published:** 2026-12-30 | **Categories:** cs.RO, cs.LG, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.49425) | [PDF](https://arxiv.org/pdf/2612.49425)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models are gaining increasing attention in aerial robotics. In existing approaches, these models can interpret visual observations and natural language instructions to generate reference waypoints, while a separate autopilot handles stabilization and trajectory tracking. In this letter, we investigate the capability of a lightweight Transformer, a fundamental building block of VLA models, to perform low-level quadrotor control as a first step toward a unified navigation and flight control architecture. Through imitation learning, the Transformer learns from a Koopm...

</details>

<details>
<summary>Share</summary>

```
Generalization Across Reference Sequences in Transformer-Based Quadrotor Motor Control

Vision-language-action (VLA) models are gaining increasing attention in aerial robotics.

arXiv: https://arxiv.org/abs/2612.49425

#VLA #robotics
```

</details>

---

### [RoGE: Benchmarking Robot Adaptation in a Changing World](https://arxiv.org/abs/2612.49708)

**Authors:** Xuanya Zhu, Feifan Song, Wenqing Wang, Haosen Yang, Da Li et al. (6 authors)

**Published:** 2026-12-31 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.49708) | [PDF](https://arxiv.org/pdf/2612.49708)

<details>
<summary>Abstract</summary>

A longstanding goal of robotics is to develop intelligent systems that operate autonomously in a complex and ever-changing world. As a task unfolds, users may revise their instructions, rendering previously completed work unnecessary, while changes in the physical environment may help or hinder progress. We argue that a hallmark of robotic intelligence is the ability to interpret these changes and determine which actions to preserve, revise, or abandon. Benchmarks increasingly evaluate robots under changing conditions, yet few systematically examine how goals and environmental changes interact...

</details>

<details>
<summary>Share</summary>

```
RoGE: Benchmarking Robot Adaptation in a Changing World

A longstanding goal of robotics is to develop intelligent systems that operate autonomously in a complex and ever-changing world.

arXiv: https://arxiv.org/abs/2612.49708

#VLA #robotics
```

</details>

---

## World Models (3)

### [Frozen Reflexes and Episodic Subgoals: Zero-Shot Hierarchical Control with a Compact JEPA](https://arxiv.org/abs/2612.49238)

**Authors:** Olivier Sagit

**Published:** 2026-12-30 | **Categories:** cs.LG, cs.NE, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.49238) | [PDF](https://arxiv.org/pdf/2612.49238) | [Code](https://github.com/osagit/OS-JEPA)

<details>
<summary>Abstract</summary>

Can compact latent prediction, learned motor reflexes and episodic planning be decoupled without sacrificing zero-shot transfer? We study this question with OS-JEPA, a modular agent trained in MiniGrid exclusively in empty rooms, with no demonstrations, no hand-coded navigation rules and no test-time weight updates, and find that its reference controller never needs the predictor at control time. A reward-free world model pairs a patch encoder with a gated local predictor (60,680 weights on RGB images). A simplified anticipatory classifier system (ACS2-ego) learns 27 to 35 readable egocentric...

</details>

<details>
<summary>Share</summary>

```
Frozen Reflexes and Episodic Subgoals: Zero-Shot Hierarchical Control with a Compact JEPA

Can compact latent prediction, learned motor reflexes and episodic planning be decoupled without sacrificing zero-shot transfer?

arXiv: https://arxiv.org/abs/2612.49238
Code: https://github.com/osagit/OS-JEPA

#worldmodels #robotics
```

</details>

---

### [FR-Score: The Context-Dependent Decision Value of Prediction-Error Interactions in Visual World-Model Planning](https://arxiv.org/abs/2612.49636)

**Authors:** Yiqian Liang

**Published:** 2026-12-31 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.49636) | [PDF](https://arxiv.org/pdf/2612.49636)

<details>
<summary>Abstract</summary>

Evaluation of visual world-model planners increasingly considers physical action selection alongside prediction accuracy, but predictions affect multiple score terms, obscuring what drives selection. We propose FR-Score, a fixed-recipient score-intervention framework isolating the scalar interaction between menu-shared and candidate-relative prediction errors with candidate actions and the remaining score fixed. Its Decompose-Intervene-Diagnose design separates these errors, applies deletion, reassignment, background substitution, transport, and residual-direction interventions, and measures r...

</details>

<details>
<summary>Share</summary>

```
FR-Score: The Context-Dependent Decision Value of Prediction-Error Interactions in Visual World-Model Planning

Evaluation of visual world-model planners increasingly considers physical action selection alongside prediction accuracy, but predictions affect multiple score terms, obscuring what drives selection.

arXiv: https://arxiv.org/abs/2612.49636

#worldmodels #robotics
```

</details>

---

### [ASTER: Interaction Pretraining for Video World Simulator](https://arxiv.org/abs/2612.49319)

**Authors:** Haoyang Li, Yu-Wei Chao, Zhaoshuo Li, Jinwei Gu, Tsung-Yi Lin et al. (8 authors)

**Published:** 2026-12-30 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world simulator" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.49319) | [PDF](https://arxiv.org/pdf/2612.49319)

<details>
<summary>Abstract</summary>

A video world simulator should capture what an action alters across a scene, not merely how the acting body moves. While robot teleoperation, human video, and physics engines offer abundant physical interactions, their disparate action formats have hindered unified training. We present ASTER, an 8B video world simulator that trains jointly on 13 robot, human, and simulated datasets via a single morphology-agnostic action: the point-level 3D motion of the driving entity, the mover, paired with camera geometry. The action prescribes the mover; the model predicts its downstream physical effects....

</details>

<details>
<summary>Share</summary>

```
ASTER: Interaction Pretraining for Video World Simulator

A video world simulator should capture what an action alters across a scene, not merely how the acting body moves.

arXiv: https://arxiv.org/abs/2612.49319

#worldmodels #robotics
```

</details>

---
