# Egocentric Data

Papers on egocentric / first-person video datasets and learning robot or embodied skills from human-centric data.

**Last updated:** 2026-12-08 07:20 UTC

**Papers shown:** 41 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [Ego2Multi: Zero-Shot Transfer from Human Egocentric Demonstrations to Multi-View Robot Manipulation](https://arxiv.org/abs/2612.09895)

**Authors:** Juyi Sheng, Jinquan Zhang, Lihao Lin, Yue Mo, Jinglei Liang et al. (8 authors)

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "egocentric demonstration" in title; 3 distinct keyword hits; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.09895) | [PDF](https://arxiv.org/pdf/2612.09895) | [Code](https://github.com/LogSSim/Ego2Multi)

<details>
<summary>Abstract</summary>

Single-camera egocentric human videos capture rich manipulation skills without robot hardware, yet policies deployed on a single static camera suffer from arm self-occlusion and depth ambiguity. Recording humans with calibrated external cameras resolves occlusion but sacrifices wearable portability. We present Ego2Multi, a robot-data-free framework that bridges single-view human capture and multi-view robot deployment via lightweight simulation replay. By anchoring 3D hand--object trajectories in a shared tabletop marker frame, Ego2Multi replays each demonstration in an agent-built MuJoCo scen...

</details>

<details>
<summary>Share</summary>

```
Ego2Multi: Zero-Shot Transfer from Human Egocentric Demonstrations to Multi-View Robot Manipulation

Single-camera egocentric human videos capture rich manipulation skills without robot hardware, yet policies deployed on a single static camera suffer from arm self-occlusion and depth ambiguity.

arXiv: https://arxiv.org/abs/2612.09895
Code: https://github.com/LogSSim/Ego2Multi

#egocentric #robotlearning
```

</details>

---

### [WE-Dream: Generalizable Humanoid World-Action Models with Latent-Action Pretraining and Routed Attention](https://arxiv.org/abs/2612.10741)

**Authors:** Liang Heng, Boqian Li, Weiduo Yuan, Hongyi Jing, Songlin Wei et al. (13 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "egocentric video" in abstract; project page; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.10741) | [PDF](https://arxiv.org/pdf/2612.10741) | [Project Page](https://yuewangwe.github.io/WE-Dream/) | [Code](https://github.com/YueWangWE/WE-Dream)

<details>
<summary>Abstract</summary>

We introduce WE-Dream, a 16B-parameter humanoid world-action foundation model that transfers experience from up to 10k hours of human egocentric video to whole-body control through latent-action pretraining. We equip WE-Dream with routed attention to enable efficient action-only inference without generating future video. To evaluate both task acquisition and generalization, we introduce a room-scale real-robot benchmark built around nine long-horizon household tasks. We jointly post-train WE-Dream on these tasks to obtain a single generalist policy for Unitree G1, and evaluate its in-distribut...

</details>

<details>
<summary>Share</summary>

```
WE-Dream: Generalizable Humanoid World-Action Models with Latent-Action Pretraining and Routed Attention

We introduce WE-Dream, a 16B-parameter humanoid world-action foundation model that transfers experience from up to 10k hours of human egocentric video to whole-body control through latent-action pretraining.

arXiv: https://arxiv.org/abs/2612.10741
Project page: https://yuewangwe.github.io/WE-Dream/
Code: https://github.com/YueWangWE/WE-Dream

#egocentric #robotlearning
```

</details>

---

### [RETAIN: Online Visual Query Localisation with Bounded Object-Level Memory](https://arxiv.org/abs/2612.00920)

**Authors:** Sparsh Rastogi, Toan Nguyen, Chinmaya Panigrahy, Jatin Bedi, Flora D. Salim

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.AI, cs.ET | **Relevance:** ★★★★☆

**Why surfaced:** "egocentric video" in abstract; 2 distinct keyword hits; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.00920) | [PDF](https://arxiv.org/pdf/2612.00920) | [Project Page](https://sparshrastogi.github.io/RETAIN) | [Code](https://github.com/SparshRastogi/RETAIN)

<details>
<summary>Abstract</summary>

With the growing adoption of smart glasses, wearable cameras and embodied agents such as autonomous robots, an increasing amount of egocentric video is becoming available, powering applications such as lost-object retrieval, personalised assistance and robot navigation. Many of these applications rely on visual query localisation (VQL), which involves localising the most recent occurrence of a given object in previously observed video. However, existing VQL methods mostly operate offline, storing the entire recording and searching it for every query, which causes storage and latency to grow wi...

</details>

<details>
<summary>Share</summary>

```
RETAIN: Online Visual Query Localisation with Bounded Object-Level Memory

With the growing adoption of smart glasses, wearable cameras and embodied agents such as autonomous robots, an increasing amount of egocentric video is becoming available, powering applications such as lost-object ret...

arXiv: https://arxiv.org/abs/2612.00920
Project page: https://sparshrastogi.github.io/RETAIN
Code: https://github.com/SparshRastogi/RETAIN

#egocentric #robotlearning
```

</details>

---

### [DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data](https://arxiv.org/abs/2612.09718)

**Authors:** Ruowen Zhao, Rongxu Cui, Jingrui Pang, Zuyan Liu, Jiangfeng Liu et al. (12 authors)

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric human" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.09718) | [PDF](https://arxiv.org/pdf/2612.09718) | [Project Page](https://zhaorw02.github.io/DexWAM)

<details>
<summary>Abstract</summary>

Learning generalist dexterous policies requires large and diverse manipulation data, yet collecting real-robot demonstrations at scale remains expensive and difficult. In contrast, egocentric human demonstrations offer a scalable source of supervision, but are often noisy and suboptimal for dexterous robot learning. To address this issue, we develop an efficient data curation pipeline that transforms raw human data into high-quality dexterous manipulation demonstrations through filtering, retargeting, alignment and hierarchical language annotation. Building on this dataset, we present \textbf{...

</details>

<details>
<summary>Share</summary>

```
DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data

Learning generalist dexterous policies requires large and diverse manipulation data, yet collecting real-robot demonstrations at scale remains expensive and difficult.

arXiv: https://arxiv.org/abs/2612.09718
Project page: https://zhaorw02.github.io/DexWAM

#egocentric #robotlearning
```

</details>

---

### [RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos](https://arxiv.org/abs/2612.06297)

**Authors:** Mingfei Chen, Amrita Mazumdar, Elie Aljalbout, Alperen Degirmenci, Shengze Wang et al. (11 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric human" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06297) | [PDF](https://arxiv.org/pdf/2612.06297) | [Project Page](https://research.nvidia.com/labs/amri/projects/RoboLINE)

<details>
<summary>Abstract</summary>

For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they must be able to navigate safely in dynamic, multi-person environments and interact with people during an ongoing task. While existing works study social navigation or conversational interaction in isolation, we address both together and formulate this fundamental capability as interaction-aware navigation, pursuing a destination while orienting toward live speakers within a natural reaction window even when the speaker is independent of the destination. We present RoboLINE, th...

</details>

<details>
<summary>Share</summary>

```
RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos

For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they must be able to navigate safely in dynamic, multi-person environments and interact with people dur...

arXiv: https://arxiv.org/abs/2612.06297
Project page: https://research.nvidia.com/labs/amri/projects/RoboLINE

#egocentric #robotlearning
```

</details>

---

### [Ego Hands' Last Exam](https://arxiv.org/abs/2612.05796)

**Authors:** Hui En Pang, Fangzhou Hong, Hanfei Zhao, Xinhao Ji, Tianqi Liu et al. (10 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in abstract; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05796) | [PDF](https://arxiv.org/pdf/2612.05796) | [Project Page](https://ropedia.github.io/EHLE) | [Code](https://github.com/Ropedia/EHLE)

<details>
<summary>Abstract</summary>

Hand pose annotations are increasingly generated at scale for egocentric video datasets, yet their quality remains difficult to compare. Whole-video averages can obscure failures in challenging moments, while evaluations using ground-truth hand boxes bypass detection errors. We introduce Ego Hands' Last Exam (EHLE), a benchmark of 3,600 five-second stereo clips spanning 13 hard conditions, with clean and randomly sampled clips for comparison. Reference labels are established through human review and correction of model proposals in both views, with adjudication of disputed left-view hand label...

</details>

<details>
<summary>Share</summary>

```
Ego Hands' Last Exam

Hand pose annotations are increasingly generated at scale for egocentric video datasets, yet their quality remains difficult to compare.

arXiv: https://arxiv.org/abs/2612.05796
Project page: https://ropedia.github.io/EHLE
Code: https://github.com/Ropedia/EHLE

#egocentric #robotlearning
```

</details>

---

### [EgoWearGen: Egocentric Video Generation for Diverse Wearable Cameras from Third-Person Videos](https://arxiv.org/abs/2612.05088)

**Authors:** Gen Li, Jian Wang, Chengan He, Taein Kwon, Federica Bogo et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05088) | [PDF](https://arxiv.org/pdf/2612.05088) | [Project Page](https://egoweargen.github.io/)

<details>
<summary>Abstract</summary>

Egocentric video is valuable for training embodied agents, but collecting it at scale is expensive, and each recording is tied to a fixed camera placement. We present EgoWearGen, a framework that converts third-person videos into egocentric videos conditioned on explicit target camera poses, and we demonstrate it on six wearable camera placements across the head, face, chest, and wrists. We first estimate depth from the exocentric video and render the resulting point cloud from the target camera. This render provides camera motion and coarse scene layout, but under large viewpoint changes it i...

</details>

<details>
<summary>Share</summary>

```
EgoWearGen: Egocentric Video Generation for Diverse Wearable Cameras from Third-Person Videos

Egocentric video is valuable for training embodied agents, but collecting it at scale is expensive, and each recording is tied to a fixed camera placement.

arXiv: https://arxiv.org/abs/2612.05088
Project page: https://egoweargen.github.io/

#egocentric #robotlearning
```

</details>

---

### [EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.10702)

**Authors:** Ilyass Taouil, Jim Yun-Jin Li, Tuba Girgin, Angela Schoellig, Angela Dai et al. (6 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric human" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.10702) | [PDF](https://arxiv.org/pdf/2612.10702)

<details>
<summary>Abstract</summary>

Egocentric videos are a scalable source of everyday loco-manipulation demonstrations that anyone can record during daily life. Learning from them, however, requires reconstructing partially observed human-object interactions and adapting human motion to the robot's physical constraints. We present EMBODY, to our knowledge the first method to produce physically plausible, dexterous whole-body loco-manipulation of both rigid and articulated objects for a humanoid, learned from egocentric videos alone. From a single video, EMBODY reconstructs the person's motion, the objects, and their interactio...

</details>

<details>
<summary>Share</summary>

```
EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation

Egocentric videos are a scalable source of everyday loco-manipulation demonstrations that anyone can record during daily life.

arXiv: https://arxiv.org/abs/2612.10702

#egocentric #robotlearning
```

</details>

---

### [EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying](https://arxiv.org/abs/2612.04361)

**Authors:** Qixin Xiao, Zhengjie Xu, Ye Li, Haochen Liu, Stella X. Yu

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric perception" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04361) | [PDF](https://arxiv.org/pdf/2612.04361) | [Project Page](https://chloeqxq.github.io/egoco/)

<details>
<summary>Abstract</summary>

Two humanoids carrying a long object through unfamiliar rooms must navigate narrow passages, coordinate their motions, and maintain stable support. Existing methods typically rely on external tracking or prescribed motion guidance. We propose EgoCo, a hierarchical framework that organizes navigation and coordination around the shared object using onboard LiDAR, proprioception, and inter-robot communication. A situation-centric planner selects object waypoints from egocentric perception through privileged imitation and reinforcement learning, without requiring a prior map or route. For coordina...

</details>

<details>
<summary>Share</summary>

```
EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying

Two humanoids carrying a long object through unfamiliar rooms must navigate narrow passages, coordinate their motions, and maintain stable support.

arXiv: https://arxiv.org/abs/2612.04361
Project page: https://chloeqxq.github.io/egoco/

#egocentric #robotlearning
```

</details>

---

### [More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions](https://arxiv.org/abs/2612.05906)

**Authors:** Prajwal Gatti, Simon Jenni, Fabian Caba Heilbron, Dima Damen

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05906) | [PDF](https://arxiv.org/pdf/2612.05906) | [Project Page](https://prajwalgatti.github.io/manners/)

<details>
<summary>Abstract</summary>

Two people rarely perform the same action the same way. One may use a different grasp, hand, tool, or speed, yet reach the same outcome. We call these different ways of performing an action 'manners'. In contrast, current video generators often default to a single common manner when generating daily actions. We introduce manner-conditioned generation, the task of envisaging an action in a desired manner within a given scene. As manners are often hard to describe but easy to demonstrate, we specify each with a few reference videos showing it. To obtain these examples, we automatically discover...

</details>

<details>
<summary>Share</summary>

```
More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions

Two people rarely perform the same action the same way.

arXiv: https://arxiv.org/abs/2612.05906
Project page: https://prajwalgatti.github.io/manners/

#egocentric #robotlearning
```

</details>

---

### [RePin: Benchmarking Interaction-Grounded Object Memory in Egocentric Video](https://arxiv.org/abs/2612.01173)

**Authors:** Wenqi Jia, Junho Kim, James Matthew Rehg

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01173) | [PDF](https://arxiv.org/pdf/2612.01173) | [Project Page](https://vjwq.github.io/RePin)

<details>
<summary>Abstract</summary>

We introduce RePin, a benchmark for interaction-grounded object memory in egocentric video. Its three connected tasks (Instance Identification, Place Tracking, and Direction Estimation) link a past use event to a specific instance among similar objects, its latest resting place, and that place's direction from the current view. The target object is out of view for place and direction queries. Matched questions about the same object support controlled reference and evidence comparisons, measure joint correctness across tasks, and test whether answers update after the object moves. Built on HD-E...

</details>

<details>
<summary>Share</summary>

```
RePin: Benchmarking Interaction-Grounded Object Memory in Egocentric Video

We introduce RePin, a benchmark for interaction-grounded object memory in egocentric video.

arXiv: https://arxiv.org/abs/2612.01173
Project page: https://vjwq.github.io/RePin

#egocentric #robotlearning
```

</details>

---

### [TouchWAM: Unification Unlocks Scale for Tactile Dexterous World Action Models](https://arxiv.org/abs/2612.09653)

**Authors:** Jianyi Zhou, Yunhao Li, Jiangbo Pei, Feiyang Hong, Maosheng Sun et al. (16 authors)

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric human" in abstract; 2 distinct keyword hits; posted in last 2 days

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.09653) | [PDF](https://arxiv.org/pdf/2612.09653)

<details>
<summary>Abstract</summary>

Large language and multimodal foundation models have achieved broad generalization by scaling on abundant internet data in unified formats, motivating similar efforts in robotic manipulation. Scaling tactile dexterous manipulation, however, faces a compounded bottleneck: real-robot dexterous and tactile data are costly and scarce, while existing datasets are fragmented across robot embodiments, multi-fingered hands and incompatible tactile sensors. We introduce TouchWAM, a predictive-and-reactive tactile dexterous world action model built on unified cross-embodiment protocols and visual tactil...

</details>

<details>
<summary>Share</summary>

```
TouchWAM: Unification Unlocks Scale for Tactile Dexterous World Action Models

Large language and multimodal foundation models have achieved broad generalization by scaling on abundant internet data in unified formats, motivating similar efforts in robotic manipulation.

arXiv: https://arxiv.org/abs/2612.09653

#egocentric #robotlearning
```

</details>

---

### [Did It Actually Happen? Benchmarking Hallucinations in Instruction-Guided Procedural Video Understanding](https://arxiv.org/abs/2612.04816)

**Authors:** Zhihang Chen, Di Wen, Wenhao Guo, Haiwen Sun, Fei Teng et al. (16 authors)

**Published:** 2026-12-03 (updated 2026-12-04) | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04816) | [PDF](https://arxiv.org/pdf/2612.04816) | [Code](https://github.com/chen-psi/EgoProof)

<details>
<summary>Abstract</summary>

Multimodal large language models (MLLMs) are increasingly used to understand procedural activities from egocentric videos, often with the help of textual instructions. However, textual instructions may differ from what actually happens in the video, leading models to make claims that are not supported by visual evidence. Moreover, a correct final answer does not necessarily mean that the model has correctly understood the underlying actions. In this paper, we introduce EgoProof, a benchmark designed to investigate these failures in procedural video understanding. EgoProof contains 5,010 multip...

</details>

<details>
<summary>Share</summary>

```
Did It Actually Happen? Benchmarking Hallucinations in Instruction-Guided Procedural Video Understanding

Multimodal large language models (MLLMs) are increasingly used to understand procedural activities from egocentric videos, often with the help of textual instructions.

arXiv: https://arxiv.org/abs/2612.04816
Code: https://github.com/chen-psi/EgoProof

#egocentric #robotlearning
```

</details>

---

### [EgoArt: Learning 3D Articulation Affordances from Egocentric Human Interaction Videos](https://arxiv.org/abs/2612.04728)

**Authors:** Andrew Sangwoo Ye, Jiaqi Chen, Marc Pollefeys, Taein Kwon

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric human" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.04728) | [PDF](https://arxiv.org/pdf/2612.04728)

<details>
<summary>Abstract</summary>

Manipulating articulated objects requires identifying the relevant part and predicting how it can move. We present EgoArt, an instruction-conditioned model that grounds the task-relevant part from a single RGB image and predicts its 3D articulation affordance, including the mask, interaction point, motion type, axis, hinge, and motion extent. These predictions directly define a 3D interaction trajectory. To reduce reliance on limited 3D annotations, we bridge 2D human hand trajectories and 3D articulation through an analytic trajectory generator, allowing egocentric videos without 3D labels to...

</details>

<details>
<summary>Share</summary>

```
EgoArt: Learning 3D Articulation Affordances from Egocentric Human Interaction Videos

Manipulating articulated objects requires identifying the relevant part and predicting how it can move.

arXiv: https://arxiv.org/abs/2612.04728

#egocentric #robotlearning
```

</details>

---

### [RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos](https://arxiv.org/abs/2612.03019)

**Authors:** Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller et al. (9 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Also relevant to:** World Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03019) | [PDF](https://arxiv.org/pdf/2612.03019) | [Project Page](https://jiayi-wu-leo.github.io/robotzero/)

<details>
<summary>Abstract</summary>

Robot world models often rely on embodiment-specific action interfaces and robot interaction data, so they transfer poorly across embodiments. Human egocentric videos often capture more diverse, flexible, and natural interactions than robot manipulation videos collected in controlled environments, and may therefore provide a particularly effective source of experience for world modeling. The key challenge is to bridge embodiments through a shared representation. A human is one embodiment among many. If observations, actions, and contact share one representation across bodies, human interaction...

</details>

<details>
<summary>Share</summary>

```
RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos

Robot world models often rely on embodiment-specific action interfaces and robot interaction data, so they transfer poorly across embodiments.

arXiv: https://arxiv.org/abs/2612.03019
Project page: https://jiayi-wu-leo.github.io/robotzero/

#egocentric #robotlearning
```

</details>

---

### [EgoWAVE: Eye and Head Motion Decide When and Where to Encode for Efficient Egocentric Video Understanding on AR Glasses](https://arxiv.org/abs/2612.10018)

**Authors:** Shubham Ojha, Satyapragnya Kar, Julia Gontijo Lopes, Xintong He, Sai Qian Zhang

**Published:** 2026-12-06 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.10018) | [PDF](https://arxiv.org/pdf/2612.10018)

<details>
<summary>Abstract</summary>

AR glasses are emerging as always-on personal assistants that see the world from their wearer's eyes and answer questions about everyday life. Answering such questions requires a vision-language model (VLM) to reason over long egocentric videos, but encoding every frame at full resolution produces more visual tokens than an always-on headset can process within its memory, latency and power budget. Most existing methods compress visual tokens only after the vision encoder has processed every frame. As a result, an always-on AR headset still pays the full cost of encoding its video stream. To ad...

</details>

<details>
<summary>Share</summary>

```
EgoWAVE: Eye and Head Motion Decide When and Where to Encode for Efficient Egocentric Video Understanding on AR Glasses

AR glasses are emerging as always-on personal assistants that see the world from their wearer's eyes and answer questions about everyday life.

arXiv: https://arxiv.org/abs/2612.10018

#egocentric #robotlearning
```

</details>

---

### [EgoNavFlow: Generative Egocentric Forecasting for Indoor Wayfinding](https://arxiv.org/abs/2612.07645)

**Authors:** Lin Che, Ming Yan, Elina Scheiring, Yiwei Wang, Konrad Schindler et al. (8 authors)

**Published:** 2026-12-04 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "first-person video" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.07645) | [PDF](https://arxiv.org/pdf/2612.07645) | [Project Page](https://lin102.github.io/egonavflow/)

<details>
<summary>Abstract</summary>

Anticipating human movement from first-person observations can support navigation assistance, augmented reality, and human-robot interaction. During wayfinding, different task goals and environments can lead to varied search strategies and multiple plausible future movements. However, many existing forecasting schemes predict only a single future. We propose EgoNavFlow, which fuses first-person video, eye gaze, and past head poses into multimodal context and uses conditional flow matching to model a distribution over future sequences of head poses. To address the scarcity of data for wayfindin...

</details>

<details>
<summary>Share</summary>

```
EgoNavFlow: Generative Egocentric Forecasting for Indoor Wayfinding

Anticipating human movement from first-person observations can support navigation assistance, augmented reality, and human-robot interaction.

arXiv: https://arxiv.org/abs/2612.07645
Project page: https://lin102.github.io/egonavflow/

#egocentric #robotlearning
```

</details>

---

### [SayCan+: Equip Your Buddy Assistant with Human Commonsense and Social Knowledge](https://arxiv.org/abs/2612.05391)

**Authors:** Zhiming Zhang, Juntao Liang, Wei Chen, Yuhe Tian, Junbin Xiao

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05391) | [PDF](https://arxiv.org/pdf/2612.05391) | [Code](https://github.com/Gaoxing-art/SayCan-Plus-Release)

<details>
<summary>Abstract</summary>

Multimodal large language models hold the promise of becoming everyday companions that help people act in the physical world. Fulfilling this promise requires human commonsense and social knowledge: an object that fits a need may still require preparation, be occupied by someone else, or no longer be available. Such judgments depend on both the present scene and what happened before. We introduce IntentVideo, a human-annotated benchmark for state-aware visual intention grounding, comprising 3,916 queries across 832 egocentric video tasks. Models must interpret implicit intentions, assess wheth...

</details>

<details>
<summary>Share</summary>

```
SayCan+: Equip Your Buddy Assistant with Human Commonsense and Social Knowledge

Multimodal large language models hold the promise of becoming everyday companions that help people act in the physical world.

arXiv: https://arxiv.org/abs/2612.05391
Code: https://github.com/Gaoxing-art/SayCan-Plus-Release

#egocentric #robotlearning
```

</details>

---

### [FoundationFlow: Simple, Direct, and Zero-Shot Scene Flow Estimation](https://arxiv.org/abs/2612.02196)

**Authors:** Tianwei Shen, Aleksandr Efitorov, Zixi Liu, Daniel Zou, Soha Pouya et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.02196) | [PDF](https://arxiv.org/pdf/2612.02196) | [Project Page](https://nvidia-isaac.github.io/FoundationFlow/)

<details>
<summary>Abstract</summary>

Scene flow for embodied systems has to be precise, metric, and generalizable. Currently, no method achieves all three. We present FoundationFlow, a scene-flow model that, trained only on simulated data, performs strongly on out-of-distribution (OOD) benchmarks it was never trained on. To achieve this, we build the recurrent coarse-to-fine refinement over correlation volumes on top of frozen vision foundation models. To close the data gap in the missing regimes, we create the FoundationFlow Synthetic Dataset (FFSD), which covers robot manipulation and moving people. Together, this model and dat...

</details>

<details>
<summary>Share</summary>

```
FoundationFlow: Simple, Direct, and Zero-Shot Scene Flow Estimation

Scene flow for embodied systems has to be precise, metric, and generalizable.

arXiv: https://arxiv.org/abs/2612.02196
Project page: https://nvidia-isaac.github.io/FoundationFlow/

#egocentric #robotlearning
```

</details>

---

### [GROW: A Diagnostic Egocentric VideoQA Benchmark for Orchard Decision Reasoning](https://arxiv.org/abs/2612.00853)

**Authors:** Risa Shinoda, Wei Guo, Masashi Hatano, Kuniaki Saito, Siyao Chen et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.00853) | [PDF](https://arxiv.org/pdf/2612.00853) | [Project Page](https://dahlian00.github.io/GROWPage/)

<details>
<summary>Abstract</summary>

Agricultural decision making requires workers to combine fine-grained visual observations with specialized cultivation knowledge. Understanding the reasoning behind such decisions is essential for developing intelligent agricultural systems, yet remains largely unexplored in real-world agricultural operations. In this work, we introduce GROW (Grounded Reasoning in Orchard Work), a diagnostic egocentric VideoQA benchmark for understanding agricultural decisions in real-world orchard operations and, to our knowledge, the first agricultural video QA dataset. Our dataset comprises three question t...

</details>

<details>
<summary>Share</summary>

```
GROW: A Diagnostic Egocentric VideoQA Benchmark for Orchard Decision Reasoning

Agricultural decision making requires workers to combine fine-grained visual observations with specialized cultivation knowledge.

arXiv: https://arxiv.org/abs/2612.00853
Project page: https://dahlian00.github.io/GROWPage/

#egocentric #robotlearning
```

</details>

---

### [Control-centric Representation Learning using Action-free Datasets with Distinct Policies](https://arxiv.org/abs/2612.09957)

**Authors:** Max Rudolph, Rohan Patel, Alexander Levine, Peter Stone, Amy Zhang

**Published:** 2026-12-06 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.09957) | [PDF](https://arxiv.org/pdf/2612.09957)

<details>
<summary>Abstract</summary>

Action- and reward-free data are available in settings such as robot manipulation, video game play, and human egocentric recordings. Prior work uses these data to learn visual representations for downstream control with limited action-labeled data. However, time-correlated visual distractions can degrade the representations learned by these methods. Critically, in many common visual control tasks, a naive encoder cannot distinguish noise from controllable features, leading to poor generalization. In this work, we consider action-free trajectories grouped by known data-collection policy within...

</details>

<details>
<summary>Share</summary>

```
Control-centric Representation Learning using Action-free Datasets with Distinct Policies

Action- and reward-free data are available in settings such as robot manipulation, video game play, and human egocentric recordings.

arXiv: https://arxiv.org/abs/2612.09957

#egocentric #robotlearning
```

</details>

---

### [EgoMax3D: Evidence-Guided Correction of High-Uncertainty Joints for Egocentric Full-Body 3D Reconstruction](https://arxiv.org/abs/2612.09386)

**Authors:** Lu Dong, Junwen Wang, Ling Bao, Qingya Zhao, Xiao Wang et al. (9 authors)

**Published:** 2026-12-06 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric dataset" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.09386) | [PDF](https://arxiv.org/pdf/2612.09386)

<details>
<summary>Abstract</summary>

Egocentric full-body 3D reconstruction from head-mounted multi-view fisheye cameras is key to scalable robot learning from human demonstrations, yet remains challenging due to severe self-occlusion, strong foreshortening, and existing datasets dominated by standing and walking, which leave rare postures under-represented. Prior methods either regress the pose and never revisit its errors, or release uncertain joints to a motion prior that makes them plausible but not necessarily correct. We propose EgoMax3D, a coarse-to-fine framework that repairs a regressed pose with independent evidence, co...

</details>

<details>
<summary>Share</summary>

```
EgoMax3D: Evidence-Guided Correction of High-Uncertainty Joints for Egocentric Full-Body 3D Reconstruction

Egocentric full-body 3D reconstruction from head-mounted multi-view fisheye cameras is key to scalable robot learning from human demonstrations, yet remains challenging due to severe self-occlusion, strong foreshorten...

arXiv: https://arxiv.org/abs/2612.09386

#egocentric #robotlearning
```

</details>

---

### [REMAIN: Remembering Past the Context in Streaming Egocentric Video](https://arxiv.org/abs/2612.05562)

**Authors:** An-Kai Chen, Yi-Chun Chang, Cheng-Han Chiang, Chi-Wei Lee, Wingwa Fu et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** eess.IV, cs.CV, cs.IR | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.05562) | [PDF](https://arxiv.org/pdf/2612.05562)

<details>
<summary>Abstract</summary>

Streaming video understanding faces a fundamental trade-off between memory efficiency and long-horizon retention. Existing streaming models discard or compress distant history, losing context from hours earlier, whereas long-video memory systems preserve it by captioning every clip with a generative model regardless of query demand. We introduce REMAIN, which pairs a local streaming window with a caption-free long-term memory. Instead of captions, REMAIN indexes past clips by two complementary keys, speech and frames, and reads the retrieved clips with the current window in one model call. By...

</details>

<details>
<summary>Share</summary>

```
REMAIN: Remembering Past the Context in Streaming Egocentric Video

Streaming video understanding faces a fundamental trade-off between memory efficiency and long-horizon retention.

arXiv: https://arxiv.org/abs/2612.05562

#egocentric #robotlearning
```

</details>

---

### [EgoPVA: When and Where Must We Look? Benchmarking Precise Visual Attention on Egocentric AI Glasses](https://arxiv.org/abs/2612.04747)

**Authors:** Yuhong Zhang, Ye Tian, Guanhua Chen, Anthony L. Hu, Tiantian Xie et al. (15 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.AI, cs.HC | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.04747) | [PDF](https://arxiv.org/pdf/2612.04747)

<details>
<summary>Abstract</summary>

Many everyday actions, such as inserting a key or threading a needle, succeed only if the wearer looks closely at one small target at the right moment. Existing egocentric datasets annotate actions, gaze, and intent, but none marks when and where such close looking is needed. We call these moments precise visual attention (PVA) events. EgoPVA contains 220 recordings (23.9 h): our own recordings of scripted tasks in four scenes (an office, an electrical engineering bench, a biochemistry wet lab, and a gym) and annotated recordings from Aria Everyday Activities (AEA). Each recording has synchron...

</details>

<details>
<summary>Share</summary>

```
EgoPVA: When and Where Must We Look? Benchmarking Precise Visual Attention on Egocentric AI Glasses

Many everyday actions, such as inserting a key or threading a needle, succeed only if the wearer looks closely at one small target at the right moment.

arXiv: https://arxiv.org/abs/2612.04747

#egocentric #robotlearning
```

</details>

---

### [Vistral: Streaming Egocentric Video Generation Grounded in Exocentric 3D](https://arxiv.org/abs/2612.03175)

**Authors:** Yunyi Chen, Yang Gao, Wuyang Li, Yu-Cheng Chou, Xingrui Wang et al. (9 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.03175) | [PDF](https://arxiv.org/pdf/2612.03175)

<details>
<summary>Abstract</summary>

Video generation models often synthesize visually plausible yet scene-inconsistent content, hallucinating unobserved regions from learned priors. Over long autoregressive roll-outs, these hallucinations compound and cause the generated video to drift away from the actual environment. A simultaneous third-person exocentric video provides an independent observation of the physical scene that can ground first-person egocentric generation in reality. However, bridging the extreme viewpoint gap between third- and first-person cameras while maintaining this grounding over long horizons remains chall...

</details>

<details>
<summary>Share</summary>

```
Vistral: Streaming Egocentric Video Generation Grounded in Exocentric 3D

Video generation models often synthesize visually plausible yet scene-inconsistent content, hallucinating unobserved regions from learned priors.

arXiv: https://arxiv.org/abs/2612.03175

#egocentric #robotlearning
```

</details>

---

### [Adaptive Query-Conditional Fusion for Egocentric Natural Language Query Grounding](https://arxiv.org/abs/2612.03792)

**Authors:** Enmin Zhong, Carlos R. del-Blanco, Fernando Jaureguizar, Narciso García

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "first-person video" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03792) | [PDF](https://arxiv.org/pdf/2612.03792)

<details>
<summary>Abstract</summary>

Egocentric Natural Language Query (NLQ) grounding aims to localize, within a long first-person video, the temporal interval that answers a free-form text query. Not all queries rely on the same visual evidence: a manipulation query is answered by hand kinematics, a social query by appearance, and a localization query by scene context. Existing systems, however, fuse auxiliary modalities uniformly across all query types and ignore the semantic structure that the queries themselves encode. We argue that fusion should instead be conditioned on the query, so that each evidence source contributes o...

</details>

<details>
<summary>Share</summary>

```
Adaptive Query-Conditional Fusion for Egocentric Natural Language Query Grounding

Egocentric Natural Language Query (NLQ) grounding aims to localize, within a long first-person video, the temporal interval that answers a free-form text query.

arXiv: https://arxiv.org/abs/2612.03792

#egocentric #robotlearning
```

</details>

---

### [Alignment-Gated Cross-View Learning for Reference-Guided Skill Assessment](https://arxiv.org/abs/2612.03213)

**Authors:** Kanglei Zhou, Weiyi Dong, Chen Xie, Liyuan Wang

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "EgoExo" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03213) | [PDF](https://arxiv.org/pdf/2612.03213)

<details>
<summary>Abstract</summary>

Reference-guided skill assessment compares learner executions with expert demonstrations to provide feedback for embodied systems. Existing methods lack explicit stage-level correspondence across the ego-exo viewpoint gap. Our empirical analysis links prediction errors to temporal and viewpoint mismatches, suggesting reliance on timing or camera artifacts. We propose Follow the Pro (FtP), a feature-level framework coupling procedural alignment with alignment-gated cross-view learning. Assuming coarse stage progression despite variations in execution pace, FtP discovers latent stages from exoce...

</details>

<details>
<summary>Share</summary>

```
Alignment-Gated Cross-View Learning for Reference-Guided Skill Assessment

Reference-guided skill assessment compares learner executions with expert demonstrations to provide feedback for embodied systems.

arXiv: https://arxiv.org/abs/2612.03213

#egocentric #robotlearning
```

</details>

---

### [TeamEgoWAM: A Joint World-Action Model for Egocentric Teams](https://arxiv.org/abs/2612.08637)

**Authors:** Junjue Liao, Jiuming Liu, Myron Mo, Yuhu Guo, Lu Chen et al. (7 authors)

**Published:** 2026-12-05 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.08637) | [PDF](https://arxiv.org/pdf/2612.08637)

<details>
<summary>Abstract</summary>

Humans achieve coordinated group behavior by anticipating mutual movements and visual changes. However, developing a shared world action model with multi-agent perception and interaction remains an open problem. To this end, we propose TeamEgoWAM, a multi-agent egocentric world action model which jointly forecasts the 3D action of a variable number of people and corresponding future egocentric representations. A unified predictor is shared across all views, where each view reads its own observations together with the action histories of all agents to forecast the future world states and action...

</details>

<details>
<summary>Share</summary>

```
TeamEgoWAM: A Joint World-Action Model for Egocentric Teams

Humans achieve coordinated group behavior by anticipating mutual movements and visual changes.

arXiv: https://arxiv.org/abs/2612.08637

#egocentric #robotlearning
```

</details>

---

### [STIER: Stereo-Anchored, Identity-Aware Metric 4D Hand Egocentric Reconstruction for Robot Learning](https://arxiv.org/abs/2612.07222)

**Authors:** Yuanfan Xu, Zhehao Xu, Shurui Zheng, Chendianer Feng, Jiesen Zhao et al. (8 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO, cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric video" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.07222) | [PDF](https://arxiv.org/pdf/2612.07222)

<details>
<summary>Abstract</summary>

Scaling robot learning requires diverse demonstrations with reliable action supervision, yet teleoperation remains costly. Egocentric videos offer a scalable source of experience, but their use requires accurate hand-motion annotations. Monocular recovery is ambiguous in absolute hand scale and depth, which are important for spatially grounded robot manipulation. Calibrated stereo views provide geometric constraints. A unified framework must also maintain wearer-hand association across views and time while supporting different devices. We present STIER, an offline pipeline that uses a fine-tun...

</details>

<details>
<summary>Share</summary>

```
STIER: Stereo-Anchored, Identity-Aware Metric 4D Hand Egocentric Reconstruction for Robot Learning

Scaling robot learning requires diverse demonstrations with reliable action supervision, yet teleoperation remains costly.

arXiv: https://arxiv.org/abs/2612.07222

#egocentric #robotlearning
```

</details>

---

### [CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation](https://arxiv.org/abs/2612.06923)

**Authors:** Zhixing Zhang, Yinhuai Wang, Zixuan Zhuang, Yansong Zhang, Qihan Zhao et al. (8 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric perception" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.06923) | [PDF](https://arxiv.org/pdf/2612.06923)

<details>
<summary>Abstract</summary>

Agile whole-body loco-manipulation requires a humanoid robot to use egocentric perception to time contact with objects while maintaining balance. Existing approaches often learn complete pixel-to-action policies through computationally expensive visual reinforcement learning or policy distillation, or compress visual feedback into low-frequency motion commands that may respond slowly during dynamic interactions. To address these limitations, we present CURRY: a vision-Conditioned residUal leaRning fRamework for agile whole-bodY loco-manipulation. It preserves a stable proprioceptive base polic...

</details>

<details>
<summary>Share</summary>

```
CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation

Agile whole-body loco-manipulation requires a humanoid robot to use egocentric perception to time contact with objects while maintaining balance.

arXiv: https://arxiv.org/abs/2612.06923

#egocentric #robotlearning
```

</details>

---

### [Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation](https://arxiv.org/abs/2612.05977)

**Authors:** Yingnan Guo, Jintao Kong, Zedong Chu, Minghua Luo, Zhicheng Liu et al. (10 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric video" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.05977) | [PDF](https://arxiv.org/pdf/2612.05977)

<details>
<summary>Abstract</summary>

World action models (WAMs) jointly generate future observations and actions, yet individually plausible outputs may not describe the same physical transition. Existing consistency objectives mainly compare predicted transitions with externally specified or executed actions, leaving mismatches within freely generated visual--action pairs without a direct training objective. We call this the Visual--Action Consistency Gap (VACG) and introduce NaviX-WAM, a navigation WAM that learns within-sample consistency during pre-training and reinforcement-learning post-training. NaviX-WAM represents visual...

</details>

<details>
<summary>Share</summary>

```
Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation

World action models (WAMs) jointly generate future observations and actions, yet individually plausible outputs may not describe the same physical transition.

arXiv: https://arxiv.org/abs/2612.05977

#egocentric #robotlearning
```

</details>

---

### [TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing](https://arxiv.org/abs/2612.04906)

**Authors:** Baojun Guo, Yingtian Xu, Yi Liu, Liangsong Lu, Qing Zhu et al. (9 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric data" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.04906) | [PDF](https://arxiv.org/pdf/2612.04906)

<details>
<summary>Abstract</summary>

Egocentric (EGO) data play a critical role in training robot foundation models. High-quality egocentric data for embodied foundation models can be substantially more useful when paired with accurate hand pose and contact information; such information is currently acquired primarily using sensing gloves. However, sensing gloves alter the visual appearance of the hand, degrading the performance of hand trackers designed for bare hands and thereby reducing hand-tracking accuracy. We present TachinPose-VET, an egocentric 3D hand tracking framework that fuses stereo vision with wrist-local electrom...

</details>

<details>
<summary>Share</summary>

```
TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing

Egocentric (EGO) data play a critical role in training robot foundation models.

arXiv: https://arxiv.org/abs/2612.04906

#egocentric #robotlearning
```

</details>

---

### [RIVEN: Reaction Intent Vector and Evidence Network for Egocentric Reaction Motion Generation](https://arxiv.org/abs/2612.02003)

**Authors:** Wenshuo Chen, Kan Cheng, Zhenhao Wang, Junze Zhu, Shaofeng Liang et al. (9 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "first-person video" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.02003) | [PDF](https://arxiv.org/pdf/2612.02003)

<details>
<summary>Abstract</summary>

Egocentric reaction motion generation requires predicting how a camera wearer may physically respond to an observed event, rather than recognizing the event or synthesizing motion from an explicit action description. We study this task with real first-person videos that end before the reaction begins. Given such a clip and a fixed, sample-independent instruction, the goal is to generate a plausible 3D whole-body reaction for the wearer. Existing datasets provide incomplete supervision: egocentric benchmarks focus on action labels, text-to-motion assumes the action is given, and reaction datase...

</details>

<details>
<summary>Share</summary>

```
RIVEN: Reaction Intent Vector and Evidence Network for Egocentric Reaction Motion Generation

Egocentric reaction motion generation requires predicting how a camera wearer may physically respond to an observed event, rather than recognizing the event or synthesizing motion from an explicit action description.

arXiv: https://arxiv.org/abs/2612.02003

#egocentric #robotlearning
```

</details>

---

### [Tracking-by-text: Supplementing Appearance-based Object Trackers with Textual Memory](https://arxiv.org/abs/2612.07918)

**Authors:** Aarush Umap, Bharath Hariharan

**Published:** 2026-12-04 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric video" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.07918) | [PDF](https://arxiv.org/pdf/2612.07918)

<details>
<summary>Abstract</summary>

Tracking objects in egocentric video provides rich information for downstream tasks like studying human behavior and training autonomous agents, however, the setting proves difficult for current appearance-based trackers. Existing methods focus on maintaining rich, high-dimensional short term memory to track appearance and spatial continuity. As such these methods underperform when scenes rapidly change in the face of sudden camera motion, motion blur, or occlusion. In this paper, we introduce a simple pipeline for object tracking that builds cheap, long-term memory by way of language that we...

</details>

<details>
<summary>Share</summary>

```
Tracking-by-text: Supplementing Appearance-based Object Trackers with Textual Memory

Tracking objects in egocentric video provides rich information for downstream tasks like studying human behavior and training autonomous agents, however, the setting proves difficult for current appearance-based track...

arXiv: https://arxiv.org/abs/2612.07918

#egocentric #robotlearning
```

</details>

---

### [BLIP-Live-Jev: Learning Jev-Style Response Decision Controller for Proactive Streaming Video Assistance](https://arxiv.org/abs/2612.07612)

**Authors:** Kanchana Ranasinghe, Artemis Panagopoulou, Wenting Zhao, Shelby Heinecke, Huan Wang et al. (7 authors)

**Published:** 2026-12-04 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric video" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.07612) | [PDF](https://arxiv.org/pdf/2612.07612)

<details>
<summary>Abstract</summary>

Proactive streaming video assistants must repeatedly decide when to speak, while avoiding premature, repetitive, or incorrect statements. Continuous monitoring is essential, but useful responses are sparse. We present BLIP-Live-Jev, a framework that separates a dedicated Jev-style response controller from a response generation model. Formulating response decisions as an LLM-based classification task combines the strengths of pretrained VLMs with the inference efficiency gained by avoiding iterative generation. We first construct a training pipeline with supervised tuning followed by RL tuning,...

</details>

<details>
<summary>Share</summary>

```
BLIP-Live-Jev: Learning Jev-Style Response Decision Controller for Proactive Streaming Video Assistance

Proactive streaming video assistants must repeatedly decide when to speak, while avoiding premature, repetitive, or incorrect statements.

arXiv: https://arxiv.org/abs/2612.07612

#egocentric #robotlearning
```

</details>

---

### [T4D: Comprehending the Dynamic World with MLLMs](https://arxiv.org/abs/2612.07012)

**Authors:** Yidan Zhang, Zeyu Jin, Ruiyang Wu, Mutian Xu, Anran Lin et al. (8 authors)

**Published:** 2026-12-04 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric video" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.07012) | [PDF](https://arxiv.org/pdf/2612.07012)

<details>
<summary>Abstract</summary>

Multimodal large language models (MLLMs) have made rapid progress on 3D spatial reasoning, yet their understanding of dynamic scenes remains limited. Real scenes evolve, and understanding them requires reasoning jointly over space and time, which we call 4D spatial reasoning. Existing benchmarks cover important parts of this problem, but a systematic evaluation of dynamic spatial intelligence, including paired egocentric-allocentric transformation, remains limited. We present T4D, a systematic study of dynamic spatial intelligence. Building on prior work in spatial intelligence, we organize dy...

</details>

<details>
<summary>Share</summary>

```
T4D: Comprehending the Dynamic World with MLLMs

Multimodal large language models (MLLMs) have made rapid progress on 3D spatial reasoning, yet their understanding of dynamic scenes remains limited.

arXiv: https://arxiv.org/abs/2612.07012

#egocentric #robotlearning
```

</details>

---

### [Clay4D: A Video Dataset of Whole-Body and Hand Interactions with Deforming Clay](https://arxiv.org/abs/2612.06274)

**Authors:** Zhewen Zheng, Simon Minami, Jyun-Ting Song, Nicolás Ugrinovic, Dina El-Zanfaly et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "Ego-Exo" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.06274) | [PDF](https://arxiv.org/pdf/2612.06274)

<details>
<summary>Abstract</summary>

Reconstructing pottery making requires tracking the potter's whole-body and hand movements alongside the changing shape of the clay. This is challenging because the hands occlude the very regions of clay being deformed, while the clay's continuous deformation makes it difficult to attach markers that remain fixed relative to the material without interfering with the shaping process. Developing and evaluating reconstruction methods therefore requires data that jointly capture body motion, detailed hand movements, and evolving clay geometry, which no existing dataset provides. To address this ga...

</details>

<details>
<summary>Share</summary>

```
Clay4D: A Video Dataset of Whole-Body and Hand Interactions with Deforming Clay

Reconstructing pottery making requires tracking the potter's whole-body and hand movements alongside the changing shape of the clay.

arXiv: https://arxiv.org/abs/2612.06274

#egocentric #robotlearning
```

</details>

---

### [GazeAhead: Future Gaze Anticipation in Driving Scenes](https://arxiv.org/abs/2612.04146)

**Authors:** Dionysios Kritharoulas, Arkady Zgonnikov, Ville Kyrki, Farzeen Munir

**Published:** 2026-12-02 (updated 2026-12-03) | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric video" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.04146) | [PDF](https://arxiv.org/pdf/2612.04146)

<details>
<summary>Abstract</summary>

Driver gaze models can provide cues about which parts of a driving scene are relevant to the ongoing task by estimating where drivers direct their visual attention. Recent work has made substantial progress in estimating gaze within observed scenes, while anticipating future driver attention from observed video remains comparatively underexplored. Such anticipation could provide driver-assistance systems with an earlier indication of scene regions that may become relevant before the driver attends to them. To address this gap, we propose GazeAhead, a multi-horizon model that predicts future sp...

</details>

<details>
<summary>Share</summary>

```
GazeAhead: Future Gaze Anticipation in Driving Scenes

Driver gaze models can provide cues about which parts of a driving scene are relevant to the ongoing task by estimating where drivers direct their visual attention.

arXiv: https://arxiv.org/abs/2612.04146

#egocentric #robotlearning
```

</details>

---

### [EgoSOS: Benchmarking Streaming Off-Screen Sound Understanding for Proactive Egocentric Assistants](https://arxiv.org/abs/2612.01461)

**Authors:** Chaeyoung Jung, Juil Koo, Kim Jun-Seong, Teja Gollapudi, Siddhant Arora et al. (15 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "Ego4D" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.01461) | [PDF](https://arxiv.org/pdf/2612.01461)

<details>
<summary>Abstract</summary>

Omni-modal LLMs perceive streaming video and audio, making them natural candidates for proactive egocentric assistants that speak up without being asked. In egocentric streams, the sounds of objects outside the wearer's view often change, such as a microwave beeping once heating is done, and a wearer busy with another task may miss these changes. To alert the wearer to such changes, an assistant must perceive off-screen sounds and use this perception to decide when to speak up, staying silent for changes the wearer likely already knows about, such as those in view or made by the wearer. Howeve...

</details>

<details>
<summary>Share</summary>

```
EgoSOS: Benchmarking Streaming Off-Screen Sound Understanding for Proactive Egocentric Assistants

Omni-modal LLMs perceive streaming video and audio, making them natural candidates for proactive egocentric assistants that speak up without being asked.

arXiv: https://arxiv.org/abs/2612.01461

#egocentric #robotlearning
```

</details>

---

### [Fit-o3: Spatio-Temporally Grounded Action Quality Assessment in Fitness Videos](https://arxiv.org/abs/2612.01826)

**Authors:** Ruxiang Duan, Yi Sun, Xiaoye Liang, Yiming Huang, Yiheng Zhu et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "EgoExo" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.01826) | [PDF](https://arxiv.org/pdf/2612.01826)

<details>
<summary>Abstract</summary>

Execution errors in fitness videos often involve subtle deviations in posture or joint coordination at specific phases of a movement. Existing action quality assessment (AQA) methods mainly provide holistic scores or textual feedback, with limited visual evidence of when and where errors occur. Linking corrections to this evidence helps learners review the affected movement and make targeted adjustments on their next attempt. Conventional video grounding uses a language query to specify the event to localize. We therefore introduce Spatio-Temporal Grounded Action Quality Assessment (STG-AQA),...

</details>

<details>
<summary>Share</summary>

```
Fit-o3: Spatio-Temporally Grounded Action Quality Assessment in Fitness Videos

Execution errors in fitness videos often involve subtle deviations in posture or joint coordination at specific phases of a movement.

arXiv: https://arxiv.org/abs/2612.01826

#egocentric #robotlearning
```

</details>

---

### [MEANDER: Diagnosing and Bridging the Motion-Geometry Gap in Vision-Language Models](https://arxiv.org/abs/2612.02737)

**Authors:** Raphi Kang, Junhwa Hur, Maks Ovsjanikov, Pietro Perona, Deqing Sun et al. (7 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "Ego-Exo" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.02737) | [PDF](https://arxiv.org/pdf/2612.02737)

<details>
<summary>Abstract</summary>

Can vision-language models (VLMs) reason about 3D motion trajectories across viewpoints, or do they mainly rely on 2D image-plane cues and appearance shortcuts? To investigate this motion-geometry gap, we introduce MEANDER (Motion Equivalence under Appearance, Novel-view, Domain, Ego/exo, and Rendering shifts), a scalable pipeline rendering human trajectories from synchronized third-person, egocentric, and moving cameras across distinct environments. We construct MEANDER-bench (12K QA pairs across synthetic videos and real Ego-Exo4D videos) and MEANDER-data (120K labeled videos). Evaluating 19...

</details>

<details>
<summary>Share</summary>

```
MEANDER: Diagnosing and Bridging the Motion-Geometry Gap in Vision-Language Models

Can vision-language models (VLMs) reason about 3D motion trajectories across viewpoints, or do they mainly rely on 2D image-plane cues and appearance shortcuts?

arXiv: https://arxiv.org/abs/2612.02737

#egocentric #robotlearning
```

</details>

---
