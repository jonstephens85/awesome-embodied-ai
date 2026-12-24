# What's New

Papers discovered in the run at **2026-12-24 21:02 UTC**.

**New this run:** 19

[Dashboard](../docs/index.html) · [Back to Home](../README.md)

---

## Egocentric Data (1)

### [Ego2Dex: Learning Dexterous Manipulation through Shared Human-Robot Hand Latents](https://arxiv.org/abs/2612.39252)

**Authors:** Qingyu Fan, Yong Wang, Lei Zhou, Jinkun Hao, Tianyu Wang et al. (10 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric human" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.39252) | [PDF](https://arxiv.org/pdf/2612.39252) | [Project Page](https://robbyant-research.github.io/Ego2Dex/)

<details>
<summary>Abstract</summary>

Collecting robot demonstrations for dexterous manipulation at scale is costly. Egocentric human demonstrations capture diverse hand-object interactions and provide scalable supervision for policy pretraining. However, transferring human hand-motion supervision to multiple robot hands requires an action interface that connects human poses with robot-specific control spaces. We present Ego2Dex, a framework that preserves human hand-pose supervision during pretraining while enabling adaptation to multiple dexterous robot hands through a shared hand latent space. Hand-specific Transformer encoders...

</details>

<details>
<summary>Share</summary>

```
Ego2Dex: Learning Dexterous Manipulation through Shared Human-Robot Hand Latents

Collecting robot demonstrations for dexterous manipulation at scale is costly.

arXiv: https://arxiv.org/abs/2612.39252
Project page: https://robbyant-research.github.io/Ego2Dex/

#egocentric #robotlearning
```

</details>

---

## Vision-Language-Action Models (5)

### [NUDGE: Efficient Structured Action Correction for Vision-Language-Action Models under Latency](https://arxiv.org/abs/2612.38437)

**Authors:** Youngjin Hong, Tian Xie, Mingen Li, Hantao Ye, Ross Worobel et al. (8 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★★★★

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; code repo; posted in last 2 days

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

### [MARLIN-VLA: Motion-Aware Representation Learning with Intermediate-Layer Networks for Disturbed Docking](https://arxiv.org/abs/2612.39048)

**Authors:** Qiulin Ding, Yue Jin, Aoming Liang, Wenkang Ji, Dashuai Chen et al. (11 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; posted in last 2 days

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

### [ReTranDrive: A Reinforced Transition-Aware Framework for Vision-Language-Action Autonomous Driving](https://arxiv.org/abs/2612.38559)

**Authors:** Rongjing Wang, Ji Song, Hao Chen, Yanghui Lin, Liang Zheng et al. (7 authors)

**Published:** 2026-12-23 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; code repo; posted in last 2 days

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

### [Driving-OPD: Learning Complementary Driving Experts with Reward Variance-Aware RL and On-Policy Distillation](https://arxiv.org/abs/2612.38396)

**Authors:** Zhiqi Xia, Yihuan Wang, Jinlong Hu, Yikang Zhou, Congliang Li et al. (10 authors)

**Published:** 2026-12-23 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

### [Trust Region Q-Adjoint Matching on Product Manifolds for Genarative Reinforcement Learning](https://arxiv.org/abs/2612.38580)

**Authors:** Wuhao Wang, Aoxiang Liu, Zhiyong Chen

**Published:** 2026-12-23 | **Categories:** cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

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

## World Models (13)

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
