# Egocentric Data

Papers on egocentric / first-person video datasets and learning robot or embodied skills from human-centric data.

**Last updated:** 2026-12-30 21:49 UTC

**Papers shown:** 11 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [TouchOrPose: Auditing Whether Vision-to-Touch Models See Force or Only Hand Pose](https://arxiv.org/abs/2612.44071)

**Authors:** Zhuoyu Wu, Wenhui Ou, Yixing Zhang, Dongjun Wu, Xuhong Qiu et al. (13 authors)

**Published:** 2026-12-28 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "egocentric video" in abstract; project page; code repo; posted in last 2 days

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

### [Gamma-Zero ($γ_0$): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.44265)

**Authors:** Jiakun Zheng, Zehao Yu, Feng Jian, Jiyuan Shi, Chenjia Bai et al. (6 authors)

**Published:** 2026-12-28 (updated 2026-12-29) | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric video" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Published:** 2026-12-25 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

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

### [God-Hand: An Egocentric Hand Tracking Framework for Inaccurate Bounding-Box Labels](https://arxiv.org/abs/2612.45971)

**Authors:** Dae Hyeon Choe, Eunji Lim, Woojin Lee, Taejoon Park

**Published:** 2026-12-29 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; code repo; posted in last 2 days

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

### [EgoTUI: Egocentric Tactile Universal Interface from Human to Humanoid](https://arxiv.org/abs/2612.44148)

**Authors:** Junhang Wei, Wenjia Li, Chaofan Zhang, Ziming Dou, Wenkai Xie et al. (15 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric human" in abstract; 2 distinct keyword hits; posted in last 2 days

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

### [Ego2Dex: Learning Dexterous Manipulation through Shared Human-Robot Hand Latents](https://arxiv.org/abs/2612.39252)

**Authors:** Qingyu Fan, Yong Wang, Lei Zhou, Jinkun Hao, Tianyu Wang et al. (10 authors)

**Published:** 2026-12-23 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric human" in abstract; project page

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

### [One Action Protocol for All Robots](https://arxiv.org/abs/2612.45982)

**Authors:** Fengxiaoxiao Li, Chao Liang, Xu Huang, Yufeng Sun, Ke Chen et al. (9 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric human" in abstract; posted in last 2 days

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

### [Blink: Efficient Egocentric Video Labeling for Robot Foundation Models](https://arxiv.org/abs/2612.40092)

**Authors:** Runyu Lu, Shenggui Li, Ang Chen, Mosharaf Chowdhury

**Published:** 2026-12-23 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in title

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

**Published:** 2026-12-24 (updated 2026-12-29) | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric video" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.40758) | [PDF](https://arxiv.org/pdf/2612.40758)

<details>
<summary>Abstract</summary>

Learning long-horizon whole-body loco-manipulation requires diverse, temporally coherent demonstrations that are costly to collect through humanoid teleoperation. Human demonstrations offer an alternative, but effective transfer depends on visual and motion relevance to target tasks. We propose Hi-H2H, a framework that introduces task-oriented human-motion mid-training between policy pretraining and real-robot post-training. A wearable system synchronously captures egocentric video, whole-body motion, and hand motion during task execution without requiring a robot. We compare five supervision...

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

**Published:** 2026-12-24 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "egocentric video" in abstract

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
