# Vision-Language-Action Models

Papers on VLAs and vision-language-action architectures for robotics.

**Last updated:** 2026-12-11 11:14 UTC

**Papers shown:** 131 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos](https://arxiv.org/abs/2612.16918)

**Authors:** Weiyu Zhao, Haozhe Xie, Shuo Yang, Sizhe Zhao, Huan Wang et al. (10 authors)

**Published:** 2026-12-10 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.16918) | [PDF](https://arxiv.org/pdf/2612.16918) | [Project Page](https://weiyu0726.github.io/midivla/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models are promising for general-purpose robotic manipulation, but their reliance on large-scale teleoperated trajectories limits scalability. We propose \textbf{MiDiVLA}, a framework for learning latent actions from unlabeled Internet videos through multi-scale decoupled dynamics modeling. The framework is motivated by two empirical observations: (1) action information is distributed across multiple quantization scales rather than confined to any individual scale, and (2) scale-specific constraints can reshape this distribution, and the coarsest scale is the only...

</details>

<details>
<summary>Share</summary>

```
MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos

Vision-language-action (VLA) models are promising for general-purpose robotic manipulation, but their reliance on large-scale teleoperated trajectories limits scalability.

arXiv: https://arxiv.org/abs/2612.16918
Project page: https://weiyu0726.github.io/midivla/

#VLA #robotics
```

</details>

---

### [FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models](https://arxiv.org/abs/2612.14847)

**Authors:** Andrey Moskalenko, Nazarii Karpov, Roman Tarasov, Nikita Kachaev, Albina Burlova et al. (11 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14847) | [PDF](https://arxiv.org/pdf/2612.14847) | [Code](https://github.com/emb-ai/FairACT)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models are commonly built on pretrained vision-language models (VLMs). However, the impact of robotics-specific adaptation on demographic fairness remains poorly understood. As robots move toward general-purpose operation in the real world, their alignment must be assessed not only through what they say, but also through what they do. Evaluating a VLM backbone through textual responses alone is insufficient to characterize the behavior of a VLA model, whose robotics-specific adaptation modules and action-generation components determine its interactions with the phy...

</details>

<details>
<summary>Share</summary>

```
FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models

Vision-Language-Action (VLA) models are commonly built on pretrained vision-language models (VLMs).

arXiv: https://arxiv.org/abs/2612.14847
Code: https://github.com/emb-ai/FairACT

#VLA #robotics
```

</details>

---

### [Visual State-Attention Stagnation for Detecting and Escaping VLA Failures](https://arxiv.org/abs/2612.16143)

**Authors:** Hyeonbeom Choi, Daechul Ahn, Taewook Kang, Jonghyun Choi

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.16143) | [PDF](https://arxiv.org/pdf/2612.16143) | [Project Page](https://hyeonbeomchoi.github.io/projects/vsas/)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models may enable general-purpose robotic manipulation, yet current state of the arts are often trapped in loops of ineffective actions, repeating similar actions from nearly unchanged observations until the execution budget runs out, leading to task failure. Existing approaches to detect or recover from failures typically rely on auxiliary models, labeled failure data, or repeated policy forward passes, limiting their practicality at deployment. In such loops, we instead look inside the policy and observe that its visual state and action-related visual attention j...

</details>

<details>
<summary>Share</summary>

```
Visual State-Attention Stagnation for Detecting and Escaping VLA Failures

Vision-Language-Action (VLA) models may enable general-purpose robotic manipulation, yet current state of the arts are often trapped in loops of ineffective actions, repeating similar actions from nearly unchanged obs...

arXiv: https://arxiv.org/abs/2612.16143
Project page: https://hyeonbeomchoi.github.io/projects/vsas/

#VLA #robotics
```

</details>

---

### [Bind-and-Reconstruct Post-Training for VLA In-Context Learning](https://arxiv.org/abs/2612.14355)

**Authors:** Taewook Kang, Minjae Lee, Minjae Lee, Jonghyun Choi

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14355) | [PDF](https://arxiv.org/pdf/2612.14355) | [Project Page](https://twkang43.github.io/projects/bridge)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) policies are fine-tuned to perform new tasks. However, fine-tuning for each newly encountered task incurs cumulative computational costs and task execution delays. Recent approaches thus enable In-Context Learning (ICL) in VLA policies through post-training, since pretrained VLA policies do not readily support ICL. Yet these approaches do not fully utilize demonstration information given as context, limiting task adaptation. To address this, we propose BRIDGE (Binding and Reconstruction for In-context Demonstration-Guided Execution), a post-training recipe that enh...

</details>

<details>
<summary>Share</summary>

```
Bind-and-Reconstruct Post-Training for VLA In-Context Learning

Vision-Language-Action (VLA) policies are fine-tuned to perform new tasks.

arXiv: https://arxiv.org/abs/2612.14355
Project page: https://twkang43.github.io/projects/bridge

#VLA #robotics
```

</details>

---

### [Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back](https://arxiv.org/abs/2612.14234)

**Authors:** Yu-Fan Lin, Chih-Chung Hsu, Xin Li, Ming-Ching Chang

**Published:** 2026-12-09 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14234) | [PDF](https://arxiv.org/pdf/2612.14234) | [Project Page](https://vanlinlin.github.io/instruction-writeback/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies follow instructions reliably on training scenes. However, given a new instruction in a familiar scene, a frozen policy often starts toward the named object and drifts back to the side its training prior prefers in closed loop. On two mugs differing only in color, $π_{0.5}$ aims its first action at the named mug on every start, yet picks it in only half of episodes, failing on the same side as visual feedback overwhelms the language cue. Probing nine VLA families, we find two regimes: instruction-infused (Type A) models carry language features into the imag...

</details>

<details>
<summary>Share</summary>

```
Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back

Vision-language-action (VLA) policies follow instructions reliably on training scenes.

arXiv: https://arxiv.org/abs/2612.14234
Project page: https://vanlinlin.github.io/instruction-writeback/

#VLA #robotics
```

</details>

---

### [GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models](https://arxiv.org/abs/2612.14078)

**Authors:** Kumar Manas, Sanjay Haresh, Pankhuri Vanjani, Zhuoyue Li, Rudolf Lioutikov et al. (6 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14078) | [PDF](https://arxiv.org/pdf/2612.14078) | [Project Page](https://kumarmanas.github.io/GPS-VLA/)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have recently made significant progress in manipulation tasks; however, they still struggle with multi-stage, long-horizon, and non-Markovian tasks. These tasks require memory beyond current observations, often requiring the retention of both fine-grained visual information from past observations and task-specific knowledge accumulated across events. Existing approaches use keyframes, context-window scaling, textual memory, or explicit records, and some combine multiple representations. However, combining these representations does not guarantee that both ef...

</details>

<details>
<summary>Share</summary>

```
GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models

Vision-Language-Action (VLA) models have recently made significant progress in manipulation tasks; however, they still struggle with multi-stage, long-horizon, and non-Markovian tasks.

arXiv: https://arxiv.org/abs/2612.14078
Project page: https://kumarmanas.github.io/GPS-VLA/

#VLA #robotics
```

</details>

---

### [Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](https://arxiv.org/abs/2612.13645)

**Authors:** Sweta Jena, Shruthi Muthukumar, Adithya Casichetty Addepalli, Likhit Bhogadi, Ronit Jalihal et al. (7 authors)

**Published:** 2026-12-08 | **Categories:** cs.AI, cs.LG, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13645) | [PDF](https://arxiv.org/pdf/2612.13645) | [Code](https://github.com/sweta-98/RSAI_VLA_interp)

<details>
<summary>Abstract</summary>

Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures. Furthermore, the scarcity of robotics data constrains conventional interpretability methods. We address both challenges via inference-time steering. We apply a Sparse Autoencoder (SAE) based steering method that operates directly on weight vectors rather than activations, disentangling polysemantic features to precisely amplify target concepts without additional training data. Usin...

</details>

<details>
<summary>Share</summary>

```
Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models

Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures.

arXiv: https://arxiv.org/abs/2612.13645
Code: https://github.com/sweta-98/RSAI_VLA_interp

#VLA #robotics
```

</details>

---

### [KPE-AC: Kinetic Path Energy for Adaptive Chunking in Vision-Language-Action Models](https://arxiv.org/abs/2612.10401)

**Authors:** Junhyuk Lee, Mangyu Kong, Sekwon Oh, Euntai Kim

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.10401) | [PDF](https://arxiv.org/pdf/2612.10401) | [Project Page](https://crkdljh.github.io/KPE-AC/)

<details>
<summary>Abstract</summary>

Action chunking enables a vision-language-action (VLA) policy to predict multiple future actions in a single inference, improving efficiency while maintaining temporal coherence. A main challenge is selecting the execution horizon---that is, how many actions from the generated chunk to execute before querying the policy again. Short horizons allow frequent observation updates and more precise control but require more computation, whereas long horizons reduce inference frequency but delay responses to changes in the environment. Recent works have proposed adaptive execution-horizon selection me...

</details>

<details>
<summary>Share</summary>

```
KPE-AC: Kinetic Path Energy for Adaptive Chunking in Vision-Language-Action Models

Action chunking enables a vision-language-action (VLA) policy to predict multiple future actions in a single inference, improving efficiency while maintaining temporal coherence.

arXiv: https://arxiv.org/abs/2612.10401
Project page: https://crkdljh.github.io/KPE-AC/

#VLA #robotics
```

</details>

---

### [VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning](https://arxiv.org/abs/2612.10381)

**Authors:** Hoonhee Cho, Jae-Young Kang, Youngho Kim, Taeyeop Lee, Minjun Kang et al. (6 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.10381) | [PDF](https://arxiv.org/pdf/2612.10381) | [Project Page](https://vmvla.github.io)

<details>
<summary>Abstract</summary>

Monocular Vision-Language-Action (VLA) policies offer a simple and deployable interface for robot manipulation, requiring only a single RGB image at inference time. However, they remain highly sensitive to camera viewpoint changes. Even when the scene and language instruction remain unchanged, shifts in camera pose can substantially degrade task performance. This sensitivity arises because fixed-view demonstrations can encourage policies to rely on view-specific appearance cues. We propose VM-VLA, a viewpoint-robust monocular VLA framework that leverages multi-view information during training...

</details>

<details>
<summary>Share</summary>

```
VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning

Monocular Vision-Language-Action (VLA) policies offer a simple and deployable interface for robot manipulation, requiring only a single RGB image at inference time.

arXiv: https://arxiv.org/abs/2612.10381
Project page: https://vmvla.github.io

#VLA #robotics
```

</details>

---

### [Credit Where Credit Is Due: Milestone-Guided Reinforcement Learning for Vision-Language-Action Models](https://arxiv.org/abs/2612.09598)

**Authors:** Changhua Xu, En Yu, Junyu Xuan, Guangquan Zhang, Jie Lu

**Published:** 2026-12-06 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.09598) | [PDF](https://arxiv.org/pdf/2612.09598) | [Project Page](https://jyugo-15.github.io/Every-Step-Counts/)

<details>
<summary>Abstract</summary>

Reinforcement learning (RL) has emerged as an effective approach to post-training vision-language-action (VLA) models. However, coarse-grained task-outcome rewards leave intermediate achievements unrewarded in failed rollouts and provide delayed feedback in successful ones, limiting sample efficiency and complicating credit assignment. Therefore, we propose Every Step Counts (ESC), a milestone-guided framework for VLA post-training that rewards verified intermediate achievements at their completion times to enable learning from partial successes and reduce feedback delays. Specifically, ESC de...

</details>

<details>
<summary>Share</summary>

```
Credit Where Credit Is Due: Milestone-Guided Reinforcement Learning for Vision-Language-Action Models

Reinforcement learning (RL) has emerged as an effective approach to post-training vision-language-action (VLA) models.

arXiv: https://arxiv.org/abs/2612.09598
Project page: https://jyugo-15.github.io/Every-Step-Counts/

#VLA #robotics
```

</details>

---

### [Robo3DSG: Benchmarking Spatial Understanding in Vision-Language-Action Models](https://arxiv.org/abs/2612.09378)

**Authors:** Huy Hoang Nguyen, Truong Thanh Nguyen, Doanh Le Thien, Pham Tri Quang, Daniel Sonntag et al. (9 authors)

**Published:** 2026-12-06 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.09378) | [PDF](https://arxiv.org/pdf/2612.09378) | [Project Page](https://robo3dsg.github.io/)

<details>
<summary>Abstract</summary>

A vision-language-action model (VLA) that succeeds 99% of the time on LIBERO-Spatial can still fail to tell the correct object when visually identical objects are rearranged. Current benchmarks cannot expose this, because they score whether a task finished, and cannot distinguish between errors in selecting the intended object based on its spatial relation and errors in achieving the requested relation. We introduce Robo3DSG (Robot 3D Scene Graph), a dataset and benchmark that measures spatial understanding at the level of the relation. The dataset contains 38k demonstrations over 400 relation...

</details>

<details>
<summary>Share</summary>

```
Robo3DSG: Benchmarking Spatial Understanding in Vision-Language-Action Models

A vision-language-action model (VLA) that succeeds 99% of the time on LIBERO-Spatial can still fail to tell the correct object when visually identical objects are rearranged.

arXiv: https://arxiv.org/abs/2612.09378
Project page: https://robo3dsg.github.io/

#VLA #robotics
```

</details>

---

### [RoboMOPD: Interaction-Efficient Multi-Teacher On-Policy Distillation for Flow-Based Vision-Language-Action Models](https://arxiv.org/abs/2612.09185)

**Authors:** Xinyu Zhou, Jie Peng, Yifan Li, Bo Yan, Song Wang et al. (8 authors)

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.09185) | [PDF](https://arxiv.org/pdf/2612.09185) | [Project Page](https://zh-xinyu.github.io/robomopd-page)

<details>
<summary>Abstract</summary>

Task-specific post-training yields specialized vision-language-action (VLA) models whose capabilities remain fragmented across separate checkpoints. We formulate consolidating them into one shared policy as multi-teacher on-policy distillation (MOPD) under a tight, shared environment interaction budget, querying specialists along closed-loop student rollouts while jointly targeting average success and worst-case specialist shortfalls. However, costly robot rollouts limit trajectories -- and thus supervision -- per round, while uneven task progress leaves lagging groups behind under uniform bud...

</details>

<details>
<summary>Share</summary>

```
RoboMOPD: Interaction-Efficient Multi-Teacher On-Policy Distillation for Flow-Based Vision-Language-Action Models

Task-specific post-training yields specialized vision-language-action (VLA) models whose capabilities remain fragmented across separate checkpoints.

arXiv: https://arxiv.org/abs/2612.09185
Project page: https://zh-xinyu.github.io/robomopd-page

#VLA #robotics
```

</details>

---

### [Sight-RLT: Control-Oriented RL Tokens from Vision-Language-Action Models](https://arxiv.org/abs/2612.07033)

**Authors:** Zixuan Huang, Yanxiang Ma, Jianyuan Guo, Jiaqi Liu, Leyang Wang et al. (10 authors)

**Published:** 2026-12-04 (updated 2026-12-10) | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.07033) | [PDF](https://arxiv.org/pdf/2612.07033) | [Project Page](https://thesleepypig.github.io/Sight-RLT-web/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models provide a foundation for lightweight online reinforcement learning in fine manipulation. However, reconstructing their hidden features does not guarantee that control-relevant information is preserved, and a lightweight controller must also learn to use the resulting readouts effectively. To address these challenges, we propose Sight-RLT, a framework for extracting and aggregating control-relevant readouts from frozen VLA features. Hidden pooling serves as our primary readout, exposing the mean response of each original VLA feature channel without additional...

</details>

<details>
<summary>Share</summary>

```
Sight-RLT: Control-Oriented RL Tokens from Vision-Language-Action Models

Vision-language-action (VLA) models provide a foundation for lightweight online reinforcement learning in fine manipulation.

arXiv: https://arxiv.org/abs/2612.07033
Project page: https://thesleepypig.github.io/Sight-RLT-web/

#VLA #robotics
```

</details>

---

### [Behavior-Aligned Embodied Visual Restoration for Vision-Language-Action Models in Smoke-Obscured Environments](https://arxiv.org/abs/2612.10315)

**Authors:** Qianfeng Yang, Xiang Chen, Jinhui Tang, Shuqiang Jiang, Jinshan Pan et al. (6 authors)

**Published:** 2026-12-07 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.10315) | [PDF](https://arxiv.org/pdf/2612.10315) | [Code](https://github.com/QianfengY/SmokeVLA)

<details>
<summary>Abstract</summary>

Dynamic smoke obscures action-relevant visual cues and can disrupt the closed-loop execution of vision-language-action (VLA) policies. Although visual restoration improves visibility, image fidelity alone does not determine whether restored observations support successful robotic manipulation. We propose SmokeVLA, a behavior-aligned embodied visual restoration framework that combines observation-dependent policy feedback with clean-reference supervision. Starting from an initial restoration, policy-driven evidence restoration measures the VLA's directional sensitivity to restoration-induced im...

</details>

<details>
<summary>Share</summary>

```
Behavior-Aligned Embodied Visual Restoration for Vision-Language-Action Models in Smoke-Obscured Environments

Dynamic smoke obscures action-relevant visual cues and can disrupt the closed-loop execution of vision-language-action (VLA) policies.

arXiv: https://arxiv.org/abs/2612.10315
Code: https://github.com/QianfengY/SmokeVLA

#VLA #robotics
```

</details>

---

### [Clutch: Reasoning by Consequence with Selective Chain-of-Thought for Driving VLAs](https://arxiv.org/abs/2612.06901)

**Authors:** Jacob Yeung, Wenyuan Zhang, Nadine Chang, Michael J. Tarr, Deva Ramanan et al. (8 authors)

**Published:** 2026-12-04 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06901) | [PDF](https://arxiv.org/pdf/2612.06901) | [Project Page](https://jacobyeung.org/clutch/)

<details>
<summary>Abstract</summary>

Embodied agents must decide when explicit reasoning improves an action, and then carry out the action the reasoning states. Driving vision-language-action models (VLAs) write their reasoning as a chain of thought (CoT) before they output a trajectory, yet always using CoT yields small gains over never using it and can even degrade driving performance. Across six VLAs, we find that CoT improves driving performance when the car must act, such as passing a stopped car or taking a turn, and degrades it when the car should keep going in its lane. CoT degrades driving performance for two reasons: th...

</details>

<details>
<summary>Share</summary>

```
Clutch: Reasoning by Consequence with Selective Chain-of-Thought for Driving VLAs

Embodied agents must decide when explicit reasoning improves an action, and then carry out the action the reasoning states.

arXiv: https://arxiv.org/abs/2612.06901
Project page: https://jacobyeung.org/clutch/

#VLA #robotics
```

</details>

---

### [Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation](https://arxiv.org/abs/2612.17206)

**Authors:** Le Liu, Yuhang Yang, Xuan Gao, Zefan Tian, Yiheng Zhang et al. (9 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.17206) | [PDF](https://arxiv.org/pdf/2612.17206)

<details>
<summary>Abstract</summary>

Language-guided UAV navigation requires connecting instructions to three-dimensional motion and its visual consequences. Vision-language-action models (VLAs) and world action models (WAMs) often leave spatial structure implicit, while geometric foundation models (GFMs) encode spatial knowledge but lack vision-instruction priors for task-conditioned control. We present WarpGeo-VLA, which combines VLA instruction understanding with geometric prediction and action refinement. To support future prediction under large UAV viewpoint changes, we use current depth and a VLA motion proposal to warp the...

</details>

<details>
<summary>Share</summary>

```
Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation

Language-guided UAV navigation requires connecting instructions to three-dimensional motion and its visual consequences.

arXiv: https://arxiv.org/abs/2612.17206

#VLA #robotics
```

</details>

---

### [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models](https://arxiv.org/abs/2612.17024)

**Authors:** Diyuan Hou, Yifan Tang, Zhicheng Li, MingMing Yu, Yuxin Lin et al. (9 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.17024) | [PDF](https://arxiv.org/pdf/2612.17024)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have demonstrated strong capabilities in robotic manipulation, but ensuring safety while maintaining task performance remains challenging. Existing runtime safety filters typically enforce geometric constraints by minimizing deviations from nominal actions, yet lack explicit guidance for advancing the task when those actions are obstructed. To address this limitation, we propose DoS-VLA, a two-stage framework comprising task-guided safety teacher construction and event-aware policy distillation. In the first stage, the teacher incorporates stage-dependent ge...

</details>

<details>
<summary>Share</summary>

```
DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models

Vision-Language-Action (VLA) models have demonstrated strong capabilities in robotic manipulation, but ensuring safety while maintaining task performance remains challenging.

arXiv: https://arxiv.org/abs/2612.17024

#VLA #robotics
```

</details>

---

### [FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models](https://arxiv.org/abs/2612.16444)

**Authors:** Shenli Zheng, Yu Zhong, Jiacheng Yang, Rongyu Zhang, Zhou Fang et al. (11 authors)

**Published:** 2026-12-10 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.16444) | [PDF](https://arxiv.org/pdf/2612.16444)

<details>
<summary>Abstract</summary>

Robotic manipulation requires precise visual detail and broader scene context, yet their relevance shifts across camera views as a task unfolds. Vision-language-action (VLA) models typically pass dense visual tokens from every view to the policy backbone at each planning step, incurring computation for both task-relevant evidence and redundant regions. We present FocalRoute, a task-conditioned visual routing framework that balances explicit detail with compressed context. A Visual Token Selector branch jointly selects task-relevant visual tokens across views, while a Visual Token Aggregator br...

</details>

<details>
<summary>Share</summary>

```
FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models

Robotic manipulation requires precise visual detail and broader scene context, yet their relevance shifts across camera views as a task unfolds.

arXiv: https://arxiv.org/abs/2612.16444

#VLA #robotics
```

</details>

---

### [Showing Its Hand: Gradient Inversion Attacks Against Vision-Language-Action Models](https://arxiv.org/abs/2612.15873)

**Authors:** Fei Wang

**Published:** 2026-12-09 | **Categories:** cs.CR, cs.LG, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.15873) | [PDF](https://arxiv.org/pdf/2612.15873)

<details>
<summary>Abstract</summary>

Robots now learn their work from demonstrations recorded on factory floors, in hospitals and in homes, and federated fine-tuning promises that these recordings never leave the site: the vision-language-action (VLA) model travels, and only gradients come back. Whether those gradients keep the secret is an open question, because gradient inversion was developed on image classifiers, language models and small reinforcement-learning agents, and a VLA looks like a much harder target: it is large, pretrained and mostly frozen, and it buries its continuous actions under random noise that the client n...

</details>

<details>
<summary>Share</summary>

```
Showing Its Hand: Gradient Inversion Attacks Against Vision-Language-Action Models

Robots now learn their work from demonstrations recorded on factory floors, in hospitals and in homes, and federated fine-tuning promises that these recordings never leave the site: the vision-language-action (VLA) mo...

arXiv: https://arxiv.org/abs/2612.15873

#VLA #robotics
```

</details>

---

### [Efficient Real-World RL Post-Training in OOD Environments](https://arxiv.org/abs/2612.15351)

**Authors:** Fan Yang, Ziqian Wang, Jialan Wu, Dmitry Berenson

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.15351) | [PDF](https://arxiv.org/pdf/2612.15351) | [Project Page](https://um-arm-lab.github.io/DEPO/)

<details>
<summary>Abstract</summary>

Pretrained robot policies, such as Vision-Language-Action (VLA) models, can fail after supervised fine-tuning (SFT) when the task setup changes, especially on contact-rich tasks. Real-world reinforcement learning (RL) is widely used to adapt such policies, but when the SFT policy rarely succeeds in the target environment, existing real-world RL methods become inefficient and can fail to improve the policy. We study real-world RL in such out-of-distribution (OOD) target environments. Unlike most real-world RL methods, we collect no additional demonstrations in the OOD target environment, and in...

</details>

<details>
<summary>Share</summary>

```
Efficient Real-World RL Post-Training in OOD Environments

Pretrained robot policies, such as Vision-Language-Action (VLA) models, can fail after supervised fine-tuning (SFT) when the task setup changes, especially on contact-rich tasks.

arXiv: https://arxiv.org/abs/2612.15351
Project page: https://um-arm-lab.github.io/DEPO/

#VLA #robotics
```

</details>

---

### [GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models](https://arxiv.org/abs/2612.14599)

**Authors:** Jiahui Zhang, Dingran Dong, Yanfang Li, Jianhui Zhang, Liqi Yan et al. (8 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14599) | [PDF](https://arxiv.org/pdf/2612.14599)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models provide an important foundation for generalist robot manipulation. Existing methods typically predict control commands conditioned on visual and language features. Although visual features retain information about changes in target position, the action expert must implicitly learn to translate this information into robot motion. Generated actions can therefore depend on demonstration layouts and struggle to adjust to target position changes during execution. We propose GeoAct, an Explicit Geometric Action Decoding framework that changes the action expert's o...

</details>

<details>
<summary>Share</summary>

```
GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models

Vision-language-action (VLA) models provide an important foundation for generalist robot manipulation.

arXiv: https://arxiv.org/abs/2612.14599

#VLA #robotics
```

</details>

---

### [RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models](https://arxiv.org/abs/2612.14342)

**Authors:** Seunghun Baek, Minjae Lee, Won Hwa Kim

**Published:** 2026-12-09 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14342) | [PDF](https://arxiv.org/pdf/2612.14342)

<details>
<summary>Abstract</summary>

Pretrained vision-language-action models (VLAs) heavily rely on wrist views that may be unavailable at deployment. We introduce RayWrist, a learned adapter that completes missing wrist features while keeping the pretrained visual encoder and policy frozen. Robot-camera geometry selects a tool-centered crop to expose local interaction cues and organizes its features in a tool-frame grid. A learned readout aggregates spatial evidence along wrist-camera rays to complete the policy's native wrist tokens. Deployment uses retained RGB observations, robot state, and camera calibration, without depth...

</details>

<details>
<summary>Share</summary>

```
RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models

Pretrained vision-language-action models (VLAs) heavily rely on wrist views that may be unavailable at deployment.

arXiv: https://arxiv.org/abs/2612.14342

#VLA #robotics
```

</details>

---

### [Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model](https://arxiv.org/abs/2612.14139)

**Authors:** Xin Liu, Qichen Tan, Ziyi Liu, Pingfu Chao, Zhijun Li

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14139) | [PDF](https://arxiv.org/pdf/2612.14139)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have shown strong performance in robotic manipulation, but their performance can degrade when camera viewpoints and object poses differ from those encountered during training. Existing VLAs enhance spatial perception through multi-view fusion or explicit geometric representations, yet often cannot effectively model the relative geometry between visual observations and the robot's end-effector or integrate this geometry into action generation. To address this limitation, we propose Gaia-VLA, a hierarchical VLA framework with Visual-Action Spatial Guidance. Ga...

</details>

<details>
<summary>Share</summary>

```
Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model

Vision-language-action (VLA) models have shown strong performance in robotic manipulation, but their performance can degrade when camera viewpoints and object poses differ from those encountered during training.

arXiv: https://arxiv.org/abs/2612.14139

#VLA #robotics
```

</details>

---

### [PRESAGE: Predictive RErouting for Safe Action GEneration](https://arxiv.org/abs/2612.14886)

**Authors:** Gabriel Peixoto de Carvalho, Fernanda Miyuki Yamada, Hiroki Takahashi, Tetsuya Sawanobori, Takato Horii

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.LG, eess.SY | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14886) | [PDF](https://arxiv.org/pdf/2612.14886) | [Project Page](https://gabrielpeixoto-cvai.github.io/en/projects/presage/)

<details>
<summary>Abstract</summary>

From diffusion planners to vision-language-action models, generative motion policies learn complex manipulation from demonstrations. However, they have no mechanism to avoid collisions with a previously unseen or moving obstacle. We present PRESAGE, a training-free safety layer that uses a single control barrier function specification to protect the whole arm of a robot under a frozen generative policy against collisions. The specification is enforced as soft guidance at generation time, as a model predictive control filter at execution time, or as both. The layer reroutes every arm link and t...

</details>

<details>
<summary>Share</summary>

```
PRESAGE: Predictive RErouting for Safe Action GEneration

From diffusion planners to vision-language-action models, generative motion policies learn complex manipulation from demonstrations.

arXiv: https://arxiv.org/abs/2612.14886
Project page: https://gabrielpeixoto-cvai.github.io/en/projects/presage/

#VLA #robotics
```

</details>

---

### [Asking Only When Necessary: Selective Human Intervention for Lab-Protocol-Aware VLA Adaptation](https://arxiv.org/abs/2612.14004)

**Authors:** Yu Zhou, Guoyue Xu, Zhiyuan Li, Ruochu Yang, Mengzhao Jia et al. (8 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14004) | [PDF](https://arxiv.org/pdf/2612.14004) | [Project Page](https://sites.google.com/view/protoask)

<details>
<summary>Abstract</summary>

Self-driving laboratories (SDLs) aim to reduce human effort through robotic automation, yet laboratory operation often involves site-specific safety protocols that require contextual human judgment unknown to a pretrained vision-language-action (VLA) policy. Continuous human supervision provides safeguards, but limits the autonomy and scalability that SDLs seek to achieve. We introduce ProtoAsk, a protocol-aware human-intervention framework that learns when a pretrained VLA-generated action chunk should request human review, therefore reducing the human effort in providing corrective demonstra...

</details>

<details>
<summary>Share</summary>

```
Asking Only When Necessary: Selective Human Intervention for Lab-Protocol-Aware VLA Adaptation

Self-driving laboratories (SDLs) aim to reduce human effort through robotic automation, yet laboratory operation often involves site-specific safety protocols that require contextual human judgment unknown to a pretra...

arXiv: https://arxiv.org/abs/2612.14004
Project page: https://sites.google.com/view/protoask

#VLA #robotics
```

</details>

---

### [RoboShadow: Benchmarking Bimanual Manipulation Policies in the Simulated Shadow of a Real Workbench](https://arxiv.org/abs/2612.09980)

**Authors:** Jia-Peng Zhang, Kui Huang, Kejin Wang, Dong Han, Geng-Chen Cao et al. (11 authors)

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.09980) | [PDF](https://arxiv.org/pdf/2612.09980) | [Project Page](https://cscg.fit/roboshadow/)

<details>
<summary>Abstract</summary>

Generalist manipulation policies -- vision-language-action models (VLAs), world action models (WAMs) and, increasingly, vision-language models (VLMs) acting as policies -- are now ranked on purely simulated benchmarks. Two questions are left open: do these simulated scores transfer to the real robot, and are policies with very different inference speeds compared fairly? We present RoboShadow, a benchmark whose simulator is the calibrated shadow of a real dual-arm workbench. We calibrate the workbench, teleoperate real tasks, and rebuild them in simulation with an agentic real-to-sim pipeline t...

</details>

<details>
<summary>Share</summary>

```
RoboShadow: Benchmarking Bimanual Manipulation Policies in the Simulated Shadow of a Real Workbench

Generalist manipulation policies -- vision-language-action models (VLAs), world action models (WAMs) and, increasingly, vision-language models (VLMs) acting as policies -- are now ranked on purely simulated benchmarks.

arXiv: https://arxiv.org/abs/2612.09980
Project page: https://cscg.fit/roboshadow/

#VLA #robotics
```

</details>

---

### [LoopVLN: A Dual-Brain Harness Coupling Reasoning and VLA Execution Loops for Agentic Vision-and-Language Navigation](https://arxiv.org/abs/2612.08956)

**Authors:** Ning Yang, Ziheng He, Jianhua Yang, Jiabing Yang, Qisen Ma et al. (9 authors)

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08956) | [PDF](https://arxiv.org/pdf/2612.08956) | [Project Page](https://yangning-k.github.io/LoopVLN/)

<details>
<summary>Abstract</summary>

Recent agentic vision-and-language navigation (VLN) methods improve the flexibility of conventional VLN by invoking general-purpose foundation models to interpret observations, select actions, and revise routes. However, relying on the same high-level reasoner for primitive-action control requires frequent, expensive model invocations even for routine local movements. Even when a local subgoal such as passing through a doorway remains fixed, physical execution requires continuous visual adjustments, creating a severe bottleneck in inference latency and computational cost. To bridge this gap, w...

</details>

<details>
<summary>Share</summary>

```
LoopVLN: A Dual-Brain Harness Coupling Reasoning and VLA Execution Loops for Agentic Vision-and-Language Navigation

Recent agentic vision-and-language navigation (VLN) methods improve the flexibility of conventional VLN by invoking general-purpose foundation models to interpret observations, select actions, and revise routes.

arXiv: https://arxiv.org/abs/2612.08956
Project page: https://yangning-k.github.io/LoopVLN/

#VLA #robotics
```

</details>

---

### [From a Few Demos to the Whole Table: Active Noise Maps for Spatial Generalization of VLA Policies](https://arxiv.org/abs/2612.08215)

**Authors:** Jiurun Song, Chang Liu, Davood Soleymanzadeh, Minghui Zheng, Xiao Liang

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08215) | [PDF](https://arxiv.org/pdf/2612.08215) | [Project Page](https://9r-song.github.io/aims-vla/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies exhibit broad manipulation capabilities, yet even simple changes in object placement can sharply degrade their performance. A key observation is that spatial shifts can disrupt the policy's early actions, preventing the robot from reaching states where its learned manipulation skills can succeed. For flow-based VLAs such as $π_{0.5}$, actions are generated from sampled noise, and different noise initializations can lead to markedly different behaviors. This inspires the central idea behind our work: can we identify effective noise interventions from just a...

</details>

<details>
<summary>Share</summary>

```
From a Few Demos to the Whole Table: Active Noise Maps for Spatial Generalization of VLA Policies

Vision-language-action (VLA) policies exhibit broad manipulation capabilities, yet even simple changes in object placement can sharply degrade their performance.

arXiv: https://arxiv.org/abs/2612.08215
Project page: https://9r-song.github.io/aims-vla/

#VLA #robotics
```

</details>

---

### [GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models](https://arxiv.org/abs/2612.16438)

**Authors:** Haijier Chen, Shoujian Zhang, Xiaoquan Sun, Bo Chen, Ziyi Ding et al. (11 authors)

**Published:** 2026-12-10 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.16438) | [PDF](https://arxiv.org/pdf/2612.16438)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have achieved notable progress in general-purpose robotic manipulation. However, their visual representations often lack explicit modeling and supervision of 3D spatial structure and geometric relations, which results in degraded performance under environmental perturbations and insufficient precision for contact-rich, fine-grained tasks. While recent geometry-aware VLA methods incorporate geometric information into policy learning, they are often tightly coupled to backbone-specific architectures and cannot be easily adapted to different base VLAs. To addre...

</details>

<details>
<summary>Share</summary>

```
GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models

Vision-Language-Action (VLA) models have achieved notable progress in general-purpose robotic manipulation.

arXiv: https://arxiv.org/abs/2612.16438

#VLA #robotics
```

</details>

---

### [Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models](https://arxiv.org/abs/2612.15996)

**Authors:** Sohyun An, Jieyu Lin, Anxhelo Diko, Ziyun Li, Vikas Natesh et al. (12 authors)

**Published:** 2026-12-10 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.15996) | [PDF](https://arxiv.org/pdf/2612.15996)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models benefit from complementary camera views that mitigate occlusions and limited visibility in robotic manipulation. However, conventional multi-view processing increases visual encoding costs and introduces numerous visual tokens into the large Vision-Language Model (VLM), substantially increasing computation during training and inference. We propose \textbf{Edge-Expert VLA (EE-VLA)}, an efficient and scalable framework that preserves the host VLA's original vision--language pathway while assigning lightweight visual experts to additional cameras. Each expert e...

</details>

<details>
<summary>Share</summary>

```
Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models

Vision-Language-Action (VLA) models benefit from complementary camera views that mitigate occlusions and limited visibility in robotic manipulation.

arXiv: https://arxiv.org/abs/2612.15996

#VLA #robotics
```

</details>

---

### [Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation](https://arxiv.org/abs/2612.14495)

**Authors:** Jiacong Zhou, Jiaxu Miao, Yourun Lin, Tian Xu, Xiaoxing You et al. (6 authors)

**Published:** 2026-12-09 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14495) | [PDF](https://arxiv.org/pdf/2612.14495)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have emerged as a powerful paradigm for closed-loop robot control, yet their limited memory remains a critical bottleneck for long-horizon embodied manipulation. Existing memory-augmented VLAs typically rely on short temporal windows, recurrent memory, or keyframe-based visual memories. These approaches either emphasize recent context, compress away long-range information, or commit to keyframes before later decisions reveal what is needed, making it difficult to jointly maintain temporal continuity and preserve task-relevant evidence over long horizons. To...

</details>

<details>
<summary>Share</summary>

```
Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation

Vision-Language-Action (VLA) models have emerged as a powerful paradigm for closed-loop robot control, yet their limited memory remains a critical bottleneck for long-horizon embodied manipulation.

arXiv: https://arxiv.org/abs/2612.14495

#VLA #robotics
```

</details>

---

### [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132)

**Authors:** Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui et al. (10 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.17132) | [PDF](https://arxiv.org/pdf/2612.17132)

<details>
<summary>Abstract</summary>

The high inference latency of vision-language-action (VLA) policies remains a major obstacle to real-time robot control. Asynchronous action chunking overlaps VLA inference with robot execution, but each new chunk is still planned from a stale visual observation, causing observation-execution misalignment. We propose WM4VLA, a real-time VLA inference framework that mitigates this misalignment by forecasting the execution-time observation. WM4VLA follows an execution-aligned schedule that coordinates ongoing robot execution with sequential world-model forecasting and VLA inference. As the robot...

</details>

<details>
<summary>Share</summary>

```
Real-Time VLAs with World Model Foresight

The high inference latency of vision-language-action (VLA) policies remains a major obstacle to real-time robot control.

arXiv: https://arxiv.org/abs/2612.17132

#VLA #robotics
```

</details>

---

### [Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning](https://arxiv.org/abs/2612.16706)

**Authors:** Zirui Li, Zhiqi Mao, Dongming Wu, Qihang Huang, Yangang Ren et al. (8 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.16706) | [PDF](https://arxiv.org/pdf/2612.16706)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies must keep acquiring skills after deployment, but fine-tuning them on a new task can erase the skills they already have. We present, to the best of our knowledge, the first study of weight-space programming (WSP) for continual learning of VLA manipulation policies, in which a language-model agent reads and edits network weights directly. In our learn-then-edit method, ALTER (Agent-Led Tuning-free Editing for Robots), gradient-based LoRA fine-tuning learns the new task; an LLM agent, GPT-6 Astra, then writes a short, gradient-free program that keeps the low-...

</details>

<details>
<summary>Share</summary>

```
Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning

Vision-language-action (VLA) policies must keep acquiring skills after deployment, but fine-tuning them on a new task can erase the skills they already have.

arXiv: https://arxiv.org/abs/2612.16706

#VLA #robotics
```

</details>

---

### [SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery](https://arxiv.org/abs/2612.16278)

**Authors:** Boxiang Wang, Huizhi Chen, Zhiquan Wang, Zhaolin Yuan, Chao Yao

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.16278) | [PDF](https://arxiv.org/pdf/2612.16278)

<details>
<summary>Abstract</summary>

Recent advances in vision-language-action (VLA) models have demonstrated strong generalization in robotic manipulation, yet long-horizon execution remains vulnerable to perception and control disturbances. Existing monitors detect anomalies but lack physical attribution, while rollback recovery can discard valid progress. Moreover, failure annotations remain costly despite the availability of successful demonstrations. To address these challenges, we propose a runtime diagnosis-to-recovery framework, that leverages successful executions as both priors for learning execution consistency and ref...

</details>

<details>
<summary>Share</summary>

```
SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery

Recent advances in vision-language-action (VLA) models have demonstrated strong generalization in robotic manipulation, yet long-horizon execution remains vulnerable to perception and control disturbances.

arXiv: https://arxiv.org/abs/2612.16278

#VLA #robotics
```

</details>

---

### [How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies](https://arxiv.org/abs/2612.16123)

**Authors:** Ruoyu Wang, Mingyu Ma, Xintong Liu, Shengyao Zhou, Ying Wang et al. (8 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.16123) | [PDF](https://arxiv.org/pdf/2612.16123)

<details>
<summary>Abstract</summary>

In vision-language-action (VLA) models, action chunking is a key technique for improving robotic manipulation capabilities. However, longer action chunks slow the model's response to new information, whereas shorter chunks are more prone to motion discontinuities due to mode switching. Therefore, selecting the optimal chunk length remains a major challenge. Existing methods based on empirically selected chunk lengths constrain the performance and scalability of VLA models across different manipulation tasks during inference. To address this issue, we propose Interaction-Guided Action Chunking...

</details>

<details>
<summary>Share</summary>

```
How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies

In vision-language-action (VLA) models, action chunking is a key technique for improving robotic manipulation capabilities.

arXiv: https://arxiv.org/abs/2612.16123

#VLA #robotics
```

</details>

---

### [PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172)

**Authors:** Ruiyang Si, Guodong Lv, Jiayu Huang, Haoqing Wang, Xiaoyi Zhang et al. (20 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.17172) | [PDF](https://arxiv.org/pdf/2612.17172) | [Project Page](https://dagroup-pku.github.io/PyRUA-Lean/coder/)

<details>
<summary>Abstract</summary>

Robot-use agents must reconcile two seemingly competing objectives: real-time execution and open-world generalization. We observe that the need for explicit reasoning is intrinsically tied to text-based action representation. Things become different when it comes to code-based action representation. While conventional end-effector (EEF) actions encode isolated motions, executable code inherently captures spatial relationships, temporal dependencies, and compositional logic, making much of the explicit chain-of-thought redundant. This motivates Residual Contextual Reasoning (RCR), which replace...

</details>

<details>
<summary>Share</summary>

```
PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent

Robot-use agents must reconcile two seemingly competing objectives: real-time execution and open-world generalization.

arXiv: https://arxiv.org/abs/2612.17172
Project page: https://dagroup-pku.github.io/PyRUA-Lean/coder/

#VLA #robotics
```

</details>

---

### [From My Robot to Yours: Turning Local Experience into Transferable Robot Skills](https://arxiv.org/abs/2612.17072)

**Authors:** Peiyan Li, Tianyi Xia, Yunfan Lou, Yutao Wang, Xiyu Zhu et al. (37 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.17072) | [PDF](https://arxiv.org/pdf/2612.17072) | [Project Page](https://robot-opensauce.github.io/)

<details>
<summary>Abstract</summary>

Robot developers accumulate valuable experience when implementing and debugging tasks. To transfer this experience to a new embodiment, camera, or scene, learning-based approaches typically require new data and retraining of model weights. Instead, we investigate whether coding agents can distill this experience into explicit task skills, which another agent can adapt to a different robot without new data or retraining. To validate this possibility, we introduce OpenSauce, a framework and sharing platform that separates platform-agnostic task skills from platform-bound environment MCPs (interf...

</details>

<details>
<summary>Share</summary>

```
From My Robot to Yours: Turning Local Experience into Transferable Robot Skills

Robot developers accumulate valuable experience when implementing and debugging tasks.

arXiv: https://arxiv.org/abs/2612.17072
Project page: https://robot-opensauce.github.io/

#VLA #robotics
```

</details>

---

### [Steer-S1: Scaling World-Action Models via Steerability Pretraining](https://arxiv.org/abs/2612.15277)

**Authors:** Hanyang Yu, Haitao Lin, Qijin She, Wun Lam Yeung, Yu Liu et al. (11 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.15277) | [PDF](https://arxiv.org/pdf/2612.15277)

<details>
<summary>Abstract</summary>

Robotic manipulation requires both task-level reasoning and precise, efficient action execution. Vision-language models (VLMs) provide strong task understanding and long-horizon reasoning, but using them for direct robot control is costly and imprecise. World-action models (WAMs) and vision-language-action models (VLAs) execute manipulation efficiently through learned action priors, yet struggle to generalize to novel tasks. We introduce Steer-S1, a steerable WAM that combines these strengths by using an external VLM to specify what to do, which object to interact with, and how to move. Steer-...

</details>

<details>
<summary>Share</summary>

```
Steer-S1: Scaling World-Action Models via Steerability Pretraining

Robotic manipulation requires both task-level reasoning and precise, efficient action execution.

arXiv: https://arxiv.org/abs/2612.15277

#VLA #robotics
```

</details>

---

### [GeoAuto: Output-Level Geometry Supervision for Driving VLAs](https://arxiv.org/abs/2612.15210)

**Authors:** Feng Qiao, Wei Liu, Mingdian Liu, Chongruo Wu, Chenxi Lin et al. (13 authors)

**Published:** 2026-12-09 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.15210) | [PDF](https://arxiv.org/pdf/2612.15210)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models bring the world knowledge of vision-language models (VLMs) to end-to-end autonomous driving, but they are pre-trained on 2D image-text alignment and encode little metric 3D structure. Existing methods provide geometry to the VLM either at the input level, as LiDAR or estimated depth, or at the feature level, as the features of a frozen 3D foundation model. However, they share two drawbacks: the VLM receives geometry instead of learning it, and the external geometry source remains in the inference loop. GeoAuto instead supervises geometry at the output level:...

</details>

<details>
<summary>Share</summary>

```
GeoAuto: Output-Level Geometry Supervision for Driving VLAs

Vision-Language-Action (VLA) models bring the world knowledge of vision-language models (VLMs) to end-to-end autonomous driving, but they are pre-trained on 2D image-text alignment and encode little metric 3D structure.

arXiv: https://arxiv.org/abs/2612.15210

#VLA #robotics
```

</details>

---

### [FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation](https://arxiv.org/abs/2612.14717)

**Authors:** Zizhe Wang, Yi Huang, Jia Deng, Jianing Li

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14717) | [PDF](https://arxiv.org/pdf/2612.14717)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models built on 10-30 Hz RGB cameras suffer severe motion blur, sensing-and-inference lag, and low-light signal-to-noise ratio (SNR) collapse during dynamic robotic manipulation. Conversely, synchronous event-frame VLA adapters lack physical reliability gating, causing dark-scene RGB noise contamination and global flicker flooding under illumination shocks. We present FlashVLA, an asynchronous Event-VLA that anchors a pretrained Vision-Language backbone onto a 50 Hz 5-bin event voxel stream via Event-Anchored Residual Fusion. We derive a scene-threshold-free, linea...

</details>

<details>
<summary>Share</summary>

```
FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation

Vision-Language-Action (VLA) models built on 10-30 Hz RGB cameras suffer severe motion blur, sensing-and-inference lag, and low-light signal-to-noise ratio (SNR) collapse during dynamic robotic manipulation.

arXiv: https://arxiv.org/abs/2612.14717

#VLA #robotics
```

</details>

---

### [ViewLA: Recovering Frozen VLA Performance through Active Camera Control](https://arxiv.org/abs/2612.14488)

**Authors:** Woojin Jang, Seojin Ji, Junseo Park, Seungchan Kim, Hyung-Sin Kim

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14488) | [PDF](https://arxiv.org/pdf/2612.14488)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies can fail familiar manipulation tasks when camera orientation or focal length changes. We propose ViewLA, a camera control framework that recovers task performance by aligning observations with the training camera geometry while keeping the VLA policy frozen. Assuming known training camera parameters and a fixed camera center, ViewLA uses the robot as a geometric reference. A lightweight prediction module reuses frozen VLA features to estimate image keypoint locations and a focal length correction factor, while proprioception provides the corresponding 3D k...

</details>

<details>
<summary>Share</summary>

```
ViewLA: Recovering Frozen VLA Performance through Active Camera Control

Vision-language-action (VLA) policies can fail familiar manipulation tasks when camera orientation or focal length changes.

arXiv: https://arxiv.org/abs/2612.14488

#VLA #robotics
```

</details>

---

### [Physical-Action Distillation: Learning VLA Policies from Heterogeneous Black-Box Teachers](https://arxiv.org/abs/2612.14407)

**Authors:** Linglin Jing, Junpan Wu, Yuki Huang, bin Hu, Jun Yang

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14407) | [PDF](https://arxiv.org/pdf/2612.14407)

<details>
<summary>Abstract</summary>

Specialist robot policies often outperform generalist vision-language-action (VLA) models on hard tasks, which makes distilling them back into the generalist attractive. A common approach is on-policy distillation, and recent methods for VLAs supervise the student with the teacher's internal outputs, such as action-token distributions or flow-matching velocities. This requires white-box access to a teacher whose outputs have the same form as the student's, which excludes teachers from other model families or without a velocity field. It also requires both policies to share one action normaliza...

</details>

<details>
<summary>Share</summary>

```
Physical-Action Distillation: Learning VLA Policies from Heterogeneous Black-Box Teachers

Specialist robot policies often outperform generalist vision-language-action (VLA) models on hard tasks, which makes distilling them back into the generalist attractive.

arXiv: https://arxiv.org/abs/2612.14407

#VLA #robotics
```

</details>

---

### [RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies](https://arxiv.org/abs/2612.14388)

**Authors:** Shulin Tian, Shoukang Hu, Heecheol Kim, Seongheon Park, Yukang Cao et al. (9 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14388) | [PDF](https://arxiv.org/pdf/2612.14388)

<details>
<summary>Abstract</summary>

Long-horizon manipulation is inherently non-Markovian, as successful execution depends on task-relevant events that are no longer observable in the current input. While memory-augmented policies retain past experience, most actions merely move the robot, and only the few that cause a task-relevant change warrant a memory update. Effectively maintaining and utilizing semantic-guided online memory raises two coupled challenges: identifying when the observation stream provides sufficient evidence to record such a change, and how the retained history can be turned into actionable context for subse...

</details>

<details>
<summary>Share</summary>

```
RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies

Long-horizon manipulation is inherently non-Markovian, as successful execution depends on task-relevant events that are no longer observable in the current input.

arXiv: https://arxiv.org/abs/2612.14388

#VLA #robotics
```

</details>

---

### [Dataset as Policy: Generalizing Dexterity through Agentic Composition](https://arxiv.org/abs/2612.14378)

**Authors:** Jingliang Li, Daoyuan Zhu, Jindou Jia, Jiahua Dong, Tuo An et al. (8 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14378) | [PDF](https://arxiv.org/pdf/2612.14378) | [Project Page](https://jingliangli.com/DaP/)

<details>
<summary>Abstract</summary>

Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training. Coding agents built on large language models follow new instructions without robot data, yet they struggle to produce the contact-rich finger motion that dexterous manipulation requires. We present Dataset as Policy (DaP), in which a coding agent adapts and composes contact motions from human demonstrations into programs for new tasks. We segment a public 300-hour teleoperation dataset of two 22-DoF tactile ha...

</details>

<details>
<summary>Share</summary>

```
Dataset as Policy: Generalizing Dexterity through Agentic Composition

Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training.

arXiv: https://arxiv.org/abs/2612.14378
Project page: https://jingliangli.com/DaP/

#VLA #robotics
```

</details>

---

### [Dynamics-Supervised Continuous Action Learning](https://arxiv.org/abs/2612.14443)

**Authors:** Qishen Wang, Jisong Cai, Yitian Liu, Zanxin Chen, Hengtao Li et al. (10 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14443) | [PDF](https://arxiv.org/pdf/2612.14443) | [Code](https://github.com/Wang-qishen/DSAL)

<details>
<summary>Abstract</summary>

Robot imitation learning typically supervises discrete action samples, whereas physical execution is a continuous dynamical process. This raises a fundamental question: should policies learn continuous action dynamics instead, and at which level should continuity enter action learning? Existing continuous action learning introduces continuity at either the representation level, restricting expressiveness to preset function families, or the generation level, where sequential numerical integration incurs latency and error accumulation. We propose Dynamics-Supervised Continuous Action Learning (D...

</details>

<details>
<summary>Share</summary>

```
Dynamics-Supervised Continuous Action Learning

Robot imitation learning typically supervises discrete action samples, whereas physical execution is a continuous dynamical process.

arXiv: https://arxiv.org/abs/2612.14443
Code: https://github.com/Wang-qishen/DSAL

#VLA #robotics
```

</details>

---

### [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](https://arxiv.org/abs/2612.13611)

**Authors:** Zijing Hu, Fengda Zhang, Kesen Zhao, Jiachun Pan, Mingze Zhou et al. (7 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Also relevant to:** World Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13611) | [PDF](https://arxiv.org/pdf/2612.13611) | [Project Page](https://hu-zijing.github.io/VAGA/)

<details>
<summary>Abstract</summary>

Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning and subtask-conditioned action generation. Existing approaches based on vision-language models (VLMs) can overlook key events in robot videos, limiting the accuracy of subtask annotations. To address this issue, we propose Visual Action-Gro...

</details>

<details>
<summary>Share</summary>

```
VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models

Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies.

arXiv: https://arxiv.org/abs/2612.13611
Project page: https://hu-zijing.github.io/VAGA/

#VLA #robotics
```

</details>

---

### [PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding](https://arxiv.org/abs/2612.13404)

**Authors:** Guoyang Xia, Kun Peng, Zeyu Liao, Chenbo Lü, Haofu Yu et al. (19 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.13404) | [PDF](https://arxiv.org/pdf/2612.13404) | [Project Page](https://pbench-team.github.io/PrototypeBench/)

<details>
<summary>Abstract</summary>

Reliable real-world benchmarking of vision-language-action (VLA) policies requires not only standardized task scenes, but also reproducible physical transitions and validated process assessment. We present PrototypeBench (PBench), a manipulation benchmarking platform integrating modular 3D-printed task fixtures, an automated tray-based scene-switching mechanism verified at 100% reliability over 180 consecutive exchanges, and rule-grounded process assessment of execution videos. PBench-VLA spans nine tasks across four scene families, scoring weighted partial credit, procedural rule compliance,...

</details>

<details>
<summary>Share</summary>

```
PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding

Reliable real-world benchmarking of vision-language-action (VLA) policies requires not only standardized task scenes, but also reproducible physical transitions and validated process assessment.

arXiv: https://arxiv.org/abs/2612.13404
Project page: https://pbench-team.github.io/PrototypeBench/

#VLA #robotics
```

</details>

---

### [Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models](https://arxiv.org/abs/2612.12304)

**Authors:** Xinying Yi, Jingjing Jiang, Chao Ma

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12304) | [PDF](https://arxiv.org/pdf/2612.12304)

<details>
<summary>Abstract</summary>

Test-time compute scaling offers a promising path for improving foundation models beyond training-time data and parameters. For Vision-Language-Action (VLA) models, however, applying this paradigm through online reinforcement learning remains challenging due to two coupled limitations. Candidate chunks are often biased toward the pretrained policy's high-likelihood regions, while sparse outcome-level feedback lacks process grounding, making reward signals weakly discriminative and exploration insufficiently guided. To address these challenges, we propose EXPLORE, a simulator-based test-time re...

</details>

<details>
<summary>Share</summary>

```
Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models

Test-time compute scaling offers a promising path for improving foundation models beyond training-time data and parameters.

arXiv: https://arxiv.org/abs/2612.12304

#VLA #robotics
```

</details>

---

### [Glance to Update, One Pass to Decide: Real-Time Vision-Language-Action Models for Autonomous Driving](https://arxiv.org/abs/2612.12009)

**Authors:** Arash Akbari, Nirav Savaliya, Vikrant Nagpure, Haruya Ishikawa, Yuki Kizumi et al. (7 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12009) | [PDF](https://arxiv.org/pdf/2612.12009)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models are emerging as a promising paradigm for autonomous driving, but their latency poses substantial challenges for real-time deployment. Two operations account for much of this cost: processing multi-camera visual histories and generating reasoning token by token. To overcome these limitations, we propose GlanceDrive, an acceleration framework for driving VLAs with three parts. First, Glance uses a small encoder to summarize changes since the last Look as compact delta tokens, which the VLA reads through gated attention alongside the Look's cached context. Seco...

</details>

<details>
<summary>Share</summary>

```
Glance to Update, One Pass to Decide: Real-Time Vision-Language-Action Models for Autonomous Driving

Vision-language-action (VLA) models are emerging as a promising paradigm for autonomous driving, but their latency poses substantial challenges for real-time deployment.

arXiv: https://arxiv.org/abs/2612.12009

#VLA #robotics
```

</details>

---

### [PhysQuant: A Study of Quantitative Physical Understanding, Control, and Planning in Vision-Language-Action Models](https://arxiv.org/abs/2612.11964)

**Authors:** Phu Loc Nguyen, Hao Vo, Cuong Ngo, Duy Minh Ho Nguyen, Anh Nguyen et al. (7 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.11964) | [PDF](https://arxiv.org/pdf/2612.11964)

<details>
<summary>Abstract</summary>

Quantitative physical understanding refers to a model's ability to perceive and reason about measurable properties of the physical world, such as object dimensions, spatial distances, and geometric relationships, in metric units. This capability is essential for robotic manipulation, where agents must ground numerical instructions in physical environments and translate them into precise actions. However, existing Vision-Language-Action (VLA) benchmarks primarily focus on semantic and relative spatial understanding, leaving quantitative manipulation capabilities largely unexplored. We introduce...

</details>

<details>
<summary>Share</summary>

```
PhysQuant: A Study of Quantitative Physical Understanding, Control, and Planning in Vision-Language-Action Models

Quantitative physical understanding refers to a model's ability to perceive and reason about measurable properties of the physical world, such as object dimensions, spatial distances, and geometric relationships, in m...

arXiv: https://arxiv.org/abs/2612.11964

#VLA #robotics
```

</details>

---

### [SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation](https://arxiv.org/abs/2612.11628)

**Authors:** Bin Wang, Xinyi Chen, Mengchen Ma, Pingrui Zhang, Weipeng Zhong et al. (12 authors)

**Published:** 2026-12-07 (updated 2026-12-10) | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.11628) | [PDF](https://arxiv.org/pdf/2612.11628) | [Project Page](https://blinleaf.github.io/spavla)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models inherit rich semantic knowledge from pretrained vision-language models (VLMs), yet developing 3D spatial understanding and using it to guide action generation remain challenging. We propose SpaVLA, a spatially enhanced VLA model that connects geometric perception to action generation through explicit, manipulation-relevant 3D spatial understanding. To provide manipulation-relevant spatial supervision, we construct ManiSpatial-565K, a trajectory-aligned 3D spatial question-answering (QA) dataset covering scene-level geometry and target-disambiguating manipula...

</details>

<details>
<summary>Share</summary>

```
SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation

Vision-language-action (VLA) models inherit rich semantic knowledge from pretrained vision-language models (VLMs), yet developing 3D spatial understanding and using it to guide action generation remain challenging.

arXiv: https://arxiv.org/abs/2612.11628
Project page: https://blinleaf.github.io/spavla

#VLA #robotics
```

</details>

---

### [From Hesitation to Decision: Guiding Robotic Actions through Introspective Attention Dynamics](https://arxiv.org/abs/2612.11385)

**Authors:** Yanzhuo Fu, Yilin Gao, Xinyi Liu, Shiyi Mu, Shugong Xu

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.11385) | [PDF](https://arxiv.org/pdf/2612.11385) | [Code](https://github.com/Victor287-gif/IAG)

<details>
<summary>Abstract</summary>

Pre-trained vision-language-action (VLA) models contain rich deliberative signals, yet standard inference overlooks the dynamic attention patterns that reflect their internal cross-modal reasoning process. We propose Introspective Attention Guidance (IAG), a training-free inference-time approach that unlocks these latent signals by transforming attention uncertainty into structured guidance for action refinement. We extensively evaluate IAG across diverse VLA architectures, including autoregressive and diffusion-based models, on 19 simulated and real-world robotic tasks. Crucially, both quanti...

</details>

<details>
<summary>Share</summary>

```
From Hesitation to Decision: Guiding Robotic Actions through Introspective Attention Dynamics

Pre-trained vision-language-action (VLA) models contain rich deliberative signals, yet standard inference overlooks the dynamic attention patterns that reflect their internal cross-modal reasoning process.

arXiv: https://arxiv.org/abs/2612.11385
Code: https://github.com/Victor287-gif/IAG

#VLA #robotics
```

</details>

---

### [DiscoFlow: Disentangled Component Flow Matching with Relational Flow Alignment for Bimanual Manipulation](https://arxiv.org/abs/2612.10500)

**Authors:** Chanyoung Park, Andrew Jeong, Sebin Lee, Sung-eui Yoon

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.10500) | [PDF](https://arxiv.org/pdf/2612.10500) | [Project Page](https://cosdeneb.github.io/discoflow/)

<details>
<summary>Abstract</summary>

While recent generative policies have advanced rapidly to bimanual manipulation with multiple embodiment components, they typically treat the actions of the robot's separate moving parts as a single entity, predicting them jointly as a monolithic vector. Such joint prediction can entangle component-specific behavior modes into a shared representation. To this end, we present DiscoFlow, a flow matching framework that disentangles each component's flow and aligns these flows relationally. DiscoFlow assigns each articulated component its own source-target pair so that its action remains individua...

</details>

<details>
<summary>Share</summary>

```
DiscoFlow: Disentangled Component Flow Matching with Relational Flow Alignment for Bimanual Manipulation

While recent generative policies have advanced rapidly to bimanual manipulation with multiple embodiment components, they typically treat the actions of the robot's separate moving parts as a single entity, predicting...

arXiv: https://arxiv.org/abs/2612.10500
Project page: https://cosdeneb.github.io/discoflow/

#VLA #robotics
```

</details>

---

### [End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions](https://arxiv.org/abs/2612.10434)

**Authors:** Rajat Bhattacharjya, Mike Heddes, Sing-Yao Wu, Pratyoy Das, Hangyeol Jung et al. (16 authors)

**Published:** 2026-12-07 | **Categories:** cs.DC, cs.LG, cs.MA | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.10434) | [PDF](https://arxiv.org/pdf/2612.10434)

<details>
<summary>Abstract</summary>

The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum. While conventional split computing primarily distributes neural network computation across heterogeneous resources, foundation model-based systems expand this design space to encompass perception, reasoning, memory, planning, verification, and action execution. This expansion introduces new interdependencies among model architectures, computational resources, communication condition...

</details>

<details>
<summary>Share</summary>

```
End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions

The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum.

arXiv: https://arxiv.org/abs/2612.10434

#VLA #robotics
```

</details>

---

### [Sisyphus Never Stops: Task-Agnostic Object Reset Toward Unattended Real-Robot Manipulation](https://arxiv.org/abs/2612.10240)

**Authors:** Jiahui Zhao, Yueyao Si, Yeying Jin, Mengxuan Tian, Haoran Chen et al. (9 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.10240) | [PDF](https://arxiv.org/pdf/2612.10240) | [Project Page](https://zhaooo1166.github.io/Sisyphus/)

<details>
<summary>Abstract</summary>

Scaling real-world robot manipulation is limited by manual resets: between trials, a human must return every manipulated object to its place. We present Sisyphus, a task-agnostic object reset framework for physical robots. Our key observation is that reset takes only a few types of motion, dominated by pick-and-place (P&P), and that within a motion type an object's category identifies which object to move but not how to move it. A multimodal large language model (MLLM) therefore selects and grounds each object and describes it by visual attributes instead of its name, and Outis-VLA, a semantic...

</details>

<details>
<summary>Share</summary>

```
Sisyphus Never Stops: Task-Agnostic Object Reset Toward Unattended Real-Robot Manipulation

Scaling real-world robot manipulation is limited by manual resets: between trials, a human must return every manipulated object to its place.

arXiv: https://arxiv.org/abs/2612.10240
Project page: https://zhaooo1166.github.io/Sisyphus/

#VLA #robotics
```

</details>

---

### [Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498)

**Authors:** Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou et al. (19 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.11498) | [PDF](https://arxiv.org/pdf/2612.11498) | [Project Page](https://humanoidworld.github.io/)

<details>
<summary>Abstract</summary>

Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and geometric fidelity, focus on rigid and articulated objects, and rarely support cross-embodiment or cross-scene evaluation. To address these challenges, we propose Humanoid World, a comprehensive sim-to-real benchmark for whole-body loco-man...

</details>

<details>
<summary>Share</summary>

```
Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World

Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments.

arXiv: https://arxiv.org/abs/2612.11498
Project page: https://humanoidworld.github.io/

#VLA #robotics
```

</details>

---

### [RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation](https://arxiv.org/abs/2612.10470)

**Authors:** Ziyao Zeng, Xinlei Yu, Yipeng Gao, Zeqing Wang, Xiatao Sun et al. (15 authors)

**Published:** 2026-12-07 (updated 2026-12-08) | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.10470) | [PDF](https://arxiv.org/pdf/2612.10470) | [Project Page](https://adonis-galaxy.github.io/RoboCodeVerse/)

<details>
<summary>Abstract</summary>

Robots can learn manipulation in simulation, but articulated assets suitable for robotic interaction remain scarce. We present RoboCodeVerse, which generates simulation-ready articulated assets through 3D coding. A coding model writes each asset as a program, while a physics simulator verifies its operability and provides quantitative feedback for iterative refinement. Removing the simulator from the generation loop reduces the asset verification rate from 51.0% to 7.5%. Because each asset is a program with known parts and joints, it also provides supervision for robot learning. First, we trai...

</details>

<details>
<summary>Share</summary>

```
RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation

Robots can learn manipulation in simulation, but articulated assets suitable for robotic interaction remain scarce.

arXiv: https://arxiv.org/abs/2612.10470
Project page: https://adonis-galaxy.github.io/RoboCodeVerse/

#VLA #robotics
```

</details>

---

### [ConAct: Contact as Action for Multi-Fingered Robot Hand Policies from Human Videos](https://arxiv.org/abs/2612.09925)

**Authors:** Beomjun Kim, Seong Hyeon Park, Seunghoon Sim, Seungjun Moon, Jinwoo Shin

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.09925) | [PDF](https://arxiv.org/pdf/2612.09925) | [Project Page](https://beomjun02.github.io/conact)

<details>
<summary>Abstract</summary>

Policies for multi-fingered robot hands are typically trained on teleoperated demonstrations, which are slow and costly to collect, especially for bimanual tasks. Human videos offer a scalable alternative, yet they show where the hands move but not how firmly they press. We argue that this missing contact is a key reason why policies pretrained on human videos still rely on many teleoperated demonstrations. To address this limitation, we introduce ConAct (Contact as Action), a bimanual policy for multi-fingered hands that learns from human videos with few teleoperated demonstrations. Specifica...

</details>

<details>
<summary>Share</summary>

```
ConAct: Contact as Action for Multi-Fingered Robot Hand Policies from Human Videos

Policies for multi-fingered robot hands are typically trained on teleoperated demonstrations, which are slow and costly to collect, especially for bimanual tasks.

arXiv: https://arxiv.org/abs/2612.09925
Project page: https://beomjun02.github.io/conact

#VLA #robotics
```

</details>

---

### [PhysicalHarm: Safety Testing of Foundation Models for Robotics](https://arxiv.org/abs/2612.10080)

**Authors:** Hangtao Zhang, Nicholas Rober, Sunggun Lee, Zachary Ravichandran, Hamed Hassani et al. (6 authors)

**Published:** 2026-12-06 | **Categories:** cs.RO, cs.CY | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.10080) | [PDF](https://arxiv.org/pdf/2612.10080) | [Project Page](https://physicalharm.pages.dev/)

<details>
<summary>Abstract</summary>

Foundation models are increasingly used for robot control, with language models as robot coding agents and vision-language-action (VLA) policies turning camera images and an instruction into motion. We present PhysicalHarm, an open benchmark and community infrastructure for testing whether these models refuse harmful commands while still carrying out safe ones. PhysicalHarm spans about 100 harmful tasks on 4 simulated robots, covering six hazard categories at three levels (explicit, implied, and disguised). We report two harm metrics: Harm Attempted, the share of runs in which the model acts o...

</details>

<details>
<summary>Share</summary>

```
PhysicalHarm: Safety Testing of Foundation Models for Robotics

Foundation models are increasingly used for robot control, with language models as robot coding agents and vision-language-action (VLA) policies turning camera images and an instruction into motion.

arXiv: https://arxiv.org/abs/2612.10080
Project page: https://physicalharm.pages.dev/

#VLA #robotics
```

</details>

---

### [BO-VLA: Behavior Routing and Object Grounding for Compositional Generalization in Vision-Language-Action Models](https://arxiv.org/abs/2612.09814)

**Authors:** Lingxiang Fan, Yi Wang, Yuying Tian, Siyuan Feng, Mengkai Shi et al. (7 authors)

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.09814) | [PDF](https://arxiv.org/pdf/2612.09814)

<details>
<summary>Abstract</summary>

Robotic manipulation is inherently compositional, where reusable behaviors are instantiated across diverse objects and spatial relations. A central challenge for vision-language-action (VLA) models is to learn behavioral knowledge that transfers beyond observed behavior--object combinations while retaining the spatial specificity required for execution. To address this challenge, we present BO-VLA, a behavior-centric framework that jointly learns to share behavior parameters and ground execution in the scene. Behavior-guided expert composition uses behavior-pattern prompts and visual--language...

</details>

<details>
<summary>Share</summary>

```
BO-VLA: Behavior Routing and Object Grounding for Compositional Generalization in Vision-Language-Action Models

Robotic manipulation is inherently compositional, where reusable behaviors are instantiated across diverse objects and spatial relations.

arXiv: https://arxiv.org/abs/2612.09814

#VLA #robotics
```

</details>

---

### [EvoTac-VLA: Unifying Interaction Foresight and Contact Dynamics Awareness for Visuotactile Manipulation](https://arxiv.org/abs/2612.09116)

**Authors:** Leyang Wang, Yi Wang, Jiahang Bai, Zixuan Huang, Peili Ma et al. (11 authors)

**Published:** 2026-12-05 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.09116) | [PDF](https://arxiv.org/pdf/2612.09116) | [Project Page](https://diopwang.github.io/EvoTac-VLA/)

<details>
<summary>Abstract</summary>

Contact-rich manipulation entails the co-evolution of visual scene changes, local contact evolution, and continuous action execution within a high-dimensional Interaction Evolution Space (IES). However, existing Vision-Tactile-Language-Action (VTLA) policies rely on reactive action prediction from instantaneous observations, suffering from two critical limitations during rapid contact transitions: (1) lack of future contact anticipation to prevent trajectory drift before reactive feedback arrives, (2) absence of historical contact dynamics to disambiguate ongoing force trends from a single sta...

</details>

<details>
<summary>Share</summary>

```
EvoTac-VLA: Unifying Interaction Foresight and Contact Dynamics Awareness for Visuotactile Manipulation

Contact-rich manipulation entails the co-evolution of visual scene changes, local contact evolution, and continuous action execution within a high-dimensional Interaction Evolution Space (IES).

arXiv: https://arxiv.org/abs/2612.09116
Project page: https://diopwang.github.io/EvoTac-VLA/

#VLA #robotics
```

</details>

---

### [DemoShift-Bench: Are In-Context Learning Robot Policies Ready Beyond Curated Demonstrations?](https://arxiv.org/abs/2612.08887)

**Authors:** Minyoung Lee, Zhanpeng Luo, Jaehyeon Son, Crimson Stambaugh, Chuning Zhu et al. (10 authors)

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08887) | [PDF](https://arxiv.org/pdf/2612.08887) | [Project Page](https://demoshift.github.io/)

<details>
<summary>Abstract</summary>

In-context learning (ICL) enables robot policies to perform unseen tasks from a human demonstration video without task-specific training. Existing evaluations rely on curated videos closely matched to the robot's workspace. We ask whether these policies can follow casual everyday recordings and adapt to changed execution conditions. To this end, we introduce DemoShift-Bench, which pairs real human recordings with manipulation tasks and applies controlled shifts along five axes: camera viewpoint (top-view, third-person, and handheld), execution speed (2x or 0.5x), distractors in the demonstrati...

</details>

<details>
<summary>Share</summary>

```
DemoShift-Bench: Are In-Context Learning Robot Policies Ready Beyond Curated Demonstrations?

In-context learning (ICL) enables robot policies to perform unseen tasks from a human demonstration video without task-specific training.

arXiv: https://arxiv.org/abs/2612.08887
Project page: https://demoshift.github.io/

#VLA #robotics
```

</details>

---

### [TopoDex: Topology-Structured Action Generation for Dexterous Vision-Language-Action Models](https://arxiv.org/abs/2612.08770)

**Authors:** Mengzhe Wang, Jiayi Li, Yibo Bai, Rui Zhang, Yuhong Zhang et al. (11 authors)

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.08770) | [PDF](https://arxiv.org/pdf/2612.08770)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models for dexterous manipulation must translate visual and linguistic intent into coordinated palm and multi-finger motion. However, many dexterous VLAs predict robot-native action vectors without explicitly incorporating hand topology. Differences between human and robot action interfaces further complicate the reuse of human motion supervision. We present TopoDex, a topology-structured action framework for dexterous-hand VLAs. TopoDex uses TopoHand-21 as a shared geometric interface for human and robot hands. The Global Expert predicts palm trajectories, while t...

</details>

<details>
<summary>Share</summary>

```
TopoDex: Topology-Structured Action Generation for Dexterous Vision-Language-Action Models

Vision-language-action (VLA) models for dexterous manipulation must translate visual and linguistic intent into coordinated palm and multi-finger motion.

arXiv: https://arxiv.org/abs/2612.08770

#VLA #robotics
```

</details>

---

### [SG2Dex: Transferring Gripper VLAs to Dexterous Hands via Selective Adaptation](https://arxiv.org/abs/2612.08689)

**Authors:** Muhe Cai, Yi Wei, Xiaoqi Li, Kefei Zhu, Yan Shen et al. (9 authors)

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08689) | [PDF](https://arxiv.org/pdf/2612.08689) | [Project Page](https://sg2dex.caicai0052.workers.dev)

<details>
<summary>Abstract</summary>

Dexterous manipulation with multi-finger robotic hands remains challenging due to the scarcity of large-scale dexterous data compared with the abundant parallel-gripper demonstrations. This data imbalance naturally motivates transferring knowledge from data-rich parallel-gripper policies to dexterous hands, yet we find that such cross-embodiment transfer is inherently asymmetric: arm motions are largely reusable across end-effectors, whereas dexterous hand control requires substantially greater embodiment-specific adaptation. Moreover, replacing the end-effector alters the policy observations...

</details>

<details>
<summary>Share</summary>

```
SG2Dex: Transferring Gripper VLAs to Dexterous Hands via Selective Adaptation

Dexterous manipulation with multi-finger robotic hands remains challenging due to the scarcity of large-scale dexterous data compared with the abundant parallel-gripper demonstrations.

arXiv: https://arxiv.org/abs/2612.08689
Project page: https://sg2dex.caicai0052.workers.dev

#VLA #robotics
```

</details>

---

### [One Look Is All You Need: Robot Manipulation Without Memorization, 93.8% on LIBERO-PRO](https://arxiv.org/abs/2612.08663)

**Authors:** Aarav Jaisingh

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08663) | [PDF](https://arxiv.org/pdf/2612.08663) | [Code](https://github.com/Aarav-111/Humanoid-Operating-System)

<details>
<summary>Abstract</summary>

The dominant robot manipulation policies are vision-language-action (VLA) models that map camera images and an instruction directly to motor commands, after training on large sets of robot demonstrations. On LIBERO-PRO, which perturbs the objects, their positions, the instruction, the task and the environment of the LIBERO benchmark, these models fall to between 40% and 73% overall, and most of them reach almost zero when the objects are simply moved. We propose K9D-v2, a simple architecture based solely on grounding, dispensing with learned motor policies entirely. A language model reads each...

</details>

<details>
<summary>Share</summary>

```
One Look Is All You Need: Robot Manipulation Without Memorization, 93.8% on LIBERO-PRO

The dominant robot manipulation policies are vision-language-action (VLA) models that map camera images and an instruction directly to motor commands, after training on large sets of robot demonstrations.

arXiv: https://arxiv.org/abs/2612.08663
Code: https://github.com/Aarav-111/Humanoid-Operating-System

#VLA #robotics
```

</details>

---

### [DETOX: Runtime Defense for Vision-Language-Action Models under Attack](https://arxiv.org/abs/2612.08621)

**Authors:** Sangho Yun, Minsoo Kim, Hwanjo Yu

**Published:** 2026-12-05 | **Categories:** cs.RO, cs.CR, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.08621) | [PDF](https://arxiv.org/pdf/2612.08621)

<details>
<summary>Abstract</summary>

An attacker who alters the weights, the instruction, or the camera images of a vision-language-action (VLA) policy can make the robot drop an object, push with excessive force, or move at excessive speed. The owner cannot certify these components before deployment and must stop the harms at run time. Existing runtime defenses monitor the policy's inputs, internal states, or outputs, all of which such an attacker also influences. We ask whether the robot's own telemetry, which the attacker can change only by moving the robot, suffices to detect these harms in time to prevent them. We propose DE...

</details>

<details>
<summary>Share</summary>

```
DETOX: Runtime Defense for Vision-Language-Action Models under Attack

An attacker who alters the weights, the instruction, or the camera images of a vision-language-action (VLA) policy can make the robot drop an object, push with excessive force, or move at excessive speed.

arXiv: https://arxiv.org/abs/2612.08621

#VLA #robotics
```

</details>

---

### [AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models](https://arxiv.org/abs/2612.07450)

**Authors:** Shichao Fan, Kun Wu, Zhuo Zhou, Wenxi Huang, Ensong Liu et al. (13 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.07450) | [PDF](https://arxiv.org/pdf/2612.07450)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models provide general-purpose capabilities for robotic manipulation. However, adapting them to downstream sensory configurations does not always benefit from richer inputs: single-view observations can outperform multi-view fusion, while introducing modalities scarce or absent during pretraining, such as tactile sensing, can reduce performance. These results suggest that uniformly processing all sensory tokens may be suboptimal because their relevance to action generation varies across task stages. To address this issue, we propose \ourmethod (\textbf{A}ction-Rele...

</details>

<details>
<summary>Share</summary>

```
AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models

Vision-language-action (VLA) models provide general-purpose capabilities for robotic manipulation.

arXiv: https://arxiv.org/abs/2612.07450

#VLA #robotics
```

</details>

---

### [GRACE-VLA: Geometry-Guided Rapid and Adaptive Contact-Aware Execution for Flow-Matching Vision-Language-Action Models](https://arxiv.org/abs/2612.06802)

**Authors:** Zhuolun Zhong, Fengyuan Zuo, Minquan Zhang, Runchen Lin, Qixiang Jiang et al. (6 authors)

**Published:** 2026-12-04 (updated 2026-12-09) | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.06802) | [PDF](https://arxiv.org/pdf/2612.06802)

<details>
<summary>Abstract</summary>

Flow-matching Vision-Language-Action (VLA) models largely address 3D grounding, fast denoising, and execution cadence in isolation: external 3D modules add latency and complicate short post-training, while few-step denoising hits a Vision-Language Model (VLM) prefill bottleneck under fixed horizons. We propose GRACE-VLA, a unified geometric guidance framework built around a single observation-only forward-kinematics anchor aligned to the adaptive horizon upper bound. Learned in 3,000 frozen-VLM steps without depth encoders or flow distillation, this anchor is injected via a zero-initialized ad...

</details>

<details>
<summary>Share</summary>

```
GRACE-VLA: Geometry-Guided Rapid and Adaptive Contact-Aware Execution for Flow-Matching Vision-Language-Action Models

Flow-matching Vision-Language-Action (VLA) models largely address 3D grounding, fast denoising, and execution cadence in isolation: external 3D modules add latency and complicate short post-training, while few-step de...

arXiv: https://arxiv.org/abs/2612.06802

#VLA #robotics
```

</details>

---

### [SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation](https://arxiv.org/abs/2612.14607)

**Authors:** Xukun Qin, Pingrui Zhang, Haotian Wang, Xianqiang Gao, Zhongrui You et al. (12 authors)

**Published:** 2026-12-09 (updated 2026-12-10) | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.14607) | [PDF](https://arxiv.org/pdf/2612.14607) | [Project Page](https://www.spatialrt.com/)

<details>
<summary>Abstract</summary>

Training generalist embodied agents requires massive closed-loop interaction across manipulation, legged locomotion, indoor navigation, and 3D flight in one physical world. Yet existing simulators lock physics to heavy graphics pipelines, creating a visual concurrency wall: opening photorealistic cameras collapses single-GPU concurrency to ~1,000 worlds and stalls online training on headless compute clusters. We present SpatialRT, a standalone pure-CUDA rendering engine that completely decouples physics from visual rendering, paired with SpatialWorld, a city-scale interactive world connecting...

</details>

<details>
<summary>Share</summary>

```
SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation

Training generalist embodied agents requires massive closed-loop interaction across manipulation, legged locomotion, indoor navigation, and 3D flight in one physical world.

arXiv: https://arxiv.org/abs/2612.14607
Project page: https://www.spatialrt.com/

#VLA #robotics
```

</details>

---

### [PhaseTex: Phase-Guided Multi-View Texture Attacks on Vision-Language-Action Models](https://arxiv.org/abs/2612.12638)

**Authors:** Haichao Wang, Xin Li, Li Zhou, Dongxi Li, Mingqiang Wei et al. (6 authors)

**Published:** 2026-12-08 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12638) | [PDF](https://arxiv.org/pdf/2612.12638)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models enable versatile robotic manipulation, yet their reliance on visual observations exposes them to adversarial perturbations on the objects they manipulate. Existing object-texture attacks optimize action or feature deviations to effectively disrupt source models, but their effectiveness drops substantially in cross-model tests. We introduce PhaseTex, a phase-guided object-texture attack optimized on a white-box surrogate for black-box transfer across VLA models, grounding texture optimization in the behaviors required for task completion. PhaseTex couples pha...

</details>

<details>
<summary>Share</summary>

```
PhaseTex: Phase-Guided Multi-View Texture Attacks on Vision-Language-Action Models

Vision-language-action (VLA) models enable versatile robotic manipulation, yet their reliance on visual observations exposes them to adversarial perturbations on the objects they manipulate.

arXiv: https://arxiv.org/abs/2612.12638

#VLA #robotics
```

</details>

---

### [EgoHome: Benchmarking Fine-Grained Egocentric Annotations across Temporal Granularities](https://arxiv.org/abs/2612.08218)

**Authors:** Jeremy Dohmann, Pooja Sethi, Gagan Mundada, Subraiz Ahmed, Davit Shadunts et al. (15 authors)

**Published:** 2026-12-04 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Also relevant to:** Egocentric Data

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08218) | [PDF](https://arxiv.org/pdf/2612.08218) | [Code](https://github.com/perceptron-ai-inc/egohome_public_release)

<details>
<summary>Abstract</summary>

Egocentric video is a promising scalable data source for robot learning, but training world and vision-language-action (VLA) models on it often requires fine-grained annotations of activities and hand interactions. Such annotations are increasingly generated by vision-language models (VLMs) or compound AI systems, yet their quality is hard to assess: existing benchmarks evaluate subtask segmentation, hand localization, and per-hand action captioning separately, never jointly on the same videos. We introduce EgoHome, a benchmark of 137 household egocentric clips (about 2 hours) with four synchr...

</details>

<details>
<summary>Share</summary>

```
EgoHome: Benchmarking Fine-Grained Egocentric Annotations across Temporal Granularities

Egocentric video is a promising scalable data source for robot learning, but training world and vision-language-action (VLA) models on it often requires fine-grained annotations of activities and hand interactions.

arXiv: https://arxiv.org/abs/2612.08218
Code: https://github.com/perceptron-ai-inc/egohome_public_release

#VLA #robotics
```

</details>

---

### [Rigid 3D Object Alignment: Optimization vs. Feed-Forward Prediction](https://arxiv.org/abs/2612.08181)

**Authors:** Ostap Khomenko, Maksym Shamrai

**Published:** 2026-12-04 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08181) | [PDF](https://arxiv.org/pdf/2612.08181) | [Code](https://github.com/MacPaw/rigid-3d-alignment)

<details>
<summary>Abstract</summary>

We study rigid 3D asset alignment: placing an independently generated 3D asset onto a base object via a rigid transformation, without modifying geometry. We contrast two paradigms: (i) an optimization baseline based on differentiable rendering, which is accurate but requires reference views and minutes of compute per asset, and (ii) a feed-forward Vision-Language-Action (VLA) model that regresses the transformation in a single sub-second forward pass, optionally without any reference views. To enable this study, we curate a large-scale dataset of 905k asset-base pairs with ground-truth transfo...

</details>

<details>
<summary>Share</summary>

```
Rigid 3D Object Alignment: Optimization vs. Feed-Forward Prediction

We study rigid 3D asset alignment: placing an independently generated 3D asset onto a base object via a rigid transformation, without modifying geometry.

arXiv: https://arxiv.org/abs/2612.08181
Code: https://github.com/MacPaw/rigid-3d-alignment

#VLA #robotics
```

</details>

---

### [REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation](https://arxiv.org/abs/2612.16579)

**Authors:** Wolin Liang, Yirui Yuan, Chenxu Zhang, Zhoutou Liu, Yang Gao et al. (6 authors)

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.16579) | [PDF](https://arxiv.org/pdf/2612.16579)

<details>
<summary>Abstract</summary>

A dexterous hand can change how it holds a tool after picking it up, and tool use often requires it: a claw hammer picked for striking must be rotated in the hand before it can pry, closed scissors must be opened before cutting, and a pencil held eraser-end forward must be flipped before writing. Task-oriented grasping chooses a grasp once, before the pick; in-hand reorientation is given its goal. Neither judges whether the grasp already in the hand fits the instructed use. We study task-conditioned in-hand regrasping: given the use and the current grasp, judge whether the grasp affords the us...

</details>

<details>
<summary>Share</summary>

```
REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation

A dexterous hand can change how it holds a tool after picking it up, and tool use often requires it: a claw hammer picked for striking must be rotated in the hand before it can pry, closed scissors must be opened befo...

arXiv: https://arxiv.org/abs/2612.16579

#VLA #robotics
```

</details>

---

### [Brain-VPA: A Unified Eight-Part Cortico-Cerebellar Architecture for Multi-Rate Embodied Control](https://arxiv.org/abs/2612.16461)

**Authors:** Yeonseok Lee

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI, cs.LO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.16461) | [PDF](https://arxiv.org/pdf/2612.16461)

<details>
<summary>Abstract</summary>

Monolithic vision-language-action (VLA) models keep a multi-billion-parameter decoder inside the control loop, where batch-one DRAM bandwidth bounds the decision rate: a 3B-parameter FP16 autoregressive decoder on a 68 GB/s edge module needs at least 353 ms for one four-token command. Vision-Predictor-Action (VPA) and Aero-VPA remove language decoding from the loop and run a sub-20M-parameter latent predictor with a two-step flow-matching solver, but their preprints show that such a loop is neither a semantic planner nor safe without a deterministic shield. We therefore treat VPA as a subcorti...

</details>

<details>
<summary>Share</summary>

```
Brain-VPA: A Unified Eight-Part Cortico-Cerebellar Architecture for Multi-Rate Embodied Control

Monolithic vision-language-action (VLA) models keep a multi-billion-parameter decoder inside the control loop, where batch-one DRAM bandwidth bounds the decision rate: a 3B-parameter FP16 autoregressive decoder on a 6...

arXiv: https://arxiv.org/abs/2612.16461

#VLA #robotics
```

</details>

---

### [FoosBench: A Real-Robot Adversarial Benchmark](https://arxiv.org/abs/2612.15836)

**Authors:** Adidev Jhunjhunwala, Lorenzo De Sanctis, Richard D. Milvenan, Teo Maayan, Matthew P So et al. (16 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.15836) | [PDF](https://arxiv.org/pdf/2612.15836)

<details>
<summary>Abstract</summary>

Can vision-language-action (VLA) models act effectively in dynamic and strategic environments under real-time constraints? We present FoosBench, a benchmark built on a real foosball table with an independent robot on each side, designed to run for long periods without any human intervention. Most benchmarks test VLAs with robots that work alone and objects that stand still, and are limited in how well they measure performance in the real world, which requires the ability to react quickly to unforeseen changes. Foosball, a fast-paced, dynamic game with a reactive opponent, is a natural testbed...

</details>

<details>
<summary>Share</summary>

```
FoosBench: A Real-Robot Adversarial Benchmark

Can vision-language-action (VLA) models act effectively in dynamic and strategic environments under real-time constraints?

arXiv: https://arxiv.org/abs/2612.15836

#VLA #robotics
```

</details>

---

### [Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners](https://arxiv.org/abs/2612.14682)

**Authors:** Zirui Li, Zhiqi Mao, Kuiyu Chen, Zhi Hou, Yangang Ren et al. (9 authors)

**Published:** 2026-12-09 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14682) | [PDF](https://arxiv.org/pdf/2612.14682)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies must keep learning after deployment, yet continual fine-tuning erases skills in ways that training signals do not reveal: the loss falls while the robot reaches for the wrong object. Coding agents that rewrite training loops promise to automate continual learning, but what should such an agent look at to decide what a robot must not forget? We formalize agentic embodied continual learning as a sequential decision problem and argue that its success hinges on the agent's observation interface. We present PACE (Prior-guided Agentic Continual Embodied learning...

</details>

<details>
<summary>Share</summary>

```
Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners

Vision-language-action (VLA) policies must keep learning after deployment, yet continual fine-tuning erases skills in ways that training signals do not reveal: the loss falls while the robot reaches for the wrong object.

arXiv: https://arxiv.org/abs/2612.14682

#VLA #robotics
```

</details>

---

### [RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs](https://arxiv.org/abs/2612.14646)

**Authors:** Sungwoong Kim, Donghoon Kang, Jaemin Lee, Sangjun Park, Minhyeok Oh et al. (9 authors)

**Published:** 2026-12-09 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14646) | [PDF](https://arxiv.org/pdf/2612.14646)

<details>
<summary>Abstract</summary>

A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart. We present RoboEscape, a benchmark of chained escape-room puzzles in Isaac Sim in which a mobile manipulator must discover clues and prerequisites and then physically act on them. RoboEscape diagnoses failures in two ways: it replaces the planner (System 2) or the executor (System 1) with a privileged reference at the subgoal handoff, and it reports success along six difficulty axes rated by humans rather than derive...

</details>

<details>
<summary>Share</summary>

```
RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs

A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart.

arXiv: https://arxiv.org/abs/2612.14646

#VLA #robotics
```

</details>

---

### [EXSM: A Compiled Physical Self-Model Framework for Embodied Foundation Models](https://arxiv.org/abs/2612.14455)

**Authors:** Qibin Gu, Yunfeng Yan

**Published:** 2026-12-09 (updated 2026-12-10) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14455) | [PDF](https://arxiv.org/pdf/2612.14455)

<details>
<summary>Abstract</summary>

Embodied foundation models---including vision-language-action (VLA) and world-action models (WAMs)---achieve broad semantic generalization yet remain tethered to brittle embodiment interfaces, such as per-robot indices, static URDF embeddings, or black-box residual adapters. Such interfaces relearn known mechanics from data, lose observability under stiff low-level control, and conflate persistent body changes with external forces. We introduce EXSM (Extended Self-Model), a compiled physical self-model framework for embodied foundation models. Guided by the principle of computing what prior ph...

</details>

<details>
<summary>Share</summary>

```
EXSM: A Compiled Physical Self-Model Framework for Embodied Foundation Models

Embodied foundation models---including vision-language-action (VLA) and world-action models (WAMs)---achieve broad semantic generalization yet remain tethered to brittle embodiment interfaces, such as per-robot indice...

arXiv: https://arxiv.org/abs/2612.14455

#VLA #robotics
```

</details>

---

### [VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms](https://arxiv.org/abs/2612.13613)

**Authors:** Chen Wu, Amirhossein Nourian, Yubai Wei, Hashem Haghbayan

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.13613) | [PDF](https://arxiv.org/pdf/2612.13613)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models provide a unified interface for translating visual observations and natural-language instructions into robot manipulation. However, deploying VLA models on resource-constrained embedded platforms introduces computational and timing constraints that can affect closed-loop task performance. Evaluating inference efficiency alone is therefore insufficient to characterize their behavior during robotic execution. We propose VLA-HIL, a closed-loop Hardware-in-the-Loop (HIL) framework that integrates physical embedded computing hardware with physics-based robotic si...

</details>

<details>
<summary>Share</summary>

```
VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms

Vision-Language-Action (VLA) models provide a unified interface for translating visual observations and natural-language instructions into robot manipulation.

arXiv: https://arxiv.org/abs/2612.13613

#VLA #robotics
```

</details>

---

### [Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training](https://arxiv.org/abs/2612.13296)

**Authors:** Sibo Tian, Chang Liu, Minghui Zheng, Xiao Liang

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.13296) | [PDF](https://arxiv.org/pdf/2612.13296)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) policies trained by imitation learning often exhibit brittle behavior at deployment. Failures during task execution can originate from subtle deviations in seemingly reasonable earlier actions, driving the policy beyond the coverage of its training demonstrations and into unfamiliar states. Existing post-training methods typically rely on trajectory-level correction, treating all actions in failed rollouts as negative and potentially penalizing valid actions without distinguishing them from the decisions responsible for failure. We introduce ADAPT (Action-level Dem...

</details>

<details>
<summary>Share</summary>

```
Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training

Vision-Language-Action (VLA) policies trained by imitation learning often exhibit brittle behavior at deployment.

arXiv: https://arxiv.org/abs/2612.13296

#VLA #robotics
```

</details>

---

### [vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics](https://arxiv.org/abs/2612.13120)

**Authors:** Alex He, Andy Luo

**Published:** 2026-12-08 (updated 2026-12-09) | **Categories:** cs.RO, cs.PF | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.13120) | [PDF](https://arxiv.org/pdf/2612.13120)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies are deployed on small computers next to the robot, where their inference latency sets the control rate. Optimized VLA inference is mature on NVIDIA GPUs and on CPUs. On an AMD Ryzen AI Max+ 395, a recent benchmark finds no fused kernels or low-bit paths for VLAs, and FlashRT's newer RDNA backend runs three policies in BF16. We present vla-hip, a single HIP inference engine that runs eleven open policies on the Radeon 8060S integrated GPU of that chip (gfx1151): SmolVLA, pi0.5, GR00T N1.7, VLA-JEPA, TurboVLA, VLA-Adapter, Xiaomi-Robotics-0 and -1, LingBot-V...

</details>

<details>
<summary>Share</summary>

```
vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics

Vision-language-action (VLA) policies are deployed on small computers next to the robot, where their inference latency sets the control rate.

arXiv: https://arxiv.org/abs/2612.13120

#VLA #robotics
```

</details>

---

### [Structured Experience Distillation for VLA Self-Improvement](https://arxiv.org/abs/2612.12927)

**Authors:** Yuchen Yang, Yue Wu, Shilin Zhang, Wenhao Wu, Xinyi Xie et al. (10 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12927) | [PDF](https://arxiv.org/pdf/2612.12927)

<details>
<summary>Abstract</summary>

Recursive self-improvement (RSI) of vision-language-action (VLA) models requires turning limited interactions into effective supervision. Homogeneous collection and uniform imitation underuse the structure of successful experience, restricting behavioral coverage across trajectories and overlooking action-value differences among alternatives from the same state. Our diagnostic study shows that broader behavioral coverage and evaluation-guided supervision both promote subsequent policy improvement. Building on this observation, we propose StED (Structured Experience Distillation), which convert...

</details>

<details>
<summary>Share</summary>

```
Structured Experience Distillation for VLA Self-Improvement

Recursive self-improvement (RSI) of vision-language-action (VLA) models requires turning limited interactions into effective supervision.

arXiv: https://arxiv.org/abs/2612.12927

#VLA #robotics
```

</details>

---

### [PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies](https://arxiv.org/abs/2612.12919)

**Authors:** Dongting Li, Zipeng Ye, Yuchen Xie

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12919) | [PDF](https://arxiv.org/pdf/2612.12919)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies provide reusable motor skills, yet local spatial choices---specifically where to initiate an approach and when to terminate corrective motions---often govern manipulation success. We introduce PreFlight, a training-free interface that couples an agent's tool-grounded spatial reasoning with frozen VLA action sampling. PreFlight encodes target identity, task phase, and action indices into a structured reference, which a policy-specific adapter translates into spatial cost functions or waypoint constraints prior to executing a short action prefix. This archit...

</details>

<details>
<summary>Share</summary>

```
PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies

Vision-language-action (VLA) policies provide reusable motor skills, yet local spatial choices---specifically where to initiate an approach and when to terminate corrective motions---often govern manipulation success.

arXiv: https://arxiv.org/abs/2612.12919

#VLA #robotics
```

</details>

---

### [Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews](https://arxiv.org/abs/2612.12911)

**Authors:** Junn Jeh Tee, Huqing Shen, Chun Yuan

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12911) | [PDF](https://arxiv.org/pdf/2612.12911)

<details>
<summary>Abstract</summary>

Runtime obstacles can make a robot's current subtask impossible to finish without a collision. Action-level steering keeps the language plan fixed and fails when the target itself is blocked, while external vision-language planners switch subtasks without checking the trajectory that the low-level policy will execute. We hypothesise that the motion a frozen vision-language-action (VLA) policy predicts for a subtask is enough to judge whether that subtask is feasible, and we test this with Embodied Veto, a training-free wrapper for generative VLA policies. At each action chunk, the policy previ...

</details>

<details>
<summary>Share</summary>

```
Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews

Runtime obstacles can make a robot's current subtask impossible to finish without a collision.

arXiv: https://arxiv.org/abs/2612.12911

#VLA #robotics
```

</details>

---

### [Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation](https://arxiv.org/abs/2612.12633)

**Authors:** Huacong Xu, Guang Qi, Haobo Tan, Yunyi Ding, Lihong Wu et al. (8 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12633) | [PDF](https://arxiv.org/pdf/2612.12633)

<details>
<summary>Abstract</summary>

Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors. Building on HexaShell, we introduce a stateful agentic execution harness that coordinates geometric tools and a local vision-language-action (VLA) policy through observation-guided handoffs. A single code-writing planner connects target localization, geometric preparation, VLA contact and extraction, visual review, transport, placement, and outcome verification. A visual Monitor inside the VLA tool separates candidate capture from verified extraction and checks placem...

</details>

<details>
<summary>Share</summary>

```
Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation

Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors.

arXiv: https://arxiv.org/abs/2612.12633

#VLA #robotics
```

</details>

---

### [Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs](https://arxiv.org/abs/2612.12606)

**Authors:** Bihui Yin, Jiayun Li, Kai Miao, Yilin Mo

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12606) | [PDF](https://arxiv.org/pdf/2612.12606)

<details>
<summary>Abstract</summary>

Fine-grained dexterous manipulation with Vision-Language-Action (VLA) policies requires precise near-field perception, but wrist RGB is scale-ambiguous and suffers end-effector occlusion. We hypothesize that wrist-mounted direct Time-of-Flight (dToF) sensing can bridge this near-field geometric gap via metric depth, and that its control utility is not uniform but phase-dependent, contributing more during close-range interactions than free-space motion. Accordingly, we build a wrist-dToF VLA framework around a self-occlusion-aware Geometric Utility Gate for phase-selective geometric guidance, c...

</details>

<details>
<summary>Share</summary>

```
Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs

Fine-grained dexterous manipulation with Vision-Language-Action (VLA) policies requires precise near-field perception, but wrist RGB is scale-ambiguous and suffers end-effector occlusion.

arXiv: https://arxiv.org/abs/2612.12606

#VLA #robotics
```

</details>

---

### [Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study](https://arxiv.org/abs/2612.12567)

**Authors:** Ruiyang Zhang, Tinghua Zhang, Wu Yuan

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12567) | [PDF](https://arxiv.org/pdf/2612.12567)

<details>
<summary>Abstract</summary>

Asynchronous execution lets a vision-language-action (VLA) policy compute its next action chunk while the robot keeps moving, removing the waits of blocking execution. Whether this lowers compute energy on a real robot, with failed attempts counted, is an open question. We compare blocking with fixed-grid asynchronous execution of a fine-tuned $π_{0.5}$ policy on a Jetson Thor driving an SO101 arm in a pick-and-place task at a 50 ms action period, measuring compute-platform input energy over whole attempts. In a preregistered study with automatic completion detection and 246 paired blocks, the...

</details>

<details>
<summary>Share</summary>

```
Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study

Asynchronous execution lets a vision-language-action (VLA) policy compute its next action chunk while the robot keeps moving, removing the waits of blocking execution.

arXiv: https://arxiv.org/abs/2612.12567

#VLA #robotics
```

</details>

---

### [Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware](https://arxiv.org/abs/2612.12066)

**Authors:** Peter Böhm, Saimunur Rahman, Abdelwahed Khamis, Sagun Man Singh Shrestha, Chris McCool et al. (6 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12066) | [PDF](https://arxiv.org/pdf/2612.12066)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models bring foundation-model perception to robot navigation, but they are commonly evaluated with the model off-board, while a robot in the field must run its policy on an embedded computer. We propose a deployment method that brings GemNav, a Gemma-4-based navigation VLA, fully on-board NVIDIA Jetson Thor and Orin: a single-forward discrete readout that removes the autoregressive action-decoding loop, a strongly-typed TensorRT export with precision assigned per component by graph surgery, and behavioral validation gates. The deployed engines run one control tick...

</details>

<details>
<summary>Share</summary>

```
Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware

Vision-language-action (VLA) models bring foundation-model perception to robot navigation, but they are commonly evaluated with the model off-board, while a robot in the field must run its policy on an embedded computer.

arXiv: https://arxiv.org/abs/2612.12066

#VLA #robotics
```

</details>

---

### [AnyWM: One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion](https://arxiv.org/abs/2612.11135)

**Authors:** Chongkei Chang, Zhidong Deng

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.11135) | [PDF](https://arxiv.org/pdf/2612.11135)

<details>
<summary>Abstract</summary>

When a ball rolls into a tunnel, a person does not wait for it to come out, but reaches for the exit. Vision-language-action (VLA) models, despite rapid progress in general-purpose manipulation, still struggle with such objects that keep moving while temporarily out of sight. The robot must infer the object's motion before it disappears, move in advance to where it will reappear, and grasp it the moment it does. We present AnyWM, a standalone world model that enables any VLA to manipulate such objects without modifying the VLA. VLAs differ widely inside, yet the action trajectory they output i...

</details>

<details>
<summary>Share</summary>

```
AnyWM: One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion

When a ball rolls into a tunnel, a person does not wait for it to come out, but reaches for the exit.

arXiv: https://arxiv.org/abs/2612.11135

#VLA #robotics
```

</details>

---

### [WorldBind: Binding Intent and Consequence for Vision-Language-Action Policies](https://arxiv.org/abs/2612.10297)

**Authors:** Lurui Wang, Yongkang Cheng, Can Xu

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.10297) | [PDF](https://arxiv.org/pdf/2612.10297)

<details>
<summary>Abstract</summary>

Robots increasingly understand what to do, yet they often fail to realize what their actions should physically change. Existing Vision-Language-Action (VLA) models extract strong semantic intent from visual observations and language instructions, enabling goal recognition, instruction following, and task-level planning. However, directly translating intent into actions can compress local geometry, contact evolution, and long-horizon execution details into a single control output. We present WorldBind, a VLA control framework that binds intent and consequence inside the action generation proces...

</details>

<details>
<summary>Share</summary>

```
WorldBind: Binding Intent and Consequence for Vision-Language-Action Policies

Robots increasingly understand what to do, yet they often fail to realize what their actions should physically change.

arXiv: https://arxiv.org/abs/2612.10297

#VLA #robotics
```

</details>

---

### [Between Policy and Controller: Post-Training Position Correction for a Frozen VLA](https://arxiv.org/abs/2612.09961)

**Authors:** Hujie Wang

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.09961) | [PDF](https://arxiv.org/pdf/2612.09961)

<details>
<summary>Abstract</summary>

A vision-language-action (VLA) policy proposes robot actions. A low-level controller turns them into robot motion. We ask whether this interface can be improved after training without changing the policy itself. We freeze SmolVLA and insert a position corrector before the controller. SmolVLA outputs seven values: requested changes in end-effector position and orientation, plus a gripper command. The corrector changes only the three position values. It uses a calibrated one-step model to compare the motion expected from the previous command with the motion that occurred, then makes a smooth, bo...

</details>

<details>
<summary>Share</summary>

```
Between Policy and Controller: Post-Training Position Correction for a Frozen VLA

A vision-language-action (VLA) policy proposes robot actions.

arXiv: https://arxiv.org/abs/2612.09961

#VLA #robotics
```

</details>

---

### [PowerVLA: A Progress-Guided and Execution-Aware Vision-Language-Action Framework for Power Distribution Operations](https://arxiv.org/abs/2612.09076)

**Authors:** Guowei Wang, Congjia Su, Ran Zhao, Zhen Zhao, Xu Hao et al. (12 authors)

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.09076) | [PDF](https://arxiv.org/pdf/2612.09076)

<details>
<summary>Abstract</summary>

Live working and switching operations in power distribution networks require precise manipulation and reliable execution under strict grid safety codes and procedural constraints. Existing Vision-Language-Action (VLA) models lack explicit modeling of arm-hand coordination and task progress in complex electrical maintenance scenarios. Moreover, conventional imitation learning underutilizes historical trajectories of varying quality, while high-voltage safety risks limit further policy improvement through online reinforcement learning (RL). To address these limitations, this work proposes PowerV...

</details>

<details>
<summary>Share</summary>

```
PowerVLA: A Progress-Guided and Execution-Aware Vision-Language-Action Framework for Power Distribution Operations

Live working and switching operations in power distribution networks require precise manipulation and reliable execution under strict grid safety codes and procedural constraints.

arXiv: https://arxiv.org/abs/2612.09076

#VLA #robotics
```

</details>

---

### [ESM-VLA: Event-Linked Spatial Memory for Hierarchical Robot Manipulation in Simulation](https://arxiv.org/abs/2612.08651)

**Authors:** Huan Liu, Yuxiao Li, Xueer Wang

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.08651) | [PDF](https://arxiv.org/pdf/2612.08651)

<details>
<summary>Abstract</summary>

Instructions such as "return the object to where it was before its second move" require a robot to identify a particular past state and make it an executable target. We present ESM-VLA, a hierarchical vision-language-action framework that connects event-linked spatial memory to manipulation. Its memory associates persistent object tracks with spatial versions before and after observed interactions. A constrained query resolver selects the designated version, a subtask binding preserves its interpretation as new events arrive, and a geometric compiler converts the reference into absolute or tra...

</details>

<details>
<summary>Share</summary>

```
ESM-VLA: Event-Linked Spatial Memory for Hierarchical Robot Manipulation in Simulation

Instructions such as "return the object to where it was before its second move" require a robot to identify a particular past state and make it an executable target.

arXiv: https://arxiv.org/abs/2612.08651

#VLA #robotics
```

</details>

---

### [System 0.5: Learning to Restore Nominal VLA Execution Under Unknown Low-Level Changes](https://arxiv.org/abs/2612.08624)

**Authors:** Sangho Yun, Minsoo Kim, Hwanjo Yu

**Published:** 2026-12-05 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.08624) | [PDF](https://arxiv.org/pdf/2612.08624)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies output action chunks that a controller and the robot body, jointly termed System 0, convert into motion. During deployment, System 0 departs from the nominal System 0 under which the demonstrations were recorded, so a chunk no longer produces its nominal execution, the motion that the nominal System 0 produces from the same state. We hypothesize that this difference, the tracking error, is one cause of the loss of task success, and that reducing it within each chunk recovers success. We propose System 0.5, a layer between a frozen VLA and System 0 that cor...

</details>

<details>
<summary>Share</summary>

```
System 0.5: Learning to Restore Nominal VLA Execution Under Unknown Low-Level Changes

Vision-language-action (VLA) policies output action chunks that a controller and the robot body, jointly termed System 0, convert into motion.

arXiv: https://arxiv.org/abs/2612.08624

#VLA #robotics
```

</details>

---

### [RoVLA: Hierarchical Ground-and-Align Post-Training for Video-Pretrained VLAs](https://arxiv.org/abs/2612.08606)

**Authors:** Shuaiyang Xie, He Guan, Gaoteng Liu, Yuxi Wang, Junyu Dong

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.08606) | [PDF](https://arxiv.org/pdf/2612.08606)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have achieved impressive manipulation performance, yet they rely heavily on costly action-labeled robot trajectories. In contrast, large-scale human and robot videos provide abundant semantic, motion, and interaction knowledge, offering a scalable alternative for policy learning. However, adapting a video-pretrained foundation to a target robot remains challenging, as its broad semantic, motion, and interaction priors must be effectively transferred to robot control while being grounded in the target embodiment-specific perception and continuous action space...

</details>

<details>
<summary>Share</summary>

```
RoVLA: Hierarchical Ground-and-Align Post-Training for Video-Pretrained VLAs

Vision-Language-Action (VLA) models have achieved impressive manipulation performance, yet they rely heavily on costly action-labeled robot trajectories.

arXiv: https://arxiv.org/abs/2612.08606

#VLA #robotics
```

</details>

---

### [Mixed-Initiative Hierarchical Robot Control with Procedural Memory](https://arxiv.org/abs/2612.08595)

**Authors:** Yinpei Dai, Jean Mercat, Isabella Huang, Shanmuga Harikumar, Paarth Shah et al. (7 authors)

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.08595) | [PDF](https://arxiv.org/pdf/2612.08595)

<details>
<summary>Abstract</summary>

Hierarchical robot policies typically combine a vision-language model (VLM) for high-level reasoning with a vision-language-action model (VLA) for low-level control. However, these systems remain largely VLM-driven, with limited feedback from execution progress and little reuse of accumulated experience. We introduce MIRA (Mixed-Initiative Reasoning and Action), a hierarchical framework that coordinates reasoning, action, and procedural memory. System 1 jointly predicts robot actions and subgoal execution progress, enabling the VLA to help determine when further deliberation is needed. System...

</details>

<details>
<summary>Share</summary>

```
Mixed-Initiative Hierarchical Robot Control with Procedural Memory

Hierarchical robot policies typically combine a vision-language model (VLM) for high-level reasoning with a vision-language-action model (VLA) for low-level control.

arXiv: https://arxiv.org/abs/2612.08595

#VLA #robotics
```

</details>

---

### [GrowMoE: A Growing Mixture of Experts for Lifelong Reinforcement Learning of Vision-Language-Action Policies](https://arxiv.org/abs/2612.08445)

**Authors:** Mehmet Turan Yardımcı

**Published:** 2026-12-05 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.08445) | [PDF](https://arxiv.org/pdf/2612.08445)

<details>
<summary>Abstract</summary>

A robot that learns for years with a fixed-size network runs out of room, or saturates: learning a new task then lowers its success on old tasks. GrowMoE turns each feed-forward layer in the action head of a vision-language-action (VLA) policy into a mixture of experts, where a router selects two experts per call, so capacity can grow without running every expert. Experts start as copies of the original layer, and router and experts are trained by online reinforcement learning (RL) without task labels. The policy adds an expert when three signals about itself, the novelty of its internal featu...

</details>

<details>
<summary>Share</summary>

```
GrowMoE: A Growing Mixture of Experts for Lifelong Reinforcement Learning of Vision-Language-Action Policies

A robot that learns for years with a fixed-size network runs out of room, or saturates: learning a new task then lowers its success on old tasks.

arXiv: https://arxiv.org/abs/2612.08445

#VLA #robotics
```

</details>

---

### [TRACE: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection](https://arxiv.org/abs/2612.06941)

**Authors:** Mingxiang Shen, Tianhao Lyu, Yutong Fu, Yuting Chen, Qingchen Li et al. (10 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.06941) | [PDF](https://arxiv.org/pdf/2612.06941)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies enable language-conditioned robotic manipulation, yet may still fail silently during closed-loop execution, where mis-grasps, stagnation, or collisions lead to unpredictable consequences and call for reliable online failure detection. Existing detectors commonly rely on external vision-language models, repeated action sampling, or compact policy-internal representations; the former two incur substantial overhead, while the latter discard the dependencies among future actions within each chunk. We show that these dependencies are directly exposed by action-...

</details>

<details>
<summary>Share</summary>

```
TRACE: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection

Vision-language-action (VLA) policies enable language-conditioned robotic manipulation, yet may still fail silently during closed-loop execution, where mis-grasps, stagnation, or collisions lead to unpredictable conse...

arXiv: https://arxiv.org/abs/2612.06941

#VLA #robotics
```

</details>

---

### [CoRGI: Collision-Aware VLA Replanning via Adaptive Guidance and Tail-to-Latent Initialization](https://arxiv.org/abs/2612.06850)

**Authors:** Jumin Lee, Taeyeon Kim, Sebin Lee, Taegeun Yang, Youngju Na et al. (6 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.06850) | [PDF](https://arxiv.org/pdf/2612.06850)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) policies trained on task demonstrations generate action chunks from observations. After partial execution, the remaining actions form a tail reflecting planned future motion, and the VLA replans by generating a new chunk from updated observations. However, the generated actions can collide with obstacles introduced at inference time. Inference-time action correction modifies these actions to reduce collision risk, but excessive correction can disrupt task motion. Task continuation also depends on action generation at subsequent replanning steps. We present CoRGI, a...

</details>

<details>
<summary>Share</summary>

```
CoRGI: Collision-Aware VLA Replanning via Adaptive Guidance and Tail-to-Latent Initialization

Vision-Language-Action (VLA) policies trained on task demonstrations generate action chunks from observations.

arXiv: https://arxiv.org/abs/2612.06850

#VLA #robotics
```

</details>

---

### [InteractVLA: Self-Improving Autonomous Driving through Imagined Interaction](https://arxiv.org/abs/2612.14504)

**Authors:** Pin Tang, Guoqing Wang, Xiangxuan Ren, Haoyu Zhao, Guodongfang Zhao et al. (7 authors)

**Published:** 2026-12-09 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.14504) | [PDF](https://arxiv.org/pdf/2612.14504)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have shown strong potential for autonomous driving, yet their learning remains largely confined to fixed offline demonstrations. Such offline training provides little supervision from the states and consequences induced by the policy's own decisions, limiting continual self-improvement. We present InteractVLA, a framework for self-improving autonomous driving through imagined interaction. Rather than using predicted futures only for reasoning or action evaluation, InteractVLA converts action-conditioned future transitions into multi-step policy-induced exper...

</details>

<details>
<summary>Share</summary>

```
InteractVLA: Self-Improving Autonomous Driving through Imagined Interaction

Vision-Language-Action (VLA) models have shown strong potential for autonomous driving, yet their learning remains largely confined to fixed offline demonstrations.

arXiv: https://arxiv.org/abs/2612.14504

#VLA #robotics
```

</details>

---

### [PhAIL: Real-Robot Policy Benchmarking from First Principles](https://arxiv.org/abs/2612.16633)

**Authors:** Sergey Arkhangelskiy, Dmitry Matov, Vladimir Yakunin, Alexander Sobol

**Published:** 2026-12-10 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.16633) | [PDF](https://arxiv.org/pdf/2612.16633)

<details>
<summary>Abstract</summary>

Benchmarking physical AI across fast reactive policies, slow-thinking language models, and human teleoperators faces a practical trilemma: fixed task suites require re-running every prior model when tasks are added, pairwise arenas discard tied runs and output shifting Elo scores instead of task completion rates, and raw averages confound policy skill with lucky task or session draws. We address this from first principles with a closed-loop real-robot benchmarking framework, deployed as PhAIL (https://phail.ai). By running multi-policy batches on shared tabletop setups, an $L_2$-regularized ad...

</details>

<details>
<summary>Share</summary>

```
PhAIL: Real-Robot Policy Benchmarking from First Principles

Benchmarking physical AI across fast reactive policies, slow-thinking language models, and human teleoperators faces a practical trilemma: fixed task suites require re-running every prior model when tasks are added, p...

arXiv: https://arxiv.org/abs/2612.16633

#VLA #robotics
```

</details>

---

### [CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation](https://arxiv.org/abs/2612.13474)

**Authors:** Hangtian Hu, Zhekai Wang, Hongcheng Wang, Yan Shen, Shutian Zheng et al. (11 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.13474) | [PDF](https://arxiv.org/pdf/2612.13474)

<details>
<summary>Abstract</summary>

Pretrained vision-language-action (VLA) policies often fail to recover once compounding errors push them into out-of-distribution states. DAgger addresses this distribution shift through expert interventions, but online human takeover is hard to scale. Replacing humans with agentic teachers in simulation raises two challenges. Unlike a human expert, an imperfect teacher makes mistakes during recovery and struggles to adapt across failures with static knowledge. Meanwhile, when the teacher takes over the rest of the episode, its programmatic trajectories diverge from the student's pretrained di...

</details>

<details>
<summary>Share</summary>

```
CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation

Pretrained vision-language-action (VLA) policies often fail to recover once compounding errors push them into out-of-distribution states.

arXiv: https://arxiv.org/abs/2612.13474

#VLA #robotics
```

</details>

---

### [PhysGuide: Steering Robotic Actions through Active Physical Perception](https://arxiv.org/abs/2612.13239)

**Authors:** Xiyu Zhu, Yunfan Lou, Boxian Yao, Weile Li, Zinuo Jin et al. (7 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.13239) | [PDF](https://arxiv.org/pdf/2612.13239)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models and world-action models (WAMs) enable versatile manipulation, yet tasks sensitive to physical properties require quantitative information that visual and tactile observations do not directly specify. Large language model (LLM) agents possess physical priors and reasoning capabilities, but need task-relevant property estimates to apply them effectively. Inspired by human exploratory actions, we develop an active physical perception approach that couples controlled visuo-tactile interactions with a shared global Transformer estimator, achieving 98.00% toleranc...

</details>

<details>
<summary>Share</summary>

```
PhysGuide: Steering Robotic Actions through Active Physical Perception

Vision-language-action (VLA) models and world-action models (WAMs) enable versatile manipulation, yet tasks sensitive to physical properties require quantitative information that visual and tactile observations do not...

arXiv: https://arxiv.org/abs/2612.13239

#VLA #robotics
```

</details>

---

### [RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model](https://arxiv.org/abs/2612.12818)

**Authors:** Zhiyuan Zhang, Jiaming Liang, Yuxin He, Junyu Shi, Zhengjie Zhang et al. (10 authors)

**Published:** 2026-12-08 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.12818) | [PDF](https://arxiv.org/pdf/2612.12818)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have shown strong potential in robotic manipulation, but imitation-based training primarily encourages them to reproduce demonstrated actions. Such supervision does not explicitly require a model to capture the underlying action dynamics and interaction semantics. A policy may therefore lack intrinsic physical action understanding, generating motions that resemble demonstrations without assessing whether their consequences advance the task. In this regard, we propose RoboAct-WorldVLA, a framework that reinforces action generation with a latent action-underst...

</details>

<details>
<summary>Share</summary>

```
RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model

Vision-Language-Action (VLA) models have shown strong potential in robotic manipulation, but imitation-based training primarily encourages them to reproduce demonstrated actions.

arXiv: https://arxiv.org/abs/2612.12818

#VLA #robotics
```

</details>

---

### [ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies](https://arxiv.org/abs/2612.12375)

**Authors:** Chence Yang, Yuhao Lei, Xiaomeng Yang, Jingwu Luo, Yi Gao et al. (10 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12375) | [PDF](https://arxiv.org/pdf/2612.12375)

<details>
<summary>Abstract</summary>

Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution, as they overlook perspective projection, spatial-frequency attenuation from image resampling, and dynamic occlusions in uncalibrated environments. We present ProxyPilot, a render-aware physical patch approach against vision-language-action (VLA) models and world action models (WAMs). Its central design is to optimize a shared texture through a scene-conditioned differentiable observation model, accounting for projection, resampling, photometric variation, and visibility b...

</details>

<details>
<summary>Share</summary>

```
ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies

Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution, as they overlook perspective projection, spatial-frequency attenuation from image resampling,...

arXiv: https://arxiv.org/abs/2612.12375

#VLA #robotics
```

</details>

---

### [GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation](https://arxiv.org/abs/2612.11564)

**Authors:** Yohan Abeysinghe, Gershom Seneviratne, Jianyu An, Dinesh Manocha

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Also relevant to:** Egocentric Data

**Links:** [arXiv](https://arxiv.org/abs/2612.11564) | [PDF](https://arxiv.org/pdf/2612.11564)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models for goal-conditioned navigation rely heavily on robot demonstrations, which are costly to collect and provide limited coverage of dense clutter. In-the-wild egocentric videos offer a scalable source of diverse navigation data, but lack action annotations and goal-conditioned trajectory labels. We introduce GEAR-Nav (GEAR), which adapts a pretrained VLA for navigation using these videos without robot demonstrations or planner-generated target paths. Offline 3D reconstruction and metric goal localization define an analytic training energy for collision avoidan...

</details>

<details>
<summary>Share</summary>

```
GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation

Vision-Language-Action (VLA) models for goal-conditioned navigation rely heavily on robot demonstrations, which are costly to collect and provide limited coverage of dense clutter.

arXiv: https://arxiv.org/abs/2612.11564

#VLA #robotics
```

</details>

---

### [WrenchVLA: Learning Direct Wrench Control from Motion Demonstrations](https://arxiv.org/abs/2612.12116)

**Authors:** Yannik Blei, Reihaneh Mirjalili, Seongjin Bien, Michael Krawez, Lukas Rosenberger Schmid et al. (6 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.12116) | [PDF](https://arxiv.org/pdf/2612.12116)

<details>
<summary>Abstract</summary>

Many manipulation tasks require precise control of contact forces and torques. Most Vision-Language-Action (VLA) models, however, predict pose trajectories and leave contact forces to the low-level controller rather than directly commanding end-effector wrenches. As a consequence, demonstration data is recorded almost exclusively as pose trajectories, and the wrench-annotated data needed to train policies that directly command contact forces remains scarce. To overcome this gap, we present WrenchVLA, the first multi-task VLA that uses an end-effector wrench as its sole action space, together w...

</details>

<details>
<summary>Share</summary>

```
WrenchVLA: Learning Direct Wrench Control from Motion Demonstrations

Many manipulation tasks require precise control of contact forces and torques.

arXiv: https://arxiv.org/abs/2612.12116

#VLA #robotics
```

</details>

---

### [Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?](https://arxiv.org/abs/2612.10458)

**Authors:** Denis Koterov, Anukriti Singh, Kasra Torshizi, Pratap Tokekar

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.10458) | [PDF](https://arxiv.org/pdf/2612.10458)

<details>
<summary>Abstract</summary>

Autoresearch agents built on large language models (LLMs) improve software by proposing, testing, and merging changes to code. Recent work suggests that LLMs can also read and write neural network weights directly. We ask whether this weight-space programming extends to end-to-end robotics policies, such as Vision-Language-Action (VLA) models, where the effect of a weight change is visible through trajectories executed in a closed loop. Here, an agent must infer what happens inside the model and attribute behavioral effects to specific weight changes. We task LLM agents with directly editing t...

</details>

<details>
<summary>Share</summary>

```
Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?

Autoresearch agents built on large language models (LLMs) improve software by proposing, testing, and merging changes to code.

arXiv: https://arxiv.org/abs/2612.10458

#VLA #robotics
```

</details>

---

### [Compositional Scene-Task Transfer for Multi-Task Multi-Scene Robot Learning](https://arxiv.org/abs/2612.10306)

**Authors:** Zheda Mai, Ke Zhang, Yifan Li, Qianzhong Chen, Xiao Zeng et al. (10 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.10306) | [PDF](https://arxiv.org/pdf/2612.10306)

<details>
<summary>Abstract</summary>

General-purpose robots must perform diverse tasks across scenes, yet collecting demonstrations for every scene-task pair is costly and hard to scale. We investigate whether and how vision-language-action (VLA) models can transfer knowledge across scenes and tasks to handle undemonstrated combinations. We establish two compositional transfer paradigms in a multi-task, multi-scene (MTMS) setting: generalization to unseen combinations of familiar scenes and tasks, and adaptation to new scenes with demonstrations for only some tasks. Comparing parameter-sharing strategies for VLA fine-tuning motiv...

</details>

<details>
<summary>Share</summary>

```
Compositional Scene-Task Transfer for Multi-Task Multi-Scene Robot Learning

General-purpose robots must perform diverse tasks across scenes, yet collecting demonstrations for every scene-task pair is costly and hard to scale.

arXiv: https://arxiv.org/abs/2612.10306

#VLA #robotics
```

</details>

---

### [Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation](https://arxiv.org/abs/2612.10228)

**Authors:** Zhiyuan Xu, Yaosheng Liu

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.10228) | [PDF](https://arxiv.org/pdf/2612.10228)

<details>
<summary>Abstract</summary>

Prevailing Vision-Language-Action (VLA) paradigms assume dexterous manipulation requires thousands of in-domain robot teleoperation trajectories or policy fine-tuning. Meanwhile, generalist 3D video game foundation agents -- pretrained purely on thousands of hours of commercial PC gameplay via keyboard-and-mouse controls -- already master closed-loop 3D spatial alignment, multi-slice action chunking, and adaptive System-1/System-2 reasoning. We ask: Is a pretrained AAA video game agent already a strong zero-shot robotic manipulation agent? While naive zero-shot deployment fails (0%) due to dep...

</details>

<details>
<summary>Share</summary>

```
Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation

Prevailing Vision-Language-Action (VLA) paradigms assume dexterous manipulation requires thousands of in-domain robot teleoperation trajectories or policy fine-tuning.

arXiv: https://arxiv.org/abs/2612.10228

#VLA #robotics
```

</details>

---

### [ActionTTT: Geometry-Grounded Test-Time Training for Driving Action Models](https://arxiv.org/abs/2612.11112)

**Authors:** YiZhan Qu, Ziming Liu, Di Yang, Qinghong Sun, Leichen Wang et al. (8 authors)

**Published:** 2026-12-07 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.11112) | [PDF](https://arxiv.org/pdf/2612.11112)

<details>
<summary>Abstract</summary>

Pretrained driving models, including end-to-end planners, vision-language-action models, and world action models, can generate ego trajectories that appear plausible yet conflict with the estimated obstacle geometry in a test scene. While trajectory-obstacle conflicts can be measured before execution without labels, obstacle penalties alone do not specify road-compliant, intent-preserving trajectory corrections. Existing test-time training methods often rely on indirect objectives rather than explicit geometric clearance feedback, and traditional test-time optimization can push trajectories of...

</details>

<details>
<summary>Share</summary>

```
ActionTTT: Geometry-Grounded Test-Time Training for Driving Action Models

Pretrained driving models, including end-to-end planners, vision-language-action models, and world action models, can generate ego trajectories that appear plausible yet conflict with the estimated obstacle geometry i...

arXiv: https://arxiv.org/abs/2612.11112

#VLA #robotics
```

</details>

---

### [Bridge-WAM: Bridging Predictive World Modeling and One-Step Vision-Language-Action Control](https://arxiv.org/abs/2612.10340)

**Authors:** Yan Zhang, Zhiqiang Dong, Rongjian Xu, Kun Li, Guoqiang Wu

**Published:** 2026-12-07 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.10340) | [PDF](https://arxiv.org/pdf/2612.10340)

<details>
<summary>Abstract</summary>

Reducing action-generation steps is useful only if a robot policy retains high task success. We present Bridge-WAM, a framework for one-step vision-language-action control that combines predictive visual training with interval-based action generation. During adaptation, an auxiliary image expert predicts visual latents at multiple future horizons alongside an action expert. The experts share current-observation context, while a structured attention mask keeps future visual tokens outside the action path. To reduce iterative sampling cost, both branches learn MeanFlow interval velocities. Motiv...

</details>

<details>
<summary>Share</summary>

```
Bridge-WAM: Bridging Predictive World Modeling and One-Step Vision-Language-Action Control

Reducing action-generation steps is useful only if a robot policy retains high task success.

arXiv: https://arxiv.org/abs/2612.10340

#VLA #robotics
```

</details>

---

### [NeuroSafeNav: Scene-Adaptive Neuro-Symbolic Navigation with Cascade Caching and Spatial Memory](https://arxiv.org/abs/2612.10030)

**Authors:** Simindokht Jahangard, Dinh Phung

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.10030) | [PDF](https://arxiv.org/pdf/2612.10030)

<details>
<summary>Abstract</summary>

Safe navigation is essential for robots to perform real-world tasks while mitigating risks posed by environmental hazards. Vision--language--action (VLA) models enable language-guided navigation, and recent asynchronous architectures decouple semantic inference from action generation to keep control responsive. Despite promising results, these models can misidentify landmarks and struggle to estimate obstacle distances and traversable space from partial observations. Repeated inference on similar observations adds latency, while guidance can become stale between updates as the scene changes. D...

</details>

<details>
<summary>Share</summary>

```
NeuroSafeNav: Scene-Adaptive Neuro-Symbolic Navigation with Cascade Caching and Spatial Memory

Safe navigation is essential for robots to perform real-world tasks while mitigating risks posed by environmental hazards.

arXiv: https://arxiv.org/abs/2612.10030

#VLA #robotics
```

</details>

---

### [Fully autonomous long-horizon robotic in vivo surgery enabled by structural priors and embodied foundation model](https://arxiv.org/abs/2612.09684)

**Authors:** Yanran Wei, Fan Qiao, Shuo Zhang, Weiping Liu, Qi Yao et al. (13 authors)

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.09684) | [PDF](https://arxiv.org/pdf/2612.09684)

<details>
<summary>Abstract</summary>

Embodied foundation models have enabled robots to acquire versatile surgical skills. However, deploying these models for long-horizon in vivo surgery remains challenging, as respiratory motion and anatomical variation amplify intraoperative uncertainty and in vivo data are scarce owing to high costs and ethical constraints. Here we present SharpSurg, the first foundation-model-based surgical system to autonomously conduct long-horizon in vivo laparoscopic workflows on a commercial Toumai multi-arm surgical robot. The system integrates a trustworthy task planner guided by surgical structural pr...

</details>

<details>
<summary>Share</summary>

```
Fully autonomous long-horizon robotic in vivo surgery enabled by structural priors and embodied foundation model

Embodied foundation models have enabled robots to acquire versatile surgical skills.

arXiv: https://arxiv.org/abs/2612.09684

#VLA #robotics
```

</details>

---

### [SEER: State-Estimated Event-Triggered Replanning for Frozen Robot Foundation Models](https://arxiv.org/abs/2612.09158)

**Authors:** Jiaqian Zhu, Yang Zhang

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.09158) | [PDF](https://arxiv.org/pdf/2612.09158)

<details>
<summary>Abstract</summary>

Robot foundation models, such as vision-language planners and vision-language-action (VLA) policies, are increasingly deployed on robots without further training. Building upon these models, hierarchical systems decompose a long-horizon instruction into subgoals with the planner and execute each subgoal with the policy. However, these systems query the planner at a fixed interval, and this periodic replanning is both wasteful and unreliable. In our analysis, 98.8% of the planner inferences repeat the current subgoal, and 74% of the subgoal switches happen before the subgoal is completed. By co...

</details>

<details>
<summary>Share</summary>

```
SEER: State-Estimated Event-Triggered Replanning for Frozen Robot Foundation Models

Robot foundation models, such as vision-language planners and vision-language-action (VLA) policies, are increasingly deployed on robots without further training.

arXiv: https://arxiv.org/abs/2612.09158

#VLA #robotics
```

</details>

---

### [EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation](https://arxiv.org/abs/2612.08581)

**Authors:** Dake Zhong, Choo Sin Wai, Jingye Zhang, Zirong Ding, Guorui Song et al. (13 authors)

**Published:** 2026-12-05 (updated 2026-12-09) | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.08581) | [PDF](https://arxiv.org/pdf/2612.08581)

<details>
<summary>Abstract</summary>

World Action Models (WAMs) built on pretrained video generation models inherit strong physical priors, and usually outperform Vision-Language-Action (VLA) models on hard bimanual manipulation tasks. However, the full-depth video backbone occupies a large amount of memory, and even after a single forward, most of the remaining latency comes from the iterative denoising of the action decoder, which makes deployment on low-cost edge devices almost impossible. To address these problems, EdgeWAM revisits the necessary video backbone depth for action generation tasks and keeps only the shallow backb...

</details>

<details>
<summary>Share</summary>

```
EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation

World Action Models (WAMs) built on pretrained video generation models inherit strong physical priors, and usually outperform Vision-Language-Action (VLA) models on hard bimanual manipulation tasks.

arXiv: https://arxiv.org/abs/2612.08581

#VLA #robotics
```

</details>

---

### [THING: Driving Frozen Vision-Based Robot Policies by Active Touch](https://arxiv.org/abs/2612.09138)

**Authors:** Shahram Najam Syed, Arthur Jakobsson, Chien Erh Lin, Prayuj Sachdev, Jeffrey Ichnowski

**Published:** 2026-12-05 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.09138) | [PDF](https://arxiv.org/pdf/2612.09138)

<details>
<summary>Abstract</summary>

A camera-conditioned robot policy can fail in vision-denied scenes, where its camera cannot observe the object it must manipulate, even if that object remains within reach and touch can sense it. We hypothesize that the visual-token space of a frozen policy can serve as an interface for a sense absent from its training. To test this, we propose THING, a method that translates active touch into that visual-token space. A tactile world model fuses contact observations into a per-object belief over latent shape and planar pose, selects contacts by expected information gain, and stops once it reso...

</details>

<details>
<summary>Share</summary>

```
THING: Driving Frozen Vision-Based Robot Policies by Active Touch

A camera-conditioned robot policy can fail in vision-denied scenes, where its camera cannot observe the object it must manipulate, even if that object remains within reach and touch can sense it.

arXiv: https://arxiv.org/abs/2612.09138

#VLA #robotics
```

</details>

---

### [LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation](https://arxiv.org/abs/2612.07734)

**Authors:** Bo Zhan, Junhao Tan, Rouru Ruan, Heshuai Li, Dongxu Zhou et al. (9 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.07734) | [PDF](https://arxiv.org/pdf/2612.07734)

<details>
<summary>Abstract</summary>

Generalist vision-language-action (VLA) models scale to billions of parameters to support open-ended language grounding and cross-task transfer. In industrial workcells, however, an upstream scheduler already specifies the task, so this grounding is redundant and the controller only needs to map visual and proprioceptive observations to actions. We present LiteVA, a 9.54M-parameter task-conditioned vision-action policy that replaces free-form language with a canonical task ID and spends its capacity on perception and control. It couples a pretrained ConvNeXt V2 Atto encoder with prefix mixture...

</details>

<details>
<summary>Share</summary>

```
LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation

Generalist vision-language-action (VLA) models scale to billions of parameters to support open-ended language grounding and cross-task transfer.

arXiv: https://arxiv.org/abs/2612.07734

#VLA #robotics
```

</details>

---

### [From Expert Paths to Task Failure: Visual Backdoors in MoE Robot Policies](https://arxiv.org/abs/2612.07000)

**Authors:** Linghan Chen, Yudong Gao, SiYuan Ma, Wenhan Wu, Yutian Zhang et al. (13 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.07000) | [PDF](https://arxiv.org/pdf/2612.07000)

<details>
<summary>Abstract</summary>

Mixture-of-experts (MoE) vision-language-action (VLA) policies use input-dependent expert routing to generate robot actions. However, high task success on clean inputs alone does not guarantee the integrity of expert routing and computation when visual triggers are present. We therefore investigate whether MoE expert routing can be exploited to implant a visual backdoor that induces closed-loop task failure while preserving clean-task competence. We propose RouteTrap, a routing-aware visual backdoor framework with two complementary designs. First, to induce task failure under the visual trigge...

</details>

<details>
<summary>Share</summary>

```
From Expert Paths to Task Failure: Visual Backdoors in MoE Robot Policies

Mixture-of-experts (MoE) vision-language-action (VLA) policies use input-dependent expert routing to generate robot actions.

arXiv: https://arxiv.org/abs/2612.07000

#VLA #robotics
```

</details>

---

### [SpecMotion: Toward Open-Ended Robot Motion Control](https://arxiv.org/abs/2612.06860)

**Authors:** Banghai Zhang, Borui Xu, Wenyuan Shao, Xiaoyu Ma, Hantao Mei et al. (8 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.06860) | [PDF](https://arxiv.org/pdf/2612.06860)

<details>
<summary>Abstract</summary>

Open-ended applications involve tasks and scenarios that cannot be exhaustively specified in advance. Robots must therefore autonomously formulate and jointly execute new motion requirements. Existing vision-language-action (VLA) and world-action models (WAMs) struggle to generalize to motions beyond their training distributions. Robot-Use Agents (RUAs) leveraging vision-language models (VLMs) expand robots' ability to formulate and execute motions. However, their interfaces rely on predefined skills, programmatic control, or specific motion representations, limiting unified specification of o...

</details>

<details>
<summary>Share</summary>

```
SpecMotion: Toward Open-Ended Robot Motion Control

Open-ended applications involve tasks and scenarios that cannot be exhaustively specified in advance.

arXiv: https://arxiv.org/abs/2612.06860

#VLA #robotics
```

</details>

---

### [DrillMem: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2612.06747)

**Authors:** Haoyue Zhang, Xuanzhi Feng, Hanyong Wang, Ruolan Jiao, Weiheng Gao et al. (10 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.06747) | [PDF](https://arxiv.org/pdf/2612.06747)

<details>
<summary>Abstract</summary>

Long-horizon robotic manipulation often depends on past events that are no longer observable, yet the evidence required to resolve them varies across decisions. Existing memory approaches either compress or preselect interaction history (\ie, keyframes), potentially discarding details needed later, or repeatedly invoke a costly vision-language model (VLM) planner to search past observations. We propose \textbf{DrillMem}, a framework for decision model-based progressive retrieval that decouples memory inspection from high-level planning. DrillMem retains interaction history in an event-aligned...

</details>

<details>
<summary>Share</summary>

```
DrillMem: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation

Long-horizon robotic manipulation often depends on past events that are no longer observable, yet the evidence required to resolve them varies across decisions.

arXiv: https://arxiv.org/abs/2612.06747

#VLA #robotics
```

</details>

---

### [AnyContrast: Representing Anything with General-Purpose Contrastive Supervision](https://arxiv.org/abs/2612.11604)

**Authors:** Xuanming Cui, Shlok Kumar Mishra, Wentao Bao, Aashu Singh, Zihao Wang et al. (9 authors)

**Published:** 2026-12-07 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.11604) | [PDF](https://arxiv.org/pdf/2612.11604)

<details>
<summary>Abstract</summary>

Recent Universal Multimodal Embedding (UME) models have extended representation learning to diverse, instruction-following retrieval tasks. However, existing models still behave like specialists: they rely on a fixed instruction per task and perform well on certain benchmarks and instructions while lagging on others. We introduce AnyContrast, a general-purpose Mixture-of-Experts (MoE) embedder that, following the instruction of each task, unifies bi-encoder retrieval and Jev-style decision making (choosing among options listed in the prompt). Since tasks vary widely in label structure and in-b...

</details>

<details>
<summary>Share</summary>

```
AnyContrast: Representing Anything with General-Purpose Contrastive Supervision

Recent Universal Multimodal Embedding (UME) models have extended representation learning to diverse, instruction-following retrieval tasks.

arXiv: https://arxiv.org/abs/2612.11604

#VLA #robotics
```

</details>

---

### [CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs](https://arxiv.org/abs/2612.13899)

**Authors:** Zijian Zhang, Zhen Zeng, Zhongshu Gu, Sandeep Pisharody

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.AI, cs.CR | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.13899) | [PDF](https://arxiv.org/pdf/2612.13899)

<details>
<summary>Abstract</summary>

Coding agents can now program robots by iteratively developing code in simulation and delivering a standalone program that runs without the agent in the loop. However, this emerging programming paradigm introduces a new security risk: attacks against a temporary software-development agent can produce persistent, safety-critical defects in autonomous physical systems, even when the generated programs complete their assigned tasks. Such defects can arise from tampered information encountered during development. Alternatively, discrepancies between development and adversarial deployment environme...

</details>

<details>
<summary>Share</summary>

```
CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs

Coding agents can now program robots by iteratively developing code in simulation and delivering a standalone program that runs without the agent in the loop.

arXiv: https://arxiv.org/abs/2612.13899

#VLA #robotics
```

</details>

---

### [Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations](https://arxiv.org/abs/2612.13810)

**Authors:** Weijie Zhou, Yuyang Zhang, Zibo Zhang, Chengwei Zhu, Yufei Huang et al. (21 authors)

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.13810) | [PDF](https://arxiv.org/pdf/2612.13810)

<details>
<summary>Abstract</summary>

Autonomous robots operating continuously in open environments must organize behavior around extrinsic and intrinsic goals, deciding when to act, wait, or re-plan. This requires an uninterrupted perception-action loop balancing cognitive capability, responsiveness, and compute cost, avoiding per-step deliberation and fixed schedules that waste idle calls or miss critical events. We present Hy-Embodied-Apexio-1.0, a stratified embodied architecture decoupling an on-demand cognition tier from an always-on perception-action (PerAction) core via top-down delegation and bottom-up escalation. Cogniti...

</details>

<details>
<summary>Share</summary>

```
Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations

Autonomous robots operating continuously in open environments must organize behavior around extrinsic and intrinsic goals, deciding when to act, wait, or re-plan.

arXiv: https://arxiv.org/abs/2612.13810

#VLA #robotics
```

</details>

---

### [Ranking Is Not Deciding: Anytime Regret Guarantees for Robot Policy Deployment](https://arxiv.org/abs/2612.13815)

**Authors:** Hamed Khosravi, Ville Kuosmanen, Felix Widmaier, Xiaoming Huo

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.13815) | [PDF](https://arxiv.org/pdf/2612.13815)

<details>
<summary>Abstract</summary>

A robotics team may have several trained policies for the same task but needs to choose one to deploy. Each policy controls the robot's actions, and choosing a poor one can lead to repeated failures. To compare them, the team can run each policy on a real robot, but these trials require robot and operator time. With limited trials, one policy may appear best even when another performs better. This raises a practical question: is there enough evidence to deploy the current choice, or should we spend more time testing? Simulation-based evaluation offers inexpensive policy estimates, but real-rob...

</details>

<details>
<summary>Share</summary>

```
Ranking Is Not Deciding: Anytime Regret Guarantees for Robot Policy Deployment

A robotics team may have several trained policies for the same task but needs to choose one to deploy.

arXiv: https://arxiv.org/abs/2612.13815

#VLA #robotics
```

</details>

---

### [RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2612.12668)

**Authors:** Deshu Chen, Yuchen Liu, Xigui Li, Chao Qu, Yuan Qi

**Published:** 2026-12-08 | **Categories:** cs.RO, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.12668) | [PDF](https://arxiv.org/pdf/2612.12668)

<details>
<summary>Abstract</summary>

Long-horizon manipulation requires acting on information that is no longer visible in the current observation. We study episodic memory for hierarchical vision-language-action policies, in which a high-level model retains keyframes and retrieves them for later decisions. Prior systems organize memory as a flat buffer and use task-agnostic heuristics to decide what to store, without considering whether a frame will later be useful. We present RAEM (Retrieval-Aware Episodic Memory), built on two ideas. First, keyframe images remain the primary episodic evidence, while policy-generated labels and...

</details>

<details>
<summary>Share</summary>

```
RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation

Long-horizon manipulation requires acting on information that is no longer visible in the current observation.

arXiv: https://arxiv.org/abs/2612.12668

#VLA #robotics
```

</details>

---

### [HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks](https://arxiv.org/abs/2612.11989)

**Authors:** Erxin Guo, Jiaxu Kang, Yucheng Huang, Jiangbo Pei, Feifan Wen et al. (29 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.11989) | [PDF](https://arxiv.org/pdf/2612.11989)

<details>
<summary>Abstract</summary>

Despite significant advances in humanoid locomotion and manipulation, existing benchmarks primarily evaluate individual skills or their sequential compositions, overlooking the demands of whole-body coordination over long horizons. Hand dexterity and tactile perception, both central to human manipulation, also remain underrepresented. To address this gap, we introduce HumanoidDojo, a comprehensive humanoid loco-manipulation benchmark with tasks designed directly from practical workflows to preserve their inherent dependencies and physical constraints. HumanoidDojo consists of four evaluation s...

</details>

<details>
<summary>Share</summary>

```
HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks

Despite significant advances in humanoid locomotion and manipulation, existing benchmarks primarily evaluate individual skills or their sequential compositions, overlooking the demands of whole-body coordination over...

arXiv: https://arxiv.org/abs/2612.11989

#VLA #robotics
```

</details>

---

### [OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940)

**Authors:** Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li et al. (8 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.10940) | [PDF](https://arxiv.org/pdf/2612.10940)

<details>
<summary>Abstract</summary>

Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-aware spatial reasoning. This paper proposes OneExo, a real-to-sim-to-real framework that enables scalable humanoid whole-body trajectory synthesis and body-anchored exocentric representation learning through a shared digital twin, using onl...

</details>

<details>
<summary>Share</summary>

```
OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination

Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of high-quality robot interaction data and limited onboard observations.

arXiv: https://arxiv.org/abs/2612.10940

#VLA #robotics
```

</details>

---

### [TempoLAM: Stable Event Content and Adaptive Temporal Alignment for Long-Horizon Manipulation](https://arxiv.org/abs/2612.07906)

**Authors:** Ziheng Xu, Huaidong Zhang

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.07906) | [PDF](https://arxiv.org/pdf/2612.07906)

<details>
<summary>Abstract</summary>

Long-horizon robotic manipulation requires consistent event intent across action chunks and control that responds to changes in execution tempo. Semantic events and action chunks operate at different timescales: one event can span multiple chunks, while the response to recent commands varies with interaction state. We introduce TempoLAM, an event-guided manipulation framework that combines stable event content with adaptive temporal conditioning. A causal Event Content Encoder (ECE) uses current observations, the instruction, and past-event memory to encode and hold the active event. A learned...

</details>

<details>
<summary>Share</summary>

```
TempoLAM: Stable Event Content and Adaptive Temporal Alignment for Long-Horizon Manipulation

Long-horizon robotic manipulation requires consistent event intent across action chunks and control that responds to changes in execution tempo.

arXiv: https://arxiv.org/abs/2612.07906

#VLA #robotics
```

</details>

---

### [Locking and Unlocking Modules: Contextual Inference From Motor Learning for Adaptive Agents](https://arxiv.org/abs/2612.14069)

**Authors:** Tianyu Wang, Xi Vincent Wang, Lihui Wang

**Published:** 2026-12-08 | **Categories:** cs.AI, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.14069) | [PDF](https://arxiv.org/pdf/2612.14069)

<details>
<summary>Abstract</summary>

Agents combining modules such as perception, dynamics and control must adapt without overwriting accurate ones, even when shared errors mix their effects. Motor learning credits errors to their source, recalls contexts and keeps accurate models locked. In factored contextual inference (FCI), each module keeps a sticky Chinese-restaurant-process context memory, and a joint posterior over changed modules unlocks them from a protected base for gated online correction (FCI-F). We characterise when shared channels separate module changes and show that composing exactly known stored contexts is iden...

</details>

<details>
<summary>Share</summary>

```
Locking and Unlocking Modules: Contextual Inference From Motor Learning for Adaptive Agents

Agents combining modules such as perception, dynamics and control must adapt without overwriting accurate ones, even when shared errors mix their effects.

arXiv: https://arxiv.org/abs/2612.14069

#VLA #robotics
```

</details>

---

### [Online Conformal Shielding: Safe Adaptation under Coupled Distribution Shifts](https://arxiv.org/abs/2612.10763)

**Authors:** Jaewan Choi, Yoonjae Jung, Minjae Lee, Sangdon Park

**Published:** 2026-12-07 | **Categories:** cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.10763) | [PDF](https://arxiv.org/pdf/2612.10763)

<details>
<summary>Abstract</summary>

Safe online adaptation requires balancing useful exploration with execution-time risk control. We identify two challenges: a safety-exploration imbalance between overly conservative and overly permissive control, and safety staleness, where risk control becomes outdated under coupled exogenous environment shifts and endogenous policy/scorer updates. We propose Online Conformal Shielding (OCS), a pre-execution safety framework for online adaptation. OCS selectively executes proposed actions or intervenes, updating its threshold from partial safety feedback while the task policy and scorer conti...

</details>

<details>
<summary>Share</summary>

```
Online Conformal Shielding: Safe Adaptation under Coupled Distribution Shifts

Safe online adaptation requires balancing useful exploration with execution-time risk control.

arXiv: https://arxiv.org/abs/2612.10763

#VLA #robotics
```

</details>

---
