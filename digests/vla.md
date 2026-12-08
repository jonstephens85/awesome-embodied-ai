# Vision-Language-Action Models

Papers on VLAs and vision-language-action architectures for robotics.

**Last updated:** 2026-12-08 07:20 UTC

**Papers shown:** 153 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [KPE-AC: Kinetic Path Energy for Adaptive Chunking in Vision-Language-Action Models](https://arxiv.org/abs/2612.10401)

**Authors:** Junhyuk Lee, Mangyu Kong, Sekwon Oh, Euntai Kim

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; posted in last 2 days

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

### [Behavior-Aligned Embodied Visual Restoration for Vision-Language-Action Models in Smoke-Obscured Environments](https://arxiv.org/abs/2612.10315)

**Authors:** Qianfeng Yang, Xiang Chen, Jinhui Tang, Shuqiang Jiang, Jinshan Pan et al. (6 authors)

**Published:** 2026-12-07 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; code repo; posted in last 2 days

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

### [RoboShadow: Benchmarking Bimanual Manipulation Policies in the Simulated Shadow of a Real Workbench](https://arxiv.org/abs/2612.09980)

**Authors:** Jia-Peng Zhang, Kui Huang, Kejin Wang, Dong Han, Geng-Chen Cao et al. (11 authors)

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; project page; posted in last 2 days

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

**Published:** 2026-12-04 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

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

### [Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models](https://arxiv.org/abs/2612.05733)

**Authors:** Simon Sukup, Albert Wilcox, Giuliano Albanese, Carl Brander, Isar Meijer et al. (8 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05733) | [PDF](https://arxiv.org/pdf/2612.05733) | [Project Page](https://adaptive-vla-reasoning.github.io/)

<details>
<summary>Abstract</summary>

Robot chain-of-thought (CoT) reasoning can improve the performance and generalization of Vision-Language-Action (VLA) policies by generating intermediate reasoning before predicting actions. However, embodied CoT policies typically produce long, structured reasoning traces at every control step, substantially increasing inference latency even when many reasoning primitives are not relevant to the current state. To this end, we propose a novel offline approach for adaptive embodied reasoning that teaches a VLA when to reason, what to reason about and how much reasoning to generate at each contr...

</details>

<details>
<summary>Share</summary>

```
Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models

Robot chain-of-thought (CoT) reasoning can improve the performance and generalization of Vision-Language-Action (VLA) policies by generating intermediate reasoning before predicting actions.

arXiv: https://arxiv.org/abs/2612.05733
Project page: https://adaptive-vla-reasoning.github.io/

#VLA #robotics
```

</details>

---

### [SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models](https://arxiv.org/abs/2612.03522)

**Authors:** Lufang Chiang, Yu-Cheng Lin, Kang-Shuo Li, Chi-Pin Huang, Fu-En Yang et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.AI, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03522) | [PDF](https://arxiv.org/pdf/2612.03522) | [Project Page](https://lexvvcy.github.io/SnapAct/)

<details>
<summary>Abstract</summary>

Long-horizon memory-dependent manipulation requires Vision-Language-Action (VLA) models to remember past observations and executed actions. While existing methods attach a memory module to maintain visual history, adding more frames to their memory state increases computation and storage overhead without necessarily improving performance, and visual history alone does not record what the robot has done. In this paper, we propose SnapAct, an efficient VLA memory framework that achieves a lightweight and informative memory via visual-action tokens. SnapAct takes a snapshot as a visual anchor at...

</details>

<details>
<summary>Share</summary>

```
SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models

Long-horizon memory-dependent manipulation requires Vision-Language-Action (VLA) models to remember past observations and executed actions.

arXiv: https://arxiv.org/abs/2612.03522
Project page: https://lexvvcy.github.io/SnapAct/

#VLA #robotics
```

</details>

---

### [Scaling Gain Estimator: Learning to Allocate Test-Time Compute Dynamically for Vision-Language-Action Models](https://arxiv.org/abs/2612.02941)

**Authors:** Yangchenchen Jin, Yuning Han, Yudong Liu, Yunze Man, Lin Duan et al. (8 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.02941) | [PDF](https://arxiv.org/pdf/2612.02941) | [Project Page](https://yangchenchen-jin.github.io/SGE-page/)

<details>
<summary>Abstract</summary>

Test-time scaling (TTS) improves the performance of vision-language-action (VLA) models by sampling multiple candidate actions and selecting the best one at each action step. However, applying TTS at every step introduces substantial computational overhead from both candidate generation and selection, significantly increasing task completion time. We observe that the effectiveness of TTS varies substantially between action steps, and applying TTS at certain steps can even reduce task success rates. Motivated by this observation, we propose the Scaling Gain Estimator (SGE), which learns "when t...

</details>

<details>
<summary>Share</summary>

```
Scaling Gain Estimator: Learning to Allocate Test-Time Compute Dynamically for Vision-Language-Action Models

Test-time scaling (TTS) improves the performance of vision-language-action (VLA) models by sampling multiple candidate actions and selecting the best one at each action step.

arXiv: https://arxiv.org/abs/2612.02941
Project page: https://yangchenchen-jin.github.io/SGE-page/

#VLA #robotics
```

</details>

---

### [Not Where You Think: Which Steps Matter to Robot Policies](https://arxiv.org/abs/2612.03212)

**Authors:** Haoyun Yang, Ziheng Huang, Ruixi Zhou, Junhao Wu, Xueyang Zhou et al. (7 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03212) | [PDF](https://arxiv.org/pdf/2612.03212) | [Project Page](https://not-where-you-think.github.io/) | [Code](https://github.com/FlowerNeverFade/Not-Where-You-Think)

<details>
<summary>Abstract</summary>

A common assumption in robot learning is that the steps that matter are the contact events, such as grasping an object and releasing it. We test it for closed-loop vision-language-action models and world action models with two measures at each phase of an episode. Breaking measures what an error costs: two branches from the same saved simulator state differ only by a brief horizontal push of the hand. Fixing measures what a correction can recover: a residual policy trained with reinforcement learning may act only inside one short window. The assumption does not hold. A push costs the most duri...

</details>

<details>
<summary>Share</summary>

```
Not Where You Think: Which Steps Matter to Robot Policies

A common assumption in robot learning is that the steps that matter are the contact events, such as grasping an object and releasing it.

arXiv: https://arxiv.org/abs/2612.03212
Project page: https://not-where-you-think.github.io/
Code: https://github.com/FlowerNeverFade/Not-Where-You-Think

#VLA #robotics
```

</details>

---

### [ProLA: Proprioception-Aware Low-Rank Adaptation for Vision-Language-Action Models](https://arxiv.org/abs/2612.01526)

**Authors:** Josep Marques, Aecheon Jung, Woohyeok Bang, Soyun Choi, Seunggyu Kim et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01526) | [PDF](https://arxiv.org/pdf/2612.01526) | [Project Page](https://aim-skku.github.io/ProLA/)

<details>
<summary>Abstract</summary>

Effective adaptation of Vision-Language-Action (VLA) models depends on how well adapters exploit each input modality. Vision and language describe the scene and the goal, whereas proprioception captures the robot's current physical configuration. Existing methods improve adaptation capacity and multimodal processing but pay little attention to how the modalities differ in dimensionality and scale. Our analysis shows that existing adapters barely use proprioception, which accounts for less than 5% of their output. Yet precise skills such as pushing or grasping small objects depend on the robot'...

</details>

<details>
<summary>Share</summary>

```
ProLA: Proprioception-Aware Low-Rank Adaptation for Vision-Language-Action Models

Effective adaptation of Vision-Language-Action (VLA) models depends on how well adapters exploit each input modality.

arXiv: https://arxiv.org/abs/2612.01526
Project page: https://aim-skku.github.io/ProLA/

#VLA #robotics
```

</details>

---

### [PONIX: Pseudo-Task-Free Continual Adaptation of Vision-Language-Action Models](https://arxiv.org/abs/2612.01467)

**Authors:** Minseok Kim, Sangdon Park

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01467) | [PDF](https://arxiv.org/pdf/2612.01467) | [Project Page](https://bigmbigk.github.io/ponix)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models must continually adapt to new tasks while preserving previously learned capabilities. Robotic demonstrations are typically collected in a task-directed manner, grouping demonstrations of the same task, but maintaining globally consistent task identities imposes an additional coordination burden. Motivated by this collection structure, we formulate pseudo-task-free continual learning (PTFCL), where the stream retains within-batch task homogeneity and temporal persistence while task identities and boundary signals are withheld. We introduce PONIX (Pseudo-task-...

</details>

<details>
<summary>Share</summary>

```
PONIX: Pseudo-Task-Free Continual Adaptation of Vision-Language-Action Models

Vision-language-action (VLA) models must continually adapt to new tasks while preserving previously learned capabilities.

arXiv: https://arxiv.org/abs/2612.01467
Project page: https://bigmbigk.github.io/ponix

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

### [S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models](https://arxiv.org/abs/2612.06133)

**Authors:** Jiahang Bai, Leyang Wang, Zixuan Huang, Wenxuan Guo, Xutao Sun et al. (10 authors)

**Published:** 2026-12-03 | **Categories:** cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06133) | [PDF](https://arxiv.org/pdf/2612.06133) | [Project Page](https://jiahangbai.github.io/S2Mem/)

<details>
<summary>Abstract</summary>

Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1) decisive visual cues are fleeting during execution, and (2) most demonstrated actions are predictable from the current view alone, causing standard action fine-tuning to erode historical readout and action reliance. To tackle this dual-sparsity challenge, we propose S$^2$Mem, a memory framework that enables VLA policies to retain, interpret, and actively act upon past visual evidence. Specifically, S$^2$Mem addresses this...

</details>

<details>
<summary>Share</summary>

```
S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models

Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1) decisive visual cues are fleeting during ex...

arXiv: https://arxiv.org/abs/2612.06133
Project page: https://jiahangbai.github.io/S2Mem/

#VLA #robotics
```

</details>

---

### [From Hesitation to Decision: Guiding Robotic Actions through Introspective Attention Dynamics](https://arxiv.org/abs/2612.11385)

**Authors:** Yanzhuo Fu, Yilin Gao, Xinyi Liu, Shiyi Mu, Shugong Xu

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; posted in last 2 days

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

### [When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT](https://arxiv.org/abs/2612.05650)

**Authors:** Aniello Raffaele Patrone

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05650) | [PDF](https://arxiv.org/pdf/2612.05650) | [Code](https://github.com/nellopai/pusht-vla)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks. We ask what a small pretrained VLA is worth on a single narrow task with a consumer GPU. We compare SmolVLA (450M parameters) with Diffusion Policy trained from scratch on PushT, using 100 evaluation episodes on fixed start positions, three training seeds for every headline configuration and paired significance tests. The answer depends on what is held equal and on how each method is configured. At equal...

</details>

<details>
<summary>Share</summary>

```
When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT

Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks.

arXiv: https://arxiv.org/abs/2612.05650
Code: https://github.com/nellopai/pusht-vla

#VLA #robotics
```

</details>

---

### [Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies](https://arxiv.org/abs/2612.05317)

**Authors:** Jianheng Hu, Yunpeng Zhang, Dongfang Xu, Dalong Du, Shuai Shen et al. (6 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05317) | [PDF](https://arxiv.org/pdf/2612.05317) | [Code](https://github.com/dreamkeeperhu/Pass-Critic)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) policies usually execute whatever a single decode proposes, so one out-of-phase action chunk can sink a long-horizon episode. Test-time selection over sampled candidate chunks offers a promising way to address this issue. However, most existing selectors compress every judgment into a single scalar score, making it difficult to determine whether a candidate should be delayed, skipped, or resampled. Moreover, judgments are discarded after use, so the same mistake may recur at the same stage in subsequent episodes. To overcome these limitations, we propose a closed-l...

</details>

<details>
<summary>Share</summary>

```
Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies

Vision-Language-Action (VLA) policies usually execute whatever a single decode proposes, so one out-of-phase action chunk can sink a long-horizon episode.

arXiv: https://arxiv.org/abs/2612.05317
Code: https://github.com/dreamkeeperhu/Pass-Critic

#VLA #robotics
```

</details>

---

### [PAT: A Local Physical Agent That Teaches Its Own VLA](https://arxiv.org/abs/2612.04896)

**Authors:** Juyi Lin, Siyuan Ma, Yu Qi, Jingwu Luo, Xiaomeng Yang et al. (9 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.CL | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04896) | [PDF](https://arxiv.org/pdf/2612.04896) | [Project Page](https://lukelin-web.github.io/pat-website/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models follow language commands across many scenes, yet struggle with vague or knowledge-intensive instructions, multi-step tasks and recovery. A vision-language orchestrator that hands a VLA one subgoal at a time can follow such instructions, but the VLA is trained without it, and naively fine-tuning the VLA often lowers overall system success. We present PAT, a local physical agent that trains its VLA inside this hierarchy. Specifically, executor self-bootstrapping teaches the VLA to carry out the orchestrator's subgoals, and orchestrator distillation trains a lo...

</details>

<details>
<summary>Share</summary>

```
PAT: A Local Physical Agent That Teaches Its Own VLA

Vision-language-action (VLA) models follow language commands across many scenes, yet struggle with vague or knowledge-intensive instructions, multi-step tasks and recovery.

arXiv: https://arxiv.org/abs/2612.04896
Project page: https://lukelin-web.github.io/pat-website/

#VLA #robotics
```

</details>

---

### [LATCH-VLA: Binding Historical Events to Closed-Loop Robot Actions](https://arxiv.org/abs/2612.01416)

**Authors:** Yi An, Ziling Zhang, Pengfei Weng, Yujia Sun, Qing Gao et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01416) | [PDF](https://arxiv.org/pdf/2612.01416) | [Code](https://github.com/chelseaalex/LATCH-VLA)

<details>
<summary>Abstract</summary>

Memory-dependent manipulation requires both identifying what happened in a video and using that event to constrain subsequent actions. A video-memory policy may overlook the decisive interaction or act on the wrong object after recognizing it. We introduce LATCH-VLA, a closed-loop vision-language-action framework that connects structured historical evidence to object-specific action conditions. A frozen VideoJev model scores event hypotheses, while visual tracking and event-origin checks ground the evidence in current object identities. Dual-stream goal tokens and target-contrastive learning m...

</details>

<details>
<summary>Share</summary>

```
LATCH-VLA: Binding Historical Events to Closed-Loop Robot Actions

Memory-dependent manipulation requires both identifying what happened in a video and using that event to constrain subsequent actions.

arXiv: https://arxiv.org/abs/2612.01416
Code: https://github.com/chelseaalex/LATCH-VLA

#VLA #robotics
```

</details>

---

### [CUE-VLA: Adaptive Reuse and Grounded Refinement for Efficient and Reliable Manipulation](https://arxiv.org/abs/2612.01383)

**Authors:** Yi An, Ziling Zhang, Zijue He, Jingtang Zhou, Yujia Sun et al. (7 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01383) | [PDF](https://arxiv.org/pdf/2612.01383) | [Code](https://github.com/chelseaalex/CUEVLA)

<details>
<summary>Abstract</summary>

Compact vision-language-action (VLA) policies reduce the cost of a query, but efficient manipulation also requires predictions that remain useful between queries and respond to the intended object. We present CUE-VLA, a lightweight framework that couples adaptive query reuse with grounded refinement of a frozen policy. Explicit target-reference binding, geometry-structured latent plans, and short execution history guide bounded action corrections learned from action losses. A skipped-query curriculum supervises the commands produced by dense and sparse temporal ensembling, rather than only ind...

</details>

<details>
<summary>Share</summary>

```
CUE-VLA: Adaptive Reuse and Grounded Refinement for Efficient and Reliable Manipulation

Compact vision-language-action (VLA) policies reduce the cost of a query, but efficient manipulation also requires predictions that remain useful between queries and respond to the intended object.

arXiv: https://arxiv.org/abs/2612.01383
Code: https://github.com/chelseaalex/CUEVLA

#VLA #robotics
```

</details>

---

### [Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA](https://arxiv.org/abs/2612.04922)

**Authors:** Canyu Chen, Yuguang Yang, Jianing Pang, Zhewen Tan, Cheng Chi et al. (12 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04922) | [PDF](https://arxiv.org/pdf/2612.04922) | [Project Page](https://mashiroln.github.io/coarse2refine/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning. While explicit test-time thinking has driven mainstream progress in Large Language Models (LLMs), how to effectively utilize reasoning in driving VLA remains unsettled. We revisit this gap through Coarse-to-Refine (C2R), a trajectory self-refinement framework for driving VLA that completes refinement in a single autoregressive pass. C2R first predicts a coarse trajectory, performs explicit reasoning over it, and then generates a refined trajectory autoregressively. We show that...

</details>

<details>
<summary>Share</summary>

```
Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA

Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning.

arXiv: https://arxiv.org/abs/2612.04922
Project page: https://mashiroln.github.io/coarse2refine/

#VLA #robotics
```

</details>

---

### [PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA](https://arxiv.org/abs/2612.01586)

**Authors:** Kailing Li, Ruoxuan Zhang, Zheyuan Zhou, Liang Du, Yuqian Fu et al. (10 authors)

**Published:** 2026-12-01 | **Categories:** cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01586) | [PDF](https://arxiv.org/pdf/2612.01586) | [Project Page](https://teacher-tom.github.io/prism/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) agents in 3D games need to retain past cues and track task progress, yet processing long visual histories increases latency and hinders real-time control. Existing approaches struggle to preserve this history in compact representations that can be updated continuously. Inspired by human memory's selective retention and forgetting across timescales, we present PRISM (Persistent Recursive Implicit Stream Memory), a memory-augmented VLA framework for real-time game control. Its Recursive Memory-Former (ReMe-Former) uses task instructions and stored memory to encode ob...

</details>

<details>
<summary>Share</summary>

```
PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA

Vision-language-action (VLA) agents in 3D games need to retain past cues and track task progress, yet processing long visual histories increases latency and hinders real-time control.

arXiv: https://arxiv.org/abs/2612.01586
Project page: https://teacher-tom.github.io/prism/

#VLA #robotics
```

</details>

---

### [AnyWM: One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion](https://arxiv.org/abs/2612.11135)

**Authors:** Chongkei Chang, Zhidong Deng

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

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

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Authors:** Zhuolun Zhong, Yaolin Wang, Fengyuan Zuo, Minquan Zhang, Runchen Lin et al. (7 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.06802) | [PDF](https://arxiv.org/pdf/2612.06802)

<details>
<summary>Abstract</summary>

Flow-matching Vision-Language-Action (VLA) models largely address 3D grounding, fast denoising, and execution cadence in isolation: external 3D modules add latency and complicate short post-training, while few-step denoising hits a Vision-Language Model (VLM) prefill bottleneck under fixed horizons. We propose GRACE-VLA, a unified geometric guidance framework in which a single observation-only 20-step forward-kinematics anchor--learned in 3,000 frozen-VLM steps without depth encoders or flow distillation--jointly guides high-precision contact manipulation, few-step flow generation, and adaptiv...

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

### [Beyond Visual Saliency: Physical Consistency-Guided Token Compression for Robust Vision-Language-Action Models](https://arxiv.org/abs/2612.06518)

**Authors:** Jintao Cheng, Haozhe Wang, Weibin Li, Qiuchi Xiang, Yipu Zhang et al. (10 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.06518) | [PDF](https://arxiv.org/pdf/2612.06518)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have achieved remarkable success in embodied intelligence by enabling end-to-end robotic control from visual observations and language instructions. However, processing dense visual tokens with billion-parameter backbones incurs substantial inference latency, limiting real-time deployment on resource-constrained robots. Existing training-free token pruning methods, largely adapted from Vision-Language Models (VLMs), rely on visual saliency or text-image alignment to rank token importance. Such visual-centric strategies overlook whether retained observations...

</details>

<details>
<summary>Share</summary>

```
Beyond Visual Saliency: Physical Consistency-Guided Token Compression for Robust Vision-Language-Action Models

Vision-Language-Action (VLA) models have achieved remarkable success in embodied intelligence by enabling end-to-end robotic control from visual observations and language instructions.

arXiv: https://arxiv.org/abs/2612.06518

#VLA #robotics
```

</details>

---

### [$Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation](https://arxiv.org/abs/2612.06431)

**Authors:** Hongyi Jing, Jionghao Wang, Songlin Wei, Weiduo Yuan, Liang Heng et al. (15 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.06431) | [PDF](https://arxiv.org/pdf/2612.06431)

<details>
<summary>Abstract</summary>

Vision-language-action models predict action chunks efficiently but tend to blindly follow training trajectories when facing out-of-domain tasks. While world models generalize more robustly, their longer inference times hinder humanoid loco-manipulation, which demands real-time execution. Combining the best of both, we present $Ψ_{0.1}$, a hybrid humanoid foundation model with unprecedented steerability that enables up to five minutes of autonomous execution on long-horizon, whole-body loco-manipulation tasks. Specifically, we first train a predictor: a time-conditioned image world model that...

</details>

<details>
<summary>Share</summary>

```
$Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation

Vision-language-action models predict action chunks efficiently but tend to blindly follow training trajectories when facing out-of-domain tasks.

arXiv: https://arxiv.org/abs/2612.06431

#VLA #robotics
```

</details>

---

### [Introspective Features for Failure Prediction in Vision-Language-Action Models](https://arxiv.org/abs/2612.06308)

**Authors:** Ziyao Shangguan, Ann Song, Tesca Fitzgerald

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.06308) | [PDF](https://arxiv.org/pdf/2612.06308)

<details>
<summary>Abstract</summary>

Existing approaches for failure prediction in vision-language-action models (VLAs) rely on information derived from policy inputs, outputs, and latent representations. However, the predictive value of relationships among internal signals, such as attention weights, value vectors, and hidden states, and their evolution during execution remains underexplored. We hypothesize that these patterns can support early and accurate prediction of a VLA's eventual failure. To capture these patterns, we introduce WAIT features, a set of hypothesis-driven introspective features organized around four categor...

</details>

<details>
<summary>Share</summary>

```
Introspective Features for Failure Prediction in Vision-Language-Action Models

Existing approaches for failure prediction in vision-language-action models (VLAs) rely on information derived from policy inputs, outputs, and latent representations.

arXiv: https://arxiv.org/abs/2612.06308

#VLA #robotics
```

</details>

---

### [DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks](https://arxiv.org/abs/2612.06043)

**Authors:** Minghao Liu, Xueyi Zhang, Hrishika Bista, Kai Wang, Tianyi Wang et al. (8 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06043) | [PDF](https://arxiv.org/pdf/2612.06043) | [Project Page](https://demoprior2026.github.io/)

<details>
<summary>Abstract</summary>

We propose DemoPrior, a one-shot video-to-action approach that learns a vision-language-action (VLA) policy to imitate unseen manipulation tasks from a single demonstration video. Existing approaches either learn adaptation mechanisms whose generalization remains tied to the tasks and variations covered during training, or use a test-time demonstration mainly as a weak conditioning signal or trajectory initialization. We instead learn a transferable demo-to-action policy that generalizes to unseen tasks from a single demonstration. Our key insight is that a demonstration provides two complemen...

</details>

<details>
<summary>Share</summary>

```
DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks

We propose DemoPrior, a one-shot video-to-action approach that learns a vision-language-action (VLA) policy to imitate unseen manipulation tasks from a single demonstration video.

arXiv: https://arxiv.org/abs/2612.06043
Project page: https://demoprior2026.github.io/

#VLA #robotics
```

</details>

---

### [Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents](https://arxiv.org/abs/2612.05002)

**Authors:** Lei Ye, Xin Li, Annan Wang, Zunhan Wang, Lei Yang et al. (12 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05002) | [PDF](https://arxiv.org/pdf/2612.05002) | [Code](https://github.com/Harbara-Ai/ManipISA)

<details>
<summary>Abstract</summary>

Robot-use agents (RUAs) built on large language models (LLMs) now compete with vision-language-action (VLA) models and world action models (WAMs) on robot manipulation leaderboards. We ask how far agents can go when their advances depend entirely on frontier proprietary models, where it stops, and whether the token costs of repeated LLM calls are acceptable for practical deployment. Our system, ManipISA, provides agents with an interactive code-execution framework that enables competitive robotic manipulation with low-cost LLMs. Inspired by the layered abstraction of instruction set architectu...

</details>

<details>
<summary>Share</summary>

```
Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents

Robot-use agents (RUAs) built on large language models (LLMs) now compete with vision-language-action (VLA) models and world action models (WAMs) on robot manipulation leaderboards.

arXiv: https://arxiv.org/abs/2612.05002
Code: https://github.com/Harbara-Ai/ManipISA

#VLA #robotics
```

</details>

---

### [PACE: Progress Actively-internalized Conditioning Execution for Long-horizon Manipulation](https://arxiv.org/abs/2612.04051)

**Authors:** Fei Ni, Zhuo Chen, Xianze Yao, Zerui Chen, Changrui Chen et al. (9 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04051) | [PDF](https://arxiv.org/pdf/2612.04051) | [Project Page](https://PACE-embodied-robotics.github.io)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have made rapid progress in robotic manipulation, yet the policy acts with no sense of the pace at which its own execution unfolds, whether it is advancing, stalling, or has quietly gone wrong, especially for long-horizon tasks. Recent methods supply progress through external reward models or as an auxiliary prediction inside the policy, but the signal runs alongside action generation rather than actively shaping it. Moreover, progress is inherently tied to the terminal state, making estimation fragile when the policy lacks an internal awareness of where the...

</details>

<details>
<summary>Share</summary>

```
PACE: Progress Actively-internalized Conditioning Execution for Long-horizon Manipulation

Vision-language-action (VLA) models have made rapid progress in robotic manipulation, yet the policy acts with no sense of the pace at which its own execution unfolds, whether it is advancing, stalling, or has quietly...

arXiv: https://arxiv.org/abs/2612.04051
Project page: https://PACE-embodied-robotics.github.io

#VLA #robotics
```

</details>

---

### [Beyond Static Policies: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models](https://arxiv.org/abs/2612.03897)

**Authors:** Xuan Dong, Tianhao Niu, Zhe Han, Qingfu Zhu, Wanxiang Che

**Published:** 2026-12-02 (updated 2026-12-03) | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03897) | [PDF](https://arxiv.org/pdf/2612.03897)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models map visual observations and language instructions into executable robot actions. Recent progress has mainly strengthened the underlying policy through larger models, broader data, stronger pretraining, and more expressive action representations. However, reliable closed-loop deployment depends not only on the learned observation-to-action mapping, but also on how the policy is invoked, guided, evaluated, and updated as observations and feedback unfold. Existing VLA surveys largely focus on policy construction and optimization, leaving deployment-time mechani...

</details>

<details>
<summary>Share</summary>

```
Beyond Static Policies: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models

Vision-Language-Action (VLA) models map visual observations and language instructions into executable robot actions.

arXiv: https://arxiv.org/abs/2612.03897

#VLA #robotics
```

</details>

---

### [Noise-Space Safety Corrector for Vision-Language-Action Models](https://arxiv.org/abs/2612.03665)

**Authors:** Dohyun Kim, Kyungyoon Jung, Hyeongyu Kang, Taeyoung Yun, Jaewoo Lee et al. (9 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03665) | [PDF](https://arxiv.org/pdf/2612.03665)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have demonstrated strong generalization capabilities across diverse robotic manipulation tasks. However, physical deployment of these models requires satisfying safety constraints while retaining task performance. Existing approaches enforce safety by correcting actions during sampling or projecting them after generation. Although these approaches produce safe actions, they either ignore chunk level dependencies within action sequences or push actions away from the learned behavior of the pretrained policy, thereby degrading task performance. To address thes...

</details>

<details>
<summary>Share</summary>

```
Noise-Space Safety Corrector for Vision-Language-Action Models

Vision-Language-Action (VLA) models have demonstrated strong generalization capabilities across diverse robotic manipulation tasks.

arXiv: https://arxiv.org/abs/2612.03665

#VLA #robotics
```

</details>

---

### [LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning](https://arxiv.org/abs/2612.03534)

**Authors:** Ji Woong Kim, Ke Wang, Ajay Sridhar, Aneesh Muppidi, Marcel Torne et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03534) | [PDF](https://arxiv.org/pdf/2612.03534) | [Project Page](https://jwbkim.github.io/longcontextvla/)

<details>
<summary>Abstract</summary>

Many robot tasks require long-horizon memory, yet most vision-language-action (VLA) models condition only on current observations or a small set of past frames. We present LongContextVLA, a VLA model that reasons over hundreds of past images while maintaining real-time inference speed. Built on Qwen3.5-4B, LongContextVLA combines dense visual history with reasoning supervision that explicitly teaches the policy to interpret past events before generating actions. To reduce inference latency, we reuse cached visual features and model states, decode reasoning in parallel, and predict action token...

</details>

<details>
<summary>Share</summary>

```
LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning

Many robot tasks require long-horizon memory, yet most vision-language-action (VLA) models condition only on current observations or a small set of past frames.

arXiv: https://arxiv.org/abs/2612.03534
Project page: https://jwbkim.github.io/longcontextvla/

#VLA #robotics
```

</details>

---

### [AeroChrono: A Geometry-Guided Temporal Vision-Language-Action Model for Fine-Grained UAV Flight](https://arxiv.org/abs/2612.03337)

**Authors:** Kaibo Yang, Enze Zhu, Xuyang Li, Wenxiang Huo, Yongkang Zou et al. (10 authors)

**Published:** 2026-12-02 (updated 2026-12-03) | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03337) | [PDF](https://arxiv.org/pdf/2612.03337)

<details>
<summary>Abstract</summary>

Language-guided fine-grained UAV flight requires translating short instructions and egocentric observations into continuous, precise low-level flight actions. Vision-language-action (VLA) models offer an end-to-end framework by jointly modeling visual observations, language instructions, and control actions. Although each instruction typically describes a compact maneuver, its execution unfolds over time and across changing viewpoints, requiring the policy to jointly model temporal evolution and the cross-view geometry linking observations to the current scene. To this end, we propose AeroChro...

</details>

<details>
<summary>Share</summary>

```
AeroChrono: A Geometry-Guided Temporal Vision-Language-Action Model for Fine-Grained UAV Flight

Language-guided fine-grained UAV flight requires translating short instructions and egocentric observations into continuous, precise low-level flight actions.

arXiv: https://arxiv.org/abs/2612.03337

#VLA #robotics
```

</details>

---

### [Beyond Text Coordinates: A Dorsal Pathway for Vision-Language-Action Models](https://arxiv.org/abs/2612.03325)

**Authors:** Xiwen Chen, Zelin Li, Zhiruo Zhou, Chenwei Wang, Huiming Chen et al. (7 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03325) | [PDF](https://arxiv.org/pdf/2612.03325)

<details>
<summary>Abstract</summary>

Physical AI needs models that turn language into precise physical action. Yet embodied vision-language models and vision-language-action (VLA) models often express spatial grounding as autoregressive text coordinates, which must be generated number by number and parsed back into pixels, or as opaque action tokens, which hide the spatial rationale from inspection. We present a vision-language-action model built around a dorsal pathway that reads geometry directly from the hidden states of a frozen embodied vision-language backbone, which keeps the ventral role of recognizing and reasoning. Ligh...

</details>

<details>
<summary>Share</summary>

```
Beyond Text Coordinates: A Dorsal Pathway for Vision-Language-Action Models

Physical AI needs models that turn language into precise physical action.

arXiv: https://arxiv.org/abs/2612.03325

#VLA #robotics
```

</details>

---

### [Situated Learning: Grounding Actions in Task Context](https://arxiv.org/abs/2612.03264)

**Authors:** Guochen Xu, Xuyuan Li, Yushen Huang, Sixuan Zhao, Qingqian Tu et al. (9 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03264) | [PDF](https://arxiv.org/pdf/2612.03264) | [Project Page](https://guochen-xv.github.io/walle-demo/)

<details>
<summary>Abstract</summary>

Robot demonstrations encode actions together with the local goals, contact relations, and physical conditions that connect successive operations. Recovering this structure from continuous, multi-view recordings is difficult because decisive evidence is brief and demonstrations may follow different task paths. We introduce Situated Learning, a demonstration-driven framework that learns task structure to guide skill preparation and execution. From demonstrations without phase annotations, it constructs a Situation: a phase graph whose contracts link local goals and physical conditions to executi...

</details>

<details>
<summary>Share</summary>

```
Situated Learning: Grounding Actions in Task Context

Robot demonstrations encode actions together with the local goals, contact relations, and physical conditions that connect successive operations.

arXiv: https://arxiv.org/abs/2612.03264
Project page: https://guochen-xv.github.io/walle-demo/

#VLA #robotics
```

</details>

---

### [AUC-CoT: Action-Uncertainty-Conditioned Chain-of-Thought Reasoning for Vision-Language-Action Models](https://arxiv.org/abs/2612.03209)

**Authors:** Sehee Kweon, Wooyul Jung, Geunhee Kim, Donghwa Kang, Jiwon Mun et al. (9 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03209) | [PDF](https://arxiv.org/pdf/2612.03209)

<details>
<summary>Abstract</summary>

Recent work has explored augmenting Vision-Language-Action (VLA) models with Chain-of-Thought (CoT) reasoning to improve robotic manipulation by generating intermediate deliberative representations prior to action prediction. While CoT can improve task performance, it also introduces significant inference overhead and may even degrade performance in simple or unambiguous situations where direct action prediction is sufficient. This raises a practical question for closed-loop robot control: When is reasoning necessary before acting? To address this, we propose Action-Uncertainty-Conditioned Cha...

</details>

<details>
<summary>Share</summary>

```
AUC-CoT: Action-Uncertainty-Conditioned Chain-of-Thought Reasoning for Vision-Language-Action Models

Recent work has explored augmenting Vision-Language-Action (VLA) models with Chain-of-Thought (CoT) reasoning to improve robotic manipulation by generating intermediate deliberative representations prior to action pre...

arXiv: https://arxiv.org/abs/2612.03209

#VLA #robotics
```

</details>

---

### [Language-Guided Vision-Token Selection for Communication-Efficient Split Inference of Vision-Language-Action Models](https://arxiv.org/abs/2612.03186)

**Authors:** Takumi Majima, Takayuki Nishio

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.LG, cs.NI | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03186) | [PDF](https://arxiv.org/pdf/2612.03186)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models are too large to run continuously on a mobile robot, which makes split inference attractive: the robot keeps the vision encoder and offloads the large language model (LLM) and action head to an edge server. In this split, the vision tokens produced on the robot must be transmitted at every inference, and this traffic hinders split inference. This paper addresses this problem by selecting, before transmission, only the vision tokens relevant to the language instruction the robot already holds, without additional training of the policy. The instruction names t...

</details>

<details>
<summary>Share</summary>

```
Language-Guided Vision-Token Selection for Communication-Efficient Split Inference of Vision-Language-Action Models

Vision-Language-Action (VLA) models are too large to run continuously on a mobile robot, which makes split inference attractive: the robot keeps the vision encoder and offloads the large language model (LLM) and actio...

arXiv: https://arxiv.org/abs/2612.03186

#VLA #robotics
```

</details>

---

### [AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment](https://arxiv.org/abs/2612.03001)

**Authors:** Peng Xu, Chengcheng Wang, Linbo Wang, Xiaoheng Deng, Shaohua Wan

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03001) | [PDF](https://arxiv.org/pdf/2612.03001) | [Code](https://github.com/XuPeng23/AeroVLA)

<details>
<summary>Abstract</summary>

Vision-language navigation for unmanned aerial vehicles requires visual interpretation and continuous control in three-dimensional environments. Existing hierarchical approaches often rely on dense oracle guidance or auxiliary object detectors, limiting navigation autonomy and potentially creating semantic gaps between multimodal perception and action. To address these limitations, we propose AeroVLA, a minimalist end-to-end vision-language-action framework. First, we introduce a dual-view perception strategy that reduces visual redundancy while preserving cues for forward navigation and preci...

</details>

<details>
<summary>Share</summary>

```
AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment

Vision-language navigation for unmanned aerial vehicles requires visual interpretation and continuous control in three-dimensional environments.

arXiv: https://arxiv.org/abs/2612.03001
Code: https://github.com/XuPeng23/AeroVLA

#VLA #robotics
```

</details>

---

### [Can the General Public Teach Robots Using Vision-Language-Action Models? A Study on the Utility of VLAs and Data Collection Interfaces for Diverse User Populations](https://arxiv.org/abs/2612.02385)

**Authors:** Weiwei Gu, Prabin Kumar Rath, Prabhath Adireddi, Kartikay Milind Pangaonkar, Anmol Gupta et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.02385) | [PDF](https://arxiv.org/pdf/2612.02385)

<details>
<summary>Abstract</summary>

Recent vision-language-action (VLA) models have shown promising capabilities for learning general-purpose robotic behaviors from large-scale expert demonstrations and few-shot fine-tuning. However, little is studied about how effectively the general population can control and teach novel skills to robots using these general-purpose VLA models. We investigate these questions with a state-of-the-art VLA, and two widely used robot demonstration interfaces -- GELLO and a VR headset, through two separate within-subjects experiments targeting younger (YAs) (N=24) and older adults (OAs) (N=12). We fi...

</details>

<details>
<summary>Share</summary>

```
Can the General Public Teach Robots Using Vision-Language-Action Models? A Study on the Utility of VLAs and Data Collection Interfaces for Diverse User Populations

Recent vision-language-action (VLA) models have shown promising capabilities for learning general-purpose robotic behaviors from large-scale expert demonstrations and few-shot fine-tuning.

arXiv: https://arxiv.org/abs/2612.02385

#VLA #robotics
```

</details>

---

### [Steering Policies with Emergent Registers](https://arxiv.org/abs/2612.01958)

**Authors:** Bahri Batuhan Bilecen, Korrawe Karunratanakul, Vasileios Choutas, Thabo Beeler, Bernt Schiele et al. (7 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01958) | [PDF](https://arxiv.org/pdf/2612.01958) | [Project Page](https://three-bee.github.io/registeer_website)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies acquire rich manipulation skills, yet deployment may require using these skills in ways not seen during training, such as manipulating new objects, correcting an ongoing reach, or avoiding a designated region. Test-time steering can provide guidance to the policy for these issues without retraining. Prior steering methods largely modify the action-generation process, such as its latent noise or flow dynamics. We instead ask whether steering can act through visual representations within the VLM backbone. Across multiple VLAs, we find that action tokens conc...

</details>

<details>
<summary>Share</summary>

```
Steering Policies with Emergent Registers

Vision-language-action (VLA) policies acquire rich manipulation skills, yet deployment may require using these skills in ways not seen during training, such as manipulating new objects, correcting an ongoing reach, or...

arXiv: https://arxiv.org/abs/2612.01958
Project page: https://three-bee.github.io/registeer_website

#VLA #robotics
```

</details>

---

### [Consecutive Action Chunks Generation for Vision-Language-Action Models](https://arxiv.org/abs/2612.01298)

**Authors:** Xiaojie Zhang, Qichen Tan, Jinghao Zhou, Pengfei Zhang, Ziyi Liu et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.01298) | [PDF](https://arxiv.org/pdf/2612.01298)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models widely adopt action chunking to capture temporal dependencies in action sequences. However, continuity within individual action chunks does not guarantee continuity between successive chunks. Conditioned on the same multimodal context, the action expert can generate different action chunks. At successive replanning steps, resampling may produce action chunks that are incompatible with the ongoing motion, introducing abrupt transitions at chunk boundaries and potentially leading to task failure. To address this issue, we introduce an Attention-based Dispersio...

</details>

<details>
<summary>Share</summary>

```
Consecutive Action Chunks Generation for Vision-Language-Action Models

Vision-language-action (VLA) models widely adopt action chunking to capture temporal dependencies in action sequences.

arXiv: https://arxiv.org/abs/2612.01298

#VLA #robotics
```

</details>

---

### [When Attribute Cues Bypass Prohibitions: Evaluating Constraint Adherence in Vision-Language-Action Models](https://arxiv.org/abs/2612.01192)

**Authors:** Yafei Ou, Songxiao Yang, Pengyu Dai, Haolin Wang, Zhipeng Deng et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.01192) | [PDF](https://arxiv.org/pdf/2612.01192)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models operating around protected objects must respect object-specific manipulation prohibitions. This study examines whether such prohibitions can nevertheless be bypassed by requests that name a permitted target but describe it with the restricted object's visible attributes, never naming the restricted object. BypassBench is a controlled simulation benchmark with 1,248 scene groups. It varies descriptions, permission conditions, and attribute ownership within matched scenes, and evaluates 12 VLAs and their adapted and safeguarded variants by selecting objects ea...

</details>

<details>
<summary>Share</summary>

```
When Attribute Cues Bypass Prohibitions: Evaluating Constraint Adherence in Vision-Language-Action Models

Vision-language-action (VLA) models operating around protected objects must respect object-specific manipulation prohibitions.

arXiv: https://arxiv.org/abs/2612.01192

#VLA #robotics
```

</details>

---

### [Regularized Online Residual RL for High-Dimensional Action Chunks](https://arxiv.org/abs/2612.01035)

**Authors:** Minsung Yoon, Yonghoon Dong, Seonil Son, Seongmin Lee, Jeongwon Pyo et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01035) | [PDF](https://arxiv.org/pdf/2612.01035) | [Project Page](https://minsungyoon.org/projects/rrl-ac/)

<details>
<summary>Abstract</summary>

Reinforcement learning improves pretrained vision-language-action (VLA) policies beyond behavioral cloning, with residual learning facilitating efficient adaptation of frozen policies. However, sparse coverage of high-dimensional action-chunk spaces makes policy optimization vulnerable to exploiting overestimated Q-values, while costly VLA computation and experience collection also constrain improvement within wall-clock budgets. We introduce Regularized Residual Learning for Action Chunks (RRL-AC), combining regularized residual learning with asynchronous infrastructure. In-sample bootstrappi...

</details>

<details>
<summary>Share</summary>

```
Regularized Online Residual RL for High-Dimensional Action Chunks

Reinforcement learning improves pretrained vision-language-action (VLA) policies beyond behavioral cloning, with residual learning facilitating efficient adaptation of frozen policies.

arXiv: https://arxiv.org/abs/2612.01035
Project page: https://minsungyoon.org/projects/rrl-ac/

#VLA #robotics
```

</details>

---

### [AlignVLA: Action and Progress Alignment for Robust Vision-Language-Action Models](https://arxiv.org/abs/2612.01027)

**Authors:** JunLin Cui, Min Ren, Liuyu Xiang, Zhenbo Xu, Zhaofeng He

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.01027) | [PDF](https://arxiv.org/pdf/2612.01027)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models trained on large amounts of robotic demonstrations show considerable potential for generalizing manipulation skills to complex environment tasks. However, their performance often degrades sharply under perturbations, limiting reliable operation in changing conditions. This paper introduces AlignVLA, a perturbation alignment framework for robust robotic manipulation. Its core insight is that different perturbations affect expert demonstrations and their perturbed trajectories in different ways, requiring distinct alignment objectives. Uniform treatment of per...

</details>

<details>
<summary>Share</summary>

```
AlignVLA: Action and Progress Alignment for Robust Vision-Language-Action Models

Vision-Language-Action (VLA) models trained on large amounts of robotic demonstrations show considerable potential for generalizing manipulation skills to complex environment tasks.

arXiv: https://arxiv.org/abs/2612.01027

#VLA #robotics
```

</details>

---

### [Residual Ordered Action Tokenization](https://arxiv.org/abs/2612.00919)

**Authors:** Kai Zhao, Zhixing Yang, Qihua Wu, Yaying Lei, Pudu He et al. (10 authors)

**Published:** 2026-12-01 (updated 2026-12-07) | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.00919) | [PDF](https://arxiv.org/pdf/2612.00919) | [Code](https://github.com/intcomp/roat)

<details>
<summary>Abstract</summary>

Action tokenization is essential for autoregressive policies in vision-language-action (VLA) models, serving as the critical interface between continuous control and discrete token sequences in robotic learning. Existing action tokenizers typically require generating the full sequence before decoding, sacrificing decoding flexibility. Ordered approaches such as Ordered Action Tokenization (OAT) address this by enabling progressive decoding and anytime inference. However, OAT relies on a single stage of finite scalar quantization, which inevitably loses fine action details. Simply expanding the...

</details>

<details>
<summary>Share</summary>

```
Residual Ordered Action Tokenization

Action tokenization is essential for autoregressive policies in vision-language-action (VLA) models, serving as the critical interface between continuous control and discrete token sequences in robotic learning.

arXiv: https://arxiv.org/abs/2612.00919
Code: https://github.com/intcomp/roat

#VLA #robotics
```

</details>

---

### [Can VLMs Reason When to Stop for Human Safety?](https://arxiv.org/abs/2612.00917)

**Authors:** Ryo Hachiuma, Arun George Zachariah, Barnaby Simkin, Jibin Rajan Varghese, Fu-En Yang et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.00917) | [PDF](https://arxiv.org/pdf/2612.00917) | [Project Page](https://ryohachiuma.github.io/VESPER/)

<details>
<summary>Abstract</summary>

Since Vision-Language Models (VLMs) are the core of the perceptual and reasoning capabilities in Vision-Language-Action models, which are deployed in environments shared with humans, evaluating VLMs' safety reasoning from video is critical for preventing human harm. Current video-based benchmarks, however, evaluate only whether a model can recognize dangers that are already visible, and overlook two capabilities that VLMs require: reasoning under hierarchical principles in which human safety takes precedence over obedience to user instructions, and anticipating harm rather than identifying it...

</details>

<details>
<summary>Share</summary>

```
Can VLMs Reason When to Stop for Human Safety?

Since Vision-Language Models (VLMs) are the core of the perceptual and reasoning capabilities in Vision-Language-Action models, which are deployed in environments shared with humans, evaluating VLMs' safety reasoning...

arXiv: https://arxiv.org/abs/2612.00917
Project page: https://ryohachiuma.github.io/VESPER/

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

### [JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models](https://arxiv.org/abs/2612.05108)

**Authors:** Zhengxin Li, Chongzhen Tian, Hui Yuan, Longyue Qian, Tao Zhou et al. (6 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05108) | [PDF](https://arxiv.org/pdf/2612.05108)

<details>
<summary>Abstract</summary>

Visual pruning in vision-language-action (VLA) models faces a trade-off: pruning patches before the visual encoder (VE) reduces encoding cost but causes information loss, whereas pruning tokens before the large language model (LLM) better preserves task performance but leaves VE computation unchanged. To balance these trade-offs, we propose JPT-Pruner, a training-free framework that jointly prunes patches before the VE and tokens before the LLM using independent retention budgets, without modifying the VLA architecture. Specifically, we use the LLM attention maps from the previous observation...

</details>

<details>
<summary>Share</summary>

```
JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models

Visual pruning in vision-language-action (VLA) models faces a trade-off: pruning patches before the visual encoder (VE) reduces encoding cost but causes information loss, whereas pruning tokens before the large langua...

arXiv: https://arxiv.org/abs/2612.05108

#VLA #robotics
```

</details>

---

### [Look or Wait: Dispersion-Gated Sensor Acquisition for Driving Vision-Language-Action Models](https://arxiv.org/abs/2612.04672)

**Authors:** Cigdem Kokenoz, Alkim Domeke, Christopher Salas, Long Cheng, Mert D. Pesé et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.04672) | [PDF](https://arxiv.org/pdf/2612.04672)

<details>
<summary>Abstract</summary>

Driving vision-language-action (VLA) models commit to a trajectory from whatever sensors they are given, with no native signal that the stream is not enough. We ask whether that signal is already in the model: can its own sampling disagreement (dispersion, measured before acting) tell it when its sensors are insufficient, when to look or to wait, and which sensor to acquire? On a 10B driving VLA restricted to its forward camera, split-half dispersion predicts the committed plan's error across 768 held-out scenes (rho = +0.33) and, more usefully, where restoring the cameras pays: the camera gai...

</details>

<details>
<summary>Share</summary>

```
Look or Wait: Dispersion-Gated Sensor Acquisition for Driving Vision-Language-Action Models

Driving vision-language-action (VLA) models commit to a trajectory from whatever sensors they are given, with no native signal that the stream is not enough.

arXiv: https://arxiv.org/abs/2612.04672

#VLA #robotics
```

</details>

---

### [SafeRoute-MoE: Safety-Criticality-Aware Deterministic Routing for Real-Time Driving Vision-Language-Action Models](https://arxiv.org/abs/2612.03080)

**Authors:** Zikun Guo, Chongchong Song, Minglan Chen, Jinyou Zhai, Rongjin Zou

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03080) | [PDF](https://arxiv.org/pdf/2612.03080)

<details>
<summary>Abstract</summary>

Driving vision-language-action (VLA) models increasingly adopt Mixture-of-Experts (MoE) routing to balance representation capacity and computational cost across diverse driving maneuvers. However, real-world driving safety depends on rare sudden hazards near physical braking deadlines, where routine cruising logs dominate router training. Empirical diagnosis on the sudden-hazard benchmark shows that semantic MoE routers misroute 77.6% to 85.3% of sudden hazards to non-emergency experts across compute tiers. Even spatially attentive semantic routers misroute 50.2% to 60.1% of hazards. On Tier M...

</details>

<details>
<summary>Share</summary>

```
SafeRoute-MoE: Safety-Criticality-Aware Deterministic Routing for Real-Time Driving Vision-Language-Action Models

Driving vision-language-action (VLA) models increasingly adopt Mixture-of-Experts (MoE) routing to balance representation capacity and computational cost across diverse driving maneuvers.

arXiv: https://arxiv.org/abs/2612.03080

#VLA #robotics
```

</details>

---

### [GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation](https://arxiv.org/abs/2612.11564)

**Authors:** Yohan Abeysinghe, Gershom Seneviratne, Jianyu An, Dinesh Manocha

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

### [Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?](https://arxiv.org/abs/2612.10458)

**Authors:** Denis Koterov, Anukriti Singh, Kasra Torshizi, Pratap Tokekar

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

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

### [Learning Task Completion: Unified Training for VLA and Egocentric Video](https://arxiv.org/abs/2612.05789)

**Authors:** Binjie Zhang, Mike Zheng Shou

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Also relevant to:** Egocentric Data

**Links:** [arXiv](https://arxiv.org/abs/2612.05789) | [PDF](https://arxiv.org/pdf/2612.05789)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies and streaming egocentric video models must track task progress when recurring visual scenes correspond to different stages of completion. Under this visual-progress aliasing, robotic policies often grasp again after finishing every subgoal (over-acting) or halt one step short (premature stopping), while online video models miss sequential order errors. To address both failure modes, we propose CREST (Completion-Guided Representation and Event Supervision for Training), a unified training framework built on two core designs. First, Completion-Aligned Action...

</details>

<details>
<summary>Share</summary>

```
Learning Task Completion: Unified Training for VLA and Egocentric Video

Vision-language-action (VLA) policies and streaming egocentric video models must track task progress when recurring visual scenes correspond to different stages of completion.

arXiv: https://arxiv.org/abs/2612.05789

#VLA #robotics
```

</details>

---

### [What Transfers to Action: Linking VLM Capabilities to VLA Performance](https://arxiv.org/abs/2612.05699)

**Authors:** Pengyu Yan, Yichen Zhu, Kaixuan Wang, Zecong Tang, Shaojia Xing et al. (13 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05699) | [PDF](https://arxiv.org/pdf/2612.05699)

<details>
<summary>Abstract</summary>

Robotic manipulation requires generalization across diverse tasks, objects, and scenes. To develop policies that generalize across these settings, researchers have sought to leverage world priors learned by vision-language models (VLMs) during pretraining, giving rise to the vision-language-action (VLA) paradigm. This raises two questions: Does stronger VLM performance correlate with better VLA performance? Do VLM capabilities persist through adaptation to influence action predictions? To answer these questions, we introduce \textbf{VLM-VLA}, a systematic study framework that connects VLM capa...

</details>

<details>
<summary>Share</summary>

```
What Transfers to Action: Linking VLM Capabilities to VLA Performance

Robotic manipulation requires generalization across diverse tasks, objects, and scenes.

arXiv: https://arxiv.org/abs/2612.05699

#VLA #robotics
```

</details>

---

### [Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval](https://arxiv.org/abs/2612.05625)

**Authors:** Takuma Tsukakoshi, Yang-Sen Lin, Toshihiko Fukushima, Masashi Hamaya, Mai Nishimura

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05625) | [PDF](https://arxiv.org/pdf/2612.05625)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models remain brittle on contact-rich manipulation. Object insertion requires force and tactile feedback, which is absent from the image-action corpora that pretrain VLA models. We ask how to supply force and tactile modality to a pretrained VLA from tens of demonstrations. Fine-tuning the VLA alone is not sufficient: vision and language priors come from web-scale corpora, while each tactile sample requires a physical contact event on real hardware, so tens of demonstrations fall orders of magnitude short of what would shift the pretrained action distribution. The...

</details>

<details>
<summary>Share</summary>

```
Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval

Vision-language-action (VLA) models remain brittle on contact-rich manipulation.

arXiv: https://arxiv.org/abs/2612.05625

#VLA #robotics
```

</details>

---

### [Dual-Channel Human Intervention Learning and Variable Residual Authority for Frozen-VLA Residual RL](https://arxiv.org/abs/2612.05206)

**Authors:** Shohei Kamiguchi, Fabio Cuccaro, Cristian C. Beltran Hernandez, Masashi Hamaya

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05206) | [PDF](https://arxiv.org/pdf/2612.05206)

<details>
<summary>Abstract</summary>

Pretrained vision-language-action (VLA) models can be adapted to a target environment with online reinforcement learning, but updating the large model during training is costly. Where inference and learning share a single GPU, a practical alternative is to finetune the VLA once, freeze it, and leave the remaining adaptation to two small learned components: a residual policy that proposes bounded edits to the frozen model's actions, and a critic that ranks the resulting candidates. Human interventions collected during that adaptation can enter the update at three structurally different places:...

</details>

<details>
<summary>Share</summary>

```
Dual-Channel Human Intervention Learning and Variable Residual Authority for Frozen-VLA Residual RL

Pretrained vision-language-action (VLA) models can be adapted to a target environment with online reinforcement learning, but updating the large model during training is costly.

arXiv: https://arxiv.org/abs/2612.05206

#VLA #robotics
```

</details>

---

### [CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning](https://arxiv.org/abs/2612.05148)

**Authors:** Wei Wang, Lei Jia, Yang Luo, Jingyu Sun, Wentao Bu et al. (9 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05148) | [PDF](https://arxiv.org/pdf/2612.05148)

<details>
<summary>Abstract</summary>

Agentic vision-language-action (VLA) systems use external planners and execution memories to support frozen control policies. However, task- or episode-level memories do not directly align with local planning decisions, and irrelevant or redundant experience can distract the planner. We propose CARE-VLA, a training-free framework for context-aware retrieval of step-level execution experience. Its read-only multimodal bank links each primitive execution to its preceding context, outcome, and before-after observations, allowing local evidence to be retrieved across tasks and episodes. At each de...

</details>

<details>
<summary>Share</summary>

```
CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning

Agentic vision-language-action (VLA) systems use external planners and execution memories to support frozen control policies.

arXiv: https://arxiv.org/abs/2612.05148

#VLA #robotics
```

</details>

---

### [PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision](https://arxiv.org/abs/2612.05027)

**Authors:** Taiga Ohbe, Taku Senoo, Atsushi Konno

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05027) | [PDF](https://arxiv.org/pdf/2612.05027)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have recently been applied to moving objects, but they have mostly been evaluated at up to about 1 m/s, and faster objects have mainly been struck or caught in flight, which tolerates larger errors than grasping. Prior work reduces or compensates for inference latency; we hypothesize that perception remains the bottleneck: (H1) explicitly estimating the object's motion, which most VLAs and world action models (WAMs) lack, lets a policy match it despite latency, and (H2) high-rate observations fed directly to action generation keep this estimate fresh for fas...

</details>

<details>
<summary>Share</summary>

```
PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision

Vision-language-action (VLA) models have recently been applied to moving objects, but they have mostly been evaluated at up to about 1 m/s, and faster objects have mainly been struck or caught in flight, which tolerat...

arXiv: https://arxiv.org/abs/2612.05027

#VLA #robotics
```

</details>

---

### [SpatioSight: From Motion Intent to Spatially Informed Flight Actions for Aerial Vision-Language Navigation](https://arxiv.org/abs/2612.04110)

**Authors:** Zhen Li, Zhongrui You, Junli Liu, Bin Zhao, Zhigang Wang et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.04110) | [PDF](https://arxiv.org/pdf/2612.04110)

<details>
<summary>Abstract</summary>

Aerial vision-language navigation requires a UAV to translate high-level task intent into 3D actions as motion continuously changes its pose and observation. Direct-prediction vision-language-action models learn spatial regularities implicitly through action supervision, but do not explicitly model the relation between intended motion and subsequent scene geometry. This spatial understanding is particularly important for continuous flight in open 3D space without predefined route-network constraints. We introduce SpatioSight to provide spatial context aligned with intended motion, connecting t...

</details>

<details>
<summary>Share</summary>

```
SpatioSight: From Motion Intent to Spatially Informed Flight Actions for Aerial Vision-Language Navigation

Aerial vision-language navigation requires a UAV to translate high-level task intent into 3D actions as motion continuously changes its pose and observation.

arXiv: https://arxiv.org/abs/2612.04110

#VLA #robotics
```

</details>

---

### [Denoising-Time Heterogeneity in VLA Action Generation: A Controlled Study via Step-Wise Expert Aggregation](https://arxiv.org/abs/2612.03961)

**Authors:** Baolong Gao, Yuhan Dong, Xudong Zhang, Yikai Wang

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03961) | [PDF](https://arxiv.org/pdf/2612.03961)

<details>
<summary>Abstract</summary>

Denoising-based Vision-Language-Action (VLA) policies are often parameterized by a single denoiser shared across denoising time. This paper provides controlled evidence that denoising-time assignment can be consequential in VLA action generation. We mix two full action experts at the velocity-field level with a fixed smooth schedule, enabling fixed-schedule interventions that keep expert capacity matched while changing when each expert is emphasized. The empirical evidence is organized as a matched chain in the studied settings: semantically distinct expert pairs test denoising-phase assignmen...

</details>

<details>
<summary>Share</summary>

```
Denoising-Time Heterogeneity in VLA Action Generation: A Controlled Study via Step-Wise Expert Aggregation

Denoising-based Vision-Language-Action (VLA) policies are often parameterized by a single denoiser shared across denoising time.

arXiv: https://arxiv.org/abs/2612.03961

#VLA #robotics
```

</details>

---

### [Where Should VLA Policies Take Over? Learning Capability Regions for Handoff State Selection](https://arxiv.org/abs/2612.03777)

**Authors:** Xu Han, Ziyi Liu, Xin Liu, Tao Li, Qichen Tan et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03777) | [PDF](https://arxiv.org/pdf/2612.03777)

<details>
<summary>Abstract</summary>

A motion controller may reach several poses near an object, but a frozen Vision-Language-Action (VLA) policy can grasp reliably from some and fail from others. We study how to select a handoff pose suited to the downstream policy's grasp capability. Controlled rollouts support task-conditioned capability regions. Grasp success varies across positions, with favorable outcomes extending to neighboring poses and persisting under additional policy seeds at selected locations. We train a capability scorer on grasp outcomes recorded after verified arrival. A cross-attention head combines frozen visu...

</details>

<details>
<summary>Share</summary>

```
Where Should VLA Policies Take Over? Learning Capability Regions for Handoff State Selection

A motion controller may reach several poses near an object, but a frozen Vision-Language-Action (VLA) policy can grasp reliably from some and fail from others.

arXiv: https://arxiv.org/abs/2612.03777

#VLA #robotics
```

</details>

---

### [RCVA: Reality-Consistent Visual Augmentation for Trajectory-Compatible Task Transfer and Instruction Grounding in VLA Models](https://arxiv.org/abs/2612.03293)

**Authors:** Shijie Zhou, Zhuoxin Liu, Bin Zhu, Jingjing Chen, Yu-Gang Jiang

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03293) | [PDF](https://arxiv.org/pdf/2612.03293)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have achieved strong performance in robotic manipulation, yet adapting them to new tasks remains constrained by costly real-world demonstrations. We introduce trajectory-compatible instruction generalization, leveraging knowledge-rich image editing foundation models to transform observations and instructions for target tasks while preserving action trajectories. However, directly applying such models suffers from physically inconsistent interactions and synthetic-to-camera appearance gaps, while VLA policies often struggle to ground instructions in unseen mu...

</details>

<details>
<summary>Share</summary>

```
RCVA: Reality-Consistent Visual Augmentation for Trajectory-Compatible Task Transfer and Instruction Grounding in VLA Models

Vision-language-action (VLA) models have achieved strong performance in robotic manipulation, yet adapting them to new tasks remains constrained by costly real-world demonstrations.

arXiv: https://arxiv.org/abs/2612.03293

#VLA #robotics
```

</details>

---

### [InterTrojan: Interaction-Aware Backdoor Attacks on Multi-Agent Vision-Language-Action Systems](https://arxiv.org/abs/2612.03110)

**Authors:** Haotian Zhou

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03110) | [PDF](https://arxiv.org/pdf/2612.03110)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models are moving from single-robot control to teams of embodied agents that share a workspace, observe one another, and coordinate over long horizons. This shift creates a new attack surface: a victim observes teammates whose articulated activities may serve as visual trigger conditions. Existing VLA backdoors focus on isolated agents and triggers inserted into their own observations. Extending them to teams is difficult because teammate motion is entangled with root trajectories, object state changes, and task progress. We present InterTrojan, a backdoor attack o...

</details>

<details>
<summary>Share</summary>

```
InterTrojan: Interaction-Aware Backdoor Attacks on Multi-Agent Vision-Language-Action Systems

Vision-language-action (VLA) models are moving from single-robot control to teams of embodied agents that share a workspace, observe one another, and coordinate over long horizons.

arXiv: https://arxiv.org/abs/2612.03110

#VLA #robotics
```

</details>

---

### [Learning from Failures via Privileged Self-Distillation in VLAs for Autonomous Driving](https://arxiv.org/abs/2612.02720)

**Authors:** Milan Ganai, Brett Barkley, Katie Luo, Dragomir Anguelov, Mingxing Tan et al. (7 authors)

**Published:** 2026-12-01 | **Categories:** cs.AI, cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.02720) | [PDF](https://arxiv.org/pdf/2612.02720)

<details>
<summary>Abstract</summary>

Open-source vision-language-action (VLA) models for autonomous driving can make systematic errors on challenging scenarios, and additional supervised training can exacerbate these failures. Privileged self-distillation promises to convert information available at training time into improvements in a deployment-time policy. We introduce CritiqueWheel, a critique-privileged self-distillation framework that uses critiques of a model's failures as privileged supervision for trajectory-producing VLAs. After pretraining a driving VLA, we mine poor trajectory predictions and generate textual critique...

</details>

<details>
<summary>Share</summary>

```
Learning from Failures via Privileged Self-Distillation in VLAs for Autonomous Driving

Open-source vision-language-action (VLA) models for autonomous driving can make systematic errors on challenging scenarios, and additional supervised training can exacerbate these failures.

arXiv: https://arxiv.org/abs/2612.02720

#VLA #robotics
```

</details>

---

### [InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning](https://arxiv.org/abs/2612.04415)

**Authors:** Junwei Yu, Tsung-Han Wu, Zirui Wang, Fangzhou Zhao, Guanyou Li et al. (10 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04415) | [PDF](https://arxiv.org/pdf/2612.04415) | [Project Page](https://InSync-robotics.github.io)

<details>
<summary>Abstract</summary>

Combining System 2 VLM planners with System 1 low-level policies is a powerful approach to agentic robotics. However, existing VLM planners often fail to track the outcomes of System 1 action execution, leading to commands that conflict with the current world state. To address this issue, we introduce InSync, the first reinforcement learning (RL) framework for agentic robotics to explicitly align System 2 planning with System 1 execution through turn-level feedback. InSync extends GRPO with a world-state verifier that provides rewards at two stages. Before execution, the verifier checks whethe...

</details>

<details>
<summary>Share</summary>

```
InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning

Combining System 2 VLM planners with System 1 low-level policies is a powerful approach to agentic robotics.

arXiv: https://arxiv.org/abs/2612.04415
Project page: https://InSync-robotics.github.io

#VLA #robotics
```

</details>

---

### [GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots](https://arxiv.org/abs/2612.02290)

**Authors:** Egor Cherepanov, Nikita Kachaev, Aleksandr Ermakov, Aleksei Staroverov, Anatoly Onishchenko et al. (17 authors)

**Published:** 2026-12-01 (updated 2026-12-07) | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.02290) | [PDF](https://arxiv.org/pdf/2612.02290) | [Project Page](https://gigaevo-robotics.com/)

<details>
<summary>Abstract</summary>

Developing reliable robot controllers for long-horizon manipulation requires iterative debugging, task-specific adaptation, and the reuse of previously acquired capabilities. We introduce GigaEvo-Robotics, an agentic evolutionary framework for the automated development, refinement, and reuse of robot controllers. The framework combines coding agents, rollout-driven program refinement, and quality-diversity search to evolve executable closed-loop controllers operating on RGB or RGB-D observations and proprioception. Evaluating each offspring and its parent on identical task configurations yield...

</details>

<details>
<summary>Share</summary>

```
GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots

Developing reliable robot controllers for long-horizon manipulation requires iterative debugging, task-specific adaptation, and the reuse of previously acquired capabilities.

arXiv: https://arxiv.org/abs/2612.02290
Project page: https://gigaevo-robotics.com/

#VLA #robotics
```

</details>

---

### [Trailblazer: Speculative Trajectory Decoding for Faster Autoregressive Driving VLAs](https://arxiv.org/abs/2612.01806)

**Authors:** Haibo Hu, Lianming Huang, Qiao Li, Chun Jason Xue

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.01806) | [PDF](https://arxiv.org/pdf/2612.01806)

<details>
<summary>Abstract</summary>

Autoregressive vision-language-action (VLA) models enable expressive trajectory planning for autonomous driving. However, sequential action-token generation introduces substantial inference latency. Our observations reveal opportunities for acceleration: near-term waypoints admit inexpensive motion-based approximation, while lightweight contextual prediction and conversion from action tokens to physical coordinates incur little overhead. Motivated by these findings, this paper proposes Trailblazer, a speculative decoding framework in which a lightweight draft acts as a trailblazer, charting a...

</details>

<details>
<summary>Share</summary>

```
Trailblazer: Speculative Trajectory Decoding for Faster Autoregressive Driving VLAs

Autoregressive vision-language-action (VLA) models enable expressive trajectory planning for autonomous driving.

arXiv: https://arxiv.org/abs/2612.01806

#VLA #robotics
```

</details>

---

### [Re-enact, Don't Reconstruct: Compiling Human Videos into Physically Grounded Humanoid Data](https://arxiv.org/abs/2612.01632)

**Authors:** Zhuo Chen, Yuyu Yang, Heyang Zhang, Chengkun Li, Chenglei Li et al. (11 authors)

**Published:** 2026-12-01 (updated 2026-12-05) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01632) | [PDF](https://arxiv.org/pdf/2612.01632) | [Project Page](https://bigdraw.github.io/ReEnact/)

<details>
<summary>Abstract</summary>

Useful demonstrations for humanoid learning span diverse scenes and tasks, satisfy physical constraints, and carry dense per-frame annotations. Human videos are a scalable source, typically used by reconstructing and retargeting human and object motion. However, monocular reconstruction errors often leave the robot penetrating surfaces or losing contact, and the problem becomes ill-posed in egocentric views where most of the body is out of sight. We argue that human video is most valuable for what happens (scene, objects, and actions) rather than how pixels move. We present ReEnact, a data eng...

</details>

<details>
<summary>Share</summary>

```
Re-enact, Don't Reconstruct: Compiling Human Videos into Physically Grounded Humanoid Data

Useful demonstrations for humanoid learning span diverse scenes and tasks, satisfy physical constraints, and carry dense per-frame annotations.

arXiv: https://arxiv.org/abs/2612.01632
Project page: https://bigdraw.github.io/ReEnact/

#VLA #robotics
```

</details>

---

### [CoMeT-VLA: Towards Compact Driving Decisions through Trajectory Feedback](https://arxiv.org/abs/2612.01352)

**Authors:** Haonan Zhang, Yipeng Zhu, Yuedong Fang, Chengyang Li, Xiaolong Wang

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.01352) | [PDF](https://arxiv.org/pdf/2612.01352)

<details>
<summary>Abstract</summary>

Driving vision-language-action (VLA) models generate language descriptions to guide trajectory prediction, yet detailed reasoning does not necessarily lead to better performance. We present CoMeT-VLA, an offline trajectory-feedback post-training framework that optimizes the upstream language policy while keeping the trajectory decoder frozen. Starting from a policy trained with three levels of linguistic granularity---Meta-only, Meta-effect, and Full---we evaluate multiple language candidates based on their trajectories. Candidate-level rewards jointly capture two complementary criteria: motio...

</details>

<details>
<summary>Share</summary>

```
CoMeT-VLA: Towards Compact Driving Decisions through Trajectory Feedback

Driving vision-language-action (VLA) models generate language descriptions to guide trajectory prediction, yet detailed reasoning does not necessarily lead to better performance.

arXiv: https://arxiv.org/abs/2612.01352

#VLA #robotics
```

</details>

---

### [SpikeFlowVLA: Vision-Language-Action Modeling with Logic-Gated Spiking Flow Matching](https://arxiv.org/abs/2612.00997)

**Authors:** Guoying Sun, Weiyu Guo, Tong Shao, Yiren Zhao, Yongkui Yang et al. (12 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.00997) | [PDF](https://arxiv.org/pdf/2612.00997)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models advance general robotic manipulation by integrating multimodal understanding with action generation. Flow matching action heads improve action prediction performance, while their repeated dense computations impose substantial computational and energy overhead on edge devices. Spiking-based methods alleviate this issue through event-driven discrete computation. However, they often rely on multi-valued representations to balance energy efficiency and information preservation, limiting their potential for further energy savings. In this paper, we explore the po...

</details>

<details>
<summary>Share</summary>

```
SpikeFlowVLA: Vision-Language-Action Modeling with Logic-Gated Spiking Flow Matching

Vision-language-action (VLA) models advance general robotic manipulation by integrating multimodal understanding with action generation.

arXiv: https://arxiv.org/abs/2612.00997

#VLA #robotics
```

</details>

---

### [Resource-Efficient Cloud-Assisted VLA Robot Manipulation Robust Against Communication Delay](https://arxiv.org/abs/2612.00984)

**Authors:** Shohei Kamiguchi, Takayuki Nishio

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.LG, cs.NI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.00984) | [PDF](https://arxiv.org/pdf/2612.00984)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models built on large vision-language models (VLMs) are difficult to run within the control period on a robot's onboard computer, and executing them on a remote server places the communication delay in the control loop and loads the server in proportion to the query rate. This paper proposes Cloud-assisted Robot Control (CRC), in which a VLM on a remote server cooperates with a small VLA on the robot under the constraint that the robot sends an observation only once per transmission period. The server returns a small number of latent tokens compressed from the inte...

</details>

<details>
<summary>Share</summary>

```
Resource-Efficient Cloud-Assisted VLA Robot Manipulation Robust Against Communication Delay

Vision-Language-Action (VLA) models built on large vision-language models (VLMs) are difficult to run within the control period on a robot's onboard computer, and executing them on a remote server places the communica...

arXiv: https://arxiv.org/abs/2612.00984

#VLA #robotics
```

</details>

---

### [RONDO: Segment-Level Continuous Batching for Multi-Tenant Flow-VLA Serving](https://arxiv.org/abs/2612.00673)

**Authors:** Jiahua Huang, Weiwei Lin, Wentai Wu, Fang Shi, Yongheng Liu et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.DC, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.00673) | [PDF](https://arxiv.org/pdf/2612.00673)

<details>
<summary>Abstract</summary>

Flow-based vision-language-action (VLA) models generate actions via iterative denoising. In multi-tenant serving, diverse robot tasks naturally require varying numbers of denoising steps. However, executing complete trajectories as indivisible units restricts batching efficiency across differing step counts, while per-step continuous batching incurs prohibitive kernel launch and scheduling overheads. We propose RONDO, a serving framework that partitions denoising trajectories into schedulable segments. Adapting resumable execution to Flow-VLAs, RONDO maintains persistent, zero-copy accelerator...

</details>

<details>
<summary>Share</summary>

```
RONDO: Segment-Level Continuous Batching for Multi-Tenant Flow-VLA Serving

Flow-based vision-language-action (VLA) models generate actions via iterative denoising.

arXiv: https://arxiv.org/abs/2612.00673

#VLA #robotics
```

</details>

---

### [Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation](https://arxiv.org/abs/2612.02878)

**Authors:** Yuan Gao, Chen Li, Lim Yung Loon, Finn Rasmus Schäfer, Felix Jahncke et al. (9 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.02878) | [PDF](https://arxiv.org/pdf/2612.02878) | [Project Page](https://tum-avs.github.io/Loop2Scenic/)

<details>
<summary>Abstract</summary>

Scenario-based testing of automated driving systems must cover safety-critical corner cases, which are difficult to collect on real roads and laborious to script in simulation. Existing methods use language models to generate programs in Scenic, a human- and machine-readable domain-specific language for representing driving scenarios. However, generating diverse, executable scenarios that faithfully reflect the user's query remains challenging. We present Loop2Scenic, a self-refining agentic framework for multimodal driving scenario generation with closed-loop visual feedback, uniquely combini...

</details>

<details>
<summary>Share</summary>

```
Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation

Scenario-based testing of automated driving systems must cover safety-critical corner cases, which are difficult to collect on real roads and laborious to script in simulation.

arXiv: https://arxiv.org/abs/2612.02878
Project page: https://tum-avs.github.io/Loop2Scenic/

#VLA #robotics
```

</details>

---

### [DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models](https://arxiv.org/abs/2612.06007)

**Authors:** Lin Sha, Qinghai Miao, Min Huang, Wei Ji, Chaoyang Zhao et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.06007) | [PDF](https://arxiv.org/pdf/2612.06007)

<details>
<summary>Abstract</summary>

High-resolution images and multi-view, multi-frame observations impose substantial inference costs on vision-language-action models for autonomous driving. Reducing these costs through visual token compression requires preserving planning-relevant information about traffic participants and drivable space, which involves two coupled decisions: how to select representative tokens and how to assign and aggregate source patches around them. To address this challenge, we introduce DriveZip, a geometry- and semantics-guided compression framework that operates within the vision transformer to reduce...

</details>

<details>
<summary>Share</summary>

```
DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models

High-resolution images and multi-view, multi-frame observations impose substantial inference costs on vision-language-action models for autonomous driving.

arXiv: https://arxiv.org/abs/2612.06007

#VLA #robotics
```

</details>

---

### [DuAG: Dual-Path Hopfield Attention Guidance for Flow-Based Vision-Language-Action Policies](https://arxiv.org/abs/2612.03855)

**Authors:** Kwanjoon Park, Kwanyoung Kim

**Published:** 2026-12-02 | **Categories:** cs.LG, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03855) | [PDF](https://arxiv.org/pdf/2612.03855)

<details>
<summary>Abstract</summary>

Flow-based Vision-Language-Action (VLA) policies generate actions with flow matching, yet their vanilla sampling remains sensitive to variations in instructions, robot states, and observations, often yielding suboptimal actions. Image generators faced the same limitation, which inference-time guidance has addressed, and recent guidance for VLA policies brings this remedy at the cost of additional policy evaluations. In image generation, attention-space guidance avoids this cost by regulating attention as modern Hopfield retrieval, either sparsifying text cross-attention or rebalancing the symm...

</details>

<details>
<summary>Share</summary>

```
DuAG: Dual-Path Hopfield Attention Guidance for Flow-Based Vision-Language-Action Policies

Flow-based Vision-Language-Action (VLA) policies generate actions with flow matching, yet their vanilla sampling remains sensitive to variations in instructions, robot states, and observations, often yielding suboptim...

arXiv: https://arxiv.org/abs/2612.03855

#VLA #robotics
```

</details>

---

### [When Vision Falters: Vision-Language-Action Control for Indoor UAVs](https://arxiv.org/abs/2612.03092)

**Authors:** Zhouyi Zheng, Yaoyang Xu, Hongde Shen, Xin Ge, Bi Yuanjie et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03092) | [PDF](https://arxiv.org/pdf/2612.03092)

<details>
<summary>Abstract</summary>

In indoor applications such as inspection and search, unmanned aerial vehicles (UAVs) need to execute precise flight maneuvers following language instructions. However, visual degradation can weaken spatial and motion cues in observations, affecting the instruction-following accuracy and trajectory quality of vision-language-action (VLA) models. To mitigate this issue, we draw on cross-frame relationships in visual sequences and introduce the prediction of future correspondence distributions as an auxiliary task for action learning. Our method represents similarities between local features acr...

</details>

<details>
<summary>Share</summary>

```
When Vision Falters: Vision-Language-Action Control for Indoor UAVs

In indoor applications such as inspection and search, unmanned aerial vehicles (UAVs) need to execute precise flight maneuvers following language instructions.

arXiv: https://arxiv.org/abs/2612.03092

#VLA #robotics
```

</details>

---

### [OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940)

**Authors:** Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li et al. (8 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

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

**Authors:** Dake Zhong, Choo Sin Wai, Jingye Zhang, Zhifang Liu, Siyao Xiao et al. (13 authors)

**Published:** 2026-12-05 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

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

### [Next-WAM: Any-to-any World Action Model for Robotic Manipulation](https://arxiv.org/abs/2612.05971)

**Authors:** Dongming Wu, Xilin He, Yijia Fan, Hangjian Ye, Jiaxu Wang et al. (13 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05971) | [PDF](https://arxiv.org/pdf/2612.05971)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively. Nevertheless, both paradigms struggle to jointly reason over task intent, forecast visual outcomes, and output precise actions. In this work, we introduce Next-WAM, an any-to-any World-Action Model that unifies these capabilities within a single multimodal framework. Built upon a Mixture-of-Transformers (MoT) architecture, our model consists of understanding, generation, and action experts with disjoint parameters and...

</details>

<details>
<summary>Share</summary>

```
Next-WAM: Any-to-any World Action Model for Robotic Manipulation

Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively.

arXiv: https://arxiv.org/abs/2612.05971

#VLA #robotics
```

</details>

---

### [Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors](https://arxiv.org/abs/2612.05666)

**Authors:** Gangyang Li, Weitao Zhang, Hongwu Wang, Hongzhe Shi, Chenhao Yu et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05666) | [PDF](https://arxiv.org/pdf/2612.05666)

<details>
<summary>Abstract</summary>

Humanoid robots performing contact-rich tasks must maintain motion tracking accuracy and whole-body balance under external loads. However, conventional imitation learning relies on kinematic-only demonstrations lacking synchronized forces, whereas heuristic synthetic forces in simulation fail to capture realistic motion-force phase coupling and often degrade unloaded tracking fidelity. We present Thor2, a force-aware whole-body control framework learned from synchronized motion-force demonstrations. Our portable acquisition system integrates VR motion capture with bimanual 3-axis force sensing...

</details>

<details>
<summary>Share</summary>

```
Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors

Humanoid robots performing contact-rich tasks must maintain motion tracking accuracy and whole-body balance under external loads.

arXiv: https://arxiv.org/abs/2612.05666

#VLA #robotics
```

</details>

---

### [CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation](https://arxiv.org/abs/2612.05268)

**Authors:** Qiwei Li, Jun Guo, Xicheng Gong, Nan Sun, Peiyan Li et al. (9 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05268) | [PDF](https://arxiv.org/pdf/2612.05268)

<details>
<summary>Abstract</summary>

Generalist robot policies, including vision-language-action (VLA) models and world-action models (WAMs), are typically pre-trained on data from many embodiments and then fine-tuned for one fixed robot, camera, and control interface. This coupling makes a trained policy difficult to reuse once the robot morphology or the camera configuration changes, even when the task and the underlying object dynamics are unchanged. We therefore study zero-shot cross-embodiment transfer, in which a policy trained on a single source embodiment must control robots never seen during training, under camera config...

</details>

<details>
<summary>Share</summary>

```
CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation

Generalist robot policies, including vision-language-action (VLA) models and world-action models (WAMs), are typically pre-trained on data from many embodiments and then fine-tuned for one fixed robot, camera, and con...

arXiv: https://arxiv.org/abs/2612.05268

#VLA #robotics
```

</details>

---

### [CLOSURE-VLA: Narrow Visual States for Efficient Robot Policies](https://arxiv.org/abs/2612.05230)

**Authors:** Youwen Xu, Yunjie Tan, Rongxiang Zeng, Jing Guo, Zhijian Wu et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.05230) | [PDF](https://arxiv.org/pdf/2612.05230)

<details>
<summary>Abstract</summary>

Robot policies run hundreds of visual positions at full width each time they predict an action. CLOSURE-VLA allocates full-width computation and attention access separately. After a shared prefix, 64 visual positions stay wide and the other 448 carry independently updated 128-dimensional states at their original positions. We freeze the backbone and fit the narrow pathway on demonstrations using student-path readouts on OpenVLA-OFT, prefix key/value targets on flow policies, and action supervision on both. On OpenVLA-OFT, CLOSURE reaches 96.35% average LIBERO success versus 96.95% for dense, w...

</details>

<details>
<summary>Share</summary>

```
CLOSURE-VLA: Narrow Visual States for Efficient Robot Policies

Robot policies run hundreds of visual positions at full width each time they predict an action.

arXiv: https://arxiv.org/abs/2612.05230

#VLA #robotics
```

</details>

---

### [StriPE: A Phase-Aware Two-Stage Training Framework for Effective and Efficient Robotic Manipulation](https://arxiv.org/abs/2612.05221)

**Authors:** Mingtong Dai, Lingbo Liu, Zhouxia Wang, Guanqi Peng, Yongjie Bai et al. (10 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05221) | [PDF](https://arxiv.org/pdf/2612.05221)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models enable generalist robotic manipulation, yet every action carries a dual cost: invoking a multi-billion-parameter backbone per policy call and consuming physical time per control step. VLAs are commonly adapted via supervised fine-tuning (SFT) followed by reinforcement learning (RL) post-training, yet existing methods fail to couple both stages around trajectory phases: prior phase-aware acceleration is confined to offline SFT, whereas two-stage pipelines imitate demonstrations conservatively and perturb all actions in an action chunk uniformly during RL. To...

</details>

<details>
<summary>Share</summary>

```
StriPE: A Phase-Aware Two-Stage Training Framework for Effective and Efficient Robotic Manipulation

Vision-language-action (VLA) models enable generalist robotic manipulation, yet every action carries a dual cost: invoking a multi-billion-parameter backbone per policy call and consuming physical time per control step.

arXiv: https://arxiv.org/abs/2612.05221

#VLA #robotics
```

</details>

---

### [RoboIntervene: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution](https://arxiv.org/abs/2612.05133)

**Authors:** Cixiao Zhang, Jingwei Xu, Mufan Liu, Runhao Li, Yanhao Liu et al. (9 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05133) | [PDF](https://arxiv.org/pdf/2612.05133)

<details>
<summary>Abstract</summary>

Robot policies such as vision--language--action (VLA) and world-action models (WAMs) can deviate from task goals without recognizing it. Effective intervention requires deciding when to step in and how to recover from the resulting state. Existing failure and recovery datasets offer limited data from multiple policies pairing intervention points with successful correction trajectories. We introduce \textsc{RoboIntervene}, a dataset that pairs task-dependent intervention annotations from multiple VLA and WAM policies with successful tool-call correction trajectories. We collect naturally occurr...

</details>

<details>
<summary>Share</summary>

```
RoboIntervene: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution

Robot policies such as vision--language--action (VLA) and world-action models (WAMs) can deviate from task goals without recognizing it.

arXiv: https://arxiv.org/abs/2612.05133

#VLA #robotics
```

</details>

---

### [Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](https://arxiv.org/abs/2612.06252)

**Authors:** Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen, Uksang Yoo, Yuke Zhu et al. (8 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.06252) | [PDF](https://arxiv.org/pdf/2612.06252)

<details>
<summary>Abstract</summary>

Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the policies trained on its data the teacher-student performance gap. To address this gap, we introduce Agentic Data Curation, a novel, fully autonomous Agentic Robotics paradigm that uses coding agents to iteratively write code that generates d...

</details>

<details>
<summary>Share</summary>

```
Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts.

arXiv: https://arxiv.org/abs/2612.06252

#VLA #robotics
```

</details>

---

### [Exploration through Splicing](https://arxiv.org/abs/2612.06076)

**Authors:** Itay Hazan, Lior Wolf

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2612.06076) | [PDF](https://arxiv.org/pdf/2612.06076)

<details>
<summary>Abstract</summary>

Generative robot policies and planners are fit to demonstrations, so sampling them mostly returns paths close to the ones they were shown, even when other valid paths would serve the task better. We propose splicing, a training-free operator that cuts several sampled paths where they meet and joins the pieces into new paths that the model never sampled. Splicing comes with a small algebra that keeps every joined path executable (matching poses, velocities and gripper states, and closing the residual gap at the seam), exact graph searches that select the fewest-step or the most-progress recombi...

</details>

<details>
<summary>Share</summary>

```
Exploration through Splicing

Generative robot policies and planners are fit to demonstrations, so sampling them mostly returns paths close to the ones they were shown, even when other valid paths would serve the task better.

arXiv: https://arxiv.org/abs/2612.06076

#VLA #robotics
```

</details>

---

### [Imitation Policies Fail Between Contacts: From Target Capability to Data Requirements](https://arxiv.org/abs/2612.05635)

**Authors:** Jiaqian Zhu, Yang Zhang

**Published:** 2026-12-03 (updated 2026-12-04) | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05635) | [PDF](https://arxiv.org/pdf/2612.05635)

<details>
<summary>Abstract</summary>

Demonstrations are a major recurring cost of imitation learning, yet the data a manipulation skill needs is still found by trial, through repeated rounds of collection, training and evaluation that focus on contacts. We find that most failed rollouts of imitation policies terminate between contacts, not at them. Across 784 policies with 3 imitation learners and 5 vision-language-action models in simulation, 74-95% of failed rollouts at the largest data size terminate in the free-space segments between contacts, and the pattern persists under 4 perturbations. Contact constraints can attenuate d...

</details>

<details>
<summary>Share</summary>

```
Imitation Policies Fail Between Contacts: From Target Capability to Data Requirements

Demonstrations are a major recurring cost of imitation learning, yet the data a manipulation skill needs is still found by trial, through repeated rounds of collection, training and evaluation that focus on contacts.

arXiv: https://arxiv.org/abs/2612.05635

#VLA #robotics
```

</details>

---

### [System-Level Pipeline Architectures for Eliminating Inference and Data Redundancy in Autonomous Robots](https://arxiv.org/abs/2612.04953)

**Authors:** Kin Chit Chao, Shu Jui Chang, Di Wu

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.DC, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.04953) | [PDF](https://arxiv.org/pdf/2612.04953)

<details>
<summary>Abstract</summary>

Autonomous robots increasingly rely on vision-language and vision-language-action models for perception and reasoning, but running these models at every control step repeats work whose results are often still valid. This survey examines system-level approaches to reducing this redundancy through three complementary dimensions: scheduling, which determines when expensive inference is invoked; reuse, which retains previously computed results across the perception-to-action pipeline; and execution, which determines how the remaining computations are performed, where they run, and which results th...

</details>

<details>
<summary>Share</summary>

```
System-Level Pipeline Architectures for Eliminating Inference and Data Redundancy in Autonomous Robots

Autonomous robots increasingly rely on vision-language and vision-language-action models for perception and reasoning, but running these models at every control step repeats work whose results are often still valid.

arXiv: https://arxiv.org/abs/2612.04953

#VLA #robotics
```

</details>

---

### [Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair](https://arxiv.org/abs/2612.04796)

**Authors:** Mukesh Mani Tripathi, Huang Xin, Qingqing Li

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.04796) | [PDF](https://arxiv.org/pdf/2612.04796)

<details>
<summary>Abstract</summary>

Repair tasks differ fundamentally from robotic assembly, requiring fault localization, reverse dependency reasoning, and safe interaction with structurally degraded objects. While recent vision-language models have shown promise for high-level task reasoning, applying them to repair scenarios demands careful integration with perception, dependency modeling, and execution constraints. This paper presents Repair2Skill, a vision-language-action framework for robotic furniture repair that focuses on repair planning and simulation-based execution validation. The system detects damaged furniture com...

</details>

<details>
<summary>Share</summary>

```
Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair

Repair tasks differ fundamentally from robotic assembly, requiring fault localization, reverse dependency reasoning, and safe interaction with structurally degraded objects.

arXiv: https://arxiv.org/abs/2612.04796

#VLA #robotics
```

</details>

---

### [Look Back, Look Ahead, Act Now: Bridging World Prediction and Robot Action](https://arxiv.org/abs/2612.04141)

**Authors:** Zuoxu Wang, Davood Soleymanzadeh, Minghui Zheng, Xiao Liang

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.04141) | [PDF](https://arxiv.org/pdf/2612.04141)

<details>
<summary>Abstract</summary>

Recent vision-language-action (VLA) models leverage pre-trained vision-language models (VLMs) for robotic manipulation, while emerging world-action models (WAMs) extend this paradigm by anticipating future world states to guide action prediction. However, existing WAMs often rely on computationally expensive future video generation, while inaccurate predictions can mislead action generation and degrade manipulation performance. To address these challenges, we introduce GateWAM, a confidence-gated world-action framework that unifies past observations, present perception, and predicted future go...

</details>

<details>
<summary>Share</summary>

```
Look Back, Look Ahead, Act Now: Bridging World Prediction and Robot Action

Recent vision-language-action (VLA) models leverage pre-trained vision-language models (VLMs) for robotic manipulation, while emerging world-action models (WAMs) extend this paradigm by anticipating future world state...

arXiv: https://arxiv.org/abs/2612.04141

#VLA #robotics
```

</details>

---

### [ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation](https://arxiv.org/abs/2612.02981)

**Authors:** Aathman Tharmasanthiran, Robin M. A. Eshraghi, Jayanth Srinivasa, Akshay Jajoo, Upinder Kaur

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.02981) | [PDF](https://arxiv.org/pdf/2612.02981)

<details>
<summary>Abstract</summary>

End-to-end vision-language-action (VLA) policies entangle high-level semantic reasoning with embodiment-specific motor control, leading to severe performance drops under scene layout or robot morphology shifts. Modular tool-calling agents decouple low-level control, yet still rely on foundation models to track task state in text transcripts, judge visual groundings, and dispatch irreversible physical motions. We contend that dependable zero-shot robot autonomy depends on moving these executive responsibilities into a dedicated runtime harness. We present ANCHOR, a verify-before-commit executiv...

</details>

<details>
<summary>Share</summary>

```
ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation

End-to-end vision-language-action (VLA) policies entangle high-level semantic reasoning with embodiment-specific motor control, leading to severe performance drops under scene layout or robot morphology shifts.

arXiv: https://arxiv.org/abs/2612.02981

#VLA #robotics
```

</details>

---

### [MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation](https://arxiv.org/abs/2612.03290)

**Authors:** Xiwen Chen, Zelin Li, Zhiruo Zhou, Yinghao Wang, Xiaojun Zhu et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03290) | [PDF](https://arxiv.org/pdf/2612.03290)

<details>
<summary>Abstract</summary>

Robot manipulation depends on metric state: object and end-effector positions and orientations in physical units. Vision-language-action models encode this information in latent features, making state errors difficult to measure or link to failures. We present MetricBridge, the first metric state interface between a frozen embodied vision-language model and a shared multi-embodiment policy. A lightweight readout head estimates state from the frozen model's features. A dynamics prediction module, learned autonomously from positions, provides controller states unavailable from images. A shared p...

</details>

<details>
<summary>Share</summary>

```
MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation

Robot manipulation depends on metric state: object and end-effector positions and orientations in physical units.

arXiv: https://arxiv.org/abs/2612.03290

#VLA #robotics
```

</details>

---

### [SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation](https://arxiv.org/abs/2612.02556)

**Authors:** Yangkun Zhu, Yifan Zhu, Chengyu Lin, Jiaqi Quan, Zilong Xie et al. (28 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.02556) | [PDF](https://arxiv.org/pdf/2612.02556)

<details>
<summary>Abstract</summary>

Generalist vision-language-action(VLA) policies can generate task-level plans, but dexterous manipulation requires adapting ongoing actions to changing contact conditions while preserving task intent. We present SageVLA-D0, an asynchronous dual-system framework that, to our knowledge, is the first VLA framework to couple a generalist task-level planner with a dedicated high-frequency interaction expert pretrained on paired end-effector pose-wrench data. We adopt a two-stage pretraining paradigm: System 1 learns coordinated arm-hand planning from human and robot trajectories with vision-languag...

</details>

<details>
<summary>Share</summary>

```
SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation

Generalist vision-language-action(VLA) policies can generate task-level plans, but dexterous manipulation requires adapting ongoing actions to changing contact conditions while preserving task intent.

arXiv: https://arxiv.org/abs/2612.02556

#VLA #robotics
```

</details>

---

### [ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement](https://arxiv.org/abs/2612.01887)

**Authors:** Xiaoya Lu, Zhichao Wu, Sukai Wang, Zeren Chen, Wenyuan Xie et al. (14 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.01887) | [PDF](https://arxiv.org/pdf/2612.01887)

<details>
<summary>Abstract</summary>

To adapt pretrained vision-language-action (VLA) policies to new environments, self-improvement methods train on rollouts collected by the policies themselves. Successful rollouts tend to come from cases the policy can already handle, leaving little direct supervision for challenging cases where it repeatedly fails. Some methods address these failures by directly correcting action trajectories, often requiring expert intervention or repeated queries to external models. To reduce the cost of policy correction, we introduce Reflective Visual Supervision for Embodied Policies (ReViSE), an iterati...

</details>

<details>
<summary>Share</summary>

```
ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement

To adapt pretrained vision-language-action (VLA) policies to new environments, self-improvement methods train on rollouts collected by the policies themselves.

arXiv: https://arxiv.org/abs/2612.01887

#VLA #robotics
```

</details>

---

### [SAGE-LabBench: A Hierarchical Benchmark for Bimanual Manipulation in Scientific Laboratory Workflows](https://arxiv.org/abs/2612.01851)

**Authors:** Hongtao Zhang, Yili Tang, Jiarui Li, Zhangrui Zhao, Qing Hu et al. (30 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.01851) | [PDF](https://arxiv.org/pdf/2612.01851)

<details>
<summary>Abstract</summary>

Reliable laboratory automation requires robot policies to coordinate material handling, apparatus manipulation, and dependent operations, yet their performance on extended physical workflows remains insufficiently characterized. We introduce SAGE-LabBench, a real-robot wet-lab benchmark comprising ten tasks across two embodiments, Flexiv Rizon 4 and Franka Research 3. The tasks span basic single-arm manipulation, precise bimanual operations, and long-horizon bimanual workflows, supported by 2,000 demonstrations totaling 53.67 h. To connect this benchmark with generalist policies, we develop Ro...

</details>

<details>
<summary>Share</summary>

```
SAGE-LabBench: A Hierarchical Benchmark for Bimanual Manipulation in Scientific Laboratory Workflows

Reliable laboratory automation requires robot policies to coordinate material handling, apparatus manipulation, and dependent operations, yet their performance on extended physical workflows remains insufficiently cha...

arXiv: https://arxiv.org/abs/2612.01851

#VLA #robotics
```

</details>

---

### [Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches](https://arxiv.org/abs/2612.01746)

**Authors:** Michal Johnson, Charith Munasinghe, Lei Fu, Jorge Peña Queralta, Thomas Michael Bohnert et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.01746) | [PDF](https://arxiv.org/pdf/2612.01746)

<details>
<summary>Abstract</summary>

Large language models (LLMs) have given rise to digital agents that plan, call tools and reflect on their own outputs. A growing number of robot frameworks transfer this pattern to long-horizon physical tasks, using a foundation model that repeatedly decides which skill, tool or subgoal to execute next while lower-level policies or traditional controllers produce the motion. This paper analyses twenty-one such agentic robot frameworks and classifies them along five design dimensions: planning structure, feedback loop, grounding, memory persistence and agent topology. Because the frameworks dif...

</details>

<details>
<summary>Share</summary>

```
Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches

Large language models (LLMs) have given rise to digital agents that plan, call tools and reflect on their own outputs.

arXiv: https://arxiv.org/abs/2612.01746

#VLA #robotics
```

</details>

---

### [Online Conformal Shielding: Safe Adaptation under Coupled Distribution Shifts](https://arxiv.org/abs/2612.10763)

**Authors:** Jaewan Choi, Yoonjae Jung, Minjae Lee, Sangdon Park

**Published:** 2026-12-07 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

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

### [When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents](https://arxiv.org/abs/2612.05412)

**Authors:** Zhecheng Hu, Yuanyi Xu, Siyu Li, Zhixu Li, Wei Wang

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI, cs.CL | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.05412) | [PDF](https://arxiv.org/pdf/2612.05412)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) agents in 3D games condition each step on recent video frames and their own past actions to sustain motion across occlusions. When the scene changes abruptly, however, those past actions can override current vision: in Minecraft, an agent can note that a target vanished and still emit repeated attack commands. Studying three open VLA backbones from 2B to 9B parameters, we find that late hidden states still linearly encode visual target direction, yet a small set of late Softmax attention heads drives stale-action repetition. On identical camera-turn clips in fine-t...

</details>

<details>
<summary>Share</summary>

```
When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents

Vision-language-action (VLA) agents in 3D games condition each step on recent video frames and their own past actions to sustain motion across occlusions.

arXiv: https://arxiv.org/abs/2612.05412

#VLA #robotics
```

</details>

---

### [Scaling Neural Network Verification with Distributed $αβ$-CROWN](https://arxiv.org/abs/2612.06067)

**Authors:** Lei Huang, Yifei Li, Xuanle Li, Raghav Chandrasekar, Robert Bates et al. (9 authors)

**Published:** 2026-12-03 | **Categories:** cs.AI, cs.DC | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.06067) | [PDF](https://arxiv.org/pdf/2612.06067)

<details>
<summary>Abstract</summary>

Neural network verification provides formal guarantees on model behavior, yet hard verification problems still take hours to days because state-of-the-art verifiers cannot make effective use of the many GPUs available today. The core components in neural network verifiers, including bound propagation and branch-and-bound, are challenging for scaling: bound propagation produces linear bounds far larger than the network itself, and branch-and-bound explores a search tree that is unpredictable and revealed only at runtime. We present Distributed $αβ$-CROWN, which parallelizes bound propagation ac...

</details>

<details>
<summary>Share</summary>

```
Scaling Neural Network Verification with Distributed $αβ$-CROWN

Neural network verification provides formal guarantees on model behavior, yet hard verification problems still take hours to days because state-of-the-art verifiers cannot make effective use of the many GPUs available...

arXiv: https://arxiv.org/abs/2612.06067

#VLA #robotics
```

</details>

---

### [World-as-Prompt: Rewriting Robot Observations for Robust Policy Execution](https://arxiv.org/abs/2612.03472)

**Authors:** Jianjie Fang, Ziyou Wang, Yichun Zheng, Zhaolu Wang, Rongze Tang et al. (11 authors)

**Published:** 2026-12-02 (updated 2026-12-05) | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.03472) | [PDF](https://arxiv.org/pdf/2612.03472)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) and world-action model (WAM) policies can fail at familiar tasks when lighting, sensor noise, object color, or workspace texture changes. Collecting action-labeled trajectories and retraining policies across visual conditions is time-consuming. Even a policy trained on individual variations may fail on new combinations. Agent or planner wrappers still leave the shifted observation in the control loop. We introduce World-as-Prompt (WAP), which uses an in-domain reference image and a structured appearance description to specify the visual world a frozen policy expect...

</details>

<details>
<summary>Share</summary>

```
World-as-Prompt: Rewriting Robot Observations for Robust Policy Execution

Vision-language-action (VLA) and world-action model (WAM) policies can fail at familiar tasks when lighting, sensor noise, object color, or workspace texture changes.

arXiv: https://arxiv.org/abs/2612.03472

#VLA #robotics
```

</details>

---

### [VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning](https://arxiv.org/abs/2612.03148)

**Authors:** Teng Wang, Teng Yan, Zhenchao Qi, Beibei Du, Bingzhuo Zhong

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.03148) | [PDF](https://arxiv.org/pdf/2612.03148)

<details>
<summary>Abstract</summary>

Multi-view environmental change detection is challenging because viewpoint variation introduces severe projection ambiguity and makes direct 2D comparison unreliable. Existing methods either depend on viewpoint-sensitive image differencing or model all scene changes jointly, which often entangles deletion and addition cues in 3D. We present VLA-ED(\textbf{V}iew-\textbf{L}evel \textbf{A}symmetric \textbf{E}nvironmental \textbf{D}etection), a 3D Gaussian Splatting based framework that formulates change detection as an asymmetric decomposition problem. The method first reconstructs a reference sc...

</details>

<details>
<summary>Share</summary>

```
VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning

Multi-view environmental change detection is challenging because viewpoint variation introduces severe projection ambiguity and makes direct 2D comparison unreliable.

arXiv: https://arxiv.org/abs/2612.03148

#VLA #robotics
```

</details>

---

### [SCAR: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation](https://arxiv.org/abs/2612.01225)

**Authors:** Zhifeng Rao, Xiaoyu Guo, Bo Ren, Zhen Tian, Min Wang et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.01225) | [PDF](https://arxiv.org/pdf/2612.01225)

<details>
<summary>Abstract</summary>

Executable code policies offer a transparent representation for robot manipulation, yet multi-stage tasks often fail when an action completes locally while leaving the physical workspace unready for the next step. We introduce SCAR, a framework that combines stage contracts with feedback-driven policy adaptation and refinement across simulation, physical hardware, and trajectory generation. SCAR binds manipulation skills to typed interfaces and state predicates in a central registry. In its stage-ready runtime, stage transitions are governed by typed receipts that certify completed subgoals an...

</details>

<details>
<summary>Share</summary>

```
SCAR: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation

Executable code policies offer a transparent representation for robot manipulation, yet multi-stage tasks often fail when an action completes locally while leaving the physical workspace unready for the next step.

arXiv: https://arxiv.org/abs/2612.01225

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

### [Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures](https://arxiv.org/abs/2612.05836)

**Authors:** Xing Gao, Jiantong Chen, Zihou Zhu, Yude Zou, Xinyu Li et al. (24 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.05836) | [PDF](https://arxiv.org/pdf/2612.05836)

<details>
<summary>Abstract</summary>

Completing a manipulation sequence does not guarantee wet-lab task success: an agent may still spill a reagent, miss a target mass, or overshoot a titration endpoint. We therefore introduce a 20-task dual-arm simulation benchmark, called WET-OP Bench, which couples manipulation with evolving experimental states. Tasks are organized around laboratory operations composed of shared atomic manipulation skills, spanning basic operations and experimental procedures of varying horizons. Task-specific demonstrations are provided for fourteen tasks, while six are held out to assess zero-shot generaliza...

</details>

<details>
<summary>Share</summary>

```
Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures

Completing a manipulation sequence does not guarantee wet-lab task success: an agent may still spill a reagent, miss a target mass, or overshoot a titration endpoint.

arXiv: https://arxiv.org/abs/2612.05836

#VLA #robotics
```

</details>

---

### [CASC: Cross-Attention Safety Critic for Failure Prediction and Mitigation](https://arxiv.org/abs/2612.04466)

**Authors:** William Sharpless, Apoorva Sharma, Edward Schmerling, Karen Leung, Asher James Hancock et al. (11 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.04466) | [PDF](https://arxiv.org/pdf/2612.04466)

<details>
<summary>Abstract</summary>

A generalist policy must continuously navigate a diverse range of hazards under uncertainty and latency. Yet, state-of-the-art driving foundation models exhibit collision rates that are orders of magnitude higher than those of humans. Moreover, existing methods treat failure as the binary complement of success, obscuring differences in severity and frequency. We investigate whether a VLA forecasts its own safety failures from the latent state of its underlying VLM, enabling proactive failure prediction and mitigation. To investigate this, we introduce the Cross-Attention Safety Critic (CASC),...

</details>

<details>
<summary>Share</summary>

```
CASC: Cross-Attention Safety Critic for Failure Prediction and Mitigation

A generalist policy must continuously navigate a diverse range of hazards under uncertainty and latency.

arXiv: https://arxiv.org/abs/2612.04466

#VLA #robotics
```

</details>

---

### [Feed the Hungriest Robot First, but Not All at Once: De-synchronising Uploads for Robot Fleets Sharing Wi-Fi and an Edge GPU](https://arxiv.org/abs/2612.03963)

**Authors:** Yichiet Aun, Fan Li, Shengbang Zhou, Soung-Yue Liew

**Published:** 2026-12-02 | **Categories:** cs.NI, cs.DC, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.03963) | [PDF](https://arxiv.org/pdf/2612.03963)

<details>
<summary>Abstract</summary>

Robot fleets that share an edge GPU must coordinate observation uploads with batched inference and buffered action execution. GPU batching can align the depletion times of robot action buffers, causing the next observations to be uploaded together. On a shared Wi-Fi channel, these bursts create correlated transfer delays that a fixed per-robot network model does not capture. We investigate this interaction in an event-driven 802.11ax and TCP simulation parameterised by published L40S inference latencies and the observation payloads of open VLA serving software. With uncompressed observations,...

</details>

<details>
<summary>Share</summary>

```
Feed the Hungriest Robot First, but Not All at Once: De-synchronising Uploads for Robot Fleets Sharing Wi-Fi and an Edge GPU

Robot fleets that share an edge GPU must coordinate observation uploads with batched inference and buffered action execution.

arXiv: https://arxiv.org/abs/2612.03963

#VLA #robotics
```

</details>

---

### [Action from a Reference Image](https://arxiv.org/abs/2612.03827)

**Authors:** Yuhan Qi, Chiacheng Chang, Shijie Zhang, Ruoxi Du, Kairui Zhou et al. (11 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.03827) | [PDF](https://arxiv.org/pdf/2612.03827)

<details>
<summary>Abstract</summary>

Natural language alone is often insufficient to precisely specify embodied tasks, especially operations such as excavation that lack well-defined target objects. To address this limitation, we employ reference images as a versatile prompting modality for specifying spatial regions, objects, and semantic categories. We present RefWAM, a WAMbased framework that translates reference images into executable actions. Through temporally elastic buffer and stage action trend, the framework integrates an imageediting model with a world-action model (WAM), while goal-state information tracks task progre...

</details>

<details>
<summary>Share</summary>

```
Action from a Reference Image

Natural language alone is often insufficient to precisely specify embodied tasks, especially operations such as excavation that lack well-defined target objects.

arXiv: https://arxiv.org/abs/2612.03827

#VLA #robotics
```

</details>

---

### [CoIntent: A Mixture of Intent-Skill Experts for Vision-Language Robotic Manipulation](https://arxiv.org/abs/2612.00805)

**Authors:** Min-Jae Kim, ChangJu Lee, Seongmin Kim, Jinuk Jeong, Jaeyoung Han et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.00805) | [PDF](https://arxiv.org/pdf/2612.00805)

<details>
<summary>Abstract</summary>

Many real-world manipulation tasks require a robot to satisfy several control objectives at once, and their relative importance changes as the task progresses. Hierarchical policies that execute one stage-wise skill at a time fix this balance inside each skill, so every new combination of objectives requires new demonstrations. We present CoIntent, which defines Intent Skills that each address a single control objective and uses a Skill Router to mix them with state-dependent continuous weights. Intent Skills are trained with reinforcement learning, reused across tasks, and added to the librar...

</details>

<details>
<summary>Share</summary>

```
CoIntent: A Mixture of Intent-Skill Experts for Vision-Language Robotic Manipulation

Many real-world manipulation tasks require a robot to satisfy several control objectives at once, and their relative importance changes as the task progresses.

arXiv: https://arxiv.org/abs/2612.00805

#VLA #robotics
```

</details>

---

### [EnterCity: Observation-Grounded Generation of Enterable Cities with Shared BIM Interfaces](https://arxiv.org/abs/2612.02984)

**Authors:** Jiahui Sun, Ran Bi, Yifei Liu, Xiaolong Zhou, Yuanqi Li et al. (10 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.02984) | [PDF](https://arxiv.org/pdf/2612.02984)

<details>
<summary>Abstract</summary>

Existing 3D city generators typically produce sealed shells, while indoor methods generate isolated rooms or rely on scene switching. Consequently, these methods struggle to support continuous navigation and physical simulation across indoor-outdoor boundaries. We present EnterCity, the first framework to generate physically enterable multi-floor cities from sparse aerial views. Its core is a shared programmatic Building Information Modeling (BIM) shell, whose watertight parts and real through-cut openings define facade geometry and material boundaries outwardly and constrain interiors inwardl...

</details>

<details>
<summary>Share</summary>

```
EnterCity: Observation-Grounded Generation of Enterable Cities with Shared BIM Interfaces

Existing 3D city generators typically produce sealed shells, while indoor methods generate isolated rooms or rely on scene switching.

arXiv: https://arxiv.org/abs/2612.02984

#VLA #robotics
```

</details>

---

### [GESTO: Can Robot Policies Act on What We Mean, Not Just What We Say?](https://arxiv.org/abs/2612.01063)

**Authors:** Zichen Wei, Rihong Yan, Ping Zhang, Wulong Liu, Tingyu Ye et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.01063) | [PDF](https://arxiv.org/pdf/2612.01063)

<details>
<summary>Abstract</summary>

Human instructions are often multimodal: people pair words such as "put that there" with gestures specifying objects, step orders, sets, or motion constraints. Because the gesture ends before the robot moves, a policy must interpret words and gesture together and retain the constraint until execution. Standard benchmarks state the full task in words, hiding that most vision-language-action policies condition on their latest observation alone. We introduce GESTO, 27 simulated dual-arm tasks in which a rendered hand gesture supplies the object, order, set, or motion constraint left open by the w...

</details>

<details>
<summary>Share</summary>

```
GESTO: Can Robot Policies Act on What We Mean, Not Just What We Say?

Human instructions are often multimodal: people pair words such as "put that there" with gestures specifying objects, step orders, sets, or motion constraints.

arXiv: https://arxiv.org/abs/2612.01063

#VLA #robotics
```

</details>

---
