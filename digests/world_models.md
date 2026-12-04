# World Models

Papers on world models for robotics, video prediction, interactive simulation, and planning.

**Last updated:** 2026-12-04 10:51 UTC

**Papers shown:** 131 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [WBench-Long: Benchmarking Interactive World Models from Minute to Hour](https://arxiv.org/abs/2612.05396)

**Authors:** Kaining Ying, Hengrui Hu, Siyu Ren, Fengjiao Chen, Xuezhi Cao et al. (6 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05396) | [PDF](https://arxiv.org/pdf/2612.05396) | [Project Page](https://meituan-longcat.github.io/WBench/long/) | [Code](https://github.com/meituan-longcat/WBench)

<details>
<summary>Abstract</summary>

Interactive world models must follow navigation commands and preserve spatial memory over long interactions. Existing benchmarks rarely evaluate interactions beyond several minutes. We introduce WBench-Long, a benchmark of 840 first-person navigation sessions across 120 environments, with durations from one minute to one hour. Our evaluation uses shared equal-duration inverse-action scripts, local motion estimation to limit accumulated pose estimation drift, and gated revisit verification to exclude stationary or collapsed rollouts. We validate the metrics through controlled failure tests and...

</details>

<details>
<summary>Share</summary>

```
WBench-Long: Benchmarking Interactive World Models from Minute to Hour

Interactive world models must follow navigation commands and preserve spatial memory over long interactions.

arXiv: https://arxiv.org/abs/2612.05396
Project page: https://meituan-longcat.github.io/WBench/long/
Code: https://github.com/meituan-longcat/WBench

#worldmodels #robotics
```

</details>

---

### [DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?](https://arxiv.org/abs/2612.04225)

**Authors:** Rohan Nagabhirava, Keerthana Chirumamilla, Changliu Liu

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04225) | [PDF](https://arxiv.org/pdf/2612.04225) | [Project Page](https://intelligent-control-lab.github.io/DoomShift/) | [Code](https://github.com/intelligent-control-lab/DoomShift)

<details>
<summary>Abstract</summary>

World models have become capable simulators, but they are evaluated almost exclusively on held-out rollouts from the domain they were trained on. A small domain shift, such as a new map of the same game, lighting, textures or enemies, can make their outputs drift even when the underlying physics and game engine are unchanged. With DoomShift, a controlled version of this shift in Doom, we measure what breaks and how much adaptation is needed to repair it. We train three diffusion backbones, initialized from pretrained diffusion image models, on four Doom maps and evaluate them on 13 unseen maps...

</details>

<details>
<summary>Share</summary>

```
DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?

World models have become capable simulators, but they are evaluated almost exclusively on held-out rollouts from the domain they were trained on.

arXiv: https://arxiv.org/abs/2612.04225
Project page: https://intelligent-control-lab.github.io/DoomShift/
Code: https://github.com/intelligent-control-lab/DoomShift

#worldmodels #robotics
```

</details>

---

### [WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation](https://arxiv.org/abs/2611.41757)

**Authors:** Chengzhi Wang, Yuke Zhao, Zanyang Huang, Zeyu Zhang, Shiyuan Zhang et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41757) | [PDF](https://arxiv.org/pdf/2611.41757) | [Project Page](https://alibaba-damo-academy.github.io/WorldOlympiad/#v2) | [Code](https://github.com/alibaba-damo-academy/WorldOlympiad)

<details>
<summary>Abstract</summary>

Evaluating embodied world models requires assessing physical plausibility, 3D geometry, and instruction-aligned behavior across diverse simulators, embodiments, and rollout modes. Existing benchmarks rely on fixed task sets or passive-video judges, which cannot generate new physics-verified tasks or reliably adapt them across incompatible model interfaces--where subtle setup or conversion errors can bias evaluation scores. Meanwhile, prior motion metrics discretize rollouts: action-chunk metrics require explicit action heads and matched control rates, whereas frame judges and 2D tracks cannot...

</details>

<details>
<summary>Share</summary>

```
WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation

Evaluating embodied world models requires assessing physical plausibility, 3D geometry, and instruction-aligned behavior across diverse simulators, embodiments, and rollout modes.

arXiv: https://arxiv.org/abs/2611.41757
Project page: https://alibaba-damo-academy.github.io/WorldOlympiad/#v2
Code: https://github.com/alibaba-damo-academy/WorldOlympiad

#worldmodels #robotics
```

</details>

---

### [SE-JEPA: Self-Evolving Latent World Models](https://arxiv.org/abs/2611.39434)

**Authors:** Chen Lin, Tu Yiyang, Jiacheng Zhou, Haotian Pu, Bin Li et al. (8 authors)

**Published:** 2026-11-29 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.39434) | [PDF](https://arxiv.org/pdf/2611.39434) | [Project Page](https://celveen.github.io/SE-JEPA-Page) | [Code](https://github.com/Celveen/SE-JEPA)

<details>
<summary>Abstract</summary>

We propose SE-JEPA, a framework that turns deployment experience into reusable predictive knowledge, enabling world models to learn continually under recurring environmental changes. The method decouples fast within-episode adaptation from cross-episode learning, building predictive capabilities by replaying observed interaction trajectories rather than directly inheriting episode-specific weight updates. SE-JEPA automatically groups predictively compatible trajectories into predictive domains and trains a separate slow predictor for each domain in a fixed representation space. Prediction erro...

</details>

<details>
<summary>Share</summary>

```
SE-JEPA: Self-Evolving Latent World Models

We propose SE-JEPA, a framework that turns deployment experience into reusable predictive knowledge, enabling world models to learn continually under recurring environmental changes.

arXiv: https://arxiv.org/abs/2611.39434
Project page: https://celveen.github.io/SE-JEPA-Page
Code: https://github.com/Celveen/SE-JEPA

#worldmodels #robotics
```

</details>

---

### [ABot-World-0.5: Reliable Physical Intelligence via Scaling](https://arxiv.org/abs/2612.05986)

**Authors:** Fan Jiang, Zhaoxu Sun, Mengchao Wang, Ziyu Zhu, Chiyu Wang et al. (31 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in abstract; 3 distinct keyword hits; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05986) | [PDF](https://arxiv.org/pdf/2612.05986) | [Project Page](https://amap-cvlab.github.io/ABot-World)

<details>
<summary>Abstract</summary>

The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene state and shapes what follows. We present ABot-World-0.5, pairing Iris-5B for action-conditioned video with Halo-30B for native audiovisual generation, to establish how physical intelligence scales with interaction data and model capacity. Scaling from 150K to 1.2M samples more than doubles physical reliability for both models, lifting previously near-failing dynamics such as gravity...

</details>

<details>
<summary>Share</summary>

```
ABot-World-0.5: Reliable Physical Intelligence via Scaling

The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene sta...

arXiv: https://arxiv.org/abs/2612.05986
Project page: https://amap-cvlab.github.io/ABot-World

#worldmodels #robotics
```

</details>

---

### [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086)

**Authors:** Geon Yeong Park, Gayoung Lee, Jungho Lee, Minhyeok Heo, Minkyung Kwon et al. (10 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05086) | [PDF](https://arxiv.org/pdf/2612.05086) | [Project Page](https://seoul-world-model-2.github.io/)

<details>
<summary>Abstract</summary>

Simulating a hypothetical scenario in a real city requires more than rendering it: one must determine what the scenario implies at that location, and where and from what height to observe it. A flood spreading across a district is best seen from above; a tree falling onto a street, from the ground. A recent real-city world model, Seoul World Model (SWM1), renders long-range videos across Seoul from retrieved street-view images, but it leaves these decisions to user-specified text prompts and camera paths, and it observes the city only from street level. To mitigate these limitations, we presen...

</details>

<details>
<summary>Share</summary>

```
Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky

Simulating a hypothetical scenario in a real city requires more than rendering it: one must determine what the scenario implies at that location, and where and from what height to observe it.

arXiv: https://arxiv.org/abs/2612.05086
Project page: https://seoul-world-model-2.github.io/

#worldmodels #robotics
```

</details>

---

### [Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models](https://arxiv.org/abs/2612.06153)

**Authors:** Bofang Jia, Xinyang Song, Runxu He, Wei Xiao, Fengyin Ke et al. (18 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in abstract; project page; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06153) | [PDF](https://arxiv.org/pdf/2612.06153) | [Project Page](https://bofangjia.github.io/SIP/) | [Code](https://github.com/BofangJia/SIP)

<details>
<summary>Abstract</summary>

World Action Models (WAMs) scale well because their world model learns future prediction from large video corpora and an inverse dynamics action expert turns the imagined future into actions. Every action is decoded from the imagined future, so the world model must imagine futures that the action expert can execute. We refer to this as aligning imagination to action. However, offline training and most existing post-training supervise the world model with recorded observations and thereby align imagination to observation. Such supervision makes the imagined future similar to the recorded observ...

</details>

<details>
<summary>Share</summary>

```
Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models

World Action Models (WAMs) scale well because their world model learns future prediction from large video corpora and an inverse dynamics action expert turns the imagined future into actions.

arXiv: https://arxiv.org/abs/2612.06153
Project page: https://bofangjia.github.io/SIP/
Code: https://github.com/BofangJia/SIP

#worldmodels #robotics
```

</details>

---

### [The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences](https://arxiv.org/abs/2612.05956)

**Authors:** Tuan Van Vo, Anamika J H, Ian Reid

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in abstract; 2 distinct keyword hits; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05956) | [PDF](https://arxiv.org/pdf/2612.05956) | [Project Page](https://vovantuan1999a.github.io/vicol-project/)

<details>
<summary>Abstract</summary>

Move the camera away from its training view, and a robot policy often fails, although the task has not changed. The move changes what the policy sees, not what its actions do to the scene. Existing methods treat this failure as a problem of perception. They imitate rendered views, re-render the test image, or align features and actions across views or with 3D geometry, but none judges whether the policy's own action is still correct under a novel view. Our key idea is to judge actions by the consequence of an action, i.e. what it does to the scene, which is the same from every view. Surprising...

</details>

<details>
<summary>Share</summary>

```
The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences

Move the camera away from its training view, and a robot policy often fails, although the task has not changed.

arXiv: https://arxiv.org/abs/2612.05956
Project page: https://vovantuan1999a.github.io/vicol-project/

#worldmodels #robotics
```

</details>

---

### [Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729)

**Authors:** Hongjin Chen, Liangwei Qin, Weicheng Feng, Shaojie Ren, Jingwen Sun et al. (11 authors)

**Published:** 2026-11-30 (updated 2026-12-03) | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41729) | [PDF](https://arxiv.org/pdf/2611.41729) | [Project Page](https://chenhongjin811.github.io/NavCWM/)

<details>
<summary>Abstract</summary>

Embodied navigation requires grounded spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning. Yet current video world models often couple spatial state with visual appearance in pixel or latent rollouts, where mode collapse and limited cross-domain generalization remain persistent challenges. We introduce Navigation Code World Model (NavCWM), a training-free framework that decouples semantic path planning from visual rendering through executable 3D scene code. Given causal egocentric observations and a language instruction, its front e...

</details>

<details>
<summary>Share</summary>

```
Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering

Embodied navigation requires grounded spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning.

arXiv: https://arxiv.org/abs/2611.41729
Project page: https://chenhongjin811.github.io/NavCWM/

#worldmodels #robotics
```

</details>

---

### [LeMémoire: Memory-Conditioned JEPA World Models for Planning in Changing Worlds](https://arxiv.org/abs/2611.38780)

**Authors:** Sadman Rakib Pinon, Adamo Orsini, Linlian Jiang, Zhixiang Chi, Jacob Kingi et al. (7 authors)

**Published:** 2026-11-28 | **Categories:** cs.LG, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.38780) | [PDF](https://arxiv.org/pdf/2611.38780) | [Project Page](https://sadmanpinon.github.io/lememoire/)

<details>
<summary>Abstract</summary>

JEPA world models plan by predicting the consequences of actions in a learned latent space. However, the dynamics of an environment often depend on factors the agent cannot observe, such as friction or the response of its actuators. Because these models predict from only a few recent frames, they cannot distinguish environments that differ only in these factors, and their plans degrade under dynamics shifts. We propose LeMémoire, a JEPA world model that plans by conditioning its predictor on a memory of every transition it has executed in its current world, kept across episodes. As the agent a...

</details>

<details>
<summary>Share</summary>

```
LeMémoire: Memory-Conditioned JEPA World Models for Planning in Changing Worlds

JEPA world models plan by predicting the consequences of actions in a learned latent space.

arXiv: https://arxiv.org/abs/2611.38780
Project page: https://sadmanpinon.github.io/lememoire/

#worldmodels #robotics
```

</details>

---

### [CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models](https://arxiv.org/abs/2612.03945)

**Authors:** Hengjie Xie, Qiang Chen, Hui Liu, Yi Xu, Hao Guo et al. (7 authors)

**Published:** 2026-12-02 | **Categories:** cs.AI, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03945) | [PDF](https://arxiv.org/pdf/2612.03945) | [Code](https://github.com/Nihe404/CALICO)

<details>
<summary>Abstract</summary>

The real world involves many mechanisms that are difficult for a single world model to capture comprehensively. Consequently, planning agents increasingly compose separately trained heterogeneous world models, each specialising in a different mechanism. However, composing these models through point predictions makes the planner overconfident. Point predictions ignore the residual errors that remain even between accurate models, so search selects exactly the plans whose failure risk is most underestimated. We propose pairwise-calibrated distributional composition (CALICO), which composes error...

</details>

<details>
<summary>Share</summary>

```
CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models

The real world involves many mechanisms that are difficult for a single world model to capture comprehensively.

arXiv: https://arxiv.org/abs/2612.03945
Code: https://github.com/Nihe404/CALICO

#worldmodels #robotics
```

</details>

---

### [CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation](https://arxiv.org/abs/2612.03051)

**Authors:** Haoyu He, Fengqing Jiang, Radha Poovendran, Zhen Xiang

**Published:** 2026-12-02 | **Categories:** cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03051) | [PDF](https://arxiv.org/pdf/2612.03051) | [Code](https://github.com/Jacobhhy/conman)

<details>
<summary>Abstract</summary>

Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action selection. However, this emerging paradigm introduces a new attack surface when WM training is outsourced to potentially adversarial third parties due to limited computational resources or domain expertise. In this paper, we investigate whether an attacker can poison a WM so that a downstream agent is more likely to select an attacker-specified target action at a prescribed trigger stat...

</details>

<details>
<summary>Share</summary>

```
CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation

Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action select...

arXiv: https://arxiv.org/abs/2612.03051
Code: https://github.com/Jacobhhy/conman

#worldmodels #robotics
```

</details>

---

### [Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models](https://arxiv.org/abs/2611.40749)

**Authors:** Jingyu Hu, Haoxuan Cao, Zeyu Zhang, Mingju Gao, Hao Tang

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40749) | [PDF](https://arxiv.org/pdf/2611.40749) | [Project Page](https://aigeeksgroup.github.io/Code2RSI) | [Code](https://github.com/AIGeeksGroup/Code2RSI)

<details>
<summary>Abstract</summary>

Generative models have shown promise in constructing interactive world. However, these worlds can appear visually plausible and exhibit desired outcomes without faithfully modeling the underlying physical interactions that produce them. This gap between visual plausibility and satisfaction of task requirements remains a challenge for reliable Real-to-Sim. We present Code2RSI, an agentic framework that structures world construction around task-specific agent harnesses, each connecting world programs with domain-specific tools, observations and feedback. Code2RSI enables recursive self-improveme...

</details>

<details>
<summary>Share</summary>

```
Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models

Generative models have shown promise in constructing interactive world.

arXiv: https://arxiv.org/abs/2611.40749
Project page: https://aigeeksgroup.github.io/Code2RSI
Code: https://github.com/AIGeeksGroup/Code2RSI

#worldmodels #robotics
```

</details>

---

### [RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model](https://arxiv.org/abs/2612.06159)

**Authors:** Chenhui Dong, Zhipeng Wang, Haozhe Xu, Wenhao Feng, Yifei Zhao et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06159) | [PDF](https://arxiv.org/pdf/2612.06159) | [Project Page](https://Robo-Mo.github.io)

<details>
<summary>Abstract</summary>

Humanoid robots have made significant progress in motion control and whole-body motion tracking. However, existing systems predominantly rely on preplanned trajectories or teleoperation. Enabling autonomous and stable whole-body motion control from high-level task instructions remains a key challenge. This paper presents RoboMo, a condition-driven framework for whole-body motion generation and control. RoboMo employs modality-specific representations to extract semantic information from text and hierarchical temporal features from music. These representations guide a latent-space conditional d...

</details>

<details>
<summary>Share</summary>

```
RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model

Humanoid robots have made significant progress in motion control and whole-body motion tracking.

arXiv: https://arxiv.org/abs/2612.06159
Project page: https://Robo-Mo.github.io

#worldmodels #robotics
```

</details>

---

### [Cosmos as a Few-Shot Robot Learner](https://arxiv.org/abs/2612.05803)

**Authors:** Zhuoyang Chen, Jiahang Cao, Hanzhong Guo, Qihao Zheng, Chunfeng Song et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; code repo; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05803) | [PDF](https://arxiv.org/pdf/2612.05803) | [Code](https://github.com/janChen0310/cosmos_few_shot)

<details>
<summary>Abstract</summary>

Pretrained world models offer a potential foundation for data-efficient robot learning, yet the best way to extract useful representations for control is unclear. We investigate Cosmos3-Nano-16B as a few-shot robot learner, freezing its weights and training only a lightweight behavior-cloning head. We evaluate ten tasks across MetaWorld, Franka Kitchen, and Adroit with 5, 10, or 25 demonstrations per task. Control performance depends strongly on readout location, denoising stage, and robot-state conditioning. Understanding features from middle layers outperform final-layer features on MetaWorl...

</details>

<details>
<summary>Share</summary>

```
Cosmos as a Few-Shot Robot Learner

Pretrained world models offer a potential foundation for data-efficient robot learning, yet the best way to extract useful representations for control is unclear.

arXiv: https://arxiv.org/abs/2612.05803
Code: https://github.com/janChen0310/cosmos_few_shot

#worldmodels #robotics
```

</details>

---

### [Reading Uncertainty from Frozen World Models for Visual Planning](https://arxiv.org/abs/2611.41027)

**Authors:** Shicheng Yin, Hao Li, Kaixuan Yin, Yang Liu

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41027) | [PDF](https://arxiv.org/pdf/2611.41027) | [Code](https://github.com/HCPLab-SYSU/RU-WM)

<details>
<summary>Abstract</summary>

A frozen visual world model makes one deterministic prediction for each candidate action, and this prediction is imperfect. Two candidates can therefore look equally successful in the prediction, but one may fail. A cost that scores only the predicted outcome cannot tell them apart. For example, a coordinate keypoint cost can rank a grasp that leaves a block on the table above one that lifts it. We train a readout network on rollouts of the frozen model. Given a prediction, it outputs a heatmap of where each query point will actually be. We rank candidates by the overlap between predicted and...

</details>

<details>
<summary>Share</summary>

```
Reading Uncertainty from Frozen World Models for Visual Planning

A frozen visual world model makes one deterministic prediction for each candidate action, and this prediction is imperfect.

arXiv: https://arxiv.org/abs/2611.41027
Code: https://github.com/HCPLab-SYSU/RU-WM

#worldmodels #robotics
```

</details>

---

### [Closed-form Action Projection for Constrained World Model Planning in Robotics](https://arxiv.org/abs/2611.38921)

**Authors:** Hasan Taha Bagci, Jieyi Bi, Fatma Elif Yalcindag, Xiang Zhou, Emre Koyuncu et al. (6 authors)

**Published:** 2026-11-28 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.38921) | [PDF](https://arxiv.org/pdf/2611.38921) | [Project Page](https://cap-wm.github.io/)

<details>
<summary>Abstract</summary>

Physical control systems face hard constraints at every manipulation step, such as strict bounds on contact force and velocity. However, existing reward-driven reinforcement learning struggles to enforce these limits. This challenge is compounded in practice because constraint satisfaction depends not only on the high-level predicted action, but also on the low-level controller's live state during execution. To bridge this gap, we introduce CAP (Closed-form Action Projection), a modular layer that imposes hard, state-dependent action constraints on learned policies and world-model planners. At...

</details>

<details>
<summary>Share</summary>

```
Closed-form Action Projection for Constrained World Model Planning in Robotics

Physical control systems face hard constraints at every manipulation step, such as strict bounds on contact force and velocity.

arXiv: https://arxiv.org/abs/2611.38921
Project page: https://cap-wm.github.io/

#worldmodels #robotics
```

</details>

---

### [PseudoWorld: 3D Pseudo-Supervision for Semantic Occupancy World Models](https://arxiv.org/abs/2611.37459)

**Authors:** Nicolas Schischka, Rohit Mohan, Abhinav Valada

**Published:** 2026-11-27 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37459) | [PDF](https://arxiv.org/pdf/2611.37459) | [Project Page](https://pseudoworld.cs.uni-freiburg.de)

<details>
<summary>Abstract</summary>

3D semantic occupancy world models provide rich semantic and spatial scene understanding of the environment evolution. However, their training typically requires expensive human-labeled 3D semantic annotations derived from LiDAR data. Existing approaches that avoid manual 3D annotations rely on 2D supervision, which provides only indirect constraints on 3D geometry and therefore underperforms. We propose PseudoWorld, a novel framework that leverages foundation models to generate 3D semantic pseudo-labels from posed multi-view images, enabling semantic occupancy world model training without hum...

</details>

<details>
<summary>Share</summary>

```
PseudoWorld: 3D Pseudo-Supervision for Semantic Occupancy World Models

3D semantic occupancy world models provide rich semantic and spatial scene understanding of the environment evolution.

arXiv: https://arxiv.org/abs/2611.37459
Project page: https://pseudoworld.cs.uni-freiburg.de

#worldmodels #robotics
```

</details>

---

### [AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524)

**Authors:** Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen et al. (18 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05524) | [PDF](https://arxiv.org/pdf/2612.05524) | [Project Page](https://nvlabs.github.io/AnyFlow/2.0)

<details>
<summary>Abstract</summary>

Joint trajectory and distribution distillation aims to preserve teacher dynamics and diversity while correcting distributional drift in few-step diffusion models. However, prior joint distillation methods such as AnyFlow still suffer from diversity loss. We attribute this to insufficient guidance within large transitions and the application of trajectory and distribution supervision to different states. To address these limitations, we introduce AnyFlow 2.0, a single-stage diffusion distillation framework trained with distributional trajectory regression (DTR). The key idea of DTR is that traj...

</details>

<details>
<summary>Share</summary>

```
AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression

Joint trajectory and distribution distillation aims to preserve teacher dynamics and diversity while correcting distributional drift in few-step diffusion models.

arXiv: https://arxiv.org/abs/2612.05524
Project page: https://nvlabs.github.io/AnyFlow/2.0

#worldmodels #robotics
```

</details>

---

### [Fast and Adaptive Visual Memory for Video and World Models](https://arxiv.org/abs/2612.04174)

**Authors:** Liyuan Zhu, Chao Liu, Julius Berner, Tao Sun, Ying Shen et al. (15 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04174) | [PDF](https://arxiv.org/pdf/2612.04174) | [Project Page](https://research.nvidia.com/labs/amri/projects/codecmem/)

<details>
<summary>Abstract</summary>

We present CodecMem, a fast (100+ fps) and adaptive codec for long-context video and world models. We introduce the first motion-compensated tubelet codec designed for generative video models: to encode an observation, it warps its own reconstruction of the previous frame with estimated flow and stores additional multi-scale tubelets only where this warping fails. We condition video models on this codec memory, which spans the whole history, in place of dense attention over every token of every past frame. On our benchmark that jointly tests retrieval, tracking, and spatial memory with up to 6...

</details>

<details>
<summary>Share</summary>

```
Fast and Adaptive Visual Memory for Video and World Models

We present CodecMem, a fast (100+ fps) and adaptive codec for long-context video and world models.

arXiv: https://arxiv.org/abs/2612.04174
Project page: https://research.nvidia.com/labs/amri/projects/codecmem/

#worldmodels #robotics
```

</details>

---

### [Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models](https://arxiv.org/abs/2612.04158)

**Authors:** Jinhao Li, Xinche Zhang, Shanghong Xie, Annan Wang, Zirong Ma et al. (11 authors)

**Published:** 2026-12-02 | **Categories:** cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04158) | [PDF](https://arxiv.org/pdf/2612.04158) | [Code](https://github.com/SWF-hao/LAPA)

<details>
<summary>Abstract</summary>

Hierarchical latent world models plan long-horizon behaviour by letting a high level propose subgoals that a low-level planner pursues. Because the high level is trained offline, it learns where the demonstrator goes, not where the agent's own low-level planner lands. We call this mismatch the competence gap, prove that offline data cannot identify it once the agent leaves the demonstrations' support, and find it in both HWM-style hierarchies and H-JEPA, where subgoals miss the agent's actual landing by 2-210x the high level's error on held-out demonstrations. We introduce Landing-Aware Planni...

</details>

<details>
<summary>Share</summary>

```
Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models

Hierarchical latent world models plan long-horizon behaviour by letting a high level propose subgoals that a low-level planner pursues.

arXiv: https://arxiv.org/abs/2612.04158
Code: https://github.com/SWF-hao/LAPA

#worldmodels #robotics
```

</details>

---

### [PILOT: Privileged-Information Learning Over Textual Simulation for Video Moment Retrieval](https://arxiv.org/abs/2612.03618)

**Authors:** Kun Wang, Yongkang Wong, Zongyao Li, Satoshi Yamazaki, Jianquan Liu et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03618) | [PDF](https://arxiv.org/pdf/2612.03618) | [Project Page](https://www.khylon.wang/paper/pilot)

<details>
<summary>Abstract</summary>

Video moment retrieval aims to localize the specific temporal segment in an untrimmed video described by a natural-language query. While recent multimodal large language models (MLLMs) generate intermediate reasoning steps prior to answering, their training objectives primarily reward the final predicted moment, leaving the reasoning indirectly supervised, hard to control, and weakly coupled to the prediction. To supervise it directly, we turn to learning using privileged information (LUPI), which suggests an ideal teacher: the world model behind the video, which knows why each answer is right...

</details>

<details>
<summary>Share</summary>

```
PILOT: Privileged-Information Learning Over Textual Simulation for Video Moment Retrieval

Video moment retrieval aims to localize the specific temporal segment in an untrimmed video described by a natural-language query.

arXiv: https://arxiv.org/abs/2612.03618
Project page: https://www.khylon.wang/paper/pilot

#worldmodels #robotics
```

</details>

---

### [World Models on Segmentation Features enable Mask-Guided Planning](https://arxiv.org/abs/2612.01651)

**Authors:** Lorenzo Bianchi, Luca Barsellotti, Fabrizio Falchi, Nicola Messina, Fabio Carrara

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01651) | [PDF](https://arxiv.org/pdf/2612.01651) | [Project Page](https://lorebianchi98.github.io/SAM-WM/)

<details>
<summary>Abstract</summary>

Latent world models typically rely on full RGB goal images to guide trajectory optimization, an assumption that is impractical in real-world scenarios and highly sensitive to task-irrelevant visual shifts. In this work, we show that mask-based visual planning offers a robust and practical alternative, provided the optimization landscape is guided by an informative geometric cost function. By employing distance-aware formulations like Generalized Intersection over Union (gIoU), the planner receives continuous, non-local optimization signals across the scene to drive effective trajectory search....

</details>

<details>
<summary>Share</summary>

```
World Models on Segmentation Features enable Mask-Guided Planning

Latent world models typically rely on full RGB goal images to guide trajectory optimization, an assumption that is impractical in real-world scenarios and highly sensitive to task-irrelevant visual shifts.

arXiv: https://arxiv.org/abs/2612.01651
Project page: https://lorebianchi98.github.io/SAM-WM/

#worldmodels #robotics
```

</details>

---

### [CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling](https://arxiv.org/abs/2612.01376)

**Authors:** Anirudhh Ramesh

**Published:** 2026-12-01 | **Categories:** cs.AI, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01376) | [PDF](https://arxiv.org/pdf/2612.01376) | [Project Page](https://anirudhhramesh.github.io/counterstrike/) | [Code](https://github.com/AnirudhhRamesh/CounterStrike-Dataset)

<details>
<summary>Abstract</summary>

Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete. Modeling these interactions requires synchronized observations: an action that changes the shared environment should be reflected consistently across viewpoints. Existing data collection approaches present challenges. Internet videos are difficult to synchronize, recording human participants is hard to scale, and scripted bots do not capture human behavior. We introduce CounterStrike-25K, a dataset of ~25,000 player-view hours of professional Counter-S...

</details>

<details>
<summary>Share</summary>

```
CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling

Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete.

arXiv: https://arxiv.org/abs/2612.01376
Project page: https://anirudhhramesh.github.io/counterstrike/
Code: https://github.com/AnirudhhRamesh/CounterStrike-Dataset

#worldmodels #robotics
```

</details>

---

### [Reciprocal World Models: Mutual Refinement of Planning and Imagination](https://arxiv.org/abs/2611.41827)

**Authors:** Yifei Dong, Fengyi Wu, Yetong Sha, Lingdong Kong, Wei Chow et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41827) | [PDF](https://arxiv.org/pdf/2611.41827) | [Code](https://github.com/F1y1113/RecWM)

<details>
<summary>Abstract</summary>

World models support decision-making by predicting the consequences of actions. In sequential action-then-observation generation, however, the action remains fixed as its imagined outcome unfolds, preventing emerging visual evidence from revising that decision. To address this, we introduce the Reciprocal World Model (RecWM), which enables planning and imagination to refine each other within a rollout step. RecWM jointly generates reasoning, actions, and observations through masked discrete diffusion. To support reciprocal refinement, two-stage training first develops action-conditioned observ...

</details>

<details>
<summary>Share</summary>

```
Reciprocal World Models: Mutual Refinement of Planning and Imagination

World models support decision-making by predicting the consequences of actions.

arXiv: https://arxiv.org/abs/2611.41827
Code: https://github.com/F1y1113/RecWM

#worldmodels #robotics
```

</details>

---

### [SupplyChain-JEPA: Pretraining a Predictive World Model for Supply Chain Operations](https://arxiv.org/abs/2611.40608)

**Authors:** Haoting Zhang, Yunduan Lin, Donglin Zhan, Tong Wang, Chung-Piaw Teo

**Published:** 2026-11-30 | **Categories:** cs.AI, cs.LG, math.OC | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40608) | [PDF](https://arxiv.org/pdf/2611.40608) | [Code](https://github.com/htizhang/SupplyChain-JEPA)

<details>
<summary>Abstract</summary>

Supply chain decisions depend on operating conditions that records show in part. Stockouts censor demand, tracking reports arrive late, and order logs record the plan that was executed. Within a specific application, recovering the missing information is costly, and logs do not contain the outcomes of actions that were not taken. Other processes and simulators often record what a specific application hides. Combining these sources calls for one model. We propose SupplyChain-JEPA, a predictive world model pretrained on operational datasets and simulators. A common record format, which uses conc...

</details>

<details>
<summary>Share</summary>

```
SupplyChain-JEPA: Pretraining a Predictive World Model for Supply Chain Operations

Supply chain decisions depend on operating conditions that records show in part.

arXiv: https://arxiv.org/abs/2611.40608
Code: https://github.com/htizhang/SupplyChain-JEPA

#worldmodels #robotics
```

</details>

---

### [LiND-JEPA: Structured Linear-Nonlinear Dynamics for Latent World Models](https://arxiv.org/abs/2611.40543)

**Authors:** Hongxu Shen, Xiaoyu Liu, Yuyang Jiang, Yongqi Zhang, Jian Sun et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40543) | [PDF](https://arxiv.org/pdf/2611.40543) | [Code](https://github.com/shenhongxu123/LiND-JEPA)

<details>
<summary>Abstract</summary>

Joint-embedding predictive architectures (JEPAs) provide a framework for learning world models and planning from visual observations in the learned latent space. A key design choice is how to structure latent representations and model their temporal evolution during predictive rollouts. In this work, we introduce LiND-JEPA, which partitions the latent space into two jointly learned subspaces with Linear and Nonlinear Dynamics. An action-conditioned linear map predicts the evolution of one subspace, while a causal Transformer models history-dependent dynamics in the other. The two branches are...

</details>

<details>
<summary>Share</summary>

```
LiND-JEPA: Structured Linear-Nonlinear Dynamics for Latent World Models

Joint-embedding predictive architectures (JEPAs) provide a framework for learning world models and planning from visual observations in the learned latent space.

arXiv: https://arxiv.org/abs/2611.40543
Code: https://github.com/shenhongxu123/LiND-JEPA

#worldmodels #robotics
```

</details>

---

### [Swerve, Don't Wait: In-Flight Action Response for Interactive World Models](https://arxiv.org/abs/2611.40351)

**Authors:** Moxu Duan, Mengfei Gu, Jingwen Fu, Yuwang Wang

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40351) | [PDF](https://arxiv.org/pdf/2611.40351) | [Project Page](https://paprikkam9.github.io/swerve-project/)

<details>
<summary>Abstract</summary>

Interactive video world models generate video chunk by chunk, causing a critical latency bottleneck: actions arriving mid-generation (in-flight actions) are delayed until the next chunk. Existing training-free updates fail to effectively alter the current chunk's trajectory, while trained correctors lack generalization across different backbones and novel actions. We uncover denoising inertia as the root cause of this failure: in few-step samplers, the first denoising step largely dictates the action trajectory (persistence), while later steps read little of the action (resistance) and mainly...

</details>

<details>
<summary>Share</summary>

```
Swerve, Don't Wait: In-Flight Action Response for Interactive World Models

Interactive video world models generate video chunk by chunk, causing a critical latency bottleneck: actions arriving mid-generation (in-flight actions) are delayed until the next chunk.

arXiv: https://arxiv.org/abs/2611.40351
Project page: https://paprikkam9.github.io/swerve-project/

#worldmodels #robotics
```

</details>

---

### [HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation](https://arxiv.org/abs/2612.05107)

**Authors:** Haoyuan Hu

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.05107) | [PDF](https://arxiv.org/pdf/2612.05107)

<details>
<summary>Abstract</summary>

When a robot agent reviews its execution history, it may find that its existing skills cannot meet a task requirement. It can import established skills from the web to fill the gap. As the library grows, however, several skills may serve the same purpose, leaving the agent to decide which one suits the scene. We introduce HandoffSelect to address this choice. An outer agent retrieves, adapts, and tests external skills when it identifies a capability gap. An inner agent reads descriptions of competing skills from memory and uses an action-conditioned world model to generate video previews of th...

</details>

<details>
<summary>Share</summary>

```
HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation

When a robot agent reviews its execution history, it may find that its existing skills cannot meet a task requirement.

arXiv: https://arxiv.org/abs/2612.05107

#worldmodels #robotics
```

</details>

---

### [Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759)

**Authors:** Guoxi Huang

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI, cs.GR | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04759) | [PDF](https://arxiv.org/pdf/2612.04759) | [Project Page](https://bincver.github.io/nostos)

<details>
<summary>Abstract</summary>

When a user explores an interactive video world and returns to an earlier viewpoint, the surrounding scene should still be there even as characters and vehicles move on. Current streaming world models lack this place permanence: even with a full lifelong key-value (KV) cache, past tokens remain in their original camera views, so the scene drifts upon return. We present Nostos, a view-aligned projective memory for streaming video diffusion transformers (DiTs) that adds only 0.115% trainable parameters without modifying the backbone or its KV cache. At each segment, Nostos retrieves recent and l...

</details>

<details>
<summary>Share</summary>

```
Nostos: Towards Place Permanence in Interactive World Generation

When a user explores an interactive video world and returns to an earlier viewpoint, the surrounding scene should still be there even as characters and vehicles move on.

arXiv: https://arxiv.org/abs/2612.04759
Project page: https://bincver.github.io/nostos

#worldmodels #robotics
```

</details>

---

### [DexIC: Dexterous Humanoid Agile Object Interaction Control and Skill Composition via World Models](https://arxiv.org/abs/2612.01123)

**Authors:** Dongting Li, Shilong Tao, Tianyi Zhang, Jie Hu, Zipeng Ye et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01123) | [PDF](https://arxiv.org/pdf/2612.01123) | [Project Page](https://ldt29.github.io/DexIC/)

<details>
<summary>Abstract</summary>

Humanoid object interaction demands tightly coupled control of whole-body balance, articulated fingers, and object dynamics alongside consistent inter-skill transitions. We present DexIC, a unified framework combining differentiable robot-finger-object world-model control with statically checked, LLM-authored skill composition. Our transition model jointly predicts coupled robot, finger, and object states, optimizing policies via shared forward kinematics and contact-aware proximity and thumb-finger opposition objectives. For reset-free long-horizon execution, we introduce a verified skill reg...

</details>

<details>
<summary>Share</summary>

```
DexIC: Dexterous Humanoid Agile Object Interaction Control and Skill Composition via World Models

Humanoid object interaction demands tightly coupled control of whole-body balance, articulated fingers, and object dynamics alongside consistent inter-skill transitions.

arXiv: https://arxiv.org/abs/2612.01123
Project page: https://ldt29.github.io/DexIC/

#worldmodels #robotics
```

</details>

---

### [Physical AI through Touch: From Embodied Perception and Learning to Foundation and World Models for Robotic Manipulation](https://arxiv.org/abs/2612.00636)

**Authors:** Mohsen Kaboli

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00636) | [PDF](https://arxiv.org/pdf/2612.00636)

<details>
<summary>Abstract</summary>

Robotic manipulation requires the acquisition and regulation of physical interactions under uncertainty. This review develops an interaction-centric perspective on Physical AI in which tactile observations are generated by embodied actions, rather than treated as independent measurements of object identity. We connect contact mechanics and heterogeneous sensing with physical observability, interactive and predictive perception, sensorimotor learning, grasping, dexterous manipulation, foundation models and world models. We distinguish transferable representations from transferable policies, sen...

</details>

<details>
<summary>Share</summary>

```
Physical AI through Touch: From Embodied Perception and Learning to Foundation and World Models for Robotic Manipulation

Robotic manipulation requires the acquisition and regulation of physical interactions under uncertainty.

arXiv: https://arxiv.org/abs/2612.00636

#worldmodels #robotics
```

</details>

---

### [Dexify: Dexterous Hand-Object Retargeting Made Easy with a Differentiable World Model](https://arxiv.org/abs/2611.41056)

**Authors:** Tenghui Wang, Kaiwen Song, Kerui Ren, Xijie Yang, Xinzhe Wang et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41056) | [PDF](https://arxiv.org/pdf/2611.41056) | [Project Page](https://sanbens.github.io/dexify/)

<details>
<summary>Abstract</summary>

Data for dexterous robot hands is scarce. Human hand-object interactions are a promising source: they are easy to collect at scale from egocentric video. But existing methods for converting them into robot data either ignore physics or are inefficient, requiring per-clip optimization or costly model-free reinforcement learning. We present Dexify, one policy that turns recorded human hand-object interactions into physically feasible robot-hand trajectories in simulation, making them a more practical source of dexterous-hand data. The policy is trained by backpropagating through a differentiable...

</details>

<details>
<summary>Share</summary>

```
Dexify: Dexterous Hand-Object Retargeting Made Easy with a Differentiable World Model

Data for dexterous robot hands is scarce.

arXiv: https://arxiv.org/abs/2611.41056
Project page: https://sanbens.github.io/dexify/

#worldmodels #robotics
```

</details>

---

### [WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception](https://arxiv.org/abs/2611.41697)

**Authors:** Yutian Zhang, Siyuan Ma, Runhan Huang, Hanyu Zhu, Yudong Gao et al. (12 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2611.41697) | [PDF](https://arxiv.org/pdf/2611.41697)

<details>
<summary>Abstract</summary>

Humanoid robots deployed for whole-body manipulation should improve from their own experience rather than wait for offline retraining. Achieving such recursive self-improvement (RSI) on humanoids requires accumulating and reusing verified experience across deployments, anticipating the physical consequences of whole-body actions before committing to them, and actively acquiring missing observations before contact. We present \textbf{WB-RSI}, an agentic self-evolving framework for humanoid loco-manipulation built around an evolving agentic harness that unifies experience memory, reusable skills...

</details>

<details>
<summary>Share</summary>

```
WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception

Humanoid robots deployed for whole-body manipulation should improve from their own experience rather than wait for offline retraining.

arXiv: https://arxiv.org/abs/2611.41697

#worldmodels #robotics
```

</details>

---

### [RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797)

**Authors:** Siyuan Hu, Haiwen Diao, Kairui Hu, Weichen Fan, Ziwei Liu

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41797) | [PDF](https://arxiv.org/pdf/2611.41797) | [Project Page](https://vlm-as-policy.github.io/RoMA)

<details>
<summary>Abstract</summary>

Everyday world knowledge, coding, 2D grounding, and mathematics already give vision-language models (VLMs) the capabilities to model 3D physical scenes in code and infer 3D geometry from RGB images. We introduce RoMA, showing that VLMs can turn these native capabilities into both an agentic world model and an end-to-end robot policy. (i) VLM as agentic world model: a VLM coding agent synthesizes 5,000 executable simulation environments, each with an automatically verified success check, enabling RoMA-27B to train with zero external robot data or human demonstrations. (ii) VLM as robot policy:...

</details>

<details>
<summary>Share</summary>

```
RoMA: VLM as Universal Robot Policy via Environment Scaling

Everyday world knowledge, coding, 2D grounding, and mathematics already give vision-language models (VLMs) the capabilities to model 3D physical scenes in code and infer 3D geometry from RGB images.

arXiv: https://arxiv.org/abs/2611.41797
Project page: https://vlm-as-policy.github.io/RoMA

#worldmodels #robotics
```

</details>

---

### [Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model](https://arxiv.org/abs/2611.41771)

**Authors:** Matthias Heyrman, Marco Hutter

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41771) | [PDF](https://arxiv.org/pdf/2611.41771) | [Code](https://github.com/leggedrobotics/terrain-grounded-imagination)

<details>
<summary>Abstract</summary>

Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to calculate state transitions at every time step. A world model is a learned, differentiable transition function that requires fewer simulator steps to learn, and model-based reinforcement learning uses it to reduce collection time. Typically, such a model would also have to predict the environment that the robot walks on and the resulting perceptive inputs for the policy. However, the terrain is generated before training and is therefore already known in simulation. We present ter...

</details>

<details>
<summary>Share</summary>

```
Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model

Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to calculate state transitions at every time step.

arXiv: https://arxiv.org/abs/2611.41771
Code: https://github.com/leggedrobotics/terrain-grounded-imagination

#worldmodels #robotics
```

</details>

---

### [Four Logged Interactions for Control of New Shapes: A Frozen Vision-Language Model Meets Latent World Models](https://arxiv.org/abs/2611.41017)

**Authors:** Shicheng Yin, Yueyang Ou, Chen Ming Chun, Kaixuan Yin, Yang Liu

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41017) | [PDF](https://arxiv.org/pdf/2611.41017) | [Code](https://github.com/HCPLab-SYSU/PREP)

<details>
<summary>Abstract</summary>

We study how a frozen vision-language model uses a small record of physical experience to control objects beyond those in the record. PREP turns four logged action sequences into forecasting exchanges with outcome feedback, freezes the transcript, and reuses it for direct goal-image control. On 350 PushObj episodes, adding this record to Claude Opus 5.5 raises success from 12.9% to 65.4%, with unchanged weights and control queries. On three shapes excluded from task-specific data, success reaches 62.7%, versus 14.7-28.7% for DINO-WM, LeWM, and JEPA-WM trained on 20,000 trajectories. The strong...

</details>

<details>
<summary>Share</summary>

```
Four Logged Interactions for Control of New Shapes: A Frozen Vision-Language Model Meets Latent World Models

We study how a frozen vision-language model uses a small record of physical experience to control objects beyond those in the record.

arXiv: https://arxiv.org/abs/2611.41017
Code: https://github.com/HCPLab-SYSU/PREP

#worldmodels #robotics
```

</details>

---

### [Measuring the Planner in Latent World Model Evaluation](https://arxiv.org/abs/2611.41001)

**Authors:** Kaixuan Yin, Yanshen Xie, Shicheng Yin, Peng Zou, Yang Liu

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41001) | [PDF](https://arxiv.org/pdf/2611.41001) | [Code](https://github.com/HCPLab-SYSU/RM-CEM)

<details>
<summary>Abstract</summary>

Latent world models such as DINO-WM, DDP-WM, and JEPA-WMs are ranked by how often planning with them succeeds on Push-T, Wall, and PointMaze, yet a failed episode may be the planner's rather than the model's. We bound the planner's share: a planner that uses only the model, its cost, and the evaluation budget can only avoid failures that the model does not force. Such a planner follows from how these models are trained. They read actions in blocks of five, and their training actions vary mostly from block to block, while the released cross-entropy method (CEM) samples every action independentl...

</details>

<details>
<summary>Share</summary>

```
Measuring the Planner in Latent World Model Evaluation

Latent world models such as DINO-WM, DDP-WM, and JEPA-WMs are ranked by how often planning with them succeeds on Push-T, Wall, and PointMaze, yet a failed episode may be the planner's rather than the model's.

arXiv: https://arxiv.org/abs/2611.41001
Code: https://github.com/HCPLab-SYSU/RM-CEM

#worldmodels #robotics
```

</details>

---

### [Coarse Intent, Fine Physics: Returning Latent Forecasts to a Planning Agent](https://arxiv.org/abs/2611.40988)

**Authors:** Kaixuan Yin, Shicheng Yin, Yueyang Ou, Hao Li, Weixing Chen et al. (7 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40988) | [PDF](https://arxiv.org/pdf/2611.40988) | [Code](https://github.com/HCPLab-SYSU/CIFP)

<details>
<summary>Abstract</summary>

A visual agent can decide which side of an object to push and which way it should turn, but it may misjudge where contact will actually carry the object. A learned world model predicts that motion, yet it is usually consulted only through an optimiser's cost, out of the agent's sight. We instead return the model's forecasts to the agent. A correspondence readout turns the frozen world model's predicted features into the motion of points the agent marks on the object, drawn over the current image with a cloud of nearby outcomes; the agent revises its actions and commits exactly the plan it prev...

</details>

<details>
<summary>Share</summary>

```
Coarse Intent, Fine Physics: Returning Latent Forecasts to a Planning Agent

A visual agent can decide which side of an object to push and which way it should turn, but it may misjudge where contact will actually carry the object.

arXiv: https://arxiv.org/abs/2611.40988
Code: https://github.com/HCPLab-SYSU/CIFP

#worldmodels #robotics
```

</details>

---

### [Slow-Feature Goal Scoring for Planning and Steering Manipulation Policies with World Models](https://arxiv.org/abs/2611.40497)

**Authors:** Linh-Co Bui, George Pippos, Feras Dayoub

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.40497) | [PDF](https://arxiv.org/pdf/2611.40497)

<details>
<summary>Abstract</summary>

End-to-end trained World models (WMs) with isotropic Gaussian regularisation yield latents effective for decoding scene-centric features but not for goal-planning, limiting the effectiveness of latent predictive control (MPC) for robotic manipulation. We show that latent distance is more useful for planning once projected into the slow latent space using a deterministic, label-free function. This post-training projection of latents improves MPC and allows test-time world model steering (WMS) of manipulation policies, which raises success by 7.2 percentage points across 15 policy-task pairs acr...

</details>

<details>
<summary>Share</summary>

```
Slow-Feature Goal Scoring for Planning and Steering Manipulation Policies with World Models

End-to-end trained World models (WMs) with isotropic Gaussian regularisation yield latents effective for decoding scene-centric features but not for goal-planning, limiting the effectiveness of latent predictive contr...

arXiv: https://arxiv.org/abs/2611.40497

#worldmodels #robotics
```

</details>

---

### [Myodyssey: A Muscle-Driven Motion Generalist Trained through a Differentiable Musculoskeletal World Model](https://arxiv.org/abs/2611.40448)

**Authors:** Yifei Yuan, Xianlian Zhou

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40448) | [PDF](https://arxiv.org/pdf/2611.40448) | [Project Page](https://fitz-yuan.github.io/Myodyssey/)

<details>
<summary>Abstract</summary>

Generalist motion-tracking policies trained on hundreds of hours of motion capture reproduce diverse human movements with humanoid robots and torque-driven characters. However, extending this capability to musculoskeletal models remains costly because of their more complex joint structures and muscle geometry, together with the need to control hundreds of redundant muscles. We present Myodyssey, a muscle-driven motion generalist for a 354-muscle full-body model, trained through a differentiable musculoskeletal world model. The world model computes muscle forces and joint torques analytically u...

</details>

<details>
<summary>Share</summary>

```
Myodyssey: A Muscle-Driven Motion Generalist Trained through a Differentiable Musculoskeletal World Model

Generalist motion-tracking policies trained on hundreds of hours of motion capture reproduce diverse human movements with humanoid robots and torque-driven characters.

arXiv: https://arxiv.org/abs/2611.40448
Project page: https://fitz-yuan.github.io/Myodyssey/

#worldmodels #robotics
```

</details>

---

### [BFA-WAM: Bridging Future Motion and Robot Action Generation](https://arxiv.org/abs/2611.38496)

**Authors:** Fengyuan Liu, Fu Rong, Shaoyu Chen, Hui Sun, Qian Zhang et al. (6 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.38496) | [PDF](https://arxiv.org/pdf/2611.38496) | [Project Page](https://bfa-wam.github.io/)

<details>
<summary>Abstract</summary>

World action models (WAMs) use predictive world representations to guide robotic action generation. However, appearance-oriented prediction supervises motion only indirectly, while token-wise attention does not explicitly turn world information into shared modulation of action-layer updates. We introduce BFA-WAM, a framework that combines explicit future-motion supervision with world-conditioned action refinement. RGB-flow fusion (RFF) allows action queries to attend jointly to current RGB features and flow-supervised future features, linking anticipated displacement to visible objects and the...

</details>

<details>
<summary>Share</summary>

```
BFA-WAM: Bridging Future Motion and Robot Action Generation

World action models (WAMs) use predictive world representations to guide robotic action generation.

arXiv: https://arxiv.org/abs/2611.38496
Project page: https://bfa-wam.github.io/

#worldmodels #robotics
```

</details>

---

### [Decodable, Not Transferable: Latent Actions Across Worlds](https://arxiv.org/abs/2612.06101)

**Authors:** Alessio Colombo, May Lee, Elyanne Oey, Isabelle A. Kampono, Stipe Frkovic et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06101) | [PDF](https://arxiv.org/pdf/2612.06101) | [Project Page](https://sland0r.github.io/decodable-not-transferable/)

<details>
<summary>Abstract</summary>

Latent action models aim to make unlabeled video useful for learning controllable world models by inferring latent actions from visual transitions. For these latents to serve as reusable action representations, however, their semantics must remain consistent across changes in visual context and environment. We ask what action-related structure can be identified in pretrained latent action model representations, and whether this structure can support action prediction in known and unknown environments. We answer it as three nested questions: (i) how is action information (controller labels) enc...

</details>

<details>
<summary>Share</summary>

```
Decodable, Not Transferable: Latent Actions Across Worlds

Latent action models aim to make unlabeled video useful for learning controllable world models by inferring latent actions from visual transitions.

arXiv: https://arxiv.org/abs/2612.06101
Project page: https://sland0r.github.io/decodable-not-transferable/

#worldmodels #robotics
```

</details>

---

### [From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making](https://arxiv.org/abs/2612.03548)

**Authors:** Peng-zhe Mao, Yu-Wei Zhan, Qihe Pan, Xiao-Qian Liu, Zhen-Duo Chen et al. (8 authors)

**Published:** 2026-12-02 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.03548) | [PDF](https://arxiv.org/pdf/2612.03548)

<details>
<summary>Abstract</summary>

Long-horizon embodied tasks require effective action selection and reliable task-completion assessment. Existing methods based on multimodal large language models (MLLMs) make decisions from instructions and interaction histories, but typically lack explicit modeling of task-progress dynamics, limiting reliable completion assessment and termination. Environment-centric world models predict environmental changes, yet environmental dynamics are not equivalent to task progress, and such predictions alone are insufficient to determine task completion. To this end, we propose World Dynamics to Task...

</details>

<details>
<summary>Share</summary>

```
From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making

Long-horizon embodied tasks require effective action selection and reliable task-completion assessment.

arXiv: https://arxiv.org/abs/2612.03548

#worldmodels #robotics
```

</details>

---

### [DexUnity: Towards Unified Cross-Embodiment World Models for Dexterous Manipulation](https://arxiv.org/abs/2612.01411)

**Authors:** Junbin Xie, Kaixi Zhou, Zhuo Li, Mingyue Zhou, Ruibing Hou et al. (7 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; robotics / embodied focus

**Also relevant to:** Egocentric Data

**Links:** [arXiv](https://arxiv.org/abs/2612.01411) | [PDF](https://arxiv.org/pdf/2612.01411)

<details>
<summary>Abstract</summary>

Action-conditioned video world models predict future visual observations given candidate actions, offering a promising paradigm for robotic planning and learning. In dexterous manipulation, accurate prediction requires capturing fine-grained finger coordination, since subtle changes in hand kinematics can alter hand-object contacts and subsequent object motion. Collecting diverse demonstrations with dexterous robotic hands at scale remains costly. Egocentric human videos offer abundant examples of finger coordination and hand-object interactions, while robot demonstrations ground predictions i...

</details>

<details>
<summary>Share</summary>

```
DexUnity: Towards Unified Cross-Embodiment World Models for Dexterous Manipulation

Action-conditioned video world models predict future visual observations given candidate actions, offering a promising paradigm for robotic planning and learning.

arXiv: https://arxiv.org/abs/2612.01411

#worldmodels #robotics
```

</details>

---

### [EvoGauss: A Multimodal Structured Gaussian Evolution World Model For Occupancy Forecasting and Planning](https://arxiv.org/abs/2612.00716)

**Authors:** Kanglin Ning, Xingtao Wang, Wenrui Li, Kaiyuan Dong, Yu Gong et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00716) | [PDF](https://arxiv.org/pdf/2612.00716)

<details>
<summary>Abstract</summary>

Occupancy-based world models connect three-dimensional scene understanding with future prediction and planning for autonomous driving. Current methods have two limitations: limited perception quality leaves scene initialization incomplete, while the lack of explicit local rigidity constraints permits structural drift during prediction. We propose EvoGauss a multimodal structured Gaussian evolution world model that addresses scene initialization and predictive consistency within a unified framework. EvoGauss reuses semantic Gaussians and encoder features from camera--LiDAR perception, then recu...

</details>

<details>
<summary>Share</summary>

```
EvoGauss: A Multimodal Structured Gaussian Evolution World Model For Occupancy Forecasting and Planning

Occupancy-based world models connect three-dimensional scene understanding with future prediction and planning for autonomous driving.

arXiv: https://arxiv.org/abs/2612.00716

#worldmodels #robotics
```

</details>

---

### [GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524)

**Authors:** Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu et al. (13 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41524) | [PDF](https://arxiv.org/pdf/2611.41524) | [Project Page](https://lty2226262.github.io/genone/)

<details>
<summary>Abstract</summary>

Multi-camera video generation is essential for driving world models. However, existing methods typically generate a separate video representation for each camera, repeatedly synthesizing overlapping scene content while requiring additional mechanisms to maintain cross-view consistency, which introduces substantial redundancy and computational overhead. We present GenOne, a \textit{generate once, render multiple views} framework that replaces separate camera-specific video representations with a compact, unified global scene-token representation. By representing shared scene content only once,...

</details>

<details>
<summary>Share</summary>

```
GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation

Multi-camera video generation is essential for driving world models.

arXiv: https://arxiv.org/abs/2611.41524
Project page: https://lty2226262.github.io/genone/

#worldmodels #robotics
```

</details>

---

### [ActListen: Acoustic World Models for 3D LiDAR Sound-Source Segmentation](https://arxiv.org/abs/2611.38645)

**Authors:** Haozhuang Chi, Soumyaratna Debnath, Haoyu Li, Taorui Wang, Chen Lv et al. (6 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV, cs.SD | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.38645) | [PDF](https://arxiv.org/pdf/2611.38645) | [Project Page](https://empactlab.github.io/ActListen/)

<details>
<summary>Abstract</summary>

Sound source grounding connects acoustic observations to the physical objects producing them. LiDAR provides precise 3D geometry, wide spatial coverage, and illumination-independent sensing, yet its potential for sound source grounding remains largely unexplored. To address this gap, we introduce AudLiSeg, the first benchmark for audio-prompted LiDAR segmentation, comprising 4,800 indoor observations across 52 HM3D scenes and 1,700 outdoor observations on KITTI/SemanticKITTI, with four-channel spatial audio, multi-pose sensing, and point-level active-source annotations. Consequently, we propos...

</details>

<details>
<summary>Share</summary>

```
ActListen: Acoustic World Models for 3D LiDAR Sound-Source Segmentation

Sound source grounding connects acoustic observations to the physical objects producing them.

arXiv: https://arxiv.org/abs/2611.38645
Project page: https://empactlab.github.io/ActListen/

#worldmodels #robotics
```

</details>

---

### [EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization](https://arxiv.org/abs/2611.37129)

**Authors:** Haiyan Qin, Rui Wan, Jinchen Han, Shulin Zeng, Guohao Dai et al. (7 authors)

**Published:** 2026-11-27 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; 2 distinct keyword hits; code repo

**Also relevant to:** Vision-Language-Action Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37129) | [PDF](https://arxiv.org/pdf/2611.37129) | [Code](https://github.com/qhy991/EngineTailor)

<details>
<summary>Abstract</summary>

Production inference frameworks such as vLLM and SGLang span models, devices, schedulers, and workloads. Their breadth creates a large, coupled optimization surface: retrieving editable fragments does not give a coding agent a coherent view of the complete execution path or a change's end-to-end effects. EngineTailor instead provides each model-device-workload target with a minimal but complete inference engine. It excludes unrelated serving functionality while retaining the target's complete execution and verification path. A Manager Agent turns measured bottlenecks into bounded tasks for fre...

</details>

<details>
<summary>Share</summary>

```
EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization

Production inference frameworks such as vLLM and SGLang span models, devices, schedulers, and workloads.

arXiv: https://arxiv.org/abs/2611.37129
Code: https://github.com/qhy991/EngineTailor

#worldmodels #robotics
```

</details>

---

### [Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932)

**Authors:** Yihang Luo, Zunnan Xu, Shangchen Zhou, Yushi Lan, Kang Liao et al. (15 authors)

**Published:** 2026-11-27 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37932) | [PDF](https://arxiv.org/pdf/2611.37932) | [Project Page](https://mundo-world-model.github.io/)

<details>
<summary>Abstract</summary>

World models simulate how environments evolve under actions and physical conditions. Existing video models capture rich appearance and motion priors, but implicit scene states limit direct control over the objects and physical properties that determine an interaction. We present Mundo, a customizable world model that represents objects and their physical properties in an editable, executable scene program. Given context views of a scene, a vision-language agent recovers the object layout and refines it through automatic visual verification and numerical fitting. The program separates spatial l...

</details>

<details>
<summary>Share</summary>

```
Mundo: Towards Customizable World Models

World models simulate how environments evolve under actions and physical conditions.

arXiv: https://arxiv.org/abs/2611.37932
Project page: https://mundo-world-model.github.io/

#worldmodels #robotics
```

</details>

---

### [Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients](https://arxiv.org/abs/2612.06199)

**Authors:** Tianhao Zang, Pengfei Zhou, Hanyu Zhou, Haidong Huang, Shixuan Chen et al. (6 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.06199) | [PDF](https://arxiv.org/pdf/2612.06199)

<details>
<summary>Abstract</summary>

Learning robot dexterity from human hand-object interaction remains a central challenge. Physics-based tracking makes human demonstrations executable, yet most trackers rely on reinforcement learning, whose compute grows with data, while exact simulator gradients vanish or explode at contact. We introduce Toccata, a generalist dexterous hand-object tracking policy learned through world-model gradients. Learning through contact needs informative gradients before and during contact; a learned world model provides them by smoothing contact. Toccata realizes this insight with an object-conditioned...

</details>

<details>
<summary>Share</summary>

```
Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients

Learning robot dexterity from human hand-object interaction remains a central challenge.

arXiv: https://arxiv.org/abs/2612.06199

#worldmodels #robotics
```

</details>

---

### [GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance](https://arxiv.org/abs/2612.04926)

**Authors:** Bin Han, Zhexin Zhang, Zhixin Wu, Yangyang Xu, Jun Yu

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.04926) | [PDF](https://arxiv.org/pdf/2612.04926)

<details>
<summary>Abstract</summary>

Action-conditioned world models offer a promising route to simulating robot interactions for policy evaluation and learning. However, RGB-centric prediction learns spatial structure implicitly, while explicit geometry generation introduces additional denoising, and scene-wide objectives do not explicitly prioritize manipulation-critical regions. To address these challenges, we propose GRIPWorld, an interaction-aware robot world model with single-pass geometric guidance. An action-conditioned depth-prediction branch learns future scene structure and provides intermediate features in a single fo...

</details>

<details>
<summary>Share</summary>

```
GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance

Action-conditioned world models offer a promising route to simulating robot interactions for policy evaluation and learning.

arXiv: https://arxiv.org/abs/2612.04926

#worldmodels #robotics
```

</details>

---

### [UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains](https://arxiv.org/abs/2612.04822)

**Authors:** Jimin Song, Yongsik Jin, Sang Jun Lee

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.04822) | [PDF](https://arxiv.org/pdf/2612.04822)

<details>
<summary>Abstract</summary>

Legged robots require accurate perception of both their internal states and surrounding environments to traverse challenging terrains. Recent end-to-end perceptive locomotion approaches leverage world models to encode high-dimensional visual observations into compact latent representations. However, these latent representations are incorporated into the policy input without an explicit estimate of perceptual reliability, which may degrade locomotion performance under ambiguous or temporally inconsistent depth observations. In this work, we propose Uncertainty-Aware World Model-based Perception...

</details>

<details>
<summary>Share</summary>

```
UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains

Legged robots require accurate perception of both their internal states and surrounding environments to traverse challenging terrains.

arXiv: https://arxiv.org/abs/2612.04822

#worldmodels #robotics
```

</details>

---

### [C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer](https://arxiv.org/abs/2612.03677)

**Authors:** Shubham Bhardwaj, Chandrajit Bajaj

**Published:** 2026-12-02 | **Categories:** cs.LG, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.03677) | [PDF](https://arxiv.org/pdf/2612.03677)

<details>
<summary>Abstract</summary>

Predicting how a physical system behaves after a structural change, such as wiring a new generator into a power grid or reusing a leg model on another robot, is hard because the proposed configuration has no training data and testing it directly risks failure. We introduce C-PHAST, a compositional port-Hamiltonian world model that separates how components store and dissipate energy from how they interact. Repeated components share one learned local law, while power-preserving interconnections assemble them into new configurations without retraining and infer hidden starting states from partial...

</details>

<details>
<summary>Share</summary>

```
C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer

Predicting how a physical system behaves after a structural change, such as wiring a new generator into a power grid or reusing a leg model on another robot, is hard because the proposed configuration has no training...

arXiv: https://arxiv.org/abs/2612.03677

#worldmodels #robotics
```

</details>

---

### [Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision](https://arxiv.org/abs/2612.03543)

**Authors:** Riku Inoue, Yu Mitsuzumi, Tomoyasu Shimada, Shogo Sato, Kazuhiko Murasaki et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.03543) | [PDF](https://arxiv.org/pdf/2612.03543)

<details>
<summary>Abstract</summary>

Latent world models enable closed-loop planning by predicting future states under candidate action sequences, but distribution shifts can degrade these predictions. To mitigate this degradation, test-time adaptation updates the world model using recent executed transitions. However, planning relies on predictions under unexecuted candidate action sequences, and these updates do not necessarily improve those predictions. We analyze this mismatch by comparing predictions before and after each update at the same planning state using identical candidate action sequences. We find that updates reduc...

</details>

<details>
<summary>Share</summary>

```
Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision

Latent world models enable closed-loop planning by predicting future states under candidate action sequences, but distribution shifts can degrade these predictions.

arXiv: https://arxiv.org/abs/2612.03543

#worldmodels #robotics
```

</details>

---

### [CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models](https://arxiv.org/abs/2612.03058)

**Authors:** Kensuke Nakamura, Wenhao Ding, Ran Tian, Apoorva Sharma, Karen Leung et al. (9 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.03058) | [PDF](https://arxiv.org/pdf/2612.03058)

<details>
<summary>Abstract</summary>

Assessing the safety of autonomous driving policies requires evaluation in realistic scenarios with exposure to crashes and near-misses that are undesirable to collect at scale with production vehicle fleets. Physics-based simulation offers controlled, repeatable evaluation, but its usefulness depends on realistic models of surrounding-agent behavior. Driving world models can learn such behavior directly from observation data, yet models trained primarily on nominal driving often fail to reliably produce safety-critical interactions. We introduce CrashTransfer, a framework that leverages unstr...

</details>

<details>
<summary>Share</summary>

```
CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models

Assessing the safety of autonomous driving policies requires evaluation in realistic scenarios with exposure to crashes and near-misses that are undesirable to collect at scale with production vehicle fleets.

arXiv: https://arxiv.org/abs/2612.03058

#worldmodels #robotics
```

</details>

---

### [Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation](https://arxiv.org/abs/2612.01845)

**Authors:** Shuyang Hao, Shuaijun Liu, Chenglong Zhang, Feiyang You, Ningxin Su

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.01845) | [PDF](https://arxiv.org/pdf/2612.01845)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models excel in robotic manipulation but often lack the explicit 3D physical foresight required for complex interactions. While integrating world models enables the anticipation of future states, unconditionally forecasting the entire global scene inherently dilutes a model's representational capacity, yielding imprecise spatial priors. In reality, physical interactions are strictly skill-dependent: the spatial geometric focus required to pick up an object differs drastically from the planar dynamics needed to push it. To address this, we propose Anticipating Physi...

</details>

<details>
<summary>Share</summary>

```
Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation

Vision-Language-Action (VLA) models excel in robotic manipulation but often lack the explicit 3D physical foresight required for complex interactions.

arXiv: https://arxiv.org/abs/2612.01845

#worldmodels #robotics
```

</details>

---

### [ShiftWM-Bench: Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts](https://arxiv.org/abs/2612.01237)

**Authors:** Xu-Jing Ye, Yuan-Gen Wang

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.01237) | [PDF](https://arxiv.org/pdf/2612.01237)

<details>
<summary>Abstract</summary>

Pretrained latent world models are typically evaluated under fixed within-episode dynamics, although changes during execution can invalidate the action-outcome relationships used for planning. We introduce ShiftWM-Bench, a benchmark of four task-specific, state-triggered dynamics changes in manipulation and navigation, with event timing and response parameters hidden from the planner. We study a planning stack with two complementary components and no test-time parameter updates. Proposal Shift combines latent retrieval, cross-entropy method (CEM) initialization, and reliability-weighted action...

</details>

<details>
<summary>Share</summary>

```
ShiftWM-Bench: Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts

Pretrained latent world models are typically evaluated under fixed within-episode dynamics, although changes during execution can invalidate the action-outcome relationships used for planning.

arXiv: https://arxiv.org/abs/2612.01237

#worldmodels #robotics
```

</details>

---

### [MetaBioFab: towards a world model for self-building and self-planning biofoundries](https://arxiv.org/abs/2612.01229)

**Authors:** Yuan Gao, Tong Si

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.01229) | [PDF](https://arxiv.org/pdf/2612.01229)

<details>
<summary>Abstract</summary>

Autonomous science calls for AI that can help design the laboratories in which it experiments. Building biofoundries and translating scientific goals into executable workflows draw on scarce expertise spanning biology, automation and systems integration. A laboratory world model could help AI reason from scientific goals to the capabilities a facility would need (self-building), and from a proposed configuration to executable experimental plans (self-planning). We developed MetaBioFab as a step toward this vision. It uses a shared executable model to generate and rehearse experimental plans an...

</details>

<details>
<summary>Share</summary>

```
MetaBioFab: towards a world model for self-building and self-planning biofoundries

Autonomous science calls for AI that can help design the laboratories in which it experiments.

arXiv: https://arxiv.org/abs/2612.01229

#worldmodels #robotics
```

</details>

---

### [Same Goal, Wrong Plan-Goal-Image Attacks on World-Model Planning](https://arxiv.org/abs/2612.00695)

**Authors:** Hyungmin Kim, Jinhyeok Jang, Min-Gyu Kim

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00695) | [PDF](https://arxiv.org/pdf/2612.00695)

<details>
<summary>Abstract</summary>

Why would a robot reject a plan that would reach its target? A visual world-model planner scores plans by comparing their predicted outcomes with a goal image. A successful plan can lead a failing one by only a small margin. A barely noticeable change to the goal image can reverse that choice, but the final outcome does not reveal the plan left behind. We replay recorded candidates to find which ones reach the target. Using their predictions and replay outcomes, we perturb only the goal used for scoring. With the same plans and predictions, the planner chooses a failure in about two thirds of...

</details>

<details>
<summary>Share</summary>

```
Same Goal, Wrong Plan-Goal-Image Attacks on World-Model Planning

Why would a robot reject a plan that would reach its target?

arXiv: https://arxiv.org/abs/2612.00695

#worldmodels #robotics
```

</details>

---

### [Tactile-Based Robotic Object Manipulation: From Contact Perception and Sensorimotor Learning to Embodied Tactile Intelligence](https://arxiv.org/abs/2612.00432)

**Authors:** Mohsen Kaboli

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00432) | [PDF](https://arxiv.org/pdf/2612.00432)

<details>
<summary>Abstract</summary>

Robotic object manipulation in unstructured environments requires intelligent systems to perceive, interpret, and regulate physical interactions under uncertainty. Although significant advances in visual perception and robot learning have improved manipulation capabilities, vision alone cannot reliably characterize local contact conditions, friction, compliance, incipient slip, internal object dynamics, or physical interactions under occlusion. Tactile sensing provides complementary information that enables robots to infer object properties, estimate interaction states, adapt manipulation stra...

</details>

<details>
<summary>Share</summary>

```
Tactile-Based Robotic Object Manipulation: From Contact Perception and Sensorimotor Learning to Embodied Tactile Intelligence

Robotic object manipulation in unstructured environments requires intelligent systems to perceive, interpret, and regulate physical interactions under uncertainty.

arXiv: https://arxiv.org/abs/2612.00432

#worldmodels #robotics
```

</details>

---

### [Rethinking Planning Recovery in Quantized Latent World Models](https://arxiv.org/abs/2611.40265)

**Authors:** Chunzheng Li, Jin Wang, Siao Liu, Zesheng Jia, Daqi Liu et al. (7 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.40265) | [PDF](https://arxiv.org/pdf/2611.40265)

<details>
<summary>Abstract</summary>

Low-bit weight quantization reduces the storage and transfer costs of latent world models for planning (LWM-P), but can substantially degrade their closed-loop planning performance. Yet the extent to which this degradation can be recovered across different world models remains unclear. Moreover, closed-loop success rates alone offer limited insight into the sources of planning degradation, motivating more controlled analysis of quantization-induced distortions. We first investigate recoverability through post-training calibration, showing that combining local reconstruction with global full-pr...

</details>

<details>
<summary>Share</summary>

```
Rethinking Planning Recovery in Quantized Latent World Models

Low-bit weight quantization reduces the storage and transfer costs of latent world models for planning (LWM-P), but can substantially degrade their closed-loop planning performance.

arXiv: https://arxiv.org/abs/2611.40265

#worldmodels #robotics
```

</details>

---

### [Planning as Likelihood Evaluation: A Score-Based Theory of Joint-Embedding World Models](https://arxiv.org/abs/2611.39990)

**Authors:** Junyi Hu, Zhewen He, Shuaihang Yuan, Haomian Huang, Jiazhao Liang et al. (7 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39990) | [PDF](https://arxiv.org/pdf/2611.39990)

<details>
<summary>Abstract</summary>

Joint-embedding world models predict the future in representation space, and a robot plans with them by scoring imagined outcomes against a goal. The score is written by hand: a distance between the latent rolled out to the horizon and the goal latent. It treats an implausible goal like a likely one, sees the goal at one fixed scale, accepts only image goals, and costs a rollout per candidate. We take a different view of the same model. Under denoising score matching, the predictor's objective at a goal bounds the negative log-likelihood of that goal under the candidate actions, and the hand-w...

</details>

<details>
<summary>Share</summary>

```
Planning as Likelihood Evaluation: A Score-Based Theory of Joint-Embedding World Models

Joint-embedding world models predict the future in representation space, and a robot plans with them by scoring imagined outcomes against a goal.

arXiv: https://arxiv.org/abs/2611.39990

#worldmodels #robotics
```

</details>

---

### [Online World-Model-Boosted Planning for Multi-Agent Quadruped Soccer](https://arxiv.org/abs/2611.39423)

**Authors:** Hanzhong Zhong, Dongjie Zhu, Yu Chen, Xiang Li

**Published:** 2026-11-29 | **Categories:** cs.RO, cs.MA | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39423) | [PDF](https://arxiv.org/pdf/2611.39423)

<details>
<summary>Abstract</summary>

Learning coordinated behaviors in multi-agent systems remains challenging due to delayed scoring events, strong inter-agent coupling, and large joint action spaces, which make model-free exploration highly sample-inefficient. We study this problem in multi-quadruped robot soccer, which is a representative and commonly-used benchmark. Specifically, each robot selects among pretrained repositioning, dribbling, and kicking skills together with continuous command parameters while competing against mobile opponents through self-play. We propose an online model-based multi-agent reinforcement learni...

</details>

<details>
<summary>Share</summary>

```
Online World-Model-Boosted Planning for Multi-Agent Quadruped Soccer

Learning coordinated behaviors in multi-agent systems remains challenging due to delayed scoring events, strong inter-agent coupling, and large joint action spaces, which make model-free exploration highly sample-inef...

arXiv: https://arxiv.org/abs/2611.39423

#worldmodels #robotics
```

</details>

---

### [Amortizing Object-Trajectory Tracking with a Differentiable Contact World Model](https://arxiv.org/abs/2611.39343)

**Authors:** Zhewen He, Junyi Hu, Jiazhao Liang, Haomian Huang, Shuaihang Yuan et al. (6 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39343) | [PDF](https://arxiv.org/pdf/2611.39343)

<details>
<summary>Abstract</summary>

Teaching a robot arm a large library of contact-rich skills typically requires repeated model-free reinforcement learning, whose cost grows with every new task. We cast manipulation as object-trajectory imitation, where a single policy must make an object follow a target 6-DoF trajectory, and ask whether one differentiable world model can amortize policy learning across tens of thousands of such trajectories. We introduce ObjMimic, whose contact-patch world model operates on partial point clouds and couples contacts through friction-cone-constrained impulses. A learned reliability gate control...

</details>

<details>
<summary>Share</summary>

```
Amortizing Object-Trajectory Tracking with a Differentiable Contact World Model

Teaching a robot arm a large library of contact-rich skills typically requires repeated model-free reinforcement learning, whose cost grows with every new task.

arXiv: https://arxiv.org/abs/2611.39343

#worldmodels #robotics
```

</details>

---

### [Recursive Self-Models for Efficient and Long-Horizon JEPA Planning](https://arxiv.org/abs/2611.39342)

**Authors:** Zhewen He, Junyi Hu, Jiazhao Liang, Haomian Huang, Zhenhua Li et al. (7 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39342) | [PDF](https://arxiv.org/pdf/2611.39342)

<details>
<summary>Abstract</summary>

Latent world models plan by searching for actions whose imagined outcome approaches a goal, but this signal is reliable only a few steps ahead. Hierarchical planners extend reach by proposing subgoals with a coarser world model, yet the lower-level planner often cannot reach those subgoals. We argue that the upper level should model where its own lower-level planner lands when pursuing a subgoal, rather than how the world evolves under abstract actions. We call this a self-model, and the resulting recursive planner RS-JEPA. Since reach can only be measured by execution, the self-improvement lo...

</details>

<details>
<summary>Share</summary>

```
Recursive Self-Models for Efficient and Long-Horizon JEPA Planning

Latent world models plan by searching for actions whose imagined outcome approaches a goal, but this signal is reliable only a few steps ahead.

arXiv: https://arxiv.org/abs/2611.39342

#worldmodels #robotics
```

</details>

---

### [ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation](https://arxiv.org/abs/2611.39215)

**Authors:** Jingxing Li, Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan

**Published:** 2026-11-29 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39215) | [PDF](https://arxiv.org/pdf/2611.39215)

<details>
<summary>Abstract</summary>

3D Gaussian Splatting is moving from view synthesis into robotics, where online Gaussian world models let manipulation policies act on the predicted motion of objects. Fitting and reading tens of thousands of Gaussians at every step is costly, so these models need pruning, but existing pruning criteria were designed for rendering: they rank a Gaussian by its contribution to the image. A robot is judged by whether its task succeeds, not by how the scene renders. We show that the rendering quality of a pruned world model does not decide the success of the policy that reads it, and we redesign th...

</details>

<details>
<summary>Share</summary>

```
ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation

3D Gaussian Splatting is moving from view synthesis into robotics, where online Gaussian world models let manipulation policies act on the predicted motion of objects.

arXiv: https://arxiv.org/abs/2611.39215

#worldmodels #robotics
```

</details>

---

### [Tiny Dreamer: Lightweight World Models for RGB UAV Control](https://arxiv.org/abs/2611.38471)

**Authors:** Mengzhao Li, Zijing Zhang, Ruixin Wang, Muhan Lyu, Jifeng Hu et al. (9 authors)

**Published:** 2026-11-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.38471) | [PDF](https://arxiv.org/pdf/2611.38471)

<details>
<summary>Abstract</summary>

Vision-based UAV control requires temporal reasoning within limited onboard computing budgets, while actuator mismatch complicates the prediction of action outcomes. We present Tiny Dreamer, a lightweight world-model framework designed to reduce online computation and improve policy learning under actuator variation. A Dynamic Routing Network (DRNet) adaptively activates directional, local, and spectral branches with low-rank channel mixing, while a causal Transformer summarizes RGB and command history. Actuator-Conditioned Imagination (ACI) conditions a few-step latent generator on thrust gai...

</details>

<details>
<summary>Share</summary>

```
Tiny Dreamer: Lightweight World Models for RGB UAV Control

Vision-based UAV control requires temporal reasoning within limited onboard computing budgets, while actuator mismatch complicates the prediction of action outcomes.

arXiv: https://arxiv.org/abs/2611.38471

#worldmodels #robotics
```

</details>

---

### [PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning](https://arxiv.org/abs/2611.38268)

**Authors:** PAN Team, Jiuhai Chen, Mingkai Deng, Zeyu Feng, Yi Gu et al. (31 authors)

**Published:** 2026-11-27 | **Categories:** cs.LG, cs.AI, cs.CL | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; 2 distinct keyword hits; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.38268) | [PDF](https://arxiv.org/pdf/2611.38268)

<details>
<summary>Abstract</summary>

Physical intelligence, the understanding of the physical world necessary for acting within it, requires a model grounded in an "Aristotelian" world of observable consequences, rather than only a "Platonic" world of abstract representations. Such a world model must simulate how actions change the world by reasoning about conceptual (e.g., what happens) and perceptual information (e.g., what it looks like) to produce predictions that can be checked against observations, letting an agent reason about the outcomes of its choices before acting. We build PAN 2, an open-source world model for these r...

</details>

<details>
<summary>Share</summary>

```
PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning

Physical intelligence, the understanding of the physical world necessary for acting within it, requires a model grounded in an "Aristotelian" world of observable consequences, rather than only a "Platonic" world of ab...

arXiv: https://arxiv.org/abs/2611.38268

#worldmodels #robotics
```

</details>

---

### [Competing Event World Models: Autoregressive Generation Under Interventions on When and What to Do](https://arxiv.org/abs/2612.04199)

**Authors:** Yoav Wald, Xiang Gao, Sumit Chopra, Juho Lee, Rajesh Ranganath

**Published:** 2026-12-02 | **Categories:** cs.LG, stat.ML | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.04199) | [PDF](https://arxiv.org/pdf/2612.04199)

<details>
<summary>Abstract</summary>

Modeling interventions that include timing is important in many domains, such as treatments in healthcare and transactions in finance. However, standard next-token predictors, typically implemented using transformers, do not naturally support altering the timing of specific future events. We develop Competing Event Models (CEMs), autoregressive world models for events in irregular time: once trained on observational data, a CEM can simulate trajectories under any intervention that can be carried out in practice, i.e. any policy that decides what to do and when based on the observed history. Dr...

</details>

<details>
<summary>Share</summary>

```
Competing Event World Models: Autoregressive Generation Under Interventions on When and What to Do

Modeling interventions that include timing is important in many domains, such as treatments in healthcare and transactions in finance.

arXiv: https://arxiv.org/abs/2612.04199

#worldmodels #robotics
```

</details>

---

### [Behavioral Hijacking of World Models](https://arxiv.org/abs/2612.04135)

**Authors:** Shaoyang Zhang, Haoran Dai, Zhixin Liu, Boming Zhang, Binghui Wang et al. (9 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.CR, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.04135) | [PDF](https://arxiv.org/pdf/2612.04135)

<details>
<summary>Abstract</summary>

Video-generative world models have demonstrated remarkable capabilities in synthesizing realistic and physically plausible videos. Yet they can generate visually coherent futures that deviate from the conditioning instructions or control actions. We study targeted behavioral hijacking, in which an attacker exploits this vulnerability by altering only the initial observation with an imperceptible perturbation to induce an attacker-specified behavior, while the model weights and the original instruction or action sequence remain unchanged. We propose SPiCA (Semantic-Pixel Cascaded Attack), a two...

</details>

<details>
<summary>Share</summary>

```
Behavioral Hijacking of World Models

Video-generative world models have demonstrated remarkable capabilities in synthesizing realistic and physically plausible videos.

arXiv: https://arxiv.org/abs/2612.04135

#worldmodels #robotics
```

</details>

---

### [PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049)

**Authors:** Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.04049) | [PDF](https://arxiv.org/pdf/2612.04049)

<details>
<summary>Abstract</summary>

World modeling aims to predict future observations while retaining a scene state for downstream use. Existing reconstruction and generation-centric methods mainly capture geometry and visual dynamics, and rarely represent the spatially varying material parameters a soft-body simulator requires, so the retained state cannot be used directly for deformable simulation. We present PhysVerse, a deformable simulation-ready 4D world model that links reconstruction, video generation, and deformable simulation through a shared scene state. Given monocular video, a feed-forward reconstructor jointly pre...

</details>

<details>
<summary>Share</summary>

```
PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos

World modeling aims to predict future observations while retaining a scene state for downstream use.

arXiv: https://arxiv.org/abs/2612.04049

#worldmodels #robotics
```

</details>

---

### [MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models](https://arxiv.org/abs/2612.03795)

**Authors:** Zhiyuan Zhang, Wangguandong Zheng, Yansong Qu, Quanjian Song, Zesong Yang et al. (8 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.03795) | [PDF](https://arxiv.org/pdf/2612.03795)

<details>
<summary>Abstract</summary>

Long-horizon world generation requires models to both preserve past observations and reason about how the world evolves over time. Existing memory mechanisms are effective for recalling static scenes, but are less suited to dynamic entities whose future states must be inferred before historical information can be reused. We propose \textbf{MotionCast}, a unified \emph{plan--retrieve--generate} framework that explicitly couples future-state prediction with memory retrieval. MotionCast jointly models RGB videos and instance-level track maps, predicting future trajectories with only a single deno...

</details>

<details>
<summary>Share</summary>

```
MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models

Long-horizon world generation requires models to both preserve past observations and reason about how the world evolves over time.

arXiv: https://arxiv.org/abs/2612.03795

#worldmodels #robotics
```

</details>

---

### [DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation](https://arxiv.org/abs/2612.03708)

**Authors:** Tianle Chen, Yizao Tang, Junhao Wang, Suzhe Xu, Yiyang Tian et al. (10 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.03708) | [PDF](https://arxiv.org/pdf/2612.03708)

<details>
<summary>Abstract</summary>

Scalable training and evaluation of autonomous driving policies call for generative engines that support both controllable data synthesis and high-fidelity, real-time multi-camera simulation. Yet few open models jointly provide these capabilities. To address this gap, we introduce DriveForge, a multi-camera driving video model family supporting high-fidelity autoregressive video generation. Starting from a pre-trained video diffusion model, DriveForge incorporates multi-camera modeling and driving-specific conditioning to construct a bidirectional world model, then transfers these capabilities...

</details>

<details>
<summary>Share</summary>

```
DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation

Scalable training and evaluation of autonomous driving policies call for generative engines that support both controllable data synthesis and high-fidelity, real-time multi-camera simulation.

arXiv: https://arxiv.org/abs/2612.03708

#worldmodels #robotics
```

</details>

---

### [WAVE-Nav: Weather-Aware Visual Forecasting for UAV Object Navigation](https://arxiv.org/abs/2612.03100)

**Authors:** Yunkai Yang, Leyuan Fang, Wei Fu, Yinglong Yan

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.03100) | [PDF](https://arxiv.org/pdf/2612.03100)

<details>
<summary>Abstract</summary>

UAV object navigation with image-specified goals guides drones toward target objects, supporting tasks such as search and rescue and infrastructure inspection. In real-world applications, UAVs often operate under adverse conditions such as rain, snow, fog, and low light, which severely affect visual perception and path planning. Existing methods mainly restore degraded observations or adapt perception and decision-making using current weather cues. However, they do not explicitly forecast how visual degradation evolves under candidate UAV actions. To address this issue, we propose WAVE-Nav, a...

</details>

<details>
<summary>Share</summary>

```
WAVE-Nav: Weather-Aware Visual Forecasting for UAV Object Navigation

UAV object navigation with image-specified goals guides drones toward target objects, supporting tasks such as search and rescue and infrastructure inspection.

arXiv: https://arxiv.org/abs/2612.03100

#worldmodels #robotics
```

</details>

---

### [What do elite plans tell us? Matched controls for visual world-model planning](https://arxiv.org/abs/2612.00814)

**Authors:** Alexandre Cassimiro Andreani

**Published:** 2026-12-01 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00814) | [PDF](https://arxiv.org/pdf/2612.00814)

<details>
<summary>Abstract</summary>

A visual planner keeps the action sequences with the lowest predicted cost for its next round of search. Does learning to rank plans on opposite sides of that cutoff help an agent reach its goal? In Wall, we tested whether the agent could navigate when a doorway moved (adaptation) and still solve tasks with the doorway in its original position (retention). In a pilot, ranking across the cutoff (frontier ranking) solved eight more adaptation tasks than uniform ranking and one more than multistep regression alone. We then tested 64 new tasks, 32 per layout. Regression solved more adaptation task...

</details>

<details>
<summary>Share</summary>

```
What do elite plans tell us? Matched controls for visual world-model planning

A visual planner keeps the action sequences with the lowest predicted cost for its next round of search.

arXiv: https://arxiv.org/abs/2612.00814

#worldmodels #robotics
```

</details>

---

### [GRAVITY: Physically Grounded Audio-Visual Object Removal](https://arxiv.org/abs/2612.00215)

**Authors:** Zijun Cui, Weiguo Pian, Kai Wang, Saksham Singh Kushwaha, Sayan Nag et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.SD | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.00215) | [PDF](https://arxiv.org/pdf/2612.00215) | [Project Page](https://zijuncui.com/GRAVITY/)

<details>
<summary>Abstract</summary>

Removing an object from interactions changes the state of the world, and a different state leads to a different future: other objects could take new paths, contact new objects of different materials, and make new sounds. Recent video object removal methods begin to delete an object together with some of its effects: if a hand were deleted, the balloon it held would float up. However, these models fail when the removal leads to new contacts with different objects, and they do not generate the sounds of these new contacts. We introduce physically grounded audio-visual object removal, a new task...

</details>

<details>
<summary>Share</summary>

```
GRAVITY: Physically Grounded Audio-Visual Object Removal

Removing an object from interactions changes the state of the world, and a different state leads to a different future: other objects could take new paths, contact new objects of different materials, and make new sounds.

arXiv: https://arxiv.org/abs/2612.00215
Project page: https://zijuncui.com/GRAVITY/

#worldmodels #robotics
```

</details>

---

### [Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds](https://arxiv.org/abs/2611.41277)

**Authors:** Anbang Wang, Jiahao Lu, Yongsen Mao, Hongli Xu, Weilong Yan et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41277) | [PDF](https://arxiv.org/pdf/2611.41277) | [Project Page](https://aawangas.github.io/ref-renderer/)

<details>
<summary>Abstract</summary>

Code world models, where coding agents or 3D programs construct a scene and explore it along a camera path, require specifying both how a world evolves across views and what each instance looks like. Existing renderers guide layout and camera motion with geometric proxies (such as depth maps, 3D boxes, or coarse meshes), assuming that the opening frame and text suffice to define appearance. This assumption breaks once exploration uncovers regions outside the initial view: newly emerging objects are absent from the opening frame, and neither coarse geometry nor text can specify exact visual ide...

</details>

<details>
<summary>Share</summary>

```
Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds

Code world models, where coding agents or 3D programs construct a scene and explore it along a camera path, require specifying both how a world evolves across views and what each instance looks like.

arXiv: https://arxiv.org/abs/2611.41277
Project page: https://aawangas.github.io/ref-renderer/

#worldmodels #robotics
```

</details>

---

### [PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative](https://arxiv.org/abs/2611.40807)

**Authors:** Yakun Cui, Bocheng Zeng, Wangchenhui Wu, Hang Du, Baijia Yu et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.40807) | [PDF](https://arxiv.org/pdf/2611.40807)

<details>
<summary>Abstract</summary>

Video generators serve as world models and supply training data for embodied agents. A falling ball can look convincing even when it accelerates at the wrong rate. When qualitative and quantitative tests use different scenes, it is hard to separate errors in the physics from differences in scene difficulty. PhysQ2QBench tests physical consistency at five levels on the same controlled scenes, from qualitative behavior to numerical agreement. Its 594 inputs support 1,231 evaluation samples across 23 tasks in six physics families, including optics, electromagnetism and thermal physics, with a sep...

</details>

<details>
<summary>Share</summary>

```
PhysQ2QBench: Trustworthy Evaluation of Physical Consistency in Video Generation from Qualitative to Quantitative

Video generators serve as world models and supply training data for embodied agents.

arXiv: https://arxiv.org/abs/2611.40807

#worldmodels #robotics
```

</details>

---

### [Contingency Planning with Latent World Models under Irreversible Outcomes](https://arxiv.org/abs/2611.38195)

**Authors:** Abdul Monaf Chowdhury, Syed Nazmus Sakib, Ahanaf Hasan Ariq, Chandak Chakma, Nafiul Haque et al. (7 authors)

**Published:** 2026-11-27 | **Categories:** cs.AI, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.38195) | [PDF](https://arxiv.org/pdf/2611.38195)

<details>
<summary>Abstract</summary>

Latent world models plan in a compact latent space by predicting the outcomes of actions. However, these planners typically judge a plan by one deterministic rollout and its latent distance to the goal. When the environment is stochastic and some outcomes are irreversible, this fails. The rollout averages the possible outcomes and hides the risk, the distance ignores whether the goal is still reachable, and a fixed action sequence cannot react to new observations. To address this, we introduce Contingent Latent Planning (CoLaP). CoLaP keeps the world model frozen and trains from offline data w...

</details>

<details>
<summary>Share</summary>

```
Contingency Planning with Latent World Models under Irreversible Outcomes

Latent world models plan in a compact latent space by predicting the outcomes of actions.

arXiv: https://arxiv.org/abs/2611.38195

#worldmodels #robotics
```

</details>

---

### [FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](https://arxiv.org/abs/2611.37049)

**Authors:** Ziyuan Zhao, Yuxuan Wu, Gus Xia

**Published:** 2026-11-27 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.37049) | [PDF](https://arxiv.org/pdf/2611.37049)

<details>
<summary>Abstract</summary>

Current video generation models can produce high-quality, game-style videos from text prompts. Game world models build on this by injecting action control into video backbones, turning generative models into interactive game simulators. While such works move toward playable world models, maintaining consistency with underlying game rules remains a key challenge, which is crucial for human gameplay. Recent works typically address this by explicitly modeling rule-based states. However, these methods depend on deterministic logic programmed by humans or LLM agents, or on full-parameter joint fine...

</details>

<details>
<summary>Share</summary>

```
FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation

Current video generation models can produce high-quality, game-style videos from text prompts.

arXiv: https://arxiv.org/abs/2611.37049

#worldmodels #robotics
```

</details>

---

### [World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003)

**Authors:** Yifeng Shi, Mingwei Xing, Xinliang Wang, Jinrang Jia, Zhenjia Li

**Published:** 2026-11-27 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37003) | [PDF](https://arxiv.org/pdf/2611.37003) | [Project Page](https://xmw666.github.io/world-r0-pages/)

<details>
<summary>Abstract</summary>

World models support video generation, action generation, and 3D scene generation, but these tasks often rely on different visual representations. Existing methods adapt foundation representations separately for each task, hindering a unified, reusable interface and potentially discarding information. We propose World-R0, a general-purpose world representation that supports causal updates and serves as a unified interface across world-modeling tasks. We compare representation adaptation strategies and develop a simple yet effective post-training approach based on asymmetric distillation. A cau...

</details>

<details>
<summary>Share</summary>

```
World-R0: A Unified Representation for World Modeling

World models support video generation, action generation, and 3D scene generation, but these tasks often rely on different visual representations.

arXiv: https://arxiv.org/abs/2611.37003
Project page: https://xmw666.github.io/world-r0-pages/

#worldmodels #robotics
```

</details>

---

### [WorldOcc: A Real-Time Occupancy Simulator Towards Closed-Loop Evaluation with Diverse and Learnable Traffic Behaviors](https://arxiv.org/abs/2611.36881)

**Authors:** Cong Feng, Jiakai Wang, Haozheng Wang, Pu Feng, Xuesong Bai et al. (7 authors)

**Published:** 2026-11-27 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.36881) | [PDF](https://arxiv.org/pdf/2611.36881)

<details>
<summary>Abstract</summary>

Closed-loop simulation for autonomous driving has garnered widespread attention in recent years, yet, to our knowledge, no occupancy simulator is at once real-time, high-fidelity, long-horizon, and able to exercise diverse, learnable traffic. This shortfall stems largely from the prevailing practice of building occupancy simulators on a learned world model, which entangles scene evolution with the decision making of traffic participants (i.e., actors). We therefore rethink whether an occupancy simulator must rely on a learned world model, and propose WorldOcc, an occupancy simulator that is fa...

</details>

<details>
<summary>Share</summary>

```
WorldOcc: A Real-Time Occupancy Simulator Towards Closed-Loop Evaluation with Diverse and Learnable Traffic Behaviors

Closed-loop simulation for autonomous driving has garnered widespread attention in recent years, yet, to our knowledge, no occupancy simulator is at once real-time, high-fidelity, long-horizon, and able to exercise di...

arXiv: https://arxiv.org/abs/2611.36881

#worldmodels #robotics
```

</details>

---

### [One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit](https://arxiv.org/abs/2612.05638)

**Authors:** Haoxuan Jia, Yang Liu, Yingguang Yang, Feiyu Han, Shang Luo et al. (8 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.05638) | [PDF](https://arxiv.org/pdf/2612.05638)

<details>
<summary>Abstract</summary>

World models now keep persistent, geometry-consistent latent memory, but each consumer rebuilds its own copy: a latent cache for video generation, a rendered snapshot for language queries, a token bank for action policies. The same opened drawer is stored three times, and the copies can disagree. Recent "unified" models share a backbone, attention or an action vocabulary, not the memory itself. We propose BindGram, an alignment representation that makes one latent memory readable and writable by a generative, a language-query and an action interface while every backbone stays frozen. The test...

</details>

<details>
<summary>Share</summary>

```
One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit

World models now keep persistent, geometry-consistent latent memory, but each consumer rebuilds its own copy: a latent cache for video generation, a rendered snapshot for language queries, a token bank for action poli...

arXiv: https://arxiv.org/abs/2612.05638

#worldmodels #robotics
```

</details>

---

### [Why Reconstruction Hurts Driving: Minimal Sufficient World-Action Models via Action-Sensitive Bisimulation Flow Matching](https://arxiv.org/abs/2612.05187)

**Authors:** Jianxun Cui, Ping Wu, Tianhao Yang, Xiaoji Zhou, Shen Zhang et al. (6 authors)

**Published:** 2026-12-03 | **Categories:** cs.LG, cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.05187) | [PDF](https://arxiv.org/pdf/2612.05187)

<details>
<summary>Abstract</summary>

World-Action Models (WAMs) unify predictive world modeling with closed-loop policy generation for autonomous driving, yet prevailing pixel-level and unconstrained latent reconstruction objectives suffer from a severe objective mismatch in complex urban scenes. We propose MinSu-WAM, a decoder-free Minimal Sufficient World-Action Model replacing generative observation reconstruction with Action-Sensitive Bisimulation Metric (ASBM) contraction, deterministic information bottleneck regularization, decoupled residual rectified-flow latent dynamics, and zero-initialized residual world guidance. Mode...

</details>

<details>
<summary>Share</summary>

```
Why Reconstruction Hurts Driving: Minimal Sufficient World-Action Models via Action-Sensitive Bisimulation Flow Matching

World-Action Models (WAMs) unify predictive world modeling with closed-loop policy generation for autonomous driving, yet prevailing pixel-level and unconstrained latent reconstruction objectives suffer from a severe...

arXiv: https://arxiv.org/abs/2612.05187

#worldmodels #robotics
```

</details>

---

### [DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation](https://arxiv.org/abs/2612.00916)

**Authors:** Yuheng Zhao, Jianshu Hu, Zhiyuan Guan, Shujia Li, Yutong Ban

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Also relevant to:** Egocentric Data

**Links:** [arXiv](https://arxiv.org/abs/2612.00916) | [PDF](https://arxiv.org/pdf/2612.00916)

<details>
<summary>Abstract</summary>

Latent world models have manifested great potential in enhancing policies' performance on various kinds of gripper-based manipulation tasks with world dynamic priors gained through pretraining over colossal egocentric data, but extending their success to dexterous manipulation tasks remains challenging because the coarse-grained nature of latent feature representations makes it difficult to fully model the fine details of interactions between dexterous hands and objects. To better incorporate object-awareness into action generation, we introduce DexLaWAM, a geometry-supervised latent world-act...

</details>

<details>
<summary>Share</summary>

```
DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation

Latent world models have manifested great potential in enhancing policies' performance on various kinds of gripper-based manipulation tasks with world dynamic priors gained through pretraining over colossal egocentric...

arXiv: https://arxiv.org/abs/2612.00916

#worldmodels #robotics
```

</details>

---

### [Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning](https://arxiv.org/abs/2612.01869)

**Authors:** Marc Höftmann, Jan Robine, Stefan Harmeling

**Published:** 2026-12-01 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.01869) | [PDF](https://arxiv.org/pdf/2612.01869)

<details>
<summary>Abstract</summary>

A single goal image shows both task-relevant information and incidental visual details, although many visually different outcomes may solve the same task. We extend LeWorldModel (LeWM) to plan toward sets of successful outcomes by separating predictive representations from goal-specific cost evaluation. We freeze the encoder and action-conditioned latent dynamics and learn a goal projector, used as either a linear map or a nonlinear network. The distance between a projected latent vector and the mean of projected goal examples defines the planning cost. Training combines compactness of success...

</details>

<details>
<summary>Share</summary>

```
Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning

A single goal image shows both task-relevant information and incidental visual details, although many visually different outcomes may solve the same task.

arXiv: https://arxiv.org/abs/2612.01869

#worldmodels #robotics
```

</details>

---

### [AeroOcc: Geometry-Aware 4D Occupancy Generation for Aerial World Modeling](https://arxiv.org/abs/2612.01672)

**Authors:** Jianqiang Xiao, Zhengyang Han, Xiang Deng, Zhekai Zhang, Changfeng Sun et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.01672) | [PDF](https://arxiv.org/pdf/2612.01672)

<details>
<summary>Abstract</summary>

Three-dimensional semantic occupancy provides a structured representation of scene geometry, free space, and unobserved regions, offering a promising foundation for unmanned aerial vehicle (UAV) motion planning. However, onboard sensors provide only partial observations, motivating generative models that learn the spatiotemporal distribution of aerial occupancy as a foundation for future predictive world models. Existing 4D occupancy generation methods target autonomous driving, whose planar motion and constrained viewpoints differ from aerial environments. To address this gap, we introduce Ae...

</details>

<details>
<summary>Share</summary>

```
AeroOcc: Geometry-Aware 4D Occupancy Generation for Aerial World Modeling

Three-dimensional semantic occupancy provides a structured representation of scene geometry, free space, and unobserved regions, offering a promising foundation for unmanned aerial vehicle (UAV) motion planning.

arXiv: https://arxiv.org/abs/2612.01672

#worldmodels #robotics
```

</details>

---

### [Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents](https://arxiv.org/abs/2612.00978)

**Authors:** Shan You, Fei Wang, Wenhao Li, Ruixuan Zhang, Feng Lv et al. (26 authors)

**Published:** 2026-12-01 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00978) | [PDF](https://arxiv.org/pdf/2612.00978)

<details>
<summary>Abstract</summary>

General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging. World-action models (WAMs) can bridge this gap, but physical capability alone does not make them reliably accessible to an agent. We identify steerability as a core WAM requirement in agentic systems: correctly executing the current instruction across temporal granularities and under instruction updates. Pretraining steerable WAMs at scale faces two challenges: episode-level supervision rarely covers multi-granularity instructions, and missing action labels and embodime...

</details>

<details>
<summary>Share</summary>

```
Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents

General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging.

arXiv: https://arxiv.org/abs/2612.00978

#worldmodels #robotics
```

</details>

---

### [ReKAP: Residual Koopman Adaptation of Pretrained World Models](https://arxiv.org/abs/2612.00711)

**Authors:** Yinhong Qin, Sriram S. K. S. Narayanan, Umesh Vaidya, Luyang Zhao

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.00711) | [PDF](https://arxiv.org/pdf/2612.00711)

<details>
<summary>Abstract</summary>

A pretrained world model can become inaccurate when a robot changes policy, encounters new terrain, or carries an unknown load. Retraining the world model can be costly, raising two research questions: when is lightweight online correction sufficient to adapt a pretrained world model, and when does improved prediction translate into better robot performance? To explore these questions, we introduce a compact error-feedback predictor that is fitted by ridge regression and adapted using recursive least squares, with corrected states fed back into the model's recurrent history. Our experiments fi...

</details>

<details>
<summary>Share</summary>

```
ReKAP: Residual Koopman Adaptation of Pretrained World Models

A pretrained world model can become inaccurate when a robot changes policy, encounters new terrain, or carries an unknown load.

arXiv: https://arxiv.org/abs/2612.00711

#worldmodels #robotics
```

</details>

---

### [LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903)

**Authors:** Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.41903) | [PDF](https://arxiv.org/pdf/2611.41903)

<details>
<summary>Abstract</summary>

Anticipating how actions and cameras reshape the observed world is central to embodied intelligence. Joint embodied 4D world models achieve this by predicting future appearance and 3D geometry, serving as learned simulators for policy training and data generation. Video diffusion Transformers have become the mainstream backbone for such models, but face two challenges in robotics. First, joint appearance-geometry generation increases both parameters and latency with depth, making deployment on robots costly. Second, generalized camera-action control remains challenging, as actions and cameras...

</details>

<details>
<summary>Share</summary>

```
LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control

Anticipating how actions and cameras reshape the observed world is central to embodied intelligence.

arXiv: https://arxiv.org/abs/2611.41903

#worldmodels #robotics
```

</details>

---

### [ForeSay: Reading World-Model Predictions with Language](https://arxiv.org/abs/2611.41120)

**Authors:** Yanshen Xie, Shicheng Yin, Kaixuan Yin, Yang Liu

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.41120) | [PDF](https://arxiv.org/pdf/2611.41120)

<details>
<summary>Abstract</summary>

Goal-image planners built on action-conditioned world models score each predicted outcome by its feature distance to a goal image. For a frozen V-JEPA 2-AC predictor, we ask what changes when its predicted features are compared with the same goal image in another space, and whether sentences can then take the place of goal images. To answer both questions, we map these features into SigLIP's image-text space with ForeSay, a head trained on demonstration frames without text or task-outcome labels. In rearranged LIBERO layouts, a held object must go into a basket without displacing the basket or...

</details>

<details>
<summary>Share</summary>

```
ForeSay: Reading World-Model Predictions with Language

Goal-image planners built on action-conditioned world models score each predicted outcome by its feature distance to a goal image.

arXiv: https://arxiv.org/abs/2611.41120

#worldmodels #robotics
```

</details>

---

### [GOALPOST: Where Does the Planning Gain from Test-Time Adaptation Come From?](https://arxiv.org/abs/2611.41101)

**Authors:** Peng Zou, Shicheng Yin, Ziang Ni, Kaixuan Yin, Xiyuan Zhang et al. (7 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.41101) | [PDF](https://arxiv.org/pdf/2611.41101)

<details>
<summary>Abstract</summary>

Test-time adaptation, a gradient step on recent prediction errors after each replan, raises the success of latent world models at reaching goals by 25.4 points on PushObj. One explanation is that the adapted model better predicts how the outcome changes with the action. However, on the planner's candidates, its predictions improve mostly in a shared shift, a change common to all candidates, and barely in how they differ between candidates. Under a latent goal-reaching cost, this shift has the same effect as moving the goal. GOALPOST, our closed-loop diagnostic, adds this shift to the frozen mo...

</details>

<details>
<summary>Share</summary>

```
GOALPOST: Where Does the Planning Gain from Test-Time Adaptation Come From?

Test-time adaptation, a gradient step on recent prediction errors after each replan, raises the success of latent world models at reaching goals by 25.4 points on PushObj.

arXiv: https://arxiv.org/abs/2611.41101

#worldmodels #robotics
```

</details>

---

### [Persistence Floors: What Copying the Last Frame Already Scores in World-Model Evaluation](https://arxiv.org/abs/2611.39709)

**Authors:** Michael Surazhsky, Yuval Elovici, Ronen Brafman

**Published:** 2026-11-29 | **Categories:** cs.LG, cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.39709) | [PDF](https://arxiv.org/pdf/2611.39709)

<details>
<summary>Abstract</summary>

World models are routinely evaluated by how closely their predictions match the future: latent error, variance explained, LPIPS and SSIM of decoded frames. Every such number has a trivial reference that is rarely reported, which is the score obtained by copying the most recent observation forward. We measure this persistence floor on four released world models: DINO-WM, an independent retrain of it, JEPA-WM and LeWM. Each is scored with its own code, on its own validation split, with prediction and floor computed in one pass. The floor is high, and copying alone clears an absolute 0.5 threshol...

</details>

<details>
<summary>Share</summary>

```
Persistence Floors: What Copying the Last Frame Already Scores in World-Model Evaluation

World models are routinely evaluated by how closely their predictions match the future: latent error, variance explained, LPIPS and SSIM of decoded frames.

arXiv: https://arxiv.org/abs/2611.39709

#worldmodels #robotics
```

</details>

---

### [From Robot Execution Traces to Monitoring Graphs: Combining VLMs and LLMs for Interpretable Skill Monitoring](https://arxiv.org/abs/2611.39018)

**Authors:** Alex Mitrevski, Karinne Ramirez-Amaro, Emmanuel Dean

**Published:** 2026-11-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.39018) | [PDF](https://arxiv.org/pdf/2611.39018)

<details>
<summary>Abstract</summary>

Semantic representations of robot behaviour, such as those using logical representations, are commonly used for task description, planning, and execution monitoring; however, the process of executing individual skills, now usually done with learning-based skill representations, is typically opaque. This is a challenge when failures occur during execution, as it can be difficult to understand what the robot was actually trying to achieve. In this paper, we present a skill execution monitoring system whose objective is the extraction of interpretable, robot-agnostic execution monitors in the for...

</details>

<details>
<summary>Share</summary>

```
From Robot Execution Traces to Monitoring Graphs: Combining VLMs and LLMs for Interpretable Skill Monitoring

Semantic representations of robot behaviour, such as those using logical representations, are commonly used for task description, planning, and execution monitoring; however, the process of executing individual skills...

arXiv: https://arxiv.org/abs/2611.39018

#worldmodels #robotics
```

</details>

---

### [Nothing to Disagree About: Ensemble Disagreement as an Uncertainty Estimate in Frozen-Feature World Models](https://arxiv.org/abs/2611.38748)

**Authors:** Faraz Khan, Harun Šiljak

**Published:** 2026-11-28 | **Categories:** cs.RO, cs.AI, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38748) | [PDF](https://arxiv.org/pdf/2611.38748)

<details>
<summary>Abstract</summary>

A robot acting through a learned world model must decide when to stop trusting it, and that decision matters most in the case it was never shown. World models built on frozen self-supervised encoders, a common substrate for robot planning, predict point estimates, so the only uncertainty signal their architecture leaves available is the disagreement of an ensemble of latent dynamics predictors. They never decode back to pixels, so the estimate and the error it should anticipate both live in a learned space, and whether one tracks the other in the physical world has not, to our knowledge, been...

</details>

<details>
<summary>Share</summary>

```
Nothing to Disagree About: Ensemble Disagreement as an Uncertainty Estimate in Frozen-Feature World Models

A robot acting through a learned world model must decide when to stop trusting it, and that decision matters most in the case it was never shown.

arXiv: https://arxiv.org/abs/2611.38748

#worldmodels #robotics
```

</details>

---

### [DexWM-Bench: Evaluating Fine-Grained Control and Interaction Fidelity for Dexterous World Models](https://arxiv.org/abs/2611.38699)

**Authors:** Xinyi Chen, Bin Wang, Zhongxi Chen, Haotian Liang, Kailin Li et al. (7 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38699) | [PDF](https://arxiv.org/pdf/2611.38699)

<details>
<summary>Abstract</summary>

World models for dexterous manipulation promise to support planning and policy learning by predicting the consequences of robot actions. Their utility depends on faithfully capturing fine-grained finger motions and hand-object interactions, where small control differences can change manipulation outcomes. However, existing evaluation methods provide limited systematic coverage of these dynamics. To address this gap, we introduce DexWM-Bench, a dedicated benchmark that evaluates dexterous world models along three complementary dimensions, namely fine-grained control accuracy, interaction fideli...

</details>

<details>
<summary>Share</summary>

```
DexWM-Bench: Evaluating Fine-Grained Control and Interaction Fidelity for Dexterous World Models

World models for dexterous manipulation promise to support planning and policy learning by predicting the consequences of robot actions.

arXiv: https://arxiv.org/abs/2611.38699

#worldmodels #robotics
```

</details>

---

### [PAWN: Progress-Aware World Action Models for UAV Vision-and-Language Navigation](https://arxiv.org/abs/2611.38696)

**Authors:** Hengxing Cai, Jinhan Dong, Changhao Nai, Yijie Rao, Jue Hou et al. (8 authors)

**Published:** 2026-11-28 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.38696) | [PDF](https://arxiv.org/pdf/2611.38696)

<details>
<summary>Abstract</summary>

Unmanned Aerial Vehicle (UAV) Vision-and-Language Navigation (VLN) requires agents to autonomously complete navigation tasks in environments following natural language instructions. Existing methods generate action sequences directly from current observations and instructions, lacking modeling of action execution consequences --- before execution, the model can neither anticipate changes in visual state nor evaluate the impact of different candidate sequences on navigation progress, thereby limiting further improvements in navigation performance. To address this, we propose PAWN, a Progress-Aw...

</details>

<details>
<summary>Share</summary>

```
PAWN: Progress-Aware World Action Models for UAV Vision-and-Language Navigation

Unmanned Aerial Vehicle (UAV) Vision-and-Language Navigation (VLN) requires agents to autonomously complete navigation tasks in environments following natural language instructions.

arXiv: https://arxiv.org/abs/2611.38696

#worldmodels #robotics
```

</details>

---

### [Temporally Abstract Bisimulation in Learned World Models](https://arxiv.org/abs/2611.38427)

**Authors:** William Huang, Benjamin Freed, Howie Choset

**Published:** 2026-11-28 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38427) | [PDF](https://arxiv.org/pdf/2611.38427)

<details>
<summary>Abstract</summary>

Agents capable of building temporally abstract representations of their environment through skills have been shown to perform better when planning over extended time horizons. Similarly, agents that filter high-dimensional observations into control-relevant state abstractions can plan more efficiently by discarding distracting information. Existing methods have largely explored both forms of abstraction in isolation. We discover that there exists a synergistic relationship between the two: when an agent plans over skills, a more aggressive state abstraction is possible because the skills can a...

</details>

<details>
<summary>Share</summary>

```
Temporally Abstract Bisimulation in Learned World Models

Agents capable of building temporally abstract representations of their environment through skills have been shown to perform better when planning over extended time horizons.

arXiv: https://arxiv.org/abs/2611.38427

#worldmodels #robotics
```

</details>

---

### [LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening](https://arxiv.org/abs/2611.37632)

**Authors:** Halid A. Kadi, John Oyekan, Kasim Terzic

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.37632) | [PDF](https://arxiv.org/pdf/2611.37632)

<details>
<summary>Abstract</summary>

Manipulating cloth is a grand challenge in robotics: its many degrees of freedom yield an enormous state-action space that makes learning-based control extremely difficult to train. We present a goal-conditioned recurrent state-space model (GC-RSSM) that learns the latent dynamics of pick-and-place garment manipulation. Unlike the velocity- and position-controlled settings in which latent world models are usually studied, high-level pick-and-place is quasi-static: consecutive observations are not temporally continuous, and each transition is a single large deformation. We first show that a lat...

</details>

<details>
<summary>Share</summary>

```
LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening

Manipulating cloth is a grand challenge in robotics: its many degrees of freedom yield an enormous state-action space that makes learning-based control extremely difficult to train.

arXiv: https://arxiv.org/abs/2611.37632

#worldmodels #robotics
```

</details>

---

### [JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback](https://arxiv.org/abs/2612.04116)

**Authors:** Qingchen Xie, Shengwen Zheng, Fan Yang, Yufei Guo

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.04116) | [PDF](https://arxiv.org/pdf/2612.04116)

<details>
<summary>Abstract</summary>

Learning predictive world models in latent space has emerged as a prominent paradigm for physical reasoning and control. However, conventional future representation matching relies on largely uniform supervision: pointwise regression treats patches, timesteps, and feature dimensions indiscriminately, diluting learning signals across task-irrelevant variations while underemphasizing the physical interactions and task-relevant dynamics that determine embodied outcomes. We term this limitation the uniform supervision problem. To address it, we introduce JudgeJEPA, a framework that enables latent...

</details>

<details>
<summary>Share</summary>

```
JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback

Learning predictive world models in latent space has emerged as a prominent paradigm for physical reasoning and control.

arXiv: https://arxiv.org/abs/2612.04116

#worldmodels #robotics
```

</details>

---

### [Q-Map Fusion: Recovering Shared World Models from Frozen Value Functions](https://arxiv.org/abs/2612.02901)

**Authors:** Fangzhou Lin, Shuo Xing, Xin Li, Wenbin He, Zhengzhong Tu et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.02901) | [PDF](https://arxiv.org/pdf/2612.02901)

<details>
<summary>Abstract</summary>

Value functions in reinforcement learning are tied to specific rewards and termination rules, yet tasks within the same environment share the underlying transition dynamics. We study how value functions learned separately across tasks can be consolidated after training to support planning for new objectives. Building on Bellman inversion, we treat frozen Q-functions as complementary linear measurements of the unknown transition law and propose Q-Map Fusion to jointly fit a single shared dynamics model. Model recovery relies only on the source Q-functions and known task specifications, requirin...

</details>

<details>
<summary>Share</summary>

```
Q-Map Fusion: Recovering Shared World Models from Frozen Value Functions

Value functions in reinforcement learning are tied to specific rewards and termination rules, yet tasks within the same environment share the underlying transition dynamics.

arXiv: https://arxiv.org/abs/2612.02901

#worldmodels #robotics
```

</details>

---

### [ContextWorld: Benchmarking In-Context Dynamics Adaptation in Latent World Models](https://arxiv.org/abs/2612.01530)

**Authors:** Guo An, Yuhao Yan, Zijing Wu, Honghua Dong, Yurong Ling

**Published:** 2026-12-01 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.01530) | [PDF](https://arxiv.org/pdf/2612.01530)

<details>
<summary>Abstract</summary>

Latent world models learn environment dynamics to predict future states from visual observations and action sequences. These dynamics are not always fixed, and interaction history can help models adapt their predictions to different conditions. Yet low prediction error does not necessarily indicate that models have learned to adapt from interaction history. We introduce ContextWorld, a benchmark for evaluating in-context dynamics adaptation in action-conditioned latent world models without weight updates. ContextWorld uses paired counterfactual evaluations that vary interaction histories while...

</details>

<details>
<summary>Share</summary>

```
ContextWorld: Benchmarking In-Context Dynamics Adaptation in Latent World Models

Latent world models learn environment dynamics to predict future states from visual observations and action sequences.

arXiv: https://arxiv.org/abs/2612.01530

#worldmodels #robotics
```

</details>

---

### [Code World Models: Architectures, Capabilities, and Evaluation](https://arxiv.org/abs/2612.01249)

**Authors:** Yuqi Li, Zike Wu, Junming Liu, Huiran Duan, Jizhong Xiao et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.01249) | [PDF](https://arxiv.org/pdf/2612.01249)

<details>
<summary>Abstract</summary>

Code world models couple executable representations with generative video: programs determine selected world transitions, while learned generators depict their consequences. Their central design choice is which responsibilities to assign to code. This review organizes that choice into six roles: rules and discrete state, physical and kinematic simulation, scene and layout proxies, verification and gating, persistence and memory, and world authoring. We compare how existing systems implement these roles and distinguish them from interface design and operating horizon. Relative to learned-transi...

</details>

<details>
<summary>Share</summary>

```
Code World Models: Architectures, Capabilities, and Evaluation

Code world models couple executable representations with generative video: programs determine selected world transitions, while learned generators depict their consequences.

arXiv: https://arxiv.org/abs/2612.01249

#worldmodels #robotics
```

</details>

---

### [FaB-Fly: Foresight and Backtracking for Aerial Vision-and-Language Navigation](https://arxiv.org/abs/2612.01211)

**Authors:** Masanari Oi, Taiki Miyanishi, Nakamasa Inoue, Daisuke Oba, Naoaki Okazaki

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.01211) | [PDF](https://arxiv.org/pdf/2612.01211)

<details>
<summary>Abstract</summary>

In aerial vision-and-language navigation, an unmanned aerial vehicle (UAV) follows natural-language instructions specifying landmarks and movement relative to them. Recent memory-based hierarchical approaches retrieve candidate landmark locations from memory and use a planner to select successive targets. However, several locations may match the same landmark description, so the planner must assess whether flying to each candidate would satisfy the instruction. If the UAV moves on after arrival without checking whether its flight followed the instruction, an incorrect choice can lead to furthe...

</details>

<details>
<summary>Share</summary>

```
FaB-Fly: Foresight and Backtracking for Aerial Vision-and-Language Navigation

In aerial vision-and-language navigation, an unmanned aerial vehicle (UAV) follows natural-language instructions specifying landmarks and movement relative to them.

arXiv: https://arxiv.org/abs/2612.01211

#worldmodels #robotics
```

</details>

---

### [FastCWM: Streaming Code World Models That Learn from Their Own Renders](https://arxiv.org/abs/2612.01144)

**Authors:** Hao Wu, Fan Zhang, Yuqi Li, Yizhou Zhao, Yingli Tian et al. (9 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.01144) | [PDF](https://arxiv.org/pdf/2612.01144)

<details>
<summary>Abstract</summary>

Code world models combine executable scene programs with video diffusion for physically structured simulation, yet existing pipelines compile full scripts before offline rendering. Consequently, mid-stream user edits take minutes and force full prefix recomputation, while open-loop execution prevents the code policy from learning from rendered frames. We introduce FastCWM, a chunk-synchronized code world model that allows users to steer a simulation in seconds without re-rendering prefix history and learns from its own rendered feedback. At each $17$-frame causal chunk, a code agent emits comp...

</details>

<details>
<summary>Share</summary>

```
FastCWM: Streaming Code World Models That Learn from Their Own Renders

Code world models combine executable scene programs with video diffusion for physically structured simulation, yet existing pipelines compile full scripts before offline rendering.

arXiv: https://arxiv.org/abs/2612.01144

#worldmodels #robotics
```

</details>

---

### [Retail Merchandise Planning using Reinforcement Learning](https://arxiv.org/abs/2612.00913)

**Authors:** Ankur Verma, Namrata Gupta, Siddharth Shahi, Ankit Raj, Vasu Bhanderi et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00913) | [PDF](https://arxiv.org/pdf/2612.00913)

<details>
<summary>Abstract</summary>

Retail planning often treats demand forecasting, inventory, and pricing in silos, even though decisions in one function affect outcomes in the others. We present an integrated planning framework that connects these functions in a single decision system. Each function keeps its own model but exposes a small set of sanctioned, probabilistic actions. Neural network demand models and Operations Research simulations form a probabilistic world model of how planning choices may affect business outcomes. A Reinforcement Learning agent uses this model to evaluate interconnected decisions over time, acc...

</details>

<details>
<summary>Share</summary>

```
Retail Merchandise Planning using Reinforcement Learning

Retail planning often treats demand forecasting, inventory, and pricing in silos, even though decisions in one function affect outcomes in the others.

arXiv: https://arxiv.org/abs/2612.00913

#worldmodels #robotics
```

</details>

---

### [Linearize the World: A Linear-Quadratic Control Framework for World Models](https://arxiv.org/abs/2612.00552)

**Authors:** Ziheng Cheng, Xin Guo, Fanghan Liu, Qinxin Yan

**Published:** 2026-11-30 | **Categories:** math.OC, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.00552) | [PDF](https://arxiv.org/pdf/2612.00552)

<details>
<summary>Abstract</summary>

World models enable image-goal control by predicting the effects of candidate actions. This paper introduces a Linear-Quadratic World Model (LQ-WM), which jointly learns a visual encoder and latent dynamics from RGB observations and executed actions. In LQ-WM, the latent dynamics is affine in the current physical action at each fixed history. In the training process, it combines multistep latent prediction, RGB reconstruction and prediction, and Gaussian regularization of the latent representations. At inference, it solves a model-based control problem to find successful executed actions. As t...

</details>

<details>
<summary>Share</summary>

```
Linearize the World: A Linear-Quadratic Control Framework for World Models

World models enable image-goal control by predicting the effects of candidate actions.

arXiv: https://arxiv.org/abs/2612.00552

#worldmodels #robotics
```

</details>

---

### [Large Language and Vision-Language Models as World Models: A Survey](https://arxiv.org/abs/2612.00190)

**Authors:** Azmine Toushik Wasi, Sadia Tasnim Meem, Riashat Islam, Md Rizwan Parvez

**Published:** 2026-11-30 | **Categories:** cs.LG, cs.CL, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.00190) | [PDF](https://arxiv.org/pdf/2612.00190)

<details>
<summary>Abstract</summary>

Recent advances have reframed Artificial Intelligence (AI) around world models, internal simulators that predict environmental dynamics and support general intelligence. This review surveys Large Language Models (LLMs) and Vision-Language Models (VLMs) not merely as text or vision processors, but as predictive systems capable of modeling state, causality, and dynamics. We organize the literature with a dual taxonomy: a theoretical taxonomy covering pixel-space generative simulators, latent-space predictive architectures, neuro-symbolic and code-coupled models, autoregressive foundation models,...

</details>

<details>
<summary>Share</summary>

```
Large Language and Vision-Language Models as World Models: A Survey

Recent advances have reframed Artificial Intelligence (AI) around world models, internal simulators that predict environmental dynamics and support general intelligence.

arXiv: https://arxiv.org/abs/2612.00190

#worldmodels #robotics
```

</details>

---

### [GOLeWM: Learning Object-Centric World Models with Joint Global and Slot Prediction](https://arxiv.org/abs/2611.41536)

**Authors:** Adriano Donninelli, Emanuele Panizon

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.41536) | [PDF](https://arxiv.org/pdf/2611.41536)

<details>
<summary>Abstract</summary>

Joint-Embedding predictive architectures (JEPAs) provide an efficient framework for learning world models by predicting how latent representations change in response to actions. In many such models, the learned representation summarizes the scene, leaving individual entities and interactions implicit. Object-centric encoders make individual objects explicit, but often rely on image or feature reconstruction during training. In this work, we introduce GOLeWM (Global and Object-centric LeWorldModel), a framework that jointly learns object-centric representations and their action-conditioned dyna...

</details>

<details>
<summary>Share</summary>

```
GOLeWM: Learning Object-Centric World Models with Joint Global and Slot Prediction

Joint-Embedding predictive architectures (JEPAs) provide an efficient framework for learning world models by predicting how latent representations change in response to actions.

arXiv: https://arxiv.org/abs/2611.41536

#worldmodels #robotics
```

</details>

---

### [Supervise Relations, Not Answers: Relational State Identification for Spatial World Models](https://arxiv.org/abs/2611.41228)

**Authors:** Yihao Hu, Pan Wang, Yitong Lin, Xianglong Zeng, Deyuan Liu et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.41228) | [PDF](https://arxiv.org/pdf/2611.41228)

<details>
<summary>Abstract</summary>

Spatial answers do not uniquely determine the world they describe: two visual histories can agree on when a sink and a plant appeared together but not on which way the observer turned. Trained on one answer at a time, a model can therefore merge histories that other questions must tell apart, which we call query-induced state aliasing. We instead cast spatial representation learning as relational state identification: a representation should keep every distinction that a family of grounded operations needs. WorldIDE, an 8B vision-language model fine-tuned on four complementary relation familie...

</details>

<details>
<summary>Share</summary>

```
Supervise Relations, Not Answers: Relational State Identification for Spatial World Models

Spatial answers do not uniquely determine the world they describe: two visual histories can agree on when a sink and a plant appeared together but not on which way the observer turned.

arXiv: https://arxiv.org/abs/2611.41228

#worldmodels #robotics
```

</details>

---

### [Learning Control-Oriented World Models for Fluid-Solid Interaction](https://arxiv.org/abs/2611.39513)

**Authors:** Kangrui Zhang, Runze Zhang, Ruihong Cen, Yuchen He, Bo Ren

**Published:** 2026-11-29 | **Categories:** cs.LG, cs.GR | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.39513) | [PDF](https://arxiv.org/pdf/2611.39513)

<details>
<summary>Abstract</summary>

Learning control policies for coupled fluid-solid systems is important for a wide range of applications, but remains computationally expensive. Model-free reinforcement learning requires extensive simulator interactions, while differentiable simulation requires solver-specific derivatives, introducing implementation challenges and computational overhead. We introduce FSI-WM, an online model-based reinforcement learning framework that jointly learns a compact differentiable world model and a control policy from black-box simulator interactions. Rather than learning detailed fluid-solid dynamics...

</details>

<details>
<summary>Share</summary>

```
Learning Control-Oriented World Models for Fluid-Solid Interaction

Learning control policies for coupled fluid-solid systems is important for a wide range of applications, but remains computationally expensive.

arXiv: https://arxiv.org/abs/2611.39513

#worldmodels #robotics
```

</details>

---

### [GenLPO: Generation-Informed Local Preference Optimization for Driving World Models](https://arxiv.org/abs/2611.38965)

**Authors:** Xunheng Kuang, Zongshun Tian, Mengfan Yuan, Congqi Cao, Yating Yu et al. (7 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38965) | [PDF](https://arxiv.org/pdf/2611.38965)

<details>
<summary>Abstract</summary>

Driving world models enable controllable synthesis of evolving traffic scenes for autonomous driving. While preference optimization offers a promising way to refine these models, video-level comparisons do not explicitly distinguish regions needing refinement, and random local selection ignores discrepancies in generated content. In generated driving scenes, object mismatches involving dynamic traffic participants and cross-frame geometric inconsistencies in static surroundings provide complementary cues for targeted region selection. Therefore, we propose GenLPO, a localized preference optimi...

</details>

<details>
<summary>Share</summary>

```
GenLPO: Generation-Informed Local Preference Optimization for Driving World Models

Driving world models enable controllable synthesis of evolving traffic scenes for autonomous driving.

arXiv: https://arxiv.org/abs/2611.38965

#worldmodels #robotics
```

</details>

---

### [LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture](https://arxiv.org/abs/2611.38945)

**Authors:** Jiasong Feng, Chen Liu, Zhanjie Zhang, Yimeng Li, Mofan Zhou et al. (7 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2611.38945) | [PDF](https://arxiv.org/pdf/2611.38945)

<details>
<summary>Abstract</summary>

Joint video-LiDAR generation is essential for multimodal driving world models to simulate dynamic scenes with consistent visual and geometric observations. However, existing approaches either compromise modality-specific modeling through shared generative backbones or limit cross-modal interaction by relying on intermediate scene representations. We propose LandV, an asymmetric dual-stream multimodal world model for autonomous driving that preserves modality-specific LiDAR and Video generation while enabling effective cross-modal interaction through explicit constraints on geometric correspond...

</details>

<details>
<summary>Share</summary>

```
LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture

Joint video-LiDAR generation is essential for multimodal driving world models to simulate dynamic scenes with consistent visual and geometric observations.

arXiv: https://arxiv.org/abs/2611.38945

#worldmodels #robotics
```

</details>

---

### [Scaling to Adapt: Amortized In-Context Dynamics Adaptation in Visual World Models](https://arxiv.org/abs/2611.38657)

**Authors:** Yuhao Yan, Honghua Dong, Guo An, Zijing Wu, Qi Tian

**Published:** 2026-11-28 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38657) | [PDF](https://arxiv.org/pdf/2611.38657)

<details>
<summary>Abstract</summary>

Changes in dynamics can alter the consequences of an action without being evident from the current observation. Visual world models therefore need to adapt when deployment dynamics differ from those seen during training. We study this adaptation from an amortized perspective: predictive pretraining learns to use a set of world transitions as context to infer dynamics, and deployment reuses this capability with frozen weights. In two controlled environments, we select model sizes and training-data amounts by training loss at fixed compute budgets, then evaluate context benefits on unseen combin...

</details>

<details>
<summary>Share</summary>

```
Scaling to Adapt: Amortized In-Context Dynamics Adaptation in Visual World Models

Changes in dynamics can alter the consequences of an action without being evident from the current observation.

arXiv: https://arxiv.org/abs/2611.38657

#worldmodels #robotics
```

</details>

---

### [Multitask Adaptation of World Model with Capabilities Retention](https://arxiv.org/abs/2611.38492)

**Authors:** Zeyu Shen, Zheyuan Zhang, Yifan Yin, Jennie Si

**Published:** 2026-11-28 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38492) | [PDF](https://arxiv.org/pdf/2611.38492)

<details>
<summary>Abstract</summary>

Recent advances in world modeling have enabled generalist agents to learn diverse tasks across embodiments within a single model, suggesting a path toward foundation models for continuous control. However, joint training on all desired tasks is not always feasible, as limited resources constrain access to collected data and simulation environments at a given time. An important goal is therefore to adapt trained multitask agents to newly accessible tasks while retaining their existing capabilities. We propose MACR, short for Multitask world model Adaptation with Capability Retention, a framewor...

</details>

<details>
<summary>Share</summary>

```
Multitask Adaptation of World Model with Capabilities Retention

Recent advances in world modeling have enabled generalist agents to learn diverse tasks across embodiments within a single model, suggesting a path toward foundation models for continuous control.

arXiv: https://arxiv.org/abs/2611.38492

#worldmodels #robotics
```

</details>

---

### [Escaping the One-Step Trap: Temporal Shortcuts and Stopped-Option Semigroups for Jumpy World Models](https://arxiv.org/abs/2611.38266)

**Authors:** Haomin Luo, Ersha Li

**Published:** 2026-11-27 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.38266) | [PDF](https://arxiv.org/pdf/2611.38266)

<details>
<summary>Abstract</summary>

Standard world models simulate the future one primitive action at a time, spending fixed test-time compute on short-term physics rather than long-horizon decisions. Jumpy world models escape this one-step trap by predicting an option's multi-step outcome in $O(1)$ evaluations, unifying denoising shortcuts with option-semigroup composition across physical time. We formalize this as a five-tuple stopped-option semigroup separating skill stopping from episode termination, conditioning readouts jointly on the realized endpoint, and composing jumps ($h + h \to 2h$). Across 319 models and 770,000+ e...

</details>

<details>
<summary>Share</summary>

```
Escaping the One-Step Trap: Temporal Shortcuts and Stopped-Option Semigroups for Jumpy World Models

Standard world models simulate the future one primitive action at a time, spending fixed test-time compute on short-term physics rather than long-horizon decisions.

arXiv: https://arxiv.org/abs/2611.38266

#worldmodels #robotics
```

</details>

---

### [Which World-Model Errors Matter for Training Language Agents?](https://arxiv.org/abs/2611.36982)

**Authors:** Yuchen Mao, Zhihao Wen, Yiwen Zhao, Sijie Dong, Yimin Wang et al. (11 authors)

**Published:** 2026-11-27 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.36982) | [PDF](https://arxiv.org/pdf/2611.36982)

<details>
<summary>Abstract</summary>

Language agents can practice in text world models instead of slow real environments, but simulated feedback is often wrong, and checking it by execution gives up the savings. Which errors are worth checking? Not necessarily the likeliest mislabels. Group-relative learners such as GRPO score each attempt against its peers, so errors differ sharply in how much they change the learning signal. In WebShop, executable and simulated feedback prove complementary. After a short executable warm-up, mixing them ends above either alone, while executing 40% fewer groups than executable training. Replay sh...

</details>

<details>
<summary>Share</summary>

```
Which World-Model Errors Matter for Training Language Agents?

Language agents can practice in text world models instead of slow real environments, but simulated feedback is often wrong, and checking it by execution gives up the savings.

arXiv: https://arxiv.org/abs/2611.36982

#worldmodels #robotics
```

</details>

---

### [UnloadBench: A Closed-Loop, Ground-Truth-Free Benchmark for Robotic Truck Unloading and Depalletizing](https://arxiv.org/abs/2612.02100)

**Authors:** Haohua Que, Yishan Wang, Haojia Gao, Mingkai Liu, Qian Zhang et al. (10 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.02100) | [PDF](https://arxiv.org/pdf/2612.02100)

<details>
<summary>Abstract</summary>

Robotic truck unloading and depalletizing lack a common benchmark: perception is scored on photo datasets, and manufacturers report pick rates on private sites. We introduce UnloadBench, to our knowledge the first benchmark in which complete systems for these tasks, from perception to motion, unload mixed loads in closed loop. A system drives a replaceable robot through frozen physics scenes using sensor streams, proprioception and the shipment manifest, without ground truth. Only simulator-verified outcomes enter the score. A benchmark-side ledger counts delivered, disturbed and damaged items...

</details>

<details>
<summary>Share</summary>

```
UnloadBench: A Closed-Loop, Ground-Truth-Free Benchmark for Robotic Truck Unloading and Depalletizing

Robotic truck unloading and depalletizing lack a common benchmark: perception is scored on photo datasets, and manufacturers report pick rates on private sites.

arXiv: https://arxiv.org/abs/2612.02100

#worldmodels #robotics
```

</details>

---

### [AdjointMimic: Hybrid Physics-Neural Adjoints for Generalizable Musculoskeletal Motion Imitation](https://arxiv.org/abs/2612.00517)

**Authors:** Pingchuan Ma, Yifan Li, Zhi Tu, Mayank Darbari, Zhen Tan et al. (6 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.00517) | [PDF](https://arxiv.org/pdf/2612.00517)

<details>
<summary>Abstract</summary>

Musculoskeletal humanoids have many muscles actuating far fewer joints, resulting in a high-dimensional, underdetermined control problem that makes efficient and generalizable policy learning challenging. Learned world models enable efficient first-order optimization through differentiable dynamics predictions. However, forward-prediction training does not directly constrain their derivatives, and inaccurate gradients can limit generalization to unseen motions. Alternatively, differentiable simulators provide high-fidelity physics-based gradients and improve generalization, but their backward...

</details>

<details>
<summary>Share</summary>

```
AdjointMimic: Hybrid Physics-Neural Adjoints for Generalizable Musculoskeletal Motion Imitation

Musculoskeletal humanoids have many muscles actuating far fewer joints, resulting in a high-dimensional, underdetermined control problem that makes efficient and generalizable policy learning challenging.

arXiv: https://arxiv.org/abs/2612.00517

#worldmodels #robotics
```

</details>

---

### [HoloMotion-2 Technical Report](https://arxiv.org/abs/2611.41643)

**Authors:** Liu Liu, Xihan Ma, Lulu Cao, Xuyuan Miao, Bo Zhang et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.41643) | [PDF](https://arxiv.org/pdf/2611.41643)

<details>
<summary>Abstract</summary>

Achieving general purpose humanoid control requires moving beyond rigid, single format tracking interfaces to serve diverse upstream systems, from teleoperators and motion planners to high level embodied agents. This calls for a universal wholebody controller capable of executing any command spanning spatially and temporally sparse pose targets, task level goals, and ultimately multimodal instructions such as natural language. However, mapping such under-specified commands to physically viable whole body motion is severely under constrained and multimodal. Toward this vision, we present HoloMo...

</details>

<details>
<summary>Share</summary>

```
HoloMotion-2 Technical Report

Achieving general purpose humanoid control requires moving beyond rigid, single format tracking interfaces to serve diverse upstream systems, from teleoperators and motion planners to high level embodied agents.

arXiv: https://arxiv.org/abs/2611.41643

#worldmodels #robotics
```

</details>

---

### [Ninety-Six Percent Correct: What an Evaluator's Agreement with Reality Guarantees About Decision Regret](https://arxiv.org/abs/2611.41627)

**Authors:** Michele Viola

**Published:** 2026-11-30 | **Categories:** cs.LG, cs.RO, stat.ML | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.41627) | [PDF](https://arxiv.org/pdf/2611.41627)

<details>
<summary>Abstract</summary>

Simulators, world models, translation metrics and language-model judges stand in for expensive real outcomes. Their agreement with those outcomes is usually reported as one correlation, and read as license to choose: SIMPLER's repository offers its simulator, validated by a correlation and a mean maximum rank violation (MMRV), as a source of metrics for checkpoint selection. We ask what that number guarantees about the decisions made with the evaluator: which policy to use on each task (routing), and which policy to deploy (deployment). A statistic's guarantee is the largest regret, the real s...

</details>

<details>
<summary>Share</summary>

```
Ninety-Six Percent Correct: What an Evaluator's Agreement with Reality Guarantees About Decision Regret

Simulators, world models, translation metrics and language-model judges stand in for expensive real outcomes.

arXiv: https://arxiv.org/abs/2611.41627

#worldmodels #robotics
```

</details>

---

### [FlowOpt Policy: Learning to Optimize Actions with Flows](https://arxiv.org/abs/2611.40804)

**Authors:** Augustinos D. Saravanos, Oswin So, Chuchu Fan

**Published:** 2026-11-30 | **Categories:** cs.LG, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.40804) | [PDF](https://arxiv.org/pdf/2611.40804)

<details>
<summary>Abstract</summary>

Model-based planning requires repeatedly solving complex non-convex optimization problems over action sequences. Sampling-based optimizers are most commonly used, yet their handcrafted updates cannot exploit structure shared across planning instances. From a complementary perspective, expressive generative policies produce action sequences directly without optimizing them over the planning horizon using a predictive model. We bridge these two paradigms by introducing FlowOpt Policy, which casts the optimization of action sequences as a learned transport problem. Rather than reweighting candida...

</details>

<details>
<summary>Share</summary>

```
FlowOpt Policy: Learning to Optimize Actions with Flows

Model-based planning requires repeatedly solving complex non-convex optimization problems over action sequences.

arXiv: https://arxiv.org/abs/2611.40804

#worldmodels #robotics
```

</details>

---

### [Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking](https://arxiv.org/abs/2611.40248)

**Authors:** Jinkun Cao, Shibo Zhao, Adam Setapen, Guanya Shi, Karen Liu et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI, cs.GR | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.40248) | [PDF](https://arxiv.org/pdf/2611.40248)

<details>
<summary>Abstract</summary>

Whole-body motion trackers turn human motion into commands for humanoid robots, and have become a core tool for teleoperation and data collection. In this work, we present Holosoma-Tracker, an open, reproducible, and deployable whole-body tracker for the Unitree G1. Holosoma-Tracker is open, as it is trained exclusively on public motion data, about 850 hours from five datasets, and the tracker is released with its code, checkpoints, and evaluation protocol. It is reproducible, as a single fixed protocol evaluates our trackers and nine released baselines under the same conditions. It is deploya...

</details>

<details>
<summary>Share</summary>

```
Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking

Whole-body motion trackers turn human motion into commands for humanoid robots, and have become a core tool for teleoperation and data collection.

arXiv: https://arxiv.org/abs/2611.40248

#worldmodels #robotics
```

</details>

---

### [Predicting Sight and Sound for Audio-Visual Perception, World Modeling and Intuitive Physics](https://arxiv.org/abs/2611.37579)

**Authors:** Angel Villar-Corrales, Phillip Rust, Or Tal, Revant Teotia, Dongyan Lin et al. (15 authors)

**Published:** 2026-11-27 | **Categories:** cs.CV, cs.RO, cs.SD | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.37579) | [PDF](https://arxiv.org/pdf/2611.37579)

<details>
<summary>Abstract</summary>

Sight and sound provide complementary supervision on a shared time axis. Yet, audio-visual (AV) self-supervised methods commonly encode the two streams separately and align them only per clip, and few benchmarks require integrating them; we address both gaps. We introduce JEP-AV, a joint-embedding predictive architecture whose single transformer encodes video, audio, or both over a shared time axis. It predicts a teacher's assignments to learned prototypes (ProtoLoss) within and across modalities, using token-level and 500 ms chunk-level targets. Building on JEP-AV, we explore world modeling o...

</details>

<details>
<summary>Share</summary>

```
Predicting Sight and Sound for Audio-Visual Perception, World Modeling and Intuitive Physics

Sight and sound provide complementary supervision on a shared time axis.

arXiv: https://arxiv.org/abs/2611.37579

#worldmodels #robotics
```

</details>

---

### [Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution](https://arxiv.org/abs/2611.40667)

**Authors:** Huanlin Gao, Yantao Li, Shuting Liu, Xueqiang Guo, Xinpei Su et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.40667) | [PDF](https://arxiv.org/pdf/2611.40667)

<details>
<summary>Abstract</summary>

Diffusion and flow-matching models generate images, video, audio, 3D content, world models, and text, but iterative inference is costly. Fewer model evaluations or sparser attention often yield smaller end-to-end gains than their computational savings suggest, and methods that work well in one task may transfer poorly to another. This survey reviews over 300 methods and organizes acceleration for continuous models into five categories: sampling and trajectory optimization, efficient attention and sparsity, caching and computation reuse, model compression and low-precision computation, and syst...

</details>

<details>
<summary>Share</summary>

```
Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution

Diffusion and flow-matching models generate images, video, audio, 3D content, world models, and text, but iterative inference is costly.

arXiv: https://arxiv.org/abs/2611.40667

#worldmodels #robotics
```

</details>

---

### [ActTrail: Action-Faithful Video World Modeling with Predicted Point Trajectories](https://arxiv.org/abs/2611.40621)

**Authors:** Ao Tian, Yibo Qiu, Shu'ang Sun, Mingzhai Sun

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.40621) | [PDF](https://arxiv.org/pdf/2611.40621)

<details>
<summary>Abstract</summary>

Video world models enable robots to anticipate action consequences, yet visually realistic predictions can still depict motion that differs from actual execution. We introduce ActTrail, which predicts cumulative 2D displacements for a dense set of initial-frame points from an initial RGB image and an action sequence. This translates low-dimensional robot controls into explicit multi-step motion guidance for video generation. Point tracks and adjacent-frame optical flow extracted from training videos provide complementary supervision for cumulative displacement and stepwise motion, respectively...

</details>

<details>
<summary>Share</summary>

```
ActTrail: Action-Faithful Video World Modeling with Predicted Point Trajectories

Video world models enable robots to anticipate action consequences, yet visually realistic predictions can still depict motion that differs from actual execution.

arXiv: https://arxiv.org/abs/2611.40621

#worldmodels #robotics
```

</details>

---

### [Acting on Recorded Events: Agentic Viewpoint Authoring via Dynamic Target Grounding and Correction](https://arxiv.org/abs/2611.40544)

**Authors:** Longjun Luo, Weilong Yan, Hongbin Xu, Gang Xu, Liangqiong Qu et al. (7 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.40544) | [PDF](https://arxiv.org/pdf/2611.40544)

<details>
<summary>Abstract</summary>

4D world models can synthesize new views of the same event along a specified camera trajectory. Choosing that trajectory from a filming instruction requires understanding what the viewer should see and when it matters. We study intent-driven viewpoint authoring, in which users take a monocular recording and a filming instruction as input and produce a camera trajectory with a new video of the same event. In our pipeline, an agent grounds each stage of the instruction in dynamic targets tracked through the recording. At each key moment, it specifies what the camera should follow and where it sh...

</details>

<details>
<summary>Share</summary>

```
Acting on Recorded Events: Agentic Viewpoint Authoring via Dynamic Target Grounding and Correction

4D world models can synthesize new views of the same event along a specified camera trajectory.

arXiv: https://arxiv.org/abs/2611.40544

#worldmodels #robotics
```

</details>

---

### [From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling](https://arxiv.org/abs/2611.39936)

**Authors:** Haoran Shi, Zhixin Wu, Chenxi Zheng, Cheng Xu, Qiang Huang et al. (8 authors)

**Published:** 2026-11-29 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.39936) | [PDF](https://arxiv.org/pdf/2611.39936)

<details>
<summary>Abstract</summary>

Surgical world models predict future surgical observations from visual history and instrument actions, supporting surgical simulation and robot learning. However, existing approaches often prioritize instrument motion and visual fidelity, leaving the resulting tissue reactions implicit in video synthesis. We present SurgReact, a surgical world model that explicitly models tissue reactions before generating future video. Our key idea is to predict tissue responses as pointmaps, allowing deformation to be directly learned and supervised before appearance synthesis. SurgReact first forecasts inst...

</details>

<details>
<summary>Share</summary>

```
From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling

Surgical world models predict future surgical observations from visual history and instrument actions, supporting surgical simulation and robot learning.

arXiv: https://arxiv.org/abs/2611.39936

#worldmodels #robotics
```

</details>

---

### [WorldEdge: Persistent Task-Driven World Expansion](https://arxiv.org/abs/2611.38361)

**Authors:** Liantian Shan, Runyi Yang, Yang Zhang, Chuling Li, Yuqi Lin et al. (9 authors)

**Published:** 2026-11-27 | **Categories:** cs.CV, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.38361) | [PDF](https://arxiv.org/pdf/2611.38361)

<details>
<summary>Abstract</summary>

Recent advances in 3D generation have enabled diverse and interactive environments, yet most approaches focus on constructing isolated scenes rather than persistent worlds that evolve across tasks. Supporting such worlds requires accommodating new task demands while preserving existing structures and the consequences of past interactions. We introduce WorldEdge, a framework for persistent task-driven world expansion that couples task generation, world construction, and optional execution feedback. Given the current world and its interaction history, WorldEdge generates feasible tasks that guid...

</details>

<details>
<summary>Share</summary>

```
WorldEdge: Persistent Task-Driven World Expansion

Recent advances in 3D generation have enabled diverse and interactive environments, yet most approaches focus on constructing isolated scenes rather than persistent worlds that evolve across tasks.

arXiv: https://arxiv.org/abs/2611.38361

#worldmodels #robotics
```

</details>

---

### [SocialDreamer: Imagining Social Futures for Individual Decision-Making](https://arxiv.org/abs/2611.37264)

**Authors:** Kailai Sun, Xiaochen Chang, Ziyou Zhang, Baotong Mi, Yunpeng Chai

**Published:** 2026-11-27 | **Categories:** cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.37264) | [PDF](https://arxiv.org/pdf/2611.37264)

<details>
<summary>Abstract</summary>

World models use imagined futures to guide action. However, in social environments, the same proposal can elicit different responses because participants have observed different events or interpret them in light of different beliefs and goals. We introduce SocialDreamer, an ego-centric world model that treats other participants' responses as both drivers of social change and evidence about hidden social states. From its interaction history, the ego agent maintains a distribution over structured state hypotheses that distinguish each participant's physical circumstances, available information,...

</details>

<details>
<summary>Share</summary>

```
SocialDreamer: Imagining Social Futures for Individual Decision-Making

World models use imagined futures to guide action.

arXiv: https://arxiv.org/abs/2611.37264

#worldmodels #robotics
```

</details>

---
