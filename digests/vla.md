# Vision-Language-Action Models

Papers on VLAs and vision-language-action architectures for robotics.

**Last updated:** 2027-01-01 21:58 UTC

**Papers shown:** 72 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [Driving Through Wildfire Smoke: Closed-Loop Benchmarking and Failure Diagnosis of Vision-Language-Action Models for Autonomous Driving](https://arxiv.org/abs/2612.49912)

**Authors:** Parthib Roy, Wesley Maia, Ross Greer

**Published:** 2026-12-31 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.49912) | [PDF](https://arxiv.org/pdf/2612.49912) | [Code](https://github.com/Mi3-Lab/driving-through-weather)

<details>
<summary>Abstract</summary>

Real-world driving data in wildfire smoke are scarce, and testing in these conditions puts drivers at risk. We introduce a closed-loop benchmark in NVIDIA Isaac Sim that pairs clear air with simulated smoke across 18 driving scenarios. These include sharp curves, stalled vehicles, oncoming traffic, and pedestrians. We also generate paired videos with Cosmos-Transfer 2.5. We evaluate seven open driving models and openpilot. Six of the eight systems have a lower Driving Score under smoke, but several failures occur even in clear air. For example, ReCogDrive comes to a near stop without a collisi...

</details>

<details>
<summary>Share</summary>

```
Driving Through Wildfire Smoke: Closed-Loop Benchmarking and Failure Diagnosis of Vision-Language-Action Models for Autonomous Driving

Real-world driving data in wildfire smoke are scarce, and testing in these conditions puts drivers at risk.

arXiv: https://arxiv.org/abs/2612.49912
Code: https://github.com/Mi3-Lab/driving-through-weather

#VLA #robotics
```

</details>

---

### [PiVLA: Physical-Interaction-aware Vision-Language-Action Policy for Force-Sensitive Manipulation](https://arxiv.org/abs/2612.49205)

**Authors:** Hongyu Lan, Chengxiao Dong, Alessio Caporali, Lei Zhang, Xingbang Tang et al. (14 authors)

**Published:** 2026-12-30 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.49205) | [PDF](https://arxiv.org/pdf/2612.49205) | [Project Page](https://pivla-robot.github.io/)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models produce semantically and geometrically correct motions, yet the same motion can crush or drop an object depending on grasp force. Recent force-aware VLAs treat force as an input or control target but do not represent what interaction a given context calls for. We present PiVLA, a VLA that learns an intermediate physical interaction representation: a dedicated token fusing vision, language, and contact, supervised by per-group distributions of safe demonstrated interaction and recurring interaction prototypes, and used to directly guide a flow-matching action...

</details>

<details>
<summary>Share</summary>

```
PiVLA: Physical-Interaction-aware Vision-Language-Action Policy for Force-Sensitive Manipulation

Vision-Language-Action (VLA) models produce semantically and geometrically correct motions, yet the same motion can crush or drop an object depending on grasp force.

arXiv: https://arxiv.org/abs/2612.49205
Project page: https://pivla-robot.github.io/

#VLA #robotics
```

</details>

---

### [BasisMerge: Continual Merging of Vision-Language-Action Policies with Protected Singular Subspaces](https://arxiv.org/abs/2612.47872)

**Authors:** Weidong Wang, Yifan Han, Ruojiang Bai, Lu Yin, Hanqing Wang et al. (10 authors)

**Published:** 2026-12-30 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.47872) | [PDF](https://arxiv.org/pdf/2612.47872) | [Project Page](https://basismerge.github.io/)

<details>
<summary>Abstract</summary>

Merging multi-task vision-language-action (VLA) policies adapted from a common base lets a robot acquire new skills without jointly retraining its backbone on earlier demonstrations. Under a fixed rank budget, however, each new update can displace directions that earlier policies rely on. Even when a direction is preserved, the shared backbone's response along it may already differ from the response an earlier action head was trained to use. We propose BasisMerge, a framework that uses the accumulated update as the reference for merging and each source update as the reference for execution. Du...

</details>

<details>
<summary>Share</summary>

```
BasisMerge: Continual Merging of Vision-Language-Action Policies with Protected Singular Subspaces

Merging multi-task vision-language-action (VLA) policies adapted from a common base lets a robot acquire new skills without jointly retraining its backbone on earlier demonstrations.

arXiv: https://arxiv.org/abs/2612.47872
Project page: https://basismerge.github.io/

#VLA #robotics
```

</details>

---

### [MidRobo: Verifiable Data Synthesis and Mid-Training for Embodied Coding Agents](https://arxiv.org/abs/2612.43021)

**Authors:** Hengyu Shi, Cuijie Xu, Yaqing Sheng, Junhao Su, Tianyang Han et al. (13 authors)

**Published:** 2026-12-26 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.43021) | [PDF](https://arxiv.org/pdf/2612.43021) | [Project Page](https://humyushi.github.io/MidRobo/) | [Code](https://github.com/HumyuShi/MidRobo)

<details>
<summary>Abstract</summary>

Pre-trained multimodal foundation models excel at visual reasoning and coding, making executable code a natural hardware-agnostic interface for robot control. Yet general pre-training involves no physical robot interaction. Models are rarely trained to map visual observations into closed-loop 3D action trajectories or adapt to execution feedback, leaving a wide distribution gap before physical manipulation. Existing Vision-Language-Action (VLA) models and open-weight robot agents largely rely on teacher distillation or in-domain post-training coupled to target evaluation setups to cross this g...

</details>

<details>
<summary>Share</summary>

```
MidRobo: Verifiable Data Synthesis and Mid-Training for Embodied Coding Agents

Pre-trained multimodal foundation models excel at visual reasoning and coding, making executable code a natural hardware-agnostic interface for robot control.

arXiv: https://arxiv.org/abs/2612.43021
Project page: https://humyushi.github.io/MidRobo/
Code: https://github.com/HumyuShi/MidRobo

#VLA #robotics
```

</details>

---

### [LFO-BTG: A Symbolic Connection Approach for Decoupling Probabilistic VLM Planning and Execution via First-Principles Skills and Typed Behavior Trees](https://arxiv.org/abs/2612.50728)

**Authors:** Yoshihiro Sato, Sunhwi Kang, Katsushi Ikeuchi

**Published:** 2026-12-31 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.50728) | [PDF](https://arxiv.org/pdf/2612.50728) | [Code](https://github.com/katsushi-ikeuchi/LFO-BTG)

<details>
<summary>Abstract</summary>

End-to-end Vision-Language-Action (VLA) models face high data costs, non-determinism, and fine-tuning requirements for real-world deployment. Previously, we developed Operation Builder with the TSS framework, decoupling LLM planning from execution via a human-readable behavior tree. Because earlier LLMs could not reliably compose long-horizon trees from fine-grained skills, Operation Builder required macro-skills (task-cohesions) whose operand parameters were learned from human demonstrations via Learning from Observation (LfO). Leveraging recent Vision-Language Models (VLMs), we propose LFO-B...

</details>

<details>
<summary>Share</summary>

```
LFO-BTG: A Symbolic Connection Approach for Decoupling Probabilistic VLM Planning and Execution via First-Principles Skills and Typed Behavior Trees

End-to-end Vision-Language-Action (VLA) models face high data costs, non-determinism, and fine-tuning requirements for real-world deployment.

arXiv: https://arxiv.org/abs/2612.50728
Code: https://github.com/katsushi-ikeuchi/LFO-BTG

#VLA #robotics
```

</details>

---

### [SnakeVLA: A Vision-Language-Action Model for Snake Robots](https://arxiv.org/abs/2612.50583)

**Authors:** Yongdong Wang, Yuya Shimizu, Yusheng Wang, Jiaxu Wu, Tetsushi Kamegawa et al. (11 authors)

**Published:** 2026-12-31 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.50583) | [PDF](https://arxiv.org/pdf/2612.50583)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models for wheeled, legged and aerial robots generally assume a base that carries the camera and follows a velocity command. Snake robots, which can enter narrow spaces in collapsed buildings, have no such base, and their joints swing the camera during locomotion. In this paper, we present SnakeVLA, the first VLA model for snake robots. A vision-language model trained from the low viewpoint of the snake robot finds the target of a natural language instruction in the image of the head camera. The target is expressed with respect to the axis of the whole body, which...

</details>

<details>
<summary>Share</summary>

```
SnakeVLA: A Vision-Language-Action Model for Snake Robots

Vision-Language-Action (VLA) models for wheeled, legged and aerial robots generally assume a base that carries the camera and follows a velocity command.

arXiv: https://arxiv.org/abs/2612.50583

#VLA #robotics
```

</details>

---

### [FlowTether: Online Policy Distillation for Flow-Matching Vision-Language-Action Models under Nested Drift](https://arxiv.org/abs/2612.50536)

**Authors:** Jingliang Gu

**Published:** 2026-12-31 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.50536) | [PDF](https://arxiv.org/pdf/2612.50536)

<details>
<summary>Abstract</summary>

Online policy distillation transfers manipulation skills from large vision-language-action (VLA) teachers into compact students during interaction, yet flow-matching VLAs suffer from nested drift across two coupled clocks: local errors in the inner continuous-time denoising loop compound across multi-step integration and cascade through the outer physical control loop into state drift and stalled rollouts. We propose FlowTether, an online policy distillation framework that pairs dual-scale continuous supervision with regulated rollout collection without modifying the student architecture or na...

</details>

<details>
<summary>Share</summary>

```
FlowTether: Online Policy Distillation for Flow-Matching Vision-Language-Action Models under Nested Drift

Online policy distillation transfers manipulation skills from large vision-language-action (VLA) teachers into compact students during interaction, yet flow-matching VLAs suffer from nested drift across two coupled cl...

arXiv: https://arxiv.org/abs/2612.50536

#VLA #robotics
```

</details>

---

### [MemoWrist: Spatial Memory for Real-Time Robot Manipulation with a Single Wrist Camera](https://arxiv.org/abs/2612.49995)

**Authors:** Hsuan-I Ho, Can Zhang, Yu-Chiang Frank Wang, GimHee Lee

**Published:** 2026-12-31 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.49995) | [PDF](https://arxiv.org/pdf/2612.49995) | [Project Page](https://memowrist.github.io)

<details>
<summary>Abstract</summary>

Most vision-language-action (VLA) policies rely on external cameras for broad scene coverage, which assumes a fixed setup and limits deployment in unfamiliar and unstructured environments. While a single wrist camera removes this infrastructure requirement, its narrow field of view and frequent occlusions leave the policy without sufficient context to plan beyond the current view. We introduce MemoWrist, a fine-tuning and deployment framework based on the insight that scene context can persist in spatial memory even when it disappears from view. From a short wrist-camera scan before execution,...

</details>

<details>
<summary>Share</summary>

```
MemoWrist: Spatial Memory for Real-Time Robot Manipulation with a Single Wrist Camera

Most vision-language-action (VLA) policies rely on external cameras for broad scene coverage, which assumes a fixed setup and limits deployment in unfamiliar and unstructured environments.

arXiv: https://arxiv.org/abs/2612.49995
Project page: https://memowrist.github.io

#VLA #robotics
```

</details>

---

### [Interject: Measuring the Value of Interrupting a Robot Policy](https://arxiv.org/abs/2612.48327)

**Authors:** Ziying Song, Zejian Kang, Lei Yang, Lin Liu, Shaoqing Xu et al. (11 authors)

**Published:** 2026-12-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.48327) | [PDF](https://arxiv.org/pdf/2612.48327) | [Project Page](https://modaxiansheng.github.io/Interject-Project/)

<details>
<summary>Abstract</summary>

A language model can correct a vision-language-action (VLA) policy at run time, but an episode that succeeds after a correction does not show that the correction helped. The policy may have recovered on its own, and the supervisor may only know its tasks. We introduce Interject, a protocol that measures what an interruption adds to a frozen VLA. From one simulator state it runs every correction and an uninterrupted continuation under the same deadline, and credits only the margin over a second, fresh continuation. In closed loop it pairs whole episodes from the same start and adds a task looku...

</details>

<details>
<summary>Share</summary>

```
Interject: Measuring the Value of Interrupting a Robot Policy

A language model can correct a vision-language-action (VLA) policy at run time, but an episode that succeeds after a correction does not show that the correction helped.

arXiv: https://arxiv.org/abs/2612.48327
Project page: https://modaxiansheng.github.io/Interject-Project/

#VLA #robotics
```

</details>

---

### [CR-VLA: Compression-Robust Vision-Language-Action Models for Remote Deployment](https://arxiv.org/abs/2612.48262)

**Authors:** Chang Wu, Yuqi Zhu, Gang He, Jiahao Shi, Guancheng Quan et al. (7 authors)

**Published:** 2026-12-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.48262) | [PDF](https://arxiv.org/pdf/2612.48262)

<details>
<summary>Abstract</summary>

Under limited bandwidth, remotely deployed Vision-Language-Action (VLA) models often require visual compression to meet runtime frequency demands, which inevitably degrades perception and manipulation performance. To address this issue, we propose a Compression-Robust VLA (CR-VLA) for remote deployment, enabling fast adaptation to varying compression levels while preserving task performance. Specifically, we design a two-stage compression adapter, consisting of Compression Prior Extraction (CPE) and Compression-Aware Modulation (CAM). CPE employs a pretrained compression-adaptive extractor to...

</details>

<details>
<summary>Share</summary>

```
CR-VLA: Compression-Robust Vision-Language-Action Models for Remote Deployment

Under limited bandwidth, remotely deployed Vision-Language-Action (VLA) models often require visual compression to meet runtime frequency demands, which inevitably degrades perception and manipulation performance.

arXiv: https://arxiv.org/abs/2612.48262

#VLA #robotics
```

</details>

---

### [Deixis: Following Counterfactual Robot Instructions through Two Points](https://arxiv.org/abs/2612.46275)

**Authors:** Zijie Jin, Shuai Zhao, Chaomin Huang, Haoran Tao, Tianchi Xu et al. (8 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.CL, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; project page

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

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; code repo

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

### [S$^2$Ctrl: Speculative Steering for Non-Blocking VLA Control](https://arxiv.org/abs/2612.45130)

**Authors:** Chujie Wang, Yuhao Pan, Sibo He, Zien Wang, Wenchao Xu et al. (7 authors)

**Published:** 2026-12-28 (updated 2026-12-30) | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.45130) | [PDF](https://arxiv.org/pdf/2612.45130) | [Project Page](https://chujie-wang.github.io/S2Ctrl/)

<details>
<summary>Abstract</summary>

General-purpose vision-language models (VLMs) offer strong semantic understanding and reasoning, yet their high inference latency and potential for harmful interventions limit their deployment in real-time robot control. We introduce S$^2$Ctrl, a speculative steering framework for non-blocking vision-language-action (VLA) control. While the VLA continuously executes actions, S$^2$Ctrl employs an independent VLM for asynchronous lookahead reasoning and a lightweight Cross-Temporal Semantic Alignment (CTSA) module to selectively apply external steering signals based on the current execution stat...

</details>

<details>
<summary>Share</summary>

```
S$^2$Ctrl: Speculative Steering for Non-Blocking VLA Control

General-purpose vision-language models (VLMs) offer strong semantic understanding and reasoning, yet their high inference latency and potential for harmful interventions limit their deployment in real-time robot control.

arXiv: https://arxiv.org/abs/2612.45130
Project page: https://chujie-wang.github.io/S2Ctrl/

#VLA #robotics
```

</details>

---

### [PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps](https://arxiv.org/abs/2612.43639)

**Authors:** Dongyoon Hwang, Dongjin Kim, Byungkun Lee, Kyungmin Lee, Dohyun Lee et al. (8 authors)

**Published:** 2026-12-27 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.43639) | [PDF](https://arxiv.org/pdf/2612.43639) | [Project Page](https://godnpeter.github.io/PointmapVLA-projectpage/)

<details>
<summary>Abstract</summary>

Vision-language-action models (VLAs) often struggle with precise manipulation because image observations do not directly provide the metric 3D geometry of the physical environment. We introduce PointmapVLA, the first VLA pretrained at scale with robot-centric pointmaps for joint 3D spatial understanding and robot control. Because pretrained VLM backbones lack a prior for interpreting pointmaps, we jointly pretrain on pointmap-augmented robot demonstrations and 3D spatial VQA, supervising 3D grounding, metric localization, and spatial relation reasoning alongside action prediction. To support t...

</details>

<details>
<summary>Share</summary>

```
PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps

Vision-language-action models (VLAs) often struggle with precise manipulation because image observations do not directly provide the metric 3D geometry of the physical environment.

arXiv: https://arxiv.org/abs/2612.43639
Project page: https://godnpeter.github.io/PointmapVLA-projectpage/

#VLA #robotics
```

</details>

---

### [Don't Wait for the Brain: Latency-Aware Plan Prefetching and Re-grounding for Hierarchical VLA Agents](https://arxiv.org/abs/2612.41960)

**Authors:** Junyan Liu, Cheng Peng, Song Hu, Kun Zou, Peijie Huang et al. (8 authors)

**Published:** 2026-12-25 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.41960) | [PDF](https://arxiv.org/pdf/2612.41960) | [Code](https://github.com/liuforge/dont-wait-for-the-brain)

<details>
<summary>Abstract</summary>

Hierarchical robot agents pair a slow vision-language planner with a fast vision-language-action (VLA) policy. If the robot waits for each plan, planner latency multiplies completion time; if it plans ahead, cached plans carry stale coordinates and lookahead the planner does not yet know. We present a scheduler that needs no retraining of planner or VLA and requests plans before they are needed, chooses how far ahead to plan from the planner's lookahead accuracy, the remaining time and the latency, and re-grounds cached subgoals on the current image at adoption. A strong alternative is to sele...

</details>

<details>
<summary>Share</summary>

```
Don't Wait for the Brain: Latency-Aware Plan Prefetching and Re-grounding for Hierarchical VLA Agents

Hierarchical robot agents pair a slow vision-language planner with a fast vision-language-action (VLA) policy.

arXiv: https://arxiv.org/abs/2612.41960
Code: https://github.com/liuforge/dont-wait-for-the-brain

#VLA #robotics
```

</details>

---

### [Evolving Physics Simulators via Next-Frame Prediction with Agent Swarms](https://arxiv.org/abs/2612.51061)

**Authors:** Lunjun Zhang, Jimmy Ba

**Published:** 2026-12-31 | **Categories:** cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

**Also relevant to:** World Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.51061) | [PDF](https://arxiv.org/pdf/2612.51061) | [Project Page](https://www.cs.toronto.edu/~lunjun/evolving-physics-simulators/)

<details>
<summary>Abstract</summary>

Humans develop a mechanistic model of the physical world through interpretable theories, and improve them with data using the scientific method. Video world models also improve with data, but store their knowledge in weights rather than verifiable symbolic laws. How can a physics simulator, which expresses such laws in code, learn from data as well? We show that a physics simulator can be evolved by minimizing next-frame prediction error on real-world robot videos, with agent swarms in place of gradient descent. The agents reconstruct a 3D world from past frames, unroll the robot's next action...

</details>

<details>
<summary>Share</summary>

```
Evolving Physics Simulators via Next-Frame Prediction with Agent Swarms

Humans develop a mechanistic model of the physical world through interpretable theories, and improve them with data using the scientific method.

arXiv: https://arxiv.org/abs/2612.51061
Project page: https://www.cs.toronto.edu/~lunjun/evolving-physics-simulators/

#VLA #robotics
```

</details>

---

### [StateKV: Visibility-Aware KV Cache Management for Vision-Language-Action Policies](https://arxiv.org/abs/2612.50662)

**Authors:** Xuji Zhang

**Published:** 2026-12-31 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.50662) | [PDF](https://arxiv.org/pdf/2612.50662)

<details>
<summary>Abstract</summary>

We study bounded visual memory for history-dependent Vision-Language-Action (VLA) manipulation in simulation on RoboMME. On RoboMME, the released uniform frame-sampling baseline (FrameSamp+Modul) retained a relevant evidence frame in 356 of 388 test failures outside InsertPeg, yet still chose the wrong object in 277 of 278 validation failures across eight selection tasks and dropped from 65.7% to 20.6% under a 300-step static wait. We propose StateKV, a visibility-aware key-value (KV) cache manager that bounds the active memory payload exposed to the policy reader. StateKV stores pre-occlusion...

</details>

<details>
<summary>Share</summary>

```
StateKV: Visibility-Aware KV Cache Management for Vision-Language-Action Policies

We study bounded visual memory for history-dependent Vision-Language-Action (VLA) manipulation in simulation on RoboMME.

arXiv: https://arxiv.org/abs/2612.50662

#VLA #robotics
```

</details>

---

### [ARMS: Alarm-triggered Routing with Matched Supervision for Frozen Vision-Language-Action Policies](https://arxiv.org/abs/2612.50263)

**Authors:** Jianyu Chen, Chenyang Jiang, Junyu Long, Guoying Sun, Yandong Guo et al. (11 authors)

**Published:** 2026-12-31 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.50263) | [PDF](https://arxiv.org/pdf/2612.50263)

<details>
<summary>Abstract</summary>

Frozen vision-language-action (VLA) policies exhibit complementary strengths across stages of a manipulation rollout. However, a failure configuration can challenge both policies, leaving a simple handoff ineffective. Our key insight is to compare candidate policies at the post-recovery state that corrective intervention actually produces, where the next VLA must resume control. We present ARMS (Alarm-triggered Routing with Matched Supervision), which couples bounded VLM-based recovery with matched counterfactual supervision to route frozen VLA policies. SAFER-accel combines SAFE and accel int...

</details>

<details>
<summary>Share</summary>

```
ARMS: Alarm-triggered Routing with Matched Supervision for Frozen Vision-Language-Action Policies

Frozen vision-language-action (VLA) policies exhibit complementary strengths across stages of a manipulation rollout.

arXiv: https://arxiv.org/abs/2612.50263

#VLA #robotics
```

</details>

---

### [A Budget-Adaptive Deployment Framework for On-Device Vision-Language-Action Models with Mixed Precision](https://arxiv.org/abs/2612.49644)

**Authors:** Seongjin Yun, Seungtae Hong, Jeong-Si Kim

**Published:** 2026-12-31 | **Categories:** cs.RO, cs.PF | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.49644) | [PDF](https://arxiv.org/pdf/2612.49644)

<details>
<summary>Abstract</summary>

As a software-defined mobile robot changes its mission, the memory budget for its vision-language-action policy changes. The policy should lose little success rate at any budget while its inference time should not change. However, the precision of the action module often follows a fixed rule although the suitable rule depends on the budget and the location of the sensitive layers in each policy. To address this problem, we propose a framework that co-designs bit allocation and on-device runtime for both requirements. The allocation needs no such rule and reserves memory for the layers with the...

</details>

<details>
<summary>Share</summary>

```
A Budget-Adaptive Deployment Framework for On-Device Vision-Language-Action Models with Mixed Precision

As a software-defined mobile robot changes its mission, the memory budget for its vision-language-action policy changes.

arXiv: https://arxiv.org/abs/2612.49644

#VLA #robotics
```

</details>

---

### [When the Robot's Eye is Captured: Diagnosing and Suppressing Object-Anchored Visual Shortcuts in Deployed Robot Foundation Models](https://arxiv.org/abs/2612.48454)

**Authors:** Xiyue Xu, Xuanhan Wang, Taotao Lu, Duo Peng, Pengpeng Zeng et al. (9 authors)

**Published:** 2026-12-30 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.48454) | [PDF](https://arxiv.org/pdf/2612.48454)

<details>
<summary>Abstract</summary>

Robot foundation models (RFMs) have made remarkable progress in general-purpose robotic manipulation, yet our empirical analysis shows that such models acquire object-anchored visual shortcuts, driven by the frequent co-occurrence of affordance-rich objects with contact-rich actions in training data. In open-world settings, these objects often appear only as task-irrelevant distractors, capturing attention and degrading manipulation sharply.To address this issue, we introduce COPC (Contact-Object Preference Calibrator), a training-free plug-in for any RFM that redirects robot from contact-obje...

</details>

<details>
<summary>Share</summary>

```
When the Robot's Eye is Captured: Diagnosing and Suppressing Object-Anchored Visual Shortcuts in Deployed Robot Foundation Models

Robot foundation models (RFMs) have made remarkable progress in general-purpose robotic manipulation, yet our empirical analysis shows that such models acquire object-anchored visual shortcuts, driven by the frequent...

arXiv: https://arxiv.org/abs/2612.48454

#VLA #robotics
```

</details>

---

### [Robustness Margins for Local Visual Perturbations in Vision-Language-Action Policies with Flow Matching](https://arxiv.org/abs/2612.47505)

**Authors:** Matthew H. Taylor, Hongzhan Yu, Sicun Gao

**Published:** 2026-12-30 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.47505) | [PDF](https://arxiv.org/pdf/2612.47505)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies often remain effective under visual disturbances such as changes in lighting, but it is not well understood why their behavior is insensitive to some perturbations and highly sensitive to others. As a first step toward understanding this robustness, we study a more local question: given a fixed observation and a perturbation to its visual conditioning, how much can the distribution of executed action chunks change? We formulate this question probabilistically and derive a local bound on the shift of the action distribution under small perturbations. The bo...

</details>

<details>
<summary>Share</summary>

```
Robustness Margins for Local Visual Perturbations in Vision-Language-Action Policies with Flow Matching

Vision-language-action (VLA) policies often remain effective under visual disturbances such as changes in lighting, but it is not well understood why their behavior is insensitive to some perturbations and highly sens...

arXiv: https://arxiv.org/abs/2612.47505

#VLA #robotics
```

</details>

---

### [When and How to Apply Visual Instructions for Vision-Language-Action Models](https://arxiv.org/abs/2612.46896)

**Authors:** Aleksander Wojsz, Franciszek Sobota, Marek Cygan, Markus Wulfmeier, Mateusz Wyszyński

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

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

### [Paidex: Dense Interaction Caption is All You Need](https://arxiv.org/abs/2612.44304)

**Authors:** Primotion Team, Shiyi Liang, Xinpan Meng, Tong Lin, Haisen He et al. (16 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.44304) | [PDF](https://arxiv.org/pdf/2612.44304) | [Project Page](https://primotion-ai.github.io/Paidex/)

<details>
<summary>Abstract</summary>

What limits the scalability of dexterous manipulation pretraining from egocentric human demonstrations? A single task description can span many hand movements, allowing a policy to predict actions from visual cues alone. More videos may reinforce these shortcuts and limit generalization. We introduce Paidex, a vision-language-action model pretrained on approximately 200,000 hours of egocentric human demonstrations. We align hand trajectories with automatically generated Dense Interaction Captions describing the scene and each hand's actions and targets. These captions distinguish actions withi...

</details>

<details>
<summary>Share</summary>

```
Paidex: Dense Interaction Caption is All You Need

What limits the scalability of dexterous manipulation pretraining from egocentric human demonstrations?

arXiv: https://arxiv.org/abs/2612.44304
Project page: https://primotion-ai.github.io/Paidex/

#VLA #robotics
```

</details>

---

### [CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object](https://arxiv.org/abs/2612.42946)

**Authors:** Sunny Raj, Sumit Kumar Jha

**Published:** 2026-12-26 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.42946) | [PDF](https://arxiv.org/pdf/2612.42946) | [Code](https://github.com/sunnyraj10411/CRANE)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models can perform many manipulation tasks from text prompts, but they need large demonstration datasets and fine-tuning for each robot and setting. They are often brittle when the robot, camera placement or scene changes. We present CRANE, a training-free alternative, in which an off-the-shelf vision-language model (VLM) controls a low-cost robot arm through an agent harness. The harness hides joint-level control behind a small set of high-level functions. The VLM plans the task, guides the gripper by visual feedback, and checks progress. Deterministic code handle...

</details>

<details>
<summary>Share</summary>

```
CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object

Vision-language-action (VLA) models can perform many manipulation tasks from text prompts, but they need large demonstration datasets and fine-tuning for each robot and setting.

arXiv: https://arxiv.org/abs/2612.42946
Code: https://github.com/sunnyraj10411/CRANE

#VLA #robotics
```

</details>

---

### [LIBERO-Lens: Benchmarking Vision-Language-Action Models under Lens Contamination](https://arxiv.org/abs/2612.42555)

**Authors:** Shangquan Sun, Ting Gong, Zhirui Liu, Jiangang Wang, Xinran Qin et al. (8 authors)

**Published:** 2026-12-26 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.42555) | [PDF](https://arxiv.org/pdf/2612.42555)

<details>
<summary>Abstract</summary>

Robot cameras look through lenses and covers that collect water drops, condensation, and dust. Such contamination stays on the lens for a whole episode and can differ between the external and the wrist camera, yet robustness benchmarks for vision-language-action (VLA) models perturb whole frames or the scene. We introduce LIBERO-Lens, a benchmark that adds seeded, lens-attached contamination to LIBERO while keeping its tasks, initial states, dynamics, and official success criterion. It renders raindrops, condensation, and dust at three severities with two separately implemented renderers, plus...

</details>

<details>
<summary>Share</summary>

```
LIBERO-Lens: Benchmarking Vision-Language-Action Models under Lens Contamination

Robot cameras look through lenses and covers that collect water drops, condensation, and dust.

arXiv: https://arxiv.org/abs/2612.42555

#VLA #robotics
```

</details>

---

### [Narua-0: An Agentic-Native Model for Embodied Navigation](https://arxiv.org/abs/2612.42510)

**Authors:** Xiao Liu, Yifan Du, Minghui Jia, Jianghao Leng, Xiongji Yang et al. (9 authors)

**Published:** 2026-12-26 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.42510) | [PDF](https://arxiv.org/pdf/2612.42510) | [Code](https://github.com/Evoverse-Lab/Narua-0)

<details>
<summary>Abstract</summary>

Agentic navigation offers a clear path toward general embodied navigation. Prior systems, however, still rely either on end-to-end vision-language-action (VLA) models trained on millions of samples or on closed frontier models hosted in the cloud that prevent onboard deployment. We introduce Narua-0, the first agentic-native navigation model built inside an embodied harness. Inside this harness, Narua-0 plans, observes, and recovers from errors without remote models or dense action prediction, while remaining compact enough for onboard deployment. To collect closed-loop supervision over long r...

</details>

<details>
<summary>Share</summary>

```
Narua-0: An Agentic-Native Model for Embodied Navigation

Agentic navigation offers a clear path toward general embodied navigation.

arXiv: https://arxiv.org/abs/2612.42510
Code: https://github.com/Evoverse-Lab/Narua-0

#VLA #robotics
```

</details>

---

### [TrajScale-VLA: Trajectory Aligned Scale Autoregressive Action Generation for Vision-Language-Action Models](https://arxiv.org/abs/2612.42222)

**Authors:** Feihong Zhang, Yinuo Wang, Shiqi Liu, Zeyu He, Maanping Shao et al. (14 authors)

**Published:** 2026-12-25 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.42222) | [PDF](https://arxiv.org/pdf/2612.42222)

<details>
<summary>Abstract</summary>

Autoregressive vision-language-action models (VLAs) rely on action tokenization to represent continuous trajectories as discrete sequences for prediction. A key challenge is that fine-grained action tokens preserve control precision but lead to long autoregressive sequences, while hierarchical tokenization can shorten decoding but does not inherently determine how trajectory information should be organized across scales. Existing tokenizers impose an ordering or multi-scale grouping on action tokens, but do not explicitly align each token group with the trajectory structure it is expected to r...

</details>

<details>
<summary>Share</summary>

```
TrajScale-VLA: Trajectory Aligned Scale Autoregressive Action Generation for Vision-Language-Action Models

Autoregressive vision-language-action models (VLAs) rely on action tokenization to represent continuous trajectories as discrete sequences for prediction.

arXiv: https://arxiv.org/abs/2612.42222

#VLA #robotics
```

</details>

---

### [Decoupled Counterfactual Action Distillation: Resolving the Debiasing-Manipulation Conflict in Vision-Language-Action Models](https://arxiv.org/abs/2612.41990)

**Authors:** Jinyi Li, Jingbo Wang, Xuemiao Xu, Zilai Wang, Yiyang Yao et al. (7 authors)

**Published:** 2026-12-25 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.41990) | [PDF](https://arxiv.org/pdf/2612.41990)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies achieve high in-distribution accuracy, yet often fall back on vision shortcuts under counterfactual instructions, executing familiar scene-specific behaviors instead of acting on the requested target. Uniform action-space guidance strengthens language conditioning, but creates a debiasing-manipulation conflict that corrupts gripper commands, inflates wrist rotation, and over-accelerates nominal reaches. We propose Decoupled Counterfactual Action Distillation (DeCAD), which combines expert imitation with bounded counterfactual targets on open-gripper frames...

</details>

<details>
<summary>Share</summary>

```
Decoupled Counterfactual Action Distillation: Resolving the Debiasing-Manipulation Conflict in Vision-Language-Action Models

Vision-language-action (VLA) policies achieve high in-distribution accuracy, yet often fall back on vision shortcuts under counterfactual instructions, executing familiar scene-specific behaviors instead of acting on...

arXiv: https://arxiv.org/abs/2612.41990

#VLA #robotics
```

</details>

---

### [Adversarially Robust Failure Monitoring for Vision--Language--Action Policies](https://arxiv.org/abs/2612.48217)

**Authors:** Amirmohammad Farzaneh, Osvaldo Simeone

**Published:** 2026-12-30 | **Categories:** stat.ML, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.48217) | [PDF](https://arxiv.org/pdf/2612.48217)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies map camera images and natural-language instructions to robot actions, enabling a single model to perform a wide range of manipulation tasks. Runtime failure monitors are needed to promptly detect executions that are likely to be unsuccessful without repeatedly interrupting successful ones. Existing monitors, such as SAFE, control the probability of a false alarm via conformal calibration, assuming that successful calibration and test rollouts are exchangeable. However, this guarantee may not hold under inference-time adversarial attacks to the VLA, which i...

</details>

<details>
<summary>Share</summary>

```
Adversarially Robust Failure Monitoring for Vision--Language--Action Policies

Vision-language-action (VLA) policies map camera images and natural-language instructions to robot actions, enabling a single model to perform a wide range of manipulation tasks.

arXiv: https://arxiv.org/abs/2612.48217

#VLA #robotics
```

</details>

---

### [Why does $π_0$ forget to speak? Model stitching locates different captioning failures in $π_0$ and $π_{0.5}$](https://arxiv.org/abs/2612.47722)

**Authors:** Raahim Arbaz, Muhammad Ibrahim Khalid, Walid Khalid, Eury Raza, Daneyal Rafique et al. (6 authors)

**Published:** 2026-12-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.47722) | [PDF](https://arxiv.org/pdf/2612.47722)

<details>
<summary>Abstract</summary>

Fine-tuning a vision-language model (VLM) into a vision-language-action model (VLA) for robot control often costs the model its language output. Three descendants of PaliGemma show this: $π_0$ and $π_0$-FAST write no COCO captions, and yet $π_{0.5}$ captions when asked a plain question - which naturally begs the question: where in the network is the loss? We use functional diffing with the parent as a fixed reader to swap each descendant's output layers into PaliGemma, feed its intermediate hidden states into PaliGemma's upper layers through linear maps, and probe those states for image conten...

</details>

<details>
<summary>Share</summary>

```
Why does $π_0$ forget to speak? Model stitching locates different captioning failures in $π_0$ and $π_{0.5}$

Fine-tuning a vision-language model (VLM) into a vision-language-action model (VLA) for robot control often costs the model its language output.

arXiv: https://arxiv.org/abs/2612.47722

#VLA #robotics
```

</details>

---

### [When the Gate Does Not Gate: Bounded Memory Injection with Normalized Direction for Vision-Language-Action Models](https://arxiv.org/abs/2612.46477)

**Authors:** Huawei Ji, Siting Wang, Yuanhao Sun, Lei Ren, Kun Zhan et al. (8 authors)

**Published:** 2026-12-29 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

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

### [It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers](https://arxiv.org/abs/2612.51119)

**Authors:** Zengyi Wo, Yukang Cao, Shiyu Zhang, Zeyu Lou, Chengjing Yuan et al. (11 authors)

**Published:** 2026-12-31 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.51119) | [PDF](https://arxiv.org/pdf/2612.51119)

<details>
<summary>Abstract</summary>

A failed trial reveals where a vision-language-action (VLA) policy struggles but offers no example of a better action. We introduce RoboITT, a post-training method that replays a failed trial at two points. A proactive takeover teaches prevention before the first visible error. A reactive takeover teaches recovery at error onset. We reset and replay to the selected state. In simulation, the frozen policy or a program supplies new actions. On hardware, the policy or a human takes over. We mask replayed actions and local defects, train on the remaining segments alongside demonstrations and earli...

</details>

<details>
<summary>Share</summary>

```
It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers

A failed trial reveals where a vision-language-action (VLA) policy struggles but offers no example of a better action.

arXiv: https://arxiv.org/abs/2612.51119

#VLA #robotics
```

</details>

---

### [CFG-DAgger: Learning from Corrections, Steering Away from Mistakes](https://arxiv.org/abs/2612.51021)

**Authors:** Xi Zhang, Caicheng Wang, Ziyuan Qin, Shuo Li, Zipeng Ye et al. (6 authors)

**Published:** 2026-12-31 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.51021) | [PDF](https://arxiv.org/pdf/2612.51021)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) flow policies fine-tuned by imitation drift into uncovered states. Interactive methods like HG-DAgger imitate expert corrections while discarding failed autonomous rollouts, whereas critic-based methods like RECAP retain failures at the cost of critic overhead and noisy advantage labels under high failure rates. We show that teleoperation-free failed rollouts yield nearly free gains when expert corrections are scarce. Our \collection{} protocol marks a pre-failure branch point on every failure to extract a local negative deviation, reserving teleoperated correction...

</details>

<details>
<summary>Share</summary>

```
CFG-DAgger: Learning from Corrections, Steering Away from Mistakes

Vision-language-action (VLA) flow policies fine-tuned by imitation drift into uncovered states.

arXiv: https://arxiv.org/abs/2612.51021

#VLA #robotics
```

</details>

---

### [Serving π0.5 on One Intel Arc Pro B70: Accuracy, Latency and Moving Scenes](https://arxiv.org/abs/2612.50598)

**Authors:** Marcin Spoczynski, Selvakumar Panneer, Alexander Heinecke

**Published:** 2026-12-31 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.50598) | [PDF](https://arxiv.org/pdf/2612.50598)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies such as π0.5 are reported on NVIDIA GPUs and evaluated with the world paused during inference. We ask whether one Intel Arc Pro B70 GPU can serve π0.5 at published accuracy in real time, and what limits success on moving scenes. With vla.cpp's SYCL backend, graph replay and epilogue fusion, the engine answers in 52.8 ms (p50, 10 denoise steps, BF16) and in 24.0 ms with a hybrid of a FoldQuant W4A4 prefix and a 2-bit action expert. The RTX 5090 is a much faster card, with 2.9x the memory bandwidth and 2.5x the board power, yet the hybrid's engine latency is...

</details>

<details>
<summary>Share</summary>

```
Serving π0.5 on One Intel Arc Pro B70: Accuracy, Latency and Moving Scenes

Vision-language-action (VLA) policies such as π0.5 are reported on NVIDIA GPUs and evaluated with the world paused during inference.

arXiv: https://arxiv.org/abs/2612.50598

#VLA #robotics
```

</details>

---

### [Generalization Across Reference Sequences in Transformer-Based Quadrotor Motor Control](https://arxiv.org/abs/2612.49425)

**Authors:** Zakaria Lemhaouri

**Published:** 2026-12-30 | **Categories:** cs.RO, cs.LG, eess.SY | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.49425) | [PDF](https://arxiv.org/pdf/2612.49425)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models are gaining increasing attention in aerial robotics. In existing approaches, these models can interpret visual observations and natural language instructions to generate reference waypoints, while a separate autopilot handles stabilization and trajectory tracking. In this letter, we investigate the capability of a lightweight Transformer, a fundamental building block of VLA models, to perform low-level quadrotor control as a first step toward a unified navigation and flight control architecture. Through imitation learning, the Transformer learns from a Koopm...

</details>

<details>
<summary>Share</summary>

```
Generalization Across Reference Sequences in Transformer-Based Quadrotor Motor Control

Vision-language-action (VLA) models are gaining increasing attention in aerial robotics.

arXiv: https://arxiv.org/abs/2612.49425

#VLA #robotics
```

</details>

---

### [RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks](https://arxiv.org/abs/2612.47917)

**Authors:** Dooyeol Koh, Yeong Sang Park, Jieyeon Woo, Yerin Kim, Sungho Jung et al. (9 authors)

**Published:** 2026-12-30 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.47917) | [PDF](https://arxiv.org/pdf/2612.47917)

<details>
<summary>Abstract</summary>

Deploying general-purpose service robots in everyday environments requires solving diverse, long-horizon tasks reliably with practical amounts of demonstration data. Monolithic end-to-end policies struggle with long-horizon compounding errors, whereas purely symbolic pipelines lack perceptual and execution adaptability. We present RoGeTA(Robot General Task AI), a hierarchical Real-to-Sim-to-Real agentic AI framework that integrates task data acquisition, physics-based scene virtualization, and physically grounded execution. Rather than relying on a single end-to-end policy for every decision,...

</details>

<details>
<summary>Share</summary>

```
RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks

Deploying general-purpose service robots in everyday environments requires solving diverse, long-horizon tasks reliably with practical amounts of demonstration data.

arXiv: https://arxiv.org/abs/2612.47917

#VLA #robotics
```

</details>

---

### [Where and When to Steer: Training-Free Dual-Space Guidance for Vision-Language-Action Policies](https://arxiv.org/abs/2612.45862)

**Authors:** Tong Wang, Qiang Wang, Fangyi Jiang, Donghai Shi

**Published:** 2026-12-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.45862) | [PDF](https://arxiv.org/pdf/2612.45862)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies may mistakenly reach for a familiar object even when instructed to manipulate a different one. This can happen when learned visual shortcuts link familiar scenes to demonstrated actions. Existing counterfactual action guidance (CAG) makes actions more responsive to language, but sustained guidance increases computational cost and may disrupt grasping or placement. Where should guidance act, and when should it stop? We find that brief edits to intermediate visual representations can redirect incorrect reaches, while velocity guidance can help complete manip...

</details>

<details>
<summary>Share</summary>

```
Where and When to Steer: Training-Free Dual-Space Guidance for Vision-Language-Action Policies

Vision-language-action (VLA) policies may mistakenly reach for a familiar object even when instructed to manipulate a different one.

arXiv: https://arxiv.org/abs/2612.45862

#VLA #robotics
```

</details>

---

### [LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining](https://arxiv.org/abs/2612.45830)

**Authors:** Guozhong Luo, Jun Zhang, Cheng Ge, Bing Shen, Lihui Cheng

**Published:** 2026-12-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.45830) | [PDF](https://arxiv.org/pdf/2612.45830)

<details>
<summary>Abstract</summary>

A robot following a single instruction may need to track different spatial relations as it grasps, transports, and places an object. We present LongcheerVLA-1, a vision-language-action model that combines layerwise cross-tower conditioning with gaze supervision guided by task prompts. Each of the vision-language backbone's eight full-attention layers supplies keys and values from the observation prefix to a corresponding block in a flow-matching action expert. We train a gaze teacher on robot demonstrations with region annotations for selected frames. Given the same frame, a grasp prompt direc...

</details>

<details>
<summary>Share</summary>

```
LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining

A robot following a single instruction may need to track different spatial relations as it grasps, transports, and places an object.

arXiv: https://arxiv.org/abs/2612.45830

#VLA #robotics
```

</details>

---

### [PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377)

**Authors:** Chongyu Fan, Gaowen Liu, Ramana Rao Kompella, Sijia Liu

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.45377) | [PDF](https://arxiv.org/pdf/2612.45377)

<details>
<summary>Abstract</summary>

Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control. End-to-end policies, i.e., vision-language-action models (VLAs) and world-action models (WAMs), entangle 3D geometry and kinematics inside their weights and degrade under spatial perturbations. Frontier-model agents incur high API costs and latency. Compact vision-language model (VLM) agents rely on external SAM 3 detectors and auxiliary VLAs, or discretize outputs into coarse step tokens. We introduce PodeRUA, a robot-use agent (RUA) built on code at every stage...

</details>

<details>
<summary>Share</summary>

```
PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents

Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control.

arXiv: https://arxiv.org/abs/2612.45377

#VLA #robotics
```

</details>

---

### [CAPO: Real-World Reinforcement Learning for VLA via Corrective Adjoint Policy Optimization](https://arxiv.org/abs/2612.44465)

**Authors:** Guojin Zhong, Weiyao Zhang, Xingyao Lin, Tianyi Lu, Shengqi Xu et al. (8 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.44465) | [PDF](https://arxiv.org/pdf/2612.44465)

<details>
<summary>Abstract</summary>

Human-in-the-Loop Reinforcement Learning (HiL-RL) offers a practical route for adapting Vision-Language-Action (VLA) models through real-world interaction guided by human interventions. Yet effectively leveraging these interventions remains challenging, their corrective signals must first support informative value learning and then be translated into effective updates of the VLA's multi-step flow policy. To address these challenges, we propose Corrective Adjoint Policy Optimization (CAPO), a real-world RL framework that couples Corrective Value Learning (CVL) with Adjoint-based Policy Optimiza...

</details>

<details>
<summary>Share</summary>

```
CAPO: Real-World Reinforcement Learning for VLA via Corrective Adjoint Policy Optimization

Human-in-the-Loop Reinforcement Learning (HiL-RL) offers a practical route for adapting Vision-Language-Action (VLA) models through real-world interaction guided by human interventions.

arXiv: https://arxiv.org/abs/2612.44465

#VLA #robotics
```

</details>

---

### [ACA: Adaptive Action Chunking for Efficient Vision-Language-Action Asynchronous Inference](https://arxiv.org/abs/2612.44403)

**Authors:** Sifan Zhou, Ao Li, Hongbo Gao, Yicheng Tang, Yumeng Ji et al. (11 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.44403) | [PDF](https://arxiv.org/pdf/2612.44403)

<details>
<summary>Abstract</summary>

In real-time vision-language-action (VLA) execution, adaptive action chunking determines not only how long the robot executes without new feedback, but also the time window available to hide the latency of the next asynchronous inference. Given the selected chunk length, the inference start time must be carefully scheduled: starting too early leads to stale observations and premature results that remain buffered until handover, whereas starting too late risks delaying the next prediction and stalling robot execution. We present ACA, a training-free framework for Adaptive Action Chunking for VL...

</details>

<details>
<summary>Share</summary>

```
ACA: Adaptive Action Chunking for Efficient Vision-Language-Action Asynchronous Inference

In real-time vision-language-action (VLA) execution, adaptive action chunking determines not only how long the robot executes without new feedback, but also the time window available to hide the latency of the next as...

arXiv: https://arxiv.org/abs/2612.44403

#VLA #robotics
```

</details>

---

### [XMan-VLA: Training and Execution Recipes for Everyday Humanoid Manipulation](https://arxiv.org/abs/2612.44350)

**Authors:** Guodong Zhang, Fangyu Sun, Ao Shen, Tengyu Hou, Zhongyuan Liu et al. (13 authors)

**Published:** 2026-12-28 (updated 2026-12-31) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.44350) | [PDF](https://arxiv.org/pdf/2612.44350)

<details>
<summary>Abstract</summary>

Adapting a pretrained vision-language-action (VLA) model to a humanoid requires the robot to coordinate its body, identify the requested object, and recover from errors during execution. We present XMan-VLA, a three-stage system for autonomous drink retrieval on the AgiBot X2. First, we align the policy to X2's kinematics using language-conditioned motion data without images. Second, we fine-tune it on robot demonstrations with target-region supervision, action-validity masks, and a kinematic loss. Third, we align action chunks with observation timestamps, incorporate expert corrections throug...

</details>

<details>
<summary>Share</summary>

```
XMan-VLA: Training and Execution Recipes for Everyday Humanoid Manipulation

Adapting a pretrained vision-language-action (VLA) model to a humanoid requires the robot to coordinate its body, identify the requested object, and recover from errors during execution.

arXiv: https://arxiv.org/abs/2612.44350

#VLA #robotics
```

</details>

---

### [RoboNCAP: Would Your Robot Brake for a Hand? Contact, Recovery and Indirect Risk in Robot Manipulation](https://arxiv.org/abs/2612.44596)

**Authors:** Hai Yang, Anqing Jiang, Wenliang Su, Han Wang, Shuo Wang et al. (9 authors)

**Published:** 2026-12-28 (updated 2026-12-31) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.44596) | [PDF](https://arxiv.org/pdf/2612.44596) | [Project Page](https://blog.yanghai.xyz/RoboNCAP-Project/)

<details>
<summary>Abstract</summary>

A robot can finish a task by pushing past a hand. It can also turn on a stove without touching the hand resting on the burner. We introduce RoboNCAP, a simulation protocol that adapts three ideas from automotive safety assessment to manipulation: standardized encounters, paired controls and a rating limited by the weakest area. We ask whether a robot brakes for a hand, resumes work after the hand leaves, and avoids hazards mediated by objects or appliances. In RoboNCAP Mini, all 594 eligible path encounters across eight unshielded vision-language-action policies involved contact; we attributed...

</details>

<details>
<summary>Share</summary>

```
RoboNCAP: Would Your Robot Brake for a Hand? Contact, Recovery and Indirect Risk in Robot Manipulation

A robot can finish a task by pushing past a hand.

arXiv: https://arxiv.org/abs/2612.44596
Project page: https://blog.yanghai.xyz/RoboNCAP-Project/

#VLA #robotics
```

</details>

---

### [Depth-Only Adaptation of a Pretrained Vision-Language-Action Model via Paired RGB-Depth Images](https://arxiv.org/abs/2612.44319)

**Authors:** Yechan Seo, Jae Hun Hwang, Hong-In Won

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.44319) | [PDF](https://arxiv.org/pdf/2612.44319)

<details>
<summary>Abstract</summary>

Can a robot policy trained on color images perform the same tasks using depth images alone? We use paired color (RGB) and depth images to adapt the visual encoder of $π_{0.5}$, a vision-language-action model already trained on the LIBERO tasks. For each patch of a depth image, the new encoder learns to reproduce the feature vector that the original encoder assigns to the corresponding color patch. This training uses no action labels and leaves the language and action components unchanged. In 2,000 matched simulation trials, the success rates are 96.3% for depth alone and 96.2% for RGB. With im...

</details>

<details>
<summary>Share</summary>

```
Depth-Only Adaptation of a Pretrained Vision-Language-Action Model via Paired RGB-Depth Images

Can a robot policy trained on color images perform the same tasks using depth images alone?

arXiv: https://arxiv.org/abs/2612.44319

#VLA #robotics
```

</details>

---

### [FARVLA: A Force-Aligned Real2Sim2Real Pipeline with Residual Reinforcement Learning for Force-Aware VLA Models](https://arxiv.org/abs/2612.43532)

**Authors:** Jiawei Gu, Yao Li, Shikun Lyu, Yuxuan Xiao, Yanyong Zhang

**Published:** 2026-12-27 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.43532) | [PDF](https://arxiv.org/pdf/2612.43532)

<details>
<summary>Abstract</summary>

Force-aware vision-language-action (VLA) models learn contact-rich manipulation from demonstrations, but collecting additional real-world interactions for reinforcement learning (RL) is costly. Training in simulation offers a way to refine these policies, yet discrepancies between simulated and real force feedback hinder transfer. We present FARVLA, a Real2Sim2Real framework that trains a gated residual policy entirely in simulation. We replay real demonstrations in simulation and train domain-specific encoders to predict future real forces and align trends across paired trajectories. A force-...

</details>

<details>
<summary>Share</summary>

```
FARVLA: A Force-Aligned Real2Sim2Real Pipeline with Residual Reinforcement Learning for Force-Aware VLA Models

Force-aware vision-language-action (VLA) models learn contact-rich manipulation from demonstrations, but collecting additional real-world interactions for reinforcement learning (RL) is costly.

arXiv: https://arxiv.org/abs/2612.43532

#VLA #robotics
```

</details>

---

### [FakeVLA: A Probe for Analyzing Visual Representations for Robot Actions](https://arxiv.org/abs/2612.42822)

**Authors:** Yaman Yeşilnur, Ahmet Eren Çolak, Aytaç Sekmen, Muhammet Ali Şentürk, Deniz Aynur et al. (9 authors)

**Published:** 2026-12-26 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.42822) | [PDF](https://arxiv.org/pdf/2612.42822) | [Code](https://github.com/romerhomerobotics/FakeVLA)

<details>
<summary>Abstract</summary>

Frozen vision encoders are commonly evaluated through downstream probes. In robotic manipulation, however, visual representations are typically evaluated within complete visuomotor policies, making it difficult to separate representation quality from downstream control. We propose FakeVLA, a framework for probing frozen visual representations through manipulation-specific tests connecting feature geometry to action selection. FakeVLA uses nearest-neighbor (NN) retrieval to select actions from demonstrations. We introduce Drift, the distance between the end-effector positions of demonstrations...

</details>

<details>
<summary>Share</summary>

```
FakeVLA: A Probe for Analyzing Visual Representations for Robot Actions

Frozen vision encoders are commonly evaluated through downstream probes.

arXiv: https://arxiv.org/abs/2612.42822
Code: https://github.com/romerhomerobotics/FakeVLA

#VLA #robotics
```

</details>

---

### [AlterVLA: A Vision-Language-Action Model with Latent Temporal Change Prediction for Autonomous Driving](https://arxiv.org/abs/2612.46243)

**Authors:** Yihuan Wang, Zhiqi Xia, Zihe Wang, Yuqi Fan, Junjie Yao et al. (10 authors)

**Published:** 2026-12-29 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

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

### [From VLA to WAM: Rethinking Hardware Architecture Design for Embodied AI](https://arxiv.org/abs/2612.43411)

**Authors:** Zeyu Guo, He Zhu, Yihang Fu, Yilai Chen, Hao Lou et al. (16 authors)

**Published:** 2026-12-27 | **Categories:** cs.AR, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.43411) | [PDF](https://arxiv.org/pdf/2612.43411)

<details>
<summary>Abstract</summary>

Embodied AI is emerging as a key enabler of intelligent systems that interact with the physical world. As embodied AI evolves from vision-language-action (VLA) models to world-action models (WAMs), an important architectural question arises: which hardware architecture could remain effective as these workloads evolve? In this paper, we characterize six VLAs and nine WAMs on two generations of mobile SoCs, Nvidia Jetson AGX Orin and Thor. Despite their diverse inference workflows, both model families exhibit predominantly memory-bound execution due to limited weight reuse in their dominant matr...

</details>

<details>
<summary>Share</summary>

```
From VLA to WAM: Rethinking Hardware Architecture Design for Embodied AI

Embodied AI is emerging as a key enabler of intelligent systems that interact with the physical world.

arXiv: https://arxiv.org/abs/2612.43411

#VLA #robotics
```

</details>

---

### [Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games](https://arxiv.org/abs/2612.43281)

**Authors:** Benedikt Schink, Matin Urdu, Arian Urdu, Wayne Chi, Stephanie Milani et al. (11 authors)

**Published:** 2026-12-27 | **Categories:** cs.LG, cs.AI, cs.CL | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.43281) | [PDF](https://arxiv.org/pdf/2612.43281)

<details>
<summary>Abstract</summary>

Agents are rapidly acquiring capabilities towards embodied, real-world tasks where they must act in real-time, leveraging past experience towards use in unfamiliar environments. Video games provide a challenging, human-curated suite of environments. Current gaming benchmarks use popular games, which makes the amount of overlap with frontier models' training data unclear. We introduce Generalist Gaming Agents (GG Agents), a real-time continual learning benchmark consisting of 100 real-time games across more than 10 genres. These games were selected as the hardest games from each genre from a pr...

</details>

<details>
<summary>Share</summary>

```
Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games

Agents are rapidly acquiring capabilities towards embodied, real-world tasks where they must act in real-time, leveraging past experience towards use in unfamiliar environments.

arXiv: https://arxiv.org/abs/2612.43281

#VLA #robotics
```

</details>

---

### [From Trial Counts to Evidence: Effective Sample Sizes and a Reporting Standard for Real-Robot VLA Benchmarks](https://arxiv.org/abs/2612.41997)

**Authors:** Zimo Li

**Published:** 2026-12-25 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.41997) | [PDF](https://arxiv.org/pdf/2612.41997)

<details>
<summary>Abstract</summary>

A robot benchmark reports a number of trials, and the reader supplies a binomial standard error. PhAIL v1.0 makes that inference checkable: four vision-language-action policies, four objects, one blind randomised protocol, with per-item placement timestamps released, so the clustering behind every reported rate can be measured rather than assumed. Measured per cell, a clustered rate carries 1.5-3.4 times fewer independent observations than its trial count: the intraclass correlation of "item completed by $τ$" within an episode is 0.09-0.34 at $τ= 60$ s (median 0.21), so a cell reporting 225-24...

</details>

<details>
<summary>Share</summary>

```
From Trial Counts to Evidence: Effective Sample Sizes and a Reporting Standard for Real-Robot VLA Benchmarks

A robot benchmark reports a number of trials, and the reader supplies a binomial standard error.

arXiv: https://arxiv.org/abs/2612.41997

#VLA #robotics
```

</details>

---

### [L$^2$WAM: Looped Latent World Action Models with Warm-Start Replanning for Manipulation](https://arxiv.org/abs/2612.50474)

**Authors:** Jeong-Jung Kim, Dooyeol Koh, Changki Sung, Chang-Hyun Kim

**Published:** 2026-12-31 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.50474) | [PDF](https://arxiv.org/pdf/2612.50474)

<details>
<summary>Abstract</summary>

Action-chunking visuomotor policies achieve high manipulation accuracy by predicting multi-step trajectories; however, executing full chunks open-loop delays visual feedback when contacts slip, objects shift, or external disturbances occur. Frequent closed-loop replanning restores responsiveness, yet existing VLA and world action models (WAMs) rely on heavy multi-billion or video-diffusion backbones, omit future prediction at test time, or denoise every chunk from scratch. We present L$^2$WAM (Looped Latent World Action Models), a compact 0.2B architecture (53-54M policy parameters; 0.46 GB pe...

</details>

<details>
<summary>Share</summary>

```
L$^2$WAM: Looped Latent World Action Models with Warm-Start Replanning for Manipulation

Action-chunking visuomotor policies achieve high manipulation accuracy by predicting multi-step trajectories; however, executing full chunks open-loop delays visual feedback when contacts slip, objects shift, or exter...

arXiv: https://arxiv.org/abs/2612.50474

#VLA #robotics
```

</details>

---

### [From Actions to Consequences: Consequence-Grounded Action Latents with Test-Time Alignment for Robot Policies](https://arxiv.org/abs/2612.49918)

**Authors:** Chupeng Liu, Jialin Liu, Buqing Nie, Runkai Zhao, Yinchen Tian et al. (11 authors)

**Published:** 2026-12-31 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.49918) | [PDF](https://arxiv.org/pdf/2612.49918)

<details>
<summary>Abstract</summary>

Generalist robot policies predict action chunks comprising commands that low-level controllers translate into motion. Controller mismatch at deployment can cause identical commands to yield different physical consequences. Correcting such deviations requires specifying intended action consequences and using feedback on realized consequences to adjust subsequent actions. We propose a consequence-grounded action latent space for policy learning and reuse its learned connection to physical consequences at test time to compensate for deviations between intended and realized robot motion. The Conse...

</details>

<details>
<summary>Share</summary>

```
From Actions to Consequences: Consequence-Grounded Action Latents with Test-Time Alignment for Robot Policies

Generalist robot policies predict action chunks comprising commands that low-level controllers translate into motion.

arXiv: https://arxiv.org/abs/2612.49918

#VLA #robotics
```

</details>

---

### [ConCap: Constraint- and Capability-Aware Brain-Cerebellum Collaboration for Robotic Manipulation](https://arxiv.org/abs/2612.50045)

**Authors:** Wanyou Wang, Qichen Tan, Ziyi Liu, Sen Wang, Jiajie Xu et al. (8 authors)

**Published:** 2026-12-31 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.50045) | [PDF](https://arxiv.org/pdf/2612.50045)

<details>
<summary>Abstract</summary>

Reliable hierarchical manipulation requires a high-level brain to plan around skill capabilities and a low-level cerebellum to satisfy task requirements. Subtask instructions alone provide an incomplete interface for this collaboration. We present ConCap, a framework for constraint- and capability-aware brain-cerebellum collaboration. The brain expresses subtask goals, execution requirements, and successor needs as constraints on measurable spatial relations and motion states. A conditional capability model learned from execution trajectories estimates which requirements each skill can reliabl...

</details>

<details>
<summary>Share</summary>

```
ConCap: Constraint- and Capability-Aware Brain-Cerebellum Collaboration for Robotic Manipulation

Reliable hierarchical manipulation requires a high-level brain to plan around skill capabilities and a low-level cerebellum to satisfy task requirements.

arXiv: https://arxiv.org/abs/2612.50045

#VLA #robotics
```

</details>

---

### [RoGE: Benchmarking Robot Adaptation in a Changing World](https://arxiv.org/abs/2612.49708)

**Authors:** Xuanya Zhu, Feifan Song, Wenqing Wang, Haosen Yang, Da Li et al. (6 authors)

**Published:** 2026-12-31 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.49708) | [PDF](https://arxiv.org/pdf/2612.49708)

<details>
<summary>Abstract</summary>

A longstanding goal of robotics is to develop intelligent systems that operate autonomously in a complex and ever-changing world. As a task unfolds, users may revise their instructions, rendering previously completed work unnecessary, while changes in the physical environment may help or hinder progress. We argue that a hallmark of robotic intelligence is the ability to interpret these changes and determine which actions to preserve, revise, or abandon. Benchmarks increasingly evaluate robots under changing conditions, yet few systematically examine how goals and environmental changes interact...

</details>

<details>
<summary>Share</summary>

```
RoGE: Benchmarking Robot Adaptation in a Changing World

A longstanding goal of robotics is to develop intelligent systems that operate autonomously in a complex and ever-changing world.

arXiv: https://arxiv.org/abs/2612.49708

#VLA #robotics
```

</details>

---

### [What Clean Demonstrations Cannot Teach: Identifiability, Variance, and Contact Stability in Source-Only Bimanual Manipulation](https://arxiv.org/abs/2612.47340)

**Authors:** Shaokai Wu, Yong Deng, Zeyu Huang, Yubo Dong, Yue Ding et al. (7 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.47340) | [PDF](https://arxiv.org/pdf/2612.47340)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) flow policies trained solely on clean white-table demonstrations degrade sharply under unseen textures, coupled lighting, 3D clutter, and shifted support heights. Adapting a chunked flow policy from clean data alone leaves four failure modes unresolved: constant source height and white tabletops yield zero height-sensitivity gradient or local stereo disparity information; regressing altered views onto uncoupled action targets collapses conditional action variance; independent Gaussian draws across overlapping chunks create seam discrepancies while standardized 6D r...

</details>

<details>
<summary>Share</summary>

```
What Clean Demonstrations Cannot Teach: Identifiability, Variance, and Contact Stability in Source-Only Bimanual Manipulation

Vision-language-action (VLA) flow policies trained solely on clean white-table demonstrations degrade sharply under unseen textures, coupled lighting, 3D clutter, and shifted support heights.

arXiv: https://arxiv.org/abs/2612.47340

#VLA #robotics
```

</details>

---

### [BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications](https://arxiv.org/abs/2612.46224)

**Authors:** Dahui Gao, Kewei Shi, Meishan Guo, Lu Liu, Ruonan Wu et al. (69 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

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

### [Visually Similar, Materially Different: A Dataset for Robot Material Discrimination and Manipulation](https://arxiv.org/abs/2612.45925)

**Authors:** Jiahao Zhao, Chaofan Yang, Mingjun Yang, Bo Zhang

**Published:** 2026-12-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.45925) | [PDF](https://arxiv.org/pdf/2612.45925)

<details>
<summary>Abstract</summary>

Robots often need to distinguish materials when objects share similar shapes and colors. In existing vision-language-action (VLA) evaluations, material identity may be correlated with object position and other appearance cues, making it difficult to tell whether a successful choice reflects material discrimination or reliance on correlated cues. We present a simulated RGB manipulation dataset that matches object shape and color while independently varying the requested material and object positions across paired scenes. Comparing choices across each group assesses whether a policy can consiste...

</details>

<details>
<summary>Share</summary>

```
Visually Similar, Materially Different: A Dataset for Robot Material Discrimination and Manipulation

Robots often need to distinguish materials when objects share similar shapes and colors.

arXiv: https://arxiv.org/abs/2612.45925

#VLA #robotics
```

</details>

---

### [Do Successful World Model Rollouts Survive Action Replay? A Paired Analysis of Vision-Language-Action Policies in LIBERO](https://arxiv.org/abs/2612.47436)

**Authors:** Bojun Long, Zonghao Yan, Xuanlu Zhao, Zhonghao Sun, Hanbo Ma et al. (8 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.47436) | [PDF](https://arxiv.org/pdf/2612.47436)

<details>
<summary>Abstract</summary>

When a world model depicts successful task completion, will the recorded actions succeed if replayed from the same initial state? We evaluate 4,500 action sequences selected by a vision-language-action policy under visual feedback from WoVR. We replay each sequence in LIBERO and independently evaluate the same policy with simulator feedback. Among sequences classified as successful by a visual reward model, 27.0% failed on replay (95% scene bootstrap CI, 25.2%-28.8%). From the starting states of these failed replays, the policy succeeded in 71.3% of trials when allowed to respond to simulator...

</details>

<details>
<summary>Share</summary>

```
Do Successful World Model Rollouts Survive Action Replay? A Paired Analysis of Vision-Language-Action Policies in LIBERO

When a world model depicts successful task completion, will the recorded actions succeed if replayed from the same initial state?

arXiv: https://arxiv.org/abs/2612.47436

#VLA #robotics
```

</details>

---

### [AlphaBrain 2.0: A Brain-Inspired Embodied Foundation Model with Ultra-Long Memory and Safe Control](https://arxiv.org/abs/2612.45040)

**Authors:** AI2 Robotics XLab Team

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.45040) | [PDF](https://arxiv.org/pdf/2612.45040)

<details>
<summary>Abstract</summary>

Scaling generalist vision-language-action (VLA) foundation models to diverse robots and long-horizon real-world tasks requires more than raw data volume. Existing policies remain constrained by noisy, unaligned multi-source trajectories that cap pretraining quality, closed language-only interfaces isolated from planning agents, and stateless or linearly growing history mechanisms that break down over extended horizons. We propose AlphaBrain 2.0, an embodied foundation model pairing a vision-language backbone with a geometry-aware flow-matching action expert via two-stage pretraining. First, to...

</details>

<details>
<summary>Share</summary>

```
AlphaBrain 2.0: A Brain-Inspired Embodied Foundation Model with Ultra-Long Memory and Safe Control

Scaling generalist vision-language-action (VLA) foundation models to diverse robots and long-horizon real-world tasks requires more than raw data volume.

arXiv: https://arxiv.org/abs/2612.45040

#VLA #robotics
```

</details>

---

### [Failure-Driven Flywheel](https://arxiv.org/abs/2612.46009)

**Authors:** Heliang Pu, Yeyi Chen, Yunpeng Xiong, Hao Yin, Dong Huang et al. (8 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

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

### [Giving LLM Agents a Body: Zero-Shot Whole-Body Operation of Humanoid Robots](https://arxiv.org/abs/2612.43096)

**Authors:** Yan Gong, Zheng Chu, Hari Mohan Pandey, Jingrui Hou

**Published:** 2026-12-27 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.43096) | [PDF](https://arxiv.org/pdf/2612.43096)

<details>
<summary>Abstract</summary>

LLM agents such as Codex and OpenCode live in the world of software. We extend them into the physical world by giving them a body. An off-the-shelf command-line (CLI) agent can then operate a full humanoid robot: it walks, squats, and uses both hands to finish household tasks, with no robot training and no task-specific code. What makes this possible is Agent2Body, an operating platform between the agent and a whole-body controller. It offers short commands that move the whole body, images and distances on demand, and a receipt after every motion that says how far the robot moved, what is stil...

</details>

<details>
<summary>Share</summary>

```
Giving LLM Agents a Body: Zero-Shot Whole-Body Operation of Humanoid Robots

LLM agents such as Codex and OpenCode live in the world of software.

arXiv: https://arxiv.org/abs/2612.43096

#VLA #robotics
```

</details>

---

### [ThinkBackVLA: Reason What Broke, Return to the Familiar for Retraining-Free Adaptation to Compound Mid-Task Changes](https://arxiv.org/abs/2612.42533)

**Authors:** Tsung-Lung Yang

**Published:** 2026-12-26 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.42533) | [PDF](https://arxiv.org/pdf/2612.42533)

<details>
<summary>Abstract</summary>

A robot is reaching for the BBQ sauce when the bottle disappears and the basket is moved. A reasoning model can work out what to do: take the ketchup, use the new basket position. But can the robot then do it? We find that a correct thought is often not enough, and neither is moving the hand to the right place: a vision-language-action (VLA) policy still fails when the scene looks unfamiliar. ThinkBackVLA closes this gap without training. It splits a plan into four pieces (what, from where, how, to where), uses tracking and reasoning to find which ones broke, repairs only those, and then shows...

</details>

<details>
<summary>Share</summary>

```
ThinkBackVLA: Reason What Broke, Return to the Familiar for Retraining-Free Adaptation to Compound Mid-Task Changes

A robot is reaching for the BBQ sauce when the bottle disappears and the basket is moved.

arXiv: https://arxiv.org/abs/2612.42533

#VLA #robotics
```

</details>

---

### [Bringing $π_{0.5}$ to 60 Hz: Real-Time Inference for Dynamic Dexterous Manipulation](https://arxiv.org/abs/2612.42549)

**Authors:** Zhenchen Dong, Qiuyou Lian, Zaiyang Liu, Yide Liu

**Published:** 2026-12-26 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.42549) | [PDF](https://arxiv.org/pdf/2612.42549)

<details>
<summary>Abstract</summary>

Responding quickly to changes in tasks and objectives is a core capability of physical intelligence. It requires a model that can run inference and replan quickly, and a control system with the bandwidth to execute the fast trajectories the model plans. In this work, we bring $π_{0.5}$, the most popular open-source vision-language-action model, to a 60 Hz replanning rate on an NVIDIA RTX 5090, a readily available edge inference device. This work focuses on supervised fine-tuning (SFT) and inference optimization of a pretrained $π_{0.5}$ model. Real-time inference runs on a single consumer-grad...

</details>

<details>
<summary>Share</summary>

```
Bringing $π_{0.5}$ to 60 Hz: Real-Time Inference for Dynamic Dexterous Manipulation

Responding quickly to changes in tasks and objectives is a core capability of physical intelligence.

arXiv: https://arxiv.org/abs/2612.42549

#VLA #robotics
```

</details>

---

### [EvoPMG-Nav: Recursive Self-Improvement for Navigation over Physical Memory Graphs](https://arxiv.org/abs/2612.42242)

**Authors:** Fun Ken Zhu, Hanwen Liu, Jiaxuan Lu

**Published:** 2026-12-25 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.42242) | [PDF](https://arxiv.org/pdf/2612.42242)

<details>
<summary>Abstract</summary>

Deploying generalist robots across hospitals, offices, campuses, and warehouses from natural language demands vision-language-action (VLA) policies that operate without facility retraining. However, short visual context windows trap reactive VLA controllers in spatial amnesia once landmarks leave view and decision amnesia when obstacles block an approach angle. We present EvoPMG-Nav, a training-free spatial and decision memory architecture that equips frozen VLA policies with recursive self-improvement. Online, EvoPMG-Nav fuses RGB-D streams into a persistent 3D Physical Memory Graph, aligns c...

</details>

<details>
<summary>Share</summary>

```
EvoPMG-Nav: Recursive Self-Improvement for Navigation over Physical Memory Graphs

Deploying generalist robots across hospitals, offices, campuses, and warehouses from natural language demands vision-language-action (VLA) policies that operate without facility retraining.

arXiv: https://arxiv.org/abs/2612.42242

#VLA #robotics
```

</details>

---

### [GameLoop: Recurrent Decision Model for Real-Time Visual Game Control](https://arxiv.org/abs/2612.44595)

**Authors:** Jiacheng Sui, Zhongxu Sun, Zhicheng Liu, Wenlin Liu, Ting-Bing Xu et al. (12 authors)

**Published:** 2026-12-28 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.44595) | [PDF](https://arxiv.org/pdf/2612.44595)

<details>
<summary>Abstract</summary>

Real-time visual control requires balancing deliberate reasoning against strict reaction budgets. Existing vision-language-action (VLA) policies face a sharp trade-off: autoregressive controllers suffer serial decoding bottlenecks, whereas fixed-depth parallel policies spend uniform compute regardless of ambiguity. We present GameLoop, a 1B recurrent VLA controller pairing a weight-shared Loop Transformer with a schema-portable, non-autoregressive grouped pointer readout to predict multi-step action chunks in parallel at each loop. High-confidence Loop-1 actions lock individually and guide Loo...

</details>

<details>
<summary>Share</summary>

```
GameLoop: Recurrent Decision Model for Real-Time Visual Game Control

Real-time visual control requires balancing deliberate reasoning against strict reaction budgets.

arXiv: https://arxiv.org/abs/2612.44595

#VLA #robotics
```

</details>

---

### [RegICL: In-Context Robot Learning with Region-Level Retrieval](https://arxiv.org/abs/2612.46574)

**Authors:** Ningwei Bai, Zonghao Yan, Jiarui Li, Liuhaichen Yang, Bojun Long et al. (8 authors)

**Published:** 2026-12-29 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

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

**Published:** 2026-12-29 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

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

### [RoboFlywheel: Towards a Data-Centric Foundation for Embodied AI](https://arxiv.org/abs/2612.44705)

**Authors:** Bo Zhao, Chaojian Li, Cong Yan, Ding Pan, Feiran Wu et al. (34 authors)

**Published:** 2026-12-28 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.44705) | [PDF](https://arxiv.org/pdf/2612.44705)

<details>
<summary>Abstract</summary>

As embodied intelligence cycles through new model architectures and training paradigms, one question remains fundamental: what makes embodied data effective? We present RoboFlywheel, an open, reproducible, and continuously evolving data-centric foundation for embodied AI research. It aggregates over 156,500 hours of multi-source embodied data, including 11,179.94 hours of exclusive data contributed by eight leading industry partners, and characterizes its diversity across embodiments, tasks, scenes, skills, and collection modalities. A modular processing framework standardizes action represent...

</details>

<details>
<summary>Share</summary>

```
RoboFlywheel: Towards a Data-Centric Foundation for Embodied AI

As embodied intelligence cycles through new model architectures and training paradigms, one question remains fundamental: what makes embodied data effective?

arXiv: https://arxiv.org/abs/2612.44705

#VLA #robotics
```

</details>

---

### [Masonry Dojo: Benchmarking Precision Robotic Manipulation Using Chalk Lines as Spatial References](https://arxiv.org/abs/2612.42551)

**Authors:** Kichang Choi, Hongjo Kim

**Published:** 2026-12-26 (updated 2026-12-31) | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.42551) | [PDF](https://arxiv.org/pdf/2612.42551)

<details>
<summary>Abstract</summary>

Construction robots must infer component locations from site markings and design dimensions. Learning this relationship across layouts from limited demonstrations poses a challenge. We propose using chalk lines as spatial references for masonry controlled by multimodal large language models (LLMs) and introduce Masonry Dojo, an NVIDIA Isaac Sim benchmark. Across 20 layouts, we compared LLMs given no masonry demonstrations with imitation learning and vision-language-action policies trained or fine-tuned on 100 expert demonstrations. Claude Opus 5.6 selected viewpoints, computed targets, and pla...

</details>

<details>
<summary>Share</summary>

```
Masonry Dojo: Benchmarking Precision Robotic Manipulation Using Chalk Lines as Spatial References

Construction robots must infer component locations from site markings and design dimensions.

arXiv: https://arxiv.org/abs/2612.42551

#VLA #robotics
```

</details>

---
