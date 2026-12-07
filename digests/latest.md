# What's New

Papers discovered in the run at **2026-12-07 02:56 UTC**.

**New this run:** 13

[Dashboard](../docs/index.html) · [Back to Home](../README.md)

---

## Vision-Language-Action Models (7)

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

## World Models (6)

### [PAIRS: Causal Adaptation of World Model Agents through Test-time Paired Action Attribution](https://arxiv.org/abs/2612.06903)

**Authors:** Hanrui Xu, Zongji Yu, Bo Peng, Yingjun Shang, Run Liu et al. (7 authors)

**Published:** 2026-12-04 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06903) | [PDF](https://arxiv.org/pdf/2612.06903) | [Code](https://github.com/Pegasus1012/PAIRS)

<details>
<summary>Abstract</summary>

Reliable action execution is increasingly important for task-oriented agents. Therefore, action-conditioned world models (AWMs) have been proposed to predict action outcomes for planning. Unfortunately, the environment dynamics in practical applications are usually changed, which makes it difficult for the agent to achieve adaptation during the employment time. Existing methods address this issue by continually recalibrating transition predictions from the observation under historical actions. However, indiscriminately applying an executed action would not attribute the accurate effect of envi...

</details>

<details>
<summary>Share</summary>

```
PAIRS: Causal Adaptation of World Model Agents through Test-time Paired Action Attribution

Reliable action execution is increasingly important for task-oriented agents.

arXiv: https://arxiv.org/abs/2612.06903
Code: https://github.com/Pegasus1012/PAIRS

#worldmodels #robotics
```

</details>

---

### [Learning Persistent-State World Models from Video](https://arxiv.org/abs/2612.06840)

**Authors:** Danny Tran, Kristen Grauman

**Published:** 2026-12-04 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06840) | [PDF](https://arxiv.org/pdf/2612.06840) | [Project Page](https://vision.cs.utexas.edu/projects/PAST-WM/)

<details>
<summary>Abstract</summary>

World models enable planning by predicting action consequences. However, current models often perform their predictions in visual observation space---which is limited by partial observability, difficulty in specifying complex goals, and long-horizon uncertainty. This motivates learning compact, persistent world states that capture action consequences, even when subtle or no longer visually observable. We introduce Persistent Action-conditioned State Transitions for World Modeling (PAST-WM), a JEPA-based framework that jointly learns history-conditioned states and action-conditioned dynamics th...

</details>

<details>
<summary>Share</summary>

```
Learning Persistent-State World Models from Video

World models enable planning by predicting action consequences.

arXiv: https://arxiv.org/abs/2612.06840
Project page: https://vision.cs.utexas.edu/projects/PAST-WM/

#worldmodels #robotics
```

</details>

---

### [$Φ$-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation](https://arxiv.org/abs/2612.06836)

**Authors:** Shuaiyang Xie, Jingyi Zhang, Yuxi Wang, He Guan, Xiuze Xia et al. (7 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.06836) | [PDF](https://arxiv.org/pdf/2612.06836)

<details>
<summary>Abstract</summary>

World Action Models (WAMs) have demonstrated the effectiveness of future scene prediction for robotic manipulation. However, existing WAMs predict either pixel-level futures or generic latent representations, both of which may contain control-irrelevant information, such as background and illumination changes. Moreover, predicted futures may deviate from actual outcomes under occlusion, contact ambiguity, and distribution shifts, potentially misleading action generation. We argue that effective robotic foresight requires addressing both what to predict and how predicted futures should influenc...

</details>

<details>
<summary>Share</summary>

```
$Φ$-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation

World Action Models (WAMs) have demonstrated the effectiveness of future scene prediction for robotic manipulation.

arXiv: https://arxiv.org/abs/2612.06836

#worldmodels #robotics
```

</details>

---

### [World Model Predictive Safety Filtering](https://arxiv.org/abs/2612.06735)

**Authors:** Madison Bland, Albert Lin, Joseph Bruno, Somil Bansal, Jaime Fisac

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.06735) | [PDF](https://arxiv.org/pdf/2612.06735)

<details>
<summary>Abstract</summary>

Model predictive safety filters certify proposed actions by simulating their potential consequences and intervening to preempt downstream failures. While effective and auditable, they traditionally require access to accurate system models and safety constraints in closed-form or black-box representations. Generative action-conditioned world models offer a promising avenue to extend safety filters to open-context settings. Existing latent-space safety filters compress predicted outcomes into an opaque scalar value tied to a particular safety policy. We introduce World Model Predictive Safety Fi...

</details>

<details>
<summary>Share</summary>

```
World Model Predictive Safety Filtering

Model predictive safety filters certify proposed actions by simulating their potential consequences and intervening to preempt downstream failures.

arXiv: https://arxiv.org/abs/2612.06735

#worldmodels #robotics
```

</details>

---

### [Efficient Latent Planning with Pretrained Encoders](https://arxiv.org/abs/2612.06637)

**Authors:** Yuchen Fang, Roger Hsiao, James Demmel, Javad Lavaei

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.06637) | [PDF](https://arxiv.org/pdf/2612.06637)

<details>
<summary>Abstract</summary>

World models built on frozen visual encoders typically propagate dense patch features through imagined trajectories, creating a major computational bottleneck during action search. We introduce Frozen Eyes, a framework that compresses these frozen visual features into a single 192-dimensional state for fast latent planning. By jointly training a task-specific adapter and an action-conditioned predictor on reward-free interaction data -- while leaving the visual backbone entirely frozen -- we demonstrate that effective planning does not actually require dense spatial patches. Across four benchm...

</details>

<details>
<summary>Share</summary>

```
Efficient Latent Planning with Pretrained Encoders

World models built on frozen visual encoders typically propagate dense patch features through imagined trajectories, creating a major computational bottleneck during action search.

arXiv: https://arxiv.org/abs/2612.06637

#worldmodels #robotics
```

</details>

---

### [SirenScene: Evaluating Video World Models in Emergency-Vehicle Scenarios](https://arxiv.org/abs/2612.06567)

**Authors:** Yang Chen, Yicheng Zhu, Tianmu Zhao, Fan Zuo, Zhenning Li et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.06567) | [PDF](https://arxiv.org/pdf/2612.06567)

<details>
<summary>Abstract</summary>

Recent video world models can generate visually convincing driving scenes, but their ability to reproduce realistic traffic interactions remains uncertain. In particular, it is unclear whether these models can capture how surrounding vehicles adapt their behavior when an event changes their driving obligations. We investigate this question through emergency-vehicle (EMV) encounters, where appropriate responses depend on warning signals, road geometry, and the positions of nearby vehicles. We introduce SirenScene, an image-to-video benchmark containing eight CARLA scenarios with controlled emer...

</details>

<details>
<summary>Share</summary>

```
SirenScene: Evaluating Video World Models in Emergency-Vehicle Scenarios

Recent video world models can generate visually convincing driving scenes, but their ability to reproduce realistic traffic interactions remains uncertain.

arXiv: https://arxiv.org/abs/2612.06567

#worldmodels #robotics
```

</details>

---
