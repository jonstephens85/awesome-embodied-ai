# Egocentric Data

Papers on egocentric / first-person video datasets and learning robot or embodied skills from human-centric data.

**Last updated:** 2027-01-01 21:58 UTC

**Papers shown:** 14 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control](https://arxiv.org/abs/2612.49308)

**Authors:** Zuojin Tang, Yunchuan Peng, Jingzhou You, Zeyu Guo, Yechi Liu et al. (27 authors)

**Published:** 2026-12-30 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; code repo; robotics / embodied focus; posted in last 2 days

**Also relevant to:** Vision-Language-Action Models, World Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.49308) | [PDF](https://arxiv.org/pdf/2612.49308) | [Code](https://github.com/primotion-ai/OpenLAM)

<details>
<summary>Abstract</summary>

Latent action models (LAMs) infer actions from visual changes between video frames, enabling robot learning from unlabeled video. We introduce OpenLAM, a family of foundation models that learn a shared latent action space across embodiments. We pretrain OpenLAM on approximately 21,968 hours of egocentric human video, robot demonstrations, and simulated interactions without action labels. Given two frames, an encoder infers a continuous latent action that a decoder uses to reconstruct the second frame from the first. To study scaling, we train four models ranging from 1B to 14B parameters on th...

</details>

<details>
<summary>Share</summary>

```
OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control

Latent action models (LAMs) infer actions from visual changes between video frames, enabling robot learning from unlabeled video.

arXiv: https://arxiv.org/abs/2612.49308
Code: https://github.com/primotion-ai/OpenLAM

#egocentric #robotlearning
```

</details>

---

### [AnthroVLA: Towards Human-Like Whole-Body Intelligence](https://arxiv.org/abs/2612.49157)

**Authors:** Xuchuan Chen, Zekun Qi, Yintianrun Zhang, Ruixi Yu, Dairu Liu et al. (14 authors)

**Published:** 2026-12-30 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric human" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.49157) | [PDF](https://arxiv.org/pdf/2612.49157) | [Project Page](https://galaxygeneralrobotics.github.io/anthrovla/)

<details>
<summary>Abstract</summary>

Humanoid loco-manipulation systems have steadily improved in task success, yet on real robots their motion often remains jerky, pauses between action chunks, and deviates from the planned trajectory during locomotion. Humans, in contrast, show whole-body intelligence (WBI): spatially, they coordinate the whole body to accomplish a task, and temporally, they move smoothly and continuously. We present AnthroVLA, a humanoid loco-manipulation system aimed at human-like WBI. Since a task constrains the body only through hand-object contact and foot placement, its high-level policy, System 1 (S1), p...

</details>

<details>
<summary>Share</summary>

```
AnthroVLA: Towards Human-Like Whole-Body Intelligence

Humanoid loco-manipulation systems have steadily improved in task success, yet on real robots their motion often remains jerky, pauses between action chunks, and deviates from the planned trajectory during locomotion.

arXiv: https://arxiv.org/abs/2612.49157
Project page: https://galaxygeneralrobotics.github.io/anthrovla/

#egocentric #robotlearning
```

</details>

---

### [TouchOrPose: Auditing Whether Vision-to-Touch Models See Force or Only Hand Pose](https://arxiv.org/abs/2612.44071)

**Authors:** Zhuoyu Wu, Wenhui Ou, Yixing Zhang, Dongjun Wu, Xuhong Qiu et al. (13 authors)

**Published:** 2026-12-28 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in abstract; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.44071) | [PDF](https://arxiv.org/pdf/2612.44071) | [Project Page](https://reaganwu.github.io/TouchOrPose) | [Code](https://github.com/ReaganWu/TouchOrPose)

<details>
<summary>Abstract</summary>

Robots increasingly learn from human video, which shows how hands move but not how hard they press. Vision-to-touch models promise to supply this missing signal by predicting pressure from egocentric video. Yet it is unclear whether what they predict is touch at all. Pressure is correlated with hand pose, since a closed hand usually presses, so a model can score well by reading pose alone. Current metrics cannot tell the difference: on EgoTouch, one constant map per hand earns 66% of the best model's overlap score. We present TouchOrPose, a diagnostic benchmark that tests whether predicted tou...

</details>

<details>
<summary>Share</summary>

```
TouchOrPose: Auditing Whether Vision-to-Touch Models See Force or Only Hand Pose

Robots increasingly learn from human video, which shows how hands move but not how hard they press.

arXiv: https://arxiv.org/abs/2612.44071
Project page: https://reaganwu.github.io/TouchOrPose
Code: https://github.com/ReaganWu/TouchOrPose

#egocentric #robotlearning
```

</details>

---

### [SHaRe: Stereo 3D Hand Reconstruction from Egocentric Videos in the Wild](https://arxiv.org/abs/2612.49221)

**Authors:** Xinhai Chang, Ziyi Zhao, Yang Bai, Tianle Chen, Tianyi Yang et al. (9 authors)

**Published:** 2026-12-30 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.49221) | [PDF](https://arxiv.org/pdf/2612.49221)

<details>
<summary>Abstract</summary>

Learning robot manipulation from egocentric human videos requires accurate metric 3D hand motion. Monocular methods remain limited by depth--scale ambiguity across unseen cameras and gloved hands, whereas tightly coupled stereo trackers bind to specific disparity backbones and offer no monocular fallback. In this work, we present SHaRe, a unified framework for online metric 3D hand reconstruction from stereo and monocular egocentric video. Rather than fusing matcher-specific stereo features, SHaRe interfaces through explicit metric depth maps combined with full-frame visual context and uncerta...

</details>

<details>
<summary>Share</summary>

```
SHaRe: Stereo 3D Hand Reconstruction from Egocentric Videos in the Wild

Learning robot manipulation from egocentric human videos requires accurate metric 3D hand motion.

arXiv: https://arxiv.org/abs/2612.49221

#egocentric #robotlearning
```

</details>

---

### [PHOIR: Point-Based Hand-Object Interaction Reconstruction in World Space from Egocentric Videos](https://arxiv.org/abs/2612.48124)

**Authors:** Jiahe Zhu, Boyao Zhou, Shunyuan Zheng, Yujun Shen, Jing Tian et al. (7 authors)

**Published:** 2026-12-30 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.48124) | [PDF](https://arxiv.org/pdf/2612.48124) | [Project Page](https://zjh21.github.io/PHOIR/)

<details>
<summary>Abstract</summary>

We present Point-based Hand-Object Interaction Reconstruction (PHOIR), which recovers 3D Hand-Object Interaction (HOI) in world space from monocular egocentric videos. Recent state-of-the-art methods align hands and objects with 2D image evidence through heavy test-time optimization and reduce observed 3D geometry to an auxiliary cue. Instead, we build on a 3D reconstruction foundation model and ground HOI reconstruction in the hand and object geometry. Specifically, we design a transformer model to predict hand landmarks and complete partial object points into topology-consistent point clouds...

</details>

<details>
<summary>Share</summary>

```
PHOIR: Point-Based Hand-Object Interaction Reconstruction in World Space from Egocentric Videos

We present Point-based Hand-Object Interaction Reconstruction (PHOIR), which recovers 3D Hand-Object Interaction (HOI) in world space from monocular egocentric videos.

arXiv: https://arxiv.org/abs/2612.48124
Project page: https://zjh21.github.io/PHOIR/

#egocentric #robotlearning
```

</details>

---

### [WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model](https://arxiv.org/abs/2612.48085)

**Authors:** Guanjie Chen, Runjia Qian, Zile Wang, Kai Zou, Jiaxing Li et al. (28 authors)

**Published:** 2026-12-30 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.48085) | [PDF](https://arxiv.org/pdf/2612.48085) | [Project Page](https://guanjiechen118.github.io/WeaveWAM/)

<details>
<summary>Abstract</summary>

Scaling generalist world action models (WAMs) has outgrown robot teleoperation alone, making public human, handheld, and robotic videos a compelling foundation. Yet weaving them faces moving head versus fixed robot cameras, unstructured narrations and articulated hands versus grippers and heterogeneous actions, and future-video latency before acting. We present WeaveWAM, a ~31B causal WAM pre-trained and mid-trained exclusively on publicly available open-source and open-access data, coupling a sparse video backbone with a compact action expert under asymmetric block-causal attention that separ...

</details>

<details>
<summary>Share</summary>

```
WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model

Scaling generalist world action models (WAMs) has outgrown robot teleoperation alone, making public human, handheld, and robotic videos a compelling foundation.

arXiv: https://arxiv.org/abs/2612.48085
Project page: https://guanjiechen118.github.io/WeaveWAM/

#egocentric #robotlearning
```

</details>

---

### [Gamma-Zero ($γ_0$): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.44265)

**Authors:** Jiakun Zheng, Zehao Yu, Feng Jian, Jiyuan Shi, Chenjia Bai et al. (6 authors)

**Published:** 2026-12-28 (updated 2026-12-29) | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.44265) | [PDF](https://arxiv.org/pdf/2612.44265) | [Project Page](https://gamma0-robotics.github.io/)

<details>
<summary>Abstract</summary>

Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects. Learning such coordination across diverse tasks and environments remains challenging, particularly given the cost of collecting large-scale whole-body demonstrations. In this report, we present $γ_0$, a coarse-to-fine world-action model for humanoid whole-body loco-manipulation. Our approach builds on the observation that the same hand-object interaction can be realized through different whole-body motions. This flexibility allows us to lea...

</details>

<details>
<summary>Share</summary>

```
Gamma-Zero ($γ_0$): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation

Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects.

arXiv: https://arxiv.org/abs/2612.44265
Project page: https://gamma0-robotics.github.io/

#egocentric #robotlearning
```

</details>

---

### [JoyBench 1.0: A Benchmark and Paired Egocentric Dataset for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2612.41875)

**Authors:** Dongjiang Li, Chenshuo Wang, Yang Zhang, Zimu Han, Wenshuo Zhou et al. (18 authors)

**Published:** 2026-12-25 (updated 2026-12-31) | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric dataset" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.41875) | [PDF](https://arxiv.org/pdf/2612.41875)

<details>
<summary>Abstract</summary>

Long-horizon robotic manipulation requires coordinating sequential interactions across diverse objects, evolving physical states, and multiple work areas, yet existing benchmarks rarely unify scalable, reproducible simulation with real-world egocentric human demonstrations. Leveraging JD Cloud's real-world scenarios and resources, we introduce JoyBench, a simulation benchmark paired with a large-scale egocentric dataset for long-horizon household manipulation. JoyBench defines 20 multistage tasks spanning fixed-base, single-room mobile, and cross-room mobile manipulation. To support scalable d...

</details>

<details>
<summary>Share</summary>

```
JoyBench 1.0: A Benchmark and Paired Egocentric Dataset for Long-Horizon Robotic Manipulation

Long-horizon robotic manipulation requires coordinating sequential interactions across diverse objects, evolving physical states, and multiple work areas, yet existing benchmarks rarely unify scalable, reproducible si...

arXiv: https://arxiv.org/abs/2612.41875

#egocentric #robotlearning
```

</details>

---

### [MAD: A New Dataset and Challenge for Maintenance Action Understanding](https://arxiv.org/abs/2612.47990)

**Authors:** Said Naamneh, Nour Atamni, Boraq Madi, Islam Amar, Loai Abdallah et al. (6 authors)

**Published:** 2026-12-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric dataset" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.47990) | [PDF](https://arxiv.org/pdf/2612.47990) | [Project Page](https://deep-vision-lab.github.io/MAD/)

<details>
<summary>Abstract</summary>

Reliable automation of maintenance tasks is a key step toward scalable AI assistant guidance and safer technical work, but deep learning methods are constrained by the lack of datasets that reflect real, tool-heavy procedures in unconstrained environments. To facilitate progress in this domain, we present the Maintenance Actions Dataset (MAD), a large-scale egocentric dataset of maintenance actions recorded with head-mounted cameras across diverse workshop settings and devices. MAD contains over 10,000 trimmed videos, each annotated with fine-grained labels specifying the action verb, active t...

</details>

<details>
<summary>Share</summary>

```
MAD: A New Dataset and Challenge for Maintenance Action Understanding

Reliable automation of maintenance tasks is a key step toward scalable AI assistant guidance and safer technical work, but deep learning methods are constrained by the lack of datasets that reflect real, tool-heavy pr...

arXiv: https://arxiv.org/abs/2612.47990
Project page: https://deep-vision-lab.github.io/MAD/

#egocentric #robotlearning
```

</details>

---

### [God-Hand: An Egocentric Hand Tracking Framework for Inaccurate Bounding-Box Labels](https://arxiv.org/abs/2612.45971)

**Authors:** Dae Hyeon Choe, Eunji Lim, Woojin Lee, Taejoon Park

**Published:** 2026-12-29 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.45971) | [PDF](https://arxiv.org/pdf/2612.45971) | [Code](https://github.com/dablro12/GodHand)

<details>
<summary>Abstract</summary>

Hand detection and tracking in egocentric video are crucial for medical applications such as surgery and emergency care. However, challenges such as noisy labels, occlusions, and rapid hand movements can hinder model performance. This study proposes God-Hand, an efficient hand-tracking framework using a glove classifier, real-time object detection, and multi-object tracking. A uniform video downsampling method reduces computation, while a Box Trimmer handles noisy annotations. Our method ranked first in the hand-tracking task of the MICCAI Trauma THOMPSON Challenge 2025 (MOTA 0.5088 on the hid...

</details>

<details>
<summary>Share</summary>

```
God-Hand: An Egocentric Hand Tracking Framework for Inaccurate Bounding-Box Labels

Hand detection and tracking in egocentric video are crucial for medical applications such as surgery and emergency care.

arXiv: https://arxiv.org/abs/2612.45971
Code: https://github.com/dablro12/GodHand

#egocentric #robotlearning
```

</details>

---

### [Video Diffusion Models as Critics: Learning 3D Hand Reconstruction from Unlabeled Video](https://arxiv.org/abs/2612.43640)

**Authors:** Zhexin Liang, Yuxi Wang, Wenqi Ouyang, Xingang Pan

**Published:** 2026-12-27 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.43640) | [PDF](https://arxiv.org/pdf/2612.43640) | [Project Page](https://zhexinliang.github.io/CriticHand_page/)

<details>
<summary>Abstract</summary>

We propose CriticHand, a method for learning 3D hand reconstruction from unlabeled video by exploiting the spatial understanding of video diffusion models. Existing hand reconstruction models rely heavily on large-scale datasets acquired with specialized capture systems or annotated through costly manual effort and optimization. Annotation inaccuracies and differences across capture setups can limit their generalization. We show that a frozen video diffusion model conditioned on the predicted hands can serve as a differentiable critic that is sensitive to both the 2D location and the depth of...

</details>

<details>
<summary>Share</summary>

```
Video Diffusion Models as Critics: Learning 3D Hand Reconstruction from Unlabeled Video

We propose CriticHand, a method for learning 3D hand reconstruction from unlabeled video by exploiting the spatial understanding of video diffusion models.

arXiv: https://arxiv.org/abs/2612.43640
Project page: https://zhexinliang.github.io/CriticHand_page/

#egocentric #robotlearning
```

</details>

---

### [EgoTUI: Egocentric Tactile Universal Interface from Human to Humanoid](https://arxiv.org/abs/2612.44148)

**Authors:** Junhang Wei, Wenjia Li, Chaofan Zhang, Ziming Dou, Wenkai Xie et al. (15 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric human" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.44148) | [PDF](https://arxiv.org/pdf/2612.44148)

<details>
<summary>Abstract</summary>

Egocentric human video scales dexterous manipulation data collection yet lacks the high-dimensional tactile sensing needed for contact-rich tasks. Parallel-jaw grippers and bulky visuotactile sensors make data collection with bare hands unfeasible, whereas tactile gloves and exoskeletons provide only sparse or scalar tactile measurements while obscuring hand appearance. EgoTUI is an egocentric vision-tactile infrastructure designed to acquire high-dimensional tactile signals without compromising egocentric visual observation or human-robot hardware parity. EgoTUI centers on the Imprint Tactile...

</details>

<details>
<summary>Share</summary>

```
EgoTUI: Egocentric Tactile Universal Interface from Human to Humanoid

Egocentric human video scales dexterous manipulation data collection yet lacks the high-dimensional tactile sensing needed for contact-rich tasks.

arXiv: https://arxiv.org/abs/2612.44148

#egocentric #robotlearning
```

</details>

---

### [EgoHID: Video-based Human Identification from an Egocentric Perspective](https://arxiv.org/abs/2612.47925)

**Authors:** Shiwen Cao, Chuanfu Shen, Zirui Zhou, Lingfei Li, Manuel J. Marín-Jiménez et al. (6 authors)

**Published:** 2026-12-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric human" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.47925) | [PDF](https://arxiv.org/pdf/2612.47925)

<details>
<summary>Abstract</summary>

Embodied robots extend human identification from fixed cameras to locating and identifying a target user online in crowds. Perceiving crowds from a moving egocentric view brings three challenges: invisible faces, clothing changes, and frequent occlusions. Image-based person search locates and identifies targets in scenes, but relies on single-frame appearance and fails under these challenges. Video-based methods accumulate clothes-invariant shape and motion cues across frames, yet existing video ReID and gait methods only match pre-cropped clips without multi-person localization, as prior data...

</details>

<details>
<summary>Share</summary>

```
EgoHID: Video-based Human Identification from an Egocentric Perspective

Embodied robots extend human identification from fixed cameras to locating and identifying a target user online in crowds.

arXiv: https://arxiv.org/abs/2612.47925

#egocentric #robotlearning
```

</details>

---

### [One Action Protocol for All Robots](https://arxiv.org/abs/2612.45982)

**Authors:** Fengxiaoxiao Li, Chao Liang, Xu Huang, Yufeng Sun, Ke Chen et al. (9 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric human" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.45982) | [PDF](https://arxiv.org/pdf/2612.45982)

<details>
<summary>Abstract</summary>

Scaling embodied intelligence requires not only stronger foundation-model agents (System2) and policies (System1), but also a shared physical execution layer (System0) that generalizes across robots and evolves independently. Today, demonstrations and policies remain coupled to robot-specific action spaces and controllers, forcing costly per-robot adaptation and preventing control advances from benefiting existing upstream models. We present Unified-System0 (US0), a runtime framework that decouples upstream action intent from hardware actuation via an extensible 111D Action Interface. This pro...

</details>

<details>
<summary>Share</summary>

```
One Action Protocol for All Robots

Scaling embodied intelligence requires not only stronger foundation-model agents (System2) and policies (System1), but also a shared physical execution layer (System0) that generalizes across robots and evolves indepe...

arXiv: https://arxiv.org/abs/2612.45982

#egocentric #robotlearning
```

</details>

---
