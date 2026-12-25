# What's New

Papers discovered in the run at **2026-12-25 21:07 UTC**.

**New this run:** 34

[Dashboard](../docs/index.html) · [Back to Home](../README.md)

---

## Egocentric Data (3)

### [Blink: Efficient Egocentric Video Labeling for Robot Foundation Models](https://arxiv.org/abs/2612.40092)

**Authors:** Runyu Lu, Shenggui Li, Ang Chen, Mosharaf Chowdhury

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.40092) | [PDF](https://arxiv.org/pdf/2612.40092)

<details>
<summary>Abstract</summary>

Robot foundation models are increasingly trained on egocentric video, recorded by people who wear head-mounted cameras while performing everyday tasks. The largest corpora already exceed a million hours. Before such video can be used for training, every frame must be labeled with the poses of the wearer's head and hands. Existing labeling pipelines obtain the head pose by running visual Simultaneous Localization and Mapping (SLAM) on every frame, which accounts for 74%-85% of their end-to-end time and makes their GPU cost grow linearly with the size of the corpus. We observe that SLAM is desig...

</details>

<details>
<summary>Share</summary>

```
Blink: Efficient Egocentric Video Labeling for Robot Foundation Models

Robot foundation models are increasingly trained on egocentric video, recorded by people who wear head-mounted cameras while performing everyday tasks.

arXiv: https://arxiv.org/abs/2612.40092

#egocentric #robotlearning
```

</details>

---

### [Hi-H2H: Human Motion Mid-Training for Data-Efficient Humanoid Learning](https://arxiv.org/abs/2612.40758)

**Authors:** Ming Yang, Lulu Tang, Zhaowei Lu, Xin Deng, Hao Ji et al. (13 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.40758) | [PDF](https://arxiv.org/pdf/2612.40758)

<details>
<summary>Abstract</summary>

Learning long-horizon whole-body loco-manipulation requires diverse, temporally coherent demonstrations that are costly to collect through humanoid teleoperation. While internet data offer a scalable alternative, effective transfer requires both visual and motion alignment with target tasks. We propose Hi-H2H, a framework that introduces task-oriented human data as an intermediate training stage between policy pretraining and real-robot post-training. We build a wearable system to synchronously capture egocentric video, whole-body motion, and hand motion during task execution, without requirin...

</details>

<details>
<summary>Share</summary>

```
Hi-H2H: Human Motion Mid-Training for Data-Efficient Humanoid Learning

Learning long-horizon whole-body loco-manipulation requires diverse, temporally coherent demonstrations that are costly to collect through humanoid teleoperation.

arXiv: https://arxiv.org/abs/2612.40758

#egocentric #robotlearning
```

</details>

---

### [Allo3DLM: Video-Free Motion Captioning in the Context of Environment](https://arxiv.org/abs/2612.41351)

**Authors:** Dominik Hollidt, Christian Holz

**Published:** 2026-12-24 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.41351) | [PDF](https://arxiv.org/pdf/2612.41351)

<details>
<summary>Abstract</summary>

Understanding user motion in its environmental context is essential for wearable assistants that guide users through tasks or detect mistakes. Recognizing what a user is doing requires understanding their motion in relation to the environment to distinguish, for example, raising an arm from opening a cabinet. We introduce the task of environment-aware motion captioning using motion data situated in a pre-scanned, static 3D environment, without egocentric video at inference time. Our method Allo3DLM takes motion and a static environmental point cloud as input and answers questions about the use...

</details>

<details>
<summary>Share</summary>

```
Allo3DLM: Video-Free Motion Captioning in the Context of Environment

Understanding user motion in its environmental context is essential for wearable assistants that guide users through tasks or detect mistakes.

arXiv: https://arxiv.org/abs/2612.41351

#egocentric #robotlearning
```

</details>

---

## Vision-Language-Action Models (15)

### [WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454)

**Authors:** Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo et al. (9 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; code repo; posted in last 2 days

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

### [WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models](https://arxiv.org/abs/2612.41035)

**Authors:** Hankyeol Kim, Jinwoo Park, Woojun Lee, Jaeik Park, Pilsung Kang

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

### [MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs](https://arxiv.org/abs/2612.41128)

**Authors:** Yifan Chang, Jiangnan Shao, Xiaofeng Wang, Guosheng Zhao, Xinyu Zhou et al. (10 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

### [Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections](https://arxiv.org/abs/2612.41273)

**Authors:** Jiho Choi, Vijay Kumar BG, Sparsh Garg, Hyunjung Shim, Manmohan Chandraker et al. (6 authors)

**Published:** 2026-12-24 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

### [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](https://arxiv.org/abs/2612.40796)

**Authors:** Zikang Zhou, Chantong Wang, Hongxin Chen, Liang Zhong, Yangxin Wu et al. (24 authors)

**Published:** 2026-12-24 | **Categories:** cs.AI, cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

### [Auriga-Atom: Hierarchical Composition of Deliberative Planners and Action Models for Bimanual Manipulation](https://arxiv.org/abs/2612.40608)

**Authors:** Chengcheng Wang, Yuheng Shi, Jinjing Zhao, Yutong Wang, Siyu Xu et al. (17 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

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

## World Models (16)

### [SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation](https://arxiv.org/abs/2612.40948)

**Authors:** Wenzhi He, Yang Li

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Vision-Language-Action Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.40948) | [PDF](https://arxiv.org/pdf/2612.40948) | [Project Page](https://vpx-ecnu.github.io/SplatWorlds-web)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models and visuomotor policies have advanced robot manipulation, yet their generalization to unseen environments remains limited by the lack of environment diversity in training data. Real-world data collection is costly, while existing synthetic data generation approaches often struggle to simultaneously achieve environment diversity, visual realism, scalability, and efficiency. We introduce SplatWorlds, a generative robot data engine built on 3D Gaussian Splatting (3DGS) world model that efficiently scales visual environment diversity. Our key insight is to decou...

</details>

<details>
<summary>Share</summary>

```
SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation

Vision-language-action (VLA) models and visuomotor policies have advanced robot manipulation, yet their generalization to unseen environments remains limited by the lack of environment diversity in training data.

arXiv: https://arxiv.org/abs/2612.40948
Project page: https://vpx-ecnu.github.io/SplatWorlds-web

#worldmodels #robotics
```

</details>

---

### [Motion World Models for Robot Control](https://arxiv.org/abs/2612.41448)

**Authors:** Xiang Li, Yichi Zhang, Kanchana Ranasinghe, Ryan Burgert, Michael S. Ryoo

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.41448) | [PDF](https://arxiv.org/pdf/2612.41448) | [Project Page](https://lostxine.github.io/MWMs/)

<details>
<summary>Abstract</summary>

We introduce Motion World Models (MWMs), a framework for language-conditioned robot control that jointly predicts future RGB frames, dense pixel motion, and relative depth with RGB-only visual conditioning. MWMs adapt a pretrained image-text-to-video diffusion model into a Motion Dreamer. Given the current RGB observation and a language instruction, the Motion Dreamer predicts a video using view tiling to combine camera views and all three modalities in each frame. The predicted motion and geometry make future scene changes explicit, providing richer cues for robot control than RGB alone. Then...

</details>

<details>
<summary>Share</summary>

```
Motion World Models for Robot Control

We introduce Motion World Models (MWMs), a framework for language-conditioned robot control that jointly predicts future RGB frames, dense pixel motion, and relative depth with RGB-only visual conditioning.

arXiv: https://arxiv.org/abs/2612.41448
Project page: https://lostxine.github.io/MWMs/

#worldmodels #robotics
```

</details>

---

### [VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB](https://arxiv.org/abs/2612.40194)

**Authors:** Tianyi Yan, Zijun Wang, Dubing Chen, Jiasen Zheng, Xingtai Gui et al. (11 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.40194) | [PDF](https://arxiv.org/pdf/2612.40194) | [Project Page](https://yanty123.github.io/voxwam/)

<details>
<summary>Abstract</summary>

World-Action Models (WAMs) ground robotic manipulation in anticipating how candidate motions reshape physical workspace states. However, view-indexed video and depth predictors expend multi-billion-parameter backbones on photometric appearance or tie geometric density to camera frustums, whereas Lagrangian 3D surface-point trajectories define no state variable at fixed workspace coordinates, leaving vacated free-space clearance and newly exposed occluded structures unsupervised. We present VoxWAM, a 3D-native world-action framework operating purely from calibrated multi-view RGB, language, and...

</details>

<details>
<summary>Share</summary>

```
VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB

World-Action Models (WAMs) ground robotic manipulation in anticipating how candidate motions reshape physical workspace states.

arXiv: https://arxiv.org/abs/2612.40194
Project page: https://yanty123.github.io/voxwam/

#worldmodels #robotics
```

</details>

---

### [LS-JEPA: Learning Long Short-Term Dynamics for Fast Latent Planning](https://arxiv.org/abs/2612.40732)

**Authors:** Sihai Liu, Jiangliu Wang

**Published:** 2026-12-24 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in abstract; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.40732) | [PDF](https://arxiv.org/pdf/2612.40732) | [Code](https://github.com/danmo497/LS-JEPA)

<details>
<summary>Abstract</summary>

Joint-Embedding Predictive Architecture (JEPA) offers a promising route to model-based control by predicting future latent dynamics. Current approaches mainly adopt one-step prediction objectives, which fail to capture the long-term latent transitions for action recovery. In this work, we introduce LS-JEPA, an end-to-end latent world model that jointly learns forward and inverse dynamics across Long Short-term temporal scales. Specifically, LS-JEPA combines one-step prediction with fixed-horizon autoregressive rollout, while an endpoint-conditioned action decoder reconstructs both individual a...

</details>

<details>
<summary>Share</summary>

```
LS-JEPA: Learning Long Short-Term Dynamics for Fast Latent Planning

Joint-Embedding Predictive Architecture (JEPA) offers a promising route to model-based control by predicting future latent dynamics.

arXiv: https://arxiv.org/abs/2612.40732
Code: https://github.com/danmo497/LS-JEPA

#worldmodels #robotics
```

</details>

---

### [SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller](https://arxiv.org/abs/2612.39819)

**Authors:** Jinyi Sun, Zuxing Lu, Yangsong Zhang, Han Zhou, Kangjie Ye et al. (7 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.39819) | [PDF](https://arxiv.org/pdf/2612.39819) | [Project Page](https://rcl-robotics.github.io/ssparc-project/)

<details>
<summary>Abstract</summary>

Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key limitations: kinematic motion generators struggle to jointly support streaming and multi-track composition directly in robot space without retargeting artifacts, while whole-body controllers often degrade on unfamiliar generated compositions and...

</details>

<details>
<summary>Share</summary>

```
SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller

Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly...

arXiv: https://arxiv.org/abs/2612.39819
Project page: https://rcl-robotics.github.io/ssparc-project/

#worldmodels #robotics
```

</details>

---

### [World2Code: Rethinking the Role of Video Diffusion in Code World Models](https://arxiv.org/abs/2612.41084)

**Authors:** Xuechen Wang, Yangguang Zhang, Yanming Yang, Bingshan Hu, Wenguan Wang et al. (7 authors)

**Published:** 2026-12-24 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.41084) | [PDF](https://arxiv.org/pdf/2612.41084) | [Project Page](https://kevinwang363.github.io/World2Code/)

<details>
<summary>Abstract</summary>

Video world models leverage video diffusion models to generate dynamic and interactive virtual worlds, yet struggle to maintain persistent world states and causal consistency. Code World Models (CWMs) address these challenges through executable code and explicit 3D proxies. However, their reliance on detailed geometric proxies makes complex dynamics costly to model and often reduces video models to passive renderers. We introduce World2Code, a framework that integrates coarse-conditioned or freely generated video with inverse code world modeling to achieve both world controllability and genera...

</details>

<details>
<summary>Share</summary>

```
World2Code: Rethinking the Role of Video Diffusion in Code World Models

Video world models leverage video diffusion models to generate dynamic and interactive virtual worlds, yet struggle to maintain persistent world states and causal consistency.

arXiv: https://arxiv.org/abs/2612.41084
Project page: https://kevinwang363.github.io/World2Code/

#worldmodels #robotics
```

</details>

---

### [UniTWM: Unified Target-Centric World Modeling for Embodied Visual Tracking](https://arxiv.org/abs/2612.40159)

**Authors:** Jianan Zhang, Yitian Chen, Andrew Xu, Hailong Wang, Yanan Zhang et al. (7 authors)

**Published:** 2026-12-24 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.40159) | [PDF](https://arxiv.org/pdf/2612.40159) | [Project Page](https://zjnhfut.github.io/unitwm/)

<details>
<summary>Abstract</summary>

Language-guided embodied visual tracking requires following a designated person despite distractors, occlusions, and viewpoint changes. However, existing policies often rely on coarse target representations or external perception modules, while RGB-only prediction leaves the designated person's future spatial extent implicit. To address these limitations, we propose UniTWM, a unified target-centric world modeling framework that connects current target grounding, structured visual foresight, and tracking decisions. A unified spatiotemporal representation jointly models person segmentation, lang...

</details>

<details>
<summary>Share</summary>

```
UniTWM: Unified Target-Centric World Modeling for Embodied Visual Tracking

Language-guided embodied visual tracking requires following a designated person despite distractors, occlusions, and viewpoint changes.

arXiv: https://arxiv.org/abs/2612.40159
Project page: https://zjnhfut.github.io/unitwm/

#worldmodels #robotics
```

</details>

---

### [Applications of world models in autonomous driving](https://arxiv.org/abs/2612.40879)

**Authors:** Zhengxian Chen, Pengyi Xiao, Boqi Li, Jiwei Yang, Lechen Hu et al. (12 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.40879) | [PDF](https://arxiv.org/pdf/2612.40879)

<details>
<summary>Abstract</summary>

World models for autonomous driving predict how traffic scenes evolve and are increasingly used for data generation, representation learning, simulation and planning. The requirements for these applications vary considerably. A simulated driving sequence may provide useful training data yet offer little insight into how surrounding traffic would respond to an alternative manoeuvre. In this Review, we examine driving world models in terms of their future-state representations, rollout mechanisms and roles in the driving system. The choice between sensor observations, structured scene states and...

</details>

<details>
<summary>Share</summary>

```
Applications of world models in autonomous driving

World models for autonomous driving predict how traffic scenes evolve and are increasingly used for data generation, representation learning, simulation and planning.

arXiv: https://arxiv.org/abs/2612.40879

#worldmodels #robotics
```

</details>

---

### [Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652)

**Authors:** Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang et al. (6 authors)

**Published:** 2026-12-24 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.40652) | [PDF](https://arxiv.org/pdf/2612.40652)

<details>
<summary>Abstract</summary>

World models enable closed-loop safety testing for autonomous driving, yet many video-oriented approaches do not explicitly model endogenous multi-agent interactions and persistent driving style heterogeneity, limiting authentic interaction diversity. We propose the Diverse Interactive World Model (DIWM), which uses a Paired Recursive Architecture to concurrently evolve factual and counterfactual traffic worlds from a shared prior state. Integrating a dual-pathway spatiotemporal interaction network and a compositional style modulation and control decomposition module, DIWM maps distinct style...

</details>

<details>
<summary>Share</summary>

```
Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model

World models enable closed-loop safety testing for autonomous driving, yet many video-oriented approaches do not explicitly model endogenous multi-agent interactions and persistent driving style heterogeneity, limitin...

arXiv: https://arxiv.org/abs/2612.40652

#worldmodels #robotics
```

</details>

---

### [JASPER: Joint Action-State Prediction with Embedding Regularization](https://arxiv.org/abs/2612.40588)

**Authors:** Akash Karnatak, Abhishek Parmar, Anurag Maurya

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.40588) | [PDF](https://arxiv.org/pdf/2612.40588) | [Project Page](https://sentience.run/jasper)

<details>
<summary>Abstract</summary>

World-action models (WAMs) mostly use future prediction as a training signal and report limited benefit from imagining the future at test time. We argue that this stems from two design choices: frozen encoders, whose representations are not shaped by prediction, and action-conditioned predictors, which restrict imagination to the outcomes of candidate actions. We present JASPER, an end-to-end latent world-action model that jointly learns the encoder, an action-unconditioned future predictor, and a policy that attends to the imagined future while generating actions. We show that explicit future...

</details>

<details>
<summary>Share</summary>

```
JASPER: Joint Action-State Prediction with Embedding Regularization

World-action models (WAMs) mostly use future prediction as a training signal and report limited benefit from imagining the future at test time.

arXiv: https://arxiv.org/abs/2612.40588
Project page: https://sentience.run/jasper

#worldmodels #robotics
```

</details>

---

### [SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model](https://arxiv.org/abs/2612.41259)

**Authors:** Yuqi Chen, Sixuan Li, Qinglin He, Xueai Li, Henry Hengyuan Zhao et al. (12 authors)

**Published:** 2026-12-24 | **Categories:** cs.CL, cs.AI, cs.SI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.41259) | [PDF](https://arxiv.org/pdf/2612.41259)

<details>
<summary>Abstract</summary>

Must a large language model (LLM) reason about every individual to simulate a society accurately? We find that learning to predict individual actions can improve collective forecasts, yet accurate social simulation does not require reasoning about every individual. We introduce SocietyFold, which preserves individual interactions while adapting the scale of prediction. We train a unified social world model using Cross-Scale Social Reasoning (CSSR), a bottom-up approach that aggregates individual actions into group and population counts. During top-down inference, collective forecasts guide sel...

</details>

<details>
<summary>Share</summary>

```
SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model

Must a large language model (LLM) reason about every individual to simulate a society accurately?

arXiv: https://arxiv.org/abs/2612.41259

#worldmodels #robotics
```

</details>

---

### [Spatial World Model: Spatially Structured Latent Dynamics and Planning](https://arxiv.org/abs/2612.41156)

**Authors:** Chi-Yao Huang, Xiangrui Liu, Sangmin Jung, Aayush Atul Verma, Shlok Mohanty et al. (7 authors)

**Published:** 2026-12-24 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.41156) | [PDF](https://arxiv.org/pdf/2612.41156)

<details>
<summary>Abstract</summary>

Latent world models have emerged as a compelling approach to learning environment dynamics through reward-free representation learning. However, their latent dynamics often remain entangled and geometrically unstructured, limiting their interpretability and utility for downstream planning. In this paper, we introduce Spatial World Model (SWM), a framework for learning spatially structured latent dynamics. SWM structures the latent space through two complementary geometric properties: orthogonality and directional ordering. Orthogonality enforces mutually orthogonal latent directions, while dir...

</details>

<details>
<summary>Share</summary>

```
Spatial World Model: Spatially Structured Latent Dynamics and Planning

Latent world models have emerged as a compelling approach to learning environment dynamics through reward-free representation learning.

arXiv: https://arxiv.org/abs/2612.41156

#worldmodels #robotics
```

</details>

---

### [PhysBarrier-WM: Division-Free Polytope Control Barriers, Stateless Antithetic Dithering, and Structure-Preserving Online World Models](https://arxiv.org/abs/2612.41052)

**Authors:** Lngel Kyo

**Published:** 2026-12-24 | **Categories:** cs.LG, cs.RO, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.41052) | [PDF](https://arxiv.org/pdf/2612.41052)

<details>
<summary>Abstract</summary>

GPU-parallel controllers for contact-rich manipulation face three coupled failure modes. Planners exploit deterministic 4-bit quantization staircases to hallucinate reward. QP filters stall under divisions and warp divergence. Meanwhile, fixed-model barrier shields lock up when contact wrenches shift. We present PhysBarrier-WM, a three-layer control and safety-shield architecture. Stateless subtractive antithetic dithering removes 4-bit bias without mutable RNG state. A division-free Primal-KKT polytope discrete control barrier filter (DCBF) runs in one Triton kernel with zero divisions and ze...

</details>

<details>
<summary>Share</summary>

```
PhysBarrier-WM: Division-Free Polytope Control Barriers, Stateless Antithetic Dithering, and Structure-Preserving Online World Models

GPU-parallel controllers for contact-rich manipulation face three coupled failure modes.

arXiv: https://arxiv.org/abs/2612.41052

#worldmodels #robotics
```

</details>

---

### [ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents](https://arxiv.org/abs/2612.41074)

**Authors:** Bohao Liao, Boyu Deng, Qipeng Song, Jin Cao, Jieling Wang et al. (6 authors)

**Published:** 2026-12-24 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.41074) | [PDF](https://arxiv.org/pdf/2612.41074)

<details>
<summary>Abstract</summary>

Embodied agents follow natural language instructions by repeatedly observing and acting on their surroundings. External messages can distort an agent's interpretation of its task, and each action changes what the agent sees and does next. Existing safeguards often overlook the distinct relationships among modalities that determine each risk. Predictions based on fixed action sequences also miss how agents respond to future observations. We introduce ForeGuard, a task-grounded framework for predictive multimodal safety. ForeGuard combines two complementary views of text, action-conditioned spat...

</details>

<details>
<summary>Share</summary>

```
ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents

Embodied agents follow natural language instructions by repeatedly observing and acting on their surroundings.

arXiv: https://arxiv.org/abs/2612.41074

#worldmodels #robotics
```

</details>

---

### [WorldPACE: Physically Aligned Post-Training for Reliable World Modeling](https://arxiv.org/abs/2612.40834)

**Authors:** Yuquan Xue, Chuanrui Zhang, Zhiliang Zhu, Zhirui Fang, Jinwei Liu et al. (7 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.40834) | [PDF](https://arxiv.org/pdf/2612.40834)

<details>
<summary>Abstract</summary>

World models are rapidly emerging as a foundation for embodied intelligence, enabling candidate robot behaviors to be simulated and evaluated. However, perceptually realistic prediction do not guarantee physically fidelity: current models frequently hallucinate contact dynamics, object state transitions, and task execution boundaries. Existing methods provide limited supervision of how real dynamics evolve and insufficiently constrain physical consistency. Therefore, we present WorldPACE, a post-training framework for reliable world models to align future prediction with consistent and physica...

</details>

<details>
<summary>Share</summary>

```
WorldPACE: Physically Aligned Post-Training for Reliable World Modeling

World models are rapidly emerging as a foundation for embodied intelligence, enabling candidate robot behaviors to be simulated and evaluated.

arXiv: https://arxiv.org/abs/2612.40834

#worldmodels #robotics
```

</details>

---

### [PNEO: Pairwise Neural Energy Operators for Scalable Collision Dynamics of 3D Deformable Objects](https://arxiv.org/abs/2612.40383)

**Authors:** Yixiong Jing, Ziyang Sun, Qizhen Ying, Guangming Wang, Brian Sheil

**Published:** 2026-12-24 | **Categories:** cs.GR, cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.40383) | [PDF](https://arxiv.org/pdf/2612.40383)

<details>
<summary>Abstract</summary>

Accurate prediction of 3D deformable-object collision dynamics is important for robotic interaction, world model, and a broad range of engineering simulation problems. Numerical methods are accurate but become increasingly inefficient as the number of interacting objects grows. Learning-based simulators predict faster, but typically require training on large multi-object scenes to scale up, limiting generalisation to unseen object counts. We introduce the Pairwise Neural Energy Operator (PNEO), which learns collision dynamics from two-object interactions and composes the same learned interacti...

</details>

<details>
<summary>Share</summary>

```
PNEO: Pairwise Neural Energy Operators for Scalable Collision Dynamics of 3D Deformable Objects

Accurate prediction of 3D deformable-object collision dynamics is important for robotic interaction, world model, and a broad range of engineering simulation problems.

arXiv: https://arxiv.org/abs/2612.40383

#worldmodels #robotics
```

</details>

---
