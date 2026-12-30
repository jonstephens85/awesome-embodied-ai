# World Models

Papers on world models for robotics, video prediction, interactive simulation, and planning.

**Last updated:** 2026-12-30 21:49 UTC

**Papers shown:** 74 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [IC$^2$: Imagine-Compare-Correct Planning with World Models for Aerial Image-Goal Navigation](https://arxiv.org/abs/2612.38689)

**Authors:** Hong Hong, Feiyu Liao, Haitao Wang, Guowei Zou, Yukun Qian et al. (6 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★★

**Why surfaced:** "world model" in title; project page; code repo; robotics / embodied focus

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

### [JEPA's Last Exam: Benchmarking Decision-Relevant Distinctions in World Models](https://arxiv.org/abs/2612.45727)

**Authors:** Zhewen He, Junyi Hu, Jiazhao Liang, Haomian Huang, Yi Fang

**Published:** 2026-12-29 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.45727) | [PDF](https://arxiv.org/pdf/2612.45727) | [Project Page](https://openhe-hub.github.io/jepa-le/) | [Code](https://github.com/openhe-hub/jepa-le)

<details>
<summary>Abstract</summary>

A world model that predicts in representation space is free to discard detail, but a decision fails when the discarded detail is what separates two outcomes. We introduce JEPA's Last Exam (JLE), a benchmark of which distinctions survive prediction and which of them a decision can use. It poses six questions about state, history, action, reuse, goals and risk in six domains, over 1,300 temporal records and controlled simulator branches, and evaluates 36 checkpoints. Questions come in pairs that share their candidates and require opposite answers, so a fixed preference cannot pass for understand...

</details>

<details>
<summary>Share</summary>

```
JEPA's Last Exam: Benchmarking Decision-Relevant Distinctions in World Models

A world model that predicts in representation space is free to discard detail, but a decision fails when the discarded detail is what separates two outcomes.

arXiv: https://arxiv.org/abs/2612.45727
Project page: https://openhe-hub.github.io/jepa-le/
Code: https://github.com/openhe-hub/jepa-le

#worldmodels #robotics
```

</details>

---

### [SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation](https://arxiv.org/abs/2612.40948)

**Authors:** Wenzhi He, Yang Li

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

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

### [MV-JEPA: A World Model for Planning across Observation Conditions](https://arxiv.org/abs/2612.39254)

**Authors:** Kaibo Xiang, Qingfeng Liu

**Published:** 2026-12-23 | **Categories:** cs.LG, cs.AI, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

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

### [ERP-JEPA: A Latent World Model for Planning in Enterprise Software](https://arxiv.org/abs/2612.38630)

**Authors:** Ayush Adarsh, Harshit Samrat, Abhay Shukla, Shivam Kumar, Devyesh Tandon et al. (6 authors)

**Published:** 2026-12-23 (updated 2026-12-29) | **Categories:** cs.AI, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.38630) | [PDF](https://arxiv.org/pdf/2612.38630) | [Code](https://github.com/RuntimeAgentlabs/ERP-JEPA)

<details>
<summary>Abstract</summary>

Enterprise software hides most of its state: one action can change the visible page while also moving stock, posting ledger entries or breaking a business rule that no page shows. A language-model agent that operates such software through its interface (a computer-use agent) learns whether a plan works only by carrying it out, and a wrong step leaves submitted documents, stock movements and ledger entries that cannot simply be undone. We present ERP-JEPA, a 19.7-million-parameter action-conditioned joint-embedding world model that reads the pages a task starts from, together with the stock and...

</details>

<details>
<summary>Share</summary>

```
ERP-JEPA: A Latent World Model for Planning in Enterprise Software

Enterprise software hides most of its state: one action can change the visible page while also moving stock, posting ledger entries or breaking a business rule that no page shows.

arXiv: https://arxiv.org/abs/2612.38630
Code: https://github.com/RuntimeAgentlabs/ERP-JEPA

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

### [Motion World Models for Robot Control](https://arxiv.org/abs/2612.41448)

**Authors:** Xiang Li, Yichi Zhang, Kanchana Ranasinghe, Ryan Burgert, Michael S. Ryoo

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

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

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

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

### [DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models](https://arxiv.org/abs/2612.39173)

**Authors:** Haobo Li, Yanhong Zeng, Zeyu Lou, ZePeng Lin, Haoran Qian et al. (9 authors)

**Published:** 2026-12-23 (updated 2026-12-24) | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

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

**Published:** 2026-12-23 (updated 2026-12-28) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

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

### [OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](https://arxiv.org/abs/2612.46525)

**Authors:** Bohan Li, Hongsi Liu, Shu Han, Baorui Peng, Hu Zhu et al. (10 authors)

**Published:** 2026-12-29 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.46525) | [PDF](https://arxiv.org/pdf/2612.46525) | [Project Page](https://omninwm-fast.pages.dev/)

<details>
<summary>Abstract</summary>

Driving world models typically generate video along a single ego trajectory, coupling scene evolution to the observer's viewpoint. We present OmniNWM-fast, a real-time interactive 4D driving world model that unifies action-controlled causal generation, online 4D scene reconstruction, and lightweight 3D sensor prediction. Building on OmniNWM's joint multimodal latent space and canonical Plucker ray maps, we distill a 50-step bidirectional generator into a few-step causal model with a rolling key-value cache. Staged distillation limits long-horizon drift across modalities. To sharpen RGB images...

</details>

<details>
<summary>Share</summary>

```
OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving

Driving world models typically generate video along a single ego trajectory, coupling scene evolution to the observer's viewpoint.

arXiv: https://arxiv.org/abs/2612.46525
Project page: https://omninwm-fast.pages.dev/

#worldmodels #robotics
```

</details>

---

### [CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback](https://arxiv.org/abs/2612.44518)

**Authors:** Jiaxin Bai, Jiaxuan Xiong, Weizhi Fei, Hao Shi, Hongjun Xu et al. (15 authors)

**Published:** 2026-12-28 (updated 2026-12-29) | **Categories:** cs.LG, cs.CL | **Relevance:** ★★★☆☆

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

### [Do Physical World Models Get Interventions Right? Exact Counterfactual Tests in Fission and Fusion](https://arxiv.org/abs/2612.43794)

**Authors:** Bahumanya R G, Samrendra Roy, Kazuma Kobayashi, Syed Bahauddin Alam

**Published:** 2026-12-27 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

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

**Published:** 2026-12-27 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; 2 distinct keyword hits; code repo; robotics / embodied focus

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

### [LS-JEPA: Learning Long Short-Term Dynamics for Fast Latent Planning](https://arxiv.org/abs/2612.40732)

**Authors:** Sihai Liu, Jiangliu Wang

**Published:** 2026-12-24 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; code repo; robotics / embodied focus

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

### [Neural Network Programming Across Architectures and Modalities](https://arxiv.org/abs/2612.46933)

**Authors:** Mohan Liu

**Published:** 2026-12-29 | **Categories:** cs.LG, cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.46933) | [PDF](https://arxiv.org/pdf/2612.46933) | [Code](https://github.com/3800656636/neural-network-programming)

<details>
<summary>Abstract</summary>

A trained neural network contains many high-level functions that are difficult for humans to implement through conventional programming. A general mechanism for people to understand, extract, and invoke these functions directly has long been lacking. We propose a method for programming neural networks that uses techniques including unsupervised concept discovery and unpaired semantic alignment to help people understand a network's internal computations, construct new programs, and extend what the network can do. In robotics, a model trained only on individual skills used this method to perform...

</details>

<details>
<summary>Share</summary>

```
Neural Network Programming Across Architectures and Modalities

A trained neural network contains many high-level functions that are difficult for humans to implement through conventional programming.

arXiv: https://arxiv.org/abs/2612.46933
Code: https://github.com/3800656636/neural-network-programming

#worldmodels #robotics
```

</details>

---

### [FlashMimic: Fast and Precise General Humanoid Motion Tracking with Model-Free RL](https://arxiv.org/abs/2612.45543)

**Authors:** Zhanxiang Cao, Simiao Wang, Mingrui Yu, Jiaxi Huang, Liangyu Qin et al. (20 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.45543) | [PDF](https://arxiv.org/pdf/2612.45543) | [Project Page](https://flashmimic.github.io)

<details>
<summary>Abstract</summary>

Generalist humanoid whole-body tracking seeks one onboard controller for hundred-thousand-clip motion libraries. Differentiable world-model reinforcement learning (MBRL) has compressed such training from week-long GPU clusters to a single GPU, but learned dynamics surrogates trade fidelity for speed: prediction errors can compound into closed-loop global drift, and discontinuous contacts, strong domain randomization, non-flat terrain, and new morphologies strain surrogate accuracy. We ask whether off-policy model-free RL (MFRL), trained directly inside rigid-body physics, can reach the same si...

</details>

<details>
<summary>Share</summary>

```
FlashMimic: Fast and Precise General Humanoid Motion Tracking with Model-Free RL

Generalist humanoid whole-body tracking seeks one onboard controller for hundred-thousand-clip motion libraries.

arXiv: https://arxiv.org/abs/2612.45543
Project page: https://flashmimic.github.io

#worldmodels #robotics
```

</details>

---

### [MimicDuo: Co-Designed Differentiable Physics and Policy Learning for General Humanoid Motion Tracking in Minutes](https://arxiv.org/abs/2612.45358)

**Authors:** Yufei Jia, Zhanxiang Cao, Simiao Wang, Zifan Wang, Meng Li et al. (9 authors)

**Published:** 2026-12-28 (updated 2026-12-29) | **Categories:** cs.RO | **Relevance:** ★★★☆☆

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

### [DexTacMimic: Toward Long-Horizon Dexterous Manipulation via Touch World Modeling](https://arxiv.org/abs/2612.43260)

**Authors:** Yibiao Hu, Haoyu Zhao, Xudong Wang, Weiguang Zhao, Xun Xu et al. (9 authors)

**Published:** 2026-12-27 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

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

### [SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller](https://arxiv.org/abs/2612.39819)

**Authors:** Jinyi Sun, Zuxing Lu, Yangsong Zhang, Han Zhou, Kangjie Ye et al. (7 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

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

### [FastWhirl: Accelerating and Stabilizing Policy Learning for In-Hand Manipulation](https://arxiv.org/abs/2612.39492)

**Authors:** Jiaju Yin, Ke Zhang, Jie Tan, Lixin Xu, Renjing Xu

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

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

### [PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State](https://arxiv.org/abs/2612.47118)

**Authors:** Haowen Sun, Yiwei Zhang, Ruian Zeng, Yanran Zhang, Wenzhao Zheng et al. (8 authors)

**Published:** 2026-12-29 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.47118) | [PDF](https://arxiv.org/pdf/2612.47118) | [Project Page](https://haowensun-me.github.io/panoexchange)

<details>
<summary>Abstract</summary>

Multi-agent world models aim to generate consistent observations of a shared, evolving environment from different viewpoints. However, the limited coverage of individual perspective views makes it difficult to maintain global consistency across agents even when individual predictions are plausible. Our key insight is to reformulate multi-agent generation as joint prediction of an explicit shared scene state and the agents' observations. We use panoramic video since it provides context in all viewing directions while retaining the 2D frame structure used by pretrained video generators. Based on...

</details>

<details>
<summary>Share</summary>

```
PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State

Multi-agent world models aim to generate consistent observations of a shared, evolving environment from different viewpoints.

arXiv: https://arxiv.org/abs/2612.47118
Project page: https://haowensun-me.github.io/panoexchange

#worldmodels #robotics
```

</details>

---

### [Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling](https://arxiv.org/abs/2612.46670)

**Authors:** Jiayuan Zhang, Zhangcheng Wang, Kaiquan Chen, Juncheng Hu, Zhenji Li et al. (8 authors)

**Published:** 2026-12-29 | **Categories:** cs.AI, cs.CL | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.46670) | [PDF](https://arxiv.org/pdf/2612.46670) | [Code](https://github.com/theignorantt/WebGNN)

<details>
<summary>Abstract</summary>

A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes. Recent large language model (LLM)-based world models adopt autoregressive generation to forecast webpage variations, incurring heavy per-action latency that limits multi-candidate lookahead during web interaction. We observe that scoring an action often depends more on which Document Object Model (DOM) elements it will change or remove than on the exact content of the modified elements. In this paper, we reformulate web world modeling as node-level DOM mutation prediction. We decouple...

</details>

<details>
<summary>Share</summary>

```
Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling

A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes.

arXiv: https://arxiv.org/abs/2612.46670
Code: https://github.com/theignorantt/WebGNN

#worldmodels #robotics
```

</details>

---

### [GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction](https://arxiv.org/abs/2612.45408)

**Authors:** Dianyi Wang, Leheyi De, Shu Yao, Wenhan Wang, Wenhao Fan et al. (29 authors)

**Published:** 2026-12-28 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.45408) | [PDF](https://arxiv.org/pdf/2612.45408)

<details>
<summary>Abstract</summary>

Real-time interactive world modeling requires reasoning about how the world evolves and rendering these changes with rich audiovisual detail while maintaining consistency across interactions. Bridging this gap between intelligent planning and continuous generation remains a central challenge, as conventional generative models are primarily designed for offline synthesis. To address this challenge, we present GWM-Elysium-v1, an Agent-Driven Real-Time Omni Streaming Interactive World Model that unifies agent-based planning with real-time audiovisual generation. At its core, we co-design the Omni...

</details>

<details>
<summary>Share</summary>

```
GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction

Real-time interactive world modeling requires reasoning about how the world evolves and rendering these changes with rich audiovisual detail while maintaining consistency across interactions.

arXiv: https://arxiv.org/abs/2612.45408

#worldmodels #robotics
```

</details>

---

### [World2Code: Rethinking the Role of Video Diffusion in Code World Models](https://arxiv.org/abs/2612.41084)

**Authors:** Xuechen Wang, Yangguang Zhang, Yanming Yang, Bingshan Hu, Wenguan Wang et al. (7 authors)

**Published:** 2026-12-24 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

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

### [UniTWM: Unified Target-Centric World Modeling for Embodied Visual Tracking](https://arxiv.org/abs/2612.40159)

**Authors:** Jianan Zhang, Yitian Chen, Andrew Xu, Hailong Wang, Yanan Zhang et al. (7 authors)

**Published:** 2026-12-24 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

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

### [MixWorld: Sim-and-Real Co-Training for Robotic World Models](https://arxiv.org/abs/2612.47093)

**Authors:** Lei Huang, Abhay Deshpande, Samuel M. Batema, Edison Zhu, Muhammad Zubair Irshad et al. (8 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.47093) | [PDF](https://arxiv.org/pdf/2612.47093)

<details>
<summary>Abstract</summary>

Action-conditioned world models require training data spanning diverse interactions and camera viewpoints to generalize reliably, yet collecting such data at scale in the real world is challenging. Physics simulators offer a scalable alternative that can generate off-nominal interactions, such as retries and inter-object contacts, across diverse camera viewpoints. In this paper, we investigate whether large-scale simulation data can complement limited real-world data for training robotic world models. We present MixWorld, a family of world models jointly trained on real-world and simulated rob...

</details>

<details>
<summary>Share</summary>

```
MixWorld: Sim-and-Real Co-Training for Robotic World Models

Action-conditioned world models require training data spanning diverse interactions and camera viewpoints to generalize reliably, yet collecting such data at scale in the real world is challenging.

arXiv: https://arxiv.org/abs/2612.47093

#worldmodels #robotics
```

</details>

---

### [SimpleAD: Exploring Temporal Modeling in Scene-Centric End-to-End Autonomous Driving](https://arxiv.org/abs/2612.46121)

**Authors:** Xiaoyu Li, Jiajia Fu, Xian Wu, Jianyun Xu, Chunyong Hu et al. (10 authors)

**Published:** 2026-12-29 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46121) | [PDF](https://arxiv.org/pdf/2612.46121)

<details>
<summary>Abstract</summary>

Temporal modeling is fundamental to end-to-end autonomous driving (E2EAD), enabling the reuse of historical context for consistent planning. Existing methods typically incorporate temporal context through bird's-eye-view (BEV) features or task-specific instance queries. In this paper, we present SimpleAD, a scene-centric and perception-free E2EAD framework that integrates latent scene prediction into a temporal driving policy. SimpleAD encodes the environment into sparse scene tokens with global context, from which a lightweight planning decoder directly predicts future waypoints. This compact...

</details>

<details>
<summary>Share</summary>

```
SimpleAD: Exploring Temporal Modeling in Scene-Centric End-to-End Autonomous Driving

Temporal modeling is fundamental to end-to-end autonomous driving (E2EAD), enabling the reuse of historical context for consistent planning.

arXiv: https://arxiv.org/abs/2612.46121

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

### [Applications of world models in autonomous driving](https://arxiv.org/abs/2612.40879)

**Authors:** Zhengxian Chen, Pengyi Xiao, Boqi Li, Jiwei Yang, Lechen Hu et al. (13 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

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

**Published:** 2026-12-24 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits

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

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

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

### [Predicting What Matters: Calibrated Action Risk for Accepting Latent Forecasts in Dynamic Robot Manipulation](https://arxiv.org/abs/2612.38688)

**Authors:** Rafael Miguel Andrade Costa, Isidora Paz Valenzuela Mella, Arnav Prithvi Chatterjee, Beatriz Leonor Figueiredo Matos, Jason Scott et al. (7 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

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

### [Discovering Efficient Formulas from Code World Models](https://arxiv.org/abs/2612.47064)

**Authors:** Kai Ruan, Hao Sun

**Published:** 2026-12-29 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.47064) | [PDF](https://arxiv.org/pdf/2612.47064)

<details>
<summary>Abstract</summary>

Frontier coding agents increasingly build interactive three-dimensional worlds, games, and procedural videos as standalone single-file HTML programs in Three.js, WebGL2, and OpenGL Shading Language (GLSL). Without external asset files or precomputed lookup textures, these world modeling codes simulate classical, quantum, and relativistic physical laws directly at runtime. Yet when closed-form expressions are unknown or unstable in single-precision shaders, coding models fall back to coarse numerical loops such as Newton iteration, Riemann quadrature, and fixed-step trajectory integration. Thes...

</details>

<details>
<summary>Share</summary>

```
Discovering Efficient Formulas from Code World Models

Frontier coding agents increasingly build interactive three-dimensional worlds, games, and procedural videos as standalone single-file HTML programs in Three.js, WebGL2, and OpenGL Shading Language (GLSL).

arXiv: https://arxiv.org/abs/2612.47064

#worldmodels #robotics
```

</details>

---

### [CompWorld: Compositional Action Control for Video World Models](https://arxiv.org/abs/2612.46951)

**Authors:** Xuyuan Xiong, Jiwen Yu, Yao Lai, Xintao Wang, Pengfei Wan et al. (6 authors)

**Published:** 2026-12-29 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46951) | [PDF](https://arxiv.org/pdf/2612.46951)

<details>
<summary>Abstract</summary>

Interactive video world models increasingly serve as controllable simulators for gaming, camera-controlled navigation, and robot manipulation, where generators must support heterogeneous actions such as keyboard commands, mouse motion, camera poses, and robot-arm trajectories. Yet existing models typically train action-specific modules in isolated representations that are difficult to combine without paired multi-action supervision. We introduce CompWorld, a framework that projects heterogeneous action streams into a text-aligned unified action space using the pretrained text space of a video...

</details>

<details>
<summary>Share</summary>

```
CompWorld: Compositional Action Control for Video World Models

Interactive video world models increasingly serve as controllable simulators for gaming, camera-controlled navigation, and robot manipulation, where generators must support heterogeneous actions such as keyboard comma...

arXiv: https://arxiv.org/abs/2612.46951

#worldmodels #robotics
```

</details>

---

### [Towards Open-World Video World Models: A Benchmark for Scene and Object Consistency and Training-Free 3D Guidance](https://arxiv.org/abs/2612.45474)

**Authors:** Amol Harsh, Jean Lahoud, Rao Muhammad Anwer, Hisham Cholakkal, Vineeth N Balasubramanian et al. (7 authors)

**Published:** 2026-12-28 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.45474) | [PDF](https://arxiv.org/pdf/2612.45474)

<details>
<summary>Abstract</summary>

Video world models are increasingly explored as simulators for robotics, autonomous driving, and content creation. In such scenarios, they must generate plausible scene appearances from previously unseen viewpoints, while preserving the identity of objects as the camera moves. This capability is particularly challenging in open-world environments, where objects may differ substantially from those encountered during training. However, whether current world models preserve scene and object consistency equally well for familiar and unfamiliar inputs remains largely unexplored. To address this que...

</details>

<details>
<summary>Share</summary>

```
Towards Open-World Video World Models: A Benchmark for Scene and Object Consistency and Training-Free 3D Guidance

Video world models are increasingly explored as simulators for robotics, autonomous driving, and content creation.

arXiv: https://arxiv.org/abs/2612.45474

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

### [SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model](https://arxiv.org/abs/2612.41259)

**Authors:** Yuqi Chen, Sixuan Li, Qinglin He, Xueai Li, Henry Hengyuan Zhao et al. (12 authors)

**Published:** 2026-12-24 | **Categories:** cs.CL, cs.AI, cs.SI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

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

**Why surfaced:** "world model" in title; robotics / embodied focus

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

### [WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578)

**Authors:** Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin et al. (10 authors)

**Published:** 2026-12-23 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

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

**Why surfaced:** "world model" in abstract; project page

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

### [PhysBarrier-WM: Division-Free Polytope Control Barriers, Stateless Antithetic Dithering, and Structure-Preserving Online World Models](https://arxiv.org/abs/2612.41052)

**Authors:** Lngel Kyo

**Published:** 2026-12-24 | **Categories:** cs.LG, cs.RO, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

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

### [MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula](https://arxiv.org/abs/2612.39768)

**Authors:** Yen-Jen Wang, Shuying Deng, Haozhe Jiang, S. Shankar Sastry, Haozhi Qi et al. (6 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.AI, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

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

**Why surfaced:** "world model" in title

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

**Why surfaced:** "world model" in abstract; robotics / embodied focus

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

**Why surfaced:** "world model" in title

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

### [Two Birds, One Token: A Shared Representation for Unified World Modeling and Policy Learning in Minecraft](https://arxiv.org/abs/2612.46165)

**Authors:** Hang Yin, Zongwei Huo, Junfu Pu, Guangzhi Wang, Xiaodong Cun et al. (8 authors)

**Published:** 2026-12-29 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46165) | [PDF](https://arxiv.org/pdf/2612.46165)

<details>
<summary>Abstract</summary>

Minecraft game agents must understand how their actions change the scene and respond with low latency. Discrete autoregressive world models offer a way to predict these changes, but long token sequences limit generation efficiency, and separate image and action segments complicate parallel decoding across frames. To address these challenges, we propose a novel framework that represents visual observations and controls with shared discrete tokens. Built on a pretrained visual tokenizer, our model uses action-conditioned feature modulation to scale and shift hidden image-feature channels, incorp...

</details>

<details>
<summary>Share</summary>

```
Two Birds, One Token: A Shared Representation for Unified World Modeling and Policy Learning in Minecraft

Minecraft game agents must understand how their actions change the scene and respond with low latency.

arXiv: https://arxiv.org/abs/2612.46165

#worldmodels #robotics
```

</details>

---

### [Sci-Universe: Scaling Verifiable Scientific Environments via Trajectory Rewinding](https://arxiv.org/abs/2612.43389)

**Authors:** Yuxuan Cai, Jie Zhou, Yutao Yang, Zhilong Ge, Xinzhi Wang et al. (31 authors)

**Published:** 2026-12-27 | **Categories:** cs.CY, cs.AI, cs.SE | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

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

### [ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents](https://arxiv.org/abs/2612.41074)

**Authors:** Bohao Liao, Boyu Deng, Qipeng Song, Jin Cao, Jieling Wang et al. (6 authors)

**Published:** 2026-12-24 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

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

### [MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation](https://arxiv.org/abs/2612.38307)

**Authors:** Pin-Yen Chiu, Jiang Liu, Jun-Cheng Chen

**Published:** 2026-12-23 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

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

### [Ananke-WorldModel via Contractive 4D Lorentz Dynamics](https://arxiv.org/abs/2612.43483)

**Authors:** Zhongping Ji

**Published:** 2026-12-27 | **Categories:** cs.RO, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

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

### [WorldPACE: Physically Aligned Post-Training for Reliable World Modeling](https://arxiv.org/abs/2612.40834)

**Authors:** Yuquan Xue, Chuanrui Zhang, Zhiliang Zhu, Zhirui Fang, Jinwei Liu et al. (7 authors)

**Published:** 2026-12-24 | **Categories:** cs.RO, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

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

**Published:** 2026-12-24 | **Categories:** cs.GR, cs.LG, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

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

### [SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow](https://arxiv.org/abs/2612.38982)

**Authors:** Taekhyun Park, Minseop Kim, Sunghyun Sim, Hyerim Bae

**Published:** 2026-12-23 | **Categories:** cs.CV, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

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
