# World Models

Papers on world models for robotics, video prediction, interactive simulation, and planning.

**Last updated:** 2026-12-24 21:02 UTC

**Papers shown:** 124 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [IC$^2$: Imagine-Compare-Correct Planning with World Models for Aerial Image-Goal Navigation](https://arxiv.org/abs/2612.38689)

**Authors:** Hong Hong, Feiyu Liao, Haitao Wang, Guowei Zou, Yukun Qian et al. (6 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★★

**Why surfaced:** "world model" in title; project page; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.38689) | [PDF](https://arxiv.org/pdf/2612.38689) | [Project Page](https://honghongres.github.io/ic2/) | [Code](https://github.com/honghongdev/ic2)

<details>
<summary>Abstract</summary>

Aerial image-goal navigation requires a drone to fly to the location where a single goal image was taken. Existing world-model-based methods imagine the future views of many candidate trajectories, score each one against the goal image, and select the best. However, this score compresses the visual discrepancy between the imagined view and the goal image into a scalar, discarding the direction in which the trajectory should be corrected. As a result, these methods must evaluate many candidates to compensate, which leads to heavy computation and high planning latency. To address this limitation...

</details>

<details>
<summary>Share</summary>

```
IC$^2$: Imagine-Compare-Correct Planning with World Models for Aerial Image-Goal Navigation

Aerial image-goal navigation requires a drone to fly to the location where a single goal image was taken.

arXiv: https://arxiv.org/abs/2612.38689
Project page: https://honghongres.github.io/ic2/
Code: https://github.com/honghongdev/ic2

#worldmodels #robotics
```

</details>

---

### [When World Models Stall: Execution-Conditioned Planning in Latent Space](https://arxiv.org/abs/2612.37206)

**Authors:** Chen Lin, Hongwei Wang, Yiyang Tu, Jiacheng Zhou, Shuangkang Fang et al. (6 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★★★

**Why surfaced:** "world model" in title; project page; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.37206) | [PDF](https://arxiv.org/pdf/2612.37206) | [Project Page](https://ecp-jepa.github.io/) | [Code](https://github.com/Celveen/ECP-JEPA)

<details>
<summary>Abstract</summary>

Latent world models can plan directly from image goals, yet their objective remains Markovian and memoryless: it measures only the predicted distance to the goal and keeps no record of what the controller has already tried. When model mismatch, non-convex latent geometry, or multi-branch scale asymmetries prevent a plan from making progress, replanning from nearly the same state minimizes the same cost and reproduces the failed actions, trapping the active controller in a closed-loop limit cycle we call a stall. We propose Execution-Conditioned Planning (ECP), a framework that turns an episode...

</details>

<details>
<summary>Share</summary>

```
When World Models Stall: Execution-Conditioned Planning in Latent Space

Latent world models can plan directly from image goals, yet their objective remains Markovian and memoryless: it measures only the predicted distance to the goal and keeps no record of what the controller has already...

arXiv: https://arxiv.org/abs/2612.37206
Project page: https://ecp-jepa.github.io/
Code: https://github.com/Celveen/ECP-JEPA

#worldmodels #robotics
```

</details>

---

### [MV-JEPA: A World Model for Planning across Observation Conditions](https://arxiv.org/abs/2612.39254)

**Authors:** Kaibo Xiang, Qingfeng Liu

**Published:** 2026-12-23 | **Categories:** cs.LG, cs.AI, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.39254) | [PDF](https://arxiv.org/pdf/2612.39254) | [Code](https://github.com/Qingfeng-Liu/MV-JEPA)

<details>
<summary>Abstract</summary>

Goal-conditioned planning can fail when the current observation and the goal image differ in camera pose or background, even if the world model has encountered both observation conditions during training. We propose the Multi-View Joint-Embedding Predictive Architecture (MV-JEPA), a latent world model for planning across observation conditions. The key idea is cross-view prediction. Given synchronized views of a trajectory, MV-JEPA makes a single action-conditioned prediction per view at each time step and matches it to the latent representations of the next world state across all views. We sh...

</details>

<details>
<summary>Share</summary>

```
MV-JEPA: A World Model for Planning across Observation Conditions

Goal-conditioned planning can fail when the current observation and the goal image differ in camera pose or background, even if the world model has encountered both observation conditions during training.

arXiv: https://arxiv.org/abs/2612.39254
Code: https://github.com/Qingfeng-Liu/MV-JEPA

#worldmodels #robotics
```

</details>

---

### [ERP-JEPA: A Latent World Model for Planning in Enterprise Software](https://arxiv.org/abs/2612.38630)

**Authors:** Ayush Adarsh, Harshit Samrat, Abhay Shukla, Shivam Kumar, Devyesh Tandon et al. (6 authors)

**Published:** 2026-12-23 | **Categories:** cs.AI, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.38630) | [PDF](https://arxiv.org/pdf/2612.38630) | [Code](https://github.com/RuntimeAgentlabs/ERP-JEPA)

<details>
<summary>Abstract</summary>

Enterprise resource planning (ERP) software hides most of its state: one click can change the visible form while also moving stock or posting ledger entries in the database, so a world model of ERP software must predict both the next page and the hidden business state. We present ERP-JEPA, an action-conditioned joint-embedding world model that predicts learned latents of the next page and of the database, without generating text. We also release ERP-200k, 218,509 ERPNext transitions recorded with the database before and after every action in a self-hosted deployment with synthetic records; to...

</details>

<details>
<summary>Share</summary>

```
ERP-JEPA: A Latent World Model for Planning in Enterprise Software

Enterprise resource planning (ERP) software hides most of its state: one click can change the visible form while also moving stock or posting ledger entries in the database, so a world model of ERP software must predi...

arXiv: https://arxiv.org/abs/2612.38630
Code: https://github.com/RuntimeAgentlabs/ERP-JEPA

#worldmodels #robotics
```

</details>

---

### [DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models](https://arxiv.org/abs/2612.39173)

**Authors:** Haobo Li, Yanhong Zeng, Zeyu Lou, ZePeng Lin, Haoran Qian et al. (8 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.39173) | [PDF](https://arxiv.org/pdf/2612.39173) | [Code](https://github.com/robbyant-research/DreamTamer)

<details>
<summary>Abstract</summary>

Action-conditioned world models (ACWMs) predict future observations from past frames and robot actions, and are increasingly used in place of real-world interaction for policy learning, planning, and evaluation. In these settings, a prediction is useful only if it faithfully reflects the consequences of the given actions. We observe that pretrained ACWMs frequently violate this requirement: under identical observations and actions, changing only the sampling seed can alter the predicted interaction outcome. By branching the denoising trajectory, we find that this variation originates mainly in...

</details>

<details>
<summary>Share</summary>

```
DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models

Action-conditioned world models (ACWMs) predict future observations from past frames and robot actions, and are increasingly used in place of real-world interaction for policy learning, planning, and evaluation.

arXiv: https://arxiv.org/abs/2612.39173
Code: https://github.com/robbyant-research/DreamTamer

#worldmodels #robotics
```

</details>

---

### [WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model](https://arxiv.org/abs/2612.38306)

**Authors:** Guangyang Wu, Zhibin Qin, Wenting Luan, Xiufeng Song, Wenzhen Li et al. (8 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.38306) | [PDF](https://arxiv.org/pdf/2612.38306) | [Project Page](https://wuro-ai.github.io/WorldRUA/)

<details>
<summary>Abstract</summary>

Robot-use agents let an off-the-shelf language-model agent operate a robot through software, with no robot data and no training. A coding agent, however, owes much of its competence to its environment: a repository keeps what it has learned, and tests check a change before it ships. A robot's world offers neither and has no undo, so robot-use agents learn by trial and error on the robot and largely relearn in every task. We argue that the agent should grow its own world model while it acts, and present WorldRUA, which rehearses every program in this model and runs on the robot only the steps t...

</details>

<details>
<summary>Share</summary>

```
WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model

Robot-use agents let an off-the-shelf language-model agent operate a robot through software, with no robot data and no training.

arXiv: https://arxiv.org/abs/2612.38306
Project page: https://wuro-ai.github.io/WorldRUA/

#worldmodels #robotics
```

</details>

---

### [Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction](https://arxiv.org/abs/2612.28983)

**Authors:** Shilong Zou, Qinghua Xing, Guoze Sun, Shilin Zhang, Zeyuan Ding et al. (17 authors)

**Published:** 2026-12-17 (updated 2026-12-23) | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.28983) | [PDF](https://arxiv.org/pdf/2612.28983) | [Project Page](https://zoushilong1024.github.io/Pelican-Sim2.0/)

<details>
<summary>Abstract</summary>

Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly. Generative world models offer a complementary route to scalable interaction, but extending them from localized manipulation to open-world settings requires composable control, learning from heterogeneous supervision, and persistent scene context. We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigatio...

</details>

<details>
<summary>Share</summary>

```
Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction

Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly.

arXiv: https://arxiv.org/abs/2612.28983
Project page: https://zoushilong1024.github.io/Pelican-Sim2.0/

#worldmodels #robotics
```

</details>

---

### [VoxWM: A Self-Evolving Voxel World Model](https://arxiv.org/abs/2612.37697)

**Authors:** Xingjian Tian, Zhehan Tan, Hongyi Chen, Guohuan Xie, Haoqin Zhang et al. (6 authors)

**Published:** 2026-12-22 | **Categories:** cs.CV, cs.AI, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.37697) | [PDF](https://arxiv.org/pdf/2612.37697) | [Project Page](https://mengmaor.github.io/VoxWM/)

<details>
<summary>Abstract</summary>

Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines entangle memory, physics, and appearance inside bounded rollouts. We introduce VoxWM (Self-Evolving Voxel World Model), a decoupled paradigm centered on an unbounded, explicit Global Voxel Map as the sole cross-module and cross-frame state interface. Deterministic external storage handles spatial addressing and user interaction exactly, while independent neural operators--communicating strictly via di...

</details>

<details>
<summary>Share</summary>

```
VoxWM: A Self-Evolving Voxel World Model

Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines entangle memory, phys...

arXiv: https://arxiv.org/abs/2612.37697
Project page: https://mengmaor.github.io/VoxWM/

#worldmodels #robotics
```

</details>

---

### [TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models](https://arxiv.org/abs/2612.35525)

**Authors:** Yufeng Yuan, Shuaiting Li, Jiahao Wang, Jingye Chen, Qiuyu Wang et al. (9 authors)

**Published:** 2026-12-21 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.35525) | [PDF](https://arxiv.org/pdf/2612.35525) | [Project Page](https://felixyuan-yf.github.io/TRACER/) | [Code](https://github.com/FelixYuan-YF/TRACER)

<details>
<summary>Abstract</summary>

Causal world models enable interactive video generation under camera and action control, yet their Diffusion Transformer (DiT) backbones incur prohibitive memory footprints and strict latency bottlenecks. While weight-activation quantization effectively alleviates both costs in bi-directional video diffusion models, directly applying it to causal world models causes severe visual degradation over long-horizon rollouts. We trace this temporal drift to causal context propagation: key/value (K/V) projections commit each video chunk into the KV cache once, which is then repeatedly queried by subse...

</details>

<details>
<summary>Share</summary>

```
TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models

Causal world models enable interactive video generation under camera and action control, yet their Diffusion Transformer (DiT) backbones incur prohibitive memory footprints and strict latency bottlenecks.

arXiv: https://arxiv.org/abs/2612.35525
Project page: https://felixyuan-yf.github.io/TRACER/
Code: https://github.com/FelixYuan-YF/TRACER

#worldmodels #robotics
```

</details>

---

### [Rethinking World Models: Turning Intermediate Results into Premises](https://arxiv.org/abs/2612.35533)

**Authors:** Mohan Liu

**Published:** 2026-12-20 | **Categories:** cs.LG, cs.NE | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.35533) | [PDF](https://arxiv.org/pdf/2612.35533) | [Project Page](https://3800656636.github.io/rethinking-world-models/) | [Code](https://github.com/3800656636/rethinking-world-models)

<details>
<summary>Abstract</summary>

We ask how a neural network should organize its computation, and use this question to examine the design of world models. We propose an ideal state machine that can discover and evaluate intermediate propositions or representations on its own. We then train a neural network to approximate this machine directly. With about one tenth as many parameters as LeWM (1.8M versus 18M) and just one epoch of training, our model improves mean success on the generalization sets of four visual control tasks by 16.25 percentage points. Fitting the state machine to LeWM's representations also substantially im...

</details>

<details>
<summary>Share</summary>

```
Rethinking World Models: Turning Intermediate Results into Premises

We ask how a neural network should organize its computation, and use this question to examine the design of world models.

arXiv: https://arxiv.org/abs/2612.35533
Project page: https://3800656636.github.io/rethinking-world-models/
Code: https://github.com/3800656636/rethinking-world-models

#worldmodels #robotics
```

</details>

---

### [RoboForcing: Streaming Action-Conditioned World Models across Embodiments](https://arxiv.org/abs/2612.28590)

**Authors:** Runjia Qian, Yunhan Zhou, Fan Wu, Jiaxing Li, Fan Xie et al. (23 authors)

**Published:** 2026-12-17 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page; robotics / embodied focus

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.28590) | [PDF](https://arxiv.org/pdf/2612.28590) | [Project Page](https://unia0735.github.io/roboforcing)

<details>
<summary>Abstract</summary>

Action-conditioned video world models offer a promising approach to simulating physical interactions for embodied AI. To support applications such as policy learning, evaluation, and planning, these models need to learn from diverse sources of physical interactions, faithfully follow commanded actions, and efficiently generate future observations. However, learning from diverse sources is challenging due to differences in their action spaces and camera configurations. We propose RoboForcing, a streaming action-conditioned video world model trained jointly on human and robot interaction videos....

</details>

<details>
<summary>Share</summary>

```
RoboForcing: Streaming Action-Conditioned World Models across Embodiments

Action-conditioned video world models offer a promising approach to simulating physical interactions for embodied AI.

arXiv: https://arxiv.org/abs/2612.28590
Project page: https://unia0735.github.io/roboforcing

#worldmodels #robotics
```

</details>

---

### [WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](https://arxiv.org/abs/2612.29238)

**Authors:** Juanxi Tian, Jiadong Hou, Xin Lin, Baiang Li, Boxue Yang et al. (17 authors)

**Published:** 2026-12-17 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in abstract; 2 distinct keyword hits; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29238) | [PDF](https://arxiv.org/pdf/2612.29238) | [Project Page](https://openenvision.org/WorldAtlas) | [Code](https://github.com/OpenEnvision/WorldAtlas)

<details>
<summary>Abstract</summary>

World generation aims to synthesize persistent worlds whose states endure across viewpoints and time, evolve under physically plausible dynamics, and respond faithfully to camera and action control. Yet video synthesis, camera-conditioned video generation, explicit 3D and 4D generation, and interactive world models are evaluated with different tasks, interfaces, and metrics, obscuring whether visual quality reflects a consistent world. We present WorldAtlas, a unified benchmark with 5,000 core image-conditioned world specifications, 960 duration-specific memory inputs, and 4,961 evaluator-side...

</details>

<details>
<summary>Share</summary>

```
WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence

World generation aims to synthesize persistent worlds whose states endure across viewpoints and time, evolve under physically plausible dynamics, and respond faithfully to camera and action control.

arXiv: https://arxiv.org/abs/2612.29238
Project page: https://openenvision.org/WorldAtlas
Code: https://github.com/OpenEnvision/WorldAtlas

#worldmodels #robotics
```

</details>

---

### [FastWhirl: Accelerating and Stabilizing Policy Learning for In-Hand Manipulation](https://arxiv.org/abs/2612.39492)

**Authors:** Jiaju Yin, Ke Zhang, Jie Tan, Lixin Xu, Renjing Xu

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.39492) | [PDF](https://arxiv.org/pdf/2612.39492) | [Project Page](https://fastwhirl.github.io/)

<details>
<summary>Abstract</summary>

Dexterous in-hand manipulation policies enable robots to reorient objects without setting them down, a skill needed in everyday tasks such as flipping a pencil to use its eraser. Many existing methods rely on model-free reinforcement learning, but training a policy this way can take hours even for a single object. We present FastWhirl, a pipeline for fast and stable policy learning that uses a differentiable hand-object world model to trace how finger commands affect object motion over several steps. Rapid changes in contact can cause gradients to explode, so we recompute finger positions and...

</details>

<details>
<summary>Share</summary>

```
FastWhirl: Accelerating and Stabilizing Policy Learning for In-Hand Manipulation

Dexterous in-hand manipulation policies enable robots to reorient objects without setting them down, a skill needed in everyday tasks such as flipping a pencil to use its eraser.

arXiv: https://arxiv.org/abs/2612.39492
Project page: https://fastwhirl.github.io/

#worldmodels #robotics
```

</details>

---

### [Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video](https://arxiv.org/abs/2612.37691)

**Authors:** Hojune Kim, Vishal Subbiah, Kota Kondo, Evonne Johnson, Timothy Chen et al. (6 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.37691) | [PDF](https://arxiv.org/pdf/2612.37691) | [Project Page](https://hojjunekim.github.io/kit)

<details>
<summary>Abstract</summary>

Recording human demonstrations for every new humanoid loco-manipulation task is costly. A video model can instead generate one from an image and an instruction. Errors in 3D reconstruction and retargeting can shift the hands away from the demonstrated contacts, leaving the policy to rediscover how to grasp each object. We present Keep-In-Touch (KIT), which represents when and where the body contacts objects and the floor in a generated demonstration. The same contacts guide 3D human reconstruction, retargeting to a humanoid with dexterous hands, and policy learning through a differentiable wor...

</details>

<details>
<summary>Share</summary>

```
Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video

Recording human demonstrations for every new humanoid loco-manipulation task is costly.

arXiv: https://arxiv.org/abs/2612.37691
Project page: https://hojjunekim.github.io/kit

#worldmodels #robotics
```

</details>

---

### [Mira-Action: Canonical Visual Action Maps for Robotic World Models](https://arxiv.org/abs/2612.36781)

**Authors:** Zeyuan He, Tianjia Liu, Yang-Tian Sun, Zehuan Huang, Rui Wang et al. (8 authors)

**Published:** 2026-12-22 (updated 2026-12-23) | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.36781) | [PDF](https://arxiv.org/pdf/2612.36781) | [Project Page](https://vast-eden.ai/?p=mira-action)

<details>
<summary>Abstract</summary>

Pretrained video diffusion models provide rich priors over motion and interaction, but low-dimensional, embodiment-specific robot commands lack direct alignment with their visual representations. We introduce Mira-Action, a visual action representation that expresses robot motion as sequences of pixel-aligned canonical coordinate maps (CCMs). Each valid robot pixel stores the normalized coordinates of its corresponding surface point in a fixed reference pose, providing consistent surface encoding across time and views independently of texture and illumination. Mira-Action serves as both a cond...

</details>

<details>
<summary>Share</summary>

```
Mira-Action: Canonical Visual Action Maps for Robotic World Models

Pretrained video diffusion models provide rich priors over motion and interaction, but low-dimensional, embodiment-specific robot commands lack direct alignment with their visual representations.

arXiv: https://arxiv.org/abs/2612.36781
Project page: https://vast-eden.ai/?p=mira-action

#worldmodels #robotics
```

</details>

---

### [SlotWorld: A Fast Object-Centric World Model for Robot Learning](https://arxiv.org/abs/2612.32619)

**Authors:** Liangguang Zhou, Charles Cheng Ji, Tianxing Zhou, Lerrel Pinto, Nicklas Hansen et al. (6 authors)

**Published:** 2026-12-19 | **Categories:** cs.LG, cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.32619) | [PDF](https://arxiv.org/pdf/2612.32619) | [Project Page](https://slotworld.github.io/)

<details>
<summary>Abstract</summary>

World models let robots plan and learn policies without costly trials on real hardware. Existing world models typically learn dynamics on top of a frozen visual representation that was never trained to be predictable, and are either too slow for policy learning or inaccurate over long horizons. We present SlotWorld, a world model that represents every frame with a few object slots and learns them jointly with their action-conditioned dynamics, predicting hundreds of steps from a single frame. This small object-centric state makes its rollouts up to two orders of magnitude faster than prior wor...

</details>

<details>
<summary>Share</summary>

```
SlotWorld: A Fast Object-Centric World Model for Robot Learning

World models let robots plan and learn policies without costly trials on real hardware.

arXiv: https://arxiv.org/abs/2612.32619
Project page: https://slotworld.github.io/

#worldmodels #robotics
```

</details>

---

### [DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies](https://arxiv.org/abs/2612.29367)

**Authors:** Shuhong Zheng, Sushant Veer, Thomas Tian, Han Qi, Yulong Cao et al. (11 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29367) | [PDF](https://arxiv.org/pdf/2612.29367) | [Project Page](https://zsh2000.github.io/dangerworld/)

<details>
<summary>Abstract</summary>

World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation. However, current world models are predominantly trained on safe driving clips and are therefore biased towards generating nominally safe future rollouts, even when the observed driving history indicates unsafe behavior in safety-critical scenarios. To address this, we present DangerWorld, a controllable safety-critical world model that can generate safe and unsafe driving futures conditioned on visual history, ego meta-action, and a desired safety label. Specifically, we first adapt a...

</details>

<details>
<summary>Share</summary>

```
DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies

World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation.

arXiv: https://arxiv.org/abs/2612.29367
Project page: https://zsh2000.github.io/dangerworld/

#worldmodels #robotics
```

</details>

---

### [DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network](https://arxiv.org/abs/2612.29191)

**Authors:** Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29191) | [PDF](https://arxiv.org/pdf/2612.29191) | [Project Page](https://jaibardhan.com/dualwm/)

<details>
<summary>Abstract</summary>

Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video. Video diffusion world models generate video, but need tens of denoising steps per prediction, too many for a planner that compares thousands of candidates. We show that one network can be both a feature-space world model, for planning, and a video world model, for generation. First, we introduce DualWM, a video diffusion world model that also predicts the features of a vision foundation model (DINOv2) in its first denoising step, from the past frames and the candidate...

</details>

<details>
<summary>Share</summary>

```
DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network

Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video.

arXiv: https://arxiv.org/abs/2612.29191
Project page: https://jaibardhan.com/dualwm/

#worldmodels #robotics
```

</details>

---

### [A$^2$-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models](https://arxiv.org/abs/2612.28528)

**Authors:** Jin Li, Yijun Shen, Mingxi Huang, Boyao Yang, Jingheng Ma et al. (8 authors)

**Published:** 2026-12-17 | **Categories:** cs.LG, cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.28528) | [PDF](https://arxiv.org/pdf/2612.28528) | [Project Page](https://jinnnn.dev/a2-jepa/)

<details>
<summary>Abstract</summary>

Joint-embedding predictive architecture (JEPA) world models have proven effective for goal-conditioned planning in latent space. However, they are often trained on expert demonstrations, limiting their ability to generalize to goals beyond expert trajectories. Most existing methods improve the planner or the model, but leave this data limitation unaddressed. We argue that expert-trained models learn continuation rather than consequences, because the expert's action is almost entirely determined by the state. We propose A$^2$-JEPA, a framework that combines action excitation with action inferen...

</details>

<details>
<summary>Share</summary>

```
A$^2$-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models

Joint-embedding predictive architecture (JEPA) world models have proven effective for goal-conditioned planning in latent space.

arXiv: https://arxiv.org/abs/2612.28528
Project page: https://jinnnn.dev/a2-jepa/

#worldmodels #robotics
```

</details>

---

### [EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations](https://arxiv.org/abs/2612.37754)

**Authors:** Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha et al. (8 authors)

**Published:** 2026-12-22 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.37754) | [PDF](https://arxiv.org/pdf/2612.37754) | [Project Page](https://kyungwoncho.github.io/EgoUniVerse/)

<details>
<summary>Abstract</summary>

In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion. We present EgoUniVerse, a unified egocentric world model that jointly models video, metric head-camera trajectory, and gravity-aligned full-body motion. A single model handles three tasks: it generates all three signals from only a first frame and a text prompt, recovers camera and body motion from a video alone, and synthesizes video that follows a given camera and body motion. Our key idea is to represent camera and body pose as v...

</details>

<details>
<summary>Share</summary>

```
EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations

In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion.

arXiv: https://arxiv.org/abs/2612.37754
Project page: https://kyungwoncho.github.io/EgoUniVerse/

#worldmodels #robotics
```

</details>

---

### [Learning a Spatial Memory Codec for Video World Models](https://arxiv.org/abs/2612.36761)

**Authors:** Maksym Aslianskyi, Kfir Aberman, Chaim Baskin, Or Patashnik

**Published:** 2026-12-22 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.36761) | [PDF](https://arxiv.org/pdf/2612.36761) | [Project Page](https://aslyansky-m.github.io/spatial-memory-codec/)

<details>
<summary>Abstract</summary>

Generative video world models are emerging as a foundation for interactive agents, simulators, and creative tools that synthesize visual trajectories through spatial environments. Scaling such models to long trajectories requires more than local temporal coherence: when a place is revisited, the model must recover visual information from much earlier observations. Since keeping all observations in the model's context is not scalable, the model needs a long-term memory that preserves useful visual information while keeping storage compact and retrieval efficient. Existing approaches summarize h...

</details>

<details>
<summary>Share</summary>

```
Learning a Spatial Memory Codec for Video World Models

Generative video world models are emerging as a foundation for interactive agents, simulators, and creative tools that synthesize visual trajectories through spatial environments.

arXiv: https://arxiv.org/abs/2612.36761
Project page: https://aslyansky-m.github.io/spatial-memory-codec/

#worldmodels #robotics
```

</details>

---

### [Does One Prompt Represent a Physical Scenario? Physics Evaluation through Prompt Sets](https://arxiv.org/abs/2612.36424)

**Authors:** Jun Dai

**Published:** 2026-12-22 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.36424) | [PDF](https://arxiv.org/pdf/2612.36424) | [Project Page](https://jundai.me/Phys-Under-Video-Gen/)

<details>
<summary>Abstract</summary>

Evaluating whether video generation models understand the physical world is essential, since physical understanding is a prerequisite for their use as world models. Existing physics benchmarks generate a video from a text prompt describing a physical scenario and score its physical plausibility. However, each scenario is represented by a single prompt, although it can be described in many semantically and physically equivalent ways. We show that this single-prompt design makes the evaluation sensitive to the choice of prompt. Using a large language model, we rewrite benchmark prompts while pre...

</details>

<details>
<summary>Share</summary>

```
Does One Prompt Represent a Physical Scenario? Physics Evaluation through Prompt Sets

Evaluating whether video generation models understand the physical world is essential, since physical understanding is a prerequisite for their use as world models.

arXiv: https://arxiv.org/abs/2612.36424
Project page: https://jundai.me/Phys-Under-Video-Gen/

#worldmodels #robotics
```

</details>

---

### [JEPath: a world model for first-person navigation](https://arxiv.org/abs/2612.29746)

**Authors:** Lounes Meddahi, Elias Ramzi, Yuan Yin, Olivier Sigaud, Nicolas Thome

**Published:** 2026-12-17 | **Categories:** cs.CV, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29746) | [PDF](https://arxiv.org/pdf/2612.29746) | [Code](https://github.com/LounesMD/JEPath)

<details>
<summary>Abstract</summary>

JEPA world models combined with test-time trajectory optimization have recently achieved strong results on tasks conditioned on a single goal image. However, most of these results assume fully observable environments, and their adaptation to first-person navigation raises specific challenges. In this study, we introduce PADoom, a benchmark built on ViZDoom where the same environments and trajectories can be observed either from a fully observable top-down view or from a first-person view. We show that perceptual aliasing, where different locations produce nearly identical observations, require...

</details>

<details>
<summary>Share</summary>

```
JEPath: a world model for first-person navigation

JEPA world models combined with test-time trajectory optimization have recently achieved strong results on tasks conditioned on a single goal image.

arXiv: https://arxiv.org/abs/2612.29746
Code: https://github.com/LounesMD/JEPath

#worldmodels #robotics
```

</details>

---

### [A JEPA World Model at Two Bits per Weight: Leech Lattice Codes Compound Slower and Plan Better than Scalar GPTQ](https://arxiv.org/abs/2612.29741)

**Authors:** Pier-Jean Malandrino

**Published:** 2026-12-17 | **Categories:** cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29741) | [PDF](https://arxiv.org/pdf/2612.29741) | [Code](https://github.com/pjmalandrino/llvq-tetra)

<details>
<summary>Abstract</summary>

A world model that plans feeds its own predictions back into itself, so a quantization error made at one step is carried into the next. We quantize the 96 weight matrices of LeWM, an 18-million-parameter JEPA world model, to about 2 bits per weight with three codes of the same rate: scalar GPTQ, and two codes built on the Leech lattice. Before any correction, we estimate that the scalar error grows 1.57 times more than the Leech error over a 5-step rollout, once we adjust for the error on the first step (95% interval 1.22 to 2.09). A per-row scale correction trained on the rollout brings the t...

</details>

<details>
<summary>Share</summary>

```
A JEPA World Model at Two Bits per Weight: Leech Lattice Codes Compound Slower and Plan Better than Scalar GPTQ

A world model that plans feeds its own predictions back into itself, so a quantization error made at one step is carried into the next.

arXiv: https://arxiv.org/abs/2612.29741
Code: https://github.com/pjmalandrino/llvq-tetra

#worldmodels #robotics
```

</details>

---

### [Control-Aware Tokenization for Video World Models of Physical Interaction](https://arxiv.org/abs/2612.28335)

**Authors:** Haotian Xue, Lama Moukheiber, Yongxin Chen

**Published:** 2026-12-17 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.28335) | [PDF](https://arxiv.org/pdf/2612.28335) | [Project Page](https://xavihart.github.io/CAT/)

<details>
<summary>Abstract</summary>

Latent video world models typically rely on a frozen image autoencoder pretrained solely for per-frame pixel reconstruction. Yet a latent space optimized to compress static appearance does not automatically make future states easy to forecast under control inputs. We introduce Control-Aware Tokenization (CAT), a dynamics-aware tokenizer adaptation recipe tailored to each subcategory of physical dynamics. Before training the world model, CAT fine-tunes the autoencoder with an action-conditioned latent prediction loss (backpropagating into the encoder through both input and target frames) alongs...

</details>

<details>
<summary>Share</summary>

```
Control-Aware Tokenization for Video World Models of Physical Interaction

Latent video world models typically rely on a frozen image autoencoder pretrained solely for per-frame pixel reconstruction.

arXiv: https://arxiv.org/abs/2612.28335
Project page: https://xavihart.github.io/CAT/

#worldmodels #robotics
```

</details>

---

### [Pose-JEPA: Learning Pose-Grounded Representation for Latent World Models](https://arxiv.org/abs/2612.27869)

**Authors:** Kenta Ito, Hideo Saito, Masashi Hatano

**Published:** 2026-12-17 (updated 2026-12-18) | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.27869) | [PDF](https://arxiv.org/pdf/2612.27869) | [Project Page](https://kentaito321.github.io/project/pose-jepa/)

<details>
<summary>Abstract</summary>

Learning-based 3D vision has made significant progress in both camera pose estimation and novel view synthesis. While pose estimation infers the camera motion between observed views, novel view synthesis generates images from a given camera pose. Bridging these directions requires a representation that is both grounded in pose and predictive of unseen appearance. We propose Pose-JEPA, a camera-pose-conditioned latent world model that unifies relative camera pose estimation and novel view prediction. Given a context image and a relative 6-DoF camera pose, Pose-JEPA predicts the latent represent...

</details>

<details>
<summary>Share</summary>

```
Pose-JEPA: Learning Pose-Grounded Representation for Latent World Models

Learning-based 3D vision has made significant progress in both camera pose estimation and novel view synthesis.

arXiv: https://arxiv.org/abs/2612.27869
Project page: https://kentaito321.github.io/project/pose-jepa/

#worldmodels #robotics
```

</details>

---

### [Predicting What Matters: Calibrated Action Risk for Accepting Latent Forecasts in Dynamic Robot Manipulation](https://arxiv.org/abs/2612.38688)

**Authors:** Rafael Miguel Andrade Costa, Isidora Paz Valenzuela Mella, Arnav Prithvi Chatterjee, Beatriz Leonor Figueiredo Matos, Jason Scott et al. (7 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.38688) | [PDF](https://arxiv.org/pdf/2612.38688)

<details>
<summary>Abstract</summary>

A robot that grasps a moving object must act on where the object will be when the gripper arrives, not where the camera last saw it. A recent latent world model for vision-language-action (VLA) policies forecasts the visual tokens that a frozen policy consumes and stops forecasting further ahead when the variance across sampled forecasts crosses a threshold. This variance weights every token equally, whereas the policy's action depends on some tokens far more than on others, so a low-variance forecast can still change the action. We propose action-risk halting, which keeps the forecast model a...

</details>

<details>
<summary>Share</summary>

```
Predicting What Matters: Calibrated Action Risk for Accepting Latent Forecasts in Dynamic Robot Manipulation

A robot that grasps a moving object must act on where the object will be when the gripper arrives, not where the camera last saw it.

arXiv: https://arxiv.org/abs/2612.38688

#worldmodels #robotics
```

</details>

---

### [Spectral Latent World Models for Cadence-Flexible Planning](https://arxiv.org/abs/2612.37900)

**Authors:** Manoj Alwani, Baishali Chaudhury, Himanshu Sharma, Chun-Hao Liu, Jae Oh Woo et al. (7 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.37900) | [PDF](https://arxiv.org/pdf/2612.37900)

<details>
<summary>Abstract</summary>

Latent world models for planning are grid-locked in time: an autoregressive predictor trained at frameskip 5 emits latents only on its 5-frame grid, and predicting all action-prefix latents in one parallel pass lands them on the same block boundaries, so a controller replanning on a finer clock must round or interpolate. We present Spectral WM, which emits a whole chunk of future latents in one forward pass as temporal DCT coefficients in a basis fixed to the window's full raw-frame resolution, a curve rather than a sequence of hops, so a state at any raw-frame offset is a single inverse-trans...

</details>

<details>
<summary>Share</summary>

```
Spectral Latent World Models for Cadence-Flexible Planning

Latent world models for planning are grid-locked in time: an autoregressive predictor trained at frameskip 5 emits latents only on its 5-frame grid, and predicting all action-prefix latents in one parallel pass lands...

arXiv: https://arxiv.org/abs/2612.37900

#worldmodels #robotics
```

</details>

---

### [RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping](https://arxiv.org/abs/2612.37619)

**Authors:** Bo Yan, Qianhong Zhao, Peng Wang, Chen Chen, Huiyuan Chen et al. (6 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.37619) | [PDF](https://arxiv.org/pdf/2612.37619)

<details>
<summary>Abstract</summary>

World-model planners choose a robot's actions by refining candidate action sequences over a fixed number of search rounds, and each round evaluates every candidate with the world model. However, additional rounds can keep lowering the predicted goal cost while the executed plan gets worse. Choosing the number of rounds for a new task is difficult, because tuning it requires success labels or scene resets, and stopping rules that monitor the predicted cost keep searching as long as that cost falls. Through theoretical analysis and controlled error injections, we show that prediction errors that...

</details>

<details>
<summary>Share</summary>

```
RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping

World-model planners choose a robot's actions by refining candidate action sequences over a fixed number of search rounds, and each round evaluates every candidate with the world model.

arXiv: https://arxiv.org/abs/2612.37619

#worldmodels #robotics
```

</details>

---

### [JEPA Dots 2: Toward General Physical Intelligence](https://arxiv.org/abs/2612.36972)

**Authors:** Xianhao Pan, Hanchao Li, Yunxin Liu, Jiankai Sun, Luhui Hu

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.36972) | [PDF](https://arxiv.org/pdf/2612.36972)

<details>
<summary>Abstract</summary>

A joint-embedding predictive architecture (JEPA) can accurately predict visual features that omit the physical information a robot needs to choose an action. Building on JEPA Dots, a dual-latent world model that separates physical dynamics from task intentions, we introduce JEPA Dots 2, which grounds language-guided robot actions through cross-view object and goal queries. We regularize visual features in subspaces to avoid collapse. The predictor uses only the observation history and motor commands. The policy also uses the instruction to guide two queries across camera views, one for the obj...

</details>

<details>
<summary>Share</summary>

```
JEPA Dots 2: Toward General Physical Intelligence

A joint-embedding predictive architecture (JEPA) can accurately predict visual features that omit the physical information a robot needs to choose an action.

arXiv: https://arxiv.org/abs/2612.36972

#worldmodels #robotics
```

</details>

---

### [DR-JEPA: Dead Reckoning with JEPA World Models for Long-Horizon Manipulation under Unreliable Vision](https://arxiv.org/abs/2612.35193)

**Authors:** Yonghao Wang, Yunpeng Zhang, Dalong Du, Shuai Shen, Yang Li

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.35193) | [PDF](https://arxiv.org/pdf/2612.35193)

<details>
<summary>Abstract</summary>

JEPA world models learn to predict the consequences of actions in a compact latent space. However, most existing methods focus on short-horizon visual goal reaching. Recent methods combine JEPA with behavior cloning to solve more complex tasks, making it difficult to isolate the contribution of the world model itself. Moreover, the predictive ability of JEPA remains underused during execution, which still relies heavily on the latest observation. We propose DR-JEPA, a lightweight JEPA world model that jointly learns forward and inverse dynamics to build a shared latent space for prediction and...

</details>

<details>
<summary>Share</summary>

```
DR-JEPA: Dead Reckoning with JEPA World Models for Long-Horizon Manipulation under Unreliable Vision

JEPA world models learn to predict the consequences of actions in a compact latent space.

arXiv: https://arxiv.org/abs/2612.35193

#worldmodels #robotics
```

</details>

---

### [REARVIEW: A Memory-Augmented World-Action Model with Key-Moment Lookahead for Humanoid Whole-Body Manipulation](https://arxiv.org/abs/2612.35153)

**Authors:** Xinyuan Lv, Zhen Zhao, Bowei Zhang, Shuanghao Bai, Xinhua Wang et al. (9 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.35153) | [PDF](https://arxiv.org/pdf/2612.35153) | [Project Page](https://theia0001.github.io/rearview/)

<details>
<summary>Abstract</summary>

World-action models (WAMs) generate robot actions from predictions of how a scene will evolve. Most WAMs condition on only a short window of recent frames, which is insufficient for long-horizon humanoid whole-body manipulation. As a humanoid turns its torso, task-relevant cues leave the head-camera view, and similar views recur at different task stages. Retaining the full history is impractical, as context length and latency grow with the episode, and conditioning on every predicted future frame is costly and largely redundant. Yet the next action usually depends on only a few past events and...

</details>

<details>
<summary>Share</summary>

```
REARVIEW: A Memory-Augmented World-Action Model with Key-Moment Lookahead for Humanoid Whole-Body Manipulation

World-action models (WAMs) generate robot actions from predictions of how a scene will evolve.

arXiv: https://arxiv.org/abs/2612.35153
Project page: https://theia0001.github.io/rearview/

#worldmodels #robotics
```

</details>

---

### [ChangeJEPA: Learning and Planning in the Space of Changes](https://arxiv.org/abs/2612.32781)

**Authors:** Liang Yao, Fan Liu, Hongbo Lu, Xiang Gu, Yijun Shen et al. (7 authors)

**Published:** 2026-12-20 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.32781) | [PDF](https://arxiv.org/pdf/2612.32781) | [Code](https://github.com/1e12Leon/ChangeJEPA)

<details>
<summary>Abstract</summary>

A world model for planning should focus its predictive capacity on the changes that determine whether an agent reaches its goal. Joint-embedding predictive architectures (JEPAs) abstract away pixel-level detail, yet predicting future embeddings can still reward a model for reproducing static scene features that do little to distinguish the outcomes of different actions. We theoretically show that, for a class of geometric planning tasks, predicting task-relevant changes alone is sufficient to recover the same plan rankings and optimal decisions as predicting full future states. Building on thi...

</details>

<details>
<summary>Share</summary>

```
ChangeJEPA: Learning and Planning in the Space of Changes

A world model for planning should focus its predictive capacity on the changes that determine whether an agent reaches its goal.

arXiv: https://arxiv.org/abs/2612.32781
Code: https://github.com/1e12Leon/ChangeJEPA

#worldmodels #robotics
```

</details>

---

### [Solis: Streaming Unified World Models for Robotic Interaction](https://arxiv.org/abs/2612.30630)

**Authors:** Chenming Zhang, Wenzhao Zheng, Ruiqi Song, Ruilin Wang, Long Chen et al. (6 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.30630) | [PDF](https://arxiv.org/pdf/2612.30630) | [Project Page](https://solis-robotics.github.io/)

<details>
<summary>Abstract</summary>

Robotic interaction couples actions, changes in the environment, and progress toward a task. Modeling these modalities jointly offers a foundation for both generating actions toward desired outcomes and anticipating the consequences of actions. We present Solis, a streaming unified world model that learns a joint distribution over observations, actions, and progress-derived values using a single video diffusion transformer. Using different inputs as conditions, the same model can be used for simulation, planning, or evaluation. For practical deployment, closed-loop feedback is important for ad...

</details>

<details>
<summary>Share</summary>

```
Solis: Streaming Unified World Models for Robotic Interaction

Robotic interaction couples actions, changes in the environment, and progress toward a task.

arXiv: https://arxiv.org/abs/2612.30630
Project page: https://solis-robotics.github.io/

#worldmodels #robotics
```

</details>

---

### [ForceWorld: A Force World Simulator with Visual and Force Feedback](https://arxiv.org/abs/2612.30334)

**Authors:** Yefei Chen, Yaxuan Li, Zhongyi Zhou, Junjie Wen, Jinming Li et al. (9 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world simulator" in title; 2 distinct keyword hits; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.30334) | [PDF](https://arxiv.org/pdf/2612.30334)

<details>
<summary>Abstract</summary>

Many existing world models focus on predicting future visual observations conditioned on robot actions. In contact-rich manipulation, however, distinct physical outcomes can appear visually similar. In such cases, force signals can provide key information about how the robot interacts with its environment. Therefore, we present ForceWorld, an action-conditioned world simulator that provides visual and force feedback to support closed-loop rollouts and evaluation of force-aware policies. Built on a pretrained video diffusion transformer, ForceWorld jointly denoises video and force representatio...

</details>

<details>
<summary>Share</summary>

```
ForceWorld: A Force World Simulator with Visual and Force Feedback

Many existing world models focus on predicting future visual observations conditioned on robot actions.

arXiv: https://arxiv.org/abs/2612.30334

#worldmodels #robotics
```

</details>

---

### [MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models](https://arxiv.org/abs/2612.29267)

**Authors:** Chuye Hong, Qiayuan Liao, Koushil Sreenath

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.LG, cs.MA | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29267) | [PDF](https://arxiv.org/pdf/2612.29267) | [Project Page](https://mabptt.github.io)

<details>
<summary>Abstract</summary>

Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns. Multi-agent teams make both simulation and gradient estimation costly. Simulation slows down with more agents and with contact between them. Moreover, under team reward, each agent's gradient estimate drowns in its teammates' exploration noise. We present MA-BPTT, which learns a differentiable world model of one agent and composes copies of it into a model of the team. MA-BPTT then t...

</details>

<details>
<summary>Share</summary>

```
MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models

Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns.

arXiv: https://arxiv.org/abs/2612.29267
Project page: https://mabptt.github.io

#worldmodels #robotics
```

</details>

---

### [Imitative Autonomous Play for Robotic World Model Data Collection](https://arxiv.org/abs/2612.29261)

**Authors:** Albert J. Zhai, Huang Huang, Yide Shentu, Philipp Wu

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29261) | [PDF](https://arxiv.org/pdf/2612.29261) | [Project Page](https://ajzhai.github.io/imitative-auto-play/)

<details>
<summary>Abstract</summary>

World models enable robots to predict the dynamics of their environment, opening up new avenues for policy improvement and evaluation. One of the most important drivers for the accuracy of a world model is its training data -- a robust dynamics model requires training data that covers a diverse spectrum of physical interactions. A viable method for acquiring such training data is collecting exploratory "play" data through teleoperation. However, this is a costly approach due to the human labor required. In this work, we investigate the possibility of learning an autonomous play policy from a s...

</details>

<details>
<summary>Share</summary>

```
Imitative Autonomous Play for Robotic World Model Data Collection

World models enable robots to predict the dynamics of their environment, opening up new avenues for policy improvement and evaluation.

arXiv: https://arxiv.org/abs/2612.29261
Project page: https://ajzhai.github.io/imitative-auto-play/

#worldmodels #robotics
```

</details>

---

### [SpikeWAM: Spiking World-Action Model for Efficient Closed-Loop Planning](https://arxiv.org/abs/2612.28804)

**Authors:** Zinan Liu, Zhaolin Men, Chengbo Yan, Qiutian Li, Yawei Li et al. (7 authors)

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.LG, cs.NE | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.28804) | [PDF](https://arxiv.org/pdf/2612.28804) | [Project Page](https://empactlab.github.io/SpikeWAM)

<details>
<summary>Abstract</summary>

World-action models (WAMs) enable robots to anticipate action outcomes but typically process closed-loop feedback in independent steps. This necessitates repeated image encoding and trajectory optimization, making frequent correction computationally expensive. By contrast, biological sensorimotor control efficiently combines sensory coding with internal prediction for adaptive behavior. Inspired by this, we propose SpikeWAM, a novel spiking world-action model for efficient goal-reaching under tight computational budgets. Our key idea is a coupled spiking forward-inverse architecture, where a g...

</details>

<details>
<summary>Share</summary>

```
SpikeWAM: Spiking World-Action Model for Efficient Closed-Loop Planning

World-action models (WAMs) enable robots to anticipate action outcomes but typically process closed-loop feedback in independent steps.

arXiv: https://arxiv.org/abs/2612.28804
Project page: https://empactlab.github.io/SpikeWAM

#worldmodels #robotics
```

</details>

---

### [PianoDream: Sample-Efficient Dexterous Piano Playing through Differentiable World Models](https://arxiv.org/abs/2612.28310)

**Authors:** Shengyuan Wang, Chunjia Zhu, Fengli Xu, Wei Wu, Chen Gao et al. (6 authors)

**Published:** 2026-12-17 (updated 2026-12-22) | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.28310) | [PDF](https://arxiv.org/pdf/2612.28310) | [Project Page](https://pianodream.github.io)

<details>
<summary>Abstract</summary>

Reinforcement learning for bimanual piano playing typically trains a separate model-free policy for each piece over millions of environment steps, leaving hand-key contact dynamics implicit in a score-specific value function. Across pieces, however, the physical dynamics remain fixed while the score and fingering targets define a differentiable reward. We introduce PianoDream, a differentiable world-model reinforcement learning method that learns a shared score-independent dynamics model and optimizes the actor through short predicted rollouts. Three components adapt it to contact-rich control...

</details>

<details>
<summary>Share</summary>

```
PianoDream: Sample-Efficient Dexterous Piano Playing through Differentiable World Models

Reinforcement learning for bimanual piano playing typically trains a separate model-free policy for each piece over millions of environment steps, leaving hand-key contact dynamics implicit in a score-specific value f...

arXiv: https://arxiv.org/abs/2612.28310
Project page: https://pianodream.github.io

#worldmodels #robotics
```

</details>

---

### [Inside the Maze: Explicit Planning Costs for Navigation Latent World Models](https://arxiv.org/abs/2612.27870)

**Authors:** Liuyang Bai, Xinhao Liu, Jing Zhang, Chen Feng

**Published:** 2026-12-17 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.27870) | [PDF](https://arxiv.org/pdf/2612.27870)

<details>
<summary>Abstract</summary>

Latent world models support visual planning by predicting and evaluating the consequences of candidate actions. In partially observed image-goal navigation, short imagined rollouts often end at intermediate viewpoints, whose latent similarity to the goal can misrepresent progress along the remaining route. We introduce NavLWM, a task-directed latent world model with a joint-embedding predictive architecture (JEPA). It jointly learns visual dynamics, remaining geodesic distance, and blocked-motion risk, and uses these costs to evaluate imagined action sequences. On 200 Gibson episodes, learning...

</details>

<details>
<summary>Share</summary>

```
Inside the Maze: Explicit Planning Costs for Navigation Latent World Models

Latent world models support visual planning by predicting and evaluating the consequences of candidate actions.

arXiv: https://arxiv.org/abs/2612.27870

#worldmodels #robotics
```

</details>

---

### [WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578)

**Authors:** Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin et al. (10 authors)

**Published:** 2026-12-23 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.39578) | [PDF](https://arxiv.org/pdf/2612.39578) | [Project Page](https://world-verse.github.io)

<details>
<summary>Abstract</summary>

Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes. View-based models synthesize separated views without guaranteeing trajectory smoothness, whereas trajectory-based video models waste computation on transition frames and weaken consistency across routes and revisits. We introduce WorldVerse, a versatile video-diffusion world model unifying precise camera control, flexible view organization, and consistent cross-view synthesis through three designs. First, frame-wise VAE latents and...

</details>

<details>
<summary>Share</summary>

```
WorldVerse: Any Views To Compose, One World To Traverse

Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes.

arXiv: https://arxiv.org/abs/2612.39578
Project page: https://world-verse.github.io

#worldmodels #robotics
```

</details>

---

### [StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render](https://arxiv.org/abs/2612.39090)

**Authors:** Yanzuo Lu, Tian Ye, Yitong Li, Shuchen Xue, Haozhe Liu et al. (8 authors)

**Published:** 2026-12-23 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.39090) | [PDF](https://arxiv.org/pdf/2612.39090) | [Project Page](https://nvlabs.github.io/Sana/Sol-Engine/StreamRender-H3/)

<details>
<summary>Abstract</summary>

Interactive worlds must maintain deterministic state transitions under user input while synthesizing coherent, photorealistic video in real time. Purely neural world models offer flexible visual appearance, while struggling with exact geometry, physics, and persistent map consistency over long play sessions. Conventional game engines enforce executable rules and reliable state, though visual fidelity still relies on bespoke 3D assets and shaders. We present StreamRender-H3, a real-time interactive rendering framework that decouples world simulation from visual synthesis across a flat semantic...

</details>

<details>
<summary>Share</summary>

```
StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render

Interactive worlds must maintain deterministic state transitions under user input while synthesizing coherent, photorealistic video in real time.

arXiv: https://arxiv.org/abs/2612.39090
Project page: https://nvlabs.github.io/Sana/Sol-Engine/StreamRender-H3/

#worldmodels #robotics
```

</details>

---

### [Certified Directional Re-Screening for Real-Time Planning With Learned World Models](https://arxiv.org/abs/2612.36767)

**Authors:** Gen Zhang, Yingying Wang

**Published:** 2026-12-22 | **Categories:** cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.36767) | [PDF](https://arxiv.org/pdf/2612.36767)

<details>
<summary>Abstract</summary>

Sampling-based model predictive control with a learned world model scores a library of candidate action sequences, keeps a few survivors, and may receive several state updates before the next cycle. Re-scoring only the survivors can miss a better pruned candidate; re-scoring the whole library repeats most of the work. We ask when a pruned candidate can be discarded without changing the decision. We first show that norm-based triggers are ill-suited to this task: near a safety boundary, an isotropic trigger that never misses a switch fires with probability tending to one as the dimension grows,...

</details>

<details>
<summary>Share</summary>

```
Certified Directional Re-Screening for Real-Time Planning With Learned World Models

Sampling-based model predictive control with a learned world model scores a library of candidate action sequences, keeps a few survivors, and may receive several state updates before the next cycle.

arXiv: https://arxiv.org/abs/2612.36767

#worldmodels #robotics
```

</details>

---

### [Language-Reasoning JEPA: A Latent World Model for Planning over Language](https://arxiv.org/abs/2612.35332)

**Authors:** Filipe Laitenberger, Patrick Haller, Alan Akbik

**Published:** 2026-12-21 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.35332) | [PDF](https://arxiv.org/pdf/2612.35332)

<details>
<summary>Abstract</summary>

Language models solve reasoning problems by generating one step after another, each according to its likelihood, without an explicit prediction of what a step would lead to before it is taken. In visual planning, such predictions are provided by action-conditioned joint-embedding predictive architectures (JEPAs), which predict the latent representation of the state that follows an action, so that a planner can search for actions with an outcome close to the goal. We transfer this approach to language, where a single sentence reveals only part of the problem state and where many different sente...

</details>

<details>
<summary>Share</summary>

```
Language-Reasoning JEPA: A Latent World Model for Planning over Language

Language models solve reasoning problems by generating one step after another, each according to its likelihood, without an explicit prediction of what a step would lead to before it is taken.

arXiv: https://arxiv.org/abs/2612.35332

#worldmodels #robotics
```

</details>

---

### [View4D: Synchronized Multi-View Video Generation in the Open World](https://arxiv.org/abs/2612.35197)

**Authors:** Yunzhi Yan, Zhen Xu, Haotong Lin, Yifu Zhang, Sida Peng et al. (7 authors)

**Published:** 2026-12-21 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.35197) | [PDF](https://arxiv.org/pdf/2612.35197) | [Project Page](https://zju3dv.github.io/view4d)

<details>
<summary>Abstract</summary>

We present View4D, a generative method that synthesizes synchronized multi-view videos with moving cameras from a single input video. Video generation models have recently evolved toward the new paradigm of world models, yet they typically generate scenes along a single camera trajectory. While recent methods explore multi-view video generation in the open world, they remain limited to static cameras. To achieve multi-view videos with camera movement, we propose a multi-view attention module that incorporates camera poses as relative positional encodings to ensure cross-view consistency. We fu...

</details>

<details>
<summary>Share</summary>

```
View4D: Synchronized Multi-View Video Generation in the Open World

We present View4D, a generative method that synthesizes synchronized multi-view videos with moving cameras from a single input video.

arXiv: https://arxiv.org/abs/2612.35197
Project page: https://zju3dv.github.io/view4d

#worldmodels #robotics
```

</details>

---

### [Bidirectional Latent World Models](https://arxiv.org/abs/2612.34388)

**Authors:** Filipe Laitenberger, Patrick Haller, Alan Akbik

**Published:** 2026-12-21 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.34388) | [PDF](https://arxiv.org/pdf/2612.34388) | [Code](https://github.com/Thiggel/ReWorldModel)

<details>
<summary>Abstract</summary>

Latent world models plan by imagining the future from the current observation, a search that becomes unreliable when the goal lies far away. We introduce ReWorldModel, a joint-embedding predictive world model that learns the dynamics of an environment in both directions of time and uses both directions to plan. ReWorldModel (1) trains a single predictor to predict the next latent from the current one and the previous latent from the next one, and (2) plans with subgoals that it generates itself by rolling out actions backward from the (given or imagined) goal. This planner requires neither sto...

</details>

<details>
<summary>Share</summary>

```
Bidirectional Latent World Models

Latent world models plan by imagining the future from the current observation, a search that becomes unreliable when the goal lies far away.

arXiv: https://arxiv.org/abs/2612.34388
Code: https://github.com/Thiggel/ReWorldModel

#worldmodels #robotics
```

</details>

---

### [Learning Action-Conditioned World Model through Point Trajectory Forecasting](https://arxiv.org/abs/2612.31674)

**Authors:** Yuanbin Man, Miao Yin

**Published:** 2026-12-18 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.31674) | [PDF](https://arxiv.org/pdf/2612.31674)

<details>
<summary>Abstract</summary>

Predicting how the dynamic world evolves in response to robotic actions is fundamental to policy learning and evaluation. In particular, accurate wrist-view prediction is essential for fine-gained manipulation. While recent video world models have explored joint prediction of external and wrist views, maintaining their geometric and temporal consistency remains challenging, as wrist-mounted cameras undergo continuous viewpoint changes during robotic manipulation, unlike fixed external cameras. Consequently, existing approaches often suffer from cross-view inconsistency, geometric drift, and bl...

</details>

<details>
<summary>Share</summary>

```
Learning Action-Conditioned World Model through Point Trajectory Forecasting

Predicting how the dynamic world evolves in response to robotic actions is fundamental to policy learning and evaluation.

arXiv: https://arxiv.org/abs/2612.31674

#worldmodels #robotics
```

</details>

---

### [LSM-VLM: Combining Long- and Short-Term Memory with a World Model for 3D Spatial Reasoning](https://arxiv.org/abs/2612.30223)

**Authors:** Jiageng Liu, Nirav Savaliya, Faizan Siddiqui, Sahith Reddy Chada, Enna Sachdeva

**Published:** 2026-12-18 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.30223) | [PDF](https://arxiv.org/pdf/2612.30223) | [Project Page](https://lsm-vlm.github.io/demo)

<details>
<summary>Abstract</summary>

A video can show every object in a question yet omit the viewpoint needed to answer it. LSM-VLM combines a long-term scene graph with a short-term bird's-eye-view map for 3D spatial reasoning. A vision-language model selects a target node in the graph. If the video covers the target pose, the system retrieves a frame. Otherwise, a world model generates views along a path planned on the map. To limit the effect of hallucinations, we update map cells using geometric confidence and admit objects to the graph only when the map supports them. Reusing observed views reduces world-model calls from 2....

</details>

<details>
<summary>Share</summary>

```
LSM-VLM: Combining Long- and Short-Term Memory with a World Model for 3D Spatial Reasoning

A video can show every object in a question yet omit the viewpoint needed to answer it.

arXiv: https://arxiv.org/abs/2612.30223
Project page: https://lsm-vlm.github.io/demo

#worldmodels #robotics
```

</details>

---

### [PhyState: From RGB to Physics-Grounded 4D Latent World Models](https://arxiv.org/abs/2612.28870)

**Authors:** Yuqun Wu, Vikram Voleti, Mallikarjun Byrasandra Ramalinga Reddy, Henry Che, Wei Cao et al. (9 authors)

**Published:** 2026-12-17 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.28870) | [PDF](https://arxiv.org/pdf/2612.28870) | [Project Page](https://phystate.github.io/)

<details>
<summary>Abstract</summary>

We present PhyState, a world model that forecasts the physics-grounded 4D future from RGB. Instead of predicting pixels, PhyState predicts where things will be in 3D, how fast they move, and when they collide. Our key idea is to construct a compact latent space from a pretrained visual encoder for 4D perception and roll it forward to generate diverse futures. From the predicted latents, we decode future 3D point tracks, velocities, and collisions with a 4D perception model. A good latent must both perceive and forecast well. We test five pretrained encoders, frozen and finetuned, on synthetic...

</details>

<details>
<summary>Share</summary>

```
PhyState: From RGB to Physics-Grounded 4D Latent World Models

We present PhyState, a world model that forecasts the physics-grounded 4D future from RGB.

arXiv: https://arxiv.org/abs/2612.28870
Project page: https://phystate.github.io/

#worldmodels #robotics
```

</details>

---

### [MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula](https://arxiv.org/abs/2612.39768)

**Authors:** Yen-Jen Wang, Shuying Deng, Haozhe Jiang, S. Shankar Sastry, Haozhi Qi et al. (6 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.AI, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.39768) | [PDF](https://arxiv.org/pdf/2612.39768)

<details>
<summary>Abstract</summary>

We present MimicNow, a humanoid motion-tracking framework that trains in 15 minutes on one consumer GPU and tracks all 129,514 BONES-SEED clips in simulation with zero failures. While recent trackers cover most motions, full coverage remains costly: SuperMimic requires 19.6 GPU-hours for zero failures, whereas existing methods trained for 15 minutes still fail on 18 to 496 clips on average. Closing these remaining failures within minutes is difficult because failed clips vary across random seeds, making repeated full-library physics evaluation too slow, and because learned world models degrade...

</details>

<details>
<summary>Share</summary>

```
MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula

We present MimicNow, a humanoid motion-tracking framework that trains in 15 minutes on one consumer GPU and tracks all 129,514 BONES-SEED clips in simulation with zero failures.

arXiv: https://arxiv.org/abs/2612.39768

#worldmodels #robotics
```

</details>

---

### [The Geometry of Action-Induced Change in World Models](https://arxiv.org/abs/2612.39633)

**Authors:** Yupu Yao, Lu Cheng

**Published:** 2026-12-23 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.39633) | [PDF](https://arxiv.org/pdf/2612.39633)

<details>
<summary>Abstract</summary>

World models (WMs) for visual planning must retain rich state information to distinguish physical configurations while predicting the effects of thousands of candidate actions efficiently. We show that these two requirements need not share the same dimensionality. Counterfactual simulator probes across four visual control benchmarks reveal that immediate action-induced latent responses are locally low-dimensional even when states are high-dimensional, and that the dominant response subspaces rotate across physical configurations. Motivated by this geometry, we introduce the Locally Linear WM (...

</details>

<details>
<summary>Share</summary>

```
The Geometry of Action-Induced Change in World Models

World models (WMs) for visual planning must retain rich state information to distinguish physical configurations while predicting the effects of thousands of candidate actions efficiently.

arXiv: https://arxiv.org/abs/2612.39633

#worldmodels #robotics
```

</details>

---

### [DCC-WM: Demasking Causal Construction for Image-Guided Action Planning in Medical Robotics](https://arxiv.org/abs/2612.38998)

**Authors:** Zhizhong Fu, Zhaoyang Jiang, Jiajia Qu, Yudong Lin, Songlun Li et al. (8 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.38998) | [PDF](https://arxiv.org/pdf/2612.38998)

<details>
<summary>Abstract</summary>

The effect of an action on task progress depends heavily on the conditions under which it is executed. Rather than treating unfavorable conditions as fixed constraints, we propose Demasking Causal Construction (DCC), a framework that actively reshapes execution conditions through preparatory actions to unlock the causal efficacy of subsequent target actions. To plan this process, DCC employs an action-conditioned world model that forecasts complete preparation-and-execution trajectories. Through paired comparisons against fixed subsequent actions and a no-execution baseline, the framework isol...

</details>

<details>
<summary>Share</summary>

```
DCC-WM: Demasking Causal Construction for Image-Guided Action Planning in Medical Robotics

The effect of an action on task progress depends heavily on the conditions under which it is executed.

arXiv: https://arxiv.org/abs/2612.38998

#worldmodels #robotics
```

</details>

---

### [Fine-Tuning World Models Without Losing Their Sense of External Forces](https://arxiv.org/abs/2612.38820)

**Authors:** Niraj Pudasaini, Nikolaus Correll

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.LG, math.OC | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.38820) | [PDF](https://arxiv.org/pdf/2612.38820)

<details>
<summary>Abstract</summary>

World models give gradients for training controllers and learn from a robot's logs what is hard to model by hand, such as wear. Unlike the equations of an analytical model, a world model has no input for an outside force, yet a robot that is led by the hand or carries a load must sense such forces. When such forces act but are not recorded, fine-tuning teaches the model that the pulled motion is the robot's own, a bias that system identification avoids by measuring the force. We measure what this costs a world model by replaying each simulated step without the force. After fine-tuning on walks...

</details>

<details>
<summary>Share</summary>

```
Fine-Tuning World Models Without Losing Their Sense of External Forces

World models give gradients for training controllers and learn from a robot's logs what is hard to model by hand, such as wear.

arXiv: https://arxiv.org/abs/2612.38820

#worldmodels #robotics
```

</details>

---

### [World Representation Policy: Predictive World Modeling for Scalable Robot Learning Beyond Visual Reconstruction](https://arxiv.org/abs/2612.36783)

**Authors:** Nan Sun, Runze Suo, Yongkun Yang, Lishan Yang, Wenxuan Song et al. (29 authors)

**Published:** 2026-12-22 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Egocentric Data

**Links:** [arXiv](https://arxiv.org/abs/2612.36783) | [PDF](https://arxiv.org/pdf/2612.36783)

<details>
<summary>Abstract</summary>

Scaling robot learning requires models that can extract transferable knowledge from diverse sources of interaction experience. Yet, existing predictive world models largely rely on reconstruction-oriented visual representations, potentially allocating modeling capacity to appearance details rather than dynamics relevant to control. We argue that the key to scalable robot learning lies not in reconstructing the visual future, but in learning what aspects of the future matter for action. To this end, we introduce World Representation Policy (WRP), a unified world-action model that learns future...

</details>

<details>
<summary>Share</summary>

```
World Representation Policy: Predictive World Modeling for Scalable Robot Learning Beyond Visual Reconstruction

Scaling robot learning requires models that can extract transferable knowledge from diverse sources of interaction experience.

arXiv: https://arxiv.org/abs/2612.36783

#worldmodels #robotics
```

</details>

---

### [Decouple to Plan, Recouple to Control: Long Horizon Goal Reaching using a World Model](https://arxiv.org/abs/2612.37544)

**Authors:** Ciem Cornelissen, David Vander Mijnsbrugge, Pieter Simoens

**Published:** 2026-12-22 (updated 2026-12-23) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.37544) | [PDF](https://arxiv.org/pdf/2612.37544)

<details>
<summary>Abstract</summary>

World models can plan towards goals a few steps away, but a goal far away requires knowing where to go over the whole distance and how to act along the way. Existing methods answer both by training additional models. We show that two components suffice. A diffusion planner, trained on observations without actions, proposes several paths to the goal, and a frozen world model turns them into actions through standard model predictive control. Combining the two is not trivial: the planner does not know the dynamics, and the actions can move the learned state in only a few directions at a time. We...

</details>

<details>
<summary>Share</summary>

```
Decouple to Plan, Recouple to Control: Long Horizon Goal Reaching using a World Model

World models can plan towards goals a few steps away, but a goal far away requires knowing where to go over the whole distance and how to act along the way.

arXiv: https://arxiv.org/abs/2612.37544

#worldmodels #robotics
```

</details>

---

### [Scaling Reinforcement Learning in World Models for Generalist Embodied Agents](https://arxiv.org/abs/2612.35592)

**Authors:** Zhilong Zhang, Yihao Sun, Longfei Li, Hao Luo, Da Peng et al. (12 authors)

**Published:** 2026-12-21 (updated 2026-12-23) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Also relevant to:** Egocentric Data, Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.35592) | [PDF](https://arxiv.org/pdf/2612.35592)

<details>
<summary>Abstract</summary>

We investigate whether scaling reinforcement learning (RL) in a world model improves robot policy generalization to unseen real-world tasks. We begin by fine-tuning Omni, a pretrained unified multimodal model, on egocentric human video, UMI recordings, and real-robot trajectories to predict multi-view observations from visual histories and robot actions for closed-loop rollouts on novel tasks. To supply diverse training tasks at scale, we build an agent-driven task construction pipeline that grounds manipulation tasks in recorded robot videos, expands initial-scene diversity through image edit...

</details>

<details>
<summary>Share</summary>

```
Scaling Reinforcement Learning in World Models for Generalist Embodied Agents

We investigate whether scaling reinforcement learning (RL) in a world model improves robot policy generalization to unseen real-world tasks.

arXiv: https://arxiv.org/abs/2612.35592

#worldmodels #robotics
```

</details>

---

### [MirrorMan: Closing the Loop from Monocular Video to Real-Time Humanoid Imitation](https://arxiv.org/abs/2612.34555)

**Authors:** Yi Lu, Tianyu Xiong, Qiu Shen, Xun Cao

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.34555) | [PDF](https://arxiv.org/pdf/2612.34555) | [Project Page](https://yeelou.github.io/MirrorMan-web)

<details>
<summary>Abstract</summary>

Monocular video-driven humanoid imitation typically chains human pose estimation, motion retargeting, and motion tracking. Because the first two stages optimize separate objectives open-loop and only the tracker observes robot execution, estimation and retargeting errors compound along the chain and cap physical stability, while multi-frame optimization over future video adds seconds of latency. We propose MirrorMan, an end-to-end framework that closes the loop over the entire video-to-action chain under one system-level objective -- the consistency between executed robot motion and the true h...

</details>

<details>
<summary>Share</summary>

```
MirrorMan: Closing the Loop from Monocular Video to Real-Time Humanoid Imitation

Monocular video-driven humanoid imitation typically chains human pose estimation, motion retargeting, and motion tracking.

arXiv: https://arxiv.org/abs/2612.34555
Project page: https://yeelou.github.io/MirrorMan-web

#worldmodels #robotics
```

</details>

---

### [Tactile World Models for Robotic Grasping and Manipulation](https://arxiv.org/abs/2612.32297)

**Authors:** Mohsen Kaboli

**Published:** 2026-12-19 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.32297) | [PDF](https://arxiv.org/pdf/2612.32297)

<details>
<summary>Abstract</summary>

The value of a tactile world model lies in its ability to anticipate the physical consequences of an action while those consequences can still be altered. This review examines action-conditioned contact prediction in robotic grasping and manipulation, relating the prediction problem to mechanical observability, interactive estimation, sensor dynamics and feedback control. Unlike a tactile representation or a reactive contact estimator, a world model must describe how contact evolves under an intended interaction. Its prediction accuracy, however, does not establish a corresponding improvement...

</details>

<details>
<summary>Share</summary>

```
Tactile World Models for Robotic Grasping and Manipulation

The value of a tactile world model lies in its ability to anticipate the physical consequences of an action while those consequences can still be altered.

arXiv: https://arxiv.org/abs/2612.32297

#worldmodels #robotics
```

</details>

---

### [Embodied Visuo-Tactile Intelligence in Robotics: From Predictive Perception and Active Learning to Robust Grasping and Manipulation](https://arxiv.org/abs/2612.32233)

**Authors:** Mohsen Kaboli

**Published:** 2026-12-19 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.32233) | [PDF](https://arxiv.org/pdf/2612.32233)

<details>
<summary>Abstract</summary>

Robust robotic grasping and manipulation in unstructured environments require more than passive perception of object geometry. While vision provides global information about objects and their surroundings, physical properties such as friction, compliance, mass distribution and contact dynamics often become observable only through purposeful physical interaction. This chapter presents a comprehensive perspective on embodied visuo-tactile intelligence, encompassing tactile sensing technologies, tactile signal processing, multimodal perception, geometric reconstruction, pose estimation, cross-mod...

</details>

<details>
<summary>Share</summary>

```
Embodied Visuo-Tactile Intelligence in Robotics: From Predictive Perception and Active Learning to Robust Grasping and Manipulation

Robust robotic grasping and manipulation in unstructured environments require more than passive perception of object geometry.

arXiv: https://arxiv.org/abs/2612.32233

#worldmodels #robotics
```

</details>

---

### [I Feel How You See: A Dynamics Model for Predicting Forces and Kinematics for High-Touch Robotic Manipulation](https://arxiv.org/abs/2612.31969)

**Authors:** Shivani Kamtikar, Ninad Khargonkar, Joao Marcos Correia Marques, Aditya Mehrotra, Mudit Agrawal et al. (6 authors)

**Published:** 2026-12-19 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.31969) | [PDF](https://arxiv.org/pdf/2612.31969)

<details>
<summary>Abstract</summary>

In contact-rich manipulation, forces and torques are the fundamental drivers of contact dynamics, dictating how objects move and react to manipulation. Yet most world models today forgo the grounding that comes from predicting plausible force/torque (F/T) traces alongside their predicted robot trajectories. Addressing this gap, we present a Bin Dynamics Model, BDM, for robotic bin stowing via different space-creating sweep motions. Conditioned solely on pre-contact information (an RGB-D image, item segmentation, and the planned blade sweep), a single flow-matching velocity field jointly genera...

</details>

<details>
<summary>Share</summary>

```
I Feel How You See: A Dynamics Model for Predicting Forces and Kinematics for High-Touch Robotic Manipulation

In contact-rich manipulation, forces and torques are the fundamental drivers of contact dynamics, dictating how objects move and react to manipulation.

arXiv: https://arxiv.org/abs/2612.31969

#worldmodels #robotics
```

</details>

---

### [PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose](https://arxiv.org/abs/2612.30626)

**Authors:** Keyu Ji

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.30626) | [PDF](https://arxiv.org/pdf/2612.30626) | [Project Page](https://jkyovo.github.io/PhyRes)

<details>
<summary>Abstract</summary>

A humanoid commanded into a perfectly balanced single-leg pose can still fall: the compliant whole-body controller that tracks the command never reaches it, but sags under gravity and carries the executed center of mass (CoM) off the stance foot. We argue that the command that keeps the executed robot balanced is neither the kinematic pose targeted by retargeters nor the executed state imitated by distillation-based methods, but a pre-compensated command that deliberately biases the reference against controller sag. We learn this command as a lightweight residual (PhyRes, +104k parameters) on...

</details>

<details>
<summary>Share</summary>

```
PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose

A humanoid commanded into a perfectly balanced single-leg pose can still fall: the compliant whole-body controller that tracks the command never reaches it, but sags under gravity and carries the executed center of ma...

arXiv: https://arxiv.org/abs/2612.30626
Project page: https://jkyovo.github.io/PhyRes

#worldmodels #robotics
```

</details>

---

### [MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning](https://arxiv.org/abs/2612.29441)

**Authors:** Yiwei Lyu, Stefano Ambrogio, Ziyun Li, Anxhelo Diko, Honglak Lee et al. (9 authors)

**Published:** 2026-12-17 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.29441) | [PDF](https://arxiv.org/pdf/2612.29441)

<details>
<summary>Abstract</summary>

Zero-shot robotic planning with latent world models is a promising approach towards enabling manipulation without task-specific training. Existing approaches typically rely on a single camera view, limiting the precision of three-dimensional perception and robustness to occlusion. Extending these models to multiple views can improve planning accuracy, but substantially increases computational cost, making repeated world-model inference prohibitively expensive. In this work, we introduce Multi-view Efficiency-Oriented World Model (MEO-WM), an efficient action-conditioned V-JEPA-based world mode...

</details>

<details>
<summary>Share</summary>

```
MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning

Zero-shot robotic planning with latent world models is a promising approach towards enabling manipulation without task-specific training.

arXiv: https://arxiv.org/abs/2612.29441

#worldmodels #robotics
```

</details>

---

### [When Do Pathwise Policy Gradients Beat REINFORCE? Smoothing and Support in World Models and Simulators](https://arxiv.org/abs/2612.28750)

**Authors:** Jie Zhang

**Published:** 2026-12-17 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.28750) | [PDF](https://arxiv.org/pdf/2612.28750)

<details>
<summary>Abstract</summary>

A policy gradient inside a model -- an exact simulator or a learned world model -- can be computed pathwise, by differentiating returns through the model (first order, FO), or from sampled returns via a score-function estimator such as REINFORCE or PPO (zeroth order, ZO). Practice has switched between the two without a mechanistic account: Dreamer moved from pathwise gradients (V1, and V2 on continuous control) to REINFORCE (V3), while imitation trackers require different reference mechanisms by estimator (PPO needs resets to reference states; differentiable physics needs demonstration replay)...

</details>

<details>
<summary>Share</summary>

```
When Do Pathwise Policy Gradients Beat REINFORCE? Smoothing and Support in World Models and Simulators

A policy gradient inside a model -- an exact simulator or a learned world model -- can be computed pathwise, by differentiating returns through the model (first order, FO), or from sampled returns via a score-function...

arXiv: https://arxiv.org/abs/2612.28750

#worldmodels #robotics
```

</details>

---

### [CoWM: Budget-Adaptive Latent Planning with Action-Coherent World Model](https://arxiv.org/abs/2612.28519)

**Authors:** Xin Wen, Jiahua Ma, Wangxin Liu, Ruimao Zhang

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.28519) | [PDF](https://arxiv.org/pdf/2612.28519)

<details>
<summary>Abstract</summary>

JEPA-based world models have emerged as a promising approach to visual planning by learning environment dynamics in latent space. However, translating predicted dynamics into control actions often relies on computationally expensive online planning, such as Model Predictive Control (MPC), limiting their applicability on resource-constrained platforms. In this work, we propose CoWM, a lightweight action-coherent world model that enables budget-adaptive planning by replacing iterative proposal-distribution optimization with learned action proposal generation and parallel future evaluation. CoWM...

</details>

<details>
<summary>Share</summary>

```
CoWM: Budget-Adaptive Latent Planning with Action-Coherent World Model

JEPA-based world models have emerged as a promising approach to visual planning by learning environment dynamics in latent space.

arXiv: https://arxiv.org/abs/2612.28519

#worldmodels #robotics
```

</details>

---

### [Multiple Shooting for Gradient-Based Planning with World Models](https://arxiv.org/abs/2612.27954)

**Authors:** Oumayma Bounou, Yann LeCun

**Published:** 2026-12-17 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.27954) | [PDF](https://arxiv.org/pdf/2612.27954)

<details>
<summary>Abstract</summary>

Planning with world models is typically framed as a trajectory optimization problem where the goal is to find an action sequence that drives a system from an initial to a target state. Since world models are trained purely for prediction, the task-specific objective is specified only at inference, making the planner a key determinant of success. Standard approaches formulate this as a single shooting problem, where actions are the only optimization variables and the objective is evaluated by unrolling a learned latent dynamics model. However, optimizing through these rollouts compounds model e...

</details>

<details>
<summary>Share</summary>

```
Multiple Shooting for Gradient-Based Planning with World Models

Planning with world models is typically framed as a trajectory optimization problem where the goal is to find an action sequence that drives a system from an initial to a target state.

arXiv: https://arxiv.org/abs/2612.27954

#worldmodels #robotics
```

</details>

---

### [MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation](https://arxiv.org/abs/2612.38307)

**Authors:** Pin-Yen Chiu, Jiang Liu, Jun-Cheng Chen

**Published:** 2026-12-23 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.38307) | [PDF](https://arxiv.org/pdf/2612.38307)

<details>
<summary>Abstract</summary>

Video world models must preserve scene identity and physical state evolution even when a scene is temporarily unobserved. Current video generators often freeze or reset hidden processes, while memories of past observations do not explicitly specify how those processes should advance. We present \textbf{MemReVeil}, an \emph{agentic framework} for out-of-sight video generation that integrates \emph{predictive multimodal memory} with \emph{recursive self-improvement (RSI)}. Predictive memory extrapolates a future state from observed dynamics and encodes it as text and an end frame edited from the...

</details>

<details>
<summary>Share</summary>

```
MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation

Video world models must preserve scene identity and physical state evolution even when a scene is temporarily unobserved.

arXiv: https://arxiv.org/abs/2612.38307

#worldmodels #robotics
```

</details>

---

### [PAVE: Prompt-Aligned Video Exploration via Training-Free Inpainting-to-Video World Model](https://arxiv.org/abs/2612.37847)

**Authors:** Cheng Yang, Chen Shi, Li Jiang

**Published:** 2026-12-22 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.37847) | [PDF](https://arxiv.org/pdf/2612.37847)

<details>
<summary>Abstract</summary>

Generating explorable photorealistic worlds that faithfully follow text instructions while remaining consistent over long camera trajectories is essential for interactive world generation. Explicit 3D methods coupled with inpainting offer strong geometric grounding, camera control, and control over newly synthesized content, but often accumulate rendering artifacts and appearance inconsistencies as the world expands. Video diffusion models produce realistic and temporally coherent transitions, yet provide limited control over the content and spatial layout of newly revealed regions. We formula...

</details>

<details>
<summary>Share</summary>

```
PAVE: Prompt-Aligned Video Exploration via Training-Free Inpainting-to-Video World Model

Generating explorable photorealistic worlds that faithfully follow text instructions while remaining consistent over long camera trajectories is essential for interactive world generation.

arXiv: https://arxiv.org/abs/2612.37847

#worldmodels #robotics
```

</details>

---

### [Out of View, Still in Motion: Dynamic Entity Re-entry in Video World Models](https://arxiv.org/abs/2612.37707)

**Authors:** Yansong Zhu, Shaohao Rui, Xiaofeng Mao, Chaoyang Zhang, Weijie Ma

**Published:** 2026-12-22 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.37707) | [PDF](https://arxiv.org/pdf/2612.37707)

<details>
<summary>Abstract</summary>

Recent advances in video world models enable realistic and controllable simulation, yet long-horizon dynamic memory remains challenging when evolving entities leave the field of view and later return. Existing memory metrics can assign similar scores to distinct recovery failures. We introduce a phase-aware evaluation protocol that separately measures entity reappearance, identity consistency, and post-re-entry temporal stability. Using this protocol, we find that recovery failures persist even when the complete observation history remains accessible. Controlled experiments show that entity-re...

</details>

<details>
<summary>Share</summary>

```
Out of View, Still in Motion: Dynamic Entity Re-entry in Video World Models

Recent advances in video world models enable realistic and controllable simulation, yet long-horizon dynamic memory remains challenging when evolving entities leave the field of view and later return.

arXiv: https://arxiv.org/abs/2612.37707

#worldmodels #robotics
```

</details>

---

### [Not All Rollouts Teach: Contrast and Consensus in Online RL for Video World Models](https://arxiv.org/abs/2612.36557)

**Authors:** Ziyi Zhou, Jiayi Wu, Zilei Yang, Yiran Zhang, Lingfeng Tan et al. (10 authors)

**Published:** 2026-12-22 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.36557) | [PDF](https://arxiv.org/pdf/2612.36557)

<details>
<summary>Abstract</summary>

Video world models should predict how a scene evolves in response to a specified physical event, yet online post-training using self-generated rollouts often yields limited gains. We identify two missing ingredients: rollouts must provide informative alternatives for comparison, and the learning objectives must agree on the resulting update. We call these requirements contrast and consensus. We introduce COSMIC (COntrastive Sampling and Multi-objectIve Consensus), an online reinforcement learning framework that operationalizes both principles. We first construct PhysRL, a dataset comprising 1,...

</details>

<details>
<summary>Share</summary>

```
Not All Rollouts Teach: Contrast and Consensus in Online RL for Video World Models

Video world models should predict how a scene evolves in response to a specified physical event, yet online post-training using self-generated rollouts often yields limited gains.

arXiv: https://arxiv.org/abs/2612.36557

#worldmodels #robotics
```

</details>

---

### [State-Readout Decoupling for Latent World Models](https://arxiv.org/abs/2612.36436)

**Authors:** Xianxin Lai, Ziyi Ding, Weiyu Chen, Xiao-Ping Zhang, Jiayu Chen

**Published:** 2026-12-22 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.36436) | [PDF](https://arxiv.org/pdf/2612.36436)

<details>
<summary>Abstract</summary>

Reconstruction-free latent world models commonly construct multi-step trajectories by recursively feeding each predicted latent into a one-step transition model. Because the same latent serves as both a predictor readout and the input to the next transition, prediction errors are directly returned to later dynamics. We propose State-Readout Decoupling (SRD), which reformulates rollout around a planning-horizon sequence of recurrent hidden states and reads out future latents from this sequence without reusing them as inputs to subsequent transitions. SRD therefore changes the native prediction...

</details>

<details>
<summary>Share</summary>

```
State-Readout Decoupling for Latent World Models

Reconstruction-free latent world models commonly construct multi-step trajectories by recursively feeding each predicted latent into a one-step transition model.

arXiv: https://arxiv.org/abs/2612.36436

#worldmodels #robotics
```

</details>

---

### [Rehearsal: Scalable World Model-Based Reinforcement Learning for Embodied Intelligence](https://arxiv.org/abs/2612.34257)

**Authors:** Haoxiang Ren, Yifei Sheng, Haonan Wang, Runjie Xu, Nan Tang et al. (16 authors)

**Published:** 2026-12-21 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.34257) | [PDF](https://arxiv.org/pdf/2612.34257)

<details>
<summary>Abstract</summary>

Developing general-purpose robots calls for scalable learning systems that can translate diverse experience and additional computation into continual improvements in capability. Offline world model-based reinforcement learning (MBRL) offers a promising path toward this goal by allowing vision-language-action (VLA) models to learn from imagined interactions grounded in past robot experience. However, scaling this approach requires efficiently coordinating rollout generation and policy optimization while accommodating diverse world models and learning algorithms. To this end, we introduce Rehear...

</details>

<details>
<summary>Share</summary>

```
Rehearsal: Scalable World Model-Based Reinforcement Learning for Embodied Intelligence

Developing general-purpose robots calls for scalable learning systems that can translate diverse experience and additional computation into continual improvements in capability.

arXiv: https://arxiv.org/abs/2612.34257

#worldmodels #robotics
```

</details>

---

### [You Only Dream Once: Checking Where Imagination Errors Differ in World-Model Planning](https://arxiv.org/abs/2612.35444)

**Authors:** Bo Yan, Qi Zhang, Ziwen Kan, Zhen Tan, Tianlong Chen et al. (6 authors)

**Published:** 2026-12-21 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.35444) | [PDF](https://arxiv.org/pdf/2612.35444)

<details>
<summary>Abstract</summary>

Planning with a learned world model has become a common way for robots to act: the planner imagines the outcomes of many candidate plans and executes the one with the best imagined score, called the leader. However, imagination is imperfect, and near contact a small imagination error can make the leader fail when executed. A slower but more accurate checker, such as a simulator, a digital twin or a larger world model, can expose such failures, yet its cost allows only a few checks per decision. The planner must therefore decide which candidates to check before knowing which of them can improve...

</details>

<details>
<summary>Share</summary>

```
You Only Dream Once: Checking Where Imagination Errors Differ in World-Model Planning

Planning with a learned world model has become a common way for robots to act: the planner imagines the outcomes of many candidate plans and executes the one with the best imagined score, called the leader.

arXiv: https://arxiv.org/abs/2612.35444

#worldmodels #robotics
```

</details>

---

### [From Imagining Questions to Imagining Tools: Building Executable World Models for Simulation Question Answering](https://arxiv.org/abs/2612.35255)

**Authors:** Ashraf Abdul-Muumin, Yuxin Zi, Kaushik Roy

**Published:** 2026-12-21 | **Categories:** cs.AI, cs.SE | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.35255) | [PDF](https://arxiv.org/pdf/2612.35255)

<details>
<summary>Abstract</summary>

Simulation question answering (QA) tests which properties of a simulated outcome an agent can predict from partial observations. Which computations should an agent prepare if it can acquire only a few tools before it sees the question? We study question imagination to anticipate demand for tools and tool imagination to extend what the agent can compute. The agent links each proposed tool to an imagined question, implements it as a program, and tests its predictions. Across 990 questions in four environments, selecting the tools most often required in development yields the highest QA accuracy...

</details>

<details>
<summary>Share</summary>

```
From Imagining Questions to Imagining Tools: Building Executable World Models for Simulation Question Answering

Simulation question answering (QA) tests which properties of a simulated outcome an agent can predict from partial observations.

arXiv: https://arxiv.org/abs/2612.35255

#worldmodels #robotics
```

</details>

---

### [Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation](https://arxiv.org/abs/2612.34622)

**Authors:** HyWorld Team

**Published:** 2026-12-21 (updated 2026-12-23) | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.34622) | [PDF](https://arxiv.org/pdf/2612.34622) | [Project Page](https://3d-models.hunyuan.tencent.com/world/)

<details>
<summary>Abstract</summary>

We introduce \textbf{Hy-World 3}, a multimodal world model that systematically advances Hy-World 2 toward high-resolution, large-scale, and editable 3D world generation. Generating such worlds requires connecting visual synthesis, faithful spatial representations, and goal-directed manipulation. Hy-World 3 brings these capabilities together through three complementary modules: generator, reconstructor, and composer. The generator produces panoramas and high-resolution novel views to support the creation and exploration of expansive 3D scenes. The reconstructor produces geometrically accurate a...

</details>

<details>
<summary>Share</summary>

```
Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation

We introduce \textbf{Hy-World 3}, a multimodal world model that systematically advances Hy-World 2 toward high-resolution, large-scale, and editable 3D world generation.

arXiv: https://arxiv.org/abs/2612.34622
Project page: https://3d-models.hunyuan.tencent.com/world/

#worldmodels #robotics
```

</details>

---

### [ORBIT: On-Manifold Bayesian Rollout Inference and Planning for World Models](https://arxiv.org/abs/2612.32033)

**Authors:** Swapnil Parekh

**Published:** 2026-12-19 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.32033) | [PDF](https://arxiv.org/pdf/2612.32033)

<details>
<summary>Abstract</summary>

Physical world models that adapt instantaneously when hidden physical parameters shift at deployment are essential for reliable simulation, model-based control, and future imagined reinforcement learning. Yet under unfamiliar friction, mass, joint damping, or restitution, standard test-time calibration breaks down: averaging physics embeddings and running test-time gradients both degrade accuracy and fail under mismatched clips. Across four 2D/3D domains and three world-model architectures, mechanistic diagnostics and manifold-projection tests uncover the practical consequences of two establis...

</details>

<details>
<summary>Share</summary>

```
ORBIT: On-Manifold Bayesian Rollout Inference and Planning for World Models

Physical world models that adapt instantaneously when hidden physical parameters shift at deployment are essential for reliable simulation, model-based control, and future imagined reinforcement learning.

arXiv: https://arxiv.org/abs/2612.32033

#worldmodels #robotics
```

</details>

---

### [CoWM-Forecast: A Collaborative Occupancy World Model for Dynamic 4D Scene Forecasting](https://arxiv.org/abs/2612.29959)

**Authors:** Jingliang He, Xiongwei Zhao, Hanye Li, Jinwen Xie, Zihao Zhang et al. (9 authors)

**Published:** 2026-12-18 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.29959) | [PDF](https://arxiv.org/pdf/2612.29959)

<details>
<summary>Abstract</summary>

Occupancy world models (OWMs) forecast future 3D semantic occupancy grids over time by propagating latent states from an ego vehicle's observation history. However, ego-only forecasting is fundamentally observation-bounded: occluded or out-of-range scene elements cannot be reliably predicted even when they are visible to neighboring connected automated vehicles (CAVs). To address this gap, we propose CoWM-Forecast, a collaborative occupancy world model for communication-constrained 4D occupancy forecasting. CoTokenizer compresses dense semantic occupancy grids into discrete bird's-eye-view (BE...

</details>

<details>
<summary>Share</summary>

```
CoWM-Forecast: A Collaborative Occupancy World Model for Dynamic 4D Scene Forecasting

Occupancy world models (OWMs) forecast future 3D semantic occupancy grids over time by propagating latent states from an ego vehicle's observation history.

arXiv: https://arxiv.org/abs/2612.29959

#worldmodels #robotics
```

</details>

---

### [Generative World Chronology](https://arxiv.org/abs/2612.29737)

**Authors:** Zhongtao Wang, Qingtian Zhu, Kaiwen Gao, Huishan Au, Xizhe Cao et al. (11 authors)

**Published:** 2026-12-17 | **Categories:** cs.CV, cs.GR | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.29737) | [PDF](https://arxiv.org/pdf/2612.29737) | [Project Page](https://zhongtaowang.github.io/GenerativeWorldChronology/)

<details>
<summary>Abstract</summary>

Modeling an evolving scene from sparse views is inherently under-constrained: differences across views may arise from changes in viewpoint, geometry, or appearance, while unobserved regions and temporal gaps admit many plausible worlds. The core difficulty is disentangling what changed over time from what changed because of viewpoint. We propose World Chronology, a world model that resolves this ambiguity through decomposition. We first build a world time-lapse by combining video generation priors with geometric reasoning, anchoring it at every input view so that each frame serves as a referen...

</details>

<details>
<summary>Share</summary>

```
Generative World Chronology

Modeling an evolving scene from sparse views is inherently under-constrained: differences across views may arise from changes in viewpoint, geometry, or appearance, while unobserved regions and temporal gaps admit man...

arXiv: https://arxiv.org/abs/2612.29737
Project page: https://zhongtaowang.github.io/GenerativeWorldChronology/

#worldmodels #robotics
```

</details>

---

### [UniPLM: Unified Physical Language Model for Autonomous Driving](https://arxiv.org/abs/2612.28074)

**Authors:** Weixuan Qiao, Zichao Dong, Xiaolu Liu, Xin Zhan, Junbo Chen et al. (6 authors)

**Published:** 2026-12-17 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.28074) | [PDF](https://arxiv.org/pdf/2612.28074)

<details>
<summary>Abstract</summary>

Recent advancements in Vision-Language Models (VLMs) and Generative World Models have catalyzed a paradigm shift in end-to-end autonomous driving. However, integrating these technologies is hindered by two limitations: the inherent lack of physical grounding in generalist VLMs, and the severe inference latency of sequential architectures. To bridge these gaps, we propose UniPLM, a unified framework that jointly integrates future scene generation, trajectory planning, and scene reasoning within a lightweight VLM backbone. To guarantee feasible planning and consistent high-fidelity generation, w...

</details>

<details>
<summary>Share</summary>

```
UniPLM: Unified Physical Language Model for Autonomous Driving

Recent advancements in Vision-Language Models (VLMs) and Generative World Models have catalyzed a paradigm shift in end-to-end autonomous driving.

arXiv: https://arxiv.org/abs/2612.28074

#worldmodels #robotics
```

</details>

---

### [Deep Reinforcement Learning for Planetary Exploration: Deploying IoT Networks During Descent to Titan](https://arxiv.org/abs/2612.37969)

**Authors:** Francisco J. Parrado-García, Javier Vales-Alonso

**Published:** 2026-12-22 | **Categories:** cs.RO, cs.LG, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.37969) | [PDF](https://arxiv.org/pdf/2612.37969)

<details>
<summary>Abstract</summary>

Titan's dense atmosphere and methane-based hydrological cycle make Saturn's largest moon a major exploration target, yet thick haze hides its surface until the final kilometers of descent, preventing prior deployment planning. Conventional missions are limited to single-site or sequential exploration, missing the simultaneous wide-area in situ coverage needed to study spatially distributed, time-varying processes. To address this, we propose dropping an IoT mesh network of small sensor nodes and gateways from a descending probe to monitor broad regions concurrently, including priority sites li...

</details>

<details>
<summary>Share</summary>

```
Deep Reinforcement Learning for Planetary Exploration: Deploying IoT Networks During Descent to Titan

Titan's dense atmosphere and methane-based hydrological cycle make Saturn's largest moon a major exploration target, yet thick haze hides its surface until the final kilometers of descent, preventing prior deployment...

arXiv: https://arxiv.org/abs/2612.37969

#worldmodels #robotics
```

</details>

---

### [Interaction-Aware Diffusion for Safety-Critical Scenario Generation via Latent World Models](https://arxiv.org/abs/2612.36025)

**Authors:** Huiwen Yang, Yu Zhou, Luciano Baresi, Taolue Chen

**Published:** 2026-12-21 | **Categories:** cs.RO, cs.SE | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.36025) | [PDF](https://arxiv.org/pdf/2612.36025)

<details>
<summary>Abstract</summary>

Effective simulation-based testing of autonomous driving systems (ADSs) requires realistic and safety-critical scenarios in which surrounding vehicles interact with the ego vehicle to expose unsafe decisions. However, search-based methods rely on costly simulation runs to observe such interactions, whereas learning-based methods are either constrained by predefined behavior templates or primarily guided by adversarial objectives that overlook the resulting interactions. In this paper, we present DiffScenario, an interaction-aware scenario generation framework that combines a conditional diffus...

</details>

<details>
<summary>Share</summary>

```
Interaction-Aware Diffusion for Safety-Critical Scenario Generation via Latent World Models

Effective simulation-based testing of autonomous driving systems (ADSs) requires realistic and safety-critical scenarios in which surrounding vehicles interact with the ego vehicle to expose unsafe decisions.

arXiv: https://arxiv.org/abs/2612.36025

#worldmodels #robotics
```

</details>

---

### [Third-Person Imitation without Paired Data via Grounded Subtasks and a Stage-Level World Model](https://arxiv.org/abs/2612.34746)

**Authors:** Zihao Wang, Chuanyi Zhang, Wenxin Fang, Junming Zhang

**Published:** 2026-12-21 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.34746) | [PDF](https://arxiv.org/pdf/2612.34746)

<details>
<summary>Abstract</summary>

Recent third-person imitation methods for multi-stage robot manipulation often rely on paired demonstrator and robot data, which are costly to collect for each new demonstrator and camera. While a multimodal large language model (MLLM) can generate a language plan from the demonstration video without such data, the plan lacks the precise positions needed to distinguish similar objects and to determine where each object is placed. To address both of these limitations, we propose the Semantic-Stage Bridged World Model (SSB-WM), a framework that imitates a task from a single demonstration video b...

</details>

<details>
<summary>Share</summary>

```
Third-Person Imitation without Paired Data via Grounded Subtasks and a Stage-Level World Model

Recent third-person imitation methods for multi-stage robot manipulation often rely on paired demonstrator and robot data, which are costly to collect for each new demonstrator and camera.

arXiv: https://arxiv.org/abs/2612.34746

#worldmodels #robotics
```

</details>

---

### [Moonwalk: Recursive Backward Suffix Grafting in a Frozen Visual World Model](https://arxiv.org/abs/2612.34362)

**Authors:** Zeev Hananis, Guy Nachshon, Gil Zorenstein

**Published:** 2026-12-21 | **Categories:** cs.LG, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.34362) | [PDF](https://arxiv.org/pdf/2612.34362)

<details>
<summary>Abstract</summary>

With a limited budget of model calls per MPC round, forward search in visual world models can miss goal-reaching actions as the planning horizon grows. Searching backward from the goal suggests how to finish, but errors accumulate over backward steps. We show that an imperfect backward predictor (20.12M parameters in a 26.52M-parameter auxiliary stack) improves planning under a fixed call budget. Moonwalk grows a backward tree from the goal to propose short action suffixes and uses latent proximity to shortlist attachment points in an independent forward tree. Within a verification budget, the...

</details>

<details>
<summary>Share</summary>

```
Moonwalk: Recursive Backward Suffix Grafting in a Frozen Visual World Model

With a limited budget of model calls per MPC round, forward search in visual world models can miss goal-reaching actions as the planning horizon grows.

arXiv: https://arxiv.org/abs/2612.34362

#worldmodels #robotics
```

</details>

---

### [How World Models Misjudge Actions: A Case Study of LeWM](https://arxiv.org/abs/2612.32755)

**Authors:** Yingjie Lei

**Published:** 2026-12-20 | **Categories:** cs.LG, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.32755) | [PDF](https://arxiv.org/pdf/2612.32755)

<details>
<summary>Abstract</summary>

World models guide planning by comparing predicted action consequences, yet the distinctions they make need not match those that matter for execution. We study this mismatch in LeWorldModel (LeWM) across Reacher, TwoRoom, Cube, and PushT through matched candidate executions and controlled interventions on physical states, commands, scoring, and output formation. Across all four tasks, realized-endpoint scoring ranks candidates better than predicted-endpoint scoring, and interventions reveal mismatches in both directions. Cube's action encoder nearly ignores differences that move the object, wh...

</details>

<details>
<summary>Share</summary>

```
How World Models Misjudge Actions: A Case Study of LeWM

World models guide planning by comparing predicted action consequences, yet the distinctions they make need not match those that matter for execution.

arXiv: https://arxiv.org/abs/2612.32755

#worldmodels #robotics
```

</details>

---

### [Demystifying Cross-Domain Policy Adaptation with World Models](https://arxiv.org/abs/2612.31964)

**Authors:** Chenyang Cao, Yifan Ruan, Ali Pesaranghader, Igor Gilitschenski, Nicholas Rhinehart

**Published:** 2026-12-19 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.31964) | [PDF](https://arxiv.org/pdf/2612.31964)

<details>
<summary>Abstract</summary>

Cross-domain policy adaptation seeks to reuse source-domain knowledge under dynamics shifts with limited target-domain interaction. Model-based methods address this problem by adapting source-pretrained world models, but we find that their apparent sample-efficiency advantage partly arises from value transfer: model-based methods often retain source-trained value functions, while model-free baselines learn critics from scratch. When we give model-free baselines the same source-trained critic, they initially adapt faster than their Dyna-style model-based counterparts. Our further analysis shows...

</details>

<details>
<summary>Share</summary>

```
Demystifying Cross-Domain Policy Adaptation with World Models

Cross-domain policy adaptation seeks to reuse source-domain knowledge under dynamics shifts with limited target-domain interaction.

arXiv: https://arxiv.org/abs/2612.31964

#worldmodels #robotics
```

</details>

---

### [Planning with Value-Aware Learned Goals for Hierarchical Reinforcement Learning](https://arxiv.org/abs/2612.31641)

**Authors:** M. Okan Araz, Haldun Balim, Na Li

**Published:** 2026-12-18 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.31641) | [PDF](https://arxiv.org/pdf/2612.31641)

<details>
<summary>Abstract</summary>

Hierarchical reinforcement learning (HRL) decomposes long-horizon decision making across temporal scales, with a high-level policy periodically specifying goals and a low-level controller realizing them through primitive actions. Departing from the conventional use of learned goal-conditioned policies for low-level control, we introduce Value-Aware Latent-Space Planning (VALP), a novel low-level policy-free framework that combines reinforcement learning for strategic decision making with world model-based planning for closed-loop control. VALP learns a compact, value-aware latent space that pr...

</details>

<details>
<summary>Share</summary>

```
Planning with Value-Aware Learned Goals for Hierarchical Reinforcement Learning

Hierarchical reinforcement learning (HRL) decomposes long-horizon decision making across temporal scales, with a high-level policy periodically specifying goals and a low-level controller realizing them through primit...

arXiv: https://arxiv.org/abs/2612.31641

#worldmodels #robotics
```

</details>

---

### [Designing JEPAs for Control: Spectral Geometry and Controllable Affine Dynamics](https://arxiv.org/abs/2612.31136)

**Authors:** Avirup Das, Jaeyoung Lee, Samuel Kaski

**Published:** 2026-12-18 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.31136) | [PDF](https://arxiv.org/pdf/2612.31136)

<details>
<summary>Abstract</summary>

Joint-embedding predictive world models learn visual representations and latent dynamics without reconstructing observations, offering a compact space for planning and optimal control. However, their suitability for control depends on the geometry of the learned coordinates and the structure of the induced dynamics. We study these properties using a relation-Dirichlet objective to shape the geometry of the learned representation. For an analytical VICReg formulation with soft anti-collapse regularization, we derive an eigengap-dependent bound characterizing the stability of the relation-define...

</details>

<details>
<summary>Share</summary>

```
Designing JEPAs for Control: Spectral Geometry and Controllable Affine Dynamics

Joint-embedding predictive world models learn visual representations and latent dynamics without reconstructing observations, offering a compact space for planning and optimal control.

arXiv: https://arxiv.org/abs/2612.31136

#worldmodels #robotics
```

</details>

---

### [Res-JEPA: Residual Prediction for Latent World Modeling](https://arxiv.org/abs/2612.30832)

**Authors:** Dongao Cai, Bohan Hou, Jiahua Dong, Jiuning Gu, Xianjing Han et al. (8 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.30832) | [PDF](https://arxiv.org/pdf/2612.30832)

<details>
<summary>Abstract</summary>

Latent world models enable visual goal-conditioned planning by predicting future latent representations conditioned on candidate action sequences. Existing latent world models typically predict complete future latent representations entangling persistent scene content with action-induced changes and making it less direct to focus on the changes that determine task progress. To address this limitation, we propose Res-JEPA, a latent world model built on residual latent dynamics modeling, which retains the current representation and explicitly predicts action-conditioned latent residuals. To enha...

</details>

<details>
<summary>Share</summary>

```
Res-JEPA: Residual Prediction for Latent World Modeling

Latent world models enable visual goal-conditioned planning by predicting future latent representations conditioned on candidate action sequences.

arXiv: https://arxiv.org/abs/2612.30832

#worldmodels #robotics
```

</details>

---

### [TacMimic: Tactile-Aware World Model Is All You Need for Dexterous Hand-Object Tracking Control](https://arxiv.org/abs/2612.30622)

**Authors:** Zhaoyang Liu, Shutong Ding, Panxin Tao, Yimiao Zhou, Jingya Wang et al. (6 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.30622) | [PDF](https://arxiv.org/pdf/2612.30622)

<details>
<summary>Abstract</summary>

Recent advances in model-based reinforcement learning (MBRL) have enabled robots to track complex motions with high precision. However, extending this success to dexterous hand-object tracking remains challenging due to its inherently contact-rich dynamics. Even subtle changes in finger actions can trigger abrupt contact transitions, making it difficult for world models to accurately capture the sensitivity of object motion to control inputs and potentially leading to unreliable gradients for policy optimization. To address this challenge, we propose TacMimic, an MBRL algorithm that learns dex...

</details>

<details>
<summary>Share</summary>

```
TacMimic: Tactile-Aware World Model Is All You Need for Dexterous Hand-Object Tracking Control

Recent advances in model-based reinforcement learning (MBRL) have enabled robots to track complex motions with high precision.

arXiv: https://arxiv.org/abs/2612.30622

#worldmodels #robotics
```

</details>

---

### [STANCE: Contact-Routed World Models for Differentiable Humanoid Control](https://arxiv.org/abs/2612.30257)

**Authors:** Xiaolei Chu, Guanren Zhou, Ziqi Wang, Khalid Mosalam

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.30257) | [PDF](https://arxiv.org/pdf/2612.30257)

<details>
<summary>Abstract</summary>

Differentiable world models promise sample-efficient humanoid control, yet stiff analytical contacts trigger stick-slip gradient spikes. Outside massive fixed-surface simulation, learned models, even grey-box rigid-body hybrids, instead suffer gradient exploitation: policies score high in imagination yet collapse in execution. A key structural cause is the unactuated floating base, whose momentum changes only via gravity and ground contacts. Because black-box networks and existing grey-box hybrids decouple base forces from supporting limbs, gradients outside visited states invent virtual pelvi...

</details>

<details>
<summary>Share</summary>

```
STANCE: Contact-Routed World Models for Differentiable Humanoid Control

Differentiable world models promise sample-efficient humanoid control, yet stiff analytical contacts trigger stick-slip gradient spikes.

arXiv: https://arxiv.org/abs/2612.30257

#worldmodels #robotics
```

</details>

---

### [CyberStudio: From GPU to PPU -- A Software and Infrastructure Architecture for Physical Intelligence](https://arxiv.org/abs/2612.30179)

**Authors:** Peng Yin, Hairong Qu, Hongyu Ma, Kai Shi, Shiqi Zhao et al. (9 authors)

**Published:** 2026-12-18 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.30179) | [PDF](https://arxiv.org/pdf/2612.30179)

<details>
<summary>Abstract</summary>

CUDA gave researchers a common way to specify work on a GPU, unlocking predictable scaling laws for digital intelligence. Robotics uses that infrastructure to train models, yet deploying intelligence into factories and laboratories stalls on a deeper bottleneck: generating, verifying, and governing physical evidence. Whereas digital compute runs on uniform silicon, physical intelligence depends on three non-interchangeable sources of reality: human interaction, physics and neural simulation, and robotic execution. We define the Physical Processing Unit (PPU) as the GPU of the physical AI era a...

</details>

<details>
<summary>Share</summary>

```
CyberStudio: From GPU to PPU -- A Software and Infrastructure Architecture for Physical Intelligence

CUDA gave researchers a common way to specify work on a GPU, unlocking predictable scaling laws for digital intelligence.

arXiv: https://arxiv.org/abs/2612.30179

#worldmodels #robotics
```

</details>

---

### [SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow](https://arxiv.org/abs/2612.38982)

**Authors:** Taekhyun Park, Minseop Kim, Sunghyun Sim, Hyerim Bae

**Published:** 2026-12-23 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.38982) | [PDF](https://arxiv.org/pdf/2612.38982)

<details>
<summary>Abstract</summary>

Visual world models still believe in Platonic Forms. A latent state is treated as an Idea, an essence of its own (svabhāva), prior to and apart from the actions it serves. Yet we uncover a Rank--Control Paradox, where states with higher effective rank or linear probe $R^2$ can yield worse control, because control depends on how a state relates to action. The paradox points to Nāgārjuna, for whom nothing has an intrinsic nature (Śūnyatā) and things exist only in mutual dependence (Pratītyasamutpāda). Taking both as design principles, we propose SunyaWM, an end-to-end World Action Model. SIGReg...

</details>

<details>
<summary>Share</summary>

```
SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow

Visual world models still believe in Platonic Forms.

arXiv: https://arxiv.org/abs/2612.38982

#worldmodels #robotics
```

</details>

---

### [RGBMimic: Direct Humanoid Control from Monocular RGB Video](https://arxiv.org/abs/2612.37182)

**Authors:** Zejian Kang, Xiangbo Wang, Xiangru Huang

**Published:** 2026-12-22 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.37182) | [PDF](https://arxiv.org/pdf/2612.37182)

<details>
<summary>Abstract</summary>

A single camera could let a performer control a remote humanoid without wearing a motion capture suit. Many systems convert the video into a reference, a sequence of poses for the robot to track. Even when the reference closely matches the performer, the robot can take shorter steps, lose the rhythm, or fall. A missed step may originate in a weight shift several commands earlier. We introduce RGBMimic, a policy that maps monocular video features directly to motor commands and learns from the motion they produce. During training, a differentiable world model predicts 20 steps of closed-loop exe...

</details>

<details>
<summary>Share</summary>

```
RGBMimic: Direct Humanoid Control from Monocular RGB Video

A single camera could let a performer control a remote humanoid without wearing a motion capture suit.

arXiv: https://arxiv.org/abs/2612.37182

#worldmodels #robotics
```

</details>

---

### [Image-Space Physical Problem Solving](https://arxiv.org/abs/2612.35777)

**Authors:** Misora Sugiyama, Toya Oyama, Hirokatsu Kataoka

**Published:** 2026-12-21 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.35777) | [PDF](https://arxiv.org/pdf/2612.35777)

<details>
<summary>Abstract</summary>

Can an image editor construct a physical intervention that works when executed? Motivated by studies of video generators and world models, we introduce WISP-Physics, a benchmark that tests static edits by replaying recovered strokes in unchanged original worlds. Eighty pairs of puzzles require holding a ball in a goal region (support) or guiding it there (redirection). Four response conditions, three editors, and two repetitions yield 3,840 outputs. The logged gemini-nano-banana-2.1 endpoint achieves automatically resolved free-draw success of 41.3% on support and 1.9% on redirection, versus 7...

</details>

<details>
<summary>Share</summary>

```
Image-Space Physical Problem Solving

Can an image editor construct a physical intervention that works when executed?

arXiv: https://arxiv.org/abs/2612.35777

#worldmodels #robotics
```

</details>

---

### [The Pygmalion Problem in Video Generation Models](https://arxiv.org/abs/2612.35704)

**Authors:** Xujun Che, Ritabrata Chakraborty, Rajatsubhra Chakraborty, Shuhan Yuan, Chenglong Fu et al. (6 authors)

**Published:** 2026-12-21 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.35704) | [PDF](https://arxiv.org/pdf/2612.35704)

<details>
<summary>Abstract</summary>

Video generation models used as world models for driving and robotics must determine which visible entities can move. They exhibit the Pygmalion problem, confusing a symbol with its referent. In our study, we find video generators animate depictions of people and animals, such as photo posters, paintings and statues, about as often as their real counterparts: in Cosmos, photo posters move in 59% of rollouts and the real ones in 57%. We study this with DualRep-Bench, a benchmark of minimal pairs that differ only in whether a subject is real or depicted, and calibrated motion detectors. Although...

</details>

<details>
<summary>Share</summary>

```
The Pygmalion Problem in Video Generation Models

Video generation models used as world models for driving and robotics must determine which visible entities can move.

arXiv: https://arxiv.org/abs/2612.35704

#worldmodels #robotics
```

</details>

---

### [Do World Models Simulate Time Internally?](https://arxiv.org/abs/2612.35304)

**Authors:** Mark Obozov

**Published:** 2026-12-21 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.35304) | [PDF](https://arxiv.org/pdf/2612.35304)

<details>
<summary>Abstract</summary>

A world model can predict the outcome of an entire plan in one call. Does it simulate the plan step by step? In transformers trained to predict the final orientation of a rotating object, we find evidence for temporal order but can rule out a simple form of simulation. If each layer passed on just the orientation at a particular step, two routes through that orientation at that step would be interchangeable. We test this by copying the activation at that layer from one run into another. Early layers best predict the effects of early changes of plan, and later layers work better for later chang...

</details>

<details>
<summary>Share</summary>

```
Do World Models Simulate Time Internally?

A world model can predict the outcome of an entire plan in one call.

arXiv: https://arxiv.org/abs/2612.35304

#worldmodels #robotics
```

</details>

---

### [LoopSync: Kinematics-Aligned Retrieval and Zero-Leakage KV Attention for Persistent Video World Models](https://arxiv.org/abs/2612.35269)

**Authors:** Shengxi Zhang, Yanpeng Hu

**Published:** 2026-12-21 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.35269) | [PDF](https://arxiv.org/pdf/2612.35269)

<details>
<summary>Abstract</summary>

Interactive video world models generate long 3D scenes chunk by chunk from camera or keyboard inputs. However, when the camera turns away and returns, frozen models often forget the scene or snap abruptly between incompatible views. Frame-level diagnosis traces this failure to two coupled causes. Across 5B-14B models, symmetric return turns overshoot by 1.39x to 4.9x, while stale recent keys and high-frequency temporal phase decay crowd out older frames inside attention. Existing pose-indexed memory systems assume accurate camera execution, so forcing recall over camera drift leaks weight into...

</details>

<details>
<summary>Share</summary>

```
LoopSync: Kinematics-Aligned Retrieval and Zero-Leakage KV Attention for Persistent Video World Models

Interactive video world models generate long 3D scenes chunk by chunk from camera or keyboard inputs.

arXiv: https://arxiv.org/abs/2612.35269

#worldmodels #robotics
```

</details>

---

### [Evaluating Direct and Latent Fallback Predictors in Budget-Constrained, Anticipatory Tool-Based Simulation Question Answering](https://arxiv.org/abs/2612.35256)

**Authors:** Yuxin Zi, Ashraf Abdul-Muumin, Tarun Kumar, Suparna Bhattacharya, Kaushik Roy et al. (6 authors)

**Published:** 2026-12-21 (updated 2026-12-23) | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.35256) | [PDF](https://arxiv.org/pdf/2612.35256)

<details>
<summary>Abstract</summary>

Simulation question answering (QA) tests how accurately a method predicts future states, object interactions, and counterfactual outcomes. Specialized tools compute exact target dynamics. Yet allowing a QA-agent to pick tools after seeing the question rewards task-specific matching rather than genuine understanding of the environment. We test world-model understanding through anticipatory, budget-constrained tool acquisition. The agent must select up to $K$ tools from the catalog using only the observed scenario before seeing the question. Because this anticipatory choice can still miss dynami...

</details>

<details>
<summary>Share</summary>

```
Evaluating Direct and Latent Fallback Predictors in Budget-Constrained, Anticipatory Tool-Based Simulation Question Answering

Simulation question answering (QA) tests how accurately a method predicts future states, object interactions, and counterfactual outcomes.

arXiv: https://arxiv.org/abs/2612.35256

#worldmodels #robotics
```

</details>

---

### [Closer is not always better: evaluating latent predictions for video world models](https://arxiv.org/abs/2612.35131)

**Authors:** Alessandro Rozza, Davide Mambelli, Juri Taresch, Lass Najmuldeen, Steven Motta

**Published:** 2026-12-21 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.35131) | [PDF](https://arxiv.org/pdf/2612.35131)

<details>
<summary>Abstract</summary>

When does a smaller error in latent space not indicate a better video forecast? We study V-JEPA 2, frozen and fine-tuned, and train DINO-Foresight on each of three video datasets. On Something-Something v2, a constant shared by all videos and V-JEPA 2 have nearly the same relative error under the training loss (0.77 and 0.76). Using the same distance to rank five continuations from videos with similar prefixes, they retrieve the correct one in 9.9% and 87.1% of cases, respectively. The constant also nearly matches the predictor's error in the V-JEPA 2 anticipation setting on Kinetics-400. Ther...

</details>

<details>
<summary>Share</summary>

```
Closer is not always better: evaluating latent predictions for video world models

When does a smaller error in latent space not indicate a better video forecast?

arXiv: https://arxiv.org/abs/2612.35131

#worldmodels #robotics
```

</details>

---

### [Angular Low-Frequency Modeling and Action Refinement for General Vision-and-Language Navigation](https://arxiv.org/abs/2612.34667)

**Authors:** Xiangzhu Kong, Shaokun Wang, Peng Zhang, Yiming Nie, Weili Guan

**Published:** 2026-12-21 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.34667) | [PDF](https://arxiv.org/pdf/2612.34667)

<details>
<summary>Abstract</summary>

Vision-and-language navigation (VLN) requires agents to ground language instructions in visual observations and make sequential navigation decisions in unseen environments. However, generalization across diverse scenes, instruction styles, and tasks, as well as sim-to-real transfer, remains challenging. We therefore propose FLARE-Nav, a Frequency-Guided Learning and Action REfinement method for General VLN, and evaluate it across these four dimensions. First, to improve spatial understanding for generalization, we introduce an \textbf{angular low-frequency spatial representation} of panoramic...

</details>

<details>
<summary>Share</summary>

```
Angular Low-Frequency Modeling and Action Refinement for General Vision-and-Language Navigation

Vision-and-language navigation (VLN) requires agents to ground language instructions in visual observations and make sequential navigation decisions in unseen environments.

arXiv: https://arxiv.org/abs/2612.34667

#worldmodels #robotics
```

</details>

---

### [KinePart: Self-Discovered Kinematic Part States for 4D Controllable Video World Models](https://arxiv.org/abs/2612.34143)

**Authors:** Quanhui Tang, Daiguo Zhou, Peng Zhang, Fei Wang, Jian Luan et al. (6 authors)

**Published:** 2026-12-21 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.34143) | [PDF](https://arxiv.org/pdf/2612.34143)

<details>
<summary>Abstract</summary>

Video world models require precise, disentangled 3D control over both camera ego-motion and dynamic foreground objects. However, existing 3D-aware frameworks typically represent each object as a single monolithic proxy, leaving fine-grained articulated motion to the generative prior, while point-based and parametric alternatives either lack compact part-level handles or remain restricted to specific categories. We introduce KinePart, a video world model for part-level 4D control that jointly directs camera trajectories and articulated part dynamics from a reference image. At the core of our ap...

</details>

<details>
<summary>Share</summary>

```
KinePart: Self-Discovered Kinematic Part States for 4D Controllable Video World Models

Video world models require precise, disentangled 3D control over both camera ego-motion and dynamic foreground objects.

arXiv: https://arxiv.org/abs/2612.34143

#worldmodels #robotics
```

</details>

---

### [WorldState: Scalable Implicit Memory for Interactive Video World Models](https://arxiv.org/abs/2612.34122)

**Authors:** Wenbo Nie, Xuanyang Zhang, Lehan He, Wei Cheng, Xianfang Zeng et al. (7 authors)

**Published:** 2026-12-21 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.34122) | [PDF](https://arxiv.org/pdf/2612.34122)

<details>
<summary>Abstract</summary>

Interactive video world models generate videos conditioned on user inputs and camera movements. Long-horizon interaction requires these models to preserve previously generated environments and recover historically consistent content during spatial revisits. Explicit memories either require growing storage and retrieval or rely on potentially inaccurate geometric estimates. Recurrent linear memory offers a compact alternative but suffers from imbalanced frame-wise updates and fixed capacity: spatial normalization weakens erasure relative to writing, while a single state cannot scale with video...

</details>

<details>
<summary>Share</summary>

```
WorldState: Scalable Implicit Memory for Interactive Video World Models

Interactive video world models generate videos conditioned on user inputs and camera movements.

arXiv: https://arxiv.org/abs/2612.34122

#worldmodels #robotics
```

</details>

---

### [An autoregressive latent world model for forecasting three-dimensional CO2 storage states between monitoring surveys](https://arxiv.org/abs/2612.33459)

**Authors:** Chaohua Liang, Jun Matsushima

**Published:** 2026-12-20 | **Categories:** physics.geo-ph, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.33459) | [PDF](https://arxiv.org/pdf/2612.33459)

<details>
<summary>Abstract</summary>

An autoregressive world model for predicting the multiyear evolution of subsurface CO2 storage systems is developed and evaluated. The proposed framework learns the spatiotemporal dynamics of multiphase flow from physically consistent reservoir simulations, enabling autonomous prediction of evolving subsurface states between two observations without repeatedly solving the governing flow equations. The model is trained on 35 numerical realizations of a geologically layered, Sleipner-inspired CO2 storage system and predicts the evolution of gas saturation, pressure and gas-phase CO2 density on t...

</details>

<details>
<summary>Share</summary>

```
An autoregressive latent world model for forecasting three-dimensional CO2 storage states between monitoring surveys

An autoregressive world model for predicting the multiyear evolution of subsurface CO2 storage systems is developed and evaluated.

arXiv: https://arxiv.org/abs/2612.33459

#worldmodels #robotics
```

</details>

---

### [Minimally Intrusive Distribution Regularization for End-to-End Latent World Models](https://arxiv.org/abs/2612.32733)

**Authors:** Zhongliang Yu, Xiqiao Zhao

**Published:** 2026-12-20 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.32733) | [PDF](https://arxiv.org/pdf/2612.32733)

<details>
<summary>Abstract</summary>

End-to-end latent world models learn forward environment dynamics directly from raw pixels without decoders, rewards, or frozen vision backbones, enabling robotic planning and control. Without explicit regularization, however, joint encoder-predictor training collapses to trivial constant embeddings, so end-to-end world models typically rely on distribution regularization to prevent collapse. Because a distribution regularizer carries no dynamics semantics, this creates a fundamental conflict with forward prediction: weak constraints fail to prevent collapse, whereas overly strong constraints...

</details>

<details>
<summary>Share</summary>

```
Minimally Intrusive Distribution Regularization for End-to-End Latent World Models

End-to-end latent world models learn forward environment dynamics directly from raw pixels without decoders, rewards, or frozen vision backbones, enabling robotic planning and control.

arXiv: https://arxiv.org/abs/2612.32733

#worldmodels #robotics
```

</details>

---

### [A scalable architecture for learning economic world models](https://arxiv.org/abs/2612.31123)

**Authors:** Arnau Quera-Bofarull, Sebastian Towers, Sophia Davies, Maarten Scholl, José Moran et al. (11 authors)

**Published:** 2026-12-18 | **Categories:** cs.AI, econ.GN, stat.ML | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.31123) | [PDF](https://arxiv.org/pdf/2612.31123)

<details>
<summary>Abstract</summary>

The economy is an evolving self-organized complex adaptive system for which improvements in prediction and control would enable better public policy, business, and financial decisions. Despite this, the accuracy of macroeconomic forecasts has hardly improved in the last fifty years. While the AI revolution has led to breakthroughs in many other domains, this has not yet happened in economics. This paper discusses the challenges in applying machine learning and inference to economic phenomena and then proposes a methodology for constructing economic world models that can potentially make learni...

</details>

<details>
<summary>Share</summary>

```
A scalable architecture for learning economic world models

The economy is an evolving self-organized complex adaptive system for which improvements in prediction and control would enable better public policy, business, and financial decisions.

arXiv: https://arxiv.org/abs/2612.31123

#worldmodels #robotics
```

</details>

---

### [Propagation-Aware Roll-in Training for Long-Horizon World Model Prediction](https://arxiv.org/abs/2612.30937)

**Authors:** Yunxuan Fang, Zeshan Ma, Yangyang Zuo

**Published:** 2026-12-18 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.30937) | [PDF](https://arxiv.org/pdf/2612.30937)

<details>
<summary>Abstract</summary>

World models support planning and decision-making by predicting the future consequences of actions, yet their reliability over extended horizons depends on how errors evolve under recursive prediction. We investigate this process by separating newly introduced prediction errors from the propagation of existing errors and distinguishing physical perturbations from model-generated deviations. This analysis motivates propagation-aware roll-in training (PAT), which augments multi-step dynamics training with offline predictions from a frozen reference model, paired with the time-aligned continuatio...

</details>

<details>
<summary>Share</summary>

```
Propagation-Aware Roll-in Training for Long-Horizon World Model Prediction

World models support planning and decision-making by predicting the future consequences of actions, yet their reliability over extended horizons depends on how errors evolve under recursive prediction.

arXiv: https://arxiv.org/abs/2612.30937

#worldmodels #robotics
```

</details>

---

### [UniTra: Learning Unified Transition Representations for Latent World Models](https://arxiv.org/abs/2612.31430)

**Authors:** Chensheng Wang, Yunfan Li, Boyun Li, Peng Hu, Yuanbiao Gou et al. (6 authors)

**Published:** 2026-12-18 | **Categories:** cs.LG, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.31430) | [PDF](https://arxiv.org/pdf/2612.31430)

<details>
<summary>Abstract</summary>

World models commonly learn forward dynamics by predicting future states from current states and actions. Yet the same interaction can also be formulated through inverse dynamics, which infers the action from the initial and resulting states, and backward dynamics, which infers the initial state from the action and resulting state. These formulations capture different environment dynamics underlying the same interaction, raising the question of whether they reveal a shared underlying dynamical structure. To answer this question, we propose UniTra, a transition-centric representation learning f...

</details>

<details>
<summary>Share</summary>

```
UniTra: Learning Unified Transition Representations for Latent World Models

World models commonly learn forward dynamics by predicting future states from current states and actions.

arXiv: https://arxiv.org/abs/2612.31430

#worldmodels #robotics
```

</details>

---

### [Learning World Dynamics from Deblurring Discrepancy for Hand Trajectory Prediction](https://arxiv.org/abs/2612.30000)

**Authors:** Junyi Ma, Haoran Yang, Guanzhong Sun, Yuchen Xie, Erhang Zhang et al. (9 authors)

**Published:** 2026-12-18 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.30000) | [PDF](https://arxiv.org/pdf/2612.30000)

<details>
<summary>Abstract</summary>

Predicting human hand trajectories in egocentric views is crucial for mixed reality and human-robot collaboration. It enables autonomous systems to anticipate human intent and support timely interaction. However, this task remains challenging in dynamic interaction scenes, where moving objects and flexible hand adjustments introduce complex interaction dynamics. World models offer a promising way to address this challenge by modeling and predicting future world states beyond hand positions. Nonetheless, pronounced motion blur from fast hand-object motion and rapid viewpoint changes disturbs th...

</details>

<details>
<summary>Share</summary>

```
Learning World Dynamics from Deblurring Discrepancy for Hand Trajectory Prediction

Predicting human hand trajectories in egocentric views is crucial for mixed reality and human-robot collaboration.

arXiv: https://arxiv.org/abs/2612.30000

#worldmodels #robotics
```

</details>

---

### [Post-training World Models for Control](https://arxiv.org/abs/2612.29520)

**Authors:** Francesco Capuano, Tanish Baranwal, James Harvey, Alex Goldie, Uljad Berdica et al. (11 authors)

**Published:** 2026-12-17 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.29520) | [PDF](https://arxiv.org/pdf/2612.29520)

<details>
<summary>Abstract</summary>

The premise of Joint Embedding Predictive Architecture World Models (JEPA WMs) is to enable planning by predicting dynamics in latent space. Yet JEPA WMs are never trained for planning itself, so prior works focusing on downstream performance rely on hand-engineered modifications deemed useful for control, such as using expert demonstrations, auxiliary loss terms, or more sophisticated planners. In contrast, we present a recipe to directly train WMs for planning: first, learn environmental dynamics from offline data via a standard JEPA objective; then, post-train for downstream performance usi...

</details>

<details>
<summary>Share</summary>

```
Post-training World Models for Control

The premise of Joint Embedding Predictive Architecture World Models (JEPA WMs) is to enable planning by predicting dynamics in latent space.

arXiv: https://arxiv.org/abs/2612.29520

#worldmodels #robotics
```

</details>

---

### [Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring](https://arxiv.org/abs/2612.29444)

**Authors:** Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker, Muhammad Haris Khan, Salman Khan et al. (6 authors)

**Published:** 2026-12-17 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.29444) | [PDF](https://arxiv.org/pdf/2612.29444)

<details>
<summary>Abstract</summary>

Video world models require many expensive neural evaluations along their sampling trajectories. Caching skips some of them, but each approximate output alters the subsequent trajectory, and its error is unobservable precisely when the evaluation is skipped. We introduce the Defect-Adaptive Reanchoring Controller (DARC), a training-free method that uses every fresh evaluation twice: as an anchor for predicting complete model outputs, and as feedback on the forecast it replaces. DARC predicts outputs from recent anchors using latent-state and timestep geometry, calibrates this predictor from pre...

</details>

<details>
<summary>Share</summary>

```
Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring

Video world models require many expensive neural evaluations along their sampling trajectories.

arXiv: https://arxiv.org/abs/2612.29444

#worldmodels #robotics
```

</details>

---

### [LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models](https://arxiv.org/abs/2612.28941)

**Authors:** Meihao Fan, Yuanlong Larry Di, Hongyang Cheng, Sicheng Hu, Jiaming Wang et al. (20 authors)

**Published:** 2026-12-17 (updated 2026-12-19) | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.28941) | [PDF](https://arxiv.org/pdf/2612.28941)

<details>
<summary>Abstract</summary>

Video world models (VWMs) must remember how past interactions changed the world to simulate its subsequent evolution. We study interaction-induced state memory: retaining the latest valid object states and recovering them upon subsequent revelation. Extended histories, multiple memory targets, distracting events, similar objects, and repeated state updates challenge this capability. Existing benchmarks primarily assess scene consistency or state evolution, leaving interaction-induced state recovery under these conditions underexplored. We introduce LotusTea-Bench, a benchmark for this capabili...

</details>

<details>
<summary>Share</summary>

```
LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models

Video world models (VWMs) must remember how past interactions changed the world to simulate its subsequent evolution.

arXiv: https://arxiv.org/abs/2612.28941

#worldmodels #robotics
```

</details>

---

### [UX-JEPA: Dense Features and World Modeling for Variable-Rate User Web Sessions](https://arxiv.org/abs/2612.28897)

**Authors:** Nicholas Waltz, Robbie Coomber, Marcus Hof, Alex Lebedev

**Published:** 2026-12-17 | **Categories:** cs.CV, stat.ML | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.28897) | [PDF](https://arxiv.org/pdf/2612.28897)

<details>
<summary>Abstract</summary>

Self-supervised visual encoders like DINOv3 and V-JEPA 2.1 produce strong semantic representations on natural images and video, yet are a poor fit for user session recordings of web interfaces, where semantic content is sparse against flat backgrounds and visual changes are aperiodic and driven by actions. This limits their downstream use in multimodal LLMs that have to reason over long web recordings to understand user experience (UX). We introduce UX-JEPA, a self-supervised visual encoder trained on large-scale user web session recordings and webpage snapshots that learns dense spatio-tempor...

</details>

<details>
<summary>Share</summary>

```
UX-JEPA: Dense Features and World Modeling for Variable-Rate User Web Sessions

Self-supervised visual encoders like DINOv3 and V-JEPA 2.1 produce strong semantic representations on natural images and video, yet are a poor fit for user session recordings of web interfaces, where semantic content...

arXiv: https://arxiv.org/abs/2612.28897

#worldmodels #robotics
```

</details>

---

### [Decoupled Latent Dynamics for Reconstruction-Free World Models](https://arxiv.org/abs/2612.28582)

**Authors:** Jiahua Ma, Qibin Hu, Yiran Qin, Xuyang Li, Wangxin Liu et al. (7 authors)

**Published:** 2026-12-17 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.28582) | [PDF](https://arxiv.org/pdf/2612.28582)

<details>
<summary>Abstract</summary>

JEPA-based latent world models enable efficient planning by predicting compact future representations without pixel-level reconstruction. However, existing approaches typically apply a uniform next-latent-state prediction mechanism to predictive factors with different temporal properties. This tends to favor globally predictive features at the expense of fine-grained spatial information, producing rollouts that remain globally coherent but are inaccurate in local geometry and spatial configuration. We propose DeWM (Decoupled Latent World Model), a reconstruction-free world model designed to or...

</details>

<details>
<summary>Share</summary>

```
Decoupled Latent Dynamics for Reconstruction-Free World Models

JEPA-based latent world models enable efficient planning by predicting compact future representations without pixel-level reconstruction.

arXiv: https://arxiv.org/abs/2612.28582

#worldmodels #robotics
```

</details>

---

### [Nambu World Model with Volume Preservation](https://arxiv.org/abs/2612.28314)

**Authors:** Zhouyang Yu, Xiangteng Zhang, Haimingyue Zhang, Yao Lyu, Yang Guan et al. (6 authors)

**Published:** 2026-12-17 (updated 2026-12-21) | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.28314) | [PDF](https://arxiv.org/pdf/2612.28314)

<details>
<summary>Abstract</summary>

World models learn predictive representations of environmental dynamics, but unconstrained latent transitions can distort state distributions and accumulate errors over long horizons. We propose Nambu World Model (NWM), which explicitly incorporates multiple invariants to better constrain the learning of physical dynamics. The learned Nambu dynamics preserve latent volume, providing a structural constraint against latent volume collapse in long-horizon world-model rollouts. To retain this property under discretization, we adopt a volume-preserving Strang splitting scheme that exactly preserves...

</details>

<details>
<summary>Share</summary>

```
Nambu World Model with Volume Preservation

World models learn predictive representations of environmental dynamics, but unconstrained latent transitions can distort state distributions and accumulate errors over long horizons.

arXiv: https://arxiv.org/abs/2612.28314

#worldmodels #robotics
```

</details>

---

### [Quiet Multi-Agent Systems via Predictive World Modeling and Selective Communications](https://arxiv.org/abs/2612.35942)

**Authors:** Anthony Goeckner, Justin Yao Liu, Zhian Ruan, Alessandro Pinto, Qi Zhu

**Published:** 2026-12-21 | **Categories:** cs.MA, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.35942) | [PDF](https://arxiv.org/pdf/2612.35942)

<details>
<summary>Abstract</summary>

For a multi-agent system to achieve global objectives, agents must coordinate their actions amongst themselves. Existing methods often use extensive inter-agent communication to achieve this or rely on accurate knowledge of the global system state. However, communication can often be expensive or even carry risk. Therefore, we aim to achieve decentralized multi-agent/multi-robot cooperation in a partially observable environment using only limited communications when needed. To this end, we design a predictive world model which is capable of uncertainty quantification, and we use this model to...

</details>

<details>
<summary>Share</summary>

```
Quiet Multi-Agent Systems via Predictive World Modeling and Selective Communications

For a multi-agent system to achieve global objectives, agents must coordinate their actions amongst themselves.

arXiv: https://arxiv.org/abs/2612.35942

#worldmodels #robotics
```

</details>

---

### [From Dive to Rise: Motion-Driven Humanoid Goalkeeping with Diving Saves and Whole-Body Recovery](https://arxiv.org/abs/2612.35238)

**Authors:** Shihe Zhou, Yichao Zhong, Haoguang Mai, Zhiqiang Zhang, Hongyang Li et al. (6 authors)

**Published:** 2026-12-21 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.35238) | [PDF](https://arxiv.org/pdf/2612.35238)

<details>
<summary>Abstract</summary>

Humanoid goalkeeping needs fast ball prediction, dynamic whole-body saves that may end on the ground, and a way back up for the next shot. We present a goalkeeping system for the Booster K1 humanoid that dives for hand-thrown balls, gets up after the dive, and hands over to walking, without motion capture and without a camera in the loop. A LiDAR behind the goal tracks the ball and three markers on the robot. A ballistic $χ^2$ test finds the moment the ball leaves the thrower's hand, and only then does a Kalman filter predict where and when the ball will cross the save plane; this avoids the m...

</details>

<details>
<summary>Share</summary>

```
From Dive to Rise: Motion-Driven Humanoid Goalkeeping with Diving Saves and Whole-Body Recovery

Humanoid goalkeeping needs fast ball prediction, dynamic whole-body saves that may end on the ground, and a way back up for the next shot.

arXiv: https://arxiv.org/abs/2612.35238

#worldmodels #robotics
```

</details>

---

### [CadenceKV: Efficient Long-Horizon Robotic World Modeling via Predictive KV Cache Offloading](https://arxiv.org/abs/2612.31771)

**Authors:** Yangming Zhang, Siyi Wu, Yuanbin Man, Miao Yin

**Published:** 2026-12-19 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.31771) | [PDF](https://arxiv.org/pdf/2612.31771)

<details>
<summary>Abstract</summary>

Robotic world models support planning by predicting how a scene will change as a robot acts. A longer attention window lets the model use earlier observations to keep its predictions consistent over time. It also requires a larger key-value (KV) cache. Offloading older KV states to host memory saves GPU memory, but fetching them only after each layer computes its attention query can stall generation. We introduce CadenceKV, a training-free framework for predictive KV offloading in autoregressive video diffusion. Its multi-timescale predictor uses attention scores from the preceding chunk to pr...

</details>

<details>
<summary>Share</summary>

```
CadenceKV: Efficient Long-Horizon Robotic World Modeling via Predictive KV Cache Offloading

Robotic world models support planning by predicting how a scene will change as a robot acts.

arXiv: https://arxiv.org/abs/2612.31771

#worldmodels #robotics
```

</details>

---

### [SkipDreaming: Renderless Closed-Loop Training for End-to-End Driving](https://arxiv.org/abs/2612.29704)

**Authors:** Edoardo Palladin, Parker Ewen, Dmitriy Rivkin, Behdad Chalaki, Mario Bijelic et al. (6 authors)

**Published:** 2026-12-17 | **Categories:** cs.CV, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.29704) | [PDF](https://arxiv.org/pdf/2612.29704)

<details>
<summary>Abstract</summary>

End-to-end (E2E) autonomous driving models map raw sensor observations directly to actions, reducing reliance on hand-designed interfaces between perception, prediction, and planning. Scaling their training in closed-loop (CL) simulation requires synthesizing these observations through video world models or neural rendering and re-encoding sensor information at every step, incurring in substantial computational costs, limiting training scale. We introduce SkipDreaming, a renderless CL simulation approach that skips pixel-level rendering with direct synthesis of the driving model's perceptual l...

</details>

<details>
<summary>Share</summary>

```
SkipDreaming: Renderless Closed-Loop Training for End-to-End Driving

End-to-end (E2E) autonomous driving models map raw sensor observations directly to actions, reducing reliance on hand-designed interfaces between perception, prediction, and planning.

arXiv: https://arxiv.org/abs/2612.29704

#worldmodels #robotics
```

</details>

---

### [ShadowMimic: Structured Adaptation of Humanoid Motion Trackers via a Frozen Proprioceptive Predictor](https://arxiv.org/abs/2612.29589)

**Authors:** Fangcheng Jin, Yuqi Wang, Xiaoze Yuan, Guodong Yang, Zhengtao Zhang et al. (11 authors)

**Published:** 2026-12-17 (updated 2026-12-21) | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.29589) | [PDF](https://arxiv.org/pdf/2612.29589)

<details>
<summary>Abstract</summary>

World-model humanoid trackers can now train on a single GPU, yet their training transition models rely on privileged simulator states and cannot be applied directly to onboard IMU and encoder logs. We present ShadowMimic, which decouples the privileged training world model from an independently calibrated, frozen proprioceptive predictor reused across two timescales: lightweight online delay compensation and rollout-free fitting of a control-effective actuator surrogate from short onboard logs without motion capture or torque sensors. Using the fitted surrogate for offline policy fine-tuning i...

</details>

<details>
<summary>Share</summary>

```
ShadowMimic: Structured Adaptation of Humanoid Motion Trackers via a Frozen Proprioceptive Predictor

World-model humanoid trackers can now train on a single GPU, yet their training transition models rely on privileged simulator states and cannot be applied directly to onboard IMU and encoder logs.

arXiv: https://arxiv.org/abs/2612.29589

#worldmodels #robotics
```

</details>

---

### [URA: Universal Real-World Adaptation for Humanoid Motion Tracking in Minutes](https://arxiv.org/abs/2612.29055)

**Authors:** Haozhe Jia, Yufan Zhou, Chunlin Peng, Youcheng Fan, Yuan Zhang et al. (13 authors)

**Published:** 2026-12-17 (updated 2026-12-21) | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.29055) | [PDF](https://arxiv.org/pdf/2612.29055)

<details>
<summary>Abstract</summary>

Humanoid motion trackers trained in simulation can lose accuracy on real hardware due to dynamics mismatches. We present URA (Universal Real-World Adaptation), which improves existing trackers from minutes of real experience without repeated simulator tuning. Our key idea is to retain dynamics knowledge acquired across humanoid embodiments as a reusable adaptation prior. URA builds on a privilege-free World-Action-Value (WAV) transformer pretrained across 61 humanoids to infer dynamics from proprioceptive history and robot physical descriptors. Limited real rollouts calibrate its world model,...

</details>

<details>
<summary>Share</summary>

```
URA: Universal Real-World Adaptation for Humanoid Motion Tracking in Minutes

Humanoid motion trackers trained in simulation can lose accuracy on real hardware due to dynamics mismatches.

arXiv: https://arxiv.org/abs/2612.29055

#worldmodels #robotics
```

</details>

---

### [Experience Prompting: In-context Adaptation to Object Physics in Video Models](https://arxiv.org/abs/2612.34022)

**Authors:** Zitian Tang, Jerry Xia, Yinghua Zhou, Evan Luo, Maria Yan Ma et al. (9 authors)

**Published:** 2026-12-21 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.34022) | [PDF](https://arxiv.org/pdf/2612.34022)

<details>
<summary>Abstract</summary>

Video generative models hold great promise as visual world models for embodied agents. However, their predictions rely largely on appearance priors from pre-training (e.g., how brittle an object looks in a static image), rather than on the agent's visual experience with the objects at hand and the physical properties it reveals. We introduce in-context adaptation to object physics, a new task in which a video model must base its predictions on observed physical behavior. Given one or more reference videos showing how objects respond to physical interactions, the model generates videos of the s...

</details>

<details>
<summary>Share</summary>

```
Experience Prompting: In-context Adaptation to Object Physics in Video Models

Video generative models hold great promise as visual world models for embodied agents.

arXiv: https://arxiv.org/abs/2612.34022

#worldmodels #robotics
```

</details>

---

### [Masked Video-Action Prediction](https://arxiv.org/abs/2612.29977)

**Authors:** Zihan Jin, Dongze Ye, Shawn Li, Yuehan Qin, Defu Cao et al. (6 authors)

**Published:** 2026-12-18 | **Categories:** cs.CV, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.29977) | [PDF](https://arxiv.org/pdf/2612.29977)

<details>
<summary>Abstract</summary>

Actions are not merely conditions of a world model; they are part of the world being modeled. Today's latent world models learn a single mapping: given the current frame and an action, predict the next frame. Inferring the action behind a transition then needs a separate inverse dynamics model, and planning needs a policy head or thousands of sampled rollouts. We introduce the Video-Action Joint Predictor (VAJP), which writes a trajectory as one interleaved sequence of frames and actions and trains a single bidirectional Transformer to fill in whatever is masked. Masking the future gives forwa...

</details>

<details>
<summary>Share</summary>

```
Masked Video-Action Prediction

Actions are not merely conditions of a world model; they are part of the world being modeled.

arXiv: https://arxiv.org/abs/2612.29977

#worldmodels #robotics
```

</details>

---

### [DiPA-WM: Diffusion Policy Adaptation with Continual World Modeling](https://arxiv.org/abs/2612.29789)

**Authors:** Imran Adham, Hang Wang, Boqi Zhao, Shatadal Mishra, Ahmadreza Moradipari et al. (7 authors)

**Published:** 2026-12-17 | **Categories:** cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.29789) | [PDF](https://arxiv.org/pdf/2612.29789)

<details>
<summary>Abstract</summary>

World models enable sample-efficient policy learning by allowing agents to optimize action decisions through rollouts based on physical environment representation. In the offline-to-online reinforcement learning setting, the data distribution often shifts as the policy improves, requiring the world model to continuously adapt to on-policy data. In this work, we propose DiPA-WM (Diffusion Policy Adaptation with Continual World Modeling), which addresses this tension through a factorized two-stage design, outlined as follows. In Stage 1, the world model is pretrained on offline data and a 1-step...

</details>

<details>
<summary>Share</summary>

```
DiPA-WM: Diffusion Policy Adaptation with Continual World Modeling

World models enable sample-efficient policy learning by allowing agents to optimize action decisions through rollouts based on physical environment representation.

arXiv: https://arxiv.org/abs/2612.29789

#worldmodels #robotics
```

</details>

---

### [End-to-End Driving via Decoupled Camera-LiDAR World Modeling](https://arxiv.org/abs/2612.28093)

**Authors:** Mengxu Ma

**Published:** 2026-12-17 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.28093) | [PDF](https://arxiv.org/pdf/2612.28093)

<details>
<summary>Abstract</summary>

Even with 3D LiDAR, end-to-end driving models can fail when minor 2D visual cues such as brake lights are obscured. Across 118 unseen traffic queues, dimming only the lead brake lights (0.24% of front-camera pixels) drops camera-LiDAR planning scores (PDMS) by 13.6 to 36.8 points despite untouched LiDAR and intact current-frame detection. Single-frame LiDAR lacks velocity cues and pushes training onto brake lights, while tight fusion lets those 2D cues override 3D geometry in future scene representations. We propose ClearDrive, which decouples camera-LiDAR world modeling into a training-time d...

</details>

<details>
<summary>Share</summary>

```
End-to-End Driving via Decoupled Camera-LiDAR World Modeling

Even with 3D LiDAR, end-to-end driving models can fail when minor 2D visual cues such as brake lights are obscured.

arXiv: https://arxiv.org/abs/2612.28093

#worldmodels #robotics
```

</details>

---

### [EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis](https://arxiv.org/abs/2612.29131)

**Authors:** Yifan Zhou, Wenhao Wang, Ruiwen Hu, Yaxin Du, Yijun Lu et al. (7 authors)

**Published:** 2026-12-17 | **Categories:** cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world simulator" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.29131) | [PDF](https://arxiv.org/pdf/2612.29131)

<details>
<summary>Abstract</summary>

Automated data synthesis helps improve LLMs on long-horizon tool-use tasks, yet existing methods often fail to target specific weaknesses while relying on costly executable environments. To address these limitations, we propose \textsc{EvoSynth}, a self-evolving, execution-free data synthesis framework that can dynamically adjust the synthetic distribution of training data based on the current capabilities and weaknesses of the model. \textsc{EvoSynth} maintains a hierarchical capability evolution tree (HCET), by analyzing the model's evaluation failures, refining the generalized capability no...

</details>

<details>
<summary>Share</summary>

```
EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis

Automated data synthesis helps improve LLMs on long-horizon tool-use tasks, yet existing methods often fail to target specific weaknesses while relying on costly executable environments.

arXiv: https://arxiv.org/abs/2612.29131

#worldmodels #robotics
```

</details>

---
