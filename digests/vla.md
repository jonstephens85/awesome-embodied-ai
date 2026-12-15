# Vision-Language-Action Models

Papers on VLAs and vision-language-action architectures for robotics.

**Last updated:** 2026-12-15 15:50 UTC

**Papers shown:** 112 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [DriveDistill: A Unified Distillation Framework for Real-Time Autonomous Driving with Vision-Language-Action Models](https://arxiv.org/abs/2612.21380)

**Authors:** Xiangyu Huang, Zhenlin Hua, Qiaoan Shen, Han Zhou, Shounak Sural et al. (6 authors)

**Published:** 2026-12-14 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★★★★

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; code repo; posted in last 2 days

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

### [Can an Optimizer Agent Replace a Learning-Rate Sweep? A Diagnostic Study of Agent-in-the-Loop Optimization for VLA Post-Training](https://arxiv.org/abs/2612.22083)

**Authors:** Zirui Li, Ziwei Liu, Chen Lv

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo; posted in last 2 days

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

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo; posted in last 2 days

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

### [MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos](https://arxiv.org/abs/2612.16918)

**Authors:** Weiyu Zhao, Haozhe Xie, Shuo Yang, Sizhe Zhao, Huan Wang et al. (10 authors)

**Published:** 2026-12-10 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.16918) | [PDF](https://arxiv.org/pdf/2612.16918) | [Project Page](https://weiyu0726.github.io/midivla/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models are promising for general-purpose robotic manipulation, but their reliance on large-scale teleoperated trajectories limits scalability. We propose \textbf{MiDiVLA}, a framework for learning latent actions from unlabeled Internet videos through multi-scale decoupled dynamics modeling. The framework is motivated by two empirical observations: (1) action information is distributed across multiple quantization scales rather than confined to any individual scale, and (2) scale-specific constraints can reshape this distribution, and the coarsest scale is the only...

</details>

<details>
<summary>Share</summary>

```
MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos

Vision-language-action (VLA) models are promising for general-purpose robotic manipulation, but their reliance on large-scale teleoperated trajectories limits scalability.

arXiv: https://arxiv.org/abs/2612.16918
Project page: https://weiyu0726.github.io/midivla/

#VLA #robotics
```

</details>

---

### [FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models](https://arxiv.org/abs/2612.14847)

**Authors:** Andrey Moskalenko, Nazarii Karpov, Roman Tarasov, Nikita Kachaev, Albina Burlova et al. (11 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14847) | [PDF](https://arxiv.org/pdf/2612.14847) | [Code](https://github.com/emb-ai/FairACT)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models are commonly built on pretrained vision-language models (VLMs). However, the impact of robotics-specific adaptation on demographic fairness remains poorly understood. As robots move toward general-purpose operation in the real world, their alignment must be assessed not only through what they say, but also through what they do. Evaluating a VLM backbone through textual responses alone is insufficient to characterize the behavior of a VLA model, whose robotics-specific adaptation modules and action-generation components determine its interactions with the phy...

</details>

<details>
<summary>Share</summary>

```
FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models

Vision-Language-Action (VLA) models are commonly built on pretrained vision-language models (VLMs).

arXiv: https://arxiv.org/abs/2612.14847
Code: https://github.com/emb-ai/FairACT

#VLA #robotics
```

</details>

---

### [GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models](https://arxiv.org/abs/2612.14078)

**Authors:** Kumar Manas, Sanjay Haresh, Pankhuri Vanjani, Zhuoyue Li, Rudolf Lioutikov et al. (6 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14078) | [PDF](https://arxiv.org/pdf/2612.14078) | [Project Page](https://kumarmanas.github.io/GPS-VLA/)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have recently made significant progress in manipulation tasks; however, they still struggle with multi-stage, long-horizon, and non-Markovian tasks. These tasks require memory beyond current observations, often requiring the retention of both fine-grained visual information from past observations and task-specific knowledge accumulated across events. Existing approaches use keyframes, context-window scaling, textual memory, or explicit records, and some combine multiple representations. However, combining these representations does not guarantee that both ef...

</details>

<details>
<summary>Share</summary>

```
GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models

Vision-Language-Action (VLA) models have recently made significant progress in manipulation tasks; however, they still struggle with multi-stage, long-horizon, and non-Markovian tasks.

arXiv: https://arxiv.org/abs/2612.14078
Project page: https://kumarmanas.github.io/GPS-VLA/

#VLA #robotics
```

</details>

---

### [Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](https://arxiv.org/abs/2612.13645)

**Authors:** Sweta Jena, Shruthi Muthukumar, Adithya Casichetty Addepalli, Likhit Bhogadi, Ronit Jalihal et al. (7 authors)

**Published:** 2026-12-08 | **Categories:** cs.AI, cs.LG, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13645) | [PDF](https://arxiv.org/pdf/2612.13645) | [Code](https://github.com/sweta-98/RSAI_VLA_interp)

<details>
<summary>Abstract</summary>

Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures. Furthermore, the scarcity of robotics data constrains conventional interpretability methods. We address both challenges via inference-time steering. We apply a Sparse Autoencoder (SAE) based steering method that operates directly on weight vectors rather than activations, disentangling polysemantic features to precisely amplify target concepts without additional training data. Usin...

</details>

<details>
<summary>Share</summary>

```
Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models

Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures.

arXiv: https://arxiv.org/abs/2612.13645
Code: https://github.com/sweta-98/RSAI_VLA_interp

#VLA #robotics
```

</details>

---

### [KA-VLA: A Kinematics-Aware Vision-Language-Action Model for Cross-Embodiment Transfer](https://arxiv.org/abs/2612.22208)

**Authors:** Bing Huang, Xin Deng, Liulong Ma, Yunfan Fu, Bo Li et al. (7 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

### [Visual State-Attention Stagnation for Detecting and Escaping VLA Failures](https://arxiv.org/abs/2612.16143)

**Authors:** Hyeonbeom Choi, Daechul Ahn, Taewook Kang, Jonghyun Choi

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.16143) | [PDF](https://arxiv.org/pdf/2612.16143) | [Project Page](https://hyeonbeomchoi.github.io/projects/vsas/)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models may enable general-purpose robotic manipulation, yet current state of the arts are often trapped in loops of ineffective actions, repeating similar actions from nearly unchanged observations until the execution budget runs out, leading to task failure. Existing approaches to detect or recover from failures typically rely on auxiliary models, labeled failure data, or repeated policy forward passes, limiting their practicality at deployment. In such loops, we instead look inside the policy and observe that its visual state and action-related visual attention j...

</details>

<details>
<summary>Share</summary>

```
Visual State-Attention Stagnation for Detecting and Escaping VLA Failures

Vision-Language-Action (VLA) models may enable general-purpose robotic manipulation, yet current state of the arts are often trapped in loops of ineffective actions, repeating similar actions from nearly unchanged obs...

arXiv: https://arxiv.org/abs/2612.16143
Project page: https://hyeonbeomchoi.github.io/projects/vsas/

#VLA #robotics
```

</details>

---

### [Bind-and-Reconstruct Post-Training for VLA In-Context Learning](https://arxiv.org/abs/2612.14355)

**Authors:** Taewook Kang, Minjae Lee, Minjae Lee, Jonghyun Choi

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14355) | [PDF](https://arxiv.org/pdf/2612.14355) | [Project Page](https://twkang43.github.io/projects/bridge)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) policies are fine-tuned to perform new tasks. However, fine-tuning for each newly encountered task incurs cumulative computational costs and task execution delays. Recent approaches thus enable In-Context Learning (ICL) in VLA policies through post-training, since pretrained VLA policies do not readily support ICL. Yet these approaches do not fully utilize demonstration information given as context, limiting task adaptation. To address this, we propose BRIDGE (Binding and Reconstruction for In-context Demonstration-Guided Execution), a post-training recipe that enh...

</details>

<details>
<summary>Share</summary>

```
Bind-and-Reconstruct Post-Training for VLA In-Context Learning

Vision-Language-Action (VLA) policies are fine-tuned to perform new tasks.

arXiv: https://arxiv.org/abs/2612.14355
Project page: https://twkang43.github.io/projects/bridge

#VLA #robotics
```

</details>

---

### [Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back](https://arxiv.org/abs/2612.14234)

**Authors:** Yu-Fan Lin, Chih-Chung Hsu, Xin Li, Ming-Ching Chang

**Published:** 2026-12-09 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14234) | [PDF](https://arxiv.org/pdf/2612.14234) | [Project Page](https://vanlinlin.github.io/instruction-writeback/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies follow instructions reliably on training scenes. However, given a new instruction in a familiar scene, a frozen policy often starts toward the named object and drifts back to the side its training prior prefers in closed loop. On two mugs differing only in color, $π_{0.5}$ aims its first action at the named mug on every start, yet picks it in only half of episodes, failing on the same side as visual feedback overwhelms the language cue. Probing nine VLA families, we find two regimes: instruction-infused (Type A) models carry language features into the imag...

</details>

<details>
<summary>Share</summary>

```
Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back

Vision-language-action (VLA) policies follow instructions reliably on training scenes.

arXiv: https://arxiv.org/abs/2612.14234
Project page: https://vanlinlin.github.io/instruction-writeback/

#VLA #robotics
```

</details>

---

### [Asking Only When Necessary: Selective Human Intervention for Lab-Protocol-Aware VLA Adaptation](https://arxiv.org/abs/2612.14004)

**Authors:** Yu Zhou, Guoyue Xu, Zhiyuan Li, Ruochu Yang, Mengzhao Jia et al. (8 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14004) | [PDF](https://arxiv.org/pdf/2612.14004) | [Project Page](https://sites.google.com/view/protoask)

<details>
<summary>Abstract</summary>

Self-driving laboratories (SDLs) aim to reduce human effort through robotic automation, yet laboratory operation often involves site-specific safety protocols that require contextual human judgment unknown to a pretrained vision-language-action (VLA) policy. Continuous human supervision provides safeguards, but limits the autonomy and scalability that SDLs seek to achieve. We introduce ProtoAsk, a protocol-aware human-intervention framework that learns when a pretrained VLA-generated action chunk should request human review, therefore reducing the human effort in providing corrective demonstra...

</details>

<details>
<summary>Share</summary>

```
Asking Only When Necessary: Selective Human Intervention for Lab-Protocol-Aware VLA Adaptation

Self-driving laboratories (SDLs) aim to reduce human effort through robotic automation, yet laboratory operation often involves site-specific safety protocols that require contextual human judgment unknown to a pretra...

arXiv: https://arxiv.org/abs/2612.14004
Project page: https://sites.google.com/view/protoask

#VLA #robotics
```

</details>

---

### [CP-VLA: Coding Prior-Guided Visual Token Pruning for Efficient Vision-Language-Action Models](https://arxiv.org/abs/2612.22363)

**Authors:** Lei Xiong, Zihao Ren, Jinyu Qiu, Shi Lei, Feiyu Chen et al. (7 authors)

**Published:** 2026-12-14 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; posted in last 2 days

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

### [AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](https://arxiv.org/abs/2612.22959)

**Authors:** Wenrui Bao, Anh Dao, Chetan Choudhary, Huanrui Yang, Di Wu et al. (6 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.AI, cs.CL | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

### [CAPE-VLA: Correntropy-Based Progressive Robust Learning for Continuous-Action VLA Models](https://arxiv.org/abs/2612.21666)

**Authors:** Dakai Wang, Shuanghao Bai, Lei Xing, Haoran Zhang, Wanqi Zhou et al. (7 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-13 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-13 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-13 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; project page; posted in last 2 days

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

**Published:** 2026-12-13 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; code repo; posted in last 2 days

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

### [Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data](https://arxiv.org/abs/2612.19892)

**Authors:** Renming Huang, Junxi Lai, Panpan Cai, Cewu Lu

**Published:** 2026-12-12 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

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

**Authors:** Thinker Team, Peng Gao, Jichao Jiao, Wenhao Li, Chen Liao et al. (12 authors)

**Published:** 2026-12-11 (updated 2026-12-14) | **Categories:** cs.AI, cs.RO | **Relevance:** ★★★☆☆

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

### [NetVLA: Networked Vision-Language-Action Models for Coordinated Multi-Robot Manipulation](https://arxiv.org/abs/2612.17748)

**Authors:** Jiahe Cao, Qiang Liu

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.17748) | [PDF](https://arxiv.org/pdf/2612.17748)

<details>
<summary>Abstract</summary>

Coordinated manipulation among independently controlled robots requires shared task understanding and compatible action execution, under partial observations and evolving workspace dynamics. However, independently executed VLA policies lack a shared reasoning basis for consistent team coordination, whereas centralized joint-action policies make local action updates dependent on varying robot-server communication delays. In this paper, we propose NetVLA, a new networked VLA model for temporally and spatially coordinated multi-robot manipulation. The fundamental idea is to centralize team reason...

</details>

<details>
<summary>Share</summary>

```
NetVLA: Networked Vision-Language-Action Models for Coordinated Multi-Robot Manipulation

Coordinated manipulation among independently controlled robots requires shared task understanding and compatible action execution, under partial observations and evolving workspace dynamics.

arXiv: https://arxiv.org/abs/2612.17748

#VLA #robotics
```

</details>

---

### [Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation](https://arxiv.org/abs/2612.17206)

**Authors:** Le Liu, Yuhang Yang, Xuan Gao, Zefan Tian, Yiheng Zhang et al. (9 authors)

**Published:** 2026-12-10 (updated 2026-12-11) | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.17206) | [PDF](https://arxiv.org/pdf/2612.17206)

<details>
<summary>Abstract</summary>

Language-guided UAV navigation requires connecting instructions to three-dimensional motion and its visual consequences. Vision-language-action models (VLAs) and world action models (WAMs) often leave spatial structure implicit, while geometric foundation models (GFMs) encode spatial knowledge but lack vision-instruction priors for task-conditioned control. We present WarpGeo-VLA, which combines VLA instruction understanding with geometric prediction and action refinement. To support future prediction under large UAV viewpoint changes, we use current depth and a VLA motion proposal to warp the...

</details>

<details>
<summary>Share</summary>

```
Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation

Language-guided UAV navigation requires connecting instructions to three-dimensional motion and its visual consequences.

arXiv: https://arxiv.org/abs/2612.17206

#VLA #robotics
```

</details>

---

### [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models](https://arxiv.org/abs/2612.17024)

**Authors:** Diyuan Hou, Yifan Tang, Zhicheng Li, MingMing Yu, Yuxin Lin et al. (9 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.17024) | [PDF](https://arxiv.org/pdf/2612.17024)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have demonstrated strong capabilities in robotic manipulation, but ensuring safety while maintaining task performance remains challenging. Existing runtime safety filters typically enforce geometric constraints by minimizing deviations from nominal actions, yet lack explicit guidance for advancing the task when those actions are obstructed. To address this limitation, we propose DoS-VLA, a two-stage framework comprising task-guided safety teacher construction and event-aware policy distillation. In the first stage, the teacher incorporates stage-dependent ge...

</details>

<details>
<summary>Share</summary>

```
DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models

Vision-Language-Action (VLA) models have demonstrated strong capabilities in robotic manipulation, but ensuring safety while maintaining task performance remains challenging.

arXiv: https://arxiv.org/abs/2612.17024

#VLA #robotics
```

</details>

---

### [FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models](https://arxiv.org/abs/2612.16444)

**Authors:** Shenli Zheng, Yu Zhong, Jiacheng Yang, Rongyu Zhang, Zhou Fang et al. (11 authors)

**Published:** 2026-12-10 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.16444) | [PDF](https://arxiv.org/pdf/2612.16444)

<details>
<summary>Abstract</summary>

Robotic manipulation requires precise visual detail and broader scene context, yet their relevance shifts across camera views as a task unfolds. Vision-language-action (VLA) models typically pass dense visual tokens from every view to the policy backbone at each planning step, incurring computation for both task-relevant evidence and redundant regions. We present FocalRoute, a task-conditioned visual routing framework that balances explicit detail with compressed context. A Visual Token Selector branch jointly selects task-relevant visual tokens across views, while a Visual Token Aggregator br...

</details>

<details>
<summary>Share</summary>

```
FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models

Robotic manipulation requires precise visual detail and broader scene context, yet their relevance shifts across camera views as a task unfolds.

arXiv: https://arxiv.org/abs/2612.16444

#VLA #robotics
```

</details>

---

### [Rethinking Exploration in Online RL with Diffusion-Based Robot Policies](https://arxiv.org/abs/2612.17766)

**Authors:** Zeeshan Khan, Javier Alejandro Lopetegui Gonzalez, Paul Pacaud, Shizhe Chen, Cordelia Schmid

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.17766) | [PDF](https://arxiv.org/pdf/2612.17766) | [Project Page](https://zeeshank95.github.io/pacegrpo/)

<details>
<summary>Abstract</summary>

Reinforcement learning (RL) offers a promising approach to post-training diffusion-based generalist robot policies through interaction. However, exploration spans a high-dimensional space across denoising steps, action chunks, and task episodes, making useful behavioral variations difficult to discover. Guided by an inference-time study of pretrained policies, we propose PACE-GRPO (Persistent Action perturbations for Concentrated Exploration), a GRPO-based framework that structures exploration along three dimensions. Output-space perturbation injects noise into the final action output while ke...

</details>

<details>
<summary>Share</summary>

```
Rethinking Exploration in Online RL with Diffusion-Based Robot Policies

Reinforcement learning (RL) offers a promising approach to post-training diffusion-based generalist robot policies through interaction.

arXiv: https://arxiv.org/abs/2612.17766
Project page: https://zeeshank95.github.io/pacegrpo/

#VLA #robotics
```

</details>

---

### [Showing Its Hand: Gradient Inversion Attacks Against Vision-Language-Action Models](https://arxiv.org/abs/2612.15873)

**Authors:** Fei Wang

**Published:** 2026-12-09 (updated 2026-12-12) | **Categories:** cs.CR, cs.LG, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.15873) | [PDF](https://arxiv.org/pdf/2612.15873)

<details>
<summary>Abstract</summary>

Robots now learn their work from demonstrations recorded on factory floors, in hospitals and in homes, and federated fine-tuning promises that these recordings never leave the site: the vision-language-action (VLA) model travels, and only gradients come back. Whether those gradients keep the secret is an open question, because gradient inversion was developed on image classifiers, language models and small reinforcement-learning agents, and a VLA looks like a much harder target: it is large, pretrained and mostly frozen, and it buries its continuous actions under random noise that the client n...

</details>

<details>
<summary>Share</summary>

```
Showing Its Hand: Gradient Inversion Attacks Against Vision-Language-Action Models

Robots now learn their work from demonstrations recorded on factory floors, in hospitals and in homes, and federated fine-tuning promises that these recordings never leave the site: the vision-language-action (VLA) mo...

arXiv: https://arxiv.org/abs/2612.15873

#VLA #robotics
```

</details>

---

### [Efficient Real-World RL Post-Training in OOD Environments](https://arxiv.org/abs/2612.15351)

**Authors:** Fan Yang, Ziqian Wang, Jialan Wu, Dmitry Berenson

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.15351) | [PDF](https://arxiv.org/pdf/2612.15351) | [Project Page](https://um-arm-lab.github.io/DEPO/)

<details>
<summary>Abstract</summary>

Pretrained robot policies, such as Vision-Language-Action (VLA) models, can fail after supervised fine-tuning (SFT) when the task setup changes, especially on contact-rich tasks. Real-world reinforcement learning (RL) is widely used to adapt such policies, but when the SFT policy rarely succeeds in the target environment, existing real-world RL methods become inefficient and can fail to improve the policy. We study real-world RL in such out-of-distribution (OOD) target environments. Unlike most real-world RL methods, we collect no additional demonstrations in the OOD target environment, and in...

</details>

<details>
<summary>Share</summary>

```
Efficient Real-World RL Post-Training in OOD Environments

Pretrained robot policies, such as Vision-Language-Action (VLA) models, can fail after supervised fine-tuning (SFT) when the task setup changes, especially on contact-rich tasks.

arXiv: https://arxiv.org/abs/2612.15351
Project page: https://um-arm-lab.github.io/DEPO/

#VLA #robotics
```

</details>

---

### [GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models](https://arxiv.org/abs/2612.14599)

**Authors:** Jiahui Zhang, Dingran Dong, Yanfang Li, Jianhui Zhang, Liqi Yan et al. (8 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.14599) | [PDF](https://arxiv.org/pdf/2612.14599)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models provide an important foundation for generalist robot manipulation. Existing methods typically predict control commands conditioned on visual and language features. Although visual features retain information about changes in target position, the action expert must implicitly learn to translate this information into robot motion. Generated actions can therefore depend on demonstration layouts and struggle to adjust to target position changes during execution. We propose GeoAct, an Explicit Geometric Action Decoding framework that changes the action expert's o...

</details>

<details>
<summary>Share</summary>

```
GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models

Vision-language-action (VLA) models provide an important foundation for generalist robot manipulation.

arXiv: https://arxiv.org/abs/2612.14599

#VLA #robotics
```

</details>

---

### [RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models](https://arxiv.org/abs/2612.14342)

**Authors:** Seunghun Baek, Minjae Lee, Won Hwa Kim

**Published:** 2026-12-09 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.14342) | [PDF](https://arxiv.org/pdf/2612.14342)

<details>
<summary>Abstract</summary>

Pretrained vision-language-action models (VLAs) heavily rely on wrist views that may be unavailable at deployment. We introduce RayWrist, a learned adapter that completes missing wrist features while keeping the pretrained visual encoder and policy frozen. Robot-camera geometry selects a tool-centered crop to expose local interaction cues and organizes its features in a tool-frame grid. A learned readout aggregates spatial evidence along wrist-camera rays to complete the policy's native wrist tokens. Deployment uses retained RGB observations, robot state, and camera calibration, without depth...

</details>

<details>
<summary>Share</summary>

```
RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models

Pretrained vision-language-action models (VLAs) heavily rely on wrist views that may be unavailable at deployment.

arXiv: https://arxiv.org/abs/2612.14342

#VLA #robotics
```

</details>

---

### [Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model](https://arxiv.org/abs/2612.14139)

**Authors:** Xin Liu, Qichen Tan, Ziyi Liu, Pingfu Chao, Zhijun Li

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.14139) | [PDF](https://arxiv.org/pdf/2612.14139)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have shown strong performance in robotic manipulation, but their performance can degrade when camera viewpoints and object poses differ from those encountered during training. Existing VLAs enhance spatial perception through multi-view fusion or explicit geometric representations, yet often cannot effectively model the relative geometry between visual observations and the robot's end-effector or integrate this geometry into action generation. To address this limitation, we propose Gaia-VLA, a hierarchical VLA framework with Visual-Action Spatial Guidance. Ga...

</details>

<details>
<summary>Share</summary>

```
Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model

Vision-language-action (VLA) models have shown strong performance in robotic manipulation, but their performance can degrade when camera viewpoints and object poses differ from those encountered during training.

arXiv: https://arxiv.org/abs/2612.14139

#VLA #robotics
```

</details>

---

### [PRESAGE: Predictive RErouting for Safe Action GEneration](https://arxiv.org/abs/2612.14886)

**Authors:** Gabriel Peixoto de Carvalho, Fernanda Miyuki Yamada, Hiroki Takahashi, Tetsuya Sawanobori, Takato Horii

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.LG, eess.SY | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14886) | [PDF](https://arxiv.org/pdf/2612.14886) | [Project Page](https://gabrielpeixoto-cvai.github.io/en/projects/presage/)

<details>
<summary>Abstract</summary>

From diffusion planners to vision-language-action models, generative motion policies learn complex manipulation from demonstrations. However, they have no mechanism to avoid collisions with a previously unseen or moving obstacle. We present PRESAGE, a training-free safety layer that uses a single control barrier function specification to protect the whole arm of a robot under a frozen generative policy against collisions. The specification is enforced as soft guidance at generation time, as a model predictive control filter at execution time, or as both. The layer reroutes every arm link and t...

</details>

<details>
<summary>Share</summary>

```
PRESAGE: Predictive RErouting for Safe Action GEneration

From diffusion planners to vision-language-action models, generative motion policies learn complex manipulation from demonstrations.

arXiv: https://arxiv.org/abs/2612.14886
Project page: https://gabrielpeixoto-cvai.github.io/en/projects/presage/

#VLA #robotics
```

</details>

---

### [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](https://arxiv.org/abs/2612.13611)

**Authors:** Zijing Hu, Fengda Zhang, Kesen Zhao, Jiachun Pan, Mingze Zhou et al. (7 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Also relevant to:** World Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13611) | [PDF](https://arxiv.org/pdf/2612.13611) | [Project Page](https://hu-zijing.github.io/VAGA/)

<details>
<summary>Abstract</summary>

Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning and subtask-conditioned action generation. Existing approaches based on vision-language models (VLMs) can overlook key events in robot videos, limiting the accuracy of subtask annotations. To address this issue, we propose Visual Action-Gro...

</details>

<details>
<summary>Share</summary>

```
VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models

Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies.

arXiv: https://arxiv.org/abs/2612.13611
Project page: https://hu-zijing.github.io/VAGA/

#VLA #robotics
```

</details>

---

### [PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding](https://arxiv.org/abs/2612.13404)

**Authors:** Guoyang Xia, Kun Peng, Zeyu Liao, Chenbo Lü, Haofu Yu et al. (19 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13404) | [PDF](https://arxiv.org/pdf/2612.13404) | [Project Page](https://pbench-team.github.io/PrototypeBench/)

<details>
<summary>Abstract</summary>

Reliable real-world benchmarking of vision-language-action (VLA) policies requires not only standardized task scenes, but also reproducible physical transitions and validated process assessment. We present PrototypeBench (PBench), a manipulation benchmarking platform integrating modular 3D-printed task fixtures, an automated tray-based scene-switching mechanism verified at 100% reliability over 180 consecutive exchanges, and rule-grounded process assessment of execution videos. PBench-VLA spans nine tasks across four scene families, scoring weighted partial credit, procedural rule compliance,...

</details>

<details>
<summary>Share</summary>

```
PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding

Reliable real-world benchmarking of vision-language-action (VLA) policies requires not only standardized task scenes, but also reproducible physical transitions and validated process assessment.

arXiv: https://arxiv.org/abs/2612.13404
Project page: https://pbench-team.github.io/PrototypeBench/

#VLA #robotics
```

</details>

---

### [Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models](https://arxiv.org/abs/2612.12304)

**Authors:** Xinying Yi, Jingjing Jiang, Chao Ma

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12304) | [PDF](https://arxiv.org/pdf/2612.12304)

<details>
<summary>Abstract</summary>

Test-time compute scaling offers a promising path for improving foundation models beyond training-time data and parameters. For Vision-Language-Action (VLA) models, however, applying this paradigm through online reinforcement learning remains challenging due to two coupled limitations. Candidate chunks are often biased toward the pretrained policy's high-likelihood regions, while sparse outcome-level feedback lacks process grounding, making reward signals weakly discriminative and exploration insufficiently guided. To address these challenges, we propose EXPLORE, a simulator-based test-time re...

</details>

<details>
<summary>Share</summary>

```
Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models

Test-time compute scaling offers a promising path for improving foundation models beyond training-time data and parameters.

arXiv: https://arxiv.org/abs/2612.12304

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

### [GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models](https://arxiv.org/abs/2612.16438)

**Authors:** Haijier Chen, Shoujian Zhang, Xiaoquan Sun, Bo Chen, Ziyi Ding et al. (11 authors)

**Published:** 2026-12-10 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.16438) | [PDF](https://arxiv.org/pdf/2612.16438)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have achieved notable progress in general-purpose robotic manipulation. However, their visual representations often lack explicit modeling and supervision of 3D spatial structure and geometric relations, which results in degraded performance under environmental perturbations and insufficient precision for contact-rich, fine-grained tasks. While recent geometry-aware VLA methods incorporate geometric information into policy learning, they are often tightly coupled to backbone-specific architectures and cannot be easily adapted to different base VLAs. To addre...

</details>

<details>
<summary>Share</summary>

```
GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models

Vision-Language-Action (VLA) models have achieved notable progress in general-purpose robotic manipulation.

arXiv: https://arxiv.org/abs/2612.16438

#VLA #robotics
```

</details>

---

### [Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models](https://arxiv.org/abs/2612.15996)

**Authors:** Sohyun An, Jieyu Lin, Anxhelo Diko, Ziyun Li, Vikas Natesh et al. (12 authors)

**Published:** 2026-12-10 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.15996) | [PDF](https://arxiv.org/pdf/2612.15996)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models benefit from complementary camera views that mitigate occlusions and limited visibility in robotic manipulation. However, conventional multi-view processing increases visual encoding costs and introduces numerous visual tokens into the large Vision-Language Model (VLM), substantially increasing computation during training and inference. We propose \textbf{Edge-Expert VLA (EE-VLA)}, an efficient and scalable framework that preserves the host VLA's original vision--language pathway while assigning lightweight visual experts to additional cameras. Each expert e...

</details>

<details>
<summary>Share</summary>

```
Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models

Vision-Language-Action (VLA) models benefit from complementary camera views that mitigate occlusions and limited visibility in robotic manipulation.

arXiv: https://arxiv.org/abs/2612.15996

#VLA #robotics
```

</details>

---

### [Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation](https://arxiv.org/abs/2612.14495)

**Authors:** Jiacong Zhou, Jiaxu Miao, Yourun Lin, Tian Xu, Xiaoxing You et al. (6 authors)

**Published:** 2026-12-09 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.14495) | [PDF](https://arxiv.org/pdf/2612.14495)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have emerged as a powerful paradigm for closed-loop robot control, yet their limited memory remains a critical bottleneck for long-horizon embodied manipulation. Existing memory-augmented VLAs typically rely on short temporal windows, recurrent memory, or keyframe-based visual memories. These approaches either emphasize recent context, compress away long-range information, or commit to keyframes before later decisions reveal what is needed, making it difficult to jointly maintain temporal continuity and preserve task-relevant evidence over long horizons. To...

</details>

<details>
<summary>Share</summary>

```
Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation

Vision-Language-Action (VLA) models have emerged as a powerful paradigm for closed-loop robot control, yet their limited memory remains a critical bottleneck for long-horizon embodied manipulation.

arXiv: https://arxiv.org/abs/2612.14495

#VLA #robotics
```

</details>

---

### [PhaseTex: Phase-Guided Multi-View Texture Attacks on Vision-Language-Action Models](https://arxiv.org/abs/2612.12638)

**Authors:** Haichao Wang, Xin Li, Li Zhou, Dongxi Li, Mingqiang Wei et al. (6 authors)

**Published:** 2026-12-08 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12638) | [PDF](https://arxiv.org/pdf/2612.12638)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models enable versatile robotic manipulation, yet their reliance on visual observations exposes them to adversarial perturbations on the objects they manipulate. Existing object-texture attacks optimize action or feature deviations to effectively disrupt source models, but their effectiveness drops substantially in cross-model tests. We introduce PhaseTex, a phase-guided object-texture attack optimized on a white-box surrogate for black-box transfer across VLA models, grounding texture optimization in the behaviors required for task completion. PhaseTex couples pha...

</details>

<details>
<summary>Share</summary>

```
PhaseTex: Phase-Guided Multi-View Texture Attacks on Vision-Language-Action Models

Vision-language-action (VLA) models enable versatile robotic manipulation, yet their reliance on visual observations exposes them to adversarial perturbations on the objects they manipulate.

arXiv: https://arxiv.org/abs/2612.12638

#VLA #robotics
```

</details>

---

### [Collective Robot Learning through Shared Motor Experience](https://arxiv.org/abs/2612.22644)

**Authors:** Zhekai Duan, Kevin Ziyang Xie, Xiangyu Wen, Shikai Geng, Ziyue Xu et al. (8 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-11 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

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

**Published:** 2026-12-11 | **Categories:** cs.RO, cs.CR | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.17963) | [PDF](https://arxiv.org/pdf/2612.17963)

<details>
<summary>Abstract</summary>

Remote vision-language-action (VLA) inference transmits action chunks that robots execute before receiving further policy feedback, exposing control to interference between prediction and execution. Whereas prior VLA attacks target model inputs, weights or training data, we evaluate five action-in-transit attacks -- delay, selective holding, replay, bounded modification, and message dropping -- on SmolVLA and $π_0$ in LIBERO. The core evaluation comprises 1,210 retained closed-loop episodes, plus delay-budget and held-out detector experiments. We distinguish time-delay attacks available to an...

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

**Authors:** Juncheng Mu, Chengyu Bai, Longfei Li, Chenxiao Zhang, Youliang Zhang et al. (14 authors)

**Published:** 2026-12-11 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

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

### [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132)

**Authors:** Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui et al. (10 authors)

**Published:** 2026-12-10 (updated 2026-12-11) | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.17132) | [PDF](https://arxiv.org/pdf/2612.17132)

<details>
<summary>Abstract</summary>

The high inference latency of vision-language-action (VLA) policies remains a major obstacle to real-time robot control. Asynchronous action chunking overlaps VLA inference with robot execution, but each new chunk is still planned from a stale visual observation, causing observation-execution misalignment. We propose WM4VLA, a real-time VLA inference framework that mitigates this misalignment by forecasting the execution-time observation. WM4VLA follows an execution-aligned schedule that coordinates ongoing robot execution with sequential world-model forecasting and VLA inference. As the robot...

</details>

<details>
<summary>Share</summary>

```
Real-Time VLAs with World Model Foresight

The high inference latency of vision-language-action (VLA) policies remains a major obstacle to real-time robot control.

arXiv: https://arxiv.org/abs/2612.17132

#VLA #robotics
```

</details>

---

### [Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning](https://arxiv.org/abs/2612.16706)

**Authors:** Zirui Li, Zhiqi Mao, Dongming Wu, Qihang Huang, Yangang Ren et al. (8 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.16706) | [PDF](https://arxiv.org/pdf/2612.16706)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies must keep acquiring skills after deployment, but fine-tuning them on a new task can erase the skills they already have. We present, to the best of our knowledge, the first study of weight-space programming (WSP) for continual learning of VLA manipulation policies, in which a language-model agent reads and edits network weights directly. In our learn-then-edit method, ALTER (Agent-Led Tuning-free Editing for Robots), gradient-based LoRA fine-tuning learns the new task; an LLM agent, GPT-6 Astra, then writes a short, gradient-free program that keeps the low-...

</details>

<details>
<summary>Share</summary>

```
Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning

Vision-language-action (VLA) policies must keep acquiring skills after deployment, but fine-tuning them on a new task can erase the skills they already have.

arXiv: https://arxiv.org/abs/2612.16706

#VLA #robotics
```

</details>

---

### [SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery](https://arxiv.org/abs/2612.16278)

**Authors:** Boxiang Wang, Huizhi Chen, Zhiquan Wang, Zhaolin Yuan, Chao Yao

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.16278) | [PDF](https://arxiv.org/pdf/2612.16278)

<details>
<summary>Abstract</summary>

Recent advances in vision-language-action (VLA) models have demonstrated strong generalization in robotic manipulation, yet long-horizon execution remains vulnerable to perception and control disturbances. Existing monitors detect anomalies but lack physical attribution, while rollback recovery can discard valid progress. Moreover, failure annotations remain costly despite the availability of successful demonstrations. To address these challenges, we propose a runtime diagnosis-to-recovery framework, that leverages successful executions as both priors for learning execution consistency and ref...

</details>

<details>
<summary>Share</summary>

```
SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery

Recent advances in vision-language-action (VLA) models have demonstrated strong generalization in robotic manipulation, yet long-horizon execution remains vulnerable to perception and control disturbances.

arXiv: https://arxiv.org/abs/2612.16278

#VLA #robotics
```

</details>

---

### [How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies](https://arxiv.org/abs/2612.16123)

**Authors:** Ruoyu Wang, Mingyu Ma, Xintong Liu, Shengyao Zhou, Ying Wang et al. (8 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.16123) | [PDF](https://arxiv.org/pdf/2612.16123)

<details>
<summary>Abstract</summary>

In vision-language-action (VLA) models, action chunking is a key technique for improving robotic manipulation capabilities. However, longer action chunks slow the model's response to new information, whereas shorter chunks are more prone to motion discontinuities due to mode switching. Therefore, selecting the optimal chunk length remains a major challenge. Existing methods based on empirically selected chunk lengths constrain the performance and scalability of VLA models across different manipulation tasks during inference. To address this issue, we propose Interaction-Guided Action Chunking...

</details>

<details>
<summary>Share</summary>

```
How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies

In vision-language-action (VLA) models, action chunking is a key technique for improving robotic manipulation capabilities.

arXiv: https://arxiv.org/abs/2612.16123

#VLA #robotics
```

</details>

---

### [PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172)

**Authors:** Ruiyang Si, Guodong Lv, Jiayu Huang, Haoqing Wang, Xiaoyi Zhang et al. (20 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.17172) | [PDF](https://arxiv.org/pdf/2612.17172) | [Project Page](https://dagroup-pku.github.io/PyRUA-Lean/coder/)

<details>
<summary>Abstract</summary>

Robot-use agents must reconcile two seemingly competing objectives: real-time execution and open-world generalization. We observe that the need for explicit reasoning is intrinsically tied to text-based action representation. Things become different when it comes to code-based action representation. While conventional end-effector (EEF) actions encode isolated motions, executable code inherently captures spatial relationships, temporal dependencies, and compositional logic, making much of the explicit chain-of-thought redundant. This motivates Residual Contextual Reasoning (RCR), which replace...

</details>

<details>
<summary>Share</summary>

```
PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent

Robot-use agents must reconcile two seemingly competing objectives: real-time execution and open-world generalization.

arXiv: https://arxiv.org/abs/2612.17172
Project page: https://dagroup-pku.github.io/PyRUA-Lean/coder/

#VLA #robotics
```

</details>

---

### [From My Robot to Yours: Turning Local Experience into Transferable Robot Skills](https://arxiv.org/abs/2612.17072)

**Authors:** Peiyan Li, Tianyi Xia, Yunfan Lou, Yutao Wang, Xiyu Zhu et al. (37 authors)

**Published:** 2026-12-10 (updated 2026-12-11) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.17072) | [PDF](https://arxiv.org/pdf/2612.17072) | [Project Page](https://robot-opensauce.github.io/)

<details>
<summary>Abstract</summary>

Robot developers accumulate valuable experience when implementing and debugging tasks. To transfer this experience to a new embodiment, camera, or scene, learning-based approaches typically require new data and retraining of model weights. Instead, we investigate whether coding agents can distill this experience into explicit task skills, which another agent can adapt to a different robot without new data or retraining. To validate this possibility, we introduce OpenSauce, a framework and sharing platform that separates platform-agnostic task skills from platform-bound environment MCPs (interf...

</details>

<details>
<summary>Share</summary>

```
From My Robot to Yours: Turning Local Experience into Transferable Robot Skills

Robot developers accumulate valuable experience when implementing and debugging tasks.

arXiv: https://arxiv.org/abs/2612.17072
Project page: https://robot-opensauce.github.io/

#VLA #robotics
```

</details>

---

### [Steer-S1: Scaling World-Action Models via Steerability Pretraining](https://arxiv.org/abs/2612.15277)

**Authors:** Hanyang Yu, Haitao Lin, Qijin She, Wun Lam Yeung, Yu Liu et al. (11 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.15277) | [PDF](https://arxiv.org/pdf/2612.15277)

<details>
<summary>Abstract</summary>

Robotic manipulation requires both task-level reasoning and precise, efficient action execution. Vision-language models (VLMs) provide strong task understanding and long-horizon reasoning, but using them for direct robot control is costly and imprecise. World-action models (WAMs) and vision-language-action models (VLAs) execute manipulation efficiently through learned action priors, yet struggle to generalize to novel tasks. We introduce Steer-S1, a steerable WAM that combines these strengths by using an external VLM to specify what to do, which object to interact with, and how to move. Steer-...

</details>

<details>
<summary>Share</summary>

```
Steer-S1: Scaling World-Action Models via Steerability Pretraining

Robotic manipulation requires both task-level reasoning and precise, efficient action execution.

arXiv: https://arxiv.org/abs/2612.15277

#VLA #robotics
```

</details>

---

### [GeoAuto: Output-Level Geometry Supervision for Driving VLAs](https://arxiv.org/abs/2612.15210)

**Authors:** Feng Qiao, Wei Liu, Mingdian Liu, Chongruo Wu, Chenxi Lin et al. (13 authors)

**Published:** 2026-12-09 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.15210) | [PDF](https://arxiv.org/pdf/2612.15210)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models bring the world knowledge of vision-language models (VLMs) to end-to-end autonomous driving, but they are pre-trained on 2D image-text alignment and encode little metric 3D structure. Existing methods provide geometry to the VLM either at the input level, as LiDAR or estimated depth, or at the feature level, as the features of a frozen 3D foundation model. However, they share two drawbacks: the VLM receives geometry instead of learning it, and the external geometry source remains in the inference loop. GeoAuto instead supervises geometry at the output level:...

</details>

<details>
<summary>Share</summary>

```
GeoAuto: Output-Level Geometry Supervision for Driving VLAs

Vision-Language-Action (VLA) models bring the world knowledge of vision-language models (VLMs) to end-to-end autonomous driving, but they are pre-trained on 2D image-text alignment and encode little metric 3D structure.

arXiv: https://arxiv.org/abs/2612.15210

#VLA #robotics
```

</details>

---

### [FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation](https://arxiv.org/abs/2612.14717)

**Authors:** Zizhe Wang, Yi Huang, Jia Deng, Jianing Li

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.14717) | [PDF](https://arxiv.org/pdf/2612.14717)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models built on 10-30 Hz RGB cameras suffer severe motion blur, sensing-and-inference lag, and low-light signal-to-noise ratio (SNR) collapse during dynamic robotic manipulation. Conversely, synchronous event-frame VLA adapters lack physical reliability gating, causing dark-scene RGB noise contamination and global flicker flooding under illumination shocks. We present FlashVLA, an asynchronous Event-VLA that anchors a pretrained Vision-Language backbone onto a 50 Hz 5-bin event voxel stream via Event-Anchored Residual Fusion. We derive a scene-threshold-free, linea...

</details>

<details>
<summary>Share</summary>

```
FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation

Vision-Language-Action (VLA) models built on 10-30 Hz RGB cameras suffer severe motion blur, sensing-and-inference lag, and low-light signal-to-noise ratio (SNR) collapse during dynamic robotic manipulation.

arXiv: https://arxiv.org/abs/2612.14717

#VLA #robotics
```

</details>

---

### [ViewLA: Recovering Frozen VLA Performance through Active Camera Control](https://arxiv.org/abs/2612.14488)

**Authors:** Woojin Jang, Seojin Ji, Junseo Park, Seungchan Kim, Hyung-Sin Kim

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.14488) | [PDF](https://arxiv.org/pdf/2612.14488)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies can fail familiar manipulation tasks when camera orientation or focal length changes. We propose ViewLA, a camera control framework that recovers task performance by aligning observations with the training camera geometry while keeping the VLA policy frozen. Assuming known training camera parameters and a fixed camera center, ViewLA uses the robot as a geometric reference. A lightweight prediction module reuses frozen VLA features to estimate image keypoint locations and a focal length correction factor, while proprioception provides the corresponding 3D k...

</details>

<details>
<summary>Share</summary>

```
ViewLA: Recovering Frozen VLA Performance through Active Camera Control

Vision-language-action (VLA) policies can fail familiar manipulation tasks when camera orientation or focal length changes.

arXiv: https://arxiv.org/abs/2612.14488

#VLA #robotics
```

</details>

---

### [Physical-Action Distillation: Learning VLA Policies from Heterogeneous Black-Box Teachers](https://arxiv.org/abs/2612.14407)

**Authors:** Linglin Jing, Junpan Wu, Yuki Huang, bin Hu, Jun Yang

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.14407) | [PDF](https://arxiv.org/pdf/2612.14407)

<details>
<summary>Abstract</summary>

Specialist robot policies often outperform generalist vision-language-action (VLA) models on hard tasks, which makes distilling them back into the generalist attractive. A common approach is on-policy distillation, and recent methods for VLAs supervise the student with the teacher's internal outputs, such as action-token distributions or flow-matching velocities. This requires white-box access to a teacher whose outputs have the same form as the student's, which excludes teachers from other model families or without a velocity field. It also requires both policies to share one action normaliza...

</details>

<details>
<summary>Share</summary>

```
Physical-Action Distillation: Learning VLA Policies from Heterogeneous Black-Box Teachers

Specialist robot policies often outperform generalist vision-language-action (VLA) models on hard tasks, which makes distilling them back into the generalist attractive.

arXiv: https://arxiv.org/abs/2612.14407

#VLA #robotics
```

</details>

---

### [RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies](https://arxiv.org/abs/2612.14388)

**Authors:** Shulin Tian, Shoukang Hu, Heecheol Kim, Seongheon Park, Yukang Cao et al. (9 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.14388) | [PDF](https://arxiv.org/pdf/2612.14388)

<details>
<summary>Abstract</summary>

Long-horizon manipulation is inherently non-Markovian, as successful execution depends on task-relevant events that are no longer observable in the current input. While memory-augmented policies retain past experience, most actions merely move the robot, and only the few that cause a task-relevant change warrant a memory update. Effectively maintaining and utilizing semantic-guided online memory raises two coupled challenges: identifying when the observation stream provides sufficient evidence to record such a change, and how the retained history can be turned into actionable context for subse...

</details>

<details>
<summary>Share</summary>

```
RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies

Long-horizon manipulation is inherently non-Markovian, as successful execution depends on task-relevant events that are no longer observable in the current input.

arXiv: https://arxiv.org/abs/2612.14388

#VLA #robotics
```

</details>

---

### [Dataset as Policy: Generalizing Dexterity through Agentic Composition](https://arxiv.org/abs/2612.14378)

**Authors:** Jingliang Li, Daoyuan Zhu, Jindou Jia, Jiahua Dong, Tuo An et al. (8 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14378) | [PDF](https://arxiv.org/pdf/2612.14378) | [Project Page](https://jingliangli.com/DaP/)

<details>
<summary>Abstract</summary>

Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training. Coding agents built on large language models follow new instructions without robot data, yet they struggle to produce the contact-rich finger motion that dexterous manipulation requires. We present Dataset as Policy (DaP), in which a coding agent adapts and composes contact motions from human demonstrations into programs for new tasks. We segment a public 300-hour teleoperation dataset of two 22-DoF tactile ha...

</details>

<details>
<summary>Share</summary>

```
Dataset as Policy: Generalizing Dexterity through Agentic Composition

Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training.

arXiv: https://arxiv.org/abs/2612.14378
Project page: https://jingliangli.com/DaP/

#VLA #robotics
```

</details>

---

### [Dynamics-Supervised Continuous Action Learning](https://arxiv.org/abs/2612.14443)

**Authors:** Qishen Wang, Jisong Cai, Yitian Liu, Zanxin Chen, Hengtao Li et al. (10 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14443) | [PDF](https://arxiv.org/pdf/2612.14443) | [Code](https://github.com/Wang-qishen/DSAL)

<details>
<summary>Abstract</summary>

Robot imitation learning typically supervises discrete action samples, whereas physical execution is a continuous dynamical process. This raises a fundamental question: should policies learn continuous action dynamics instead, and at which level should continuity enter action learning? Existing continuous action learning introduces continuity at either the representation level, restricting expressiveness to preset function families, or the generation level, where sequential numerical integration incurs latency and error accumulation. We propose Dynamics-Supervised Continuous Action Learning (D...

</details>

<details>
<summary>Share</summary>

```
Dynamics-Supervised Continuous Action Learning

Robot imitation learning typically supervises discrete action samples, whereas physical execution is a continuous dynamical process.

arXiv: https://arxiv.org/abs/2612.14443
Code: https://github.com/Wang-qishen/DSAL

#VLA #robotics
```

</details>

---

### [VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms](https://arxiv.org/abs/2612.13613)

**Authors:** Chen Wu, Amirhossein Nourian, Yubai Wei, Hashem Haghbayan

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.13613) | [PDF](https://arxiv.org/pdf/2612.13613)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models provide a unified interface for translating visual observations and natural-language instructions into robot manipulation. However, deploying VLA models on resource-constrained embedded platforms introduces computational and timing constraints that can affect closed-loop task performance. Evaluating inference efficiency alone is therefore insufficient to characterize their behavior during robotic execution. We propose VLA-HIL, a closed-loop Hardware-in-the-Loop (HIL) framework that integrates physical embedded computing hardware with physics-based robotic si...

</details>

<details>
<summary>Share</summary>

```
VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms

Vision-Language-Action (VLA) models provide a unified interface for translating visual observations and natural-language instructions into robot manipulation.

arXiv: https://arxiv.org/abs/2612.13613

#VLA #robotics
```

</details>

---

### [Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training](https://arxiv.org/abs/2612.13296)

**Authors:** Sibo Tian, Chang Liu, Minghui Zheng, Xiao Liang

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.13296) | [PDF](https://arxiv.org/pdf/2612.13296)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) policies trained by imitation learning often exhibit brittle behavior at deployment. Failures during task execution can originate from subtle deviations in seemingly reasonable earlier actions, driving the policy beyond the coverage of its training demonstrations and into unfamiliar states. Existing post-training methods typically rely on trajectory-level correction, treating all actions in failed rollouts as negative and potentially penalizing valid actions without distinguishing them from the decisions responsible for failure. We introduce ADAPT (Action-level Dem...

</details>

<details>
<summary>Share</summary>

```
Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training

Vision-Language-Action (VLA) policies trained by imitation learning often exhibit brittle behavior at deployment.

arXiv: https://arxiv.org/abs/2612.13296

#VLA #robotics
```

</details>

---

### [vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics](https://arxiv.org/abs/2612.13120)

**Authors:** Alex He, Andy Luo

**Published:** 2026-12-08 (updated 2026-12-09) | **Categories:** cs.RO, cs.PF | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.13120) | [PDF](https://arxiv.org/pdf/2612.13120)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies are deployed on small computers next to the robot, where their inference latency sets the control rate. Optimized VLA inference is mature on NVIDIA GPUs and on CPUs. On an AMD Ryzen AI Max+ 395, a recent benchmark finds no fused kernels or low-bit paths for VLAs, and FlashRT's newer RDNA backend runs three policies in BF16. We present vla-hip, a single HIP inference engine that runs eleven open policies on the Radeon 8060S integrated GPU of that chip (gfx1151): SmolVLA, pi0.5, GR00T N1.7, VLA-JEPA, TurboVLA, VLA-Adapter, Xiaomi-Robotics-0 and -1, LingBot-V...

</details>

<details>
<summary>Share</summary>

```
vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics

Vision-language-action (VLA) policies are deployed on small computers next to the robot, where their inference latency sets the control rate.

arXiv: https://arxiv.org/abs/2612.13120

#VLA #robotics
```

</details>

---

### [Structured Experience Distillation for VLA Self-Improvement](https://arxiv.org/abs/2612.12927)

**Authors:** Yuchen Yang, Yue Wu, Shilin Zhang, Wenhao Wu, Xinyi Xie et al. (10 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12927) | [PDF](https://arxiv.org/pdf/2612.12927)

<details>
<summary>Abstract</summary>

Recursive self-improvement (RSI) of vision-language-action (VLA) models requires turning limited interactions into effective supervision. Homogeneous collection and uniform imitation underuse the structure of successful experience, restricting behavioral coverage across trajectories and overlooking action-value differences among alternatives from the same state. Our diagnostic study shows that broader behavioral coverage and evaluation-guided supervision both promote subsequent policy improvement. Building on this observation, we propose StED (Structured Experience Distillation), which convert...

</details>

<details>
<summary>Share</summary>

```
Structured Experience Distillation for VLA Self-Improvement

Recursive self-improvement (RSI) of vision-language-action (VLA) models requires turning limited interactions into effective supervision.

arXiv: https://arxiv.org/abs/2612.12927

#VLA #robotics
```

</details>

---

### [PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies](https://arxiv.org/abs/2612.12919)

**Authors:** Dongting Li, Zipeng Ye, Yuchen Xie

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12919) | [PDF](https://arxiv.org/pdf/2612.12919)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies provide reusable motor skills, yet local spatial choices---specifically where to initiate an approach and when to terminate corrective motions---often govern manipulation success. We introduce PreFlight, a training-free interface that couples an agent's tool-grounded spatial reasoning with frozen VLA action sampling. PreFlight encodes target identity, task phase, and action indices into a structured reference, which a policy-specific adapter translates into spatial cost functions or waypoint constraints prior to executing a short action prefix. This archit...

</details>

<details>
<summary>Share</summary>

```
PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies

Vision-language-action (VLA) policies provide reusable motor skills, yet local spatial choices---specifically where to initiate an approach and when to terminate corrective motions---often govern manipulation success.

arXiv: https://arxiv.org/abs/2612.12919

#VLA #robotics
```

</details>

---

### [Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews](https://arxiv.org/abs/2612.12911)

**Authors:** Junn Jeh Tee, Huqing Shen, Chun Yuan

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12911) | [PDF](https://arxiv.org/pdf/2612.12911)

<details>
<summary>Abstract</summary>

Runtime obstacles can make a robot's current subtask impossible to finish without a collision. Action-level steering keeps the language plan fixed and fails when the target itself is blocked, while external vision-language planners switch subtasks without checking the trajectory that the low-level policy will execute. We hypothesise that the motion a frozen vision-language-action (VLA) policy predicts for a subtask is enough to judge whether that subtask is feasible, and we test this with Embodied Veto, a training-free wrapper for generative VLA policies. At each action chunk, the policy previ...

</details>

<details>
<summary>Share</summary>

```
Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews

Runtime obstacles can make a robot's current subtask impossible to finish without a collision.

arXiv: https://arxiv.org/abs/2612.12911

#VLA #robotics
```

</details>

---

### [Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation](https://arxiv.org/abs/2612.12633)

**Authors:** Huacong Xu, Guang Qi, Haobo Tan, Yunyi Ding, Lihong Wu et al. (8 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12633) | [PDF](https://arxiv.org/pdf/2612.12633)

<details>
<summary>Abstract</summary>

Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors. Building on HexaShell, we introduce a stateful agentic execution harness that coordinates geometric tools and a local vision-language-action (VLA) policy through observation-guided handoffs. A single code-writing planner connects target localization, geometric preparation, VLA contact and extraction, visual review, transport, placement, and outcome verification. A visual Monitor inside the VLA tool separates candidate capture from verified extraction and checks placem...

</details>

<details>
<summary>Share</summary>

```
Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation

Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors.

arXiv: https://arxiv.org/abs/2612.12633

#VLA #robotics
```

</details>

---

### [Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs](https://arxiv.org/abs/2612.12606)

**Authors:** Bihui Yin, Jiayun Li, Kai Miao, Yilin Mo

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12606) | [PDF](https://arxiv.org/pdf/2612.12606)

<details>
<summary>Abstract</summary>

Fine-grained dexterous manipulation with Vision-Language-Action (VLA) policies requires precise near-field perception, but wrist RGB is scale-ambiguous and suffers end-effector occlusion. We hypothesize that wrist-mounted direct Time-of-Flight (dToF) sensing can bridge this near-field geometric gap via metric depth, and that its control utility is not uniform but phase-dependent, contributing more during close-range interactions than free-space motion. Accordingly, we build a wrist-dToF VLA framework around a self-occlusion-aware Geometric Utility Gate for phase-selective geometric guidance, c...

</details>

<details>
<summary>Share</summary>

```
Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs

Fine-grained dexterous manipulation with Vision-Language-Action (VLA) policies requires precise near-field perception, but wrist RGB is scale-ambiguous and suffers end-effector occlusion.

arXiv: https://arxiv.org/abs/2612.12606

#VLA #robotics
```

</details>

---

### [Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study](https://arxiv.org/abs/2612.12567)

**Authors:** Ruiyang Zhang, Tinghua Zhang, Wu Yuan

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12567) | [PDF](https://arxiv.org/pdf/2612.12567)

<details>
<summary>Abstract</summary>

Asynchronous execution lets a vision-language-action (VLA) policy compute its next action chunk while the robot keeps moving, removing the waits of blocking execution. Whether this lowers compute energy on a real robot, with failed attempts counted, is an open question. We compare blocking with fixed-grid asynchronous execution of a fine-tuned $π_{0.5}$ policy on a Jetson Thor driving an SO101 arm in a pick-and-place task at a 50 ms action period, measuring compute-platform input energy over whole attempts. In a preregistered study with automatic completion detection and 246 paired blocks, the...

</details>

<details>
<summary>Share</summary>

```
Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study

Asynchronous execution lets a vision-language-action (VLA) policy compute its next action chunk while the robot keeps moving, removing the waits of blocking execution.

arXiv: https://arxiv.org/abs/2612.12567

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

### [SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation](https://arxiv.org/abs/2612.14607)

**Authors:** Xukun Qin, Pingrui Zhang, Haotian Wang, Xianqiang Gao, Zhongrui You et al. (12 authors)

**Published:** 2026-12-09 (updated 2026-12-11) | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14607) | [PDF](https://arxiv.org/pdf/2612.14607) | [Project Page](https://www.spatialrt.com/)

<details>
<summary>Abstract</summary>

Training generalist embodied agents requires massive closed-loop interaction across manipulation, legged locomotion, indoor navigation, and 3D flight in one physical world. Yet existing simulators lock physics to heavy graphics pipelines, creating a visual concurrency wall: opening photorealistic cameras collapses single-GPU concurrency to ~1,000 worlds and stalls online training on headless compute clusters. We present SpatialRT, a standalone pure-CUDA rendering engine that completely decouples physics from visual rendering, paired with SpatialWorld, a city-scale interactive world connecting...

</details>

<details>
<summary>Share</summary>

```
SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation

Training generalist embodied agents requires massive closed-loop interaction across manipulation, legged locomotion, indoor navigation, and 3D flight in one physical world.

arXiv: https://arxiv.org/abs/2612.14607
Project page: https://www.spatialrt.com/

#VLA #robotics
```

</details>

---

### [InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation](https://arxiv.org/abs/2612.21930)

**Authors:** InSpatio Team, Bo Xu, Buqing Nie, Chupeng Liu, Guofeng Zhang et al. (21 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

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

**Published:** 2026-12-11 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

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

### [REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation](https://arxiv.org/abs/2612.16579)

**Authors:** Wolin Liang, Yirui Yuan, Chenxu Zhang, Zhoutou Liu, Yang Gao et al. (6 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.16579) | [PDF](https://arxiv.org/pdf/2612.16579)

<details>
<summary>Abstract</summary>

A dexterous hand can change how it holds a tool after picking it up, and tool use often requires it: a claw hammer picked for striking must be rotated in the hand before it can pry, closed scissors must be opened before cutting, and a pencil held eraser-end forward must be flipped before writing. Task-oriented grasping chooses a grasp once, before the pick; in-hand reorientation is given its goal. Neither judges whether the grasp already in the hand fits the instructed use. We study task-conditioned in-hand regrasping: given the use and the current grasp, judge whether the grasp affords the us...

</details>

<details>
<summary>Share</summary>

```
REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation

A dexterous hand can change how it holds a tool after picking it up, and tool use often requires it: a claw hammer picked for striking must be rotated in the hand before it can pry, closed scissors must be opened befo...

arXiv: https://arxiv.org/abs/2612.16579

#VLA #robotics
```

</details>

---

### [Brain-VPA: A Unified Eight-Part Cortico-Cerebellar Architecture for Multi-Rate Embodied Control](https://arxiv.org/abs/2612.16461)

**Authors:** Yeonseok Lee

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI, cs.LO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.16461) | [PDF](https://arxiv.org/pdf/2612.16461)

<details>
<summary>Abstract</summary>

Monolithic vision-language-action (VLA) models keep a multi-billion-parameter decoder inside the control loop, where batch-one DRAM bandwidth bounds the decision rate: a 3B-parameter FP16 autoregressive decoder on a 68 GB/s edge module needs at least 353 ms for one four-token command. Vision-Predictor-Action (VPA) and Aero-VPA remove language decoding from the loop and run a sub-20M-parameter latent predictor with a two-step flow-matching solver, but their preprints show that such a loop is neither a semantic planner nor safe without a deterministic shield. We therefore treat VPA as a subcorti...

</details>

<details>
<summary>Share</summary>

```
Brain-VPA: A Unified Eight-Part Cortico-Cerebellar Architecture for Multi-Rate Embodied Control

Monolithic vision-language-action (VLA) models keep a multi-billion-parameter decoder inside the control loop, where batch-one DRAM bandwidth bounds the decision rate: a 3B-parameter FP16 autoregressive decoder on a 6...

arXiv: https://arxiv.org/abs/2612.16461

#VLA #robotics
```

</details>

---

### [FoosBench: A Real-Robot Adversarial Benchmark](https://arxiv.org/abs/2612.15836)

**Authors:** Adidev Jhunjhunwala, Lorenzo De Sanctis, Richard D. Milvenan, Teo Maayan, Matthew P So et al. (16 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.15836) | [PDF](https://arxiv.org/pdf/2612.15836)

<details>
<summary>Abstract</summary>

Can vision-language-action (VLA) models act effectively in dynamic and strategic environments under real-time constraints? We present FoosBench, a benchmark built on a real foosball table with an independent robot on each side, designed to run for long periods without any human intervention. Most benchmarks test VLAs with robots that work alone and objects that stand still, and are limited in how well they measure performance in the real world, which requires the ability to react quickly to unforeseen changes. Foosball, a fast-paced, dynamic game with a reactive opponent, is a natural testbed...

</details>

<details>
<summary>Share</summary>

```
FoosBench: A Real-Robot Adversarial Benchmark

Can vision-language-action (VLA) models act effectively in dynamic and strategic environments under real-time constraints?

arXiv: https://arxiv.org/abs/2612.15836

#VLA #robotics
```

</details>

---

### [Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners](https://arxiv.org/abs/2612.14682)

**Authors:** Zirui Li, Zhiqi Mao, Kuiyu Chen, Zhi Hou, Yangang Ren et al. (9 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.14682) | [PDF](https://arxiv.org/pdf/2612.14682)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies must keep learning after deployment, yet continual fine-tuning erases skills in ways that training signals do not reveal: the loss falls while the robot reaches for the wrong object. Coding agents that rewrite training loops promise to automate continual learning, but what should such an agent look at to decide what a robot must not forget? We formalize agentic embodied continual learning as a sequential decision problem and argue that its success hinges on the agent's observation interface. We present PACE (Prior-guided Agentic Continual Embodied learning...

</details>

<details>
<summary>Share</summary>

```
Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners

Vision-language-action (VLA) policies must keep learning after deployment, yet continual fine-tuning erases skills in ways that training signals do not reveal: the loss falls while the robot reaches for the wrong object.

arXiv: https://arxiv.org/abs/2612.14682

#VLA #robotics
```

</details>

---

### [RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs](https://arxiv.org/abs/2612.14646)

**Authors:** Sungwoong Kim, Donghoon Kang, Jaemin Lee, Sangjun Park, Minhyeok Oh et al. (9 authors)

**Published:** 2026-12-09 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.14646) | [PDF](https://arxiv.org/pdf/2612.14646)

<details>
<summary>Abstract</summary>

A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart. We present RoboEscape, a benchmark of chained escape-room puzzles in Isaac Sim in which a mobile manipulator must discover clues and prerequisites and then physically act on them. RoboEscape diagnoses failures in two ways: it replaces the planner (System 2) or the executor (System 1) with a privileged reference at the subgoal handoff, and it reports success along six difficulty axes rated by humans rather than derive...

</details>

<details>
<summary>Share</summary>

```
RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs

A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart.

arXiv: https://arxiv.org/abs/2612.14646

#VLA #robotics
```

</details>

---

### [CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation](https://arxiv.org/abs/2612.13474)

**Authors:** Hangtian Hu, Zhekai Wang, Hongcheng Wang, Yan Shen, Shutian Zheng et al. (11 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.13474) | [PDF](https://arxiv.org/pdf/2612.13474)

<details>
<summary>Abstract</summary>

Pretrained vision-language-action (VLA) policies often fail to recover once compounding errors push them into out-of-distribution states. DAgger addresses this distribution shift through expert interventions, but online human takeover is hard to scale. Replacing humans with agentic teachers in simulation raises two challenges. Unlike a human expert, an imperfect teacher makes mistakes during recovery and struggles to adapt across failures with static knowledge. Meanwhile, when the teacher takes over the rest of the episode, its programmatic trajectories diverge from the student's pretrained di...

</details>

<details>
<summary>Share</summary>

```
CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation

Pretrained vision-language-action (VLA) policies often fail to recover once compounding errors push them into out-of-distribution states.

arXiv: https://arxiv.org/abs/2612.13474

#VLA #robotics
```

</details>

---

### [PhysGuide: Steering Robotic Actions through Active Physical Perception](https://arxiv.org/abs/2612.13239)

**Authors:** Xiyu Zhu, Yunfan Lou, Boxian Yao, Weile Li, Zinuo Jin et al. (7 authors)

**Published:** 2026-12-08 (updated 2026-12-13) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.13239) | [PDF](https://arxiv.org/pdf/2612.13239)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models and world-action models (WAMs) enable versatile manipulation, yet tasks sensitive to physical properties require quantitative information that visual and tactile observations do not directly specify. Large language model (LLM) agents possess physical priors and reasoning capabilities, but need task-relevant property estimates to apply them effectively. Inspired by human exploratory actions, we develop an active physical perception approach that couples controlled visuo-tactile interactions with a shared global Transformer estimator, achieving 98.00% toleranc...

</details>

<details>
<summary>Share</summary>

```
PhysGuide: Steering Robotic Actions through Active Physical Perception

Vision-language-action (VLA) models and world-action models (WAMs) enable versatile manipulation, yet tasks sensitive to physical properties require quantitative information that visual and tactile observations do not...

arXiv: https://arxiv.org/abs/2612.13239

#VLA #robotics
```

</details>

---

### [RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model](https://arxiv.org/abs/2612.12818)

**Authors:** Zhiyuan Zhang, Jiaming Liang, Yuxin He, Junyu Shi, Zhengjie Zhang et al. (10 authors)

**Published:** 2026-12-08 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.12818) | [PDF](https://arxiv.org/pdf/2612.12818)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have shown strong potential in robotic manipulation, but imitation-based training primarily encourages them to reproduce demonstrated actions. Such supervision does not explicitly require a model to capture the underlying action dynamics and interaction semantics. A policy may therefore lack intrinsic physical action understanding, generating motions that resemble demonstrations without assessing whether their consequences advance the task. In this regard, we propose RoboAct-WorldVLA, a framework that reinforces action generation with a latent action-underst...

</details>

<details>
<summary>Share</summary>

```
RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model

Vision-Language-Action (VLA) models have shown strong potential in robotic manipulation, but imitation-based training primarily encourages them to reproduce demonstrated actions.

arXiv: https://arxiv.org/abs/2612.12818

#VLA #robotics
```

</details>

---

### [ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies](https://arxiv.org/abs/2612.12375)

**Authors:** Chence Yang, Yuhao Lei, Xiaomeng Yang, Jingwu Luo, Yi Gao et al. (10 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12375) | [PDF](https://arxiv.org/pdf/2612.12375)

<details>
<summary>Abstract</summary>

Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution, as they overlook perspective projection, spatial-frequency attenuation from image resampling, and dynamic occlusions in uncalibrated environments. We present ProxyPilot, a render-aware physical patch approach against vision-language-action (VLA) models and world action models (WAMs). Its central design is to optimize a shared texture through a scene-conditioned differentiable observation model, accounting for projection, resampling, photometric variation, and visibility b...

</details>

<details>
<summary>Share</summary>

```
ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies

Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution, as they overlook perspective projection, spatial-frequency attenuation from image resampling,...

arXiv: https://arxiv.org/abs/2612.12375

#VLA #robotics
```

</details>

---

### [InteractVLA: Self-Improving Autonomous Driving through Imagined Interaction](https://arxiv.org/abs/2612.14504)

**Authors:** Pin Tang, Guoqing Wang, Xiangxuan Ren, Haoyu Zhao, Guodongfang Zhao et al. (7 authors)

**Published:** 2026-12-09 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.14504) | [PDF](https://arxiv.org/pdf/2612.14504)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have shown strong potential for autonomous driving, yet their learning remains largely confined to fixed offline demonstrations. Such offline training provides little supervision from the states and consequences induced by the policy's own decisions, limiting continual self-improvement. We present InteractVLA, a framework for self-improving autonomous driving through imagined interaction. Rather than using predicted futures only for reasoning or action evaluation, InteractVLA converts action-conditioned future transitions into multi-step policy-induced exper...

</details>

<details>
<summary>Share</summary>

```
InteractVLA: Self-Improving Autonomous Driving through Imagined Interaction

Vision-Language-Action (VLA) models have shown strong potential for autonomous driving, yet their learning remains largely confined to fixed offline demonstrations.

arXiv: https://arxiv.org/abs/2612.14504

#VLA #robotics
```

</details>

---

### [Learning from Expert Takeovers: Adaptive Single-Stage Post-Training for Closed-Loop Autonomous Driving](https://arxiv.org/abs/2612.17955)

**Authors:** Deqing Liu, Yinfeng Gao, Xueyi Liu, Yiqing Zhang, Xun Yang et al. (13 authors)

**Published:** 2026-12-11 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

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

### [PhAIL: Real-Robot Policy Benchmarking from First Principles](https://arxiv.org/abs/2612.16633)

**Authors:** Sergey Arkhangelskiy, Dmitry Matov, Vladimir Yakunin, Alexander Sobol

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.16633) | [PDF](https://arxiv.org/pdf/2612.16633)

<details>
<summary>Abstract</summary>

Benchmarking physical AI across fast reactive policies, slow-thinking language models, and human teleoperators faces a practical trilemma: fixed task suites require re-running every prior model when tasks are added, pairwise arenas discard tied runs and output shifting Elo scores instead of task completion rates, and raw averages confound policy skill with lucky task or session draws. We address this from first principles with a closed-loop real-robot benchmarking framework, deployed as PhAIL (https://phail.ai). By running multi-policy batches on shared tabletop setups, an $L_2$-regularized ad...

</details>

<details>
<summary>Share</summary>

```
PhAIL: Real-Robot Policy Benchmarking from First Principles

Benchmarking physical AI across fast reactive policies, slow-thinking language models, and human teleoperators faces a practical trilemma: fixed task suites require re-running every prior model when tasks are added, p...

arXiv: https://arxiv.org/abs/2612.16633

#VLA #robotics
```

</details>

---

### [CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs](https://arxiv.org/abs/2612.13899)

**Authors:** Zijian Zhang, Zhen Zeng, Zhongshu Gu, Sandeep Pisharody

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.AI, cs.CR | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.13899) | [PDF](https://arxiv.org/pdf/2612.13899)

<details>
<summary>Abstract</summary>

Coding agents can now program robots by iteratively developing code in simulation and delivering a standalone program that runs without the agent in the loop. However, this emerging programming paradigm introduces a new security risk: attacks against a temporary software-development agent can produce persistent, safety-critical defects in autonomous physical systems, even when the generated programs complete their assigned tasks. Such defects can arise from tampered information encountered during development. Alternatively, discrepancies between development and adversarial deployment environme...

</details>

<details>
<summary>Share</summary>

```
CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs

Coding agents can now program robots by iteratively developing code in simulation and delivering a standalone program that runs without the agent in the loop.

arXiv: https://arxiv.org/abs/2612.13899

#VLA #robotics
```

</details>

---

### [Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations](https://arxiv.org/abs/2612.13810)

**Authors:** Weijie Zhou, Yuyang Zhang, Zibo Zhang, Chengwei Zhu, Yufei Huang et al. (21 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.13810) | [PDF](https://arxiv.org/pdf/2612.13810)

<details>
<summary>Abstract</summary>

Autonomous robots operating continuously in open environments must organize behavior around extrinsic and intrinsic goals, deciding when to act, wait, or re-plan. This requires an uninterrupted perception-action loop balancing cognitive capability, responsiveness, and compute cost, avoiding per-step deliberation and fixed schedules that waste idle calls or miss critical events. We present Hy-Embodied-Apexio-1.0, a stratified embodied architecture decoupling an on-demand cognition tier from an always-on perception-action (PerAction) core via top-down delegation and bottom-up escalation. Cogniti...

</details>

<details>
<summary>Share</summary>

```
Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations

Autonomous robots operating continuously in open environments must organize behavior around extrinsic and intrinsic goals, deciding when to act, wait, or re-plan.

arXiv: https://arxiv.org/abs/2612.13810

#VLA #robotics
```

</details>

---

### [FlashRUA: Slow-Early, Fast-Late Robot-Use Agents via Amortized Action Queues, Quick Preemption, and Queue-Level RL](https://arxiv.org/abs/2612.13580)

**Authors:** Lin Yao

**Published:** 2026-12-08 (updated 2026-12-14) | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.13580) | [PDF](https://arxiv.org/pdf/2612.13580)

<details>
<summary>Abstract</summary>

Robot-Use Agents (RUAs) let vision-language models control robots via perception-and-motion harnesses, yet coupling motion with visual termination forces either slow step-wise replanning or brittle open-loop scripts. We introduce FlashRUA, a slow-early, fast-late protocol over unmodified 7D OSC_POSE control pairing a deployment-time non-privileged harness with optional local 7B queue learning. Offloading termination to a two-tier monitor (same-cycle proprioceptive NEXT/ABORT control plus a lightweight visual Spotter outputting PASS/ABORT) strips perception out of skills into blindfolded micro-...

</details>

<details>
<summary>Share</summary>

```
FlashRUA: Slow-Early, Fast-Late Robot-Use Agents via Amortized Action Queues, Quick Preemption, and Queue-Level RL

Robot-Use Agents (RUAs) let vision-language models control robots via perception-and-motion harnesses, yet coupling motion with visual termination forces either slow step-wise replanning or brittle open-loop scripts.

arXiv: https://arxiv.org/abs/2612.13580

#VLA #robotics
```

</details>

---

### [Ranking Is Not Deciding: Anytime Regret Guarantees for Robot Policy Deployment](https://arxiv.org/abs/2612.13815)

**Authors:** Hamed Khosravi, Ville Kuosmanen, Felix Widmaier, Xiaoming Huo

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.13815) | [PDF](https://arxiv.org/pdf/2612.13815)

<details>
<summary>Abstract</summary>

A robotics team may have several trained policies for the same task but needs to choose one to deploy. Each policy controls the robot's actions, and choosing a poor one can lead to repeated failures. To compare them, the team can run each policy on a real robot, but these trials require robot and operator time. With limited trials, one policy may appear best even when another performs better. This raises a practical question: is there enough evidence to deploy the current choice, or should we spend more time testing? Simulation-based evaluation offers inexpensive policy estimates, but real-rob...

</details>

<details>
<summary>Share</summary>

```
Ranking Is Not Deciding: Anytime Regret Guarantees for Robot Policy Deployment

A robotics team may have several trained policies for the same task but needs to choose one to deploy.

arXiv: https://arxiv.org/abs/2612.13815

#VLA #robotics
```

</details>

---

### [RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2612.12668)

**Authors:** Deshu Chen, Yuchen Liu, Xigui Li, Chao Qu, Yuan Qi

**Published:** 2026-12-08 (updated 2026-12-11) | **Categories:** cs.RO, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.12668) | [PDF](https://arxiv.org/pdf/2612.12668)

<details>
<summary>Abstract</summary>

Long-horizon manipulation requires acting on information that is no longer visible in the current observation. We study episodic memory for hierarchical vision-language-action policies, in which a high-level model retains keyframes and retrieves them for later decisions. Prior systems organize memory as a flat buffer and use task-agnostic heuristics to decide what to store, without considering whether a frame will later be useful. We present RAEM (Retrieval-Aware Episodic Memory), built on two ideas. First, keyframe images remain the primary episodic evidence, while policy-generated labels and...

</details>

<details>
<summary>Share</summary>

```
RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation

Long-horizon manipulation requires acting on information that is no longer visible in the current observation.

arXiv: https://arxiv.org/abs/2612.12668

#VLA #robotics
```

</details>

---

### [Locking and Unlocking Modules: Contextual Inference From Motor Learning for Adaptive Agents](https://arxiv.org/abs/2612.14069)

**Authors:** Tianyu Wang, Xi Vincent Wang, Lihui Wang

**Published:** 2026-12-08 | **Categories:** cs.AI, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.14069) | [PDF](https://arxiv.org/pdf/2612.14069)

<details>
<summary>Abstract</summary>

Agents combining modules such as perception, dynamics and control must adapt without overwriting accurate ones, even when shared errors mix their effects. Motor learning credits errors to their source, recalls contexts and keeps accurate models locked. In factored contextual inference (FCI), each module keeps a sticky Chinese-restaurant-process context memory, and a joint posterior over changed modules unlocks them from a protected base for gated online correction (FCI-F). We characterise when shared channels separate module changes and show that composing exactly known stored contexts is iden...

</details>

<details>
<summary>Share</summary>

```
Locking and Unlocking Modules: Contextual Inference From Motor Learning for Adaptive Agents

Agents combining modules such as perception, dynamics and control must adapt without overwriting accurate ones, even when shared errors mix their effects.

arXiv: https://arxiv.org/abs/2612.14069

#VLA #robotics
```

</details>

---
