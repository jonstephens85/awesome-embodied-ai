# Egocentric Data

Papers on egocentric / first-person video datasets and learning robot or embodied skills from human-centric data.

**Last updated:** 2026-12-14 09:44 UTC

**Papers shown:** 13 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [Lend Me Your Hands: Exploring Egocentric-Only Pretraining of World Action Models](https://arxiv.org/abs/2612.15069)

**Authors:** Kaiwen Song, Tenghui Wang, Kerui Ren, Yuping He, Jinkai Cui et al. (11 authors)

**Published:** 2026-12-09 (updated 2026-12-10) | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in abstract; 4 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.15069) | [PDF](https://arxiv.org/pdf/2612.15069) | [Project Page](https://kevin2000a.github.io/lend_me_your_hands/)

<details>
<summary>Abstract</summary>

Egocentric human video is becoming an increasingly abundant source of manipulation data, yet its value for robot learning remains poorly understood. Existing studies establish that egocentric pretraining benefits robot policies and that the benefit grows with scale, but they differ in how the data is used, which makes it difficult to determine what drives the benefit and how it compares with that of robot data. We therefore first determine how egocentric data should be used, through a controlled study of egocentric pretraining for world action models that varies one design choice at a time und...

</details>

<details>
<summary>Share</summary>

```
Lend Me Your Hands: Exploring Egocentric-Only Pretraining of World Action Models

Egocentric human video is becoming an increasingly abundant source of manipulation data, yet its value for robot learning remains poorly understood.

arXiv: https://arxiv.org/abs/2612.15069
Project page: https://kevin2000a.github.io/lend_me_your_hands/

#egocentric #robotlearning
```

</details>

---

### [WE-Dream: Generalizable Humanoid World-Action Models with Latent-Action Pretraining and Routed Attention](https://arxiv.org/abs/2612.10741)

**Authors:** Liang Heng, Boqian Li, Weiduo Yuan, Hongyi Jing, Songlin Wei et al. (13 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in abstract; project page; code repo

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

### [ExoRoute: Activity-Aware Exocentric Conditioning for Exocentric-to-Egocentric Video Generation](https://arxiv.org/abs/2612.13049)

**Authors:** Xingyue Wang, Jiun Tian Hoe, Ping Hu, Yap-Peng Tan

**Published:** 2026-12-08 | **Categories:** cs.CV, cs.MM | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in title; 2 distinct keyword hits; code repo

**Also relevant to:** World Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13049) | [PDF](https://arxiv.org/pdf/2612.13049) | [Code](https://github.com/xywang000/ExoRoute)

<details>
<summary>Abstract</summary>

Exocentric-to-egocentric video generation aims to synthesize first-person videos from corresponding third-person videos, potentially supporting world models and robotics that require first-person perception. This task remains challenging because the two views differ drastically in visual perspective and interaction focus, resulting in weak spatial correspondence. Existing methods commonly build an explicit spatial bridge to the target view: some rely on direct target-view cues (e.g., camera pose or seed frames) that are often unavailable in practical settings; others estimate structural proxie...

</details>

<details>
<summary>Share</summary>

```
ExoRoute: Activity-Aware Exocentric Conditioning for Exocentric-to-Egocentric Video Generation

Exocentric-to-egocentric video generation aims to synthesize first-person videos from corresponding third-person videos, potentially supporting world models and robotics that require first-person perception.

arXiv: https://arxiv.org/abs/2612.13049
Code: https://github.com/xywang000/ExoRoute

#egocentric #robotlearning
```

</details>

---

### [EgoREACH: A Real-World Egocentric Dataset of Actions, Camera Trajectories, and 3D Hand Poses at Work](https://arxiv.org/abs/2612.17667)

**Authors:** Jikai Wang, Tianrui Wang, Justin Yue, Bowen Wen, Ziqian Wang et al. (9 authors)

**Published:** 2026-12-10 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric dataset" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.17667) | [PDF](https://arxiv.org/pdf/2612.17667) | [Project Page](https://irvlutd.github.io/EgoREACH/)

<details>
<summary>Abstract</summary>

Capturing diverse human manipulation skills in real-world environments is essential for advancing visual understanding and robot learning, yet obtaining accurate 3D motion annotations at scale remains challenging. We introduce EgoREACH, a large-scale egocentric dataset capturing workers performing their everyday jobs, combining diverse real-world manipulation activities with spatially consistent camera trajectories, 3D hand poses, and time-aligned atomic-action descriptions. To generate these annotations at scale, we develop StereoREACH, an automatic pipeline that integrates stereo geometry, c...

</details>

<details>
<summary>Share</summary>

```
EgoREACH: A Real-World Egocentric Dataset of Actions, Camera Trajectories, and 3D Hand Poses at Work

Capturing diverse human manipulation skills in real-world environments is essential for advancing visual understanding and robot learning, yet obtaining accurate 3D motion annotations at scale remains challenging.

arXiv: https://arxiv.org/abs/2612.17667
Project page: https://irvlutd.github.io/EgoREACH/

#egocentric #robotlearning
```

</details>

---

### [EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.10702)

**Authors:** Ilyass Taouil, Jim Yun-Jin Li, Tuba Girgin, Angela Schoellig, Angela Dai et al. (6 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric human" in title; 2 distinct keyword hits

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

### [Casual Exo2Ego: From Third-Person Recordings to First-Person Videos](https://arxiv.org/abs/2612.16424)

**Authors:** Meng-Li Shih, Yu-Hsuan Yeh, Yu-Lun Liu, Brian Curless

**Published:** 2026-12-10 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "first-person video" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.16424) | [PDF](https://arxiv.org/pdf/2612.16424)

<details>
<summary>Abstract</summary>

Generating a first-person video from a casual third-person recording requires showing the same activity from a very different viewpoint. This task becomes especially challenging when the recording camera moves. To address this challenge, we introduce Casual Exo2Ego, a framework that generates egocentric video from a single monocular exocentric video. Our method combines reconstructed scene geometry, human motion, and camera cues to guide a pretrained video generator. To support diverse activities and camera motion, we train the model on real and synthetic data covering recordings from both sta...

</details>

<details>
<summary>Share</summary>

```
Casual Exo2Ego: From Third-Person Recordings to First-Person Videos

Generating a first-person video from a casual third-person recording requires showing the same activity from a very different viewpoint.

arXiv: https://arxiv.org/abs/2612.16424

#egocentric #robotlearning
```

</details>

---

### [EgoIDK: Benchmarking Abstention under Missing Visual Evidence in Egocentric Videos](https://arxiv.org/abs/2612.11598)

**Authors:** Davide Berasi, Luca Zanella, Yongqin Xian, Alessio Tonioni, Elisa Ricci et al. (6 authors)

**Published:** 2026-12-07 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.11598) | [PDF](https://arxiv.org/pdf/2612.11598)

<details>
<summary>Abstract</summary>

Video question answering typically assumes that every question can be answered. However, egocentric videos often violate this assumption: wearable cameras leave relevant details out of frame, occluded, or blurred, so a reliable assistant must abstain rather than guess. Yet existing benchmarks ignore such naturally unanswerable cases, and instead construct unanswerability through false premises or synthetic manipulations. We identify an overlooked source of naturally missing evidence in the #unsure tags that Ego4D narrators used to mark visual details they could not identify. Using this signal,...

</details>

<details>
<summary>Share</summary>

```
EgoIDK: Benchmarking Abstention under Missing Visual Evidence in Egocentric Videos

Video question answering typically assumes that every question can be answered.

arXiv: https://arxiv.org/abs/2612.11598

#egocentric #robotlearning
```

</details>

---

### [EgoStage: Scene-Grounded Egocentric Video and 3D Hand Motion Generation](https://arxiv.org/abs/2612.15791)

**Authors:** Bikram Boote, Ozgur Kara, Junho Kim, James M Rehg

**Published:** 2026-12-09 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.15791) | [PDF](https://arxiv.org/pdf/2612.15791)

<details>
<summary>Abstract</summary>

Everyday procedural activities require humans to move between multiple fixtures while manipulating objects, posing two challenges for egocentric video generation: maintaining spatial consistency under camera motion and modeling interactions that alter the environment. Existing scene-grounded HOI simulators rely on prescribed hand trajectories and rendered scene observations, while joint hand--video generators lack explicit grounding in the surrounding 3D environment. To bridge this gap, we introduce EgoStage, a unified diffusion framework that jointly generates egocentric video and 3D bimanual...

</details>

<details>
<summary>Share</summary>

```
EgoStage: Scene-Grounded Egocentric Video and 3D Hand Motion Generation

Everyday procedural activities require humans to move between multiple fixtures while manipulating objects, posing two challenges for egocentric video generation: maintaining spatial consistency under camera motion an...

arXiv: https://arxiv.org/abs/2612.15791

#egocentric #robotlearning
```

</details>

---

### [GazeMem: Gaze-Guided Object Memory for Long Egocentric Video Question Answering](https://arxiv.org/abs/2612.14510)

**Authors:** Seungjoo Lee, Ashee B. Bansaal, Mayank Goel, Justin Chan

**Published:** 2026-12-09 | **Categories:** cs.CV, cs.AI, cs.CL | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.14510) | [PDF](https://arxiv.org/pdf/2612.14510)

<details>
<summary>Abstract</summary>

A wearable assistant could help users recall details from past activities, such as where they left a water bottle, which requires locating relevant object observations within hours or days of video. Existing long-video question answering (QA) systems often rely on clip-level scene descriptions for retrieval, but these can omit individual objects and their details. Tracking and describing every detected object is costly, while the objects relevant to future questions are unknown. We introduce GazeMem, a gaze-guided object memory that augments existing QA systems with detailed object evidence. T...

</details>

<details>
<summary>Share</summary>

```
GazeMem: Gaze-Guided Object Memory for Long Egocentric Video Question Answering

A wearable assistant could help users recall details from past activities, such as where they left a water bottle, which requires locating relevant object observations within hours or days of video.

arXiv: https://arxiv.org/abs/2612.14510

#egocentric #robotlearning
```

</details>

---

### [Atom-0.5: Continual Pretraining of World Action Models from Human Egocentric and Robot Data](https://arxiv.org/abs/2612.15177)

**Authors:** Xiaoquan Sun, Dongchen Zheng, Junyang Zheng, Xinyu Tong, Can Chen et al. (6 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric video" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.15177) | [PDF](https://arxiv.org/pdf/2612.15177)

<details>
<summary>Abstract</summary>

World action models jointly learn visual dynamics and robot actions, providing a foundation for robotic manipulation. As human and robot datasets expand, incorporating new interaction experience requires addressing differences in data quality and supervision. We present Atom-0.5, a world action model developed through two stages of continual pretraining on human and robot data. Our Atom-Cur pipeline screens visual quality, motion consistency across modalities, and videoand instruction alignment. The two stages use approximately 6,100 hours of data in total from 14 datasets spanning human egoce...

</details>

<details>
<summary>Share</summary>

```
Atom-0.5: Continual Pretraining of World Action Models from Human Egocentric and Robot Data

World action models jointly learn visual dynamics and robot actions, providing a foundation for robotic manipulation.

arXiv: https://arxiv.org/abs/2612.15177

#egocentric #robotlearning
```

</details>

---

### [Scale2Act: Exploring Efficient Embodied Pretraining Recipe with Egocentric and Robot Experience](https://arxiv.org/abs/2612.13357)

**Authors:** Tinghao Wang, Yang Ding, Xiaobao Wei

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric human" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.13357) | [PDF](https://arxiv.org/pdf/2612.13357)

<details>
<summary>Abstract</summary>

Egocentric human data offers a scalable source of manipulation experience for robot learning, yet how to integrate human experience with robot demonstrations for scalable embodied pretraining remains insufficiently explored. In Scale2Act, we conduct a series of experiments, collectively termed Scale2Act-Study, to systematically investigate data characteristics, the use of human experience, and pretraining strategies for efficient and scalable embodied learning. Building on these findings, we develop Scale2Act-Forge, a unified data curation pipeline that transforms human and robot experience in...

</details>

<details>
<summary>Share</summary>

```
Scale2Act: Exploring Efficient Embodied Pretraining Recipe with Egocentric and Robot Experience

Egocentric human data offers a scalable source of manipulation experience for robot learning, yet how to integrate human experience with robot demonstrations for scalable embodied pretraining remains insufficiently ex...

arXiv: https://arxiv.org/abs/2612.13357

#egocentric #robotlearning
```

</details>

---

### [PROVE: Parsing Cross-View Steps, Relating Correspondence and Correctness, and Order-Aware Verification for Ego-to-Exo Imitation Error Detection](https://arxiv.org/abs/2612.14691)

**Authors:** Xiang Li, Heqian Qiu, Zhaofeng Shi, Lanxiao Wang, Linfeng Xu et al. (6 authors)

**Published:** 2026-12-09 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "Ego-Exo" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.14691) | [PDF](https://arxiv.org/pdf/2612.14691)

<details>
<summary>Abstract</summary>

Imitation error detection asks whether an egocentric execution correctly reproduces a standard exocentric demonstration. Existing fusion-based methods directly classify ego steps from aligned cross-view features, leaving the supporting reference relation implicit, while a single similarity score cannot distinguish step correspondence from execution correctness. We introduce PROVE, a structured Parse--Relate--Verify framework. Parse produces localized ego and exo step queries using view-specific encoders, progressive exo-to-ego reference injection, and a shared decoder. Relate separately predic...

</details>

<details>
<summary>Share</summary>

```
PROVE: Parsing Cross-View Steps, Relating Correspondence and Correctness, and Order-Aware Verification for Ego-to-Exo Imitation Error Detection

Imitation error detection asks whether an egocentric execution correctly reproduces a standard exocentric demonstration.

arXiv: https://arxiv.org/abs/2612.14691

#egocentric #robotlearning
```

</details>

---

### [Journey Dataset: Connecting Scenes and Motion Along a 400km Walk](https://arxiv.org/abs/2612.12714)

**Authors:** Nedko Savov, Sombit Dey, Lorenzo Venturoli, Danda Pani Paudel, Xi Wang et al. (6 authors)

**Published:** 2026-12-08 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.12714) | [PDF](https://arxiv.org/pdf/2612.12714)

<details>
<summary>Abstract</summary>

Understanding and modeling the real world from the perspective of a moving observer is a key aspect of spatial intelligence. These capabilities enable intelligent systems to locate themselves, navigate their surroundings, and predict the consequences of actions. Three dataset properties are particularly important in this setting: diversity in scenes and motion supports generalization, scale in spatial and temporal coverage supports learning and testing over extended environments and trajectories, and spatiotemporal alignment connects the observer's view and motion to the surrounding scene. Yet...

</details>

<details>
<summary>Share</summary>

```
Journey Dataset: Connecting Scenes and Motion Along a 400km Walk

Understanding and modeling the real world from the perspective of a moving observer is a key aspect of spatial intelligence.

arXiv: https://arxiv.org/abs/2612.12714

#egocentric #robotlearning
```

</details>

---
