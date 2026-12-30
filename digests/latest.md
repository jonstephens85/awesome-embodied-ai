# What's New

Papers discovered in the run at **2026-12-30 21:49 UTC**.

**New this run:** 23

[Dashboard](../docs/index.html) · [Back to Home](../README.md)

---

## Egocentric Data (2)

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

## Vision-Language-Action Models (12)

### [Deixis: Following Counterfactual Robot Instructions through Two Points](https://arxiv.org/abs/2612.46275)

**Authors:** Zijie Jin, Shuai Zhao, Chaomin Huang, Haoran Tao, Tianchi Xu et al. (8 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.CL, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.46275) | [PDF](https://arxiv.org/pdf/2612.46275) | [Project Page](https://jinzijie-bupt.github.io/Deixis/)

<details>
<summary>Abstract</summary>

Vision-language-action models fine-tuned on robot demonstrations often ignore the instruction. Asked to pick up a ramekin where they were trained to move a bowl, they move the bowl. Deixis, named after words like "this" that refer by pointing, passes the instruction to the policy only as two points. A fine-tuned vision-language model, the pointer, reads instruction and image and marks the object to pick and the place to put it. The policy sees the image centred on or masked around these points, under a fixed prompt. On LIBERO-CF Spatial, which changes only the instruction, success rises from 7...

</details>

<details>
<summary>Share</summary>

```
Deixis: Following Counterfactual Robot Instructions through Two Points

Vision-language-action models fine-tuned on robot demonstrations often ignore the instruction.

arXiv: https://arxiv.org/abs/2612.46275
Project page: https://jinzijie-bupt.github.io/Deixis/

#VLA #robotics
```

</details>

---

### [Idle-Frame Removal Can Erase Gripper Events: A Data-Export Pitfall in Vision-Language-Action Fine-Tuning](https://arxiv.org/abs/2612.46019)

**Authors:** Xinlei Li, Jing Du, Xian Li

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.46019) | [PDF](https://arxiv.org/pdf/2612.46019) | [Code](https://github.com/Xinleilijonathan/gripper-cut-audit)

<details>
<summary>Abstract</summary>

Fine-tuning vision-language-action (VLA) policies on teleoperated demonstrations usually starts by removing idle frames, where the arm barely moves. We show that this step can delete what a policy needs to learn when to close or open the gripper. Operators stop the arm before a gripper event, so a pause rule cuts the demonstration right at the event, even when, as in our exporter, it protects the second after each gripper change. In our stacking and pouring exports, 49% and 29% of gripper events began within three rows of a cut or were dropped, against 5.6% and 3.1% after re-exporting without...

</details>

<details>
<summary>Share</summary>

```
Idle-Frame Removal Can Erase Gripper Events: A Data-Export Pitfall in Vision-Language-Action Fine-Tuning

Fine-tuning vision-language-action (VLA) policies on teleoperated demonstrations usually starts by removing idle frames, where the arm barely moves.

arXiv: https://arxiv.org/abs/2612.46019
Code: https://github.com/Xinleilijonathan/gripper-cut-audit

#VLA #robotics
```

</details>

---

### [When and How to Apply Visual Instructions for Vision-Language-Action Models](https://arxiv.org/abs/2612.46896)

**Authors:** Aleksander Wojsz, Franciszek Sobota, Marek Cygan, Markus Wulfmeier, Mateusz Wyszyński

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46896) | [PDF](https://arxiv.org/pdf/2612.46896)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models require precise task instructions to reliably control robots. Visual instructions can reduce the ambiguity of language inputs and improve steerability by marking targets directly in camera images, but their effectiveness depends on when and how targets are marked. We systematically ablate instruction timing, shape, delivery format, and view coverage in simulation, using existing policy image inputs without architectural changes. Live markers updated at every observation substantially outperform static, first-frame markers. Short delays have little effect, en...

</details>

<details>
<summary>Share</summary>

```
When and How to Apply Visual Instructions for Vision-Language-Action Models

Vision-Language-Action (VLA) models require precise task instructions to reliably control robots.

arXiv: https://arxiv.org/abs/2612.46896

#VLA #robotics
```

</details>

---

### [Keep What You Know, Fix As You Go: Evolving Vision-Language-Action Models Beyond Demonstrations](https://arxiv.org/abs/2612.46774)

**Authors:** Mingxi Jiang, Zikang Chen, Xinran Yu, Yasutaka Narazaki, Ziying Song

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46774) | [PDF](https://arxiv.org/pdf/2612.46774)

<details>
<summary>Abstract</summary>

Self-training from verifiable outcome rewards has substantially improved the reasoning capabilities of large language models, yet directly applying this paradigm to recursive self-improvement (RSI) of generalist Vision-Language-Action (VLA) policies often induces performance degradation and skill forgetting. We trace this collapse to two coupled mechanisms: binary outcomes confound valid prefixes with post-divergence errors, driving prefix erosion under clipped outcome-broadcast RL; meanwhile, self-collected wins skew toward easy tasks and bend shared velocity fields inside a single Action Exp...

</details>

<details>
<summary>Share</summary>

```
Keep What You Know, Fix As You Go: Evolving Vision-Language-Action Models Beyond Demonstrations

Self-training from verifiable outcome rewards has substantially improved the reasoning capabilities of large language models, yet directly applying this paradigm to recursive self-improvement (RSI) of generalist Visio...

arXiv: https://arxiv.org/abs/2612.46774

#VLA #robotics
```

</details>

---

### [DuoFrame: Steering Vision-Language-Action Models Towards Robust Spatial Grounding](https://arxiv.org/abs/2612.46521)

**Authors:** Yanyan Zhang, Xinpeng Li, Wang Yang, Chaoda Song, Shouren Wang et al. (10 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46521) | [PDF](https://arxiv.org/pdf/2612.46521)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models offer flexible robotic manipulation, yet struggle with altered or missing spatial cues including viewpoint shifts and occlusions. Existing approaches based on visual augmentation or 3D-aware representation learning require policy adaptation, whereas observation reconstruction depends on reliable image synthesis. Our key insight is that object-level spatial relationships can provide an independent basis for motion steering, complementing the visuomotor capabilities of VLAs. We therefore propose DuoFrame, a dual-branch method that pairs an independent controll...

</details>

<details>
<summary>Share</summary>

```
DuoFrame: Steering Vision-Language-Action Models Towards Robust Spatial Grounding

Vision-Language-Action (VLA) models offer flexible robotic manipulation, yet struggle with altered or missing spatial cues including viewpoint shifts and occlusions.

arXiv: https://arxiv.org/abs/2612.46521

#VLA #robotics
```

</details>

---

### [When the Gate Does Not Gate: Bounded Memory Injection with Normalized Direction for Vision-Language-Action Models](https://arxiv.org/abs/2612.46477)

**Authors:** Huawei Ji, Siting Wang, Yuanhao Sun, Lei Ren, Kun Zhan et al. (8 authors)

**Published:** 2026-12-29 | **Categories:** cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46477) | [PDF](https://arxiv.org/pdf/2612.46477)

<details>
<summary>Abstract</summary>

Memory-dependent manipulation requires robots to act on visual cues that are no longer observable. Existing memory-augmented vision-language-action (VLA) models retrieve history from an external memory bank and add it to the current representation as a gated residual. The gate is expected to control how strongly memory is injected. However, we show that this expectation often fails. Across common designs, the gate degenerates. It either saturates or collapses toward zero, losing its variation across inputs. Control over injection strength then shifts to the memory projection, which undermines...

</details>

<details>
<summary>Share</summary>

```
When the Gate Does Not Gate: Bounded Memory Injection with Normalized Direction for Vision-Language-Action Models

Memory-dependent manipulation requires robots to act on visual cues that are no longer observable.

arXiv: https://arxiv.org/abs/2612.46477

#VLA #robotics
```

</details>

---

### [AlterVLA: A Vision-Language-Action Model with Latent Temporal Change Prediction for Autonomous Driving](https://arxiv.org/abs/2612.46243)

**Authors:** Yihuan Wang, Zhiqi Xia, Zihe Wang, Yuqi Fan, Junjie Yao et al. (10 authors)

**Published:** 2026-12-29 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46243) | [PDF](https://arxiv.org/pdf/2612.46243)

<details>
<summary>Abstract</summary>

Anticipating scene evolution can improve autonomous driving, but predicting complete future representations may devote modeling capacity to visual content already available in current observations. We introduce AlterVLA, a vision-language-action framework that uses compact, multi-horizon change tokens to focus foresight on scene evolution and provide complementary information for trajectory planning. Learning these representations in the pretrained model's own visual space avoids reliance on an external visual teacher. Predicted changes serve as direct planning conditions within a shared backb...

</details>

<details>
<summary>Share</summary>

```
AlterVLA: A Vision-Language-Action Model with Latent Temporal Change Prediction for Autonomous Driving

Anticipating scene evolution can improve autonomous driving, but predicting complete future representations may devote modeling capacity to visual content already available in current observations.

arXiv: https://arxiv.org/abs/2612.46243

#VLA #robotics
```

</details>

---

### [BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications](https://arxiv.org/abs/2612.46224)

**Authors:** Dahui Gao, Kewei Shi, Meishan Guo, Lu Liu, Ruonan Wu et al. (69 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.46224) | [PDF](https://arxiv.org/pdf/2612.46224)

<details>
<summary>Abstract</summary>

High task success rates alone do not guarantee that Physical AI systems are ready for real-world deployment. Practical applications also demand high-quality task execution, efficiency, cost-effectiveness, safety, stability, and continual learning. We introduce REAL (Real-World Physical AI Evaluation Arena & Leaderboard), a unified framework for diagnosing Physical AI capabilities. REAL organizes 55 capabilities into 14 dimensions across five domains: Foundational Intelligence, Adaptive Learning, Human-Robot Coexistence, Safety and Reliability, and Practical Applicability. It explicitly maps ca...

</details>

<details>
<summary>Share</summary>

```
BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications

High task success rates alone do not guarantee that Physical AI systems are ready for real-world deployment.

arXiv: https://arxiv.org/abs/2612.46224

#VLA #robotics
```

</details>

---

### [Patch2Fly: Aligning Visual Tokens with Action Space for Aerial Vision-Language Navigation](https://arxiv.org/abs/2612.46016)

**Authors:** Yuqi Hu, Tao Wang, Kejun Ren, Li Wang, Lianming Xu et al. (6 authors)

**Published:** 2026-12-29 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46016) | [PDF](https://arxiv.org/pdf/2612.46016)

<details>
<summary>Abstract</summary>

Most vision-language-action (VLA) models for aerial navigation are trained by behavioral cloning. At each decision step, these methods supervise the model only on the action the expert executed, making limited use of the local navigation intent implicit in the expert's subsequent trajectory and the scene geometry captured by synchronized observations. We propose Patch2Fly, a framework for dense action supervision. Using camera geometry, we map each image patch in the front and downward views to a patch action consisting of a fixed-length 3D displacement and the corresponding yaw rotation. This...

</details>

<details>
<summary>Share</summary>

```
Patch2Fly: Aligning Visual Tokens with Action Space for Aerial Vision-Language Navigation

Most vision-language-action (VLA) models for aerial navigation are trained by behavioral cloning.

arXiv: https://arxiv.org/abs/2612.46016

#VLA #robotics
```

</details>

---

### [Failure-Driven Flywheel](https://arxiv.org/abs/2612.46009)

**Authors:** Heliang Pu, Yeyi Chen, Yunpeng Xiong, Hao Yin, Dong Huang et al. (8 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46009) | [PDF](https://arxiv.org/pdf/2612.46009)

<details>
<summary>Abstract</summary>

A policy trained on synthetic demonstrations can fail at tasks the scripted expert completes, and one that succeeds in simulation can fail on the real robot. We trace such failures to three layers: the data the policy learns from, how it is trained, and how its actions are executed. Our entry (fmc3-no1) to RoboSynChallenge 2026 is a failure-driven flywheel: each turn evaluates the policy in the target environment, diagnoses its failures with LLM assistance, and revises the earliest layer that can remove them. In the data layer it widens scene ranges, makes experts closed-loop, adds recoveries...

</details>

<details>
<summary>Share</summary>

```
Failure-Driven Flywheel

A policy trained on synthetic demonstrations can fail at tasks the scripted expert completes, and one that succeeds in simulation can fail on the real robot.

arXiv: https://arxiv.org/abs/2612.46009

#VLA #robotics
```

</details>

---

### [RegICL: In-Context Robot Learning with Region-Level Retrieval](https://arxiv.org/abs/2612.46574)

**Authors:** Ningwei Bai, Zonghao Yan, Jiarui Li, Liuhaichen Yang, Bojun Long et al. (8 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46574) | [PDF](https://arxiv.org/pdf/2612.46574)

<details>
<summary>Abstract</summary>

In-context robot policies adapt to new tasks by conditioning on retrieved demonstrations, without parameter updates. Whole-image retrieval, however, does not indicate which object to manipulate or where it is. We present RegICL, which adds object bounding boxes to a retrieval-augmented vision-language-action policy in two ways: box-aware retrieval ranks demonstrations by image and box distance, and text boxes give the object locations in the policy input. We evaluate on held-out tasks in LIBERO and in position-randomised scenes with duplicate targets and similar distractors. With ground-truth...

</details>

<details>
<summary>Share</summary>

```
RegICL: In-Context Robot Learning with Region-Level Retrieval

In-context robot policies adapt to new tasks by conditioning on retrieved demonstrations, without parameter updates.

arXiv: https://arxiv.org/abs/2612.46574

#VLA #robotics
```

</details>

---

### [TCR-ARM: Tactile Context Representation and Action Refinement for Contact-Rich Robotic Manipulation](https://arxiv.org/abs/2612.46047)

**Authors:** Shilin Zhu, Xincheng Yang, Haonan Jiang, Hang Sheng, Jingyi Wu et al. (10 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.46047) | [PDF](https://arxiv.org/pdf/2612.46047)

<details>
<summary>Abstract</summary>

Contact-rich robotic manipulation depends on touch to resolve contact states that vision alone may fail to reveal. Yet tactile information should not influence control uniformly. Persistent tactile context can represent contact state and interaction progress, whereas tactile-driven local action refinement should be applied selectively. We present TCR-ARM, a vision-language-action policy that realizes this distinction through two tactile interfaces derived from a shared encoder. Compact tactile representations support future latent prediction and provide persistent VLM context for action genera...

</details>

<details>
<summary>Share</summary>

```
TCR-ARM: Tactile Context Representation and Action Refinement for Contact-Rich Robotic Manipulation

Contact-rich robotic manipulation depends on touch to resolve contact states that vision alone may fail to reveal.

arXiv: https://arxiv.org/abs/2612.46047

#VLA #robotics
```

</details>

---

## World Models (9)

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
