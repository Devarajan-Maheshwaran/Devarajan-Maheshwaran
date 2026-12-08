<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:101828,50:1D4ED8,100:06B6D4&height=150&section=header&animation=fadeIn" width="100%" alt="Blue animated header" />
  <h1>Devarajan Maheshwaran</h1>
  <p>
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&pause=1300&color=2563EB&center=true&vCenter=true&width=760&lines=Dependable+AI+Systems;Agent+Evaluation+%26+Self-Improvement;Privacy-Aware+Federated+Learning;Reinforcement+Learning+%26+Robotics" alt="Research interests animation" />
  </p>
  <p><b>Third-year B.E. Computer Science and Engineering</b><br/>Chennai Institute of Technology · 2024–2028</p>
  <p>
    <a href="mailto:devarajanmaheswaran.cse2024@citchennai.net"><img src="https://img.shields.io/badge/Email-Contact-DC2626?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
    <a href="https://www.linkedin.com/in/devarajan-maheshwaran/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
    <a href="https://github.com/Devarajan-Maheshwaran"><img src="https://img.shields.io/badge/GitHub-Repositories-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
  </p>
</div>

---

## 🧭 About

I build and evaluate AI systems, with a growing focus on **dependable AI and self-improving agents**. I am interested in how systems behave when instructions change, evidence is incomplete, or an objective rewards the wrong behaviour.

My projects so far span LLM agent evaluation, federated learning, and reinforcement-learning simulation. I try to make the experiments as important as the implementation: test assumptions, inspect failures, and report limitations alongside results.

**Research interests:** dependable and agentic AI · LLM evaluation and verification · privacy-aware machine learning · reinforcement learning and robotics.

---

## 🔬 Selected projects

### [WebPulse](https://github.com/Devarajan-Maheshwaran/WebPulse) — LLM agent grounding and skill validation

**Main research project.** I studied whether evidence-aware context management and validated, reusable skills could reduce an LLM agent's context use without weakening its responses. The study was motivated in part by [*Analyzing and Mitigating Cost-Inefficient Behaviors in Coding Agents*](https://arxiv.org/abs/2609.30725) and the related work [*SkillReducer*](https://arxiv.org/abs/2603.29919).

- Compared developer-written and reusable skill configurations through controlled replay experiments.
- The initial pilot did **not** show that the validated/compacted setup outperformed carefully written instructions.
- In the first text-replay checkpoint, **11 of 72 responses** presented historical sensor values as current readings.
- Fault injection exposed a rule-weakening bypass in the initial skill checks. I added a pinned trust-anchor check and tested the targeted mutation again.

The project is an exploratory agent-evaluation study, not a clinical system or a claim of proven cost savings. See the [research brief](https://github.com/Devarajan-Maheshwaran/WebPulse/blob/main/docs/RESEARCH_BRIEF.md) for the question, experiment design, results, and limitations.

### [GalleryFL](https://github.com/Devarajan-Maheshwaran/GalleryFL) — on-device learning and independent FL experiments

GalleryFL began as an Android photo-classification prototype: photos are processed locally, while model updates and metadata—not image files—are sent to a coordinator. It also includes my separate **BOFL** study on buffered, low-rank federated learning with non-IID clients, stale updates, and simulated update attacks.

- Across 20 paired simulation seeds, the BOFL filter rejected **62.6% of attack-labelled updates**, but also **54.5% of honest updates**; its mean macro-F1 was slightly below the naive baseline.
- A separate 20-seed commit-guard experiment reduced the number of regressing seeds from **16/20 to 8/20**, but rejected **146 of 200 rounds**.

These experiments use cached COCO features, not private phone galleries. Keeping images local does not by itself provide an end-to-end privacy guarantee. The results and limitations are documented in the [project README](https://github.com/Devarajan-Maheshwaran/GalleryFL).

### [F1TENTH PPO](https://github.com/Devarajan-Maheshwaran/racer_lidar_ppo_f1tenth) — reinforcement learning and simulator reliability

A curiosity-driven robotics project: I built a custom F1TENTH-inspired 2D racing environment and trained PPO policies using 24 LiDAR rays. I then examined whether the reward and simulator were measuring the behaviour I intended.

- A deterministic reward probe exposed a reverse-progress loophole: ten forward/reverse pairs scored **+8** under the original reward and **−20** after switching to signed progress with a reverse penalty.
- A later simulator audit found Frenet-coordinate and track-geometry problems. I added substep integration, validity checks, and explicit termination near singular states.

The saved PPO checkpoints were trained under the earlier simulator dynamics and have not been retrained under the corrected version. This is simulation work only; there is no physical-car or sim-to-real result.

---

## 🧪 Other builds

| Project | What I explored |
|---|---|
| [ProxyTrapEnv](https://github.com/Devarajan-Maheshwaran/ProxyTrapEnv_PPO_vs_DQN_Reward_Hacking) | A small PPO/DQN testbed showing how optimizing a proxy reward can conflict with the intended task. |
| [HYPERION-MDA](https://github.com/Devarajan-Maheshwaran/HYPERION-MDA-NASA-SPACE-APPS) | An offline crew-health workstation prototype built for the 2026 NASA Space Apps Challenge, focused on showing readings with their sources and confidence. It is not a medical device or a NASA-endorsed system. |
| [Arduino Predictive Protection](https://github.com/Devarajan-Maheshwaran/Arduino_Overload_Prediction) | An Arduino-based overload-protection prototype tested with a Python hardware-in-the-loop plant simulator and a live telemetry dashboard. |
| [Trust-gated CPS](https://github.com/Devarajan-Maheshwaran/Blockchain_Trustgated_AI_Control_for_Cyber_Physical_Systems) | A simulated cyber-physical system that checks whether device behaviour matches an AI-requested control action. |
| [EngageX](https://github.com/Devarajan-Maheshwaran/EngageX-Classroom-AI) | A team-built classroom prototype combining text, audio, and vision signals with engagement alerts and quiz workflows. |
| [Health Data Wallet](https://github.com/Devarajan-Maheshwaran/Health-Data-Wallet) | An early project exploring encrypted health-record storage and user-controlled access. |

---

## 🛠️ Tools I use

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Gymnasium-008080?style=flat-square" alt="Gymnasium"/>
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime"/>
  <img src="https://img.shields.io/badge/TensorFlow_Lite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow Lite"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>
</p>

## 🤝 Contact

I am interested in **undergraduate research opportunities and internships in 2027**, particularly in dependable AI, agent evaluation, federated learning, and learning-based robotics.

- Email: [devarajanmaheswaran.cse2024@citchennai.net](mailto:devarajanmaheswaran.cse2024@citchennai.net)
- LinkedIn: [devarajan-maheshwaran](https://www.linkedin.com/in/devarajan-maheshwaran/)
- GitHub: [Devarajan-Maheshwaran](https://github.com/Devarajan-Maheshwaran)

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:101828,50:1D4ED8,100:06B6D4&height=90&section=footer&animation=fadeIn" width="100%" alt="Blue animated footer" />
</div>
