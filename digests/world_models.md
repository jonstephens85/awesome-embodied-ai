# World Models

Papers on world models for robotics, video prediction, interactive simulation, and planning.

**Last updated:** 2026-12-08 07:20 UTC

**Papers shown:** 117 (relevance ≥ 2, last 7 days)

[Dashboard](../docs/index.html) · [What's new](latest.md) · [Back to Home](../README.md)

---

### [DEWM: Disentangling Physical Dynamics from Sensor Thresholds in Event-Based World Models for Robotic Manipulation](https://arxiv.org/abs/2612.09639)

**Authors:** Ke Luo, Wei Zhai, Yang Cao

**Published:** 2026-12-06 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.09639) | [PDF](https://arxiv.org/pdf/2612.09639) | [Project Page](https://fateaxs.github.io/DEWM/)

<details>
<summary>Abstract</summary>

Event cameras capture fast robot contact at microsecond speed without the motion blur of frame cameras. Yet event counts depend just as much on camera sensitivity as on object speed: changing room light, surface glare, or the camera contrast threshold C turns the exact same robot push into either a faint outline or a dense cloud of events. Existing event world models break in two opposite ways. Models that predict raw event counts from one hidden state mistake camera changes for faster or slower motion, drifting on unseen thresholds and misjudging actions, while models that drop reconstruction...

</details>

<details>
<summary>Share</summary>

```
DEWM: Disentangling Physical Dynamics from Sensor Thresholds in Event-Based World Models for Robotic Manipulation

Event cameras capture fast robot contact at microsecond speed without the motion blur of frame cameras.

arXiv: https://arxiv.org/abs/2612.09639
Project page: https://fateaxs.github.io/DEWM/

#worldmodels #robotics
```

</details>

---

### [A Twin Knows What Pixels Don't: Video Generators as Physically Grounded Robot World Models](https://arxiv.org/abs/2612.08422)

**Authors:** Chen Chen, Chaonan Ji, Hanzhuo Huang, Xiaoqiang Liu, Guoxin Zhang et al. (6 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; 3 distinct keyword hits; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08422) | [PDF](https://arxiv.org/pdf/2612.08422) | [Project Page](https://chenchen235.github.io/TwinWM/)

<details>
<summary>Abstract</summary>

Action-conditioned video world models learn robot dynamics through pixel reconstruction. In manipulation, however, physical contact occupies only a tiny fraction of the image: shifting a gripper by a few millimeters can turn a grasp into a miss, yet recorded demonstrations observe only a single executed outcome. We present TwinWM, which pairs a pretrained video generator with a calibrated digital twin during training while running purely from camera images and joint actions at test time. We adapt a 33B video-audio generator into a camera-aware multi-view robot world model by injecting joint ac...

</details>

<details>
<summary>Share</summary>

```
A Twin Knows What Pixels Don't: Video Generators as Physically Grounded Robot World Models

Action-conditioned video world models learn robot dynamics through pixel reconstruction.

arXiv: https://arxiv.org/abs/2612.08422
Project page: https://chenchen235.github.io/TwinWM/

#worldmodels #robotics
```

</details>

---

### [WBench-Long: Benchmarking Interactive World Models from Minute to Hour](https://arxiv.org/abs/2612.05396)

**Authors:** Kaining Ying, Hengrui Hu, Siyu Ren, Fengjiao Chen, Xuezhi Cao et al. (6 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05396) | [PDF](https://arxiv.org/pdf/2612.05396) | [Project Page](https://meituan-longcat.github.io/WBench/long/) | [Code](https://github.com/meituan-longcat/WBench)

<details>
<summary>Abstract</summary>

Interactive world models must follow navigation commands and preserve spatial memory over long interactions. Existing benchmarks rarely evaluate interactions beyond several minutes. We introduce WBench-Long, a benchmark of 840 first-person navigation sessions across 120 environments, with durations from one minute to one hour. Our evaluation uses shared equal-duration inverse-action scripts, local motion estimation to limit accumulated pose estimation drift, and gated revisit verification to exclude stationary or collapsed rollouts. We validate the metrics through controlled failure tests and...

</details>

<details>
<summary>Share</summary>

```
WBench-Long: Benchmarking Interactive World Models from Minute to Hour

Interactive world models must follow navigation commands and preserve spatial memory over long interactions.

arXiv: https://arxiv.org/abs/2612.05396
Project page: https://meituan-longcat.github.io/WBench/long/
Code: https://github.com/meituan-longcat/WBench

#worldmodels #robotics
```

</details>

---

### [RoboWorld100: Learning and Evaluating Robot World Models from Diverse Play](https://arxiv.org/abs/2612.11069)

**Authors:** Haowen Gong, Qiming Qiu, Mazeyu Ji, Zhongyuan Bao, Zijian Wu et al. (10 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.11069) | [PDF](https://arxiv.org/pdf/2612.11069) | [Project Page](https://boardersmoved.github.io/roboworld100-page/)

<details>
<summary>Abstract</summary>

Action-conditioned world models promise learned simulators for robot policy evaluation and reinforcement learning, but must capture physical interactions beyond the execution patterns of individual tasks. Task-relevant play broadens interaction coverage beyond prescribed solutions, yet existing play datasets remain limited in task, robot platform, and observation diversity. We introduce RoboWorld100, a framework and benchmark integrating human-play data collection with world-model training and evaluation. It covers ten categories of manipulation and physical interaction and over 100 task-platf...

</details>

<details>
<summary>Share</summary>

```
RoboWorld100: Learning and Evaluating Robot World Models from Diverse Play

Action-conditioned world models promise learned simulators for robot policy evaluation and reinforcement learning, but must capture physical interactions beyond the execution patterns of individual tasks.

arXiv: https://arxiv.org/abs/2612.11069
Project page: https://boardersmoved.github.io/roboworld100-page/

#worldmodels #robotics
```

</details>

---

### [DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?](https://arxiv.org/abs/2612.04225)

**Authors:** Rohan Nagabhirava, Keerthana Chirumamilla, Changliu Liu

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04225) | [PDF](https://arxiv.org/pdf/2612.04225) | [Project Page](https://intelligent-control-lab.github.io/DoomShift/) | [Code](https://github.com/intelligent-control-lab/DoomShift)

<details>
<summary>Abstract</summary>

World models have become capable simulators, but they are evaluated almost exclusively on held-out rollouts from the domain they were trained on. A small domain shift, such as a new map of the same game, lighting, textures or enemies, can make their outputs drift even when the underlying physics and game engine are unchanged. With DoomShift, a controlled version of this shift in Doom, we measure what breaks and how much adaptation is needed to repair it. We train three diffusion backbones, initialized from pretrained diffusion image models, on four Doom maps and evaluate them on 13 unseen maps...

</details>

<details>
<summary>Share</summary>

```
DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?

World models have become capable simulators, but they are evaluated almost exclusively on held-out rollouts from the domain they were trained on.

arXiv: https://arxiv.org/abs/2612.04225
Project page: https://intelligent-control-lab.github.io/DoomShift/
Code: https://github.com/intelligent-control-lab/DoomShift

#worldmodels #robotics
```

</details>

---

### [Upshot: Measuring and Repairing Action Consequences in Game World Models](https://arxiv.org/abs/2612.09260)

**Authors:** Xi He, Feiyu Du, Yapeng Tian

**Published:** 2026-12-06 | **Categories:** cs.CV, cs.AI, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.09260) | [PDF](https://arxiv.org/pdf/2612.09260) | [Project Page](https://xh-xihe.github.io/upshot)

<details>
<summary>Abstract</summary>

Game world models can draw a punch that lands while the opponent's health bar barely moves. We show that this consequence gap appears in every game we measure, that current evaluators miss it, and that in different games it can be repaired. Our measure lets the game be the ruler. From one image and shared sampling noise, we generate videos under a strike stream and under control streams, and read the opponent's state with a readout checked against game memory. We then express the strike-minus-control change in units of the change the game records for the same streams. Released models deal abou...

</details>

<details>
<summary>Share</summary>

```
Upshot: Measuring and Repairing Action Consequences in Game World Models

Game world models can draw a punch that lands while the opponent's health bar barely moves.

arXiv: https://arxiv.org/abs/2612.09260
Project page: https://xh-xihe.github.io/upshot

#worldmodels #robotics
```

</details>

---

### [ABot-World-0.5: Reliable Physical Intelligence via Scaling](https://arxiv.org/abs/2612.05986)

**Authors:** Fan Jiang, Zhaoxu Sun, Mengchao Wang, Ziyu Zhu, Chiyu Wang et al. (29 authors)

**Published:** 2026-12-03 (updated 2026-12-04) | **Categories:** cs.CV, cs.AI | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in abstract; 3 distinct keyword hits; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05986) | [PDF](https://arxiv.org/pdf/2612.05986) | [Project Page](https://amap-cvlab.github.io/ABot-World)

<details>
<summary>Abstract</summary>

The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene state and shapes what follows. We present ABot-World-0.5, pairing Iris-5B for action-conditioned video with Halo-30B for native audiovisual generation, to establish how physical intelligence scales with interaction data and model capacity. Scaling from 150K to 1.2M samples more than doubles physical reliability for both models, lifting previously near-failing dynamics such as gravity...

</details>

<details>
<summary>Share</summary>

```
ABot-World-0.5: Reliable Physical Intelligence via Scaling

The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene sta...

arXiv: https://arxiv.org/abs/2612.05986
Project page: https://amap-cvlab.github.io/ABot-World

#worldmodels #robotics
```

</details>

---

### [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086)

**Authors:** Geon Yeong Park, Gayoung Lee, Jungho Lee, Minhyeok Heo, Minkyung Kwon et al. (10 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★★★☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05086) | [PDF](https://arxiv.org/pdf/2612.05086) | [Project Page](https://seoul-world-model-2.github.io/)

<details>
<summary>Abstract</summary>

Simulating a hypothetical scenario in a real city requires more than rendering it: one must determine what the scenario implies at that location, and where and from what height to observe it. A flood spreading across a district is best seen from above; a tree falling onto a street, from the ground. A recent real-city world model, Seoul World Model (SWM1), renders long-range videos across Seoul from retrieved street-view images, but it leaves these decisions to user-specified text prompts and camera paths, and it observes the city only from street level. To mitigate these limitations, we presen...

</details>

<details>
<summary>Share</summary>

```
Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky

Simulating a hypothetical scenario in a real city requires more than rendering it: one must determine what the scenario implies at that location, and where and from what height to observe it.

arXiv: https://arxiv.org/abs/2612.05086
Project page: https://seoul-world-model-2.github.io/

#worldmodels #robotics
```

</details>

---

### [LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator](https://arxiv.org/abs/2612.10559)

**Authors:** Hongyu Yan, Jiahang Cao, Hang Lai, Hangjun Ye, Tao Kong et al. (7 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.10559) | [PDF](https://arxiv.org/pdf/2612.10559)

<details>
<summary>Abstract</summary>

Robot policy learning requires extensive interaction, yet exploration on physical hardware is costly and poses safety risks. A substantial sim-to-real gap limits the transfer of policies trained in physics-based simulators. To address these challenges, we introduce LinearEWM, a video world model that acts as a fast, closed-loop simulator for robot manipulation. Given a sequence of end-effector poses and gripper states, it predicts what the head camera and the two wrist cameras will see next. Our robot action positional embedding RPE encodes dual-wrist poses using per-token ray-coordinate trans...

</details>

<details>
<summary>Share</summary>

```
LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator

Robot policy learning requires extensive interaction, yet exploration on physical hardware is costly and poses safety risks.

arXiv: https://arxiv.org/abs/2612.10559

#worldmodels #robotics
```

</details>

---

### [Zero-Shot Control from Latent World Models via Compiled Transition Memory](https://arxiv.org/abs/2612.09657)

**Authors:** Yong Zhao, Wen Sun, Jianhua He, Yueyue Dai, Qubeijian Wang

**Published:** 2026-12-06 | **Categories:** cs.RO, cs.AI, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.09657) | [PDF](https://arxiv.org/pdf/2612.09657) | [Code](https://github.com/fndrkanlayte/jepa_cts)

<details>
<summary>Abstract</summary>

Control with JEPA-style world models typically relies on test-time planning that rolls out a frozen predictor for each task, compounding prediction error and leaving supported reachability unknown. We propose JEPA-CTS, a compile-then-solve control interface in which latent geometry defines state equivalences and recorded transitions alone define connectivity. JEPA-CTS merges observations within a calibrated latent radius into abstract states and admits only recorded action-labeled transitions as edges, producing a support-restricted empirical Markov decision process. Its attainable occupancy s...

</details>

<details>
<summary>Share</summary>

```
Zero-Shot Control from Latent World Models via Compiled Transition Memory

Control with JEPA-style world models typically relies on test-time planning that rolls out a frozen predictor for each task, compounding prediction error and leaving supported reachability unknown.

arXiv: https://arxiv.org/abs/2612.09657
Code: https://github.com/fndrkanlayte/jepa_cts

#worldmodels #robotics
```

</details>

---

### [Learning First-Order Symbolic Visual World Models for Multi-Skill Robot Manipulation](https://arxiv.org/abs/2612.09464)

**Authors:** Abhiroop Ajith, Constantinos Chamzas

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.09464) | [PDF](https://arxiv.org/pdf/2612.09464)

<details>
<summary>Abstract</summary>

First-order symbolic world models enable robots to plan over long horizons and generalize to scenes with more objects, but existing methods typically assume predefined object states or skills with explicit object arguments. We present a framework that learns first-order STRIPS world models directly from RGB-D transitions and opaque skill IDs, without ground-truth object masks, poses, or skill-to-object bindings. From interaction data, our method discovers object masks, encodes each object into discrete codes that separate what changes under a skill from what stays fixed, and uses CP-SAT to lea...

</details>

<details>
<summary>Share</summary>

```
Learning First-Order Symbolic Visual World Models for Multi-Skill Robot Manipulation

First-order symbolic world models enable robots to plan over long horizons and generalize to scenes with more objects, but existing methods typically assume predefined object states or skills with explicit object argu...

arXiv: https://arxiv.org/abs/2612.09464

#worldmodels #robotics
```

</details>

---

### [EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model](https://arxiv.org/abs/2612.07016)

**Authors:** Yitong Li, Zhen Luo, Luyang Mei, Jinchuan Zhang, Ziquan Lan et al. (11 authors)

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.07016) | [PDF](https://arxiv.org/pdf/2612.07016) | [Project Page](https://li-yitong.github.io/EleNav/)

<details>
<summary>Abstract</summary>

Embodied agents are moving from the laboratory into the open human world, making courteous navigation among people a defining requirement for human-robot coexistence. Elevators, which robots must share with people to serve multi-floor buildings, pose this requirement at its most demanding: within a narrow doorway and a fleeting time window, a robot must resolve right-of-way conflicts with exiting, entering, and crossing pedestrians. We present EleNav, which learns such courtesy entirely in simulation and transfers it zero-shot to a real robot. A code world model generates the worlds in which a...

</details>

<details>
<summary>Share</summary>

```
EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model

Embodied agents are moving from the laboratory into the open human world, making courteous navigation among people a defining requirement for human-robot coexistence.

arXiv: https://arxiv.org/abs/2612.07016
Project page: https://li-yitong.github.io/EleNav/

#worldmodels #robotics
```

</details>

---

### [Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models](https://arxiv.org/abs/2612.06153)

**Authors:** Bofang Jia, Xinyang Song, Runxu He, Wei Xiao, Fengyin Ke et al. (18 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06153) | [PDF](https://arxiv.org/pdf/2612.06153) | [Project Page](https://bofangjia.github.io/SIP/) | [Code](https://github.com/BofangJia/SIP)

<details>
<summary>Abstract</summary>

World Action Models (WAMs) scale well because their world model learns future prediction from large video corpora and an inverse dynamics action expert turns the imagined future into actions. Every action is decoded from the imagined future, so the world model must imagine futures that the action expert can execute. We refer to this as aligning imagination to action. However, offline training and most existing post-training supervise the world model with recorded observations and thereby align imagination to observation. Such supervision makes the imagined future similar to the recorded observ...

</details>

<details>
<summary>Share</summary>

```
Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models

World Action Models (WAMs) scale well because their world model learns future prediction from large video corpora and an inverse dynamics action expert turns the imagined future into actions.

arXiv: https://arxiv.org/abs/2612.06153
Project page: https://bofangjia.github.io/SIP/
Code: https://github.com/BofangJia/SIP

#worldmodels #robotics
```

</details>

---

### [The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences](https://arxiv.org/abs/2612.05956)

**Authors:** Tuan Van Vo, Anamika J H, Ian Reid

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; 2 distinct keyword hits; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05956) | [PDF](https://arxiv.org/pdf/2612.05956) | [Project Page](https://vovantuan1999a.github.io/vicol-project/)

<details>
<summary>Abstract</summary>

Move the camera away from its training view, and a robot policy often fails, although the task has not changed. The move changes what the policy sees, not what its actions do to the scene. Existing methods treat this failure as a problem of perception. They imitate rendered views, re-render the test image, or align features and actions across views or with 3D geometry, but none judges whether the policy's own action is still correct under a novel view. Our key idea is to judge actions by the consequence of an action, i.e. what it does to the scene, which is the same from every view. Surprising...

</details>

<details>
<summary>Share</summary>

```
The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences

Move the camera away from its training view, and a robot policy often fails, although the task has not changed.

arXiv: https://arxiv.org/abs/2612.05956
Project page: https://vovantuan1999a.github.io/vicol-project/

#worldmodels #robotics
```

</details>

---

### [Evaluating Physics Evolution Ability of World Models: Benchmark, Criteria, and Rectification](https://arxiv.org/abs/2612.10183)

**Authors:** Liming Wan, Lisheng Wen, Lei Zhang

**Published:** 2026-12-07 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.10183) | [PDF](https://arxiv.org/pdf/2612.10183) | [Project Page](https://1imingwan.github.io/phyevo/)

<details>
<summary>Abstract</summary>

Recent advances in world models have significantly improved their ability to model physical state evolution. Predictive models forecast future physical states from historical observations, and generative models depict evolving states through video generation conditioned on prompts. However, these models often produce physically implausible results with incoherent object states and unrealistic interaction responses, and existing benchmarks are unable to effectively identify these two failure modes. To mitigate this limitation, we introduce PhyEvo-Bench, a Physical State Evolution Benchmark that...

</details>

<details>
<summary>Share</summary>

```
Evaluating Physics Evolution Ability of World Models: Benchmark, Criteria, and Rectification

Recent advances in world models have significantly improved their ability to model physical state evolution.

arXiv: https://arxiv.org/abs/2612.10183
Project page: https://1imingwan.github.io/phyevo/

#worldmodels #robotics
```

</details>

---

### [SealWM: Structured Visual World Model for Reinforcement Learning](https://arxiv.org/abs/2612.10177)

**Authors:** Rui Yang, Yiren Lu, Yiran Qiao, Yunlai Zhou, Jing Ma

**Published:** 2026-12-07 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; posted in last 2 days

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.10177) | [PDF](https://arxiv.org/pdf/2612.10177) | [Project Page](https://ruiyang55.github.io/project/sealwm/)

<details>
<summary>Abstract</summary>

Many model-based reinforcement learning (MBRL) methods improve sample efficiency by training policies on trajectories imagined by a learned world model rather than relying solely on real environment interactions. Effective imagination requires capturing how the environment evolves in response to actions. Most existing methods rely on RGB reconstruction to learn world-model representations. However, accurate visual reconstruction does not guarantee that the model captures the underlying mechanisms governing how the world evolves. Inspired by the functional specialization and interaction of huma...

</details>

<details>
<summary>Share</summary>

```
SealWM: Structured Visual World Model for Reinforcement Learning

Many model-based reinforcement learning (MBRL) methods improve sample efficiency by training policies on trajectories imagined by a learned world model rather than relying solely on real environment interactions.

arXiv: https://arxiv.org/abs/2612.10177
Project page: https://ruiyang55.github.io/project/sealwm/

#worldmodels #robotics
```

</details>

---

### [TASC: Trajectory-Aware Spatiotemporally Coherent Scene Evolution in Plan-Conditioned Driving World Models](https://arxiv.org/abs/2612.08782)

**Authors:** Tao An, Shuaiyan Liu, Wensheng Jin, Tao Xie, Lijun Zhao et al. (6 authors)

**Published:** 2026-12-05 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08782) | [PDF](https://arxiv.org/pdf/2612.08782) | [Code](https://github.com/Dovisya/TASC)

<details>
<summary>Abstract</summary>

Unlike existing controllable video generation for autonomous driving, plan-conditioned driving world models must not only follow intended ego motion but also preserve the geometry and semantics of evolving scenes during generation. We revisit this problem in mainstream latent video diffusion frameworks and identify two limitations: sparse trajectory conditions are usually injected only as global controls, making it difficult to impose fine-grained motion constraints aligned with future frames; as future frames move farther from the initial observation during rollout, scene content is prone to...

</details>

<details>
<summary>Share</summary>

```
TASC: Trajectory-Aware Spatiotemporally Coherent Scene Evolution in Plan-Conditioned Driving World Models

Unlike existing controllable video generation for autonomous driving, plan-conditioned driving world models must not only follow intended ego motion but also preserve the geometry and semantics of evolving scenes duri...

arXiv: https://arxiv.org/abs/2612.08782
Code: https://github.com/Dovisya/TASC

#worldmodels #robotics
```

</details>

---

### [PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game](https://arxiv.org/abs/2612.07628)

**Authors:** Minhyuk Hwang, Joonghyuk Shin, Jaesik Park

**Published:** 2026-12-04 | **Categories:** cs.CV, cs.CL, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.07628) | [PDF](https://arxiv.org/pdf/2612.07628) | [Project Page](https://sisyphm.com/pokeworld-page/)

<details>
<summary>Abstract</summary>

Video world models show plausible generation following interactive inputs, yet their outcomes can disagree with distant history. To our knowledge, we are the first to study this gap over hours of play: in Pokémon Emerald, choices made minutes to hours earlier determine what appears on screen or whether a story event should occur. Lacking such a benchmark, we construct PokéLogic from gameplay annotated with program state, testing input effects, persistence and history-dependent events, including whether the model recalls the Pokémon chosen at the start (the partner) and starts story events cons...

</details>

<details>
<summary>Share</summary>

```
PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game

Video world models show plausible generation following interactive inputs, yet their outcomes can disagree with distant history.

arXiv: https://arxiv.org/abs/2612.07628
Project page: https://sisyphm.com/pokeworld-page/

#worldmodels #robotics
```

</details>

---

### [CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models](https://arxiv.org/abs/2612.03945)

**Authors:** Hengjie Xie, Qiang Chen, Hui Liu, Yi Xu, Hao Guo et al. (7 authors)

**Published:** 2026-12-02 | **Categories:** cs.AI, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03945) | [PDF](https://arxiv.org/pdf/2612.03945) | [Code](https://github.com/Nihe404/CALICO)

<details>
<summary>Abstract</summary>

The real world involves many mechanisms that are difficult for a single world model to capture comprehensively. Consequently, planning agents increasingly compose separately trained heterogeneous world models, each specialising in a different mechanism. However, composing these models through point predictions makes the planner overconfident. Point predictions ignore the residual errors that remain even between accurate models, so search selects exactly the plans whose failure risk is most underestimated. We propose pairwise-calibrated distributional composition (CALICO), which composes error...

</details>

<details>
<summary>Share</summary>

```
CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models

The real world involves many mechanisms that are difficult for a single world model to capture comprehensively.

arXiv: https://arxiv.org/abs/2612.03945
Code: https://github.com/Nihe404/CALICO

#worldmodels #robotics
```

</details>

---

### [CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation](https://arxiv.org/abs/2612.03051)

**Authors:** Haoyu He, Fengqing Jiang, Radha Poovendran, Zhen Xiang

**Published:** 2026-12-02 | **Categories:** cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03051) | [PDF](https://arxiv.org/pdf/2612.03051) | [Code](https://github.com/Jacobhhy/conman)

<details>
<summary>Abstract</summary>

Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action selection. However, this emerging paradigm introduces a new attack surface when WM training is outsourced to potentially adversarial third parties due to limited computational resources or domain expertise. In this paper, we investigate whether an attacker can poison a WM so that a downstream agent is more likely to select an attacker-specified target action at a prescribed trigger stat...

</details>

<details>
<summary>Share</summary>

```
CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation

Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action select...

arXiv: https://arxiv.org/abs/2612.03051
Code: https://github.com/Jacobhhy/conman

#worldmodels #robotics
```

</details>

---

### [World Models on Segmentation Features enable Mask-Guided Planning](https://arxiv.org/abs/2612.01651)

**Authors:** Lorenzo Bianchi, Luca Barsellotti, Fabrizio Falchi, Nicola Messina, Fabio Carrara

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01651) | [PDF](https://arxiv.org/pdf/2612.01651) | [Project Page](https://lorebianchi98.github.io/SAM-WM/)

<details>
<summary>Abstract</summary>

Latent world models typically rely on full RGB goal images to guide trajectory optimization, an assumption that is impractical in real-world scenarios and highly sensitive to task-irrelevant visual shifts. In this work, we show that mask-based visual planning offers a robust and practical alternative, provided the optimization landscape is guided by an informative geometric cost function. By employing distance-aware formulations like Generalized Intersection over Union (gIoU), the planner receives continuous, non-local optimization signals across the scene to drive effective trajectory search....

</details>

<details>
<summary>Share</summary>

```
World Models on Segmentation Features enable Mask-Guided Planning

Latent world models typically rely on full RGB goal images to guide trajectory optimization, an assumption that is impractical in real-world scenarios and highly sensitive to task-irrelevant visual shifts.

arXiv: https://arxiv.org/abs/2612.01651
Project page: https://lorebianchi98.github.io/SAM-WM/

#worldmodels #robotics
```

</details>

---

### [CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling](https://arxiv.org/abs/2612.01376)

**Authors:** Anirudhh Ramesh

**Published:** 2026-12-01 | **Categories:** cs.AI, cs.CV, cs.LG | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01376) | [PDF](https://arxiv.org/pdf/2612.01376) | [Project Page](https://anirudhhramesh.github.io/counterstrike/) | [Code](https://github.com/AnirudhhRamesh/CounterStrike-Dataset)

<details>
<summary>Abstract</summary>

Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete. Modeling these interactions requires synchronized observations: an action that changes the shared environment should be reflected consistently across viewpoints. Existing data collection approaches present challenges. Internet videos are difficult to synchronize, recording human participants is hard to scale, and scripted bots do not capture human behavior. We introduce CounterStrike-25K, a dataset of ~25,000 player-view hours of professional Counter-S...

</details>

<details>
<summary>Share</summary>

```
CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling

Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete.

arXiv: https://arxiv.org/abs/2612.01376
Project page: https://anirudhhramesh.github.io/counterstrike/
Code: https://github.com/AnirudhhRamesh/CounterStrike-Dataset

#worldmodels #robotics
```

</details>

---

### [From Editable Task Rules to Robot Videos: A Spatiotemporal Code World Model](https://arxiv.org/abs/2612.10326)

**Authors:** Zezhi Liu, Hongjin Chen, Jingwen Sun, Shaojie Ren, Peiyan Tu et al. (8 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.10326) | [PDF](https://arxiv.org/pdf/2612.10326)

<details>
<summary>Abstract</summary>

Robots must satisfy coupled spatial and temporal requirements as they navigate indoor spaces and manipulate objects. Code world models render simulated robot actions into realistic videos for policy learning and evaluation, yet a physically valid trajectory can still produce a misleading demonstration if rendering alters the event that called for an action. We introduce the Spatiotemporal Code World Model (ST-CWM), which uses one bounded task specification to select robot controls, condition video generation, and audit the finished video. ST-CWM binds predicates to scene entities, checks tempo...

</details>

<details>
<summary>Share</summary>

```
From Editable Task Rules to Robot Videos: A Spatiotemporal Code World Model

Robots must satisfy coupled spatial and temporal requirements as they navigate indoor spaces and manipulate objects.

arXiv: https://arxiv.org/abs/2612.10326

#worldmodels #robotics
```

</details>

---

### [Decoupling Spatial Memory in Navigation World Models](https://arxiv.org/abs/2612.09794)

**Authors:** Wangtian Shen, Mingkun Zhang, Zihao Pei, Haijian Qin, Ziyang Meng et al. (6 authors)

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.09794) | [PDF](https://arxiv.org/pdf/2612.09794)

<details>
<summary>Abstract</summary>

Navigation world models predict future observations from the current observation and action, enabling agents to anticipate visual consequences before acting. Although they often perform well in familiar environments, they generalize poorly to unseen scenes. We trace this failure to spatial memory shortcut learning: instead of acquiring transferable predictive knowledge about action-conditioned dynamics, a model may localize the current observation and retrieve future views from scene-specific spatial-memory knowledge memorized during training. We substantiate this shortcut through a theoretica...

</details>

<details>
<summary>Share</summary>

```
Decoupling Spatial Memory in Navigation World Models

Navigation world models predict future observations from the current observation and action, enabling agents to anticipate visual consequences before acting.

arXiv: https://arxiv.org/abs/2612.09794

#worldmodels #robotics
```

</details>

---

### [Hear the Contact: Retargeting Human Hand Motion and Sound to a Dexterous Robot Hand with an Acoustic World Model](https://arxiv.org/abs/2612.09437)

**Authors:** Ruochen Hou, Dennis W. Hong

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.09437) | [PDF](https://arxiv.org/pdf/2612.09437)

<details>
<summary>Abstract</summary>

Manipulation research asks robots to move objects. In skills such as the tapping, knocking and scratching of ASMR, the object stays in place and the outcome is the sound the hand makes on it. Retargeting such a skill to a robot hand by motion alone fails: a robot hand of different size moves like the human hand but touches with the wrong part, at the wrong time, or not at all, and the stationary object reveals none of it. The missing contact information is in the sound. Every contact makes the object vibrate, so one microphone captures contact information from anywhere on the hand, including t...

</details>

<details>
<summary>Share</summary>

```
Hear the Contact: Retargeting Human Hand Motion and Sound to a Dexterous Robot Hand with an Acoustic World Model

Manipulation research asks robots to move objects.

arXiv: https://arxiv.org/abs/2612.09437

#worldmodels #robotics
```

</details>

---

### [Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941)

**Authors:** Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou et al. (7 authors)

**Published:** 2026-12-04 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Also relevant to:** Vision-Language-Action Models

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.07941) | [PDF](https://arxiv.org/pdf/2612.07941) | [Project Page](https://kdwonn.github.io/dpc/)

<details>
<summary>Abstract</summary>

World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features fixed before the dynamics are learned. To address this, we propose Denoising Predictive Coding (DPC), which turns a video generative model into a Joint-Embedding Predictive Architectur...

</details>

<details>
<summary>Share</summary>

```
Denoising Predictive Coding: End-to-End Generative World Models

World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning.

arXiv: https://arxiv.org/abs/2612.07941
Project page: https://kdwonn.github.io/dpc/

#worldmodels #robotics
```

</details>

---

### [JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control](https://arxiv.org/abs/2612.10944)

**Authors:** Yanxu Meng, Yibin Yan, Ya Zhang, Weidi Xie

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.10944) | [PDF](https://arxiv.org/pdf/2612.10944) | [Project Page](https://mengmouxu.github.io/Jam/)

<details>
<summary>Abstract</summary>

World action models (WAMs) provide temporal supervision for robot control by predicting how observations evolve in demonstrations. Existing approaches, however, commonly predict targets in a fixed visual representation space, or rely on costly sampling-based planning over visual goals rather than direct language-guided control. We introduce JAM, a Joint-Embedding Predictive Action Model for multi-view, language-guided robot control that encodes each observation into a single state token for causal modeling over the observation history. Trained end-to-end with transition and action losses, JAM...

</details>

<details>
<summary>Share</summary>

```
JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control

World action models (WAMs) provide temporal supervision for robot control by predicting how observations evolve in demonstrations.

arXiv: https://arxiv.org/abs/2612.10944
Project page: https://mengmouxu.github.io/Jam/

#worldmodels #robotics
```

</details>

---

### [Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models](https://arxiv.org/abs/2612.07779)

**Authors:** Jing Li, Ziying Song

**Published:** 2026-12-04 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.07779) | [PDF](https://arxiv.org/pdf/2612.07779)

<details>
<summary>Abstract</summary>

Action-conditioned joint-embedding predictive architectures (JEPAs) plan by comparing predicted latent outcomes with a goal embedding. Yet visual motion outside the agent's control can change latent costs without changing the physical effects of an action. We examine this mismatch in JEPA world models and find two failures. In a controlled testbed, predictable distractors can displace control-state information from the latent. On benchmark PushT, visually consistent representations can still assign poor costs to candidate plans even when the control state remains decodable. These findings sugg...

</details>

<details>
<summary>Share</summary>

```
Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models

Action-conditioned joint-embedding predictive architectures (JEPAs) plan by comparing predicted latent outcomes with a goal embedding.

arXiv: https://arxiv.org/abs/2612.07779

#worldmodels #robotics
```

</details>

---

### [RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model](https://arxiv.org/abs/2612.06159)

**Authors:** Chenhui Dong, Zhipeng Wang, Haozhe Xu, Wenhao Feng, Yifei Zhao et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06159) | [PDF](https://arxiv.org/pdf/2612.06159) | [Project Page](https://Robo-Mo.github.io)

<details>
<summary>Abstract</summary>

Humanoid robots have made significant progress in motion control and whole-body motion tracking. However, existing systems predominantly rely on preplanned trajectories or teleoperation. Enabling autonomous and stable whole-body motion control from high-level task instructions remains a key challenge. This paper presents RoboMo, a condition-driven framework for whole-body motion generation and control. RoboMo employs modality-specific representations to extract semantic information from text and hierarchical temporal features from music. These representations guide a latent-space conditional d...

</details>

<details>
<summary>Share</summary>

```
RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model

Humanoid robots have made significant progress in motion control and whole-body motion tracking.

arXiv: https://arxiv.org/abs/2612.06159
Project page: https://Robo-Mo.github.io

#worldmodels #robotics
```

</details>

---

### [Cosmos as a Few-Shot Robot Learner](https://arxiv.org/abs/2612.05803)

**Authors:** Zhuoyang Chen, Jiahang Cao, Hanzhong Guo, Qihao Zheng, Chunfeng Song et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in abstract; code repo; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05803) | [PDF](https://arxiv.org/pdf/2612.05803) | [Code](https://github.com/janChen0310/cosmos_few_shot)

<details>
<summary>Abstract</summary>

Pretrained world models offer a potential foundation for data-efficient robot learning, yet the best way to extract useful representations for control is unclear. We investigate Cosmos3-Nano-16B as a few-shot robot learner, freezing its weights and training only a lightweight behavior-cloning head. We evaluate ten tasks across MetaWorld, Franka Kitchen, and Adroit with 5, 10, or 25 demonstrations per task. Control performance depends strongly on readout location, denoising stage, and robot-state conditioning. Understanding features from middle layers outperform final-layer features on MetaWorl...

</details>

<details>
<summary>Share</summary>

```
Cosmos as a Few-Shot Robot Learner

Pretrained world models offer a potential foundation for data-efficient robot learning, yet the best way to extract useful representations for control is unclear.

arXiv: https://arxiv.org/abs/2612.05803
Code: https://github.com/janChen0310/cosmos_few_shot

#worldmodels #robotics
```

</details>

---

### [DexIC: Dexterous Humanoid Agile Object Interaction Control and Skill Composition via World Models](https://arxiv.org/abs/2612.01123)

**Authors:** Dongting Li, Shilong Tao, Tianyi Zhang, Jie Hu, Zipeng Ye et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.01123) | [PDF](https://arxiv.org/pdf/2612.01123) | [Project Page](https://ldt29.github.io/DexIC/)

<details>
<summary>Abstract</summary>

Humanoid object interaction demands tightly coupled control of whole-body balance, articulated fingers, and object dynamics alongside consistent inter-skill transitions. We present DexIC, a unified framework combining differentiable robot-finger-object world-model control with statically checked, LLM-authored skill composition. Our transition model jointly predicts coupled robot, finger, and object states, optimizing policies via shared forward kinematics and contact-aware proximity and thumb-finger opposition objectives. For reset-free long-horizon execution, we introduce a verified skill reg...

</details>

<details>
<summary>Share</summary>

```
DexIC: Dexterous Humanoid Agile Object Interaction Control and Skill Composition via World Models

Humanoid object interaction demands tightly coupled control of whole-body balance, articulated fingers, and object dynamics alongside consistent inter-skill transitions.

arXiv: https://arxiv.org/abs/2612.01123
Project page: https://ldt29.github.io/DexIC/

#worldmodels #robotics
```

</details>

---

### [Physical AI through Touch: From Embodied Perception and Learning to Foundation and World Models for Robotic Manipulation](https://arxiv.org/abs/2612.00636)

**Authors:** Mohsen Kaboli

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★★☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00636) | [PDF](https://arxiv.org/pdf/2612.00636)

<details>
<summary>Abstract</summary>

Robotic manipulation requires the acquisition and regulation of physical interactions under uncertainty. This review develops an interaction-centric perspective on Physical AI in which tactile observations are generated by embodied actions, rather than treated as independent measurements of object identity. We connect contact mechanics and heterogeneous sensing with physical observability, interactive and predictive perception, sensorimotor learning, grasping, dexterous manipulation, foundation models and world models. We distinguish transferable representations from transferable policies, sen...

</details>

<details>
<summary>Share</summary>

```
Physical AI through Touch: From Embodied Perception and Learning to Foundation and World Models for Robotic Manipulation

Robotic manipulation requires the acquisition and regulation of physical interactions under uncertainty.

arXiv: https://arxiv.org/abs/2612.00636

#worldmodels #robotics
```

</details>

---

### [QCG: Calibrated Directed Geometry for Planning with Visual World Models](https://arxiv.org/abs/2612.09709)

**Authors:** Yuanpeng He, Pengqi Wang, Fangjing Li, Lijian Li, Qingsong Wen et al. (10 authors)

**Published:** 2026-12-06 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.09709) | [PDF](https://arxiv.org/pdf/2612.09709)

<details>
<summary>Abstract</summary>

Visual world models support goal-image planning by predicting the consequences of candidate actions. A short predicted trajectory may cover only the initial stage of a necessary detour, so endpoint similarity can undervalue a useful route. Evaluating this progress calls for an estimate of the remaining cost to reach the goal. We introduce Quasimetric Cost-to-Go (QCG), which learns a directed estimate of remaining steps from recorded trajectories and predicted states to evaluate this progress. QCG uses step-count targets from training trajectories to learn nonnegative weights for visual distanc...

</details>

<details>
<summary>Share</summary>

```
QCG: Calibrated Directed Geometry for Planning with Visual World Models

Visual world models support goal-image planning by predicting the consequences of candidate actions.

arXiv: https://arxiv.org/abs/2612.09709

#worldmodels #robotics
```

</details>

---

### [Recovering Body-Specific Motion in Visual World Models of Cartoon Characters](https://arxiv.org/abs/2612.08822)

**Authors:** Amarnath R

**Published:** 2026-12-05 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08822) | [PDF](https://arxiv.org/pdf/2612.08822) | [Code](https://github.com/amarnathresearch/recovering-body-specific-motion)

<details>
<summary>Abstract</summary>

Latent video world models predict future frames of animated characters. Two characters that look identical can still move differently, because their bodies have different dynamics profiles. For example, a stiff blob and its bouncy twin reach different heights under the same jump command. However, to our knowledge, the stage at which a world model loses such differences between twins has not been traced. A difference can be lost in the encoder, the predictor or the decoder, and silhouette IoU does not show which, because one shared prediction can overlap both twins. We investigated this by deco...

</details>

<details>
<summary>Share</summary>

```
Recovering Body-Specific Motion in Visual World Models of Cartoon Characters

Latent video world models predict future frames of animated characters.

arXiv: https://arxiv.org/abs/2612.08822
Code: https://github.com/amarnathresearch/recovering-body-specific-motion

#worldmodels #robotics
```

</details>

---

### [Dynamic Airspace: A Benchmark for 4D Semantic Occupancy Generation for UAV](https://arxiv.org/abs/2612.08574)

**Authors:** Wenli Nong, Mingkang Zhou, Wenzhuo Zhou, Yixin Zhang, Lei Wang et al. (7 authors)

**Published:** 2026-12-05 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08574) | [PDF](https://arxiv.org/pdf/2612.08574) | [Project Page](https://zlsbksdxl.github.io/UAVX-page/)

<details>
<summary>Abstract</summary>

World models are becoming important for UAV embodied intelligence, as they enable agents to anticipate future environmental states before taking actions. However, many existing UAV world models still formulate world prediction primarily as 2D video generation, which overlooks the inherently 3D nature of UAV motion. Unlike ground agents, UAVs move freely in 3D space, and their future prediction should therefore capture 3D dynamic airspace, particularly changes in altitude along the vertical axis. Thus, in this paper, we present UAVX, a platform collecting large-scale data of dynamic 3D airspace...

</details>

<details>
<summary>Share</summary>

```
Dynamic Airspace: A Benchmark for 4D Semantic Occupancy Generation for UAV

World models are becoming important for UAV embodied intelligence, as they enable agents to anticipate future environmental states before taking actions.

arXiv: https://arxiv.org/abs/2612.08574
Project page: https://zlsbksdxl.github.io/UAVX-page/

#worldmodels #robotics
```

</details>

---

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

### [AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524)

**Authors:** Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen et al. (18 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.05524) | [PDF](https://arxiv.org/pdf/2612.05524) | [Project Page](https://nvlabs.github.io/AnyFlow/2.0)

<details>
<summary>Abstract</summary>

Joint trajectory and distribution distillation aims to preserve teacher dynamics and diversity while correcting distributional drift in few-step diffusion models. However, prior joint distillation methods such as AnyFlow still suffer from diversity loss. We attribute this to insufficient guidance within large transitions and the application of trajectory and distribution supervision to different states. To address these limitations, we introduce AnyFlow 2.0, a single-stage diffusion distillation framework trained with distributional trajectory regression (DTR). The key idea of DTR is that traj...

</details>

<details>
<summary>Share</summary>

```
AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression

Joint trajectory and distribution distillation aims to preserve teacher dynamics and diversity while correcting distributional drift in few-step diffusion models.

arXiv: https://arxiv.org/abs/2612.05524
Project page: https://nvlabs.github.io/AnyFlow/2.0

#worldmodels #robotics
```

</details>

---

### [Fast and Adaptive Visual Memory for Video and World Models](https://arxiv.org/abs/2612.04174)

**Authors:** Liyuan Zhu, Chao Liu, Julius Berner, Tao Sun, Ying Shen et al. (15 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04174) | [PDF](https://arxiv.org/pdf/2612.04174) | [Project Page](https://research.nvidia.com/labs/amri/projects/codecmem/)

<details>
<summary>Abstract</summary>

We present CodecMem, a fast (100+ fps) and adaptive codec for long-context video and world models. We introduce the first motion-compensated tubelet codec designed for generative video models: to encode an observation, it warps its own reconstruction of the previous frame with estimated flow and stores additional multi-scale tubelets only where this warping fails. We condition video models on this codec memory, which spans the whole history, in place of dense attention over every token of every past frame. On our benchmark that jointly tests retrieval, tracking, and spatial memory with up to 6...

</details>

<details>
<summary>Share</summary>

```
Fast and Adaptive Visual Memory for Video and World Models

We present CodecMem, a fast (100+ fps) and adaptive codec for long-context video and world models.

arXiv: https://arxiv.org/abs/2612.04174
Project page: https://research.nvidia.com/labs/amri/projects/codecmem/

#worldmodels #robotics
```

</details>

---

### [Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models](https://arxiv.org/abs/2612.04158)

**Authors:** Jinhao Li, Xinche Zhang, Shanghong Xie, Annan Wang, Zirong Ma et al. (11 authors)

**Published:** 2026-12-02 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04158) | [PDF](https://arxiv.org/pdf/2612.04158) | [Code](https://github.com/SWF-hao/LAPA)

<details>
<summary>Abstract</summary>

Hierarchical latent world models plan long-horizon behaviour by letting a high level propose subgoals that a low-level planner pursues. Because the high level is trained offline, it learns where the demonstrator goes, not where the agent's own low-level planner lands. We call this mismatch the competence gap, prove that offline data cannot identify it once the agent leaves the demonstrations' support, and find it in both HWM-style hierarchies and H-JEPA, where subgoals miss the agent's actual landing by 2-210x the high level's error on held-out demonstrations. We introduce Landing-Aware Planni...

</details>

<details>
<summary>Share</summary>

```
Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models

Hierarchical latent world models plan long-horizon behaviour by letting a high level propose subgoals that a low-level planner pursues.

arXiv: https://arxiv.org/abs/2612.04158
Code: https://github.com/SWF-hao/LAPA

#worldmodels #robotics
```

</details>

---

### [PILOT: Privileged-Information Learning Over Textual Simulation for Video Moment Retrieval](https://arxiv.org/abs/2612.03618)

**Authors:** Kun Wang, Yongkang Wong, Zongyao Li, Satoshi Yamazaki, Jianquan Liu et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page; robotics / embodied focus

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.03618) | [PDF](https://arxiv.org/pdf/2612.03618) | [Project Page](https://www.khylon.wang/paper/pilot)

<details>
<summary>Abstract</summary>

Video moment retrieval aims to localize the specific temporal segment in an untrimmed video described by a natural-language query. While recent multimodal large language models (MLLMs) generate intermediate reasoning steps prior to answering, their training objectives primarily reward the final predicted moment, leaving the reasoning indirectly supervised, hard to control, and weakly coupled to the prediction. To supervise it directly, we turn to learning using privileged information (LUPI), which suggests an ideal teacher: the world model behind the video, which knows why each answer is right...

</details>

<details>
<summary>Share</summary>

```
PILOT: Privileged-Information Learning Over Textual Simulation for Video Moment Retrieval

Video moment retrieval aims to localize the specific temporal segment in an untrimmed video described by a natural-language query.

arXiv: https://arxiv.org/abs/2612.03618
Project page: https://www.khylon.wang/paper/pilot

#worldmodels #robotics
```

</details>

---

### [DexUnity: Towards Unified Cross-Embodiment World Models for Dexterous Manipulation](https://arxiv.org/abs/2612.01411)

**Authors:** Junbin Xie, Kaixi Zhou, Zhuo Li, Mingyue Zhou, Ruibing Hou et al. (7 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; 2 distinct keyword hits; robotics / embodied focus

**Also relevant to:** Egocentric Data

**Links:** [arXiv](https://arxiv.org/abs/2612.01411) | [PDF](https://arxiv.org/pdf/2612.01411)

<details>
<summary>Abstract</summary>

Action-conditioned video world models predict future visual observations given candidate actions, offering a promising paradigm for robotic planning and learning. In dexterous manipulation, accurate prediction requires capturing fine-grained finger coordination, since subtle changes in hand kinematics can alter hand-object contacts and subsequent object motion. Collecting diverse demonstrations with dexterous robotic hands at scale remains costly. Egocentric human videos offer abundant examples of finger coordination and hand-object interactions, while robot demonstrations ground predictions i...

</details>

<details>
<summary>Share</summary>

```
DexUnity: Towards Unified Cross-Embodiment World Models for Dexterous Manipulation

Action-conditioned video world models predict future visual observations given candidate actions, offering a promising paradigm for robotic planning and learning.

arXiv: https://arxiv.org/abs/2612.01411

#worldmodels #robotics
```

</details>

---

### [EvoGauss: A Multimodal Structured Gaussian Evolution World Model For Occupancy Forecasting and Planning](https://arxiv.org/abs/2612.00716)

**Authors:** Kanglin Ning, Xingtao Wang, Wenrui Li, Kaiyuan Dong, Yu Gong et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00716) | [PDF](https://arxiv.org/pdf/2612.00716)

<details>
<summary>Abstract</summary>

Occupancy-based world models connect three-dimensional scene understanding with future prediction and planning for autonomous driving. Current methods have two limitations: limited perception quality leaves scene initialization incomplete, while the lack of explicit local rigidity constraints permits structural drift during prediction. We propose EvoGauss a multimodal structured Gaussian evolution world model that addresses scene initialization and predictive consistency within a unified framework. EvoGauss reuses semantic Gaussians and encoder features from camera--LiDAR perception, then recu...

</details>

<details>
<summary>Share</summary>

```
EvoGauss: A Multimodal Structured Gaussian Evolution World Model For Occupancy Forecasting and Planning

Occupancy-based world models connect three-dimensional scene understanding with future prediction and planning for autonomous driving.

arXiv: https://arxiv.org/abs/2612.00716

#worldmodels #robotics
```

</details>

---

### [W-MoE: Predictive World-Model-Grounded Routing for Residual Flow Skill Experts](https://arxiv.org/abs/2612.11015)

**Authors:** Xintao Chao, Yushan Liu, Yanrui Xu, Hongsheng Li, Lingfeng Zhang et al. (11 authors)

**Published:** 2026-12-07 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.11015) | [PDF](https://arxiv.org/pdf/2612.11015)

<details>
<summary>Abstract</summary>

Action chunking amortizes inference in vision-language-action policies, but during long-horizon manipulation a single chunk can span several skills. A policy must therefore decide which positions within a chunk need correction and how much of the chunk to execute before replanning. We introduce W-MoE (World-Model-Grounded Mixture of Experts), which makes both decisions from the predicted consequences of a shared nominal plan. A World Model predicts the multi-horizon latent consequences of a 16-step nominal plan, and a Temporal Router uses them to assign one of six residual flow experts, or no...

</details>

<details>
<summary>Share</summary>

```
W-MoE: Predictive World-Model-Grounded Routing for Residual Flow Skill Experts

Action chunking amortizes inference in vision-language-action policies, but during long-horizon manipulation a single chunk can span several skills.

arXiv: https://arxiv.org/abs/2612.11015

#worldmodels #robotics
```

</details>

---

### [Adaptive Residual Transport for Counterfactual World Models](https://arxiv.org/abs/2612.09871)

**Authors:** Ning Ning

**Published:** 2026-12-06 | **Categories:** cs.LG, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.09871) | [PDF](https://arxiv.org/pdf/2612.09871)

<details>
<summary>Abstract</summary>

Counterfactual World Models (CWMs) extend world models from predicting outcomes under chosen actions to inferring what would have happened under an alternative action in the same observed event, holding the underlying disturbance realization fixed. When actions change the magnitude or orientation of that disturbance's effect, accurate counterfactual prediction requires adapting the observed factual residual to the alternative action. We introduce Adaptive Residual Transport (ART), which separates covariance scale and shape to select constant, gain, rotation, or combined disturbance geometry fr...

</details>

<details>
<summary>Share</summary>

```
Adaptive Residual Transport for Counterfactual World Models

Counterfactual World Models (CWMs) extend world models from predicting outcomes under chosen actions to inferring what would have happened under an alternative action in the same observed event, holding the underlying...

arXiv: https://arxiv.org/abs/2612.09871

#worldmodels #robotics
```

</details>

---

### [Physics-Aware Retargeting and Minute-Scale Motion Tracking on a Real Robot](https://arxiv.org/abs/2612.09601)

**Authors:** Huy Quang Dao, Le Chuong Nguyen

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.09601) | [PDF](https://arxiv.org/pdf/2612.09601)

<details>
<summary>Abstract</summary>

We show that a whole-body motion tracking policy trained in 15 minutes on one GPU can run on a real humanoid robot when two things match the hardware: the reference motions and the training robot. The reference motions come from physics-aware retargeting performed on a model of the target robot, with its joint friction and self-collisions; the tracking policy is trained with InstantTrack, a minute-scale world-model trainer, on a training robot with the same physical effects and domain randomization. We verify the approach on a Unitree G1. Retargeting on the robot model removes nearly all self-...

</details>

<details>
<summary>Share</summary>

```
Physics-Aware Retargeting and Minute-Scale Motion Tracking on a Real Robot

We show that a whole-body motion tracking policy trained in 15 minutes on one GPU can run on a real humanoid robot when two things match the hardware: the reference motions and the training robot.

arXiv: https://arxiv.org/abs/2612.09601

#worldmodels #robotics
```

</details>

---

### [SoundMimic: Tracking Hand Motion and Contact Sound through a Differentiable Acoustic World Model](https://arxiv.org/abs/2612.09444)

**Authors:** Ruochen Hou, Dennis W. Hong

**Published:** 2026-12-06 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.09444) | [PDF](https://arxiv.org/pdf/2612.09444)

<details>
<summary>Abstract</summary>

Most manipulation skills are judged by where objects end up. Some are judged by what is heard: in ASMR-style tapping, knocking and scratching the object stays in place, and the outcome is the sound of the hand on it. A robot hand that only follows the human hand's motion gets such contacts wrong, and the object does not move, so its motion gives no correction. The recorded sound carries the missing contact information: every contact makes the object vibrate, and one inexpensive microphone records it from anywhere on the hand, including the nails and the finger joints, which tactile sensors do...

</details>

<details>
<summary>Share</summary>

```
SoundMimic: Tracking Hand Motion and Contact Sound through a Differentiable Acoustic World Model

Most manipulation skills are judged by where objects end up.

arXiv: https://arxiv.org/abs/2612.09444

#worldmodels #robotics
```

</details>

---

### [$Δ$-Plan: World-Model Planning Before the Next Frame via Differential Solution Tracking](https://arxiv.org/abs/2612.08946)

**Authors:** Run Wang, Liang Wu, Alapati Tuerxun, Ján Drgoňa, Yilin Mo

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.08946) | [PDF](https://arxiv.org/pdf/2612.08946)

<details>
<summary>Abstract</summary>

World models enable robots to predict the consequences of candidate actions and optimize action sequences at inference time without additional policy training. However, online optimization can delay responses to new observations and external disturbances. We present $Δ$-Plan, a controller that enables fast feedback with frozen world models by tracking the sensitivity of optimal action sequences to the initial state. Unlike existing methods that initiate replanning only after a new frame arrives, $Δ$-Plan prepares the feedback response in advance, enabling \textit{Preparation--Feedback Separati...

</details>

<details>
<summary>Share</summary>

```
$Δ$-Plan: World-Model Planning Before the Next Frame via Differential Solution Tracking

World models enable robots to predict the consequences of candidate actions and optimize action sequences at inference time without additional policy training.

arXiv: https://arxiv.org/abs/2612.08946

#worldmodels #robotics
```

</details>

---

### [What-If Weights: Adapting a Frozen World Model to Physical Faults with a Few Dials](https://arxiv.org/abs/2612.08607)

**Authors:** Mohammed Ishaq Ansari, Naveed Akhtar

**Published:** 2026-12-05 | **Categories:** cs.RO, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.08607) | [PDF](https://arxiv.org/pdf/2612.08607)

<details>
<summary>Abstract</summary>

World models let a robot plan by predicting the outcomes of its commands before executing them. Once trained, however, a world model is frozen at the physics of its training data, while the physics of a deployed robot can change at any time. For instance, when a motor starts responding more strongly than before, the model's predictions err in the same direction at every step, and the planner fails on attempt after attempt. Existing remedies either relearn many parameters from the few transitions observed on the robot, which is slow, or must be built into training, which excludes already traine...

</details>

<details>
<summary>Share</summary>

```
What-If Weights: Adapting a Frozen World Model to Physical Faults with a Few Dials

World models let a robot plan by predicting the outcomes of its commands before executing them.

arXiv: https://arxiv.org/abs/2612.08607

#worldmodels #robotics
```

</details>

---

### [Action-Efficient Planning with Memory-Augmented Latent World Models](https://arxiv.org/abs/2612.08301)

**Authors:** Dongkyu Cho, Rumi Chunara

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.08301) | [PDF](https://arxiv.org/pdf/2612.08301)

<details>
<summary>Abstract</summary>

Latent world models let robots predict the consequences of candidate actions. When the dynamics change at deployment, can a robot use its prediction errors to reach its current goal sooner? We add a small external action-gated memory that starts blank on each attempt. Every five actions, the robot compares the predicted outcome with the observed one and updates the memory. At the next replan, each candidate action controls how strongly the stored correction affects its forecast. In simulated pushing across seven object shapes, adding memory to AdaJEPA's standard weight updates let a sampling p...

</details>

<details>
<summary>Share</summary>

```
Action-Efficient Planning with Memory-Augmented Latent World Models

Latent world models let robots predict the consequences of candidate actions.

arXiv: https://arxiv.org/abs/2612.08301

#worldmodels #robotics
```

</details>

---

### [Compositional Embodied World Models via Implicit Coupling](https://arxiv.org/abs/2612.07233)

**Authors:** Shaopeng Yi, Chunyan Wang, Wei Dong

**Published:** 2026-12-04 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.07233) | [PDF](https://arxiv.org/pdf/2612.07233)

<details>
<summary>Abstract</summary>

This paper proposes a compositional world modeling approach via differentiable implicit coupling. The proposed method consists of three parts: two world models trained independently, a six-dimensional spatial wrench interface designed, and a gradient-recomputation scheme to accelerate execution. First, an external payload response world model for the nominal robot model and a payload world model are trained in independent environments. Second, a six-dimensional spatial wrench interface is designed to connect the two world models via linearized implicit coupling with synchronized state updates....

</details>

<details>
<summary>Share</summary>

```
Compositional Embodied World Models via Implicit Coupling

This paper proposes a compositional world modeling approach via differentiable implicit coupling.

arXiv: https://arxiv.org/abs/2612.07233

#worldmodels #robotics
```

</details>

---

### [HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation](https://arxiv.org/abs/2612.05107)

**Authors:** Haoyuan Hu

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.05107) | [PDF](https://arxiv.org/pdf/2612.05107)

<details>
<summary>Abstract</summary>

When a robot agent reviews its execution history, it may find that its existing skills cannot meet a task requirement. It can import established skills from the web to fill the gap. As the library grows, however, several skills may serve the same purpose, leaving the agent to decide which one suits the scene. We introduce HandoffSelect to address this choice. An outer agent retrieves, adapts, and tests external skills when it identifies a capability gap. An inner agent reads descriptions of competing skills from memory and uses an action-conditioned world model to generate video previews of th...

</details>

<details>
<summary>Share</summary>

```
HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation

When a robot agent reviews its execution history, it may find that its existing skills cannot meet a task requirement.

arXiv: https://arxiv.org/abs/2612.05107

#worldmodels #robotics
```

</details>

---

### [Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759)

**Authors:** Guoxi Huang

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI, cs.GR | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.04759) | [PDF](https://arxiv.org/pdf/2612.04759) | [Project Page](https://bincver.github.io/nostos)

<details>
<summary>Abstract</summary>

When a user explores an interactive video world and returns to an earlier viewpoint, the surrounding scene should still be there even as characters and vehicles move on. Current streaming world models lack this place permanence: even with a full lifelong key-value (KV) cache, past tokens remain in their original camera views, so the scene drifts upon return. We present Nostos, a view-aligned projective memory for streaming video diffusion transformers (DiTs) that adds only 0.115% trainable parameters without modifying the backbone or its KV cache. At each segment, Nostos retrieves recent and l...

</details>

<details>
<summary>Share</summary>

```
Nostos: Towards Place Permanence in Interactive World Generation

When a user explores an interactive video world and returns to an earlier viewpoint, the surrounding scene should still be there even as characters and vehicles move on.

arXiv: https://arxiv.org/abs/2612.04759
Project page: https://bincver.github.io/nostos

#worldmodels #robotics
```

</details>

---

### [Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation](https://arxiv.org/abs/2612.01845)

**Authors:** Shuyang Hao, Shuaijun Liu, Chenglong Zhang, Feiyang You, Ningxin Su

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Also relevant to:** Vision-Language-Action Models

**Links:** [arXiv](https://arxiv.org/abs/2612.01845) | [PDF](https://arxiv.org/pdf/2612.01845)

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models excel in robotic manipulation but often lack the explicit 3D physical foresight required for complex interactions. While integrating world models enables the anticipation of future states, unconditionally forecasting the entire global scene inherently dilutes a model's representational capacity, yielding imprecise spatial priors. In reality, physical interactions are strictly skill-dependent: the spatial geometric focus required to pick up an object differs drastically from the planar dynamics needed to push it. To address this, we propose Anticipating Physi...

</details>

<details>
<summary>Share</summary>

```
Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation

Vision-Language-Action (VLA) models excel in robotic manipulation but often lack the explicit 3D physical foresight required for complex interactions.

arXiv: https://arxiv.org/abs/2612.01845

#worldmodels #robotics
```

</details>

---

### [ShiftWM-Bench: Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts](https://arxiv.org/abs/2612.01237)

**Authors:** Xu-Jing Ye, Yuan-Gen Wang

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.01237) | [PDF](https://arxiv.org/pdf/2612.01237)

<details>
<summary>Abstract</summary>

Pretrained latent world models are typically evaluated under fixed within-episode dynamics, although changes during execution can invalidate the action-outcome relationships used for planning. We introduce ShiftWM-Bench, a benchmark of four task-specific, state-triggered dynamics changes in manipulation and navigation, with event timing and response parameters hidden from the planner. We study a planning stack with two complementary components and no test-time parameter updates. Proposal Shift combines latent retrieval, cross-entropy method (CEM) initialization, and reliability-weighted action...

</details>

<details>
<summary>Share</summary>

```
ShiftWM-Bench: Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts

Pretrained latent world models are typically evaluated under fixed within-episode dynamics, although changes during execution can invalidate the action-outcome relationships used for planning.

arXiv: https://arxiv.org/abs/2612.01237

#worldmodels #robotics
```

</details>

---

### [MetaBioFab: towards a world model for self-building and self-planning biofoundries](https://arxiv.org/abs/2612.01229)

**Authors:** Yuan Gao, Tong Si

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.01229) | [PDF](https://arxiv.org/pdf/2612.01229)

<details>
<summary>Abstract</summary>

Autonomous science calls for AI that can help design the laboratories in which it experiments. Building biofoundries and translating scientific goals into executable workflows draw on scarce expertise spanning biology, automation and systems integration. A laboratory world model could help AI reason from scientific goals to the capabilities a facility would need (self-building), and from a proposed configuration to executable experimental plans (self-planning). We developed MetaBioFab as a step toward this vision. It uses a shared executable model to generate and rehearse experimental plans an...

</details>

<details>
<summary>Share</summary>

```
MetaBioFab: towards a world model for self-building and self-planning biofoundries

Autonomous science calls for AI that can help design the laboratories in which it experiments.

arXiv: https://arxiv.org/abs/2612.01229

#worldmodels #robotics
```

</details>

---

### [Same Goal, Wrong Plan-Goal-Image Attacks on World-Model Planning](https://arxiv.org/abs/2612.00695)

**Authors:** Hyungmin Kim, Jinhyeok Jang, Min-Gyu Kim

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00695) | [PDF](https://arxiv.org/pdf/2612.00695)

<details>
<summary>Abstract</summary>

Why would a robot reject a plan that would reach its target? A visual world-model planner scores plans by comparing their predicted outcomes with a goal image. A successful plan can lead a failing one by only a small margin. A barely noticeable change to the goal image can reverse that choice, but the final outcome does not reveal the plan left behind. We replay recorded candidates to find which ones reach the target. Using their predictions and replay outcomes, we perturb only the goal used for scoring. With the same plans and predictions, the planner chooses a failure in about two thirds of...

</details>

<details>
<summary>Share</summary>

```
Same Goal, Wrong Plan-Goal-Image Attacks on World-Model Planning

Why would a robot reject a plan that would reach its target?

arXiv: https://arxiv.org/abs/2612.00695

#worldmodels #robotics
```

</details>

---

### [Placing the Bottleneck: Spatial Latent Scene Representations for World Models](https://arxiv.org/abs/2612.11483)

**Authors:** Maciej Lewandowski, Michael Pearce, Tsun-Yi Yang, Thomas J. Cashman

**Published:** 2026-12-07 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.11483) | [PDF](https://arxiv.org/pdf/2612.11483)

<details>
<summary>Abstract</summary>

Reliable models of the physical world must preserve geometric structure as they predict scenes across viewpoints. In novel view synthesis, highway architectures preserve observation-derived features and their camera provenance, achieving strong reconstruction quality at the cost of decoder-visible context that grows with the number of observations. Fixed bottlenecks compress observations into a bounded, reusable scene memory, often at the cost of reconstruction quality. We investigate how much of this gap arises from limited capacity and how much from losing the geometric relation between memo...

</details>

<details>
<summary>Share</summary>

```
Placing the Bottleneck: Spatial Latent Scene Representations for World Models

Reliable models of the physical world must preserve geometric structure as they predict scenes across viewpoints.

arXiv: https://arxiv.org/abs/2612.11483

#worldmodels #robotics
```

</details>

---

### [Realistic but Not Reactive? Decomposing How Learned World Models Predict the Effects of an Agent's Actions on Other Actors](https://arxiv.org/abs/2612.11367)

**Authors:** John Donaghy

**Published:** 2026-12-07 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.11367) | [PDF](https://arxiv.org/pdf/2612.11367)

<details>
<summary>Abstract</summary>

We evaluate how accurately learned world models predict the effects of an agent's actions on other actors. Three simulator runs share an initial state and noise sequence. Comparing a planned action with a null action gives its total effect. Repeating the plan with other actors' decisions fixed at their null values gives the direct effect relative to the null run. The remaining effect is the reaction. Across 1107 models from seven families, the association between realism rank and reaction NMSE (squared total-effect error divided by reaction energy) varies by domain (Kendall rank correlations o...

</details>

<details>
<summary>Share</summary>

```
Realistic but Not Reactive? Decomposing How Learned World Models Predict the Effects of an Agent's Actions on Other Actors

We evaluate how accurately learned world models predict the effects of an agent's actions on other actors.

arXiv: https://arxiv.org/abs/2612.11367

#worldmodels #robotics
```

</details>

---

### [VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures](https://arxiv.org/abs/2612.11319)

**Authors:** Yihan Su, Yuhao Quan, Xiaoyu Xiao, Haoran Zhang, Xubo Yang et al. (7 authors)

**Published:** 2026-12-07 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.11319) | [PDF](https://arxiv.org/pdf/2612.11319)

<details>
<summary>Abstract</summary>

Recent video generation and world models can synthesize visually compelling futures, yet their ability to capture real-world physics remains unclear. Existing physics evaluations largely rely on hand-crafted rules or learned judges, requiring the evaluator to infer what should physically happen. We introduce VidPhysOracle, a benchmark and physically grounded video dataset that evaluates generated futures against oracle trajectories produced by physical simulation. Rather than asking whether a video merely looks physically plausible, VidPhysOracle measures how closely its dynamics match a known...

</details>

<details>
<summary>Share</summary>

```
VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures

Recent video generation and world models can synthesize visually compelling futures, yet their ability to capture real-world physics remains unclear.

arXiv: https://arxiv.org/abs/2612.11319

#worldmodels #robotics
```

</details>

---

### [NFL-World: A Multimodal World Model for Understanding American Football Plays](https://arxiv.org/abs/2612.10827)

**Authors:** Haisen Kang, Chen Xu, Michael J. Lopez, Ronald Yurko, Chenyan Xiong

**Published:** 2026-12-07 | **Categories:** cs.LG, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.10827) | [PDF](https://arxiv.org/pdf/2612.10827)

<details>
<summary>Abstract</summary>

We introduce NFL-World, a multimodal world model for American football that learns compact, predictive game-state representations from synchronized video and player tracking. NFL-World first learns modality-specific representations through temporal prediction and compresses them into latent tokens. It then interleaves these tokens in a causal transformer trained to predict successive modality representations, integrating player interactions and visual context into a shared predictive state. Experiments show that NFL-World achieves the best overall performance among the evaluated methods in pla...

</details>

<details>
<summary>Share</summary>

```
NFL-World: A Multimodal World Model for Understanding American Football Plays

We introduce NFL-World, a multimodal world model for American football that learns compact, predictive game-state representations from synchronized video and player tracking.

arXiv: https://arxiv.org/abs/2612.10827

#worldmodels #robotics
```

</details>

---

### [Recover, Then Reinforce: Post-Training Distilled World Models for Long-Horizon Interaction](https://arxiv.org/abs/2612.09450)

**Authors:** Chuyang Ke, Nikhil Vemuri, Kuangxiao Gu, Gabriele Serussi, Kfir Aberman et al. (7 authors)

**Published:** 2026-12-06 | **Categories:** cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.09450) | [PDF](https://arxiv.org/pdf/2612.09450)

<details>
<summary>Abstract</summary>

World models enable interactive generation by evolving virtual environments in response to user actions. While traditionally driven by discrete controls, real-time video-to-video world models support richer interactions by continuously responding to visual inputs. Such interactions can span long horizons, requiring the generated world to remain consistent with the input. However, these behaviors are often sparsely represented in training data and fragile in aggressively distilled autoregressive generators. Mode-seeking distillation can suppress rare interaction trajectories, leaving successful...

</details>

<details>
<summary>Share</summary>

```
Recover, Then Reinforce: Post-Training Distilled World Models for Long-Horizon Interaction

World models enable interactive generation by evolving virtual environments in response to user actions.

arXiv: https://arxiv.org/abs/2612.09450

#worldmodels #robotics
```

</details>

---

### [The Idea Gap: Why Open LLM Agents Fail New Environments](https://arxiv.org/abs/2612.08999)

**Authors:** Satyam Dwivedi, Nishi Kumari, Diwakar Mishra, Avinash Pandey, Anurag Purushottam et al. (8 authors)

**Published:** 2026-12-05 | **Categories:** cs.AI, cs.CL, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; code repo

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.08999) | [PDF](https://arxiv.org/pdf/2612.08999) | [Code](https://github.com/maestrosatyam/arc-prize-2026)

<details>
<summary>Abstract</summary>

When a language-model agent fails an unseen task, the score does not say what was missing: context, tools, time, a world model, a larger model, or the idea. We measure it on the agent's own failures: on ARC-AGI-3, where an agent must learn an unseen game from its actions, we replay 35 failed level attempts of the strongest open agent, restore its conversation and code, and continue under one change at a time against repeated runs of the unchanged agent. Clears with the level's key idea supplied minus clears without it is the agent's idea gap, corrected with a same-length placebo. Rules written...

</details>

<details>
<summary>Share</summary>

```
The Idea Gap: Why Open LLM Agents Fail New Environments

When a language-model agent fails an unseen task, the score does not say what was missing: context, tools, time, a world model, a larger model, or the idea.

arXiv: https://arxiv.org/abs/2612.08999
Code: https://github.com/maestrosatyam/arc-prize-2026

#worldmodels #robotics
```

</details>

---

### [Learning to imagine the engagement: a world model for planning asset defense under partial observability](https://arxiv.org/abs/2612.08570)

**Authors:** Reza T. Batley, Darshan Sarojini, Sourav Saha

**Published:** 2026-12-05 | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.08570) | [PDF](https://arxiv.org/pdf/2612.08570)

<details>
<summary>Abstract</summary>

Defending ground assets against a raid hinges on when to commit limited resources and which threats to engage under imperfect information. Not only do sensor measurements carry noise, but whether all threats have been detected is not known. A competent planner must account for the possibility that future threats may appear. This work introduces Athena, a generative world model architecture. Athena is adapted here to learn the evolution of multi-agent engagements from logged data. It comprises two principal networks: the observer, which maintains a predictive belief from noisy measurements, and...

</details>

<details>
<summary>Share</summary>

```
Learning to imagine the engagement: a world model for planning asset defense under partial observability

Defending ground assets against a raid hinges on when to commit limited resources and which threats to engage under imperfect information.

arXiv: https://arxiv.org/abs/2612.08570

#worldmodels #robotics
```

</details>

---

### [WeLD: Label-Free Distillation of Weak-Form Estimators for Physical World Models](https://arxiv.org/abs/2612.08407)

**Authors:** Cedrique Shum-Tim, Shayan Hajhashemi, Satya Prakash, Amin Emad

**Published:** 2026-12-04 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.08407) | [PDF](https://arxiv.org/pdf/2612.08407)

<details>
<summary>Abstract</summary>

Physical world models must often adapt to unknown episode-specific dynamics such as wave speeds, diffusivity, or dispersion from sparse, noisy observations in order to predict how a new state will evolve. Supervised neural inverse maps require ground-truth labels and degrade on unseen initial conditions (ICs), whereas classical weak-form estimators require long windows and frequently become ill-conditioned or undefined on two noisy frames. We introduce Weak-form Label-free Distillation (WeLD), which combines label-free full-trajectory weak-form distillation with scale-safe and, on periodic dom...

</details>

<details>
<summary>Share</summary>

```
WeLD: Label-Free Distillation of Weak-Form Estimators for Physical World Models

Physical world models must often adapt to unknown episode-specific dynamics such as wave speeds, diffusivity, or dispersion from sparse, noisy observations in order to predict how a new state will evolve.

arXiv: https://arxiv.org/abs/2612.08407

#worldmodels #robotics
```

</details>

---

### [Re-Aim: Correcting Trajectory Drift in Frozen Video World Models](https://arxiv.org/abs/2612.07976)

**Authors:** Alican Karaomer, Yordanka Velikova, Liming Kuang, Luca Collorone, Sarah Parisot et al. (9 authors)

**Published:** 2026-12-04 (updated 2026-12-07) | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.07976) | [PDF](https://arxiv.org/pdf/2612.07976)

<details>
<summary>Abstract</summary>

Camera-controlled video world models enable long-horizon scene exploration, yet their realized camera trajectories can drift substantially from the commanded ones. Standard trajectory alignment can obscure this drift, masking 75 to 95 percent of the position error across six released models. We introduce Re-Aim, a training-free, plug-and-play closed-loop controller that corrects camera drift in frozen world models. After each generated chunk, Re-Aim estimates the realized camera pose from generated frames and re-aims subsequent commands towards the planned trajectory. An online motion-response...

</details>

<details>
<summary>Share</summary>

```
Re-Aim: Correcting Trajectory Drift in Frozen Video World Models

Camera-controlled video world models enable long-horizon scene exploration, yet their realized camera trajectories can drift substantially from the commanded ones.

arXiv: https://arxiv.org/abs/2612.07976

#worldmodels #robotics
```

</details>

---

### [ExAbs-JEPA: Learning Execution-Aware Abstractions for Hierarchical World Models](https://arxiv.org/abs/2612.07358)

**Authors:** Junhao Chen, Zhen Tian, Ling Chen, Liangjian Wen, Xia Hua et al. (6 authors)

**Published:** 2026-12-04 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.07358) | [PDF](https://arxiv.org/pdf/2612.07358)

<details>
<summary>Abstract</summary>

Hierarchical world models extend planning horizons by letting a high-level model propose waypoints for a short-horizon controller to reach. Their temporal abstractions, however, are typically learned from offline trajectories without regard to the controller that must realize them: a transition that is easy to predict may be infeasible for the controller within its budget, and similarity between full latent states can overlook the specific change a waypoint requests. In execution-aware abstraction learning (ExAbs), the controller shapes both what the hierarchy learns to request and how each re...

</details>

<details>
<summary>Share</summary>

```
ExAbs-JEPA: Learning Execution-Aware Abstractions for Hierarchical World Models

Hierarchical world models extend planning horizons by letting a high-level model propose waypoints for a short-horizon controller to reach.

arXiv: https://arxiv.org/abs/2612.07358

#worldmodels #robotics
```

</details>

---

### [Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds](https://arxiv.org/abs/2612.07009)

**Authors:** Yi-Hua Huang, Peter Hedman, Tuotuo Li, Ziyi Yang, Jan-Michael Frahm et al. (7 authors)

**Published:** 2026-12-04 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.07009) | [PDF](https://arxiv.org/pdf/2612.07009) | [Project Page](https://yihua7.github.io/OnTo-website/)

<details>
<summary>Abstract</summary>

Interactive video worlds for self-driving, embodied AI, and entertainment require controllable navigation, persistent appearance, and dynamic environments that respond to actions and simulation. Existing camera-conditioned causal, few-step video models often drift from commanded trajectories, especially during turns, mislocalize memory inferred from generated frames, and render inconsistent revisits. Onto grounds its causal, few-step renderer in an explicit 3D scaffold established before rendering: it conditions on scaffold depth to follow commanded cameras, stores generated appearance in memo...

</details>

<details>
<summary>Share</summary>

```
Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds

Interactive video worlds for self-driving, embodied AI, and entertainment require controllable navigation, persistent appearance, and dynamic environments that respond to actions and simulation.

arXiv: https://arxiv.org/abs/2612.07009
Project page: https://yihua7.github.io/OnTo-website/

#worldmodels #robotics
```

</details>

---

### [Decodable, Not Transferable: Latent Actions Across Worlds](https://arxiv.org/abs/2612.06101)

**Authors:** Alessio Colombo, May Lee, Elyanne Oey, Isabelle A. Kampono, Stipe Frkovic et al. (7 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; project page

**Links:** 🔗 [arXiv](https://arxiv.org/abs/2612.06101) | [PDF](https://arxiv.org/pdf/2612.06101) | [Project Page](https://sland0r.github.io/decodable-not-transferable/)

<details>
<summary>Abstract</summary>

Latent action models aim to make unlabeled video useful for learning controllable world models by inferring latent actions from visual transitions. For these latents to serve as reusable action representations, however, their semantics must remain consistent across changes in visual context and environment. We ask what action-related structure can be identified in pretrained latent action model representations, and whether this structure can support action prediction in known and unknown environments. We answer it as three nested questions: (i) how is action information (controller labels) enc...

</details>

<details>
<summary>Share</summary>

```
Decodable, Not Transferable: Latent Actions Across Worlds

Latent action models aim to make unlabeled video useful for learning controllable world models by inferring latent actions from visual transitions.

arXiv: https://arxiv.org/abs/2612.06101
Project page: https://sland0r.github.io/decodable-not-transferable/

#worldmodels #robotics
```

</details>

---

### [From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making](https://arxiv.org/abs/2612.03548)

**Authors:** Peng-zhe Mao, Yu-Wei Zhan, Qihe Pan, Xiao-Qian Liu, Zhen-Duo Chen et al. (8 authors)

**Published:** 2026-12-02 (updated 2026-12-07) | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.03548) | [PDF](https://arxiv.org/pdf/2612.03548)

<details>
<summary>Abstract</summary>

Long-horizon embodied tasks require effective action selection and reliable task-completion assessment. Existing methods based on multimodal large language models (MLLMs) make decisions from instructions and interaction histories, but typically lack explicit modeling of task-progress dynamics, limiting reliable completion assessment and termination. Environment-centric world models predict environmental changes, yet environmental dynamics are not equivalent to task progress, and such predictions alone are insufficient to determine task completion. To this end, we propose World Dynamics to Task...

</details>

<details>
<summary>Share</summary>

```
From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making

Long-horizon embodied tasks require effective action selection and reliable task-completion assessment.

arXiv: https://arxiv.org/abs/2612.03548

#worldmodels #robotics
```

</details>

---

### [OccCopy: History-Anchored Token Copying for Occupancy World Models](https://arxiv.org/abs/2612.08146)

**Authors:** Han Huang, Dingkang Yang, Peng Sun, Lulu Guo, Yang Liu et al. (7 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.08146) | [PDF](https://arxiv.org/pdf/2612.08146)

<details>
<summary>Abstract</summary>

Occupancy world models forecast how road users and infrastructure will occupy the space around an automated vehicle, so that candidate trajectories can be checked for collisions. Because most occupied space is static, much of the future is the observed past seen from a new viewpoint. We exploit and examine this property on Occ3D-nuScenes. We propose OccCopy, a copy head with 23,522 parameters for autoregressive token-based world models. At every step, our head warps the last observed frame into the ego frame predicted by the base model, lets each cell point to aligned tokens nearby, and mixes...

</details>

<details>
<summary>Share</summary>

```
OccCopy: History-Anchored Token Copying for Occupancy World Models

Occupancy world models forecast how road users and infrastructure will occupy the space around an automated vehicle, so that candidate trajectories can be checked for collisions.

arXiv: https://arxiv.org/abs/2612.08146

#worldmodels #robotics
```

</details>

---

### [What do elite plans tell us? Matched controls for visual world-model planning](https://arxiv.org/abs/2612.00814)

**Authors:** Alexandre Cassimiro Andreani

**Published:** 2026-12-01 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00814) | [PDF](https://arxiv.org/pdf/2612.00814)

<details>
<summary>Abstract</summary>

A visual planner keeps the action sequences with the lowest predicted cost for its next round of search. Does learning to rank plans on opposite sides of that cutoff help an agent reach its goal? In Wall, we tested whether the agent could navigate when a doorway moved (adaptation) and still solve tasks with the doorway in its original position (retention). In a pilot, ranking across the cutoff (frontier ranking) solved eight more adaptation tasks than uniform ranking and one more than multistep regression alone. We then tested 64 new tasks, 32 per layout. Regression solved more adaptation task...

</details>

<details>
<summary>Share</summary>

```
What do elite plans tell us? Matched controls for visual world-model planning

A visual planner keeps the action sequences with the lowest predicted cost for its next round of search.

arXiv: https://arxiv.org/abs/2612.00814

#worldmodels #robotics
```

</details>

---

### [Ensemble World Models for Multi-Agent Reinforcement Learning in Cooperative Robotics](https://arxiv.org/abs/2612.09071)

**Authors:** Mubai Ding, Yisen Li, Nuo Lei, Hao Zhang

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.09071) | [PDF](https://arxiv.org/pdf/2612.09071)

<details>
<summary>Abstract</summary>

Cooperative humanoid transport requires robots to move a shared load while maintaining balance and support, yet each robot's motion is altered by its partners and the controller executing its commands, making coordinated policy improvement difficult. Differentiable world models can anticipate these coupled effects, but agreement between model and critic gradients for the team can conceal disagreement for an individual robot, leaving conflicting learning signals unresolved. To address this problem, we propose world-model residual guidance (WMRG), which learns corrections to existing control com...

</details>

<details>
<summary>Share</summary>

```
Ensemble World Models for Multi-Agent Reinforcement Learning in Cooperative Robotics

Cooperative humanoid transport requires robots to move a shared load while maintaining balance and support, yet each robot's motion is altered by its partners and the controller executing its commands, making coordina...

arXiv: https://arxiv.org/abs/2612.09071

#worldmodels #robotics
```

</details>

---

### [SlipWM: A Transmission-Aware World Model for Robotic Colonoscopy](https://arxiv.org/abs/2612.08226)

**Authors:** Tuan-Anh Le, Anh Mai Vu, Son Thai Ly, Vishal M. Patel, Farshid Alambeigi et al. (6 authors)

**Published:** 2026-12-04 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.08226) | [PDF](https://arxiv.org/pdf/2612.08226)

<details>
<summary>Abstract</summary>

A world model can follow a command faithfully and still be wrong about a flexible robot: between the motor that pushes the insertion tube of an endoscope and the camera at its tip lies a hidden transmission state, such as roller slip, shaft buckling or tip contact, that decides whether a push moves the tip at all. We study this problem on a public robotic colonoscopy dataset that records commands, motor encoders, endoscopic video and an electromagnetically (EM) tracked tip, and use the tracker as physical ground truth for what each command did. In 21% of the seconds in which the robot pushes a...

</details>

<details>
<summary>Share</summary>

```
SlipWM: A Transmission-Aware World Model for Robotic Colonoscopy

A world model can follow a command faithfully and still be wrong about a flexible robot: between the motor that pushes the insertion tube of an endoscope and the camera at its tip lies a hidden transmission state, suc...

arXiv: https://arxiv.org/abs/2612.08226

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

### [Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients](https://arxiv.org/abs/2612.06199)

**Authors:** Tianhao Zang, Pengfei Zhou, Hanyu Zhou, Haidong Huang, Shixuan Chen et al. (6 authors)

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.06199) | [PDF](https://arxiv.org/pdf/2612.06199)

<details>
<summary>Abstract</summary>

Learning robot dexterity from human hand-object interaction remains a central challenge. Physics-based tracking makes human demonstrations executable, yet most trackers rely on reinforcement learning, whose compute grows with data, while exact simulator gradients vanish or explode at contact. We introduce Toccata, a generalist dexterous hand-object tracking policy learned through world-model gradients. Learning through contact needs informative gradients before and during contact; a learned world model provides them by smoothing contact. Toccata realizes this insight with an object-conditioned...

</details>

<details>
<summary>Share</summary>

```
Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients

Learning robot dexterity from human hand-object interaction remains a central challenge.

arXiv: https://arxiv.org/abs/2612.06199

#worldmodels #robotics
```

</details>

---

### [GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance](https://arxiv.org/abs/2612.04926)

**Authors:** Bin Han, Zhexin Zhang, Zhixin Wu, Yangyang Xu, Jun Yu

**Published:** 2026-12-03 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.04926) | [PDF](https://arxiv.org/pdf/2612.04926)

<details>
<summary>Abstract</summary>

Action-conditioned world models offer a promising route to simulating robot interactions for policy evaluation and learning. However, RGB-centric prediction learns spatial structure implicitly, while explicit geometry generation introduces additional denoising, and scene-wide objectives do not explicitly prioritize manipulation-critical regions. To address these challenges, we propose GRIPWorld, an interaction-aware robot world model with single-pass geometric guidance. An action-conditioned depth-prediction branch learns future scene structure and provides intermediate features in a single fo...

</details>

<details>
<summary>Share</summary>

```
GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance

Action-conditioned world models offer a promising route to simulating robot interactions for policy evaluation and learning.

arXiv: https://arxiv.org/abs/2612.04926

#worldmodels #robotics
```

</details>

---

### [UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains](https://arxiv.org/abs/2612.04822)

**Authors:** Jimin Song, Yongsik Jin, Sang Jun Lee

**Published:** 2026-12-03 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.04822) | [PDF](https://arxiv.org/pdf/2612.04822)

<details>
<summary>Abstract</summary>

Legged robots require accurate perception of both their internal states and surrounding environments to traverse challenging terrains. Recent end-to-end perceptive locomotion approaches leverage world models to encode high-dimensional visual observations into compact latent representations. However, these latent representations are incorporated into the policy input without an explicit estimate of perceptual reliability, which may degrade locomotion performance under ambiguous or temporally inconsistent depth observations. In this work, we propose Uncertainty-Aware World Model-based Perception...

</details>

<details>
<summary>Share</summary>

```
UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains

Legged robots require accurate perception of both their internal states and surrounding environments to traverse challenging terrains.

arXiv: https://arxiv.org/abs/2612.04822

#worldmodels #robotics
```

</details>

---

### [C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer](https://arxiv.org/abs/2612.03677)

**Authors:** Shubham Bhardwaj, Chandrajit Bajaj

**Published:** 2026-12-02 | **Categories:** cs.LG, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.03677) | [PDF](https://arxiv.org/pdf/2612.03677)

<details>
<summary>Abstract</summary>

Predicting how a physical system behaves after a structural change, such as wiring a new generator into a power grid or reusing a leg model on another robot, is hard because the proposed configuration has no training data and testing it directly risks failure. We introduce C-PHAST, a compositional port-Hamiltonian world model that separates how components store and dissipate energy from how they interact. Repeated components share one learned local law, while power-preserving interconnections assemble them into new configurations without retraining and infer hidden starting states from partial...

</details>

<details>
<summary>Share</summary>

```
C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer

Predicting how a physical system behaves after a structural change, such as wiring a new generator into a power grid or reusing a leg model on another robot, is hard because the proposed configuration has no training...

arXiv: https://arxiv.org/abs/2612.03677

#worldmodels #robotics
```

</details>

---

### [Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision](https://arxiv.org/abs/2612.03543)

**Authors:** Riku Inoue, Yu Mitsuzumi, Tomoyasu Shimada, Shogo Sato, Kazuhiko Murasaki et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.03543) | [PDF](https://arxiv.org/pdf/2612.03543)

<details>
<summary>Abstract</summary>

Latent world models enable closed-loop planning by predicting future states under candidate action sequences, but distribution shifts can degrade these predictions. To mitigate this degradation, test-time adaptation updates the world model using recent executed transitions. However, planning relies on predictions under unexecuted candidate action sequences, and these updates do not necessarily improve those predictions. We analyze this mismatch by comparing predictions before and after each update at the same planning state using identical candidate action sequences. We find that updates reduc...

</details>

<details>
<summary>Share</summary>

```
Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision

Latent world models enable closed-loop planning by predicting future states under candidate action sequences, but distribution shifts can degrade these predictions.

arXiv: https://arxiv.org/abs/2612.03543

#worldmodels #robotics
```

</details>

---

### [CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models](https://arxiv.org/abs/2612.03058)

**Authors:** Kensuke Nakamura, Wenhao Ding, Ran Tian, Apoorva Sharma, Karen Leung et al. (9 authors)

**Published:** 2026-12-02 | **Categories:** cs.RO, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.03058) | [PDF](https://arxiv.org/pdf/2612.03058)

<details>
<summary>Abstract</summary>

Assessing the safety of autonomous driving policies requires evaluation in realistic scenarios with exposure to crashes and near-misses that are undesirable to collect at scale with production vehicle fleets. Physics-based simulation offers controlled, repeatable evaluation, but its usefulness depends on realistic models of surrounding-agent behavior. Driving world models can learn such behavior directly from observation data, yet models trained primarily on nominal driving often fail to reliably produce safety-critical interactions. We introduce CrashTransfer, a framework that leverages unstr...

</details>

<details>
<summary>Share</summary>

```
CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models

Assessing the safety of autonomous driving policies requires evaluation in realistic scenarios with exposure to crashes and near-misses that are undesirable to collect at scale with production vehicle fleets.

arXiv: https://arxiv.org/abs/2612.03058

#worldmodels #robotics
```

</details>

---

### [DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation](https://arxiv.org/abs/2612.00916)

**Authors:** Yuheng Zhao, Jianshu Hu, Zhiyuan Guan, Shujia Li, Yutong Ban

**Published:** 2026-12-01 | **Categories:** cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Also relevant to:** Egocentric Data

**Links:** [arXiv](https://arxiv.org/abs/2612.00916) | [PDF](https://arxiv.org/pdf/2612.00916)

<details>
<summary>Abstract</summary>

Latent world models have manifested great potential in enhancing policies' performance on various kinds of gripper-based manipulation tasks with world dynamic priors gained through pretraining over colossal egocentric data, but extending their success to dexterous manipulation tasks remains challenging because the coarse-grained nature of latent feature representations makes it difficult to fully model the fine details of interactions between dexterous hands and objects. To better incorporate object-awareness into action generation, we introduce DexLaWAM, a geometry-supervised latent world-act...

</details>

<details>
<summary>Share</summary>

```
DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation

Latent world models have manifested great potential in enhancing policies' performance on various kinds of gripper-based manipulation tasks with world dynamic priors gained through pretraining over colossal egocentric...

arXiv: https://arxiv.org/abs/2612.00916

#worldmodels #robotics
```

</details>

---

### [Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning](https://arxiv.org/abs/2612.01869)

**Authors:** Marc Höftmann, Jan Robine, Stefan Harmeling

**Published:** 2026-12-01 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.01869) | [PDF](https://arxiv.org/pdf/2612.01869)

<details>
<summary>Abstract</summary>

A single goal image shows both task-relevant information and incidental visual details, although many visually different outcomes may solve the same task. We extend LeWorldModel (LeWM) to plan toward sets of successful outcomes by separating predictive representations from goal-specific cost evaluation. We freeze the encoder and action-conditioned latent dynamics and learn a goal projector, used as either a linear map or a nonlinear network. The distance between a projected latent vector and the mean of projected goal examples defines the planning cost. Training combines compactness of success...

</details>

<details>
<summary>Share</summary>

```
Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning

A single goal image shows both task-relevant information and incidental visual details, although many visually different outcomes may solve the same task.

arXiv: https://arxiv.org/abs/2612.01869

#worldmodels #robotics
```

</details>

---

### [AeroOcc: Geometry-Aware 4D Occupancy Generation for Aerial World Modeling](https://arxiv.org/abs/2612.01672)

**Authors:** Jianqiang Xiao, Zhengyang Han, Xiang Deng, Zhekai Zhang, Changfeng Sun et al. (6 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV, cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.01672) | [PDF](https://arxiv.org/pdf/2612.01672)

<details>
<summary>Abstract</summary>

Three-dimensional semantic occupancy provides a structured representation of scene geometry, free space, and unobserved regions, offering a promising foundation for unmanned aerial vehicle (UAV) motion planning. However, onboard sensors provide only partial observations, motivating generative models that learn the spatiotemporal distribution of aerial occupancy as a foundation for future predictive world models. Existing 4D occupancy generation methods target autonomous driving, whose planar motion and constrained viewpoints differ from aerial environments. To address this gap, we introduce Ae...

</details>

<details>
<summary>Share</summary>

```
AeroOcc: Geometry-Aware 4D Occupancy Generation for Aerial World Modeling

Three-dimensional semantic occupancy provides a structured representation of scene geometry, free space, and unobserved regions, offering a promising foundation for unmanned aerial vehicle (UAV) motion planning.

arXiv: https://arxiv.org/abs/2612.01672

#worldmodels #robotics
```

</details>

---

### [Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents](https://arxiv.org/abs/2612.00978)

**Authors:** Shan You, Fei Wang, Wenhao Li, Ruixuan Zhang, Feng Lv et al. (26 authors)

**Published:** 2026-12-01 | **Categories:** cs.AI, cs.RO | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00978) | [PDF](https://arxiv.org/pdf/2612.00978)

<details>
<summary>Abstract</summary>

General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging. World-action models (WAMs) can bridge this gap, but physical capability alone does not make them reliably accessible to an agent. We identify steerability as a core WAM requirement in agentic systems: correctly executing the current instruction across temporal granularities and under instruction updates. Pretraining steerable WAMs at scale faces two challenges: episode-level supervision rarely covers multi-granularity instructions, and missing action labels and embodime...

</details>

<details>
<summary>Share</summary>

```
Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents

General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging.

arXiv: https://arxiv.org/abs/2612.00978

#worldmodels #robotics
```

</details>

---

### [ReKAP: Residual Koopman Adaptation of Pretrained World Models](https://arxiv.org/abs/2612.00711)

**Authors:** Yinhong Qin, Sriram S. K. S. Narayanan, Umesh Vaidya, Luyang Zhao

**Published:** 2026-12-01 | **Categories:** cs.RO, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.00711) | [PDF](https://arxiv.org/pdf/2612.00711)

<details>
<summary>Abstract</summary>

A pretrained world model can become inaccurate when a robot changes policy, encounters new terrain, or carries an unknown load. Retraining the world model can be costly, raising two research questions: when is lightweight online correction sufficient to adapt a pretrained world model, and when does improved prediction translate into better robot performance? To explore these questions, we introduce a compact error-feedback predictor that is fitted by ridge regression and adapted using recursive least squares, with corrected states fed back into the model's recurrent history. Our experiments fi...

</details>

<details>
<summary>Share</summary>

```
ReKAP: Residual Koopman Adaptation of Pretrained World Models

A pretrained world model can become inaccurate when a robot changes policy, encounters new terrain, or carries an unknown load.

arXiv: https://arxiv.org/abs/2612.00711

#worldmodels #robotics
```

</details>

---

### [Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds](https://arxiv.org/abs/2612.11222)

**Authors:** Hyunwook Choi, Jungho Lee, Hyunsung Kim, Dahyun Chung, Geon Yeong Park et al. (9 authors)

**Published:** 2026-12-07 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.11222) | [PDF](https://arxiv.org/pdf/2612.11222)

<details>
<summary>Abstract</summary>

For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images. Yet signal changes, traffic flows, and the reactions of drivers to one another never appear in a static street-view image, so these models capture how a city looks but not how its traffic moves. We present Seoul Drive Model, a programmable driving world model that grounds both the streets and the traffic of Seoul by coupling a city-scale traffic simulation with video generation. In a simulation built on lane-level road maps, signal data, and traffic measurement...

</details>

<details>
<summary>Share</summary>

```
Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds

For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images.

arXiv: https://arxiv.org/abs/2612.11222

#worldmodels #robotics
```

</details>

---

### [Acting Without Knowing: Multimodal Models Do Not Yet Understand the Consequences of Their Actions](https://arxiv.org/abs/2612.10187)

**Authors:** Eunice Yiu, Shiry Ginosar, Alison Gopnik, Kevin Murphy, Kelsey Allen

**Published:** 2026-12-07 | **Categories:** cs.AI, cs.CV, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; posted in last 2 days

**Links:** [arXiv](https://arxiv.org/abs/2612.10187) | [PDF](https://arxiv.org/pdf/2612.10187)

<details>
<summary>Abstract</summary>

Evaluations of large multimodal models (LMMs) often conflate behavioral task success with true physical understanding. However, classical accounts of "world models" motivate evaluating three interconnected capacities: planning, prediction, and transfer to novel actions. Because current benchmarks typically test these three abilities in isolation, they can obscure how these capacities relate within the same models and tasks. In this paper, we propose a joint evaluation protocol to test whether LMMs acquire a more complete and consistent understanding of the physical world. Using a suite of virt...

</details>

<details>
<summary>Share</summary>

```
Acting Without Knowing: Multimodal Models Do Not Yet Understand the Consequences of Their Actions

Evaluations of large multimodal models (LMMs) often conflate behavioral task success with true physical understanding.

arXiv: https://arxiv.org/abs/2612.10187

#worldmodels #robotics
```

</details>

---

### [PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting](https://arxiv.org/abs/2612.08790)

**Authors:** Ke Luo, Wei Zhai, Yang Cao

**Published:** 2026-12-05 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.08790) | [PDF](https://arxiv.org/pdf/2612.08790)

<details>
<summary>Abstract</summary>

To plan safely or manipulate moving objects, robots and embodied agents must anticipate how a 3D scene will evolve over the next few moments---predicting both where objects move and how they look from new viewpoints before those moments occur. Yet most dynamic 3D Gaussian Splatting (3DGS) models only interpolate between known frames; once forced to forecast unseen future motion without future images, existing predictors fail in opposite ways. Local neural ODEs amplify handheld camera jitter until objects tear apart, while linear extrapolators smooth away sharp limb turns or blow up under shiny...

</details>

<details>
<summary>Share</summary>

```
PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting

To plan safely or manipulate moving objects, robots and embodied agents must anticipate how a 3D scene will evolve over the next few moments---predicting both where objects move and how they look from new viewpoints b...

arXiv: https://arxiv.org/abs/2612.08790

#worldmodels #robotics
```

</details>

---

### [PhySpark: Physics-Aligned Post-Training for Video World Models](https://arxiv.org/abs/2612.08573)

**Authors:** Deming Li, Shuang Wu, Yuke Zhu, Yilun Du, Hongyuan Yuan

**Published:** 2026-12-05 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.08573) | [PDF](https://arxiv.org/pdf/2612.08573)

<details>
<summary>Abstract</summary>

While modern video world models generate visually realistic videos, they often struggle to predict object motion and physical interactions accurately. To address this limitation, we propose PhySpark, a novel post-training framework that leverages simple, idealized rigid-body simulations, analogous to physicists' thought experiments, to improve physical understanding in video world models. PhySpark jointly predicts video and 3D motion through a shared diffusion transformer, allowing physical constraints on 3D outputs to improve the physical accuracy of generated videos. Video generation at infe...

</details>

<details>
<summary>Share</summary>

```
PhySpark: Physics-Aligned Post-Training for Video World Models

While modern video world models generate visually realistic videos, they often struggle to predict object motion and physical interactions accurately.

arXiv: https://arxiv.org/abs/2612.08573

#worldmodels #robotics
```

</details>

---

### [World-P$^3$: Plan, Place, and Prompt for Entity-Consistent World Video Generation](https://arxiv.org/abs/2612.08479)

**Authors:** Zaiwang Gu, Yingzhi Xia, Yanyu Xu, Jun Cheng

**Published:** 2026-12-05 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.08479) | [PDF](https://arxiv.org/pdf/2612.08479)

<details>
<summary>Abstract</summary>

World model video generation has become increasingly important for embodied AI and interactive simulation, yet maintaining scene consistency when the camera moves away and later returns remains challenging. Recent methods address this by using an off-screen monitor to continuously generate 3D object motions outside the camera view. However, upon camera revisit, these methods still suffer from unreached target locations, object duplication, and appearance drift. We find that these failures happen because existing methods rely entirely on unconstrained generative models to decide where an object...

</details>

<details>
<summary>Share</summary>

```
World-P$^3$: Plan, Place, and Prompt for Entity-Consistent World Video Generation

World model video generation has become increasingly important for embodied AI and interactive simulation, yet maintaining scene consistency when the camera moves away and later returns remains challenging.

arXiv: https://arxiv.org/abs/2612.08479

#worldmodels #robotics
```

</details>

---

### [Beyond Pixels: Grounding Video World Models with State-Centric Information](https://arxiv.org/abs/2612.07837)

**Authors:** Alyx Liao, Vaclav Volhejn, Amelie Royer

**Published:** 2026-12-04 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.07837) | [PDF](https://arxiv.org/pdf/2612.07837)

<details>
<summary>Abstract</summary>

Video world models are trained to predict future video frames from a stream of input actions, with the hope of unlocking fast, interactive and physics-accurate simulation environments from video data only. Many state-of-the-art world models rely on off-the-shelf VAE encoders of text-to-video generative models, thus inheriting from their ad-hoc latent space, which is also hard to interpret or control, and is not built with the task of world modeling in mind. In contrast, in settings where hard-coded physics simulations are standard (e.g., autonomous driving or robotics), world models often rely...

</details>

<details>
<summary>Share</summary>

```
Beyond Pixels: Grounding Video World Models with State-Centric Information

Video world models are trained to predict future video frames from a stream of input actions, with the hope of unlocking fast, interactive and physics-accurate simulation environments from video data only.

arXiv: https://arxiv.org/abs/2612.07837

#worldmodels #robotics
```

</details>

---

### [Detection Is Free, Diagnosis Is Not:Externally Validated Failure Characterization for Latent World Models](https://arxiv.org/abs/2612.07580)

**Authors:** Pablo Wasinger, Belén Götz, Gastón Castro

**Published:** 2026-12-04 | **Categories:** cs.LG, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.07580) | [PDF](https://arxiv.org/pdf/2612.07580)

<details>
<summary>Abstract</summary>

A world model that plans in a learned latent space relies on two representations: the latent its encoder produces from a frame (encoded) and the latent its predictor produces for a candidate plan (predicted). When the world changes and planning fails, task success alone does not say which of the two stopped serving the planner. We propose a five-step procedure for JEPA world models that take images as input and learn a dynamics: (1)~apply a controlled shift of appearance, of dynamics or of both; (2)~execute a fixed set of plans in the simulator and ask how well the planner's cost ranks them on...

</details>

<details>
<summary>Share</summary>

```
Detection Is Free, Diagnosis Is Not:Externally Validated Failure Characterization for Latent World Models

A world model that plans in a learned latent space relies on two representations: the latent its encoder produces from a frame (encoded) and the latent its predictor produces for a candidate plan (predicted).

arXiv: https://arxiv.org/abs/2612.07580

#worldmodels #robotics
```

</details>

---

### [FieldProbe: Evidence-Grounded Composition of Hidden Force Fields in World Models](https://arxiv.org/abs/2612.07343)

**Authors:** Ruiqi Wang, Jingtong Hu

**Published:** 2026-12-04 | **Categories:** cs.LG, cs.AI, cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.07343) | [PDF](https://arxiv.org/pdf/2612.07343)

<details>
<summary>Abstract</summary>

Video and world models observe moving objects but not the invisible fields, such as gravity or electric fields, that move them at a distance. We introduce FieldProbe, which makes such fields readable to a world model. A reader turns a short probe video, in which a few probes move through the field, into acceleration maps. We compose these maps with the known physical law for each object's coupling, the strength and sign with which it responds to the field. The reader learns only from the probes' own measurements, separately from any predictor, so one reader serves several world models; true fi...

</details>

<details>
<summary>Share</summary>

```
FieldProbe: Evidence-Grounded Composition of Hidden Force Fields in World Models

Video and world models observe moving objects but not the invisible fields, such as gravity or electric fields, that move them at a distance.

arXiv: https://arxiv.org/abs/2612.07343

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

### [Competing Event World Models: Autoregressive Generation Under Interventions on When and What to Do](https://arxiv.org/abs/2612.04199)

**Authors:** Yoav Wald, Xiang Gao, Sumit Chopra, Juho Lee, Rajesh Ranganath

**Published:** 2026-12-02 | **Categories:** cs.LG, stat.ML | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.04199) | [PDF](https://arxiv.org/pdf/2612.04199)

<details>
<summary>Abstract</summary>

Modeling interventions that include timing is important in many domains, such as treatments in healthcare and transactions in finance. However, standard next-token predictors, typically implemented using transformers, do not naturally support altering the timing of specific future events. We develop Competing Event Models (CEMs), autoregressive world models for events in irregular time: once trained on observational data, a CEM can simulate trajectories under any intervention that can be carried out in practice, i.e. any policy that decides what to do and when based on the observed history. Dr...

</details>

<details>
<summary>Share</summary>

```
Competing Event World Models: Autoregressive Generation Under Interventions on When and What to Do

Modeling interventions that include timing is important in many domains, such as treatments in healthcare and transactions in finance.

arXiv: https://arxiv.org/abs/2612.04199

#worldmodels #robotics
```

</details>

---

### [Behavioral Hijacking of World Models](https://arxiv.org/abs/2612.04135)

**Authors:** Shaoyang Zhang, Haoran Dai, Zhixin Liu, Boming Zhang, Binghui Wang et al. (9 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.CR, cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.04135) | [PDF](https://arxiv.org/pdf/2612.04135)

<details>
<summary>Abstract</summary>

Video-generative world models have demonstrated remarkable capabilities in synthesizing realistic and physically plausible videos. Yet they can generate visually coherent futures that deviate from the conditioning instructions or control actions. We study targeted behavioral hijacking, in which an attacker exploits this vulnerability by altering only the initial observation with an imperceptible perturbation to induce an attacker-specified behavior, while the model weights and the original instruction or action sequence remain unchanged. We propose SPiCA (Semantic-Pixel Cascaded Attack), a two...

</details>

<details>
<summary>Share</summary>

```
Behavioral Hijacking of World Models

Video-generative world models have demonstrated remarkable capabilities in synthesizing realistic and physically plausible videos.

arXiv: https://arxiv.org/abs/2612.04135

#worldmodels #robotics
```

</details>

---

### [PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049)

**Authors:** Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg et al. (6 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.04049) | [PDF](https://arxiv.org/pdf/2612.04049)

<details>
<summary>Abstract</summary>

World modeling aims to predict future observations while retaining a scene state for downstream use. Existing reconstruction and generation-centric methods mainly capture geometry and visual dynamics, and rarely represent the spatially varying material parameters a soft-body simulator requires, so the retained state cannot be used directly for deformable simulation. We present PhysVerse, a deformable simulation-ready 4D world model that links reconstruction, video generation, and deformable simulation through a shared scene state. Given monocular video, a feed-forward reconstructor jointly pre...

</details>

<details>
<summary>Share</summary>

```
PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos

World modeling aims to predict future observations while retaining a scene state for downstream use.

arXiv: https://arxiv.org/abs/2612.04049

#worldmodels #robotics
```

</details>

---

### [MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models](https://arxiv.org/abs/2612.03795)

**Authors:** Zhiyuan Zhang, Wangguandong Zheng, Yansong Qu, Quanjian Song, Zesong Yang et al. (8 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.03795) | [PDF](https://arxiv.org/pdf/2612.03795)

<details>
<summary>Abstract</summary>

Long-horizon world generation requires models to both preserve past observations and reason about how the world evolves over time. Existing memory mechanisms are effective for recalling static scenes, but are less suited to dynamic entities whose future states must be inferred before historical information can be reused. We propose \textbf{MotionCast}, a unified \emph{plan--retrieve--generate} framework that explicitly couples future-state prediction with memory retrieval. MotionCast jointly models RGB videos and instance-level track maps, predicting future trajectories with only a single deno...

</details>

<details>
<summary>Share</summary>

```
MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models

Long-horizon world generation requires models to both preserve past observations and reason about how the world evolves over time.

arXiv: https://arxiv.org/abs/2612.03795

#worldmodels #robotics
```

</details>

---

### [DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation](https://arxiv.org/abs/2612.03708)

**Authors:** Tianle Chen, Yizao Tang, Junhao Wang, Suzhe Xu, Yiyang Tian et al. (10 authors)

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.03708) | [PDF](https://arxiv.org/pdf/2612.03708)

<details>
<summary>Abstract</summary>

Scalable training and evaluation of autonomous driving policies call for generative engines that support both controllable data synthesis and high-fidelity, real-time multi-camera simulation. Yet few open models jointly provide these capabilities. To address this gap, we introduce DriveForge, a multi-camera driving video model family supporting high-fidelity autoregressive video generation. Starting from a pre-trained video diffusion model, DriveForge incorporates multi-camera modeling and driving-specific conditioning to construct a bidirectional world model, then transfers these capabilities...

</details>

<details>
<summary>Share</summary>

```
DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation

Scalable training and evaluation of autonomous driving policies call for generative engines that support both controllable data synthesis and high-fidelity, real-time multi-camera simulation.

arXiv: https://arxiv.org/abs/2612.03708

#worldmodels #robotics
```

</details>

---

### [WAVE-Nav: Weather-Aware Visual Forecasting for UAV Object Navigation](https://arxiv.org/abs/2612.03100)

**Authors:** Yunkai Yang, Leyuan Fang, Wei Fu, Yinglong Yan

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.03100) | [PDF](https://arxiv.org/pdf/2612.03100)

<details>
<summary>Abstract</summary>

UAV object navigation with image-specified goals guides drones toward target objects, supporting tasks such as search and rescue and infrastructure inspection. In real-world applications, UAVs often operate under adverse conditions such as rain, snow, fog, and low light, which severely affect visual perception and path planning. Existing methods mainly restore degraded observations or adapt perception and decision-making using current weather cues. However, they do not explicitly forecast how visual degradation evolves under candidate UAV actions. To address this issue, we propose WAVE-Nav, a...

</details>

<details>
<summary>Share</summary>

```
WAVE-Nav: Weather-Aware Visual Forecasting for UAV Object Navigation

UAV object navigation with image-specified goals guides drones toward target objects, supporting tasks such as search and rescue and infrastructure inspection.

arXiv: https://arxiv.org/abs/2612.03100

#worldmodels #robotics
```

</details>

---

### [Q-Map Fusion: Recovering Shared World Models from Frozen Value Functions](https://arxiv.org/abs/2612.02901)

**Authors:** Fangzhou Lin, Shuo Xing, Xin Li, Wenbin He, Zhengzhong Tu et al. (6 authors)

**Published:** 2026-12-01 (updated 2026-12-06) | **Categories:** cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.02901) | [PDF](https://arxiv.org/pdf/2612.02901)

<details>
<summary>Abstract</summary>

Value functions in reinforcement learning are tied to specific rewards and termination rules, yet tasks within the same environment share the underlying transition dynamics. We study how value functions learned separately across tasks can be consolidated after training to support planning for new objectives. Building on Bellman inversion, we treat frozen Q-functions as complementary linear measurements of the unknown transition law and propose Q-Map Fusion to jointly fit a single shared dynamics model. Model recovery relies only on the source Q-functions and known task specifications, requirin...

</details>

<details>
<summary>Share</summary>

```
Q-Map Fusion: Recovering Shared World Models from Frozen Value Functions

Value functions in reinforcement learning are tied to specific rewards and termination rules, yet tasks within the same environment share the underlying transition dynamics.

arXiv: https://arxiv.org/abs/2612.02901

#worldmodels #robotics
```

</details>

---

### [ContextWorld: Benchmarking In-Context Dynamics Adaptation in Latent World Models](https://arxiv.org/abs/2612.01530)

**Authors:** Guo An, Yuhao Yan, Zijing Wu, Honghua Dong, Yurong Ling

**Published:** 2026-12-01 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.01530) | [PDF](https://arxiv.org/pdf/2612.01530)

<details>
<summary>Abstract</summary>

Latent world models learn environment dynamics to predict future states from visual observations and action sequences. These dynamics are not always fixed, and interaction history can help models adapt their predictions to different conditions. Yet low prediction error does not necessarily indicate that models have learned to adapt from interaction history. We introduce ContextWorld, a benchmark for evaluating in-context dynamics adaptation in action-conditioned latent world models without weight updates. ContextWorld uses paired counterfactual evaluations that vary interaction histories while...

</details>

<details>
<summary>Share</summary>

```
ContextWorld: Benchmarking In-Context Dynamics Adaptation in Latent World Models

Latent world models learn environment dynamics to predict future states from visual observations and action sequences.

arXiv: https://arxiv.org/abs/2612.01530

#worldmodels #robotics
```

</details>

---

### [Code World Models: Architectures, Capabilities, and Evaluation](https://arxiv.org/abs/2612.01249)

**Authors:** Yuqi Li, Zike Wu, Junming Liu, Huiran Duan, Jizhong Xiao et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.01249) | [PDF](https://arxiv.org/pdf/2612.01249)

<details>
<summary>Abstract</summary>

Code world models couple executable representations with generative video: programs determine selected world transitions, while learned generators depict their consequences. Their central design choice is which responsibilities to assign to code. This review organizes that choice into six roles: rules and discrete state, physical and kinematic simulation, scene and layout proxies, verification and gating, persistence and memory, and world authoring. We compare how existing systems implement these roles and distinguish them from interface design and operating horizon. Relative to learned-transi...

</details>

<details>
<summary>Share</summary>

```
Code World Models: Architectures, Capabilities, and Evaluation

Code world models couple executable representations with generative video: programs determine selected world transitions, while learned generators depict their consequences.

arXiv: https://arxiv.org/abs/2612.01249

#worldmodels #robotics
```

</details>

---

### [FaB-Fly: Foresight and Backtracking for Aerial Vision-and-Language Navigation](https://arxiv.org/abs/2612.01211)

**Authors:** Masanari Oi, Taiki Miyanishi, Nakamasa Inoue, Daisuke Oba, Naoaki Okazaki

**Published:** 2026-12-01 | **Categories:** cs.CV | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.01211) | [PDF](https://arxiv.org/pdf/2612.01211)

<details>
<summary>Abstract</summary>

In aerial vision-and-language navigation, an unmanned aerial vehicle (UAV) follows natural-language instructions specifying landmarks and movement relative to them. Recent memory-based hierarchical approaches retrieve candidate landmark locations from memory and use a planner to select successive targets. However, several locations may match the same landmark description, so the planner must assess whether flying to each candidate would satisfy the instruction. If the UAV moves on after arrival without checking whether its flight followed the instruction, an incorrect choice can lead to furthe...

</details>

<details>
<summary>Share</summary>

```
FaB-Fly: Foresight and Backtracking for Aerial Vision-and-Language Navigation

In aerial vision-and-language navigation, an unmanned aerial vehicle (UAV) follows natural-language instructions specifying landmarks and movement relative to them.

arXiv: https://arxiv.org/abs/2612.01211

#worldmodels #robotics
```

</details>

---

### [FastCWM: Streaming Code World Models That Learn from Their Own Renders](https://arxiv.org/abs/2612.01144)

**Authors:** Hao Wu, Fan Zhang, Yuqi Li, Yizhou Zhao, Yingli Tian et al. (9 authors)

**Published:** 2026-12-01 (updated 2026-12-04) | **Categories:** cs.CV, cs.AI | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in title

**Links:** [arXiv](https://arxiv.org/abs/2612.01144) | [PDF](https://arxiv.org/pdf/2612.01144)

<details>
<summary>Abstract</summary>

Code world models combine executable scene programs with video diffusion for physically structured simulation, yet existing pipelines compile full scripts before offline rendering. Consequently, mid-stream user edits take minutes and force full prefix recomputation, while open-loop execution prevents the code policy from learning from rendered frames. We introduce FastCWM, a chunk-synchronized code world model that allows users to steer a simulation in seconds without re-rendering prefix history and learns from its own rendered feedback. At each $17$-frame causal chunk, a code agent emits comp...

</details>

<details>
<summary>Share</summary>

```
FastCWM: Streaming Code World Models That Learn from Their Own Renders

Code world models combine executable scene programs with video diffusion for physically structured simulation, yet existing pipelines compile full scripts before offline rendering.

arXiv: https://arxiv.org/abs/2612.01144

#worldmodels #robotics
```

</details>

---

### [Retail Merchandise Planning using Reinforcement Learning](https://arxiv.org/abs/2612.00913)

**Authors:** Ankur Verma, Namrata Gupta, Siddharth Shahi, Ankit Raj, Vasu Bhanderi et al. (8 authors)

**Published:** 2026-12-01 | **Categories:** cs.LG | **Relevance:** ★★☆☆☆

**Why surfaced:** "world model" in abstract; robotics / embodied focus

**Links:** [arXiv](https://arxiv.org/abs/2612.00913) | [PDF](https://arxiv.org/pdf/2612.00913)

<details>
<summary>Abstract</summary>

Retail planning often treats demand forecasting, inventory, and pricing in silos, even though decisions in one function affect outcomes in the others. We present an integrated planning framework that connects these functions in a single decision system. Each function keeps its own model but exposes a small set of sanctioned, probabilistic actions. Neural network demand models and Operations Research simulations form a probabilistic world model of how planning choices may affect business outcomes. A Reinforcement Learning agent uses this model to evaluate interconnected decisions over time, acc...

</details>

<details>
<summary>Share</summary>

```
Retail Merchandise Planning using Reinforcement Learning

Retail planning often treats demand forecasting, inventory, and pricing in silos, even though decisions in one function affect outcomes in the others.

arXiv: https://arxiv.org/abs/2612.00913

#worldmodels #robotics
```

</details>

---

### [RAPID-WAM: Rethinking the World-Action Interface for Compact Action Decoding](https://arxiv.org/abs/2612.08628)

**Authors:** Xiaoheng Ma, Yichen Lai, Jinhao Zhang, Hongrui Wang, Fan Zhang et al. (9 authors)

**Published:** 2026-12-05 | **Categories:** cs.RO, cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.08628) | [PDF](https://arxiv.org/pdf/2612.08628)

<details>
<summary>Abstract</summary>

World action models (WAMs) use the rich representations of video-pretrained world models for robot control, but existing methods typically rely on large action experts and dense world--action interactions. Through feature interventions across three representative WAM formulations, we find that selectively retaining approximately one quarter of the most action-sensitive world features preserves closed-loop performance close to full access. Based on this observation, we propose RAPID-WAM with a lightweight world--action interface that uses task-conditioned queries to read and compress representa...

</details>

<details>
<summary>Share</summary>

```
RAPID-WAM: Rethinking the World-Action Interface for Compact Action Decoding

World action models (WAMs) use the rich representations of video-pretrained world models for robot control, but existing methods typically rely on large action experts and dense world--action interactions.

arXiv: https://arxiv.org/abs/2612.08628

#worldmodels #robotics
```

</details>

---

### [LuBan: Learned-Dynamics Unrolled Backpropagation with Adversarial Natural-Gait Priors for Quadruped Locomotion](https://arxiv.org/abs/2612.08572)

**Authors:** Leihong Xu, Kun Zhang, Zhaoyang Cai, Lei Zhang

**Published:** 2026-12-05 | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.08572) | [PDF](https://arxiv.org/pdf/2612.08572)

<details>
<summary>Abstract</summary>

Quadruped robots adjust stride, frequency, and posture across speeds, heights, and terrains while preserving natural gaits, yet sparse demonstrations cover only fixed speeds and nominal heights on flat ground. Model-free reinforcement learning discovers initial multi-gait behaviors, but high-variance returns limit foot-impact, symmetry, and crouch refinement. Reference-tracking backpropagation through time (BPTT) follows time-aligned trajectories that penalize stride and height extrapolation. We present LuBan, a world-model BPTT framework that refines a multi-gait policy initialized from proxi...

</details>

<details>
<summary>Share</summary>

```
LuBan: Learned-Dynamics Unrolled Backpropagation with Adversarial Natural-Gait Priors for Quadruped Locomotion

Quadruped robots adjust stride, frequency, and posture across speeds, heights, and terrains while preserving natural gaits, yet sparse demonstrations cover only fixed speeds and nominal heights on flat ground.

arXiv: https://arxiv.org/abs/2612.08572

#worldmodels #robotics
```

</details>

---

### [One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit](https://arxiv.org/abs/2612.05638)

**Authors:** Haoxuan Jia, Yang Liu, Yingguang Yang, Feiyu Han, Shang Luo et al. (8 authors)

**Published:** 2026-12-03 | **Categories:** cs.CV, cs.LG, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.05638) | [PDF](https://arxiv.org/pdf/2612.05638)

<details>
<summary>Abstract</summary>

World models now keep persistent, geometry-consistent latent memory, but each consumer rebuilds its own copy: a latent cache for video generation, a rendered snapshot for language queries, a token bank for action policies. The same opened drawer is stored three times, and the copies can disagree. Recent "unified" models share a backbone, attention or an action vocabulary, not the memory itself. We propose BindGram, an alignment representation that makes one latent memory readable and writable by a generative, a language-query and an action interface while every backbone stays frozen. The test...

</details>

<details>
<summary>Share</summary>

```
One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit

World models now keep persistent, geometry-consistent latent memory, but each consumer rebuilds its own copy: a latent cache for video generation, a rendered snapshot for language queries, a token bank for action poli...

arXiv: https://arxiv.org/abs/2612.05638

#worldmodels #robotics
```

</details>

---

### [Why Reconstruction Hurts Driving: Minimal Sufficient World-Action Models via Action-Sensitive Bisimulation Flow Matching](https://arxiv.org/abs/2612.05187)

**Authors:** Jianxun Cui, Ping Wu, Tianhao Yang, Xiaoji Zhou, Shen Zhang et al. (6 authors)

**Published:** 2026-12-03 (updated 2026-12-04) | **Categories:** cs.LG, cs.CV, cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.05187) | [PDF](https://arxiv.org/pdf/2612.05187)

<details>
<summary>Abstract</summary>

World-Action Models (WAMs) unify predictive world modeling with closed-loop policy generation for autonomous driving, yet prevailing pixel-level and unconstrained latent reconstruction objectives suffer from a severe objective mismatch in complex urban scenes. We propose MinSu-WAM, a decoder-free Minimal Sufficient World-Action Model replacing generative observation reconstruction with Action-Sensitive Bisimulation Metric (ASBM) contraction, deterministic information bottleneck regularization, live decoupled residual rectified-flow latent dynamics, and zero-initialized residual world guidance....

</details>

<details>
<summary>Share</summary>

```
Why Reconstruction Hurts Driving: Minimal Sufficient World-Action Models via Action-Sensitive Bisimulation Flow Matching

World-Action Models (WAMs) unify predictive world modeling with closed-loop policy generation for autonomous driving, yet prevailing pixel-level and unconstrained latent reconstruction objectives suffer from a severe...

arXiv: https://arxiv.org/abs/2612.05187

#worldmodels #robotics
```

</details>

---

### [UnloadBench: A Closed-Loop, Ground-Truth-Free Benchmark for Robotic Truck Unloading and Depalletizing](https://arxiv.org/abs/2612.02100)

**Authors:** Haohua Que, Yishan Wang, Haojia Gao, Mingkai Liu, Qian Zhang et al. (10 authors)

**Published:** 2026-12-01 (updated 2026-12-04) | **Categories:** cs.RO | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.02100) | [PDF](https://arxiv.org/pdf/2612.02100)

<details>
<summary>Abstract</summary>

Robotic truck unloading and depalletizing lack a common benchmark: perception is scored on photo datasets, and manufacturers report pick rates on private sites. We introduce UnloadBench, to our knowledge the first benchmark in which complete systems for these tasks, from perception to motion, unload mixed loads in closed loop. A system drives a replaceable robot through frozen physics scenes using sensor streams, proprioception and the shipment manifest, without ground truth. Only simulator-verified outcomes enter the score. A benchmark-side ledger counts delivered, disturbed and damaged items...

</details>

<details>
<summary>Share</summary>

```
UnloadBench: A Closed-Loop, Ground-Truth-Free Benchmark for Robotic Truck Unloading and Depalletizing

Robotic truck unloading and depalletizing lack a common benchmark: perception is scored on photo datasets, and manufacturers report pick rates on private sites.

arXiv: https://arxiv.org/abs/2612.02100

#worldmodels #robotics
```

</details>

---

### [Operon-aware graph models for bacterial stress dynamics, epistasis, and cross-species benchmarking](https://arxiv.org/abs/2612.07818)

**Authors:** Asmidisha Ghosh, Aditya Sharma

**Published:** 2026-12-04 | **Categories:** cs.LG | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.07818) | [PDF](https://arxiv.org/pdf/2612.07818)

<details>
<summary>Abstract</summary>

Forecasting how bacteria remodel gene expression across unseen environments and newly se- quenced genomes remains difficult because prokaryotic regulation couples local promoter se- quence with polycistronic operon organization. Existing perturbation benchmarks often overstate progress by rewarding models that memorize species-invariant basal shifts or exploit transcription- factor names hidden inside condition prompts. Here we introduce a zero-leakage multi-species benchmark spanning 29 bacterial strains and four harmonized external species, and compare parameter-matched supervised operon gra...

</details>

<details>
<summary>Share</summary>

```
Operon-aware graph models for bacterial stress dynamics, epistasis, and cross-species benchmarking

Forecasting how bacteria remodel gene expression across unseen environments and newly se- quenced genomes remains difficult because prokaryotic regulation couples local promoter se- quence with polycistronic operon or...

arXiv: https://arxiv.org/abs/2612.07818

#worldmodels #robotics
```

</details>

---

### [MaskWM: Object-Centric World Modeling via Mask-Derived Geometry](https://arxiv.org/abs/2612.07627)

**Authors:** Kyungrae Kang, Hyunuk Shin, Dongwon Kim, Suha Kwak

**Published:** 2026-12-04 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.07627) | [PDF](https://arxiv.org/pdf/2612.07627)

<details>
<summary>Abstract</summary>

A key question in visual world modeling is how to represent objects to predict their motion and interactions. Many object-centric world models encode geometry implicitly in learned slots or estimate explicit geometric attributes with learned encoders. We introduce MaskWM, an object-centric world model that constructs one state for each tracked object from the masks of a frozen segmentation model. Each state combines explicit 5D geometry computed from the moments of the object's mask, capturing center, size, orientation, and elongation, with appearance features pooled within the same mask from...

</details>

<details>
<summary>Share</summary>

```
MaskWM: Object-Centric World Modeling via Mask-Derived Geometry

A key question in visual world modeling is how to represent objects to predict their motion and interactions.

arXiv: https://arxiv.org/abs/2612.07627

#worldmodels #robotics
```

</details>

---

### [JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback](https://arxiv.org/abs/2612.04116)

**Authors:** Qingchen Xie, Shengwen Zheng, Fan Yang, Yufei Guo

**Published:** 2026-12-02 | **Categories:** cs.CV | **Relevance:** ★☆☆☆☆

**Why surfaced:** "world model" in abstract

**Links:** [arXiv](https://arxiv.org/abs/2612.04116) | [PDF](https://arxiv.org/pdf/2612.04116)

<details>
<summary>Abstract</summary>

Learning predictive world models in latent space has emerged as a prominent paradigm for physical reasoning and control. However, conventional future representation matching relies on largely uniform supervision: pointwise regression treats patches, timesteps, and feature dimensions indiscriminately, diluting learning signals across task-irrelevant variations while underemphasizing the physical interactions and task-relevant dynamics that determine embodied outcomes. We term this limitation the uniform supervision problem. To address it, we introduce JudgeJEPA, a framework that enables latent...

</details>

<details>
<summary>Share</summary>

```
JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback

Learning predictive world models in latent space has emerged as a prominent paradigm for physical reasoning and control.

arXiv: https://arxiv.org/abs/2612.04116

#worldmodels #robotics
```

</details>

---
