# Vision-Language-Action Models

Papers on VLAs and vision-language-action architectures for robotics.

**Last updated:** 2026-12-04 10:51 UTC

**Papers shown:** 167 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models](https://arxiv.org/abs/2612.05733)

**Authors:** Simon Sukup, Albert Wilcox, Giuliano Albanese, Carl Brander, Isar Meijer et al. (8 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page; code repo; posted in last 2 days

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

### [ReCal-VLA: Sample-Efficient VLA Reinforcement Learning via Replay-Calibrated World-Model Mixing](https://arxiv.org/abs/2611.41252)

**Authors:** Xiaowen Chang, Haoming Xu, Yiqi Deng, Yaqing Xu, Xiurui Guo et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page; code repo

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

### [S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models](https://arxiv.org/abs/2612.06133)

**Authors:** Jiahang Bai, Leyang Wang, Zixuan Huang, Wenxuan Guo, Xutao Sun et al. (10 authors)

**Published:** 2026-12-03 | **Categories:** cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page; posted in last 2 days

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

### [When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT](https://arxiv.org/abs/2612.05650)

**Authors:** Aniello Raffaele Patrone

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo; posted in last 2 days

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

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; code repo; posted in last 2 days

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

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.CL | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page; posted in last 2 days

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

### [SkilledVLA: Integrating Classical Skills into Vision-Language-Action Models](https://arxiv.org/abs/2611.41634)

**Authors:** Rumi Loghmani, Mohamed Kari, Dong-Ki Kim, Y. Isabel Liu, Shayegan Omidshafiei et al. (6 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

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

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; code repo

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

### [AIRoA MoMa: A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conversion, and VLA Pre-Training](https://arxiv.org/abs/2611.40310)

**Authors:** Ryosuke Takanami, Petr Khrapchenkov, Jumpei Arima, Takuya Okubo, Genki Sano et al. (19 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40310) | [PDF](https://arxiv.org/pdf/2611.40310) | [Project Page](https://research.airoa.io/publications/moma/)

<details>
<summary>Abstract</summary>

Robot policies are often pre-trained on diverse real-world demonstrations and then fine-tuned for individual tasks. For mobile manipulation tasks such as shelf restocking, demonstrations must capture both base motion and object handling. Collecting such data across sites requires consistent procedures, yet a finished dataset reveals little about how demonstrations were recorded, checked, and selected for training. We present the AIRoA MoMa (Mobile Manipulation) platform, which we used to collect over 80,000 hours of teleoperation data with 56 Toyota Human Support Robots across eight sites. We...

</details>

<details>
<summary>Share</summary>

```
AIRoA MoMa: A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conversion, and VLA Pre-Training

Robot policies are often pre-trained on diverse real-world demonstrations and then fine-tuned for individual tasks.

arXiv: https://arxiv.org/abs/2611.40310
Project page: https://research.airoa.io/publications/moma/

#VLA #robotics
```

</details>

---

### [CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation](https://arxiv.org/abs/2611.37948)

**Authors:** Yaobo Liang, Lin Luo, Chengtang Yao, Zhenhua Liu, Xi Chen et al. (24 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37948) | [PDF](https://arxiv.org/pdf/2611.37948) | [Project Page](https://microsoft.github.io/CogACT2)

<details>
<summary>Abstract</summary>

Since the emergence of vision-language-action (VLA) models, research in generalist robot manipulation has increasingly focused on more complex models, incorporating diverse priors and broader modeling frameworks. While they have delivered increasingly strong results, we investigate how far a simple, general-purpose VLA architecture can go through effective supervision and pretraining. We present CogACT2, a deliberately simple VLA model for generalist robot manipulation. Our model combines a vision-language model with an action transformer and contains only 2.4B total parameters. We curate hete...

</details>

<details>
<summary>Share</summary>

```
CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation

Since the emergence of vision-language-action (VLA) models, research in generalist robot manipulation has increasingly focused on more complex models, incorporating diverse priors and broader modeling frameworks.

arXiv: https://arxiv.org/abs/2611.37948
Project page: https://microsoft.github.io/CogACT2

#VLA #robotics
```

</details>

---

### [SAGE-3D: Semantic-Aware 3D Representations for Generalizable Vision-Language-Action Models](https://arxiv.org/abs/2611.36815)

**Authors:** Pengxiang Ding, Xuanxuan An, Kexian Yu, Haoying Wang, Minghui Lin et al. (11 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.36815) | [PDF](https://arxiv.org/pdf/2611.36815) | [Project Page](https://sage3d-vla.github.io/)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models have shown strong potential for language-conditioned robotic manipulation, but their reliance on 2D visual backbones limits precise reasoning about depth, spatial relations, and contact-rich actions. We propose SAGE-3D, a semantic-aware 3D VLA framework that aligns geometric structure with task semantics for instruction-conditioned action prediction. Motivated by representation analysis, our key insight is that effective 3D VLA policies require both transferable geometric cues and instruction-relevant semantic grounding: geometry should not be injected as an...

</details>

<details>
<summary>Share</summary>

```
SAGE-3D: Semantic-Aware 3D Representations for Generalizable Vision-Language-Action Models

Vision-Language-Action (VLA) models have shown strong potential for language-conditioned robotic manipulation, but their reliance on 2D visual backbones limits precise reasoning about depth, spatial relations, and con...

arXiv: https://arxiv.org/abs/2611.36815
Project page: https://sage3d-vla.github.io/

#VLA #robotics
```

</details>

---

### [Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA](https://arxiv.org/abs/2612.04922)

**Authors:** Canyu Chen, Yuguang Yang, Jianing Pang, Zhewen Tan, Cheng Chi et al. (12 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page; posted in last 2 days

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

### [GWMDriveVLA: A Comprehensive Benchmark for Driving Vision-Language-Action Models](https://arxiv.org/abs/2611.40897)

**Authors:** Pinhan Fu, Xianda Guo, Qian Zhou, Ruijie Luo, Jian Liang et al. (7 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40897) | [PDF](https://arxiv.org/pdf/2611.40897) | [Code](https://github.com/GWM-Drive-Research/GWMDriveVLA)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving, bringing the world knowledge and reasoning of large vision-language models to safety-critical trajectory planning, yet their reliability when cameras blur, darken, or compress remains poorly understood. It is unclear which design choices yield both accuracy and robustness, as methods differ in inputs, training recipes, and evaluation code, while clean benchmark scores reveal little about performance under corruption. We introduce GWMDriveVLA, a unified codebase and benchmark for driving VLAs that n...

</details>

<details>
<summary>Share</summary>

```
GWMDriveVLA: A Comprehensive Benchmark for Driving Vision-Language-Action Models

Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving, bringing the world knowledge and reasoning of large vision-language models to safety-critical trajectory planning, yet t...

arXiv: https://arxiv.org/abs/2611.40897
Code: https://github.com/GWM-Drive-Research/GWMDriveVLA

#VLA #robotics
```

</details>

---

### [Introspective Features for Failure Prediction in Vision-Language-Action Models](https://arxiv.org/abs/2612.06308)

**Authors:** Ziyao Shangguan, Ann Song, Tesca Fitzgerald

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; code repo; posted in last 2 days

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

### [iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation](https://arxiv.org/abs/2612.00389)

**Authors:** Miguel Rojas, Mauricio Araya

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.00389) | [PDF](https://arxiv.org/pdf/2612.00389) | [Project Page](https://camada-utfsm.github.io/icub-lerobot/)

<details>
<summary>Abstract</summary>

The emergence of autonomous skills in humanoid robots requires a deep integration of multimodal sensory streams and motor control. We present iCub-LeRobot, an open-source framework designed to advance cognitive developmental robotics by bridging the iCub humanoid with the modern LeRobot ecosystem. While the architecture is designed to support MuJoCo, Gazebo, and real-world environments, we validate our pipeline through a single-arm proof-of-concept in MuJoCo. By providing a low-cost VR teleoperation interface, our system enables the generation of contact-rich, action-contingent datasets. The f...

</details>

<details>
<summary>Share</summary>

```
iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation

The emergence of autonomous skills in humanoid robots requires a deep integration of multimodal sensory streams and motor control.

arXiv: https://arxiv.org/abs/2612.00389
Project page: https://camada-utfsm.github.io/icub-lerobot/

#VLA #robotics
```

</details>

---

### [Two Bits per Weight, One Demo per Task: Data-Efficient W2A4 Quantization of VLA Models](https://arxiv.org/abs/2611.41603)

**Authors:** Xuhong Qiu, Zhuoyu Wu, Qiawei Zheng, Wenhui Ou

**Published:** 2026-11-30 (updated 2026-12-02) | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; code repo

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

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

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

### [QuadArm-VLA: Shaping Vision-Language-Action Systems for General Quadrupedal Whole-Body Loco-Manipulation](https://arxiv.org/abs/2611.40244)

**Authors:** Zhiming Xu, Xu Li, Yi Zou, Lei Zhao, Jiawei He

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40244) | [PDF](https://arxiv.org/pdf/2611.40244) | [Project Page](https://quadarm-vla.github.io/)

<details>
<summary>Abstract</summary>

Autonomous quadrupedal loco-manipulation systems remain underexplored. Extending humanoid vision-language-action (VLA) pipelines is not straightforward, as this composite embodiment has no direct kinematic counterpart from which motion references can be retargeted. This raises two open questions: how an arm-body-coordinated whole-body controller should be derived, and how it should be bridged with a VLA policy using an appropriate action representation. Our key insight is that coordination discovery and execution can be separated. We first train a whole-body controller that discovers arm-body...

</details>

<details>
<summary>Share</summary>

```
QuadArm-VLA: Shaping Vision-Language-Action Systems for General Quadrupedal Whole-Body Loco-Manipulation

Autonomous quadrupedal loco-manipulation systems remain underexplored.

arXiv: https://arxiv.org/abs/2611.40244
Project page: https://quadarm-vla.github.io/

#VLA #robotics
```

</details>

---

### [Compatibility-Conditioned Policy Preservation for Continual Vision-Language-Action Learning](https://arxiv.org/abs/2611.38725)

**Authors:** Li-Jun Zhao, Haowen Xiao, Haoqian Wang, Bairan Zhang, Shizhe Zhang et al. (8 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.38725) | [PDF](https://arxiv.org/pdf/2611.38725) | [Project Page](https://legenddddd.github.io/C2P2/)

<details>
<summary>Abstract</summary>

Continual learning of vision-language-action (VLA) models aims to preserve previously learned behaviors while acquiring new manipulation tasks, requiring a careful balance between stability and plasticity. However, conventional preservation strategies from continual learning, including experience replay and knowledge distillation, face two challenges when applied to VLA policies. Experience replay provides limited supervision over historical observation-instruction conditions, leaving potentially useful conditions without explicit preservation constraints. Meanwhile, knowledge distillation may...

</details>

<details>
<summary>Share</summary>

```
Compatibility-Conditioned Policy Preservation for Continual Vision-Language-Action Learning

Continual learning of vision-language-action (VLA) models aims to preserve previously learned behaviors while acquiring new manipulation tasks, requiring a careful balance between stability and plasticity.

arXiv: https://arxiv.org/abs/2611.38725
Project page: https://legenddddd.github.io/C2P2/

#VLA #robotics
```

</details>

---

### [InterScenes: A Multimodal Interaction-Evolution Dataset for VLA Evaluation and Safety Validation in Automated Driving](https://arxiv.org/abs/2611.38619)

**Authors:** Mengjie Tian, Xinrui Zhang, Peizhi Zhang, Guirong Zhuo, Zhuoren Li et al. (9 authors)

**Published:** 2026-11-28 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.38619) | [PDF](https://arxiv.org/pdf/2611.38619) | [Project Page](https://autonomous-dataset.github.io/InterScenes-project-page/)

<details>
<summary>Abstract</summary>

Understanding and responding to dynamic interactions is fundamental to automated driving systems (ADSs), particularly end-to-end and vision-language-action (VLA) models. However, many existing interaction-oriented datasets primarily support short-horizon motion forecasting and rarely characterize the temporal evolution of traffic interactions, including conflict formation, risk escalation, and eventual resolution. Moreover, these datasets are often trajectory-centric and lack synchronized onboard multimodal observations and physically grounded descriptions of interaction evolution, limiting th...

</details>

<details>
<summary>Share</summary>

```
InterScenes: A Multimodal Interaction-Evolution Dataset for VLA Evaluation and Safety Validation in Automated Driving

Understanding and responding to dynamic interactions is fundamental to automated driving systems (ADSs), particularly end-to-end and vision-language-action (VLA) models.

arXiv: https://arxiv.org/abs/2611.38619
Project page: https://autonomous-dataset.github.io/InterScenes-project-page/

#VLA #robotics
```

</details>

---

### [Metric-VLA: Closing the Loop Between 3D Object Pose and Action](https://arxiv.org/abs/2611.37830)

**Authors:** Weihang Li, Junwen Huang, Muayad Chalabi, Yuan Feng, Yuming Li et al. (10 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37830) | [PDF](https://arxiv.org/pdf/2611.37830) | [Project Page](https://colin-de.github.io/Metric-VLA/)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies learn diverse manipulation skills from large-scale, task-oriented datasets, yet often struggle with metric instructions such as "move the bottle 10 cm to the right". Following these commands requires tracking the object's motion and determining how much remains to reach the target, quantities that current VLAs typically leave implicit. We present Metric-VLA, which closes the loop directly between 3D object pose and action. A goal reasoner combines visual grounding with geometric composition to translate the instruction into a 3D object goal pose. Two conti...

</details>

<details>
<summary>Share</summary>

```
Metric-VLA: Closing the Loop Between 3D Object Pose and Action

Vision-language-action (VLA) policies learn diverse manipulation skills from large-scale, task-oriented datasets, yet often struggle with metric instructions such as "move the bottle 10 cm to the right".

arXiv: https://arxiv.org/abs/2611.37830
Project page: https://colin-de.github.io/Metric-VLA/

#VLA #robotics
```

</details>

---

### [Predicting Body-Part Engagement for Humanoid Loco-Manipulation](https://arxiv.org/abs/2611.37025)

**Authors:** Xinzhe Chen, Liangming Zhao, Xinyi Jiang, Shaozheng Zheng, Xue Ren et al. (9 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37025) | [PDF](https://arxiv.org/pdf/2611.37025) | [Project Page](https://impel-humanoid.github.io/)

<details>
<summary>Abstract</summary>

Humanoid loco-manipulation requires the torso, arms, wrists, hands and base to coordinate their motions throughout a task, with each part serving a distinct role and following its own timing. The prevailing approaches use vision-language-action models (VLAs) or world action models (WAMs) to generate high-dimensional whole-body actions directly from their intermediate representations. However, this paradigm leaves the action head to implicitly infer when and how strongly each body part should engage, which can limit how well VLAs and WAMs learn loco-manipulation. We propose IMPEL to explicitly...

</details>

<details>
<summary>Share</summary>

```
Predicting Body-Part Engagement for Humanoid Loco-Manipulation

Humanoid loco-manipulation requires the torso, arms, wrists, hands and base to coordinate their motions throughout a task, with each part serving a distinct role and following its own timing.

arXiv: https://arxiv.org/abs/2611.37025
Project page: https://impel-humanoid.github.io/

#VLA #robotics
```

</details>

---

### [JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models](https://arxiv.org/abs/2612.05108)

**Authors:** Zhengxin Li, Chongzhen Tian, Hui Yuan, Longyue Qian, Tao Zhou et al. (6 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits; posted in last 2 days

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

### [Learning Task Completion: Unified Training for VLA and Egocentric Video](https://arxiv.org/abs/2612.05789)

**Authors:** Binjie Zhang, Mike Zheng Shou

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-02 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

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

### [MIKU: Training-Free Adaptation of Vision-Language-Action Models via Retrieval-Augmented Flow Steering](https://arxiv.org/abs/2612.00519)

**Authors:** Kaneyoshi Hiratsuka, Satoshi Yamamori, Jun Morimoto

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2612.00519) | [PDF](https://arxiv.org/pdf/2612.00519)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies still fail under modest scene changes, yet a human who watches can often correct them on the spot; in flow-matching VLAs, the operator does so by writing a coarse direction into the sampling noise, without changing any weight. Such a correction acts only at the moment it is given, and keeping it requires fine-tuning, which delays every correction by a training run. We hypothesize that a human correction remains valid at states similar to the one where it was given, so that a robot can keep corrections as data rather than as weights and use each one from th...

</details>

<details>
<summary>Share</summary>

```
MIKU: Training-Free Adaptation of Vision-Language-Action Models via Retrieval-Augmented Flow Steering

Vision-language-action (VLA) policies still fail under modest scene changes, yet a human who watches can often correct them on the spot; in flow-matching VLAs, the operator does so by writing a coarse direction into t...

arXiv: https://arxiv.org/abs/2612.00519

#VLA #robotics
```

</details>

---

### [RAAG: Training-Free Retrieval-Augmented Action Generation Guided by Gripper--Object Geometry from Successful Experience](https://arxiv.org/abs/2611.41672)

**Authors:** Jiaqi Li, Guangming Wang, Shuntian Zheng, Zitong Zhang, Hoang Hai Pham et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; code repo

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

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

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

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

### [GRAF-VLA: Gradient-Weighted Relevance Attribution for Flow-Matching Vision-Language-Action Models](https://arxiv.org/abs/2611.40869)

**Authors:** Vidhi Agrawal, Kostas Stefanidis, Alexandros Iosifidis

**Published:** 2026-11-30 (updated 2026-12-02) | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.40869) | [PDF](https://arxiv.org/pdf/2611.40869)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models increasingly combine pretrained vision-language backbones with diffusion- or flow-matching-based action decoders, whose cross-attention is rectangular and repeatedly evaluated across denoising steps. However, existing post-hoc explainability methods do not explicitly account for this structure. We introduce GRAF-VLA, which aggregates rectangular cross-attention relevance across steps, heads, and layers, combining it with self-attention relevance and Grad x Input state attribution to produce relevance maps over visual, language, and state inputs in a single b...

</details>

<details>
<summary>Share</summary>

```
GRAF-VLA: Gradient-Weighted Relevance Attribution for Flow-Matching Vision-Language-Action Models

Vision-language-action (VLA) models increasingly combine pretrained vision-language backbones with diffusion- or flow-matching-based action decoders, whose cross-attention is rectangular and repeatedly evaluated acros...

arXiv: https://arxiv.org/abs/2611.40869

#VLA #robotics
```

</details>

---

### [RoboVerify: A Self-Verification Framework for Agentic Robotics](https://arxiv.org/abs/2611.40769)

**Authors:** Yize Liu, Jacky Kwok, Yining Hong, Luis Pabon, Jadelynn Dao et al. (11 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40769) | [PDF](https://arxiv.org/pdf/2611.40769) | [Project Page](https://roboverify.github.io/)

<details>
<summary>Abstract</summary>

Large language model (LLM) agents are a promising way to control robots, but frontier agents are costly. A hierarchical design eases this: a vision-language-action (VLA) policy (System 1) executes most manipulation steps, and a tool-using agent (System 2) takes over only when it fails. This cuts agent calls and latency, but each call stays costly: reliable frontier agents are expensive, while cheaper models fail far more often. We find that this gap is mostly one of reliability, not capability: a cheaper model can often produce the right recovery action, but a single sample is unstable. We int...

</details>

<details>
<summary>Share</summary>

```
RoboVerify: A Self-Verification Framework for Agentic Robotics

Large language model (LLM) agents are a promising way to control robots, but frontier agents are costly.

arXiv: https://arxiv.org/abs/2611.40769
Project page: https://roboverify.github.io/

#VLA #robotics
```

</details>

---

### [T4CT: Learning to Act from Test-Time Associative Memory](https://arxiv.org/abs/2611.40505)

**Authors:** Youngju Na, Sangmin Lee, Taegeun Yang, Taeyeon Kim, Sebin Lee et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40505) | [PDF](https://arxiv.org/pdf/2611.40505) | [Project Page](https://youngju-na.github.io/T4CT/)

<details>
<summary>Abstract</summary>

Vision-language-action policies can retain past cues yet fail to use them when selecting actions. Our analysis identifies one source of this gap: partially noised training actions can reveal the intended choice during flow-matching training, reducing the incentive to learn how action selection depends on memory. We propose T4CT, which trains test-time associative memory through an action readout and uses this readout to initialize flow generation. An action readout predicts a chunk from the current observation and retrieved memory without access to the noised training action. Our analysis demo...

</details>

<details>
<summary>Share</summary>

```
T4CT: Learning to Act from Test-Time Associative Memory

Vision-language-action policies can retain past cues yet fail to use them when selecting actions.

arXiv: https://arxiv.org/abs/2611.40505
Project page: https://youngju-na.github.io/T4CT/

#VLA #robotics
```

</details>

---

### [FreeAct: Demonstration-Free Robot Adaptation via Action-Grounded Generated Videos](https://arxiv.org/abs/2611.40406)

**Authors:** Zhe-Han Mo, Jia-Ning Li, Jiaxi Song, Meng-Hao Guo, Shi-Min Hu

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40406) | [PDF](https://arxiv.org/pdf/2611.40406) | [Project Page](https://freeact.pages.dev)

<details>
<summary>Abstract</summary>

Adapting pretrained Vision-Language-Action (VLA) policies to new deployment environments typically requires collecting expert demonstrations in each target domain, which is costly and difficult to scale. In this paper, we present FreeAct, a framework for demonstration-free robot adaptation that converts generated videos into physically grounded supervision. A key challenge is that generated manipulation videos, while visually plausible, often contain embodiment artifacts and kinematic inconsistencies that make direct inverse-dynamics labeling unreliable. FreeAct addresses this challenge by lea...

</details>

<details>
<summary>Share</summary>

```
FreeAct: Demonstration-Free Robot Adaptation via Action-Grounded Generated Videos

Adapting pretrained Vision-Language-Action (VLA) policies to new deployment environments typically requires collecting expert demonstrations in each target domain, which is costly and difficult to scale.

arXiv: https://arxiv.org/abs/2611.40406
Project page: https://freeact.pages.dev

#VLA #robotics
```

</details>

---

### [Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation](https://arxiv.org/abs/2611.40348)

**Authors:** Jian Deng, Yuandong Wang, Yangfu Zhu, Tao Feng, Tianyu Wo et al. (6 authors)

**Published:** 2026-11-30 (updated 2026-12-02) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.40348) | [PDF](https://arxiv.org/pdf/2611.40348) | [Project Page](https://dj9425.github.io/Eq.Bot)

<details>
<summary>Abstract</summary>

Robotic manipulation is shifting from task-specific learning towards general-purpose vision-language-action (VLA) models. Despite their strong semantic generalization, these models remain sensitive to geometric transformations such as rotations. Existing approaches introduce equivariance through specialized architectures or symmetrization, often requiring network modifications or repeated policy evaluations. Meanwhile, heterogeneous action representations across VLA architectures further complicate maintaining geometric consistency. Inspired by human spatial reasoning, we propose EqBot, a mode...

</details>

<details>
<summary>Share</summary>

```
Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation

Robotic manipulation is shifting from task-specific learning towards general-purpose vision-language-action (VLA) models.

arXiv: https://arxiv.org/abs/2611.40348
Project page: https://dj9425.github.io/Eq.Bot

#VLA #robotics
```

</details>

---

### [HUMANO: A Large-Scale Benchmark for Generalist Humanoid Loco-Manipulation](https://arxiv.org/abs/2611.41337)

**Authors:** Jiajun Fu, Shuanghao Bai, Youyi Kou, Changjing He, Baohua Yin et al. (16 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; project page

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

### [Parameter-Efficient Multi-Task Reinforcement Learning for Vision-Language-Action Models](https://arxiv.org/abs/2611.39685)

**Authors:** Xueyang Guo, Yihan Zhou, Jiayu Qu, Hongrui Zhu, Mingcong Li et al. (8 authors)

**Published:** 2026-11-29 | **Categories:** cs.LG, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "vision-language-action" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.39685) | [PDF](https://arxiv.org/pdf/2611.39685)

<details>
<summary>Abstract</summary>

Reinforcement learning (RL) post-training improves vision-language-action (VLA) models from environment feedback, yet updating the entire multimodal model is costly. Freezing the backbone and training compact adapters reduces this overhead, but how adapter design governs VLA post-training remains poorly understood. We study parameter-efficient multi-task RL post-training for VLA models under matched experimental conditions. Apparent performance gaps across adapter parameterizations stem primarily from the per-update policy step size they induce rather than from adapter capacity: a fixed learni...

</details>

<details>
<summary>Share</summary>

```
Parameter-Efficient Multi-Task Reinforcement Learning for Vision-Language-Action Models

Reinforcement learning (RL) post-training improves vision-language-action (VLA) models from environment feedback, yet updating the entire multimodal model is costly.

arXiv: https://arxiv.org/abs/2611.39685

#VLA #robotics
```

</details>

---

### [ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video](https://arxiv.org/abs/2611.39194)

**Authors:** Junli Ren, Kaixiang Yao, Junfeng Long, Tao Huang, Huayi Wang et al. (16 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.39194) | [PDF](https://arxiv.org/pdf/2611.39194) | [Project Page](https://atlas-humanoid.github.io)

<details>
<summary>Abstract</summary>

Scaling humanoid whole-body intelligence is often pursued through large-scale training of vision-language-action (VLA) or world action models (WAMs). We present ATLAS (Agentic Test-time Learning and Adaptation System), an agentic harness that edits human motion for humanoid loco-manipulation from one human video demonstration and one prompt. The harness splits the motion into navigation and interaction phases as specified by a pretrained agent, plans the navigation, and aligns each interaction phase with the target object by its affordance and perceived geometry; a frozen whole-body tracker th...

</details>

<details>
<summary>Share</summary>

```
ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video

Scaling humanoid whole-body intelligence is often pursued through large-scale training of vision-language-action (VLA) or world action models (WAMs).

arXiv: https://arxiv.org/abs/2611.39194
Project page: https://atlas-humanoid.github.io

#VLA #robotics
```

</details>

---

### [RT$^2$C: Closing the Tactile Feedback Loop in Real-Time Chunking for Dexterous Manipulation](https://arxiv.org/abs/2611.38170)

**Authors:** Xingyu Ji, Tutian Tang, Wanli Xing, Wensi Huang, Cewu Lu et al. (7 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.38170) | [PDF](https://arxiv.org/pdf/2611.38170) | [Project Page](https://jxyjxyw.github.io/RT2C)

<details>
<summary>Abstract</summary>

Dexterous manipulation demands rapid, continuous adaptation to changing contact forces, yet current vision-language-action (VLA) models with chunked execution struggle to respond to tactile feedback within an action chunk. When per-step tactile refinement is introduced into asynchronous real-time chunking (RTC), the executed actions can diverge from the fixed action prefix used to condition an incoming plan, risking discontinuities at chunk boundaries. We present RT$^2$C, which equips a frozen backbone with a lightweight Reflexive Tactile Module (RTM) to close the tactile feedback loop within...

</details>

<details>
<summary>Share</summary>

```
RT$^2$C: Closing the Tactile Feedback Loop in Real-Time Chunking for Dexterous Manipulation

Dexterous manipulation demands rapid, continuous adaptation to changing contact forces, yet current vision-language-action (VLA) models with chunked execution struggle to respond to tactile feedback within an action c...

arXiv: https://arxiv.org/abs/2611.38170
Project page: https://jxyjxyw.github.io/RT2C

#VLA #robotics
```

</details>

---

### [How Much Has Embodied AI Progressed? A Meta-Analysis on Robot Manipulation Benchmarks vs. VLA, WAM, and LLM Agents](https://arxiv.org/abs/2611.37509)

**Authors:** Gang Yang, Nigel Jian Wei Goh, Shuo Sun, Christina Dao Wen Lee, Xinru Wang et al. (9 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.37509) | [PDF](https://arxiv.org/pdf/2611.37509)

<details>
<summary>Abstract</summary>

Robot manipulation policies, from vision-language-action models (VLAs) and world-action models (WAMs) to, most recently, large language model (LLM) agents, now improve within months. However, each benchmark separates them only over a narrow range: older benchmarks saturate, while on newer ones most policies score in the single digits, so policies evaluated on different benchmarks cannot be compared and the pace of progress cannot be measured. We place policy capabilities and task difficulties from different benchmarks on one Elo scale, linking the benchmarks through the policies they share, as...

</details>

<details>
<summary>Share</summary>

```
How Much Has Embodied AI Progressed? A Meta-Analysis on Robot Manipulation Benchmarks vs. VLA, WAM, and LLM Agents

Robot manipulation policies, from vision-language-action models (VLAs) and world-action models (WAMs) to, most recently, large language model (LLM) agents, now improve within months.

arXiv: https://arxiv.org/abs/2611.37509

#VLA #robotics
```

</details>

---

### [SciGenesis: Building Executable Scientific Worlds for Embodied Intelligence](https://arxiv.org/abs/2611.36784)

**Authors:** Rui Li, Zixuan Hu, Fucheng Cai, Chenxi Li, Zhangrui Zhao et al. (11 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★★☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.36784) | [PDF](https://arxiv.org/pdf/2611.36784) | [Project Page](https://rui-li023.github.io/scigenesis-site)

<details>
<summary>Abstract</summary>

AI scientists can already search the literature, propose hypotheses and design experiments, yet wet-lab execution still largely depends on human researchers. Embodied agents could take over these complex, repetitive operations, but training them directly on real instruments is risky, making simulation a practical alternative. Existing simulation assets, however, primarily target household settings and lack realistic instrument behavior. To address this critical gap, we present SciGenesis, a library of 500 high-quality scientific instrument assets across five disciplines: general laboratory wor...

</details>

<details>
<summary>Share</summary>

```
SciGenesis: Building Executable Scientific Worlds for Embodied Intelligence

AI scientists can already search the literature, propose hypotheses and design experiments, yet wet-lab execution still largely depends on human researchers.

arXiv: https://arxiv.org/abs/2611.36784
Project page: https://rui-li023.github.io/scigenesis-site

#VLA #robotics
```

</details>

---

### [DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models](https://arxiv.org/abs/2612.06007)

**Authors:** Lin Sha, Qinghai Miao, Min Huang, Wei Ji, Chaoyang Zhao et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits; posted in last 2 days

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

### [VLA$^3$: Towards Native Spatial Super-Sensing in Vision Language Action Model](https://arxiv.org/abs/2611.40705)

**Authors:** Ziyang Liu, Jamie Tang, Yongyao Jiang, Tian Lan, Hongbin Xu et al. (13 authors)

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.40705) | [PDF](https://arxiv.org/pdf/2611.40705)

<details>
<summary>Abstract</summary>

Built upon remarkable advances in large language models (LLM) and vision-language models (VLM), vision-language-action (VLA) models have emerged as a central research paradigm, inheriting extensive visual-language knowledge to enhance robotic generalization. However, their reliance on pure 2D data inherently constrains spatial reasoning for the 3D physical world, leading to insufficient spatial understanding that hinders dexterous fine-grained manipulation in complex environments. Existing solutions (using raw 3D data, auxiliary geometric models, or text-based 3D reasoning data) remain constra...

</details>

<details>
<summary>Share</summary>

```
VLA$^3$: Towards Native Spatial Super-Sensing in Vision Language Action Model

Built upon remarkable advances in large language models (LLM) and vision-language models (VLM), vision-language-action (VLA) models have emerged as a central research paradigm, inheriting extensive visual-language kno...

arXiv: https://arxiv.org/abs/2611.40705

#VLA #robotics
```

</details>

---

### [Abstractions for Scaling Reinforcement Learning in JAX](https://arxiv.org/abs/2611.41000)

**Authors:** Noah Farr

**Published:** 2026-11-30 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.41000) | [PDF](https://arxiv.org/pdf/2611.41000) | [Code](https://github.com/noahfarr/boonta)

<details>
<summary>Abstract</summary>

Reinforcement learning (RL) is no longer confined to games and simulated control but has become central to the post-training of large language and vision-language-action models. We present boonta, a distributed RL library in JAX that unifies these settings under one set of abstractions, which keep the techniques for scaling out of algorithms and environments. Its training loops, networks and data sources provide multi-GPU training, asynchronous collection, reduced precision and custom kernels, so the same algorithm implementation runs from CartPole to the post-training of a language model. PPO...

</details>

<details>
<summary>Share</summary>

```
Abstractions for Scaling Reinforcement Learning in JAX

Reinforcement learning (RL) is no longer confined to games and simulated control but has become central to the post-training of large language and vision-language-action models.

arXiv: https://arxiv.org/abs/2611.41000
Code: https://github.com/noahfarr/boonta

#VLA #robotics
```

</details>

---

### [Next-WAM: Any-to-any World Action Model for Robotic Manipulation](https://arxiv.org/abs/2612.05971)

**Authors:** Dongming Wu, Xilin He, Yijia Fan, Hangjian Ye, Jiaxu Wang et al. (13 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in title; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in title; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.02290) | [PDF](https://arxiv.org/pdf/2612.02290) | [Project Page](https://gigaevo-robotics.github.io)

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
Project page: https://gigaevo-robotics.github.io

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

### [Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections](https://arxiv.org/abs/2611.41730)

**Authors:** Jae Hun Hwang, Yechan Seo, Hong-In Won

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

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

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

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

**Published:** 2026-11-30 (updated 2026-12-01) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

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

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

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

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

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

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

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

### [MOSAIC-VLA: Merged Visual Tokens Need Their Weight Back](https://arxiv.org/abs/2611.40787)

**Authors:** Jinghao Zhou, Qichen Tan, Xiaojie Zhang, Ziyi Liu, Jiajie Xu et al. (9 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.40787) | [PDF](https://arxiv.org/pdf/2611.40787)

<details>
<summary>Abstract</summary>

Visual token merging accelerates vision-language-action (VLA) policies but can reduce the attention allocated to retained visual information. A representative of multiple patches contributes only one attention key, reducing the region's attention weight relative to unchanged nonvisual tokens. We identify this effect as readout dilution and isolate its impact on closed-loop control in $π_{0.5}$ and OpenVLA-OFT. Reducing visual attention while retaining all tokens roughly halves LIBERO success. Conversely, adding the log member count to uniformly merged tokens' attention logits raises $π_{0.5}$...

</details>

<details>
<summary>Share</summary>

```
MOSAIC-VLA: Merged Visual Tokens Need Their Weight Back

Visual token merging accelerates vision-language-action (VLA) policies but can reduce the attention allocated to retained visual information.

arXiv: https://arxiv.org/abs/2611.40787

#VLA #robotics
```

</details>

---

### [PruneCheck: Closed-Loop Selection for Safe Pruning of Vision-Language-Action Policies](https://arxiv.org/abs/2611.40453)

**Authors:** Duy Tran Thanh, Thien-Phuc Doan, Long Nguyen-Vu, Ngo Tan Vu Khanh

**Published:** 2026-11-30 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.40453) | [PDF](https://arxiv.org/pdf/2611.40453)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies achieve strong results in robot manipulation. Their size makes deployment on robot hardware costly, so they are pruned. Current methods select the components to remove with importance scores borrowed from language-model pruning. These scores are computed without running the policy. They can select components that the closed-loop policy cannot run without. One aggregate success rate does not reveal this error. We propose PruneCheck, a closed-loop pruning framework that selects the components to keep by paired ablation instead of by score. Cheap scores only...

</details>

<details>
<summary>Share</summary>

```
PruneCheck: Closed-Loop Selection for Safe Pruning of Vision-Language-Action Policies

Vision-language-action (VLA) policies achieve strong results in robot manipulation.

arXiv: https://arxiv.org/abs/2611.40453

#VLA #robotics
```

</details>

---

### [Rewarding Success as Risk: Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard](https://arxiv.org/abs/2611.39445)

**Authors:** Penghao Jiang

**Published:** 2026-11-29 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.39445) | [PDF](https://arxiv.org/pdf/2611.39445)

<details>
<summary>Abstract</summary>

Safety leaderboards for vision-language-action (VLA) models rank policies by cumulative safety cost, treating the evaluator as fixed even though code changes across releases. We audit the VLA-Arena leaderboard and uncover a systematic defect in the Fall predicate of its released evaluator that makes safety cost rise with task success. Under a null policy that never moves the robot, the released evaluator judges 0.867 [95% CI 0.849, 0.883] of teapot object-trials and all 1,950 static-object trials as fallen across 5 of the 8 Fall-bearing cells (2 of 3 suites), while the current evaluator flags...

</details>

<details>
<summary>Share</summary>

```
Rewarding Success as Risk: Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard

Safety leaderboards for vision-language-action (VLA) models rank policies by cumulative safety cost, treating the evaluator as fixed even though code changes across releases.

arXiv: https://arxiv.org/abs/2611.39445

#VLA #robotics
```

</details>

---

### [Decodable Targets but Incorrect Actions: Improving Sequencing Generalization of a VLA Policy with Sharpness-Aware Fine-Tuning](https://arxiv.org/abs/2611.39429)

**Authors:** Yeongseok An, Junhyoung Ha

**Published:** 2026-11-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.39429) | [PDF](https://arxiv.org/pdf/2611.39429)

<details>
<summary>Abstract</summary>

A vision-language-action policy can select the wrong next object even when the instructed target remains decodable from its backbone and VL-adapter states. We study this mismatch in GR00T N1.7 on three-cube sequencing, holding out red--green--blue (RGB) while fine-tuning five other orderings; the only red-first training ordering continues to blue, whereas RGB requires green. Under AdamW at 20,000 updates, held-out RGB succeeds in 65% of rollouts against an 86.6% seen-ordering mean, with wrong-blue second placements in 20% of rollouts. In the 10,000-update AdamW checkpoint used for representati...

</details>

<details>
<summary>Share</summary>

```
Decodable Targets but Incorrect Actions: Improving Sequencing Generalization of a VLA Policy with Sharpness-Aware Fine-Tuning

A vision-language-action policy can select the wrong next object even when the instructed target remains decodable from its backbone and VL-adapter states.

arXiv: https://arxiv.org/abs/2611.39429

#VLA #robotics
```

</details>

---

### [GenVLA: Execution-Conditioned Parameter Generation for Vision-Language-Action Policies](https://arxiv.org/abs/2611.39395)

**Authors:** Zhaofeng Hu, Leyao Wang, Minghui Wu, Tianyu Fu, Chenxu Zhao et al. (12 authors)

**Published:** 2026-11-29 (updated 2026-12-01) | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.39395) | [PDF](https://arxiv.org/pdf/2611.39395)

<details>
<summary>Abstract</summary>

Pretrained Vision-Language-Action (VLA) models provide a powerful foundation for robot manipulation, yet adapting them to heterogeneous control demands remains challenging. Such heterogeneity arises not only across tasks but also within individual executions, where manipulation transitions through approach, grasping, transport, and placement, each requiring distinct control behaviors. Conventional low-rank adaptation (LoRA) relies on static parameter updates, while temporally adaptive variants remain constrained by predefined conditioning structures. We introduce GenVLA, an execution-condition...

</details>

<details>
<summary>Share</summary>

```
GenVLA: Execution-Conditioned Parameter Generation for Vision-Language-Action Policies

Pretrained Vision-Language-Action (VLA) models provide a powerful foundation for robot manipulation, yet adapting them to heterogeneous control demands remains challenging.

arXiv: https://arxiv.org/abs/2611.39395

#VLA #robotics
```

</details>

---

### [Unlocking Hidden Skills of Generalist Robot Policies by Steering Them in the Right Direction](https://arxiv.org/abs/2611.39249)

**Authors:** Ahmet Berke Gokmen, Atakan Topcu, Fiona Ryan, Yutong Bai, Sergey Levine et al. (6 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.39249) | [PDF](https://arxiv.org/pdf/2611.39249) | [Project Page](https://berkegokmen1.github.io/contrastive-direction-steering/)

<details>
<summary>Abstract</summary>

Generalist robot policies learn manipulation skills across many scenes, but can repeatedly produce the wrong motion when a task requires reaching a different object or destination. Often the policy can produce the needed motion but does not choose it. Steering adjusts a policy toward a desired outcome at test time, interactively or autonomously, but earlier methods act on the initial noise of the policy's sampler and struggle to change the action distribution sufficiently. We show that a correct action that is unlikely in the policy's distribution is reached from the noise only by a rare sampl...

</details>

<details>
<summary>Share</summary>

```
Unlocking Hidden Skills of Generalist Robot Policies by Steering Them in the Right Direction

Generalist robot policies learn manipulation skills across many scenes, but can repeatedly produce the wrong motion when a task requires reaching a different object or destination.

arXiv: https://arxiv.org/abs/2611.39249
Project page: https://berkegokmen1.github.io/contrastive-direction-steering/

#VLA #robotics
```

</details>

---

### [RoboRAM: Random-Access Memory for Robots under Task-Progress Shifts](https://arxiv.org/abs/2611.39179)

**Authors:** Kuancheng Wang, Seungho Yeom, Yuheng Zhi, Nikhil Shinde, Sainan Liu et al. (6 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.39179) | [PDF](https://arxiv.org/pdf/2611.39179) | [Project Page](https://kuanchengwang.github.io/RoboRAM/)

<details>
<summary>Abstract</summary>

Robots in shared workspaces must handle other agents, who may undo completed steps of a task or complete upcoming ones. Memory policies learned by imitation degrade sharply under such task-progress shifts, and demonstrating them is labor-intensive, as shifts in either direction at any timestep form a combinatorial space. Our key insight is that such shifts need not be demonstrated, since each moves the scene to a point of the episode that the robot has already observed or can predict, so the robot can recover by moving its memory there. We introduce Robot Random-Access Memory (RoboRAM), a two-...

</details>

<details>
<summary>Share</summary>

```
RoboRAM: Random-Access Memory for Robots under Task-Progress Shifts

Robots in shared workspaces must handle other agents, who may undo completed steps of a task or complete upcoming ones.

arXiv: https://arxiv.org/abs/2611.39179
Project page: https://kuanchengwang.github.io/RoboRAM/

#VLA #robotics
```

</details>

---

### [Do Vision-Language-Action Foundation Models Generalize to Mobile Robot Navigation?](https://arxiv.org/abs/2611.38808)

**Authors:** Sahar Salimpour, Murtaza Hazara

**Published:** 2026-11-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.38808) | [PDF](https://arxiv.org/pdf/2611.38808)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models are emerging as robot foundation policies, yet their generalization beyond manipulation remains insufficiently understood. Mobile robot navigation provides a complementary test because policies must map visual observations, proprioceptive state, and language instructions to closed-loop linear and angular velocity commands under changes in geometry, scene, target semantics, command order, and sensing modality. We introduce a unified benchmark for VLA-based mobile navigation with five task categories: primitive motion control, trajectory extension, composition...

</details>

<details>
<summary>Share</summary>

```
Do Vision-Language-Action Foundation Models Generalize to Mobile Robot Navigation?

Vision-language-action (VLA) models are emerging as robot foundation policies, yet their generalization beyond manipulation remains insufficiently understood.

arXiv: https://arxiv.org/abs/2611.38808

#VLA #robotics
```

</details>

---

### [Success Rates Are Not Model Properties: Controlled Diagnostics for VLA Evaluation](https://arxiv.org/abs/2611.38676)

**Authors:** Kohsuke Ide, Hiroki Nishizawa, Ryousuke Yamada, Yue Qiu, Yoshihiro Fukuhara et al. (7 authors)

**Published:** 2026-11-28 (updated 2026-12-01) | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.38676) | [PDF](https://arxiv.org/pdf/2611.38676)

<details>
<summary>Abstract</summary>

Success rates on standard manipulation benchmarks are the primary evidence for comparing vision-language-action (VLA) models. But a success rate is not a model property: it is measured under conditions fixed by the benchmark or by the configuration distributed with the model. We show that three of these conditions, changed with the model fixed, move success by amounts that are large for some models and small for others. The three are (1) which initial states are tested, (2) what instruction the model receives, and (3) how many predicted actions it executes between observations (the execution h...

</details>

<details>
<summary>Share</summary>

```
Success Rates Are Not Model Properties: Controlled Diagnostics for VLA Evaluation

Success rates on standard manipulation benchmarks are the primary evidence for comparing vision-language-action (VLA) models.

arXiv: https://arxiv.org/abs/2611.38676

#VLA #robotics
```

</details>

---

### [ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies](https://arxiv.org/abs/2611.38435)

**Authors:** Jike Zhong, Yuxiang Lai, Ke Wang, Ming Li, Qianzhong Chen et al. (11 authors)

**Published:** 2026-11-28 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.38435) | [PDF](https://arxiv.org/pdf/2611.38435)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies act on the current observation, yet many manipulation tasks hinge on facts that are no longer visible: how many times a lamp blinked, which bin holds an object, whether the last placement succeeded. Existing memory-augmented VLAs either compress visual history into tokens that the policy must learn to decode, or let a vision-language model (VLM) write the memory once per decision, which can miss brief events between calls and may record what was commanded rather than what happened. Our key insight is that writing a memory and reading it have different requ...

</details>

<details>
<summary>Share</summary>

```
ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies

Vision-language-action (VLA) policies act on the current observation, yet many manipulation tasks hinge on facts that are no longer visible: how many times a lamp blinked, which bin holds an object, whether the last p...

arXiv: https://arxiv.org/abs/2611.38435

#VLA #robotics
```

</details>

---

### [Patronus: A Hybrid-Modular Neuro-Symbolic Architecture for Agentic Driving in Long-Tail Scenarios](https://arxiv.org/abs/2611.38400)

**Authors:** Meghna Pal

**Published:** 2026-11-28 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 3 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.38400) | [PDF](https://arxiv.org/pdf/2611.38400)

<details>
<summary>Abstract</summary>

Automated vehicles still fail in the long tail of rare and ambiguous situations, where a conservative planner either breaks a rule unsafely or freezes in place. Vision language action models (VLAs) can reason about such scenes, but they are slow, carry no safety guarantee, and lack training data for rare events. We present Patronus, a hybrid neuro-symbolic architecture with an online and an offline part. Online, IRONMAN pairs a deterministic planner and safety layer (TONY) with an asynchronous VLA, Alpamayo 1.5 (JARVIS). JARVIS chooses among trajectories that TONY has already verified, any req...

</details>

<details>
<summary>Share</summary>

```
Patronus: A Hybrid-Modular Neuro-Symbolic Architecture for Agentic Driving in Long-Tail Scenarios

Automated vehicles still fail in the long tail of rare and ambiguous situations, where a conservative planner either breaks a rule unsafely or freezes in place.

arXiv: https://arxiv.org/abs/2611.38400

#VLA #robotics
```

</details>

---

### [Reinforcement Learning for VLAs Requires Updating Only a Single Layer](https://arxiv.org/abs/2611.37735)

**Authors:** Yueru Jia, Perry Dong, Dorsa Sadigh, Chelsea Finn, Shanghang Zhang

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.37735) | [PDF](https://arxiv.org/pdf/2611.37735)

<details>
<summary>Abstract</summary>

Online reinforcement learning (RL) has shown promise for improving vision-language-action (VLA) models and unlocking new manipulation capabilities. While selective VLA fine-tuning has been studied under supervised learning, the trainable capacity required during online RL remains less understood. Unlike behavior cloning on fixed demonstrations, the action distribution used to train the VLA continually evolves through environment interaction. This raises the question: How much of a pretrained VLA must remain trainable during online RL? To investigate this question, we conduct a systematic layer...

</details>

<details>
<summary>Share</summary>

```
Reinforcement Learning for VLAs Requires Updating Only a Single Layer

Online reinforcement learning (RL) has shown promise for improving vision-language-action (VLA) models and unlocking new manipulation capabilities.

arXiv: https://arxiv.org/abs/2611.37735

#VLA #robotics
```

</details>

---

### [GroundedDream: Aligning Physical Dynamics in World Models for Policy Optimization](https://arxiv.org/abs/2611.36926)

**Authors:** Hui Liu, Fangqi Zhu, Junhao Li, Xiaoyi Pang, Huang Jiarui et al. (12 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Also relevant to:** World Models

**Links:** [arXiv](https://arxiv.org/abs/2611.36926) | [PDF](https://arxiv.org/pdf/2611.36926)

<details>
<summary>Abstract</summary>

Generative world models hold great promise for scalable robot policy evaluation and optimization in imagined environments. However, their pixel-level training objectives emphasize appearance, so rollouts often look realistic but mispredict the outcomes of actions, especially when errors unfold across multiple video chunks. We introduce GroundedDream, a post-training framework for video world models based on Physical Dynamics Alignment (PDA). Instead of comparing rollouts in pixel space, PDA learns a conditional critic in a predictive latent space that distinguishes the model's own multi-chunk...

</details>

<details>
<summary>Share</summary>

```
GroundedDream: Aligning Physical Dynamics in World Models for Policy Optimization

Generative world models hold great promise for scalable robot policy evaluation and optimization in imagined environments.

arXiv: https://arxiv.org/abs/2611.36926

#VLA #robotics
```

</details>

---

### [How Force Enters Matters: FiLM Conditioning for Behavior-Cloned VLA Policies](https://arxiv.org/abs/2611.36786)

**Authors:** Chanho Lee

**Published:** 2026-11-27 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.36786) | [PDF](https://arxiv.org/pdf/2611.36786)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies increasingly receive wrist wrench and contact signals in their state, yet a behavior-cloned policy given the full wrench can still fail to bind its behavior to it. On a real-robot suction picking task with a force-sensitive payload -- a hard contact-force limit, so that force must govern when the descent ends -- a naively fine-tuned VLA shows the familiar failure: the wrench in its state does not come to govern its behavior, and it presses on through contact until an external safety limit intervenes. We present a conditioning pathway that changes how force...

</details>

<details>
<summary>Share</summary>

```
How Force Enters Matters: FiLM Conditioning for Behavior-Cloned VLA Policies

Vision-language-action (VLA) policies increasingly receive wrist wrench and contact signals in their state, yet a behavior-cloned policy given the full wrench can still fail to bind its behavior to it.

arXiv: https://arxiv.org/abs/2611.36786

#VLA #robotics
```

</details>

---

### [CoDDP: Coordinated Decentralized Diffusion Policies with Semantic-Kinematic Affordances for Bimanual Manipulation](https://arxiv.org/abs/2611.37396)

**Authors:** Ningze Sun, Roya Firoozi

**Published:** 2026-11-27 (updated 2026-12-02) | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2611.37396) | [PDF](https://arxiv.org/pdf/2611.37396) | [Project Page](https://ningzesun.github.io/coddp/)

<details>
<summary>Abstract</summary>

Bimanual manipulation requires two arms to divide roles over time, track task progress, and ground actions in a shared scene. Policies that map a joint observation to a joint action couple the two arms inside a single network, so neither agent can be perturbed or delayed on its own. We present CoDDP, a bimanual diffusion policy under centralized training with decentralized execution. The two arms are separate diffusion policies acting on their own observations, coupled at execution through a communication channel. We introduce two modules that make this decomposition work: a semantic-kinematic...

</details>

<details>
<summary>Share</summary>

```
CoDDP: Coordinated Decentralized Diffusion Policies with Semantic-Kinematic Affordances for Bimanual Manipulation

Bimanual manipulation requires two arms to divide roles over time, track task progress, and ground actions in a shared scene.

arXiv: https://arxiv.org/abs/2611.37396
Project page: https://ningzesun.github.io/coddp/

#VLA #robotics
```

</details>

---

### [When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents](https://arxiv.org/abs/2612.05412)

**Authors:** Zhecheng Hu, Yuanyi Xu, Siyu Li, Zhixu Li, Wei Wang

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI, cs.CL | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Published:** 2026-12-02 (updated 2026-12-03) | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits; posted in last 2 days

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

**Why surfaced:** "VLA" in title; posted in last 2 days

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

### [Lifted Bellman Linear Programming over Action Chunks for Steering VLA Policies](https://arxiv.org/abs/2611.39337)

**Authors:** Jongchan Park

**Published:** 2026-11-29 | **Categories:** cs.LG, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.39337) | [PDF](https://arxiv.org/pdf/2611.39337)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models are trained by imitation learning, so they are limited by the quality of their demonstrations and cannot use the experience that they gather after deployment. A critic learned from this experience can score the action chunks that a frozen VLA samples at test time, but existing critics are trained by temporal-difference (TD) learning and rely on target networks and ensembles to keep it stable. We instead obtain the critic from a linear program. We formulate the Lifted Bellman Linear Program (LBLP) on the macro MDP whose actions are $h$-step action chunks, pro...

</details>

<details>
<summary>Share</summary>

```
Lifted Bellman Linear Programming over Action Chunks for Steering VLA Policies

Vision-language-action (VLA) models are trained by imitation learning, so they are limited by the quality of their demonstrations and cannot use the experience that they gather after deployment.

arXiv: https://arxiv.org/abs/2611.39337

#VLA #robotics
```

</details>

---

### [Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures](https://arxiv.org/abs/2612.05836)

**Authors:** Xing Gao, Jiantong Chen, Zihou Zhu, Yude Zou, Xinyu Li et al. (24 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; posted in last 2 days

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

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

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

**Published:** 2026-12-02 | **Categories:** cs.NI, cs.DC, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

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

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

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

### [A Dataset and Benchmark for End-of-Life Desktop Disassembly](https://arxiv.org/abs/2611.41449)

**Authors:** Chang Liu, Haiyang Zhao, Jiurun Song, Badrinath Balasubramaniam, Jiachen Li et al. (11 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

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

### [Deploying Embodied Model with Online Residual Imitation](https://arxiv.org/abs/2611.40852)

**Authors:** Qi Guo, Entong Dong, Wenshuo Gou, Tong Yang, Jie Tang

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.40852) | [PDF](https://arxiv.org/pdf/2611.40852)

<details>
<summary>Abstract</summary>

This paper proposes a new paradigm for online residual imitation learning that aims to reduce the burden of deployment-side adaptation, thereby enabling the deployment of larger-scale pretrained action models for which per-site retraining is impractical. This contrasts with the conventional pipeline which separates training, deployment, and retraining into distinct stages. The main difficulty to achieving residual imitation learning has been recognised as the causal confusion problem: A residual module often degenerates into an independent behaviour clone that cancels the base model. It is sho...

</details>

<details>
<summary>Share</summary>

```
Deploying Embodied Model with Online Residual Imitation

This paper proposes a new paradigm for online residual imitation learning that aims to reduce the burden of deployment-side adaptation, thereby enabling the deployment of larger-scale pretrained action models for whic...

arXiv: https://arxiv.org/abs/2611.40852

#VLA #robotics
```

</details>

---

### [WorldAug: Augmenting Robot Demonstrations through Physical-World Randomization and Controlled Perturbations](https://arxiv.org/abs/2611.40282)

**Authors:** Imran Kabir, Yaoyu He, Md Alimoor Reza, Syed M. Billah

**Published:** 2026-11-30 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.40282) | [PDF](https://arxiv.org/pdf/2611.40282)

<details>
<summary>Abstract</summary>

Learning from demonstration requires data that cover the visual and physical conditions a robot will encounter. Collecting this variation manually is labor-intensive, while augmentation must preserve consistency between observations and executable actions. We present WorldAug, a system that turns a verified seed demonstration into a repeatable physical data-generation process. For each task variant, the system reuses the authored task structure: a Doer robot executes the task with controlled perturbations and resets the target, while a Randomizer robot adds and relocates physical objects betwe...

</details>

<details>
<summary>Share</summary>

```
WorldAug: Augmenting Robot Demonstrations through Physical-World Randomization and Controlled Perturbations

Learning from demonstration requires data that cover the visual and physical conditions a robot will encounter.

arXiv: https://arxiv.org/abs/2611.40282

#VLA #robotics
```

</details>

---

### [Flow2Act: Learning to Act through Geometrically Grounded Motion Anticipation](https://arxiv.org/abs/2611.39834)

**Authors:** Lijun Guo, Haoyu Zhao, Xianda Guo, Chengwei Wu, Yetong Zeng et al. (9 authors)

**Published:** 2026-11-29 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.39834) | [PDF](https://arxiv.org/pdf/2611.39834)

<details>
<summary>Abstract</summary>

Successful manipulation requires understanding scene geometry and anticipating how scene points will move during interaction. Action imitation supervises robot commands, but does not explicitly shape the vision-language-action (VLA) model's representations of these spatial and temporal relationships. We present Flow2Act, a framework that uses geometrically grounded motion anticipation to condition action generation. Within a pretrained VLA, learnable future queries integrate current visual features with sparse observations from previous replanning steps. A frozen geometry teacher grounds the v...

</details>

<details>
<summary>Share</summary>

```
Flow2Act: Learning to Act through Geometrically Grounded Motion Anticipation

Successful manipulation requires understanding scene geometry and anticipating how scene points will move during interaction.

arXiv: https://arxiv.org/abs/2611.39834

#VLA #robotics
```

</details>

---

### [AWAM-0: Agentic World Action Model for Embodied Intelligence](https://arxiv.org/abs/2611.39553)

**Authors:** Ruiqi Song, Baiyong Ding, Shimin Shu, Chenming Zhang, Ruilin Wang et al. (14 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.39553) | [PDF](https://arxiv.org/pdf/2611.39553)

<details>
<summary>Abstract</summary>

Existing Vision-Language-Action (VLA) models and World Action Models (WAMs) typically rely on end-to-end decision-making architectures without explicit agentic reasoning. Although WAMs provide foresight through future prediction, they lack agentic closed-loop reasoning and remain vulnerable to error accumulation in long-horizon, compositional, and out-of-distribution tasks. To address this limitation, we introduce AWAM, an Agentic World Action Model whose dual-brain architecture comprises an Agentic Reasoning Brain and a World-Action Brain, integrating high-level reasoning, world modeling, and...

</details>

<details>
<summary>Share</summary>

```
AWAM-0: Agentic World Action Model for Embodied Intelligence

Existing Vision-Language-Action (VLA) models and World Action Models (WAMs) typically rely on end-to-end decision-making architectures without explicit agentic reasoning.

arXiv: https://arxiv.org/abs/2611.39553

#VLA #robotics
```

</details>

---

### [Robo-EMG: A Teleoperator EMG Dataset for Learning Robot Manipulation Policies](https://arxiv.org/abs/2611.39508)

**Authors:** Anupam Pani, Wenbo Li, Jiahao Zhang, Yuxian Li, Huang Jiangzixuan et al. (7 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.39508) | [PDF](https://arxiv.org/pdf/2611.39508)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies learn from robot observations and demonstrated actions, but typically overlook the muscle activity of the human operator during teleoperation. We investigate whether electromyography (EMG) can provide complementary supervision for VLA learning without requiring physiological measurements at inference. We introduce Robo-EMG, a dataset of 5,500 human-teleoperated demonstrations across 35 real-world and simulated manipulation tasks, pairing eight-channel EMG with robot observations and actions. To identify informative relationships between muscle activity and...

</details>

<details>
<summary>Share</summary>

```
Robo-EMG: A Teleoperator EMG Dataset for Learning Robot Manipulation Policies

Vision-language-action (VLA) policies learn from robot observations and demonstrated actions, but typically overlook the muscle activity of the human operator during teleoperation.

arXiv: https://arxiv.org/abs/2611.39508

#VLA #robotics
```

</details>

---

### [SPARE: Stage-Anchored Primitive Absorption and Residual Expansion for Lifelong VLAs](https://arxiv.org/abs/2611.39458)

**Authors:** Zhenlin He, Haoming Xu, Mingyue Li, Lei Lei, Yaqing Xu et al. (7 authors)

**Published:** 2026-11-29 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.39458) | [PDF](https://arxiv.org/pdf/2611.39458)

<details>
<summary>Abstract</summary>

New manipulation tasks rarely require entirely new skills; instead, they recombine familiar action primitives while introducing only a few unseen ones. However, existing continual manipulation policies update uniformly at the task or stage level, ignoring this compositional structure and forcing a trade-off between catastrophic forgetting and restricted plasticity. We present SPARE, a primitive-aware residual mixture-of-experts policy that absorbs familiar primitives into existing action experts and expands capacity guided by kinematic novelty. SPARE assigns demonstration segments to experts i...

</details>

<details>
<summary>Share</summary>

```
SPARE: Stage-Anchored Primitive Absorption and Residual Expansion for Lifelong VLAs

New manipulation tasks rarely require entirely new skills; instead, they recombine familiar action primitives while introducing only a few unseen ones.

arXiv: https://arxiv.org/abs/2611.39458

#VLA #robotics
```

</details>

---

### [ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision](https://arxiv.org/abs/2611.37854)

**Authors:** Zhuo Cao, Yingsheng Zhang, Zekun Qi, Xuchuan Chen, Zekai Li et al. (10 authors)

**Published:** 2026-11-27 (updated 2026-11-30) | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.37854) | [PDF](https://arxiv.org/pdf/2611.37854)

<details>
<summary>Abstract</summary>

Vision-language-action and world-action models have advanced robotic manipulation by learning from large-scale demonstrations. Yet extending this recipe to humanoids is challenging: whole-body demonstrations are scarce, and imperfect motion can compromise balance. We argue that whole-body intelligence should instead be built from the body up, establishing reliable motor capabilities before introducing language and vision. We present ALV, a progressive framework that learns Action, Language, and Vision in this order. First, we construct an execution-grounded action space from tracker-verified m...

</details>

<details>
<summary>Share</summary>

```
ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision

Vision-language-action and world-action models have advanced robotic manipulation by learning from large-scale demonstrations.

arXiv: https://arxiv.org/abs/2611.37854

#VLA #robotics
```

</details>

---

### [Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation](https://arxiv.org/abs/2611.37211)

**Authors:** Christian Bianchi, Mehdi Amlal, Alessio Palma, Matteo Gioia, Edoardo Ensoli et al. (9 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.37211) | [PDF](https://arxiv.org/pdf/2611.37211)

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) policies have greatly expanded the range of robotic manipulation behaviors learned from large-scale imitation data. However, adapting them to new long-horizon tasks remains challenging, as a single policy must identify, sequence, and execute multiple skills within a novel task composition. We introduce SPELL, a Skill-level Parameter Encoding framework for Long-horizon Learning that addresses this problem by composing task-specific adaptations directly in weight space. SPELL starts from LoRA experts trained on individual skills and learns a meta-network that, given...

</details>

<details>
<summary>Share</summary>

```
Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation

Vision-language-action (VLA) policies have greatly expanded the range of robotic manipulation behaviors learned from large-scale imitation data.

arXiv: https://arxiv.org/abs/2611.37211

#VLA #robotics
```

</details>

---

### [Imagination Needs the Right History: World-Action Models versus VLAs for Long-Horizon Dexterous Bimanual Manipulation](https://arxiv.org/abs/2611.37173)

**Authors:** Ji Pei

**Published:** 2026-11-27 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.37173) | [PDF](https://arxiv.org/pdf/2611.37173)

<details>
<summary>Abstract</summary>

World-action models (WAMs) predict future video together with actions, on the premise that a policy which imagines the future acts better. We test whether this foresight survives deployment, on a nine-stage bimanual routine with two 7-DoF arms and two 20-DoF hands, learned from 2,932 glove-teleoperated demonstrations. A flow-matching VLA and a video-diffusion WAM are trained on the same data with the same action space, served through the same interface and compared offline on held-out episodes. Deployment takes three things from the WAM. History: with the dense visual history it was trained on...

</details>

<details>
<summary>Share</summary>

```
Imagination Needs the Right History: World-Action Models versus VLAs for Long-Horizon Dexterous Bimanual Manipulation

World-action models (WAMs) predict future video together with actions, on the premise that a policy which imagines the future acts better.

arXiv: https://arxiv.org/abs/2611.37173

#VLA #robotics
```

</details>

---

### [MXI-ReTac: When to Intervene and How to Correct in Contact-Rich Visuotactile Manipulation](https://arxiv.org/abs/2611.37034)

**Authors:** Wen Xiao, Shihao Zhou, Jian Qiao, Wenyuan Sheng, Feng Yan et al. (10 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.37034) | [PDF](https://arxiv.org/pdf/2611.37034)

<details>
<summary>Abstract</summary>

Tactile signals have been widely studied for improving vision-language-action (VLA) policies. However, when and how to apply tactile corrections during action-chunk execution remain underexplored. We first build Tactile Simple Baseline from existing designs as a reference policy with both tactile history and within-chunk residual feedback. To address how to correct, we extract correction targets from disagreements between overlapping successive plans without additional data collection. From these targets, Replanning-Disagreement Distillation (RD) trains a lightweight head for execution-time re...

</details>

<details>
<summary>Share</summary>

```
MXI-ReTac: When to Intervene and How to Correct in Contact-Rich Visuotactile Manipulation

Tactile signals have been widely studied for improving vision-language-action (VLA) policies.

arXiv: https://arxiv.org/abs/2611.37034

#VLA #robotics
```

</details>

---

### [Beyond Global Instructions: Stage-Aware Coordination for Long-Horizon VLA Manipulation](https://arxiv.org/abs/2611.37013)

**Authors:** Jingwei Zhang, Xiangrong Sun, Lu Zhang, Zhi-yong Liu

**Published:** 2026-11-27 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in title

**Links:** [arXiv](https://arxiv.org/abs/2611.37013) | [PDF](https://arxiv.org/pdf/2611.37013)

<details>
<summary>Abstract</summary>

Despite recent progress in VLA models, achieving reliable long-horizon manipulation remains a significant challenge. Our experiments reveal that model success rates drop sharply as task length increases; we hypothesize that as execution unfolds, both task progress and cross-stage dependencies become obscured, posing challenges that current end-to-end approaches have yet to resolve. Based on this observation, we first identify two interrelated bottlenecks in coordinating the different stages of a task: (1) "When to switch": verifying both current-stage completion and next-stage readiness withou...

</details>

<details>
<summary>Share</summary>

```
Beyond Global Instructions: Stage-Aware Coordination for Long-Horizon VLA Manipulation

Despite recent progress in VLA models, achieving reliable long-horizon manipulation remains a significant challenge.

arXiv: https://arxiv.org/abs/2611.37013

#VLA #robotics
```

</details>

---

### [Pisco Sour: Blending Distillation and Demonstrations for End-to-End Driving](https://arxiv.org/abs/2611.37909)

**Authors:** Daniel Dauner, Maximilian Igl, Peter Karkus, Kashyap Chitta, Lan Feng et al. (11 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "vision-language-action" in abstract; 2 distinct keyword hits

**Links:** [arXiv](https://arxiv.org/abs/2611.37909) | [PDF](https://arxiv.org/pdf/2611.37909)

<details>
<summary>Abstract</summary>

End-to-end driving policies that imitate human driving logs are limited by the state coverage of the recordings, which makes these models prone to compounding errors in closed-loop deployment. Addressing this via closed-loop training, such as reinforcement learning (RL), remains challenging. RL for end-to-end driving requires exploration in costly sensor simulations to optimize a reward function that specifies only a subset of the desired qualities of driving behavior. In this work, we propose {Pisco Sour}, a post-training recipe for end-to-end driving models that mixes on-policy distillation...

</details>

<details>
<summary>Share</summary>

```
Pisco Sour: Blending Distillation and Demonstrations for End-to-End Driving

End-to-end driving policies that imitate human driving logs are limited by the state coverage of the recordings, which makes these models prone to compounding errors in closed-loop deployment.

arXiv: https://arxiv.org/abs/2611.37909

#VLA #robotics
```

</details>

---

### [EnterCity: Observation-Grounded Generation of Enterable Cities with Shared BIM Interfaces](https://arxiv.org/abs/2612.02984)

**Authors:** Jiahui Sun, Ran Bi, Yifei Liu, Xiaolong Zhou, Yuanqi Li et al. (10 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "VLA" in abstract; posted in last 2 days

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

### [Re-enact, Don't Reconstruct: Compiling Human Videos into Physically Grounded Humanoid Data](https://arxiv.org/abs/2612.01632)

**Authors:** Zhuo Chen, Yuyu Yang, Heyang Zhang, Chengkun Li, Chenglei Li et al. (11 authors)

**Published:** 2026-12-01 (updated 2026-12-03) | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.01632) | [PDF](https://arxiv.org/pdf/2612.01632)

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

### [Harness$^2$: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation](https://arxiv.org/abs/2611.41846)

**Authors:** Zekai Li, Jiayi Yu, Jinlu Zhang, Leyao Wei, Xinze Liu et al. (18 authors)

**Published:** 2026-11-30 (updated 2026-12-01) | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.41846) | [PDF](https://arxiv.org/pdf/2611.41846)

<details>
<summary>Abstract</summary>

Robot agents built on vision-language models (VLMs) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact. These agents improve by rewriting prompts, programs, and skill libraries around fixed models and generic tools, but what fine-grained tasks lack cannot be written: perception precise to the millimeter, and control fast and reliable enough for contact. These capabilities must be trained. Yet for each new task, building the training pipeline for perception and control is still human engine...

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

### [CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation](https://arxiv.org/abs/2611.40563)

**Authors:** Pianran Huang, Ziyi Liu, Zhaoxin Luo, Qichen Tan, Jiajie Xu et al. (8 authors)

**Published:** 2026-11-30 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.40563) | [PDF](https://arxiv.org/pdf/2611.40563)

<details>
<summary>Abstract</summary>

Code-as-policy methods enable robot manipulation without task-specific training, but they often achieve low zero-shot success and require extensive interaction to adapt to new tasks. We present CaAP, a framework that improves both zero-shot performance and few-trial adaptation efficiency. Within a trial, Self-Adaptive Process Monitoring lets the agent specify when and how to observe execution, while Heritable Handoff deliberately suspends the program when its assumptions no longer hold, preserving the scene and program state for subsequent recovery. Across trials, LoreCraft consolidates succes...

</details>

<details>
<summary>Share</summary>

```
CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation

Code-as-policy methods enable robot manipulation without task-specific training, but they often achieve low zero-shot success and require extensive interaction to adapt to new tasks.

arXiv: https://arxiv.org/abs/2611.40563

#VLA #robotics
```

</details>

---

### [Contact Is Not Capture: Benchmarking and Learning Stable Acquisition of Free-Floating Objects in Space](https://arxiv.org/abs/2611.37278)

**Authors:** Zizhe Wang, Jianing Li, Yao Zhu, Yunjian Zhang, Mengyi Yan et al. (8 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.37278) | [PDF](https://arxiv.org/pdf/2611.37278)

<details>
<summary>Abstract</summary>

Capturing free-floating objects is a basic capability for sample transfer and equipment servicing in space. Unlike supported objects on Earth, floating targets can be pushed out of reach before a stable grasp forms, and their motion continues during perception and inference. We introduce AstroBench, a simulated benchmark in which a fixed-base arm inside a spacecraft cabin captures free-floating objects in zero gravity. Simulation runs continuously during inference, and evaluation separates contact, stable retention, and target loss: learned models contact 95.3--97.7\% of targets but stably ret...

</details>

<details>
<summary>Share</summary>

```
Contact Is Not Capture: Benchmarking and Learning Stable Acquisition of Free-Floating Objects in Space

Capturing free-floating objects is a basic capability for sample transfer and equipment servicing in space.

arXiv: https://arxiv.org/abs/2611.37278

#VLA #robotics
```

</details>

---

### [RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies](https://arxiv.org/abs/2611.37041)

**Authors:** Shilin Ma, Mu Lin, Chubin Zhang, Deyi Zhu, Geyi Fan et al. (10 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.37041) | [PDF](https://arxiv.org/pdf/2611.37041)

<details>
<summary>Abstract</summary>

Recent advances in agentic robots have demonstrated strong manipulation capabilities by integrating foundation models with low-level control policies. However, existing manipulation benchmarks predominantly evaluate agents through isolated task episodes, leaving their ability to leverage accumulated experience across successive tasks insufficiently explored. To bridge this gap, we introduce RoboMite, a benchmark for multi-round interdependent manipulation task evaluation, where later tasks depend on information acquired or generated during earlier tasks. Specifically, RoboMite encompasses four...

</details>

<details>
<summary>Share</summary>

```
RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies

Recent advances in agentic robots have demonstrated strong manipulation capabilities by integrating foundation models with low-level control policies.

arXiv: https://arxiv.org/abs/2611.37041

#VLA #robotics
```

</details>

---

### [Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots](https://arxiv.org/abs/2611.37799)

**Authors:** Haihong Hao, Hui Zhu, Tingda Zhuang, Wenwen Luo, Chen Liang et al. (9 authors)

**Published:** 2026-11-27 | **Categories:** cs.RO, cs.AI | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.37799) | [PDF](https://arxiv.org/pdf/2611.37799)

<details>
<summary>Abstract</summary>

Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit decoupled paradigms from wheeled and quadrupedal platforms. While such modular designs enable scalable optimization, they underexploit a key advantage of humanoids: the tight coupling of perception, locomotion, and physical interaction. Realizing this potential requires rethinking the conventional separation between navigation and manipulation. In this work, we revisit whole-body humanoid navigation and present HumiAct, a unified framework that couples a high-level reasoning pla...

</details>

<details>
<summary>Share</summary>

```
Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots

Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit decoupled paradigms from wheeled and quadrupedal platforms.

arXiv: https://arxiv.org/abs/2611.37799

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

### [SimVLA 2.0: Instruction-Conditioned Control without Language Pretraining](https://arxiv.org/abs/2611.39682)

**Authors:** Yuankai Luo, Woping Chen, Tong Liang, Zhenguo Li

**Published:** 2026-11-29 (updated 2026-12-03) | **Categories:** cs.CV, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "vision-language-action" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.39682) | [PDF](https://arxiv.org/pdf/2611.39682)

<details>
<summary>Abstract</summary>

Vision-Language-Action policies typically retain pretrained language components, yet on finite, recurring task inventories the role of that retention is rarely tested directly. Action training itself can erode the competence a pretrained backbone contributes, and what remains often fails to transfer under meaning-preserving paraphrases. We therefore build the opposite end of the design space: instructions remain, but no pretrained language-side component is loaded. SimVLA 2.0 loads no language model, text encoder, or token embedding: a fixed, parameter-free mapping indexes randomly initialized...

</details>

<details>
<summary>Share</summary>

```
SimVLA 2.0: Instruction-Conditioned Control without Language Pretraining

Vision-Language-Action policies typically retain pretrained language components, yet on finite, recurring task inventories the role of that retention is rarely tested directly.

arXiv: https://arxiv.org/abs/2611.39682

#VLA #robotics
```

</details>

---

### [TEEM: Task-Guided Event Evidence Memory for Long-Horizon Manipulation](https://arxiv.org/abs/2611.37109)

**Authors:** Bang Hu, Jiacheng Liu, Ping Chen, Fan Zhang, Wei Cao

**Published:** 2026-11-27 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "VLA" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2611.37109) | [PDF](https://arxiv.org/pdf/2611.37109)

<details>
<summary>Abstract</summary>

Memory remains a challenge in long-horizon robotic manipulation, particularly for VLA policies that must rely on visual information that may disappear before a later action requires it. We introduce \textbf{TEEM} (\emph{Task-Guided Event Evidence Memory}), which uses subtask-linked targets to guide the sampling of task-relevant visual evidence. At initialization, a VLM planner organizes the instruction into ordered, subtask-linked targets and evidence descriptions. During execution, we use motion prominence $P$ to identify observations near deceleration-to-stability transitions, target-conditi...

</details>

<details>
<summary>Share</summary>

```
TEEM: Task-Guided Event Evidence Memory for Long-Horizon Manipulation

Memory remains a challenge in long-horizon robotic manipulation, particularly for VLA policies that must rely on visual information that may disappear before a later action requires it.

arXiv: https://arxiv.org/abs/2611.37109

#VLA #robotics
```

</details>

---
