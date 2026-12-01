# What's New

Papers discovered in the run at **2026-12-01 10:16 UTC**.

**New this run:** 37

[Dashboard](../docs/index.html) · [Back to Home](../README.md)

---

## Egocentric Data (3)

### [Elucidating the Design Space of End-to-end Latent Representation Learning in World Action Models](https://arxiv.org/abs/2611.41351)

**Authors:** Junming Zhao, Shi Sheng, Jiacheng You, Chenxi Li, Bowen Hu et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "egocentric human" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41351) | [PDF](https://arxiv.org/pdf/2611.41351) | [Project Page](http://e2ewam.github.io)

<details>
<summary>Abstract</summary>

World-Action Models (WAMs) rely on visual latent spaces for both policy perception and future prediction. Yet most prevailing WAMs inherit frozen latents from pixel VAEs or general vision encoders, which are optimized independently of action. In this paper, we explore a direct alternative: jointly learning a WAM and its latent space representation end-to-end. We elucidate this design space from a manipulation-oriented perspective, exposing differences between embodied control and previous general visual representation learning. Through controlled studies, we derive empirical insights into shap...

</details>

<details>
<summary>Share</summary>

```
Elucidating the Design Space of End-to-end Latent Representation Learning in World Action Models

World-Action Models (WAMs) rely on visual latent spaces for both policy perception and future prediction.

arXiv: https://arxiv.org/abs/2611.41351
Project page: http://e2ewam.github.io

#egocentric #robotlearning
```

</details>

---

### [Dynamics-Claw: Harnessing Streaming Video in the Physical 4D World](https://arxiv.org/abs/2611.41695)

**Authors:** Runyu Chen, Peiwei Lin, Gaohui Liang, Li Luo, Liang Fan et al. (11 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "egocentric video" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41695) | [PDF](https://arxiv.org/pdf/2611.41695) | [Project Page](https://dynamics-claw.pages.dev/)

<details>
<summary>Abstract</summary>

Understanding a physical scene from streaming egocentric video requires following how objects are handled, moved, and related to one another while the observer moves, often after the relevant objects have left view. Past observations may remain accurate records yet no longer describe the scene at the moment a question is asked. We introduce Dynamics-Claw, an agentic framework for streaming video understanding in the physical 4D world. Its core is an event-and-object-aware 4D state graph, in which persistent object identities link time-scoped spatial states, interaction events, and supporting e...

</details>

<details>
<summary>Share</summary>

```
Dynamics-Claw: Harnessing Streaming Video in the Physical 4D World

Understanding a physical scene from streaming egocentric video requires following how objects are handled, moved, and related to one another while the observer moves, often after the relevant objects have left view.

arXiv: https://arxiv.org/abs/2611.41695
Project page: https://dynamics-claw.pages.dev/

#egocentric #robotlearning
```

</details>

---

### [Sparse Autoencoders Reveal Interpretable Egocentric State-Change Features in Frozen V-JEPA Representations](https://arxiv.org/abs/2611.41299)

**Authors:** Eduardus Tjitrahardja

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "Ego4D" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41299) | [PDF](https://arxiv.org/pdf/2611.41299)

<details>
<summary>Abstract</summary>

Self-supervised video encoders produce transferable spatiotemporal representations, but their internal features remain difficult to inspect. We train a Top-$K$ sparse autoencoder (SAE) on frozen V-JEPA 2 token representations from 5,000 balanced clips sampled from Ego4D's Object State Change Classification benchmark. We evaluate the resulting sparse codes using linear probes and PNR-grounded qualitative analyses. SAE t32 achieves 0.751 AUROC and 0.682 balanced accuracy on one video-disjoint validation split, compared with 0.702 and 0.654 for the corresponding dense representation. Each token a...

</details>

<details>
<summary>Share</summary>

```
Sparse Autoencoders Reveal Interpretable Egocentric State-Change Features in Frozen V-JEPA Representations

Self-supervised video encoders produce transferable spatiotemporal representations, but their internal features remain difficult to inspect.

arXiv: https://arxiv.org/abs/2611.41299

#egocentric #robotlearning
```

</details>

---

## Vision-Language-Action Models (18)

### [ReCal-VLA: Sample-Efficient VLA Reinforcement Learning via Replay-Calibrated World-Model Mixing](https://arxiv.org/abs/2611.41252)

**Authors:** Xiaowen Chang, Haoming Xu, Yiqi Deng, Yaqing Xu, Xiurui Guo et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★★★

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page; code repo; posted in last 2 days

**Also relevant to:** World Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41252) | [PDF](https://arxiv.org/pdf/2611.41252) | [Project Page](https://zhachang2.github.io/ReCal-VLA-page/) | [Code](https://github.com/zhaChang2/ReCal-VLA)

<details>
<summary>Abstract</summary>

Reinforcement learning (RL) inside learned world models (WMs) can post-train vision-language-action (VLA) policies with less physical interaction. However, WM-only training can exploit visual and dynamics prediction errors, degrading transfer to simulators and physical robots. Hybrid training with environment rollouts curbs this exploitation, yet still requires deciding how strongly WM rollouts should influence policy updates and how much environment interaction to retain. We introduce ReCal-VLA, a Replay-Calibrated hybrid group-relative policy optimization (GRPO) method for VLA post-training...

</details>

<details>
<summary>Share</summary>

```
ReCal-VLA: Sample-Efficient VLA Reinforcement Learning via Replay-Calibrated World-Model Mixing

Reinforcement learning (RL) inside learned world models (WMs) can post-train vision-language-action (VLA) policies with less physical interaction.

arXiv: https://arxiv.org/abs/2611.41252
Project page: https://zhachang2.github.io/ReCal-VLA-page/
Code: https://github.com/zhaChang2/ReCal-VLA

#VLA #robotics
```

</details>

---

### [SkilledVLA: Integrating Classical Skills into Vision-Language-Action Models](https://arxiv.org/abs/2611.41634)

**Authors:** Rumi Loghmani, Mohamed Kari, Dong-Ki Kim, Y. Isabel Liu, Shayegan Omidshafiei et al. (6 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41634) | [PDF](https://arxiv.org/pdf/2611.41634) | [Project Page](https://rumilog.github.io/skilledvla/)

<details>
<summary>Abstract</summary>

Vision-language-action models (VLAs) are a powerful tool for robot control, presenting a unified architecture that can learn to solve a wide range of tasks and generalize to novel scenes and instructions without requiring human-engineered controllers. However, by embracing end-to-end learned control, VLAs discard decades of progress in classical robotics, along with the speed, reliability, and efficiency of classical solutions. In this work, we seek to combine the generalizability of VLAs with the performance of classical skills. We present SkilledVLA, a system that adds the ability to invoke...

</details>

<details>
<summary>Share</summary>

```
SkilledVLA: Integrating Classical Skills into Vision-Language-Action Models

Vision-language-action models (VLAs) are a powerful tool for robot control, presenting a unified architecture that can learn to solve a wide range of tasks and generalize to novel scenes and instructions without requi...

arXiv: https://arxiv.org/abs/2611.41634
Project page: https://rumilog.github.io/skilledvla/

#VLA #robotics
```

</details>

---

### [Look Before You Jump In: A Closed-Loop Benchmark of Household Hazards for VLM Agents and VLAs](https://arxiv.org/abs/2611.41406)

**Authors:** Tianze Chang, Ziqing Yang, Mingjie Li, Yang Zhang

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41406) | [PDF](https://arxiv.org/pdf/2611.41406) | [Code](https://github.com/TrustAIRLab/LBJ-Bench)

<details>
<summary>Abstract</summary>

Large models now control robots, either as vision-language-action models (VLAs) or as vision-language model (VLM) agents that call motion tools. A harmless instruction can still cause harm when the scene is dangerous, such as closing a microwave while a cat sits in the door's path. We present LBJ-Bench, a closed-loop benchmark of 91 hazardous and 12 safe control household scenes for tabletop manipulation, built on a hazard taxonomy from safety standards and insurance surveys. The instructions range from hiding the harm, so that only the image shows it, to stating it in words, and each comes wi...

</details>

<details>
<summary>Share</summary>

```
Look Before You Jump In: A Closed-Loop Benchmark of Household Hazards for VLM Agents and VLAs

Large models now control robots, either as vision-language-action models (VLAs) or as vision-language model (VLM) agents that call motion tools.

arXiv: https://arxiv.org/abs/2611.41406
Code: https://github.com/TrustAIRLab/LBJ-Bench

#VLA #robotics
```

</details>

---

### [Two Bits per Weight, One Demo per Task: Data-Efficient W2A4 Quantization of VLA Models](https://arxiv.org/abs/2611.41603)

**Authors:** Xuhong Qiu, Zhuoyu Wu, Qiawei Zheng, Wenhui Ou

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41603) | [PDF](https://arxiv.org/pdf/2611.41603) | [Code](https://github.com/Qiuxu00/TwoBitOneDemo)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models carry a multi-billion-parameter language backbone onto the robot, where scarce, costly on-board memory limits deployment. Quantizing the backbone to 2-bit weights and 4-bit activations (W2A4) attacks this footprint but breaks closed-loop control: on LIBERO, the strongest W2A4-adapted post-training baseline reaches 36.50% mean success versus 97.33% for BF16 OpenVLA-OFT. We show that W2A4 VLAs can be recovered cheaply and run efficiently. Our method calibrates groupwise clipping, learns low-rank corrections through 2-bit requantization, and aligns actions with...

</details>

<details>
<summary>Share</summary>

```
Two Bits per Weight, One Demo per Task: Data-Efficient W2A4 Quantization of VLA Models

Vision-language-action (VLA) models carry a multi-billion-parameter language backbone onto the robot, where scarce, costly on-board memory limits deployment.

arXiv: https://arxiv.org/abs/2611.41603
Code: https://github.com/Qiuxu00/TwoBitOneDemo

#VLA #robotics
```

</details>

---

### [SPINDLE: Real-Time Proprioceptive Correction for Execution-Robust Action-Chunked VLAs](https://arxiv.org/abs/2611.41225)

**Authors:** Farida Mohsen, Thowayba Elkaffash, Hasan Kurban, Mohamed Mabrok, Nader Meskin et al. (6 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41225) | [PDF](https://arxiv.org/pdf/2611.41225) | [Project Page](https://farida-ali.github.io/spindle/)

<details>
<summary>Abstract</summary>

Action-chunked vision-language-action (VLA) policies amortise high inference costs by executing predicted trajectory chunks open-loop. On resource-constrained, low-cost manipulators, this open-loop execution renders the robot highly vulnerable to joint friction, tracking lag, and actuator command attenuation. We present SPINDLE (Shortfall Proprioceptive Inversion for Next-step Disturbance Local Execution), a finetuning-free execution-layer corrector for frozen VLAs. It pairs an offline-calibrated, locally linear command-to-motion model with a 0.18M-parameter learned residual of the nominal dyn...

</details>

<details>
<summary>Share</summary>

```
SPINDLE: Real-Time Proprioceptive Correction for Execution-Robust Action-Chunked VLAs

Action-chunked vision-language-action (VLA) policies amortise high inference costs by executing predicted trajectory chunks open-loop.

arXiv: https://arxiv.org/abs/2611.41225
Project page: https://farida-ali.github.io/spindle/

#VLA #robotics
```

</details>

---

### [RAAG: Training-Free Retrieval-Augmented Action Generation Guided by Gripper--Object Geometry from Successful Experience](https://arxiv.org/abs/2611.41672)

**Authors:** Jiaqi Li, Guangming Wang, Shuntian Zheng, Zitong Zhang, Hoang Hai Pham et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo; posted in last 2 days

**Also relevant to:** World Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41672) | [PDF](https://arxiv.org/pdf/2611.41672) | [Code](https://github.com/JiaqiLi404/RAAG)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies generate actions from current observations, which can be brittle under distribution shift due to the lack of reliable guidance about future interaction outcomes. World models provide such foresight by predicting future states, but add training or test-time cost. Retrieval offers a training-free alternative, yet memory-based methods often reuse recorded actions tied to the original scene geometry, while geometry-aware alternatives typically require heavier 3D perception. We observe that successful trajectories contain two distinct signals: a scene-specific...

</details>

<details>
<summary>Share</summary>

```
RAAG: Training-Free Retrieval-Augmented Action Generation Guided by Gripper--Object Geometry from Successful Experience

Vision-language-action (VLA) policies generate actions from current observations, which can be brittle under distribution shift due to the lack of reliable guidance about future interaction outcomes.

arXiv: https://arxiv.org/abs/2611.41672
Code: https://github.com/JiaqiLi404/RAAG

#VLA #robotics
```

</details>

---

### [RAPID: Architecture-Agnostic Post-Training for Real-World Humanoid Manipulation](https://arxiv.org/abs/2611.41658)

**Authors:** Kun Song, Luyao Zhang, Wenqi Ge, Yin Zhang, Zejia Liu et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41658) | [PDF](https://arxiv.org/pdf/2611.41658) | [Project Page](https://song-kun.github.io/RAPID/)

<details>
<summary>Abstract</summary>

Humanoid robots promise versatile deployment across domestic and industrial settings by unifying legged mobility with bimanual dexterity. While pretrained vision-language-action (VLA) models, world action models (WAMs), and agentic policies provide broad visuomotor priors, their performance degrades sharply under real-world distribution shifts. Yet adapting foundation policies on physical hardware remains bottlenecked by prohibitive fine-tuning compute, inaccessible weights in proprietary models, and non-differentiable hybrid architectures. We present RAPID, an architecture-agnostic post-train...

</details>

<details>
<summary>Share</summary>

```
RAPID: Architecture-Agnostic Post-Training for Real-World Humanoid Manipulation

Humanoid robots promise versatile deployment across domestic and industrial settings by unifying legged mobility with bimanual dexterity.

arXiv: https://arxiv.org/abs/2611.41658
Project page: https://song-kun.github.io/RAPID/

#VLA #robotics
```

</details>

---

### [MIKASA-Robo-MMM: Evaluating Memory in Mobile Manipulation](https://arxiv.org/abs/2611.41642)

**Authors:** Georgii Volovikov, Dair Nurtayev, Egor Cherepanov, Aleksandr I. Panov, Alexey K. Kovalev

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41642) | [PDF](https://arxiv.org/pdf/2611.41642) | [Project Page](https://mikasa-robo-mmm.github.io./)

<details>
<summary>Abstract</summary>

A household robot moving between work areas often needs to remember what it saw in one place to decide what to do in another. Many vision-language-action (VLA) policies use only the current observation, and evaluations of memory-augmented VLAs have focused largely on tabletop manipulation. We introduce MIKASA-Robo-MMM (Memory in Mobile Manipulation), a benchmark that tests whether a robot can use an earlier observation to guide a later action as it moves through a simulated kitchen. In one task, for example, the robot must remember which of four drawers it closed so it can reopen the same one...

</details>

<details>
<summary>Share</summary>

```
MIKASA-Robo-MMM: Evaluating Memory in Mobile Manipulation

A household robot moving between work areas often needs to remember what it saw in one place to decide what to do in another.

arXiv: https://arxiv.org/abs/2611.41642
Project page: https://mikasa-robo-mmm.github.io./

#VLA #robotics
```

</details>

---

### [Says Left, Reaches Right: Language and Action Diverge in a Hybrid VLA](https://arxiv.org/abs/2611.41640)

**Authors:** Aadi Palnitkar, Dmytro Kurdydyk

**Published:** 2026-11-30 | **Categories:** cs.CL, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41640) | [PDF](https://arxiv.org/pdf/2611.41640)

<details>
<summary>Abstract</summary>

Interpretability methods can now read what a model will say before it says it. The Jacobian lens (J-lens) reads representations that its authors argue constitute a global workspace in LLMs. However, whether this workspace extends to physical action remains unclear. If a robot policy shares a workspace for words and actions, reading and editing its verbal representations should let us predict and steer its behavior. We test this in Galaxea G0.5, a vision-language-action model (VLA) that writes a plan, an arm token and discrete action tokens with shared weights in one decoding stream. Despite th...

</details>

<details>
<summary>Share</summary>

```
Says Left, Reaches Right: Language and Action Diverge in a Hybrid VLA

Interpretability methods can now read what a model will say before it says it.

arXiv: https://arxiv.org/abs/2611.41640

#VLA #robotics
```

</details>

---

### [HUMANO: A Large-Scale Benchmark for Generalist Humanoid Loco-Manipulation](https://arxiv.org/abs/2611.41337)

**Authors:** Jiajun Fu, Shuanghao Bai, Youyi Kou, Changjing He, Baohua Yin et al. (16 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41337) | [PDF](https://arxiv.org/pdf/2611.41337) | [Project Page](https://symbiosis-robotics.github.io/HUMANO/)

<details>
<summary>Abstract</summary>

Recent advances in vision-language-action models and whole-body control have rapidly expanded the capabilities of humanoid loco-manipulation, enabling generalist policies to perform increasingly diverse tasks with a single model. However, existing benchmarks often focus on individual tasks or small task suites, making it difficult to systematically evaluate multi-task capabilities and generalization. To fill this gap, we present HUMANO, a large-scale benchmark for generalist humanoid loco-manipulation. HUMANO contains 100 tasks organized into eight complementary suites, spanning 90 interactive...

</details>

<details>
<summary>Share</summary>

```
HUMANO: A Large-Scale Benchmark for Generalist Humanoid Loco-Manipulation

Recent advances in vision-language-action models and whole-body control have rapidly expanded the capabilities of humanoid loco-manipulation, enabling generalist policies to perform increasingly diverse tasks with a s...

arXiv: https://arxiv.org/abs/2611.41337
Project page: https://symbiosis-robotics.github.io/HUMANO/

#VLA #robotics
```

</details>

---

### [Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections](https://arxiv.org/abs/2611.41730)

**Authors:** Jae Hun Hwang, Yechan Seo, Hong-In Won

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41730) | [PDF](https://arxiv.org/pdf/2611.41730)

<details>
<summary>Abstract</summary>

Changing a robot's gripper can reduce manipulation success even when the task stays the same. We tested public checkpoints from five vision-language-action (VLA) policies in LIBERO simulation. Swapping the gripper's appearance and its physics separately revealed which change caused the larger loss for each policy. Across 12 original policy-gripper pairs, that comparison identified the better of two corrections: changing the wrist image or adjusting the gripper setup. One of four labels reversed on replication, so direct trials remain important when choosing a correction. For a rotated base fra...

</details>

<details>
<summary>Share</summary>

```
Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections

Changing a robot's gripper can reduce manipulation success even when the task stays the same.

arXiv: https://arxiv.org/abs/2611.41730

#VLA #robotics
```

</details>

---

### [Adapting Vision-Language-Action Policies to Moving Objects with Kinematic Residuals](https://arxiv.org/abs/2611.41679)

**Authors:** Aditya Parameshwaran, Nianyi Li, Yue Wang

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41679) | [PDF](https://arxiv.org/pdf/2611.41679)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies are developed mostly in quasi-static scenes and degrade sharply once the target object moves. The action chunks that realize the same grasp differ for every object velocity, and standard fine-tuning leaves the policy to learn this dependence from limited motion diversity. We propose Kinematic Residual Adaptation (KRA), which removes the predictable part of this dependence from the learning problem. KRA integrates a planning-time constant-acceleration forecast into object displacement over the action horizon and subtracts it from the translational targets o...

</details>

<details>
<summary>Share</summary>

```
Adapting Vision-Language-Action Policies to Moving Objects with Kinematic Residuals

Vision-language-action (VLA) policies are developed mostly in quasi-static scenes and degrade sharply once the target object moves.

arXiv: https://arxiv.org/abs/2611.41679

#VLA #robotics
```

</details>

---

### [Zetta-RSR: Scaling VLA Post-Training with Interface-Guided Real-Sim-Real Data Collection](https://arxiv.org/abs/2611.41455)

**Authors:** Yikai Zheng, Fu Chen, Xin Ding, Kejun Gao, Xuanyi Xie et al. (11 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41455) | [PDF](https://arxiv.org/pdf/2611.41455)

<details>
<summary>Abstract</summary>

Continual post-training of vision-language-action (VLA) models is constrained by the cost of human data collection. We propose Zetta-RSR, which bootstraps multiple rounds of autonomous data collection and training through Real--Sim--Real from a small set of human demonstrations. In simulation, the agent explicitly explores the VLA's capability boundary and constructs skill interfaces grounded in states observable across domains to guide skill handoff and failure recovery on the real robot. Verified real-world corrective trajectories are used to post-train the VLA, and its updated capability bo...

</details>

<details>
<summary>Share</summary>

```
Zetta-RSR: Scaling VLA Post-Training with Interface-Guided Real-Sim-Real Data Collection

Continual post-training of vision-language-action (VLA) models is constrained by the cost of human data collection.

arXiv: https://arxiv.org/abs/2611.41455

#VLA #robotics
```

</details>

---

### [Heed: Obedience Reward and Written Memory for Vision-Language-Action Policies](https://arxiv.org/abs/2611.41246)

**Authors:** Mehmet Turan Yardımcı

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41246) | [PDF](https://arxiv.org/pdf/2611.41246)

<details>
<summary>Abstract</summary>

Some tasks cannot be solved from the current camera image: a robot that boils an egg has to know how long the egg has been in the water. A vision-language-action (VLA) policy has a vision-language model (VLM) and an action head that outputs the actions. The VLM can keep such history as text, and a written memory reaches the action head as text, like an instruction. It helps only if the head follows that text. We measure this on GR00T N1.7. An instruction that replaces the first one during an episode is mostly ignored. The policy completed the new task in 96 of 2160 episodes, and in 44 of these...

</details>

<details>
<summary>Share</summary>

```
Heed: Obedience Reward and Written Memory for Vision-Language-Action Policies

Some tasks cannot be solved from the current camera image: a robot that boils an egg has to know how long the egg has been in the water.

arXiv: https://arxiv.org/abs/2611.41246

#VLA #robotics
```

</details>

---

### [Venture: Long-Term Exploration with a Novelty Reward for Vision-Language-Action Policies](https://arxiv.org/abs/2611.41235)

**Authors:** Mehmet Turan Yardımcı

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41235) | [PDF](https://arxiv.org/pdf/2611.41235)

<details>
<summary>Abstract</summary>

A robot may work in the same environment for years and will meet tasks that its pretraining never covered. Online reinforcement learning (RL) can teach such tasks from the robot's own experience. The usual way to explore injects noise into the sampling of the actions. This noise only varies what the policy already does and rarely finds a solution that needs many new steps. We add a second kind of exploration: a small novelty term in the reward. The policy, a vision-language-action (VLA) model, computes three signals about itself: the novelty of what it sees, its competence and the entropy of i...

</details>

<details>
<summary>Share</summary>

```
Venture: Long-Term Exploration with a Novelty Reward for Vision-Language-Action Policies

A robot may work in the same environment for years and will meet tasks that its pretraining never covered.

arXiv: https://arxiv.org/abs/2611.41235

#VLA #robotics
```

</details>

---

### [Act on the Low Frequencies: Prefix Execution of Vision-Language-Action Chunks](https://arxiv.org/abs/2611.41170)

**Authors:** Ziming Wang, Jingmin Zhu, Chutian Wang, Wenhao Zhang, Xiuyu Li

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41170) | [PDF](https://arxiv.org/pdf/2611.41170)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies control a robot by predicting short sequences of future actions, called action chunks. When the policy runs on a remote server, every chunk travels to the robot as a message. Existing ways to shorten this message compress the chunk so that it can be reconstructed closely, or execute fewer of its steps per call, and how much of a chunk the robot needs to complete its task has rarely been measured. We propose frequency-prefix execution (FPE), a training-free method that sends only the low-frequency part of each chunk, which carries its overall motion. The ro...

</details>

<details>
<summary>Share</summary>

```
Act on the Low Frequencies: Prefix Execution of Vision-Language-Action Chunks

Vision-language-action (VLA) policies control a robot by predicting short sequences of future actions, called action chunks.

arXiv: https://arxiv.org/abs/2611.41170

#VLA #robotics
```

</details>

---

### [A Dataset and Benchmark for End-of-Life Desktop Disassembly](https://arxiv.org/abs/2611.41449)

**Authors:** Chang Liu, Haiyang Zhao, Jiurun Song, Badrinath Balasubramaniam, Jiachen Li et al. (11 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41449) | [PDF](https://arxiv.org/pdf/2611.41449)

<details>
<summary>Abstract</summary>

End-of-life (EoL) desktop disassembly requires understanding the product's current state, identifying and locating components, and determining subsequent operations for both computer-assisted human disassembly and robotic planning and execution. Collected EoL desktops often vary across brands and models, and their internal configurations and conditions are not fully known beforehand, so decisions must be updated at each step as disassembly reveals hidden components and changes access to others. Studying these capabilities requires data that follow individual components and their changing state...

</details>

<details>
<summary>Share</summary>

```
A Dataset and Benchmark for End-of-Life Desktop Disassembly

End-of-life (EoL) desktop disassembly requires understanding the product's current state, identifying and locating components, and determining subsequent operations for both computer-assisted human disassembly and rob...

arXiv: https://arxiv.org/abs/2611.41449

#VLA #robotics
```

</details>

---

### [Harness$^2$: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation](https://arxiv.org/abs/2611.41846)

**Authors:** Zekai Li, Jiayi Yu, Jinlu Zhang, Leyao Wei, Xinze Liu et al. (18 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2611.41846) | [PDF](https://arxiv.org/pdf/2611.41846)

<details>
<summary>Abstract</summary>

Robot agents built on vision-language models (VLMs) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact. These agents improve by rewriting prompts, programs, and skill libraries around fixed models and generic tools, but what fine-grained tasks lack cannot be written: perception precise to the millimeter, and control fast and reliable enough for contact. These capabilities must be trained, and training them for each task is still human engineering. We present Harness$^2$, in which a coding...

</details>

<details>
<summary>Share</summary>

```
Harness$^2$: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation

Robot agents built on vision-language models (VLMs) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact.

arXiv: https://arxiv.org/abs/2611.41846

#VLA #robotics
```

</details>

---

## World Models (16)

### [WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation](https://arxiv.org/abs/2611.41757)

**Authors:** Chengzhi Wang, Yuke Zhao, Zanyang Huang, Zeyu Zhang, Shiyuan Zhang et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★★★

**Why surfaced:** "world model" in title; project page; code repo; robotics / embodied focus; posted in last 2 days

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

### [Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729)

**Authors:** Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41729) | [PDF](https://arxiv.org/pdf/2611.41729) | [Project Page](https://chenhongjin811.github.io/NavCWM/)

<details>
<summary>Abstract</summary>

Embodied navigation requires spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning. Yet current video world models often couple spatial state with visual appearance in pixel or latent rollouts, where mode collapse and limited cross-domain generalization remain persistent challenges. We introduce Navigation Code World Model (NavCWM), a training-free framework that decouples semantic path planning from visual rendering through executable 3D scene code. Given historical egocentric observations and a language instruction, its code front e...

</details>

<details>
<summary>Share</summary>

```
Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering

Embodied navigation requires spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning.

arXiv: https://arxiv.org/abs/2611.41729
Project page: https://chenhongjin811.github.io/NavCWM/

#worldmodels #robotics
```

</details>

---

### [Reciprocal World Models: Mutual Refinement of Planning and Imagination](https://arxiv.org/abs/2611.41827)

**Authors:** Yifei Dong, Fengyi Wu, Yetong Sha, Lingdong Kong, Wei Chow et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus; posted in last 2 days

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

### [WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception](https://arxiv.org/abs/2611.41697)

**Authors:** Yutian Zhang, Siyuan Ma, Runhan Huang, Hanyu Zhu, Yudong Gao et al. (12 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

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

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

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

**Why surfaced:** "world model" in title; code repo; posted in last 2 days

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

### [GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation](https://arxiv.org/abs/2611.41524)

**Authors:** Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu et al. (13 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus; posted in last 2 days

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

### [Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds](https://arxiv.org/abs/2611.41277)

**Authors:** Anbang Wang, Jiahao Lu, Yongsen Mao, Hongli Xu, Weilong Yan et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; posted in last 2 days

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

### [LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](https://arxiv.org/abs/2611.41903)

**Authors:** Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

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

**Why surfaced:** "world model" in title; posted in last 2 days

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

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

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

### [GOLeWM: Learning Object-Centric World Models with Joint Global and Slot Prediction](https://arxiv.org/abs/2611.41536)

**Authors:** Adriano Donninelli, Emanuele Panizon

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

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

**Why surfaced:** "world model" in title; posted in last 2 days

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

### [HoloMotion-2 Technical Report](https://arxiv.org/abs/2611.41643)

**Authors:** Liu Liu, Xihan Ma, Lulu Cao, Xuyuan Miao, Bo Zhang et al. (10 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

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

**Published:** 2026-11-30 | **Categories:** cs.LG, cs.RO, stat.ML | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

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

### [GeoSCope: Grounded, Stable and Controllable Driving World Models](https://arxiv.org/abs/2611.41463)

**Authors:** Marius Kästingschäfer, Sudhanshu Mittal, Sebastian Bernhard, Thomas Brox

**Published:** 2026-11-25 | **Categories:** cs.CV, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.41463) | [PDF](https://arxiv.org/pdf/2611.41463)

<details>
<summary>Abstract</summary>

Generative driving world models produce realistic video but lack grounding in a real location. Conditioned on their own predictions, they modify road layout and surrounding structures, causing long-horizon rollouts to diverge from the recorded scene. A policy evaluated in such rollouts is effectively tested on a different scene than the one recorded. We propose GeoSCope, a method that grounds driving world models in the geometry of a real route using only a single monocular recording. A dynamics-aware SLAM pipeline reconstructs a static 3D map of the route, which is rendered at the camera pose...

</details>

<details>
<summary>Share</summary>

```
GeoSCope: Grounded, Stable and Controllable Driving World Models

Generative driving world models produce realistic video but lack grounding in a real location.

arXiv: https://arxiv.org/abs/2611.41463

#worldmodels #robotics
```

</details>

---
