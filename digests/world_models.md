# World Models

Papers on world models for robotics, video prediction, interactive simulation, and planning.

**Last updated:** 2026-12-15 12:27 UTC

**Papers shown:** 69 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [Planning from Imitation: Slow Features and On-Policy Data for JEPA World Models](https://arxiv.org/abs/2612.22322)

**Authors:** Zihao Ren, Shuyuan Zhu, Feiyu Chen, Yajun Qiu, Jinyu Qiu et al. (8 authors)

**Published:** 2026-12-14 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.22322) | [PDF](https://arxiv.org/pdf/2612.22322) | [Code](https://github.com/rzh-98/planning-from-imitation)

<details>
<summary>Abstract</summary>

Joint-embedding predictive architecture (JEPA) world models learn latent dynamics from offline trajectories without reconstruction, and reach a goal by searching for actions whose predicted embedding approaches the goal embedding. However, the same trajectories can also train a goal-conditioned imitation policy without search, and the standard protocol does not show in which cases planning outperforms such a policy. In experiments with LeWM on four tasks, we observe that imitation can outperform the planner by a wide margin under this protocol, in which the start and the goal lie on one traini...

</details>

<details>
<summary>Share</summary>

```
Planning from Imitation: Slow Features and On-Policy Data for JEPA World Models

Joint-embedding predictive architecture (JEPA) world models learn latent dynamics from offline trajectories without reconstruction, and reach a goal by searching for actions whose predicted embedding approaches the go...

arXiv: https://arxiv.org/abs/2612.22322
Code: https://github.com/rzh-98/planning-from-imitation

#worldmodels #robotics
```

</details>

---

### [Don't Shoot from One End: A Preplay Planner for Frozen JEPA World Models](https://arxiv.org/abs/2612.21260)

**Authors:** Zihan Jin, Shawn Li, Yuehan Qin, Defu Cao, Yue Zhao

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.21260) | [PDF](https://arxiv.org/pdf/2612.21260) | [Code](https://github.com/Zihan-Zoe/PreplayWM)

<details>
<summary>Abstract</summary>

Pretrained JEPA world models predict latent dynamics accurately, yet planning with them fails on long-horizon tasks that require a detour. The cause lies in how planning is posed: existing planners fix only the current state and push the predicted future toward the goal, but latent distance does not measure reachability, so paths that must first move away from the goal lose to staying stuck at the obstacle. Fixing both the current state and the goal removes this bias but raises a harder question: in a frozen, unlabeled latent space, which transitions can actually be executed? We introduce Prep...

</details>

<details>
<summary>Share</summary>

```
Don't Shoot from One End: A Preplay Planner for Frozen JEPA World Models

Pretrained JEPA world models predict latent dynamics accurately, yet planning with them fails on long-horizon tasks that require a detour.

arXiv: https://arxiv.org/abs/2612.21260
Code: https://github.com/Zihan-Zoe/PreplayWM

#worldmodels #robotics
```

</details>

---

### [DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding](https://arxiv.org/abs/2612.15199)

**Authors:** Zheng Cao, Yuncong Yang, Jiaben Chen, Kushaan Naskar, Haoyu Zhen et al. (6 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.15199) | [PDF](https://arxiv.org/pdf/2612.15199) | [Project Page](https://dejaworld.github.io)

<details>
<summary>Abstract</summary>

Scaling action-conditioned world models across robots and environments requires interpreting what actions mean in each setup. The same numerical command can produce different visual consequences across embodiments, camera configurations, and control conventions, complicating both learning from heterogeneous robot data and adaptation to unfamiliar setups. We introduce DejaWorld, a framework for training and adapting action-conditioned video world models through in-context dynamics grounding. During training, DejaWorld learns to select relevant video-action examples from each query's setup and u...

</details>

<details>
<summary>Share</summary>

```
DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding

Scaling action-conditioned world models across robots and environments requires interpreting what actions mean in each setup.

arXiv: https://arxiv.org/abs/2612.15199
Project page: https://dejaworld.github.io

#worldmodels #robotics
```

</details>

---

### [Action-Conditioned Video World Model as a Generalist Robotic Data Platform](https://arxiv.org/abs/2612.18985)

**Authors:** Weiyang Jin, Haoyu Wu, Songchun Zhang, Jun-hao Zhuang, Yaowei Li et al. (16 authors)

**Published:** 2026-12-11 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.18985) | [PDF](https://arxiv.org/pdf/2612.18985) | [Project Page](https://waynejin0918.github.io/echo-roboworld-page/)

<details>
<summary>Abstract</summary>

A realistic robot video does not tell a learner which actions were commanded or whether task success was verified. We build Echo-RoboWorld, a robotic data platform that adapts an action-conditioned video world model to head-camera views and projects synchronized end-effector targets into each view to guide both arms. Each audited H-pack pairs the complete generated clip with its original commanded actions and source provenance, without assigning a task success label. On shared WorldArena scenes, Echo-RoboWorld achieves higher aesthetic quality (AQ) and lower FID and FVD than open baselines con...

</details>

<details>
<summary>Share</summary>

```
Action-Conditioned Video World Model as a Generalist Robotic Data Platform

A realistic robot video does not tell a learner which actions were commanded or whether task success was verified.

arXiv: https://arxiv.org/abs/2612.18985
Project page: https://waynejin0918.github.io/echo-roboworld-page/

#worldmodels #robotics
```

</details>

---

### [DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation](https://arxiv.org/abs/2612.18615)

**Authors:** Xiaoxi Liang, Yishan Huang, Jiasheng Zhang, Renlong Chen

**Published:** 2026-12-11 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in abstract; project page; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.18615) | [PDF](https://arxiv.org/pdf/2612.18615) | [Project Page](https://shawksliang.github.io/DECODE/) | [Code](https://github.com/shawksliang/DECODE)

<details>
<summary>Abstract</summary>

Autoregressive (AR) video generation, with its streaming and interactive nature, has become a key building block for world models, game engines, and virtual companions, but suffers from severe drift as errors accumulate over long rollouts. Recently, methods based on on-policy self-distillation (OPSD) have been introduced to address this problem, as they provide denser supervision over longer windows than Forcing-based methods. However, existing OPSD-based methods either suffer from severe degradation or achieve only limited gains. In this work, we first find that the drift co-occurs with natur...

</details>

<details>
<summary>Share</summary>

```
DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation

Autoregressive (AR) video generation, with its streaming and interactive nature, has become a key building block for world models, game engines, and virtual companions, but suffers from severe drift as errors accumula...

arXiv: https://arxiv.org/abs/2612.18615
Project page: https://shawksliang.github.io/DECODE/
Code: https://github.com/shawksliang/DECODE

#worldmodels #robotics
```

</details>

---

### [Drift-JEPA: Drift-Aware Joint-Embedding Predictive World Models for Long-Horizon Visual Planning](https://arxiv.org/abs/2612.22331)

**Authors:** Menghao Yin, Jiaju Yin, Ke Zhang, Kangye Ji, Zhenhui Zhang et al. (8 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.22331) | [PDF](https://arxiv.org/pdf/2612.22331)

<details>
<summary>Abstract</summary>

Action-conditioned latent world models enable visual planning without pixel reconstruction, but their long-horizon predictions suffer from a mismatch between training and autoregressive inference. The predictor is trained on clean encoder features and must then consume its own increasingly drifted predictions during planning. This mismatch causes errors to accumulate throughout autoregressive rollouts, preventing accurate prediction of distant future states. To address this problem, we present Drift-JEPA, a drift-aware latent world model for robust long-horizon prediction. Drift-JEPA combines...

</details>

<details>
<summary>Share</summary>

```
Drift-JEPA: Drift-Aware Joint-Embedding Predictive World Models for Long-Horizon Visual Planning

Action-conditioned latent world models enable visual planning without pixel reconstruction, but their long-horizon predictions suffer from a mismatch between training and autoregressive inference.

arXiv: https://arxiv.org/abs/2612.22331

#worldmodels #robotics
```

</details>

---

### [Fast-MOSAIC: Parallel Skill-Centric Manipulation Planning via Non-Sequential Search](https://arxiv.org/abs/2612.17692)

**Authors:** Itamar Mishani, Mukund Krishnakumar, Oren Salzman, Maxim Likhachev

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.17692) | [PDF](https://arxiv.org/pdf/2612.17692) | [Project Page](https://skill-mosaic.github.io/)

<details>
<summary>Abstract</summary>

Composing diverse skills enables robots to solve long-horizon manipulation tasks. Yet planning such compositions is computationally expensive, as it requires searching a vast space of parameterized skill sequences while evaluating candidate skills with a high-fidelity world model, such as a physics simulator. This leads to prohibitively long planning times, which limits the use of skill planners in online deployment. We introduce Fast-MOSAIC, a parallel skill-centric planner that distributes these evaluations asynchronously across many workers. The key insight is that in non-sequential plannin...

</details>

<details>
<summary>Share</summary>

```
Fast-MOSAIC: Parallel Skill-Centric Manipulation Planning via Non-Sequential Search

Composing diverse skills enables robots to solve long-horizon manipulation tasks.

arXiv: https://arxiv.org/abs/2612.17692
Project page: https://skill-mosaic.github.io/

#worldmodels #robotics
```

</details>

---

### [FAWN: Future-Aligned World-Model Navigation](https://arxiv.org/abs/2612.14854)

**Authors:** Shunmei Dong, Kristjan Jurij Tarantelli, Simone Ferrari, Giorgio Grisetti, Luca Di Giammarino

**Published:** 2026-12-09 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14854) | [PDF](https://arxiv.org/pdf/2612.14854) | [Project Page](https://rvp-group.github.io/fawn)

<details>
<summary>Abstract</summary>

Image-goal visual navigation requires predicting navigation trajectories toward visually specified targets while generalizing across diverse environments. Existing navigation world models often rely on future visual generation and candidate trajectory evaluation, introducing substantial computational overhead. In this paper, we propose FAWN (Future-Aligned World-Model Navigation) to directly predict navigation waypoints from future latent visual states. Given a goal image and a history of visual observations, a goal-conditioned transition model and an autoregressive forward model predict futur...

</details>

<details>
<summary>Share</summary>

```
FAWN: Future-Aligned World-Model Navigation

Image-goal visual navigation requires predicting navigation trajectories toward visually specified targets while generalizing across diverse environments.

arXiv: https://arxiv.org/abs/2612.14854
Project page: https://rvp-group.github.io/fawn

#worldmodels #robotics
```

</details>

---

### [I-HWM: Identifiable Phase Space for Hamiltonian World Models](https://arxiv.org/abs/2612.22529)

**Authors:** Boyao Yang, Jin Li, Sen Cui, Changshui Zhang

**Published:** 2026-12-14 | **Categories:** cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.22529) | [PDF](https://arxiv.org/pdf/2612.22529) | [Code](https://github.com/Stellaris167/I-HWM)

<details>
<summary>Abstract</summary>

World models learn latent coordinates for prediction and control, whereas canonical Hamiltonian dynamics require position and momentum coordinates. Rotations, mixtures, and rescalings can preserve predictions while changing the Hamiltonian operator in the learned coordinates. Chart contraction and unobserved dynamics can also lower geometric losses without improving the physical vector field. We introduce an identifiable Hamiltonian world model (I-HWM) that anchors an exact-dimensional phase chart to observed configuration and velocity. It defines momentum through a positive-definite metric, f...

</details>

<details>
<summary>Share</summary>

```
I-HWM: Identifiable Phase Space for Hamiltonian World Models

World models learn latent coordinates for prediction and control, whereas canonical Hamiltonian dynamics require position and momentum coordinates.

arXiv: https://arxiv.org/abs/2612.22529
Code: https://github.com/Stellaris167/I-HWM

#worldmodels #robotics
```

</details>

---

### [ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models](https://arxiv.org/abs/2612.13170)

**Authors:** Changhao Ju, Donghai Hong, Yangbo Bian, Yaodong Yang, Juntao Dai et al. (7 authors)

**Published:** 2026-12-08 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page

**Also relevant to:** Vision-Language-Action Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13170) | [PDF](https://arxiv.org/pdf/2612.13170) | [Project Page](https://actrefiner.github.io/)

<details>
<summary>Abstract</summary>

World models learn real-world causal dynamics from action-conditioned videos. Applications in robotic data generation, motion planning, and policy evaluation require faithful action-conditioned visual predictions. However, existing methods largely prioritize visual quality over modeling the causal consequences of input actions. As a result, these models may generate visually plausible futures that do not faithfully follow the given actions. To address this limitation, we propose ActRefiner, an efficient plug-and-play module that enables predicted futures to follow the given actions more faithf...

</details>

<details>
<summary>Share</summary>

```
ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models

World models learn real-world causal dynamics from action-conditioned videos.

arXiv: https://arxiv.org/abs/2612.13170
Project page: https://actrefiner.github.io/

#worldmodels #robotics
```

</details>

---

### [SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning](https://arxiv.org/abs/2612.22962)

**Authors:** Sangli Teng, Huixuan Cheng, Andy Yat Ho Liu, Qiayuan Liao, Koushil Sreenath

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.LG, eess.SY | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.22962) | [PDF](https://arxiv.org/pdf/2612.22962) | [Project Page](https://supersafe-humanoid.github.io/)

<details>
<summary>Abstract</summary>

General and expressive humanoid whole-body control requires tracking diverse human motions while maintaining safety in the physical world. In this work, we present SuperSafe, a whole-body humanoid control framework that jointly synthesizes a safe tracking policy and its candidate forward invariant set as the safety certificate. SuperSafe formulates humanoid motion tracking as a safety-constrained optimal control problem and solves its epigraph form via bilevel optimization. In the inner problem, we learn a budget-conditioned tracking policy through a differentiable world model. The budget spec...

</details>

<details>
<summary>Share</summary>

```
SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning

General and expressive humanoid whole-body control requires tracking diverse human motions while maintaining safety in the physical world.

arXiv: https://arxiv.org/abs/2612.22962
Project page: https://supersafe-humanoid.github.io/

#worldmodels #robotics
```

</details>

---

### [Direct Text-Driven Humanoid Control as Motion Diffusion](https://arxiv.org/abs/2612.22772)

**Authors:** Zichong Meng, Zeyu Han, Huaizu Jiang

**Published:** 2026-12-14 | **Categories:** cs.CV, cs.GR, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.22772) | [PDF](https://arxiv.org/pdf/2612.22772) | [Project Page](https://neu-3dvi.github.io/DIRECT/)

<details>
<summary>Abstract</summary>

Text-driven humanoid control either pairs a kinematic motion generator with a separate tracking policy or trains a direct action-space policy via teacher imitation. Both paradigms still rely on a separately trained tracker, incurring heavy compute and semantic degradation when plans cannot be tracked, or imitation errors that guarantee neither physical stability nor text alignment. We eliminate the separate tracking policy with DIRECT, training a direct text-driven humanoid controller in motion space as a motion diffusion model. Combining a denoising Transformer, a closed-loop proprioceptive a...

</details>

<details>
<summary>Share</summary>

```
Direct Text-Driven Humanoid Control as Motion Diffusion

Text-driven humanoid control either pairs a kinematic motion generator with a separate tracking policy or trains a direct action-space policy via teacher imitation.

arXiv: https://arxiv.org/abs/2612.22772
Project page: https://neu-3dvi.github.io/DIRECT/

#worldmodels #robotics
```

</details>

---

### [Deletion Tuning for JEPA World Models: Subtractive Adaptation for Robot Control](https://arxiv.org/abs/2612.20225)

**Authors:** Jonathan Gallagher

**Published:** 2026-12-12 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.20225) | [PDF](https://arxiv.org/pdf/2612.20225)

<details>
<summary>Abstract</summary>

Generalist pretrained robot world models may fail zero-shot when deployed under new camera viewpoints, lighting conditions, or visual settings. Existing remedies are largely additive, with Full Fine-Tuning (FFT) and Low-Rank Adaptation (LoRA) leveraging direct perturbations to model weights, sometimes inadvertently corrupting physical priors valuable to source-domain task performance. We ask whether large world models truly lack the representations necessary to accomplish downstream tasks, or whether potentially reusable dynamics are merely obfuscated by interfering circuits. We apply \emph{De...

</details>

<details>
<summary>Share</summary>

```
Deletion Tuning for JEPA World Models: Subtractive Adaptation for Robot Control

Generalist pretrained robot world models may fail zero-shot when deployed under new camera viewpoints, lighting conditions, or visual settings.

arXiv: https://arxiv.org/abs/2612.20225

#worldmodels #robotics
```

</details>

---

### [Bri4Dge: Bridging Agent Reasoning with World Model Prediction through 4D Point Steering](https://arxiv.org/abs/2612.19475)

**Authors:** Howard Ji, Yang Zheng, Chongkai Gao, Boyang Deng, Yining Hong et al. (7 authors)

**Published:** 2026-12-11 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.19475) | [PDF](https://arxiv.org/pdf/2612.19475) | [Project Page](https://lol-png.github.io/bri4dge/)

<details>
<summary>Abstract</summary>

Video world models predict the consequences of robot actions, but their predictions are difficult to inspect and correct through pixels alone. We present a world model that exposes its predicted future as metric 3D point trajectories over time, i.e. 4D points, providing an editable geometric plan. The model jointly generates video and point trajectories using a pretrained video diffusion transformer and decodes robot actions solely from the point latent. A vision-language agent inspects the generated trajectories alongside current observations, identifies anticipated task failures, and edits t...

</details>

<details>
<summary>Share</summary>

```
Bri4Dge: Bridging Agent Reasoning with World Model Prediction through 4D Point Steering

Video world models predict the consequences of robot actions, but their predictions are difficult to inspect and correct through pixels alone.

arXiv: https://arxiv.org/abs/2612.19475
Project page: https://lol-png.github.io/bri4dge/

#worldmodels #robotics
```

</details>

---

### [WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis](https://arxiv.org/abs/2612.13258)

**Authors:** Junshu Pan, Zhixiang Zhou, Xingyu Hu, Wenhan Wang, Kejia Bian et al. (19 authors)

**Published:** 2026-12-08 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo

**Also relevant to:** Vision-Language-Action Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13258) | [PDF](https://arxiv.org/pdf/2612.13258) | [Code](https://github.com/MassLab-SII/WorldAAKit)

<details>
<summary>Abstract</summary>

World modeling is increasingly pursued across diverse model paradigms, including general world models, world action models, vision-language-action policies, video generation models, and foundation models. However, heterogeneity in evaluation protocols, model interfaces, and execution environments hinders systematic comparison across these paradigms. To address this challenge, we introduce World Artificial Analysis (WorldAA), a unified evaluation framework that characterizes world modeling capabilities across four task categories and eight capability dimensions. WorldAA is implemented through W...

</details>

<details>
<summary>Share</summary>

```
WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis

World modeling is increasingly pursued across diverse model paradigms, including general world models, world action models, vision-language-action policies, video generation models, and foundation models.

arXiv: https://arxiv.org/abs/2612.13258
Code: https://github.com/MassLab-SII/WorldAAKit

#worldmodels #robotics
```

</details>

---

### [EgoExoWM: Agent-Environment Factorization for World Models](https://arxiv.org/abs/2612.13857)

**Authors:** Raktim Gautam Goswami, Prashanth Krishnamurthy, Mike Rabbat, Farshad Khorrami, Yann LeCun

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13857) | [PDF](https://arxiv.org/pdf/2612.13857) | [Project Page](https://raktimgg.github.io/egoexowm-website/)

<details>
<summary>Abstract</summary>

World models learn system dynamics from observation, typically by training large networks to predict future states from the current state and actions. Most natural systems, however, split into an agent (ego) and the environment (exo) it acts on, such as a robot arm manipulating objects on a table. The full system may be high-dimensional and noisy, but the agent itself is low-dimensional and well defined, and its motion follows well-known deterministic equations. As such, learning the agent's dynamics from data spends capacity on a solved problem. We, therefore, propose EgoExoWM, a world model...

</details>

<details>
<summary>Share</summary>

```
EgoExoWM: Agent-Environment Factorization for World Models

World models learn system dynamics from observation, typically by training large networks to predict future states from the current state and actions.

arXiv: https://arxiv.org/abs/2612.13857
Project page: https://raktimgg.github.io/egoexowm-website/

#worldmodels #robotics
```

</details>

---

### [Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models](https://arxiv.org/abs/2612.20272)

**Authors:** Dan Haramati, Chandradithya S Jonnalagadda, Akhil Bagaria, George Konidaris

**Published:** 2026-12-12 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.20272) | [PDF](https://arxiv.org/pdf/2612.20272) | [Code](https://github.com/DanHrmti/TeLAWM)

<details>
<summary>Abstract</summary>

World Models enable counterfactual reasoning and planning but struggle in long horizon tasks because prediction errors compound over the horizon. Temporal abstraction can mitigate these errors by simply requiring fewer consecutive predictions for a given horizon. We propose a Temporally-extended Latent Action World Model (Te-LAWM) and present a hierarchical model-based framework for goal-conditioned reinforcement learning that leverages it to generate subgoals for a value-based model-free policy. Our temporally-extended latent action model learns a multi-step action abstraction, a multi-step d...

</details>

<details>
<summary>Share</summary>

```
Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models

World Models enable counterfactual reasoning and planning but struggle in long horizon tasks because prediction errors compound over the horizon.

arXiv: https://arxiv.org/abs/2612.20272
Code: https://github.com/DanHrmti/TeLAWM

#worldmodels #robotics
```

</details>

---

### [DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162)

**Authors:** Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou

**Published:** 2026-12-10 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.17162) | [PDF](https://arxiv.org/pdf/2612.17162) | [Code](https://github.com/Enderfga/DONK)

<details>
<summary>Abstract</summary>

Multiplayer world models must synthesize consistent views of a shared environment while preserving the consequences of each player's actions. Existing approaches either leave physical state implicit in visual features or separate its evolution from video generation through an external state model. We present DONK, a multiplayer world model that jointly generates multi-view video and explicit entity states. Shared-state diffusion represents each entity as a token in a shared state row and denoises these tokens together with the video in one network. This formulation couples physical dynamics wi...

</details>

<details>
<summary>Share</summary>

```
DONK: Multiplayer World Models with Generative World State

Multiplayer world models must synthesize consistent views of a shared environment while preserving the consequences of each player's actions.

arXiv: https://arxiv.org/abs/2612.17162
Code: https://github.com/Enderfga/DONK

#worldmodels #robotics
```

</details>

---

### [JoLI: Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126)

**Authors:** Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier

**Published:** 2026-12-10 (updated 2026-12-14) | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.17126) | [PDF](https://arxiv.org/pdf/2612.17126) | [Code](https://github.com/stephecw/JoLI)

<details>
<summary>Abstract</summary>

Driving world models have made significant progress in generating realistic future frames conditioned on ego vehicle actions. Effective approaches rely on image-derived geometric supervision, however, overlook accurate $360^\circ$ LiDAR measurements available in many autonomous driving settings. We introduce JoLI, to the best of our knowledge, the first open driving world model that jointly generates RGB videos and LiDAR range images. Our dual-stream architecture uses ray-based cross-modal attention to leverage LiDAR measurements for improved video generation, without requiring LiDAR observati...

</details>

<details>
<summary>Share</summary>

```
JoLI: Boosting Driving World Models with LiDAR Supervision

Driving world models have made significant progress in generating realistic future frames conditioned on ego vehicle actions.

arXiv: https://arxiv.org/abs/2612.17126
Code: https://github.com/stephecw/JoLI

#worldmodels #robotics
```

</details>

---

### [SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation](https://arxiv.org/abs/2612.15740)

**Authors:** Bowen Lin, Zhenghui Guo, Fanjiang Ye, Boyuan Zhang, Sheng Di et al. (6 authors)

**Published:** 2026-12-09 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.15740) | [PDF](https://arxiv.org/pdf/2612.15740) | [Code](https://github.com/linbowen0719-beep/SuBitKV)

<details>
<summary>Abstract</summary>

Autoregressive video generation relies on a growing key-value (KV) cache to retain information from previous frames, which raises a memory challenge as video length increases. However, retaining the full KV cache at high precision becomes impractical under limited GPU memory. Discarding past states or reducing their precision saves memory but can compromise consistency in appearance, structure, and motion over time. To address this challenge, we introduce SuBitKV, a training-free KV cache compression framework that supports storage below one bit per original KV element. Its key idea is to pres...

</details>

<details>
<summary>Share</summary>

```
SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation

Autoregressive video generation relies on a growing key-value (KV) cache to retain information from previous frames, which raises a memory challenge as video length increases.

arXiv: https://arxiv.org/abs/2612.15740
Code: https://github.com/linbowen0719-beep/SuBitKV

#worldmodels #robotics
```

</details>

---

### [Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](https://arxiv.org/abs/2612.13701)

**Authors:** Byungjun Kim, Hyunsoo Cha, Shengze Wang, Alex Trevithick, Shalini De Mello et al. (6 authors)

**Published:** 2026-12-08 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13701) | [PDF](https://arxiv.org/pdf/2612.13701) | [Project Page](https://twin-in-the-loop.github.io/)

<details>
<summary>Abstract</summary>

When several people act in a shared virtual world, a change made by one must persist after it leaves view and appear to everyone who looks later. Video generators can synthesize realistic interactions, but maintaining the resulting object states across views and over time remains difficult. We introduce Twin-in-the-Loop, which couples a video generator with a shared digital twin: the generator produces interactions, and the twin stores the resulting object poses. Given renders of the twin and the participants' body motions, the generator jointly produces the two participants' egocentric views....

</details>

<details>
<summary>Share</summary>

```
Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models

When several people act in a shared virtual world, a change made by one must persist after it leaves view and appear to everyone who looks later.

arXiv: https://arxiv.org/abs/2612.13701
Project page: https://twin-in-the-loop.github.io/

#worldmodels #robotics
```

</details>

---

### [GAIT: Verifying AI Agents' Conduct Against Their Declared Intent with Goal-Conditioned World Models and Anytime-Valid Tests](https://arxiv.org/abs/2612.14080)

**Authors:** Daniele Comi

**Published:** 2026-12-08 (updated 2026-12-10) | **Categories:** cs.CR, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14080) | [PDF](https://arxiv.org/pdf/2612.14080) | [Code](https://github.com/comidan/agent-gait)

<details>
<summary>Abstract</summary>

AI agents act under a declaration: a task, a mandate, or an objective announced to another agent. Prompt injection, a compromised tool or a misaligned model can make an agent pursue something else while every individual action remains permitted. We present GAIT, which tests a declaration against conduct. A goal-conditioned world model, trained self-supervised on honest traffic in a joint-embedding predictive architecture, gives a predictive density for the agent's next move under any objective. The same model scores each move under every objective the declaration allows and, by inverse plannin...

</details>

<details>
<summary>Share</summary>

```
GAIT: Verifying AI Agents' Conduct Against Their Declared Intent with Goal-Conditioned World Models and Anytime-Valid Tests

AI agents act under a declaration: a task, a mandate, or an objective announced to another agent.

arXiv: https://arxiv.org/abs/2612.14080
Code: https://github.com/comidan/agent-gait

#worldmodels #robotics
```

</details>

---

### [Cloning Atari Worlds: Learning Games in the Weights](https://arxiv.org/abs/2612.13841)

**Authors:** Zaishuo Xia, Shawheen Naderi, Weyl Lu, Yubei Chen

**Published:** 2026-12-08 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13841) | [PDF](https://arxiv.org/pdf/2612.13841) | [Project Page](https://sailab.ai/claws)

<details>
<summary>Abstract</summary>

Can a world model clone Atari games inside its weights faithfully enough to replace the original simulator? Such a clone would turn interaction data into a reusable environment for sustained play and policy learning. We introduce Cloning Atari Worlds (Claws), which learns neural game simulators from interaction data. Evaluation with agents unseen during world-model training covers 17,290 complete episodes across 26 Atari games, with episodes lasting up to 20,000 frames. Claws achieves 99.999% exact next-state prediction accuracy across 119 million frames, with 93.4% of complete episodes reprod...

</details>

<details>
<summary>Share</summary>

```
Cloning Atari Worlds: Learning Games in the Weights

Can a world model clone Atari games inside its weights faithfully enough to replace the original simulator?

arXiv: https://arxiv.org/abs/2612.13841
Project page: https://sailab.ai/claws

#worldmodels #robotics
```

</details>

---

### [WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models](https://arxiv.org/abs/2612.13168)

**Authors:** Yangbo Bian, Donghai Hong, Jiayi Zhou, Yaodong Yang, Juntao Dai et al. (7 authors)

**Published:** 2026-12-08 (updated 2026-12-10) | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13168) | [PDF](https://arxiv.org/pdf/2612.13168) | [Project Page](https://worldrehearsal.github.io/)

<details>
<summary>Abstract</summary>

World models aim to simulate environments that respond to actions and remain coherent over time. Yet pretrained video models face a trade-off between visual fidelity and their ability to follow instructions reliably and preserve scene consistency over long interactions. We introduce WorldRehearsal, a training-free agent system that separates world reasoning and memory from visual generation. The system harness interprets instructions, plans motion, and maintains a persistent world state, while a frozen video model synthesizes visual observations. Visual references and prompts convey the agent'...

</details>

<details>
<summary>Share</summary>

```
WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models

World models aim to simulate environments that respond to actions and remain coherent over time.

arXiv: https://arxiv.org/abs/2612.13168
Project page: https://worldrehearsal.github.io/

#worldmodels #robotics
```

</details>

---

### [Physics-Aware World Model and Grouped MPPI Control for Product Firing Quality in a Roller Kiln Physics Twin](https://arxiv.org/abs/2612.21472)

**Authors:** Zhiyi Cheng, Shun Cheng

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.LG, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.21472) | [PDF](https://arxiv.org/pdf/2612.21472)

<details>
<summary>Abstract</summary>

Industrial roller kilns exhibit strong multi-zone coupling, large thermal inertia, and unobservable internal product states, so conventional zone-wise PID controllers tracking fixed gas setpoints cannot directly optimize product firing quality. We propose a closed-loop framework combining a lightweight physics-aware spatio-temporal world model with grouped Model Predictive Path Integral (MPPI) control, evaluated on a 20-zone mechanistic kiln physics twin. The world model (617,417 trainable parameters) integrates a structured physical transport attention bias, a multi-scale 800 s horizon (termi...

</details>

<details>
<summary>Share</summary>

```
Physics-Aware World Model and Grouped MPPI Control for Product Firing Quality in a Roller Kiln Physics Twin

Industrial roller kilns exhibit strong multi-zone coupling, large thermal inertia, and unobservable internal product states, so conventional zone-wise PID controllers tracking fixed gas setpoints cannot directly optim...

arXiv: https://arxiv.org/abs/2612.21472

#worldmodels #robotics
```

</details>

---

### [WorldEdit: Agents Edit the Weights, a Differentiable World Model Checks and Refines Them](https://arxiv.org/abs/2612.21440)

**Authors:** Jia Luo, Jiaqi Bai

**Published:** 2026-12-14 | **Categories:** cs.AI, cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.21440) | [PDF](https://arxiv.org/pdf/2612.21440)

<details>
<summary>Abstract</summary>

A control policy trained on one robot usually fails on a changed one. Two recent ideas repair such a policy from opposite ends: language-model agents that edit its weights, and gradient-based optimisation through a learned, differentiable world model. WorldEdit combines them. Agents write short edit programs for the source policy. A world model, relabelled from the source robot and fine-tuned on twenty seconds of target data, checks their hypotheses about the target's interface without a simulator step, ranks every program in imagination, and supplies gradients. We move a Unitree Go2 walking p...

</details>

<details>
<summary>Share</summary>

```
WorldEdit: Agents Edit the Weights, a Differentiable World Model Checks and Refines Them

A control policy trained on one robot usually fails on a changed one.

arXiv: https://arxiv.org/abs/2612.21440

#worldmodels #robotics
```

</details>

---

### [Planning Far by Imagining Near: Long-Horizon Control with Short-Horizon World Models](https://arxiv.org/abs/2612.20149)

**Authors:** Shilong Xiang, Kevin Zhang, Zirui Zhang, Yibin Wang, Ruoshi Liu et al. (6 authors)

**Published:** 2026-12-12 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.20149) | [PDF](https://arxiv.org/pdf/2612.20149)

<details>
<summary>Abstract</summary>

We introduce Trajectory Prior World Model (TP-WM), a framework that learns which intermediate visual goals to pursue. Long-horizon planning with world models is expensive and error-prone, while short-horizon planning can miss the steps needed to reach distant goals. Instead of predicting an entire trajectory, our approach learns a denoising prior that imagines an intermediate subgoal and future keyframes from the current observation and goal image. The same prior serves two purposes. During training, it improves the visual representations learned by an action-conditioned world model. During ex...

</details>

<details>
<summary>Share</summary>

```
Planning Far by Imagining Near: Long-Horizon Control with Short-Horizon World Models

We introduce Trajectory Prior World Model (TP-WM), a framework that learns which intermediate visual goals to pursue.

arXiv: https://arxiv.org/abs/2612.20149

#worldmodels #robotics
```

</details>

---

### [LRTI: Latent Real-Time Iteration for Per-Step Feedback in World-Model Planning](https://arxiv.org/abs/2612.19749)

**Authors:** Miaomiao Dai, Yijie Liao, Siyuan Li, Ziyu Xu

**Published:** 2026-12-12 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.19749) | [PDF](https://arxiv.org/pdf/2612.19749)

<details>
<summary>Abstract</summary>

Searches with image world models are expensive, so many planners execute several actions between searches without visual feedback. We present latent real-time iteration (LRTI), an execution layer for frozen image world models that predict in action blocks. At every step between two searches, LRTI encodes the newest image and updates the remaining plan with one Gauss-Newton iteration, so later actions collect several corrections before they are executed. It uses only forward rollouts, without backpropagation or retraining, and attaches to existing planners. On LeWM's evaluation tasks in four si...

</details>

<details>
<summary>Share</summary>

```
LRTI: Latent Real-Time Iteration for Per-Step Feedback in World-Model Planning

Searches with image world models are expensive, so many planners execute several actions between searches without visual feedback.

arXiv: https://arxiv.org/abs/2612.19749

#worldmodels #robotics
```

</details>

---

### [KeyTree: Efficient RL Post-Training for Interactive Robot World Models with Adaptive Prefix Trees](https://arxiv.org/abs/2612.19717)

**Authors:** Wenqi Jia, Sian Jin, Sheng Di, Miao Yin

**Published:** 2026-12-12 | **Categories:** cs.RO, cs.CV, cs.DC | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.19717) | [PDF](https://arxiv.org/pdf/2612.19717)

<details>
<summary>Abstract</summary>

Interactive robot world models let policies be trained and evaluated without real-world interaction, but a policy is only as good as the physics of its model. Reinforcement learning (RL) post-training can optimize physical consistency, yet it is prohibitively expensive for these autoregressive models, and mostly wasted: physically critical moments are sparse, so most frames carry little signal yet cost as much as the rest. We present KeyTree, which organizes each clip's rollouts as a physics-aware prefix tree: rooted at a key moment, it generates its shared prefix once and branches only where...

</details>

<details>
<summary>Share</summary>

```
KeyTree: Efficient RL Post-Training for Interactive Robot World Models with Adaptive Prefix Trees

Interactive robot world models let policies be trained and evaluated without real-world interaction, but a policy is only as good as the physics of its model.

arXiv: https://arxiv.org/abs/2612.19717

#worldmodels #robotics
```

</details>

---

### [Imagine Beyond, Plan the Next: Future-Context Planning with Latent World Models](https://arxiv.org/abs/2612.18243)

**Authors:** Zichen Ai, Shaobo Yang, Yuhao Sun, Hongtong Li, Ziyang Ma et al. (8 authors)

**Published:** 2026-12-11 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.18243) | [PDF](https://arxiv.org/pdf/2612.18243)

<details>
<summary>Abstract</summary>

Latent world models support visual planning by predicting action consequences in compact representation spaces. In long-horizon tasks, longer action-conditioned rollouts accumulate model error, while matching a distant goal over a short horizon provides insufficient guidance for intermediate behavior. To guide planning with latent world models toward long-horizon task completion, we propose Future Context Planning (FCP), which uses predicted future context to generate locally executable subgoals consistent with subsequent task progress. A Future Context Generator jointly predicts sparse later...

</details>

<details>
<summary>Share</summary>

```
Imagine Beyond, Plan the Next: Future-Context Planning with Latent World Models

Latent world models support visual planning by predicting action consequences in compact representation spaces.

arXiv: https://arxiv.org/abs/2612.18243

#worldmodels #robotics
```

</details>

---

### [CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids](https://arxiv.org/abs/2612.17317)

**Authors:** Gaoxiang Zhao, Geng Chen, Lingjie Liu

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.17317) | [PDF](https://arxiv.org/pdf/2612.17317) | [Project Page](https://canonmimic.github.io)

<details>
<summary>Abstract</summary>

Whole-body motion tracking serves as a core foundation for humanoid motor skills and control. Yet as humanoid hardware diversifies rapidly, existing trackers still require per-robot training, motivating a single policy that generalizes across morphologies and transfers zero-shot to unseen humanoids. Prior cross-embodiment methods train one conditioned policy on real or generated bodies to absorb all variation across robots. However, humanoids differ not only in the physical properties that govern motion, but also in arbitrary interface conventions such as action scaling, reference frames, and...

</details>

<details>
<summary>Share</summary>

```
CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids

Whole-body motion tracking serves as a core foundation for humanoid motor skills and control.

arXiv: https://arxiv.org/abs/2612.17317
Project page: https://canonmimic.github.io

#worldmodels #robotics
```

</details>

---

### [CoMo-WM: Conservation-Structured Hybrid World Models for Free-Floating Coupled Manipulation](https://arxiv.org/abs/2612.14830)

**Authors:** Zizhe Wang, Jia Deng, Yunjian Zhang, Mengyi Yan

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.14830) | [PDF](https://arxiv.org/pdf/2612.14830)

<details>
<summary>Abstract</summary>

Most learned world models assume a fixed base and frictional surfaces. In free-floating coupled manipulation (orbital servicing, underwater ROVs, and aerial manipulators), arm motion drives non-holonomic base recoil via momentum conservation, while slight bumps can eject floating targets. Unstructured models and soft penalties accumulate horizon drift and degrade on out-of-distribution (OOD) mass ratios, whereas smooth physics networks struggle with contact impulses. We present CoMo-WM, a conservation-structured hybrid world model on $SE(3) \times \mathfrak{se}(3)^*$ combining coadjoint Strang...

</details>

<details>
<summary>Share</summary>

```
CoMo-WM: Conservation-Structured Hybrid World Models for Free-Floating Coupled Manipulation

Most learned world models assume a fixed base and frictional surfaces.

arXiv: https://arxiv.org/abs/2612.14830

#worldmodels #robotics
```

</details>

---

### [JEPAGeneralist: Generalizing Action-Conditioned Latent World Models with Video Model Rewards](https://arxiv.org/abs/2612.19163)

**Authors:** Haichao Zhang, Yijiang Li, Shwai He, Van Thanh Le, Nuno Vasconcelos et al. (6 authors)

**Published:** 2026-12-08 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.19163) | [PDF](https://arxiv.org/pdf/2612.19163)

<details>
<summary>Abstract</summary>

JEPA-style latent world models offer efficient future prediction in representation space, but their action-conditioned predictors are typically trained on narrow embodied datasets and struggle to generalize beyond the training distribution. In contrast, large controllable video world models encode broad visual-dynamics priors through large-scale video pretraining, but are too computationally expensive for online rollout and lack a direct interface to latent action-conditioned prediction. We introduce JEPAGeneralist, a framework that transfers generalist motion priors from video world models to...

</details>

<details>
<summary>Share</summary>

```
JEPAGeneralist: Generalizing Action-Conditioned Latent World Models with Video Model Rewards

JEPA-style latent world models offer efficient future prediction in representation space, but their action-conditioned predictors are typically trained on narrow embodied datasets and struggle to generalize beyond the...

arXiv: https://arxiv.org/abs/2612.19163

#worldmodels #robotics
```

</details>

---

### [A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games](https://arxiv.org/abs/2612.13376)

**Authors:** Francesco Petri, Charlotte Primiceri, Emanuele Musumeci, Vincenzo Suriani, Aldo Gangemi

**Published:** 2026-12-08 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.13376) | [PDF](https://arxiv.org/pdf/2612.13376)

<details>
<summary>Abstract</summary>

Robots in the real world need to make decisions in a chaotic environment, sometimes so quickly that they cannot afford the processing time of a large or remote reasoner. In this work, we present a small predictive world model that works on Cartesian coordinates rather than raw images, which significantly lowers its requirements for running locally on robot hardware. We apply this model to the domain of RoboCup Humanoid Soccer games, generating a varied dataset by integrating data from game footage and robot logs and converting it to the robot's subjective reference frame. We perform some preli...

</details>

<details>
<summary>Share</summary>

```
A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games

Robots in the real world need to make decisions in a chaotic environment, sometimes so quickly that they cannot afford the processing time of a large or remote reasoner.

arXiv: https://arxiv.org/abs/2612.13376

#worldmodels #robotics
```

</details>

---

### [Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization](https://arxiv.org/abs/2612.12812)

**Authors:** Sungjin Park, Woojin Lee, Junho Lee, Changjoo Nam

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.12812) | [PDF](https://arxiv.org/pdf/2612.12812)

<details>
<summary>Abstract</summary>

We propose a planning framework for multi-stage robotic manipulation using latent world models. We consider tasks in which some operations must be performed before others can succeed. Solving such tasks requires both task planning (i.e., which operations to perform and in what order) and continuous action planning (i.e., how to execute each operation). Existing world model planners either plan directly toward the goal observation or decompose tasks into shorter-horizon or object-centric subproblems. In both cases, the planner does not explicitly consider what each operation requires and achiev...

</details>

<details>
<summary>Share</summary>

```
Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization

We propose a planning framework for multi-stage robotic manipulation using latent world models.

arXiv: https://arxiv.org/abs/2612.12812

#worldmodels #robotics
```

</details>

---

### [Operator Language Model: a world model of PDEs with the precision of numerical solvers](https://arxiv.org/abs/2612.22806)

**Authors:** Juan Diego Toscano, Qile Jiang, George Em Karniadakis

**Published:** 2026-12-14 | **Categories:** cs.LG, cs.AI, math.NA | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.22806) | [PDF](https://arxiv.org/pdf/2612.22806)

<details>
<summary>Abstract</summary>

Partial differential equations (PDEs) express the laws of nature, which reach us in many forms: written descriptions, sparse measurements, and example solutions. Obtaining PDE solutions from these forms requires experts or large language models (LLMs) to write dedicated code for every problem, a costly and error-prone process. Here we introduce the operator language model (OLM), a world model of PDEs that obtains solutions across 30 families of equations directly from written descriptions, sparse measurements, or a few examples. Trained under a joint-embedding predictive architecture (JEPA), O...

</details>

<details>
<summary>Share</summary>

```
Operator Language Model: a world model of PDEs with the precision of numerical solvers

Partial differential equations (PDEs) express the laws of nature, which reach us in many forms: written descriptions, sparse measurements, and example solutions.

arXiv: https://arxiv.org/abs/2612.22806

#worldmodels #robotics
```

</details>

---

### [Fast World Models Without Losing Sight of Objects](https://arxiv.org/abs/2612.20875)

**Authors:** Xingdong Li, Junyu Chen, Jiaxiang Zhou, Fangming Zhao, Xiaofei Yue et al. (6 authors)

**Published:** 2026-12-13 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.20875) | [PDF](https://arxiv.org/pdf/2612.20875)

<details>
<summary>Abstract</summary>

Latent world models built on Joint-Embedding Predictive Architectures (JEPAs) let embodied agents plan directly in a learned feature space, but current designs trade planning speed against object-level detail. Object-centric models keep objects separate, but plan slowly and blur boundaries on coarse patch grids; holistic models plan quickly, but lose objects under occlusion. We show that this trade-off is not inherent, because the two limits arise at separate stages that require different inductive biases. Perception on continuous images needs local spatial precision and multi-scale detail to...

</details>

<details>
<summary>Share</summary>

```
Fast World Models Without Losing Sight of Objects

Latent world models built on Joint-Embedding Predictive Architectures (JEPAs) let embodied agents plan directly in a learned feature space, but current designs trade planning speed against object-level detail.

arXiv: https://arxiv.org/abs/2612.20875

#worldmodels #robotics
```

</details>

---

### [RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation](https://arxiv.org/abs/2612.20098)

**Authors:** Yingyan Hou, Yi Jiang, Wanxuan Lu, Liangyu Xu, Yilong Zhang et al. (9 authors)

**Published:** 2026-12-12 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.20098) | [PDF](https://arxiv.org/pdf/2612.20098) | [Code](https://github.com/AICyberTeam/RingMo-World)

<details>
<summary>Abstract</summary>

Remote sensing (RS) captures the dynamic world at large spatial scales with fine-grained details, and supports a broad spectrum of tasks spanning perception, understanding, prediction, and generation. However, existing RS foundation models each cover only a subset of these tasks, leaving the cross-task spatiotemporal regularities that connect them largely unmodeled. Moreover, world models developed for natural scenes cannot be directly transferred to RS due to its densely co-existing targets, tightly coupled spatiotemporal interactions, and broad scales ranging from sub-meter to kilometers and...

</details>

<details>
<summary>Share</summary>

```
RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation

Remote sensing (RS) captures the dynamic world at large spatial scales with fine-grained details, and supports a broad spectrum of tasks spanning perception, understanding, prediction, and generation.

arXiv: https://arxiv.org/abs/2612.20098
Code: https://github.com/AICyberTeam/RingMo-World

#worldmodels #robotics
```

</details>

---

### [ForensicWorld: A Residual World Model of Authentic Imaging for Generalizable Image Manipulation Localization](https://arxiv.org/abs/2612.19747)

**Authors:** Abhineet Kumar Pandey

**Published:** 2026-12-12 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.19747) | [PDF](https://arxiv.org/pdf/2612.19747)

<details>
<summary>Abstract</summary>

Image manipulation localizers generalize poorly beyond the editors, generators and postprocessing seen in training. We argue that what they lack is an explicit model of authentic imaging: an edited region is one whose low-level traces cannot be explained by the rest of the image. ForensicWorld makes this model concrete. A masked-state predictor regenerates the forensic trace state of any region from its visible context; its targets are exclusively authentic trace states, including those of the true pre-edit image whenever one can be recovered, and it includes a learned prior over authentic cam...

</details>

<details>
<summary>Share</summary>

```
ForensicWorld: A Residual World Model of Authentic Imaging for Generalizable Image Manipulation Localization

Image manipulation localizers generalize poorly beyond the editors, generators and postprocessing seen in training.

arXiv: https://arxiv.org/abs/2612.19747

#worldmodels #robotics
```

</details>

---

### [Topology Governs Steerability: Geometry and Causal Control of Physical Variables in V-JEPA 2](https://arxiv.org/abs/2612.18975)

**Authors:** Vishal Das, Vivek Khetan

**Published:** 2026-12-11 | **Categories:** cs.AI, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.18975) | [PDF](https://arxiv.org/pdf/2612.18975)

<details>
<summary>Abstract</summary>

Video world models learn rich motion representations, yet linear decodability does not guarantee causal control. We study a frozen V-JEPA 2 encoder on a simplified synthetic testbed (16-frame single-disk videos) to isolate how representation geometry governs steering across direction, speed, and acceleration. Under leak-free salience pooling and held-out-value evaluation, all three variables are strongly linearly decodable and, contrary to prior claims, comparably redundant (67-71 rounds of linear probe erasure before $R^2$ halves). Instead, topology separates them: speed and acceleration lie...

</details>

<details>
<summary>Share</summary>

```
Topology Governs Steerability: Geometry and Causal Control of Physical Variables in V-JEPA 2

Video world models learn rich motion representations, yet linear decodability does not guarantee causal control.

arXiv: https://arxiv.org/abs/2612.18975

#worldmodels #robotics
```

</details>

---

### [Forward Proposals, Backward Anchors: Bidirectional Planning in Hierarchical World Models](https://arxiv.org/abs/2612.19224)

**Authors:** Yican Zhao, Haoyu Liu, Ruizhe Wang, Bolin Yang, Miao Xu et al. (8 authors)

**Published:** 2026-12-11 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.19224) | [PDF](https://arxiv.org/pdf/2612.19224)

<details>
<summary>Abstract</summary>

Hierarchical world models plan from pixels by searching for action sequences whose predicted outcome matches a goal. Every plan grows forward from the current state, so when the direct route is blocked the most promising candidates all lead into the obstacle. We introduce FoBA, a planner for frozen hierarchical JEPA models that pairs learned forward proposals with a backward module. The module generates backward anchors, candidate plan endings conditioned on the goal that are spliced onto forward prefixes, and a reachability head that rejects splices moving away from the goal and ranks all can...

</details>

<details>
<summary>Share</summary>

```
Forward Proposals, Backward Anchors: Bidirectional Planning in Hierarchical World Models

Hierarchical world models plan from pixels by searching for action sequences whose predicted outcome matches a goal.

arXiv: https://arxiv.org/abs/2612.19224

#worldmodels #robotics
```

</details>

---

### [ProtWorld: An Action-Conditioned World Model of Protein Molecular Dynamics](https://arxiv.org/abs/2612.18259)

**Authors:** Jeongchan Kim, Hongeun Kim, Jong Chul Ye

**Published:** 2026-12-11 | **Categories:** cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.18259) | [PDF](https://arxiv.org/pdf/2612.18259)

<details>
<summary>Abstract</summary>

Protein function often relies on transitions between long-lived conformations, known as metastable states, which are costly to capture with molecular dynamics (MD) simulations that advance in femtosecond steps. Existing generative approaches sample equilibrium conformations or emulate MD, but steering them toward a chosen state relies on a specified target structure or on external guidance. We introduce ProtWorld, an action-conditioned protein dynamics world model that predicts future structures at a specified physical time lag. Trained solely on unlabeled MD trajectories, an action lens maps...

</details>

<details>
<summary>Share</summary>

```
ProtWorld: An Action-Conditioned World Model of Protein Molecular Dynamics

Protein function often relies on transitions between long-lived conformations, known as metastable states, which are costly to capture with molecular dynamics (MD) simulations that advance in femtosecond steps.

arXiv: https://arxiv.org/abs/2612.18259

#worldmodels #robotics
```

</details>

---

### [ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling](https://arxiv.org/abs/2612.22746)

**Authors:** Dongxu Wei, Minqing Huang, Tingguang Zhou, Hangning Zhou, Feiyang Tan et al. (7 authors)

**Published:** 2026-12-14 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.22746) | [PDF](https://arxiv.org/pdf/2612.22746)

<details>
<summary>Abstract</summary>

World-action models (WAMs) learn future scene dynamics alongside actions for autonomous driving, yet how world representations affect planning remains unclear. We propose ReWAM, a unified framework for studying how world representations shape planning. Under a common architecture, ReWAM instantiates inverse dynamics model, world model, and world-action model across nine representations spanning VAE latents, visual foundation features, and driving-specific BEV features, while making even implicit foundation latents visually inspectable as videos. We evaluate these models progressively through a...

</details>

<details>
<summary>Share</summary>

```
ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling

World-action models (WAMs) learn future scene dynamics alongside actions for autonomous driving, yet how world representations affect planning remains unclear.

arXiv: https://arxiv.org/abs/2612.22746

#worldmodels #robotics
```

</details>

---

### [I-WAM: Data-Efficient In-Context Learning from Human Videos with Supervised Interaction Tokens](https://arxiv.org/abs/2612.21000)

**Authors:** Wenzhen Li, Haojian Huang, Chenxu Zhang, Xiaofang Wu, Pingrui Zhang et al. (8 authors)

**Published:** 2026-12-13 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.21000) | [PDF](https://arxiv.org/pdf/2612.21000)

<details>
<summary>Abstract</summary>

In-context robot imitation asks a policy to perform the manipulation task shown in a single human video within its own workspace, without updating weights at test time. Current world action models condition directly on raw human videos and infer the demonstrated interactions only indirectly through future-frame and action losses, which forces them to rely on large robot pretraining corpora and extensive human-robot paired datasets. We introduce I-WAM, a world action model that supervises these interactions explicitly. Given a human demonstration, I-WAM extracts structured tokens covering the i...

</details>

<details>
<summary>Share</summary>

```
I-WAM: Data-Efficient In-Context Learning from Human Videos with Supervised Interaction Tokens

In-context robot imitation asks a policy to perform the manipulation task shown in a single human video within its own workspace, without updating weights at test time.

arXiv: https://arxiv.org/abs/2612.21000

#worldmodels #robotics
```

</details>

---

### [DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071)

**Authors:** Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen et al. (8 authors)

**Published:** 2026-12-10 (updated 2026-12-13) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.17071) | [PDF](https://arxiv.org/pdf/2612.17071)

<details>
<summary>Abstract</summary>

Controllable video generation synthesizes high-fidelity driving views, offering a promising foundation for interactive driving simulation. However, traffic events and participant behavior remain encoded in externally supplied layouts and trajectories rather than generated autonomously as the world evolves. We introduce DriveVerse, an agentic driving world model that autonomously constructs safety-critical scenarios and supports closed-loop interaction with driving policies. Built around a shared harness, DriveVerse integrates VLM-based subagents, a traffic execution layer, and a controllable m...

</details>

<details>
<summary>Share</summary>

```
DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation

Controllable video generation synthesizes high-fidelity driving views, offering a promising foundation for interactive driving simulation.

arXiv: https://arxiv.org/abs/2612.17071

#worldmodels #robotics
```

</details>

---

### [AssetWeave: Closing the Asset-to-Data Loop for Contact-Rich Robot Learning](https://arxiv.org/abs/2612.16464)

**Authors:** Zhifei Teng, Bo Feng, Zong Chen, Cheng Jiang, Yong Chen et al. (10 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.16464) | [PDF](https://arxiv.org/pdf/2612.16464)

<details>
<summary>Abstract</summary>

Simulation scales contact-rich manipulation data, yet prevailing workflows often fix assets and sensors upfront and feed rollouts one-way into training. Simplified assets may omit internal load paths, costly tactile models do not necessarily improve task-state recovery, and data collection may overlook evolving learning needs. We investigate how simulation can efficiently acquire task-relevant physical information and present AssetWeave, an asset-to-data framework that treats simulated assets as configurable physical experiments. AssetWeave constructs parameterized assets to elicit informative...

</details>

<details>
<summary>Share</summary>

```
AssetWeave: Closing the Asset-to-Data Loop for Contact-Rich Robot Learning

Simulation scales contact-rich manipulation data, yet prevailing workflows often fix assets and sensors upfront and feed rollouts one-way into training.

arXiv: https://arxiv.org/abs/2612.16464

#worldmodels #robotics
```

</details>

---

### [Learning Latent Skills for Hierarchical World Models](https://arxiv.org/abs/2612.16244)

**Authors:** Muyang Lyu, Tianqiu Zhang, Fang Fang, Si Wu

**Published:** 2026-12-10 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.16244) | [PDF](https://arxiv.org/pdf/2612.16244)

<details>
<summary>Abstract</summary>

Skills provide reusable behavioral templates that humans draw on to guide their behavior while adapting their movements to different contexts. Learning such skills from videos without action labels remains challenging because latent actions capture local visual transitions, while task instructions describe goals over longer time horizons. Existing approaches often require action labels or learn skills without jointly grounding them in language and action dynamics. We introduce a latent skill model that aligns a bottom-up encoder of video-derived latent action sequences with a top-down policy c...

</details>

<details>
<summary>Share</summary>

```
Learning Latent Skills for Hierarchical World Models

Skills provide reusable behavioral templates that humans draw on to guide their behavior while adapting their movements to different contexts.

arXiv: https://arxiv.org/abs/2612.16244

#worldmodels #robotics
```

</details>

---

### [ExFlow: Learning Executable Control Plans through Rollout-Grounded Training across Diverse World Models](https://arxiv.org/abs/2612.16079)

**Authors:** Jiaxiang Zhou, HaoRan Wang, Qiyuan Zhang, Xiao Liu, Yiqun Zhou et al. (9 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.16079) | [PDF](https://arxiv.org/pdf/2612.16079)

<details>
<summary>Abstract</summary>

Effective visual planning with limited candidate budgets requires both executable control plans and goal-conditioned proposals that lead to favorable outcomes. We present ExFlow, a two-stage rollout-grounded framework for frozen action-conditioned world models. Stage 1 learns compact executable plans through a trajectory recognizer and history-aware decoder, supervised by action reconstruction and recursive multi-step rollouts. With this interface fixed, Stage 2 trains a goal-conditioned Flow through complete candidate rollouts, combining soft best-of-$N$ optimization with Flow Matching and pa...

</details>

<details>
<summary>Share</summary>

```
ExFlow: Learning Executable Control Plans through Rollout-Grounded Training across Diverse World Models

Effective visual planning with limited candidate budgets requires both executable control plans and goal-conditioned proposals that lead to favorable outcomes.

arXiv: https://arxiv.org/abs/2612.16079

#worldmodels #robotics
```

</details>

---

### [MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies](https://arxiv.org/abs/2612.14899)

**Authors:** Yifan Liu, Fangyi Dai, Shiyuan Wang, Jiacai Wang, Changxin Huang et al. (6 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.14899) | [PDF](https://arxiv.org/pdf/2612.14899)

<details>
<summary>Abstract</summary>

Robotic world models can reduce the physics-simulator interactions and time required to train quadrupedal locomotion policies. However, learning accurate world models across diverse terrains remains challenging because of diverse contact dynamics. Terrain geometry also changes foot contact timing, making abrupt joint-velocity changes at touchdown difficult to predict. To address these challenges, this paper presents the Multi-Terrain Robotic World Model (MT-RWM) and an associated policy training framework. MT-RWM comprises a variational autoencoder-based terrain geometry encoder, the Action-Qu...

</details>

<details>
<summary>Share</summary>

```
MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies

Robotic world models can reduce the physics-simulator interactions and time required to train quadrupedal locomotion policies.

arXiv: https://arxiv.org/abs/2612.14899

#worldmodels #robotics
```

</details>

---

### [GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling](https://arxiv.org/abs/2612.13192)

**Authors:** Xin Long, Yue Cao, Ziyue Zhang, Guanqiu Guo, Chuan Yan et al. (9 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.13192) | [PDF](https://arxiv.org/pdf/2612.13192)

<details>
<summary>Abstract</summary>

Many manipulation tasks depend on things the robot can no longer see, such as how many blocks are already inside an opaque bin, which cube was highlighted a moment ago, or whether an object was moved by the robot or by a person. Vision-language-action policies act on what is currently in view and fail once the view no longer tells the whole story, and existing memories kept as text, keyframes, or predicted images make it hard to tell whether the next step has actually been completed. We present GraphGit, a manipulation system that remembers the scene as a versioned scene graph, in which every...

</details>

<details>
<summary>Share</summary>

```
GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling

Many manipulation tasks depend on things the robot can no longer see, such as how many blocks are already inside an opaque bin, which cube was highlighted a moment ago, or whether an object was moved by the robot or b...

arXiv: https://arxiv.org/abs/2612.13192

#worldmodels #robotics
```

</details>

---

### [C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots](https://arxiv.org/abs/2612.13812)

**Authors:** Sumin Hu, Yukang Cao, Rahul Moorthy Mahesh, Volkan Isler

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.13812) | [PDF](https://arxiv.org/pdf/2612.13812)

<details>
<summary>Abstract</summary>

Imagine a mobile robot equipped with a camera is given a single image and must drive to the pose implicitly specified by the image. As the robot moves, the scene in the image can go out of sight, and non-holonomic motion constraints make this problem hard for classical visual servoing methods. We present C-WARP (Confidence-Aware World-Action-Reward Prediction), a long-range visual servoing method that decides when to pursue an estimated goal pose, when to seek better visual evidence, and when to stop. C-WARP localizes the goal image in a visual SLAM map, so the estimate survives visibility los...

</details>

<details>
<summary>Share</summary>

```
C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots

Imagine a mobile robot equipped with a camera is given a single image and must drive to the pose implicitly specified by the image.

arXiv: https://arxiv.org/abs/2612.13812

#worldmodels #robotics
```

</details>

---

### [MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model](https://arxiv.org/abs/2612.12622)

**Authors:** Zejian Kang, Mingyu Ma, Zekai Chen, Boyang Shen, Jianjie Zhang et al. (12 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.12622) | [PDF](https://arxiv.org/pdf/2612.12622)

<details>
<summary>Abstract</summary>

Monocular motion capture recovers 3D human movement from video, providing whole-body demonstrations that humanoid robots can imitate. The robot's controller tracks a reference motion, a sequence of target poses inferred from the video. Even when the targets match the person in the video, the robot can miss a gesture or fall. Each action changes the state from which the controller tracks the next pose, so a later error can originate in an earlier target. MimicPhys uses a differentiable world model to predict the motion produced by a fixed controller. We compare predicted poses with synchronized...

</details>

<details>
<summary>Share</summary>

```
MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model

Monocular motion capture recovers 3D human movement from video, providing whole-body demonstrations that humanoid robots can imitate.

arXiv: https://arxiv.org/abs/2612.12622

#worldmodels #robotics
```

</details>

---

### [Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction](https://arxiv.org/abs/2612.12429)

**Authors:** Yifei Yang, Yueyue Hou, Cheng Xu, Zhexin Zhang, Zhixin Wu et al. (8 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.12429) | [PDF](https://arxiv.org/pdf/2612.12429)

<details>
<summary>Abstract</summary>

World models offer an efficient path to humanoid motion tracking compared to costly model-free reinforcement learning. However, existing humanoid world models observe only the robot state, or add local ground height and clearance, which describe static terrain but not movable objects. We introduce ContactWM, a world model that represents the environment through pairwise contact tokens. Our key insight is that diverse interactions share the same physical mechanism of local body-surface contact, enabling a uniform token representation across scenes and objects. At each imagined state, a differen...

</details>

<details>
<summary>Share</summary>

```
Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction

World models offer an efficient path to humanoid motion tracking compared to costly model-free reinforcement learning.

arXiv: https://arxiv.org/abs/2612.12429

#worldmodels #robotics
```

</details>

---

### [From Representation Learning to Reshaping Latent Geometry in World Models](https://arxiv.org/abs/2612.19374)

**Authors:** Rémi Al Ajroudi, Oumayma Bounou, Frederike Dümbgen

**Published:** 2026-12-11 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.19374) | [PDF](https://arxiv.org/pdf/2612.19374)

<details>
<summary>Abstract</summary>

Latent world models encode high-dimensional observations into compact representations, where the dynamics can be learned and used for planning. Their representation quality is typically evaluated based on few-step prediction accuracy, while goal-conditioned planning aims to minimize the distance between long-term predictions and an encoded goal. In this work, we show that without proper supervision, the representation's metric consistency is poor, meaning that latent distances do not align well with the optimal cost of reaching the goal. We then reshape latent geometry using these costs and ge...

</details>

<details>
<summary>Share</summary>

```
From Representation Learning to Reshaping Latent Geometry in World Models

Latent world models encode high-dimensional observations into compact representations, where the dynamics can be learned and used for planning.

arXiv: https://arxiv.org/abs/2612.19374

#worldmodels #robotics
```

</details>

---

### [PersistentMem: Continual 3D Memory for Long-Horizon Video World Models](https://arxiv.org/abs/2612.16990)

**Authors:** Jiaxing Yu, Dongyang Ren, Yishuo Xu, Xiaoyu Zhan, Dongjie Fu et al. (9 authors)

**Published:** 2026-12-10 (updated 2026-12-11) | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.16990) | [PDF](https://arxiv.org/pdf/2612.16990)

<details>
<summary>Abstract</summary>

Video world models predict future states through video generation conditioned on scene history and interactive controls. Maintaining spatial consistency remains challenging over long-horizons, particularly when revisiting previously established scenes. Recent advances in memory mechanisms have improved generation consistency, yet their effectiveness degrades as generation extends. We present PersistentMem, a continual 3D memory mechanism for long-horizon video world models. Our method maintains a persistent RGB-D memory through geometric alignment and constructs 3D geometry for subsequent vide...

</details>

<details>
<summary>Share</summary>

```
PersistentMem: Continual 3D Memory for Long-Horizon Video World Models

Video world models predict future states through video generation conditioned on scene history and interactive controls.

arXiv: https://arxiv.org/abs/2612.16990

#worldmodels #robotics
```

</details>

---

### [When Good Plans Rank Low: A Geometry-Guided Planner for Visual World Models](https://arxiv.org/abs/2612.16738)

**Authors:** Dongquan Zheng, Haowen Shi, Tengfei Shao

**Published:** 2026-12-10 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.16738) | [PDF](https://arxiv.org/pdf/2612.16738)

<details>
<summary>Abstract</summary>

A visual world-model planner can rank a route that fails to clear an obstacle above one that clears it, even when both outcomes can be read from its predicted endpoints. We identify such cases in TwoRoom, PointMaze, and Wall by replaying the same candidate action sequences in simulation and checking whether a linear position readout distinguishes their outcomes. We introduce a geometry-guided planner that scores direct motion in a position-sensitive subspace of the frozen model's predictions and uses visible openings to guide detours. The controller executes short action segments and replans f...

</details>

<details>
<summary>Share</summary>

```
When Good Plans Rank Low: A Geometry-Guided Planner for Visual World Models

A visual world-model planner can rank a route that fails to clear an obstacle above one that clears it, even when both outcomes can be read from its predicted endpoints.

arXiv: https://arxiv.org/abs/2612.16738

#worldmodels #robotics
```

</details>

---

### [The Answer Lies Within: Inferring Hidden Physics from a World Model's Own Jacobian](https://arxiv.org/abs/2612.16033)

**Authors:** Chenxu Zhang, Yirui Yuan, Chenyang Zheng, Wolin Liang, Chen Li et al. (7 authors)

**Published:** 2026-12-10 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.16033) | [PDF](https://arxiv.org/pdf/2612.16033)

<details>
<summary>Abstract</summary>

Latent world models plan by predicting action outcomes, but in a new environment, physical properties such as mass and friction cannot be read from images, and predictions degrade. Existing adaptation methods can raise planning success without reliably using evidence from the current environment. We ask what a world model lacks. Analyzing trained models, we find that it lacks conditions, not laws: adjusting only the environment condition of a frozen predictor is comparable to retraining it and recovers the error reduction obtained with the true physical parameters, and the model's own local re...

</details>

<details>
<summary>Share</summary>

```
The Answer Lies Within: Inferring Hidden Physics from a World Model's Own Jacobian

Latent world models plan by predicting action outcomes, but in a new environment, physical properties such as mass and friction cannot be read from images, and predictions degrade.

arXiv: https://arxiv.org/abs/2612.16033

#worldmodels #robotics
```

</details>

---

### [WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction](https://arxiv.org/abs/2612.15307)

**Authors:** Jianjie Fang, Xin Zhang, Peizhi Tang, Zhiheng Zheng, Zhaolu Wang et al. (19 authors)

**Published:** 2026-12-09 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.15307) | [PDF](https://arxiv.org/pdf/2612.15307)

<details>
<summary>Abstract</summary>

Turning a real-world observation or user instruction into a persistent interactive world requires unifying spatial structure, physical causality, continuous editing, and real-time photorealistic synthesis around one evolving state. We introduce WorldScape 3.0, a reality-grounded agentic world modeling framework built upon an executable, versioned, and extensible white-box scene representation, offering four core capabilities: (1) Open-ended agentic world construction: from a single photo, monocular video, natural language, or multimodal input, our Agentic World Model equips foundation multimod...

</details>

<details>
<summary>Share</summary>

```
WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction

Turning a real-world observation or user instruction into a persistent interactive world requires unifying spatial structure, physical causality, continuous editing, and real-time photorealistic synthesis around one e...

arXiv: https://arxiv.org/abs/2612.15307

#worldmodels #robotics
```

</details>

---

### [AMODE: Action-Grounded Motion Decomposition for Efficient Visual World Models](https://arxiv.org/abs/2612.15008)

**Authors:** Le-Tuan Nguyen, Minh-Duong Nguyen, Dung D. Le

**Published:** 2026-12-09 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.15008) | [PDF](https://arxiv.org/pdf/2612.15008)

<details>
<summary>Abstract</summary>

Transformer-based visual world models often process observations holistically, leading to inefficient modeling of temporally redundant visual content. This wastes model capacity, slows imagined rollouts, and can bias models to static scene reconstruction. In results, different actions produce averaged futures, weakens causal reasoning and makes imagined rollouts unreliable for control. We introduce AMODE, an efficient extension for TSSM-based visual world model that anchors transitions on the previous latent state and predicts action-driven residual motion updates. This design preserves full s...

</details>

<details>
<summary>Share</summary>

```
AMODE: Action-Grounded Motion Decomposition for Efficient Visual World Models

Transformer-based visual world models often process observations holistically, leading to inefficient modeling of temporally redundant visual content.

arXiv: https://arxiv.org/abs/2612.15008

#worldmodels #robotics
```

</details>

---

### [Back to Structure: Refining Object State Predictions in World Models with Latent Graph Representations](https://arxiv.org/abs/2612.14321)

**Authors:** Yipeng Li, Zezhong Ding, Xike Xie

**Published:** 2026-12-09 | **Categories:** cs.LG, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.14321) | [PDF](https://arxiv.org/pdf/2612.14321)

<details>
<summary>Abstract</summary>

World models predict scene evolution by learning how objects change and interact. Their learned perception and dynamics components provide a reusable foundation, yet the underlying object relations are often left implicit, lacking explicit structural inductive biases. This motivates a relational plug-in that brings explicit structure to predictions while reusing pretrained components. It must fit the host's existing prediction interfaces and refine states without distorting its learned representations. We therefore introduce RelWorld, a graph-structured plug-in that organizes object dependenci...

</details>

<details>
<summary>Share</summary>

```
Back to Structure: Refining Object State Predictions in World Models with Latent Graph Representations

World models predict scene evolution by learning how objects change and interact.

arXiv: https://arxiv.org/abs/2612.14321

#worldmodels #robotics
```

</details>

---

### [SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients](https://arxiv.org/abs/2612.18505)

**Authors:** Haitong He, Hairuo Wei, Xinrong Yang, Zikang Zhu, Yangsheng Ye et al. (9 authors)

**Published:** 2026-12-11 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.18505) | [PDF](https://arxiv.org/pdf/2612.18505)

<details>
<summary>Abstract</summary>

Imitating human motion helps humanoid robots learn diverse whole-body skills. Most reference motions are recorded on flat ground, but uneven terrain requires adjustments to foot placement and timing. We hypothesize that terrain- and contact-related gradients help the robot make these adjustments. We present SHADOW, a single controller trained through a terrain-grounded differentiable world model using flat-ground references on independently sampled terrains. A planar foothold gradient guides the feet away from stair edges. At each rollout step, forward kinematics computes terrain geometry from...

</details>

<details>
<summary>Share</summary>

```
SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients

Imitating human motion helps humanoid robots learn diverse whole-body skills.

arXiv: https://arxiv.org/abs/2612.18505

#worldmodels #robotics
```

</details>

---

### [BodyFutures: Predictive Interoception for Preserving Future Action Capacity Under Self-Induced Degradation](https://arxiv.org/abs/2612.17733)

**Authors:** Rahath Malladi, Rajesh K. Gupta, Tauhidur Rahman

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.17733) | [PDF](https://arxiv.org/pdf/2612.17733)

<details>
<summary>Abstract</summary>

Robots do not remain the same as they act. Sustained effort heats motors, depletes energy, accumulates damage, and can gradually reduce the physical action delivered by the same command. Yet most learned dynamics models focus on how actions change the external world while implicitly treating the robot's own action interface as fixed. We ask instead whether a robot can predict how its actions will change what its body is capable of doing next. We call this predictive interoception: action-conditioned prediction of future internal body state and embodied capability. To study it, we introduce Fut...

</details>

<details>
<summary>Share</summary>

```
BodyFutures: Predictive Interoception for Preserving Future Action Capacity Under Self-Induced Degradation

Robots do not remain the same as they act.

arXiv: https://arxiv.org/abs/2612.17733

#worldmodels #robotics
```

</details>

---

### [TrackBack: Improving Humanoid Motion Executability via Closed-Loop Execution Feedback](https://arxiv.org/abs/2612.16392)

**Authors:** Tianyu Xiong, Yi Lu, Qingrui Zhao, Xiao-Xiao Long, Qiu Shen et al. (6 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.16392) | [PDF](https://arxiv.org/pdf/2612.16392)

<details>
<summary>Abstract</summary>

Recovering physically executable humanoid motions from monocular video offers a scalable path toward robot skill acquisition. However, because reference estimation is decoupled from closed-loop control, even kinematically accurate video estimates frequently drift or lose balance during execution. We introduce TrackBack, a lightweight refinement module that improves the physical executability of humanoid reference motions by backpropagating closed-loop tracking dynamics through a differentiable world model. By locking the estimated root trajectory and refining only joint commands in a single fo...

</details>

<details>
<summary>Share</summary>

```
TrackBack: Improving Humanoid Motion Executability via Closed-Loop Execution Feedback

Recovering physically executable humanoid motions from monocular video offers a scalable path toward robot skill acquisition.

arXiv: https://arxiv.org/abs/2612.16392

#worldmodels #robotics
```

</details>

---

### [BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy](https://arxiv.org/abs/2612.16041)

**Authors:** Zhen Yang, Peizhong Ge, Muzi Wang, Yihan Fang, Ruixiang Wang et al. (11 authors)

**Published:** 2026-12-10 (updated 2026-12-12) | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.16041) | [PDF](https://arxiv.org/pdf/2612.16041)

<details>
<summary>Abstract</summary>

Enabling humanoid robots to perform diverse real-world tasks autonomously often requires carefully designed control hierarchies and large-scale model training, making it costly to deploy these capabilities on new humanoid embodiments. Building on the perception and planning capabilities of pretrained vision-language models (VLMs), we introduce BodyHarness, a simple, unified two-level framework that pairs a pretrained VLM with efficiently trained motor experts for diverse whole-body tasks. Given an instruction and the current observation, the VLM identifies task-relevant objects, decomposes the...

</details>

<details>
<summary>Share</summary>

```
BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy

Enabling humanoid robots to perform diverse real-world tasks autonomously often requires carefully designed control hierarchies and large-scale model training, making it costly to deploy these capabilities on new huma...

arXiv: https://arxiv.org/abs/2612.16041

#worldmodels #robotics
```

</details>

---

### [RoboExam: A Shared-Task Benchmark for Robotic Components and Systems](https://arxiv.org/abs/2612.15228)

**Authors:** Weimin Ouyang, Jixian Wu, Ziyi Wang, Yi Zhang, Xiaobao Wei et al. (19 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.15228) | [PDF](https://arxiv.org/pdf/2612.15228)

<details>
<summary>Abstract</summary>

Robotic agents increasingly integrate vision-language reasoning, action-outcome prediction, and robot control into interactive control loops. However, vision-language models (VLMs), action-conditioned world models (ACWMs), and robot policies are typically evaluated on separate benchmarks with different tasks and conditions. This makes it difficult to compare their task-specific strengths and trace how component outputs inform execution. We therefore introduce RoboExam, a benchmark and evaluation toolkit with three simulation tracks for VLM agents, ACWMs, and robot policies. The tracks share ma...

</details>

<details>
<summary>Share</summary>

```
RoboExam: A Shared-Task Benchmark for Robotic Components and Systems

Robotic agents increasingly integrate vision-language reasoning, action-outcome prediction, and robot control into interactive control loops.

arXiv: https://arxiv.org/abs/2612.15228

#worldmodels #robotics
```

</details>

---

### [DashWorld: Benchmarking Visual World Modeling on Dashboards](https://arxiv.org/abs/2612.17885)

**Authors:** Amirhossein Dabiriaghdam, Amirhossein Abaskohi, Mir Rayat Imtiaz Hossain, Adyesha Singhdeo, Lele Wang et al. (6 authors)

**Published:** 2026-12-11 | **Categories:** cs.CV, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.17885) | [PDF](https://arxiv.org/pdf/2612.17885)

<details>
<summary>Abstract</summary>

Interactive dashboards are critical for data analysis in healthcare, business, and other domains. To collaborate effectively in this setting, however, an AI model must do more than understand what a dashboard currently shows: it must predict the visual consequences of an interaction, such as filtering, selection, or navigation, before observing its outcome. In essence, it needs a reliable world model of the dashboard, allowing it to plan and evaluate candidate interactions without executing them. Yet whether recent vision-language models (VLMs) and instruction-based image editing (IIE) models...

</details>

<details>
<summary>Share</summary>

```
DashWorld: Benchmarking Visual World Modeling on Dashboards

Interactive dashboards are critical for data analysis in healthcare, business, and other domains.

arXiv: https://arxiv.org/abs/2612.17885

#worldmodels #robotics
```

</details>

---

### [Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models](https://arxiv.org/abs/2612.16972)

**Authors:** Jiayi Zhou, Zuntao Liu, Xiuying Wang, Sifeng Shang, Chenyu Lin et al. (6 authors)

**Published:** 2026-12-10 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.16972) | [PDF](https://arxiv.org/pdf/2612.16972)

<details>
<summary>Abstract</summary>

World-action models (WAMs), which predict futures to guide robot control, mostly rely on extensive action supervision and condition action prediction on a single sampled future that is vulnerable to errors. We introduce MIRAI, a latent WAM that marginalizes over multiple latent futures for action prediction and is pretrained in a self-supervised way on about 1,400 hours of video without using action labels. Specifically, MIRAI consists of a latent action model and a video world model, which are jointly trained for future reconstruction in the latent VAE space. Moreover, we propose a test-time...

</details>

<details>
<summary>Share</summary>

```
Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models

World-action models (WAMs), which predict futures to guide robot control, mostly rely on extensive action supervision and condition action prediction on a single sampled future that is vulnerable to errors.

arXiv: https://arxiv.org/abs/2612.16972

#worldmodels #robotics
```

</details>

---

### [Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles](https://arxiv.org/abs/2612.15943)

**Authors:** Amirhossein Abaskohi, Yuhang He, Neel Joshi, Peter West, Giuseppe Carenini et al. (6 authors)

**Published:** 2026-12-10 | **Categories:** cs.CL, cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.15943) | [PDF](https://arxiv.org/pdf/2612.15943)

<details>
<summary>Abstract</summary>

Vision-language agents solve long-horizon visual puzzles better when they reason before acting, but explicit reasoning incurs thousands of tokens per move, and fine-tuning agents to write out their reasoning generalizes poorly. Latent reasoning is far cheaper, yet it is unclear what latent steps should contain, and agents often ignore them. In puzzles and games, however, the correct reasoning is available during training: the game engine knows the true state, and an exact solver knows the optimal plan. We introduce PLAR, which distills this privileged reasoner into the latent reasoning of a vi...

</details>

<details>
<summary>Share</summary>

```
Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles

Vision-language agents solve long-horizon visual puzzles better when they reason before acting, but explicit reasoning incurs thousands of tokens per move, and fine-tuning agents to write out their reasoning generaliz...

arXiv: https://arxiv.org/abs/2612.15943

#worldmodels #robotics
```

</details>

---

### [MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling](https://arxiv.org/abs/2612.13011)

**Authors:** Henglei Lv, Bailin Deng, Xiaoqiang Liu, Yan Zhou, Pengfei Wan et al. (6 authors)

**Published:** 2026-12-08 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.13011) | [PDF](https://arxiv.org/pdf/2612.13011)

<details>
<summary>Abstract</summary>

Transferring manipulation motion between human hands and robot arms requires preserving movement while adapting its appearance and articulation to a new scene and embodiment. Latent actions offer a unified interface, but video self-reconstruction alone can entangle body motion with source appearance, object dynamics, and camera changes. We present a latent-action world model that uses a pretrained video model directly as its decoder and jointly learns the latent interface through video, action, and camera-trajectory reconstruction. A Mixture-of-Transformers combines grouped latents, dual-mask...

</details>

<details>
<summary>Share</summary>

```
MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling

Transferring manipulation motion between human hands and robot arms requires preserving movement while adapting its appearance and articulation to a new scene and embodiment.

arXiv: https://arxiv.org/abs/2612.13011

#worldmodels #robotics
```

</details>

---
