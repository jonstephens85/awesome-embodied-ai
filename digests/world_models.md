# World Models

Papers on world models for robotics, video prediction, interactive simulation, and planning.

**Last updated:** 2026-12-17 20:18 UTC

**Papers shown:** 77 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video](https://arxiv.org/abs/2612.24835)

**Authors:** Pingxin Ku, Runze Lv, Siyuan Chen, Jiahong Zhang, Irvine Lu et al. (6 authors)

**Published:** 2026-12-15 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.24835) | [PDF](https://arxiv.org/pdf/2612.24835) | [Project Page](https://anneal.dex-gem.com)

<details>
<summary>Abstract</summary>

Scaling dexterous robot manipulation from human egocentric video requires converting raw RGB recordings into frame-aligned supervision: metric 3D poses for both hands and the head camera, paired with per-hand action language on the same timeline. Existing multi-model pipelines chain independent detectors, SLAM, depth estimators, and VLMs that compound occlusion dropouts, scale drift, and cross-modal desynchronization. We present Anneal, a unified egocentric video annotator built by parameter-efficient adaptation of a single frozen Cosmos 3 Mixture-of-Transformers (MoT) world model to predict a...

</details>

<details>
<summary>Share</summary>

```
Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video

Scaling dexterous robot manipulation from human egocentric video requires converting raw RGB recordings into frame-aligned supervision: metric 3D poses for both hands and the head camera, paired with per-hand action l...

arXiv: https://arxiv.org/abs/2612.24835
Project page: https://anneal.dex-gem.com

#worldmodels #robotics
```

</details>

---

### [Planning from Imitation: Slow Features and On-Policy Data for JEPA World Models](https://arxiv.org/abs/2612.22322)

**Authors:** Zihao Ren, Shuyuan Zhu, Feiyu Chen, Yajun Qiu, Jinyu Qiu et al. (8 authors)

**Published:** 2026-12-14 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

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

### [Film World Model: Films as Observations of Executable Worlds](https://arxiv.org/abs/2612.24488)

**Authors:** Jialong Zuo, Haotong Zuo, Yongtai Deng, Akide Liu, Ziyun Dai et al. (16 authors)

**Published:** 2026-12-15 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.24488) | [PDF](https://arxiv.org/pdf/2612.24488) | [Project Page](https://filmworldmodel.github.io)

<details>
<summary>Abstract</summary>

Existing novel-to-film generation methods coordinate per-shot synthesis via descriptions and references. Lacking an explicit shared world, they reconstruct rather than inherit scene states across cuts. We instead reformulate this task as coupled world execution and observation, evolving a persistent story world and deriving every shot as a camera observation. To realize this paradigm, we propose Film World Model, which grounds film generation in explicit world simulation. From the input novel, our model constructs a dynamic world graph of evolving entity states and relations, and compiles it i...

</details>

<details>
<summary>Share</summary>

```
Film World Model: Films as Observations of Executable Worlds

Existing novel-to-film generation methods coordinate per-shot synthesis via descriptions and references.

arXiv: https://arxiv.org/abs/2612.24488
Project page: https://filmworldmodel.github.io

#worldmodels #robotics
```

</details>

---

### [CSVR: Code as a World Simulator, Video Models as Real-Time Renderers](https://arxiv.org/abs/2612.25010)

**Authors:** Junhao Chen, Saining Zhang, Weiqing Xiao, Mingjin Chen, Yuanbo Lyu et al. (16 authors)

**Published:** 2026-12-15 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world simulator" in title; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.25010) | [PDF](https://arxiv.org/pdf/2612.25010) | [Project Page](https://yisuanwang.github.io/CSVR)

<details>
<summary>Abstract</summary>

An action outside the camera view can determine what a player should do next. CSVR maintains a persistent 3D simulation and projects its state into shaded coarse RGB video for each camera. We train a causal LTX-2.5 renderer on paired engine videos, prioritize incoming guides early in denoising, and overlap generation with decoding. Across six worlds, motion endpoint error on sites where two simulator renders agree is 0.70 pixels with shaded RGB, 0.87 with white mesh and 1.03 with a structural proxy. On WorldDraft, the true timing ranks first among 15 alignments with a separate render in 40 of...

</details>

<details>
<summary>Share</summary>

```
CSVR: Code as a World Simulator, Video Models as Real-Time Renderers

An action outside the camera view can determine what a player should do next.

arXiv: https://arxiv.org/abs/2612.25010
Project page: https://yisuanwang.github.io/CSVR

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

### [LARO: Look-Ahead and Roll-Out with a Dual-Mode World-Action Model for Visual Navigation](https://arxiv.org/abs/2612.26008)

**Authors:** Zonghui Hua, Hao Su, Yuehao Huang, Jingke Wang, Xiaoman Wang et al. (7 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.26008) | [PDF](https://arxiv.org/pdf/2612.26008) | [Project Page](https://laronav.github.io/)

<details>
<summary>Abstract</summary>

Image-goal visual navigation requires balancing fast reactive control with forward planning: end-to-end policies lack action verification, whereas generative world models incur high diffusion latency. We propose LARO (Look-Ahead and Roll-Out), a dual-mode world-action model that uses one latent world model to guide trajectory generation and evaluate candidates in real time. Look-Ahead predicts goal-conditioned future states and decodes a draft via inverse dynamics to guide diffusion sampling and fusion. Roll-Out masks the goal to predict all candidates' visual outcomes in one pass, then ranks...

</details>

<details>
<summary>Share</summary>

```
LARO: Look-Ahead and Roll-Out with a Dual-Mode World-Action Model for Visual Navigation

Image-goal visual navigation requires balancing fast reactive control with forward planning: end-to-end policies lack action verification, whereas generative world models incur high diffusion latency.

arXiv: https://arxiv.org/abs/2612.26008
Project page: https://laronav.github.io/

#worldmodels #robotics
```

</details>

---

### [RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation](https://arxiv.org/abs/2612.23210)

**Authors:** Penglin Li, Weihang Li, Wanli Ma, Qizhen Ying, Yuan Feng et al. (8 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.23210) | [PDF](https://arxiv.org/pdf/2612.23210) | [Project Page](https://cnlintum.github.io/RoboWorld4D/)

<details>
<summary>Abstract</summary>

Predictive world models for robotic manipulation face a trade-off between computational cost and physical fidelity. While generative video and latent models require heavy computation and lack metric 3D precision, point-based approaches either compute dense flow across static backgrounds or track isolated query points without capturing the coherent motion of interacting scenes. We introduce RoboWorld4D, a 4D world model that predicts metric 3D scene motion at arbitrary query locations in a single feed-forward pass. By separating scene encoding from trajectory decoding, RoboWorld4D focuses compu...

</details>

<details>
<summary>Share</summary>

```
RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation

Predictive world models for robotic manipulation face a trade-off between computational cost and physical fidelity.

arXiv: https://arxiv.org/abs/2612.23210
Project page: https://cnlintum.github.io/RoboWorld4D/

#worldmodels #robotics
```

</details>

---

### [Don't Shoot from One End: A Preplay Planner for Frozen JEPA World Models](https://arxiv.org/abs/2612.21260)

**Authors:** Zihan Jin, Shawn Li, Yuehan Qin, Defu Cao, Yue Zhao

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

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

### [Context as Action: Composable Language Interventions for Time-Series World Models](https://arxiv.org/abs/2612.26681)

**Authors:** Gary Simethy, Daniel Ortiz-Arroyo, Petar Durdevic

**Published:** 2026-12-16 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.26681) | [PDF](https://arxiv.org/pdf/2612.26681) | [Code](https://github.com/AAU-Multimodal-Reasoning-Research-Group/context-as-action)

<details>
<summary>Abstract</summary>

Multimodal time-series forecasters typically fuse text context into a series representation as an input feature. When text describes an intervention (such as a scheduled outage, price cap, or policy shock), we argue it should instead act on a latent world model, just as actions do in model-based control. We build a two-stage JEPA world model whose predictor receives text events with externally provided onset timestamps on a causal timeline, affecting predictions only from each event's onset onward. At matched parameters, data, and training budget, we compare this actuation interface against on...

</details>

<details>
<summary>Share</summary>

```
Context as Action: Composable Language Interventions for Time-Series World Models

Multimodal time-series forecasters typically fuse text context into a series representation as an input feature.

arXiv: https://arxiv.org/abs/2612.26681
Code: https://github.com/AAU-Multimodal-Reasoning-Research-Group/context-as-action

#worldmodels #robotics
```

</details>

---

### [World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation](https://arxiv.org/abs/2612.24587)

**Authors:** Xilai Li, Lei Zhu

**Published:** 2026-12-15 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.24587) | [PDF](https://arxiv.org/pdf/2612.24587) | [Project Page](https://ixilai.github.io/OmniSpec-World)

<details>
<summary>Abstract</summary>

Visual fusion seeks to recover a coherent physical scene from complementary sensors for dependable open-world perception. Existing methods fuse raw observations directly, causing dynamic degradations and multi-frame blackouts to entangle transient sensor faults with scene structure. Because physical scenes evolve under continuous causal dynamics while corruptions fluctuate locally, modeling the underlying world state offers a natural way to decouple reliability from scene representation. From this perspective, we present OmniSpec-World, a visual fusion world model that reframes registered imag...

</details>

<details>
<summary>Share</summary>

```
World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation

Visual fusion seeks to recover a coherent physical scene from complementary sensors for dependable open-world perception.

arXiv: https://arxiv.org/abs/2612.24587
Project page: https://ixilai.github.io/OmniSpec-World

#worldmodels #robotics
```

</details>

---

### [A trainable world-model environment platform for embodied animal simulation](https://arxiv.org/abs/2612.23869)

**Authors:** Chenxi He

**Published:** 2026-12-15 | **Categories:** cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.23869) | [PDF](https://arxiv.org/pdf/2612.23869)

<details>
<summary>Abstract</summary>

Current animal simulators lock environmental interactions and sensory physics inside simulator-specific, prewritten modules that do not scale with empirical data or transfer across simulators and physical media. Here we present a trainable world-model environment platform across six worm, fly and fish simulation systems with each simulator's neural circuits and motor controllers held fixed. The platform operates either as a live solver-stage feedback module coupled to a host body integrator or as a solver-free dynamics engine. Broader platform training coverage cuts 60-s held-out worm rollout...

</details>

<details>
<summary>Share</summary>

```
A trainable world-model environment platform for embodied animal simulation

Current animal simulators lock environmental interactions and sensory physics inside simulator-specific, prewritten modules that do not scale with empirical data or transfer across simulators and physical media.

arXiv: https://arxiv.org/abs/2612.23869

#worldmodels #robotics
```

</details>

---

### [Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators](https://arxiv.org/abs/2612.26425)

**Authors:** Qin Zhao, Haobo Li, Yanhong Zeng, Xinyang Wang, Zeyu Lou et al. (7 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Egocentric Data

**Links:** [arXiv](https://arxiv.org/abs/2612.26425) | [PDF](https://arxiv.org/pdf/2612.26425)

<details>
<summary>Abstract</summary>

Action-conditioned world models are increasingly used to evaluate robot policies without real rollouts, and recent systems report near-perfect correlation between imagined and real success rates. Yet prior work scores open-loop replay by video fidelity and closed-loop rollouts by aggregate correlation, leaving unclear whether individual verdicts agree with the real robot and which imagined rollouts can be trusted. We introduce TwinTrial, a paired protocol on a Franka DROID setup in which open-loop replay and closed-loop rollouts start from the initial frames of the same 419 real trials of thre...

</details>

<details>
<summary>Share</summary>

```
Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators

Action-conditioned world models are increasingly used to evaluate robot policies without real rollouts, and recent systems report near-perfect correlation between imagined and real success rates.

arXiv: https://arxiv.org/abs/2612.26425

#worldmodels #robotics
```

</details>

---

### [Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning](https://arxiv.org/abs/2612.26579)

**Authors:** Andrei-Carlo Papuc, Diego Martinez-Baselga, Javier Alonso-Mora

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.26579) | [PDF](https://arxiv.org/pdf/2612.26579)

<details>
<summary>Abstract</summary>

Robots operating in interactive environments must anticipate how their actions affect both their own state and the surrounding world. We address this challenge with a motion-planning framework that combines an offline-trained latent world model, which decouples learning interaction dynamics from specifying downstream tasks, with sampling-based model predictive control, also referred to as Model Predictive Path Integral Control (MPPI). A history- and action-conditioned predictor generates autoregressive rollouts in latent space, while a jointly trained decoder recovers the physical state variab...

</details>

<details>
<summary>Share</summary>

```
Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning

Robots operating in interactive environments must anticipate how their actions affect both their own state and the surrounding world.

arXiv: https://arxiv.org/abs/2612.26579

#worldmodels #robotics
```

</details>

---

### [Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space](https://arxiv.org/abs/2612.23913)

**Authors:** Ziyu Shan, Xiao Ma, Gaoyuan Wu, Dikai Liu, Yatian Pang et al. (11 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.23913) | [PDF](https://arxiv.org/pdf/2612.23913) | [Project Page](https://zyshan0929.github.io/Cosmos-Latent-Policy/)

<details>
<summary>Abstract</summary>

World-action models (WAMs) couple future forecasting with robotic control, but their reliance on large video generators makes training costly and slows inference with iterative future synthesis. Our key insight is that the latent states that condition the generator of a video world model carry the motion priors it needs from the prompt, so a policy can exploit these states without generating videos. We therefore present Cosmos-Latent-Policy, an efficient two-stage framework that trains a lightweight latent gateway through the generator of the world model and learns to act through it, saving tr...

</details>

<details>
<summary>Share</summary>

```
Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space

World-action models (WAMs) couple future forecasting with robotic control, but their reliance on large video generators makes training costly and slows inference with iterative future synthesis.

arXiv: https://arxiv.org/abs/2612.23913
Project page: https://zyshan0929.github.io/Cosmos-Latent-Policy/

#worldmodels #robotics
```

</details>

---

### [Worlds Teach, Actions Execute: Decoupled World-to-Action Distillation for Robot Manipulation](https://arxiv.org/abs/2612.23828)

**Authors:** Yajie Li, Bozhou Zhang, Chun Gu, Xiaofei Wei, Nan Song et al. (7 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.23828) | [PDF](https://arxiv.org/pdf/2612.23828)

<details>
<summary>Abstract</summary>

World action models improve robot control by learning to predict future scenes alongside robot actions. However, running a large video model during control is costly. Recent methods reduce or skip video generation, but still need to run the video backbone at deployment. We introduce DAWN (Decoupled Action from World kNowledge), which uses a world model only as a training-time teacher and deploys a standalone action model. However, the teacher's future-scene features encode both object and gripper motion and visual appearance, such as background textures. Direct feature matching can therefore d...

</details>

<details>
<summary>Share</summary>

```
Worlds Teach, Actions Execute: Decoupled World-to-Action Distillation for Robot Manipulation

World action models improve robot control by learning to predict future scenes alongside robot actions.

arXiv: https://arxiv.org/abs/2612.23828

#worldmodels #robotics
```

</details>

---

### [Super Visual Mimic: Learning Perceptive Humanoid Control in Hours](https://arxiv.org/abs/2612.23596)

**Authors:** Yilang Liu, Haoxiang You, Xihang Yu, Eric Yang Yu, Yandong Ji et al. (8 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.23596) | [PDF](https://arxiv.org/pdf/2612.23596) | [Project Page](https://supervisualmimic.github.io/)

<details>
<summary>Abstract</summary>

While recent model-based methods have made learning humanoid whole-body control highly efficient, learning generalist \textit{perceptive} controllers remains computationally expensive and typically relies on multi-stage training pipelines. We introduce Super Visual Mimic, an efficient model-based learning framework that trains image-conditioned humanoid controllers over challenging terrains in a single stage. Our approach learns a terrain-aware differentiable world model and jointly optimizes a privileged motion tracker and a visual policy with a shared motor decoder. On challenging parkour ta...

</details>

<details>
<summary>Share</summary>

```
Super Visual Mimic: Learning Perceptive Humanoid Control in Hours

While recent model-based methods have made learning humanoid whole-body control highly efficient, learning generalist \textit{perceptive} controllers remains computationally expensive and typically relies on multi-sta...

arXiv: https://arxiv.org/abs/2612.23596
Project page: https://supervisualmimic.github.io/

#worldmodels #robotics
```

</details>

---

### [Drift-JEPA: Drift-Aware Joint-Embedding Predictive World Models for Long-Horizon Visual Planning](https://arxiv.org/abs/2612.22331)

**Authors:** Menghao Yin, Jiaju Yin, Ke Zhang, Kangye Ji, Zhenhui Zhang et al. (8 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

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

### [Deletion Tuning for JEPA World Models: Subtractive Adaptation for Robot Control](https://arxiv.org/abs/2612.20225)

**Authors:** Jonathan Gallagher

**Published:** 2026-12-12 (updated 2026-12-15) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.20225) | [PDF](https://arxiv.org/pdf/2612.20225)

<details>
<summary>Abstract</summary>

Generalist pretrained robot world models may fail zero-shot when deployed under new camera viewpoints, lighting conditions, or visual settings. Existing remedies are largely additive, with Full Fine-Tuning (FFT) and Low-Rank Adaptation (LoRA) leveraging direct perturbations to model weights, sometimes inadvertently corrupting physical priors valuable to source-domain task performance. We ask whether large world models truly lack the representations necessary to accomplish downstream tasks, or whether potentially reusable dynamics are merely obfuscated by interfering circuits. We apply Deletion...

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

### [HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction](https://arxiv.org/abs/2612.27022)

**Authors:** Junzhou Chen, Yuchen Wang, Huajie Shao, Gang Zhou, Jindong Wang et al. (7 authors)

**Published:** 2026-12-16 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.27022) | [PDF](https://arxiv.org/pdf/2612.27022)

<details>
<summary>Abstract</summary>

Reconstructing 3D hand motion from RGB videos is fundamental to turning human demonstrations into data for robot learning. While recent methods recover plausible hand shapes, they lack knowledge of how hands move, and thus misplace the hand under occlusion and depth ambiguity. Existing motion priors only restore poses after visual estimation; they neither revisit the image nor predict future motion. To address these limitations, we propose HandLoop, a framework that places vision in the loop of a hand trajectory world model. Specifically, we first develop an effective Trajectory World Model (T...

</details>

<details>
<summary>Share</summary>

```
HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction

Reconstructing 3D hand motion from RGB videos is fundamental to turning human demonstrations into data for robot learning.

arXiv: https://arxiv.org/abs/2612.27022

#worldmodels #robotics
```

</details>

---

### [Characterizing Responsiveness in Interactive World Model Serving](https://arxiv.org/abs/2612.25931)

**Authors:** Jimin Lee, Sanghyeon Lee, Hongbeen Kim, Jaehyuk Huh

**Published:** 2026-12-16 | **Categories:** cs.AR, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.25931) | [PDF](https://arxiv.org/pdf/2612.25931)

<details>
<summary>Abstract</summary>

Interactive world models, which generate a world as video while a player or an agent acts in it, are moving into games, agent training, and robotics. Their serving is judged by throughput, which developers raise by adding GPUs per session. A session at the native frame rate of its video can still respond slowly, however, because the model applies a new action only at the boundary between the chunks that it generates. This paper characterizes the action-to-frame latency and throughput of four open models on NVIDIA H100 GPUs, from the kernels of one chunk to sessions driven by recorded user inpu...

</details>

<details>
<summary>Share</summary>

```
Characterizing Responsiveness in Interactive World Model Serving

Interactive world models, which generate a world as video while a player or an agent acts in it, are moving into games, agent training, and robotics.

arXiv: https://arxiv.org/abs/2612.25931

#worldmodels #robotics
```

</details>

---

### [Orderbench: A Unified Benchmark for Temporal and Causal Reasoning Across Multimodal, World-Model, and Embodied AI Systems](https://arxiv.org/abs/2612.24283)

**Authors:** Wanfang Yang, Zechen Bai, Weiming Han, Zijian Zhang, Rui Yan et al. (8 authors)

**Published:** 2026-12-15 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.24283) | [PDF](https://arxiv.org/pdf/2612.24283)

<details>
<summary>Abstract</summary>

Intelligent systems that operate in the real world, whether generating future predictions, executing embodied instructions, or interpreting complex visual scenes, share a common prerequisite: the ability to reason about when and why events occur. Despite this shared dependency, multimodal large language models (MLLMs), world models, and vision-language-action systems (VLAs) have historically been evaluated in isolation, with no unified framework for exposing their common limitations in temporal reasoning and event progression understanding. We introduce Orderbench, which identifies temporal or...

</details>

<details>
<summary>Share</summary>

```
Orderbench: A Unified Benchmark for Temporal and Causal Reasoning Across Multimodal, World-Model, and Embodied AI Systems

Intelligent systems that operate in the real world, whether generating future predictions, executing embodied instructions, or interpreting complex visual scenes, share a common prerequisite: the ability to reason abo...

arXiv: https://arxiv.org/abs/2612.24283

#worldmodels #robotics
```

</details>

---

### [Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors](https://arxiv.org/abs/2612.24874)

**Authors:** Carmen Wang, Xin Gao

**Published:** 2026-12-15 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.24874) | [PDF](https://arxiv.org/pdf/2612.24874)

<details>
<summary>Abstract</summary>

Joint-Embedding Predictive Architectures (JEPAs) learn latent world models, yet dense predictors and isotropic regularizers absorb arbitrary rotations, leaving physical factors entangled. Recovering one factor per coordinate therefore requires both the right subspace and basis. To fix the basis without adding parameters or raising linear predictive risk, we introduce a closed-form anisotropic predictor (AP-JEPA). Its loss provably splits into a rotation-invariant dense-predictor term that selects the subspace and a cross-talk term that aligns coordinates with factors of distinct timescales. Ho...

</details>

<details>
<summary>Share</summary>

```
Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors

Joint-Embedding Predictive Architectures (JEPAs) learn latent world models, yet dense predictors and isotropic regularizers absorb arbitrary rotations, leaving physical factors entangled.

arXiv: https://arxiv.org/abs/2612.24874

#worldmodels #robotics
```

</details>

---

### [CoFa-Plan: Compact Factorized World Models for Generative Visual Planning](https://arxiv.org/abs/2612.24422)

**Authors:** Yilun Wu, Yunjian Zhang, Aobo Li, Mu-Jiang-Shan Wang, Mikael Gidlund et al. (6 authors)

**Published:** 2026-12-15 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.24422) | [PDF](https://arxiv.org/pdf/2612.24422)

<details>
<summary>Abstract</summary>

Visual goal-conditioned planning depends on the state used for subsequent prediction and action construction. We present CoFa-Plan, a factorized world model and generative planner that carries physical corrections and predicted action consequences into subsequent computation. Training uses physical labels for configuration, dynamics, and relations. At deployment,the planner uses RGB observations, a goal image, and executed actions. Correction writeback retains jointly adjusted configuration, relations, and dynamics offsets in the recurrent state. Predicted-state decoding constructs each action...

</details>

<details>
<summary>Share</summary>

```
CoFa-Plan: Compact Factorized World Models for Generative Visual Planning

Visual goal-conditioned planning depends on the state used for subsequent prediction and action construction.

arXiv: https://arxiv.org/abs/2612.24422

#worldmodels #robotics
```

</details>

---

### [I-HWM: Identifiable Phase Space for Hamiltonian World Models](https://arxiv.org/abs/2612.22529)

**Authors:** Boyao Yang, Jin Li, Sen Cui, Changshui Zhang

**Published:** 2026-12-14 (updated 2026-12-15) | **Categories:** cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; code repo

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

### [TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning](https://arxiv.org/abs/2612.26920)

**Authors:** Zeyi Liu, Kexian Li, Yicong Ye, Yudong Lin, Haoyuan Deng et al. (10 authors)

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.26920) | [PDF](https://arxiv.org/pdf/2612.26920)

<details>
<summary>Abstract</summary>

Human-in-the-Loop reinforcement learning (HIL-RL) enables robots to learn precise manipulation in the real world, but its training relies on extensive interventions from human supervisors. Recent work introduces intervention agents that automate these interventions by replaying demonstrations or learning from human recovery experience. However, existing agents intervene open-loop, without anticipating the consequences of their corrections. Unverified corrections waste costly robot interaction and contaminate the replay buffer, trading sample efficiency for reduced human effort. We propose Trus...

</details>

<details>
<summary>Share</summary>

```
TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning

Human-in-the-Loop reinforcement learning (HIL-RL) enables robots to learn precise manipulation in the real world, but its training relies on extensive interventions from human supervisors.

arXiv: https://arxiv.org/abs/2612.26920

#worldmodels #robotics
```

</details>

---

### [World-Model-Based System Identification and Adaptive Humanoid Control](https://arxiv.org/abs/2612.25700)

**Authors:** Wenxi Chen, Vittorio Pastore, Alessandro Roncone, Mac Schwager

**Published:** 2026-12-16 | **Categories:** cs.RO, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.25700) | [PDF](https://arxiv.org/pdf/2612.25700)

<details>
<summary>Abstract</summary>

Efficient and reliable system identification is essential for bridging the sim-to-real gap and adapting robot policies to changing physical conditions. We present WMsysID, which leverages differentiable world models for system identification in both model-based and model-free reinforcement learning. By optimizing dynamics parameter inputs to minimize multi-step prediction errors on hardware rollouts, WMsysID enables gradient-based identification without requiring simulator evaluations. WMsysID generalizes across diverse robot morphologies, including humanoids, quadrupeds, and robotic manipulat...

</details>

<details>
<summary>Share</summary>

```
World-Model-Based System Identification and Adaptive Humanoid Control

Efficient and reliable system identification is essential for bridging the sim-to-real gap and adapting robot policies to changing physical conditions.

arXiv: https://arxiv.org/abs/2612.25700

#worldmodels #robotics
```

</details>

---

### [HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling](https://arxiv.org/abs/2612.24933)

**Authors:** Xinjiang Wang, Xia Chen, Zhihao Sun, Taojun Ding, Wenhao Hu et al. (30 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.24933) | [PDF](https://arxiv.org/pdf/2612.24933)

<details>
<summary>Abstract</summary>

Building generalist robots requires learning from diverse world experience beyond robot demonstrations. We introduce HWM-0 (Horizon World Model), a unified world model that integrates embodied understanding, world prediction, and action prediction. By jointly modeling task semantics, visual dynamics, and shared task-space actions, HWM-0 learns from over 100,000 hours of human, robot, and simulated experience. A single checkpoint achieves competitive performance across five robot benchmarks without benchmark-specific post-training. Scaling egocentric experience improves action prediction and cl...

</details>

<details>
<summary>Share</summary>

```
HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling

Building generalist robots requires learning from diverse world experience beyond robot demonstrations.

arXiv: https://arxiv.org/abs/2612.24933

#worldmodels #robotics
```

</details>

---

### [Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos](https://arxiv.org/abs/2612.23185)

**Authors:** Weijie Shen, Yitian Liu, Zhixuan Liang, Yiming Meng, Yusen Qin et al. (11 authors)

**Published:** 2026-12-14 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.23185) | [PDF](https://arxiv.org/pdf/2612.23185) | [Project Page](https://swjthedad.github.io/hmh/)

<details>
<summary>Abstract</summary>

Everyday activities offer a rich source of whole-body manipulation demonstrations for humanoid robots. A single third-person camera can capture how people coordinate their hands, shift their weight, and navigate obstacles as they manipulate objects. What would it take to turn these everyday observations into physically executable humanoid demonstrations? We present Human, Meta-Human, Humanoid, a three-stage framework for monocular video. First, Agent-Guided 4D Reconstruction (A4R) fits human and object motion using contact intervals identified by multimodal agents. Within each stable hold, a s...

</details>

<details>
<summary>Share</summary>

```
Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos

Everyday activities offer a rich source of whole-body manipulation demonstrations for humanoid robots.

arXiv: https://arxiv.org/abs/2612.23185
Project page: https://swjthedad.github.io/hmh/

#worldmodels #robotics
```

</details>

---

### [SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning](https://arxiv.org/abs/2612.22962)

**Authors:** Sangli Teng, Huixuan Cheng, Andy Yat Ho Liu, Qiayuan Liao, Koushil Sreenath

**Published:** 2026-12-14 | **Categories:** cs.RO, cs.LG, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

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

**Published:** 2026-12-14 | **Categories:** cs.CV, cs.GR, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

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

### [PAWM+: A Policy-Agnostic Plug-in World Model for Generalist Production Scheduling via Latent Action Imagination](https://arxiv.org/abs/2612.26977)

**Authors:** Ziyi Lu, Rongkai Wang, Litao Zhang, Ruxiang Li, Taihang Dong et al. (8 authors)

**Published:** 2026-12-16 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.26977) | [PDF](https://arxiv.org/pdf/2612.26977)

<details>
<summary>Abstract</summary>

Neural approaches to shop scheduling, especially those handling multiple problem variants, are gaining increasing attention. However, existing methods are only general at the framework level: they still train a separate model for each problem type. To address this limitation, we propose PAWM+, a plug-and-play universal world model that solves a wide range of shop scheduling problems with a single set of trained weights. First, we build the first world model for shop scheduling: on top of an existing base policy, it imagines the consequences of candidate actions in a latent space and grounds th...

</details>

<details>
<summary>Share</summary>

```
PAWM+: A Policy-Agnostic Plug-in World Model for Generalist Production Scheduling via Latent Action Imagination

Neural approaches to shop scheduling, especially those handling multiple problem variants, are gaining increasing attention.

arXiv: https://arxiv.org/abs/2612.26977

#worldmodels #robotics
```

</details>

---

### [Inertial-JEPA: Efficient Object-Centric World Modeling Based on Inertial Residuals](https://arxiv.org/abs/2612.26477)

**Authors:** Tianchi Xu, Yuanxin Zhong, Wenbo Zhao, Zhecheng Wang

**Published:** 2026-12-16 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.26477) | [PDF](https://arxiv.org/pdf/2612.26477)

<details>
<summary>Abstract</summary>

Object-centric world models learn object-state transitions, but most do not explicitly model how interactions alter them. Routine motion dilutes rare interactions, making learning inefficient. To overcome these challenges, we introduce Inertial-JEPA (In-JEPA), a physics-informed, interaction-aware joint-embedding predictive architecture (JEPA) with an inertial prior and a single future-state objective. Inspired by Newton's law of inertia, In-JEPA linearly extrapolates each latest object representation from earlier history and calculates the deviation from this counterfactual continuation, deno...

</details>

<details>
<summary>Share</summary>

```
Inertial-JEPA: Efficient Object-Centric World Modeling Based on Inertial Residuals

Object-centric world models learn object-state transitions, but most do not explicitly model how interactions alter them.

arXiv: https://arxiv.org/abs/2612.26477

#worldmodels #robotics
```

</details>

---

### [Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure](https://arxiv.org/abs/2612.26213)

**Authors:** Annah Augier, Arthur Chevalier, Benjamin Rey, Tony Tung

**Published:** 2026-12-16 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.26213) | [PDF](https://arxiv.org/pdf/2612.26213)

<details>
<summary>Abstract</summary>

We introduce Digital World Models (DWMs), a family of novel world models that learn the physics of clouds. Cloud infrastructure downtime already costs hundreds of billions of dollars a year, while AI agents are increasing system failures and security breaches at machine speed, making maintenance challenging. Existing solutions rely on observability and are reactive. They detect incidents only after they happen. World models let physical AI predict consequences of actions, in the real world (e.g., robotics and self-driving cars). In the cloud, we model system load, API calls and telemetry as a...

</details>

<details>
<summary>Share</summary>

```
Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure

We introduce Digital World Models (DWMs), a family of novel world models that learn the physics of clouds.

arXiv: https://arxiv.org/abs/2612.26213

#worldmodels #robotics
```

</details>

---

### [Emergent Effective Physics Inside Frozen Neural World Models](https://arxiv.org/abs/2612.25794)

**Authors:** Teng Cao, Yu Deng, Kristian Kersting

**Published:** 2026-12-16 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.25794) | [PDF](https://arxiv.org/pdf/2612.25794)

<details>
<summary>Abstract</summary>

If an AI scientist lived inside a frozen world model, what physics would it discover---and could it tell when the simulator was lying? Across five recurrent, Transformer, and diffusion paradigms, we pair an exact Bayesian laboratory with blind scientists. We show that a world model's engineering choices silently become the laws of physics inside its simulated universe. First, finite memory sets a sharp precision floor, while stateless sliding windows carry evicted history through generated pixels---decoupling what is retained from what is usefully forecast. More subtly, imbalanced losses and u...

</details>

<details>
<summary>Share</summary>

```
Emergent Effective Physics Inside Frozen Neural World Models

If an AI scientist lived inside a frozen world model, what physics would it discover---and could it tell when the simulator was lying?

arXiv: https://arxiv.org/abs/2612.25794

#worldmodels #robotics
```

</details>

---

### [BADAS-3-Edge: A Driving World Model That Runs on the Dashcam](https://arxiv.org/abs/2612.25011)

**Authors:** Roni Goldshmidt, Yossi Kindi, Hamish Scott, Lorenzo Niccolini

**Published:** 2026-12-15 | **Categories:** cs.CV, cs.CL | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.25011) | [PDF](https://arxiv.org/pdf/2612.25011)

<details>
<summary>Abstract</summary>

Driving world models learn rich representations of how scenes evolve, and models built on them can anticipate collisions, predict future trajectories and estimate ego-motion from a single dashcam. Their size, input resolution and per-frame window recomputation, however, put them far beyond the inexpensive processors inside production dashcams. We present BADAS-3-Edge, a 29M-parameter causal video transformer that carries all four outputs of the 1.04B-parameter BADAS-3.0 model (collision risk, six candidate trajectories with a selector, ego pose and speed) onto a dashcam with a 1 GB NPU. The st...

</details>

<details>
<summary>Share</summary>

```
BADAS-3-Edge: A Driving World Model That Runs on the Dashcam

Driving world models learn rich representations of how scenes evolve, and models built on them can anticipate collisions, predict future trajectories and estimate ego-motion from a single dashcam.

arXiv: https://arxiv.org/abs/2612.25011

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

### [EventGate: Hand-Object Interaction-Weighted Event Gating for Proactive Robotic Assistance](https://arxiv.org/abs/2612.26362)

**Authors:** Lisheng Chen, Fengkai Liu, Liyun Zhang

**Published:** 2026-12-16 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.26362) | [PDF](https://arxiv.org/pdf/2612.26362)

<details>
<summary>Abstract</summary>

Conventional request-driven human-robot interaction (HRI) relies on user-issued requests to initiate robotic assistance. During collaborative manipulation, task-directed human behavior provides visual cues about unexpressed assistance needs. In dynamic workspaces, background motion can obscure task-state transitions, and continuous semantic reasoning incurs computation outside task-relevant event windows. We propose EventGate, a world model-based gating framework that selects event windows from observed human behavior for targeted assessment of assistance needs. The proposed InteractFormer com...

</details>

<details>
<summary>Share</summary>

```
EventGate: Hand-Object Interaction-Weighted Event Gating for Proactive Robotic Assistance

Conventional request-driven human-robot interaction (HRI) relies on user-issued requests to initiate robotic assistance.

arXiv: https://arxiv.org/abs/2612.26362

#worldmodels #robotics
```

</details>

---

### [Learning Motion Priors for Robust Human-Like Path-Conditioned Humanoid Whole-Body Control](https://arxiv.org/abs/2612.24638)

**Authors:** Hang Zhou, Zhenqi Wei, Peiwen Lin, Chuang Wang

**Published:** 2026-12-15 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.24638) | [PDF](https://arxiv.org/pdf/2612.24638)

<details>
<summary>Abstract</summary>

Human-like path-conditioned humanoid locomotion presents two challenges. Local path commands underspecify whole-body coordination, and closed-loop policy adaptation can degrade motion priors learned from human demonstrations. We propose a three-stage framework that transfers human locomotion priors to path-conditioned whole-body control. First, a state-conditioned motion encoder and an auxiliary reconstruction objective learn a control-oriented representation that retains whole-body motion information. Second, cross-condition latent distillation transfers this representation to a path encoder....

</details>

<details>
<summary>Share</summary>

```
Learning Motion Priors for Robust Human-Like Path-Conditioned Humanoid Whole-Body Control

Human-like path-conditioned humanoid locomotion presents two challenges.

arXiv: https://arxiv.org/abs/2612.24638

#worldmodels #robotics
```

</details>

---

### [Knowing How Far Is Not Knowing Which Way: Robotics Progress Ranking Model for Test-Time Steering](https://arxiv.org/abs/2612.23627)

**Authors:** Wenqi Wang, Runze Li, Sergio Arnaud, Yuwen Tan, Yunhan Zhao et al. (10 authors)

**Published:** 2026-12-15 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.23627) | [PDF](https://arxiv.org/pdf/2612.23627)

<details>
<summary>Abstract</summary>

Despite strong manipulation performance, generative robot policies remain vulnerable at test time to subtle sampling deviations that compound into task failure. Test-time steering mitigates these errors without retraining by rolling out candidate actions in a simulator or world model and scoring predicted futures with a progress model. However, we identify a fundamental granularity mismatch: most existing progress models estimate global trajectory advancement, yet struggle to discriminate among local candidate rollouts branching from a shared history. To bridge this gap, we introduce Robotics...

</details>

<details>
<summary>Share</summary>

```
Knowing How Far Is Not Knowing Which Way: Robotics Progress Ranking Model for Test-Time Steering

Despite strong manipulation performance, generative robot policies remain vulnerable at test time to subtle sampling deviations that compound into task failure.

arXiv: https://arxiv.org/abs/2612.23627

#worldmodels #robotics
```

</details>

---

### [Physics-Aware World Model and Grouped MPPI Control for Product Firing Quality in a Roller Kiln Physics Twin](https://arxiv.org/abs/2612.21472)

**Authors:** Zhiyi Cheng, Shun Cheng

**Published:** 2026-12-14 (updated 2026-12-15) | **Categories:** cs.RO, cs.LG, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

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

**Why surfaced:** "world model" in title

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

### [Rollout or Routine? A Frozen V-JEPA Predictor versus Workflow Priors for Surgical Step Anticipation](https://arxiv.org/abs/2612.23371)

**Authors:** Luis Gerardo Rodriguez Garcia, Sebastian Morelli Moreno, Marien Escobar Gomez, Justyna Krzywdziak, Anna-Mariia Vitkovska et al. (7 authors)

**Published:** 2026-12-14 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.23371) | [PDF](https://arxiv.org/pdf/2612.23371)

<details>
<summary>Abstract</summary>

Latent world models such as V-JEPA pair a video encoder with a predictor trained to fill in masked regions in representation space. We ask whether the frozen predictor of a general-purpose video model carries information about how a surgical procedure will unfold, beyond the encoder and beyond the procedure's own script. On GraSP (13 robot-assisted radical prostatectomies, 21 steps), we anticipate the step under way 30 s, 2, 5 and 10 min ahead. Attentive probes with one shared recipe read four frozen feature sets: V-JEPA 2.1 encoder tokens, encoder plus predicted future tokens, a token-matched...

</details>

<details>
<summary>Share</summary>

```
Rollout or Routine? A Frozen V-JEPA Predictor versus Workflow Priors for Surgical Step Anticipation

Latent world models such as V-JEPA pair a video encoder with a predictor trained to fill in masked regions in representation space.

arXiv: https://arxiv.org/abs/2612.23371

#worldmodels #robotics
```

</details>

---

### [Operator Language Model: a world model of PDEs with the precision of numerical solvers](https://arxiv.org/abs/2612.22806)

**Authors:** Juan Diego Toscano, Qile Jiang, George Em Karniadakis

**Published:** 2026-12-14 | **Categories:** cs.LG, cs.AI, math.NA | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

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

### [FleetAlign: Aligning Embodied Multi-Agent Systems against Compounding Gray Failure](https://arxiv.org/abs/2612.23083)

**Authors:** Wonyong Jeong, Sowon Kim, Gunhee Kim

**Published:** 2026-12-13 | **Categories:** cs.MA, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.23083) | [PDF](https://arxiv.org/pdf/2612.23083)

<details>
<summary>Abstract</summary>

Multi-Agent Systems (MAS), widely studied with language-model agents, are increasingly extending to embodied agents that collaborate toward a shared goal. In these systems, agents hand off physical work, and each agent builds on the state left by its predecessors. Small errors in the resulting physical states can persist across handovers and compound through subsequent work, jeopardizing the shared goal. We term this error propagation across successive handovers Compounding Gray Failure (CGF), as errors can remain undetected even when an agent considers its own work complete. Preventing CGF is...

</details>

<details>
<summary>Share</summary>

```
FleetAlign: Aligning Embodied Multi-Agent Systems against Compounding Gray Failure

Multi-Agent Systems (MAS), widely studied with language-model agents, are increasingly extending to embodied agents that collaborate toward a shared goal.

arXiv: https://arxiv.org/abs/2612.23083

#worldmodels #robotics
```

</details>

---

### [Fast World Models Without Losing Sight of Objects](https://arxiv.org/abs/2612.20875)

**Authors:** Xingdong Li, Junyu Chen, Jiaxiang Zhou, Fangming Zhao, Xiaofei Yue et al. (6 authors)

**Published:** 2026-12-13 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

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

### [ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling](https://arxiv.org/abs/2612.22746)

**Authors:** Dongxu Wei, Minqing Huang, Tingguang Zhou, Hangning Zhou, Feiyang Tan et al. (7 authors)

**Published:** 2026-12-14 | **Categories:** cs.CV, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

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

**Published:** 2026-12-13 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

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
