<div align="center">

# 🤖 Awesome RUA & VLA & WAM

**📜 A curated list of research on Robot-Use Agents (RUAs), Vision-Language-Action Models (VLAs), World Action Models (WAMs), and related approaches.**

<p align="center">
  <img src="awesome-rua-vla-wam.jpg" alt="Awesome RUA &amp; VLA &amp; WAM" width="100%" style="border-radius: 15px; box-shadow: 0 4px 24px rgba(0,0,0,.1); margin: 5px 0;">
</p>

*Cover adapted with OpenAI ImageGen from the original illustration generated with Gemini-Nano-Banana.*

</div>

## Overview
- 🎯 [Aim](#aim)
- 📚 [RUA Definition](#rua-definition) | [VLA Definition](#vla-definition) | [WAM Definition](#wam-definition) | [Policy Definition](#policy-definition) | [Locomotion Definition](#locomotion-definition) | [LAM Definition](#lam-definition) | [HAP Definition](#hap-definition)

**Robot-Use Agents (RUAs)**
- 🌐 [Robot-Use Agents](#robot-use-agents)

**Vision-Language-Action (VLA) Models**
- 🧠 [VLA Models](#vla-models)

**World Action Models (WAM)**
- 🌌 [World Models](#world-models)
- 🌍 [World Action Models](#world-action-models)

**Policies**
- 🦾 [Policies](#policies)

**Locomotion**
- 🚶 [Locomotion](#locomotion)

**Latent Action Models (LAM)**
- 🧭 [Latent Action Models](#latent-action-models)

**Human Action Pretraining (HAP)**
- 💪 [Human Action Pretraining](#human-action-pretraining)

**Resources**
- 🔍 [Survey](#survey)
- 💾 [Robotics Datasets](#robotics-datasets)
- 👨🏻 [Ego Human Datasets](#ego-human-datasets)
- 📊 [Benchmark / Environment](#benchmark--environment)
- 🏞️ [Physics Engine](#physics-engine)
- 🧑‍💻 [Software](#software)
- 🖥️ [Hardware](#hardware)


## Aim
This repository curates research on Robot-Use Agents (RUAs), Vision-Language-Action Models (VLAs), and World Action Models (WAMs) as three paradigms for general-purpose robot control. It also covers related work on robot policies, locomotion, latent action models, and human action pretraining.

The repository will be continuously updated and refined as the field evolves. Contributions are highly welcome! If you know of relevant papers that should be included, please submit a pull request or open an issue.

List available resources in the order **arXiv**, **Website** (official project page), and **Code** (official repository). Use **Paper** for a published paper or public technical report without an arXiv version.

<a name="robotic-agentics-definition"></a>

## RUA Definition

Robot-Use Agents (RUAs) use general-purpose foundation models to operate robots through software interfaces. An agent harness gives the model access to observations and control tools. The agent can invoke robot skills, issue control commands, or generate and execute code, then use feedback to choose its next action. This term was recently introduced by Phillip Isola, while the underlying concept has been extensively explored in prior Code as Policies work.

- **Phillip Isola**, [Robot-Use Agents](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html).

- [⭐️] **Code as Policies**, Code as Policies: Language Model Programs for Embodied Control. [![arXiv](https://img.shields.io/badge/arXiv-2209.07753-b31b1b.svg)](https://arxiv.org/abs/2209.07753) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://code-as-policies.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/google-research/google-research/tree/master/code_as_policies)

## VLA Definition
Vision-Language-Action models (VLAs) are robot policies built upon pretrained Vision-Language Models (VLMs). By inheriting their rich visual understanding, language grounding, and semantic knowledge, VLAs provide a scalable path toward general-purpose, language-conditioned robot policies. The term Vision-Language-Action model was introduced and formally established by RT-2.

- [⭐️] **RT-2**, RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control. [![arXiv](https://img.shields.io/badge/arXiv-2307.15818-b31b1b.svg)](https://arxiv.org/abs/2307.15818) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robotics-transformer2.github.io)

## WAM Definition
World Action Models (WAMs) are robot policies that explicitly leverage world modeling—i.e., predicting future states or representations of the environment—to support or jointly perform action prediction. The term World Action Model was formally coined by DreamZero.

- [⭐️] **DreamZero**, World Action Models are Zero-shot Policies. [![arXiv](https://img.shields.io/badge/arXiv-2602.15922-b31b1b.svg)](https://arxiv.org/abs/2602.15922) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dreamzero0.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/dreamzero0/dreamzero)

VLAs and WAMs are not mutually exclusive. A WAM built upon a pretrained VLM can simultaneously be considered both a VLA and a WAM.

## Policy Definition

In its broadest sense, a robot policy determines how a robot selects actions. RUAs, VLAs, and WAMs can all serve as robot policies. The Policies section focuses on robot policies trained primarily from scratch on robot data for action prediction, without relying on pretrained VLMs or explicit visual (2D/Video/3D) generation pretraining. A representative example is Diffusion Policy.

- [⭐️] **Diffusion Policy**, Diffusion Policy: Visuomotor Policy Learning via Action Diffusion. [![arXiv](https://img.shields.io/badge/arXiv-2303.04137-b31b1b.svg)](https://arxiv.org/abs/2303.04137) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://diffusion-policy.cs.columbia.edu) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/real-stanford/diffusion_policy)

## Locomotion Definition

Locomotion refers here to algorithms and policies that control a robot's legs to maintain balance and move stably. Its reward objectives are relatively explicit, such as avoiding falls and tracking a target velocity, so locomotion policies are commonly trained with reinforcement learning (RL). This differs from many manipulation policies, including VLAs and WAMs, which rely heavily on imitation learning from demonstrations.

## LAM Definition

Latent Action Models (LAMs) learn action-like latent representations from unlabeled videos or observation sequences. These latent actions capture the transitions between states and can serve as supervision for policy pretraining. The pretrained model is subsequently finetuned to predict executable robot actions using labeled robot data. A representative example is LAPA.

- [⭐️] **LAPA**, Latent Action Pretraining from Videos. [![arXiv](https://img.shields.io/badge/arXiv-2410.11758-b31b1b.svg)](https://arxiv.org/abs/2410.11758) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://latentactionpretraining.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/LatentActionPretraining/LAPA)

## HAP Definition

Human Action Pretraining (HAP) methods pretrain robot policies on human behavior data using explicit action supervision extracted or recorded from human demonstrations, such as hand pose, full-body trajectories or UMI pose. The pretrained policy is subsequently aligned or finetuned on robot data to produce executable robot actions. A representative example is EgoScale.

- [⭐️] **Egoscale**, EgoScale: Scaling Dexterous Manipulation with Diverse Egocentric Human Data. [![arXiv](https://img.shields.io/badge/arXiv-2602.16710-b31b1b.svg)](https://arxiv.org/abs/2602.16710) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/gear/egoscale/)

<a name="robotic-agentics"></a>

## Robot-Use Agents

- **DuoRUA**, DuoRUA: Full-Duplex Human-Robot Interaction While Acting. [![arXiv](https://img.shields.io/badge/arXiv-2612.46803-b31b1b.svg)](https://arxiv.org/abs/2612.46803) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://wire-byte.github.io/DuoRUA/)

- **GoodRUA**, GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2612.44628-b31b1b.svg)](https://arxiv.org/abs/2612.44628)

- **RUA-R1**, RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2612.41437-b31b1b.svg)](https://arxiv.org/abs/2612.41437) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://rua-r1.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1)

- **WEDex**, WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World? [![arXiv](https://img.shields.io/badge/arXiv-2612.40532-b31b1b.svg)](https://arxiv.org/abs/2612.40532) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://worldengine.ai/wedex/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/worldEngineDev/WEDex-Harness)

- **The Harness**, The Harness: One Agent Harness for Anything that Acts. [![arXiv](https://img.shields.io/badge/arXiv-2612.39739-b31b1b.svg)](https://arxiv.org/abs/2612.39739) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://harness.lmms-lab.com/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/EvolvingLMMs-Lab/the-harness)

- **WorldRUA**, WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model. [![arXiv](https://img.shields.io/badge/arXiv-2612.38306-b31b1b.svg)](https://arxiv.org/abs/2612.38306) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://wuro-ai.github.io/WorldRUA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/WURO-AI/WorldRUA)

- **StreamingRUA**, StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2612.37232-b31b1b.svg)](https://arxiv.org/abs/2612.37232) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/mikamikasuki/StreamingRUA)

- **AsyncRUA**, Keep Moving, Robot. [![arXiv](https://img.shields.io/badge/arXiv-2612.35234-b31b1b.svg)](https://arxiv.org/abs/2612.35234) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://suhzhang.github.io/AsyncRUA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/SuhZhang/AsyncRUA)

- **Datum**, Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2612.35146-b31b1b.svg)](https://arxiv.org/abs/2612.35146) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://bennidict23.github.io/Datum-4B/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/bennidict23/Datum-4B)

- **LiveRUA**, LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2612.34811-b31b1b.svg)](https://arxiv.org/abs/2612.34811) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://boss-server-ops.github.io/LiveRUA-Page/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/boss-server-ops/LiveRUA)

- **AuroRUA**, AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning. [![arXiv](https://img.shields.io/badge/arXiv-2612.31345-b31b1b.svg)](https://arxiv.org/abs/2612.31345) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://auro-rua.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ruili3/auro-rua)

- **PEAR-Go**, PEAR-Go: Learning to Use Robots Efficiently. [![arXiv](https://img.shields.io/badge/arXiv-2612.29072-b31b1b.svg)](https://arxiv.org/abs/2612.29072) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://czg1225.github.io/PEAR-Go-Project-Page/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/czg1225/PEAR-Go)

- **Native-RUA**, Native-RUA: Learning to Use Robots Beyond Action Policies. [![arXiv](https://img.shields.io/badge/arXiv-2612.28879-b31b1b.svg)](https://arxiv.org/abs/2612.28879) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://wzdthu.github.io/NativeRUA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/WZDTHU/NativeRUA)

- **Ora**, Ora: Real-Time, Long-Context Robot Intelligence. [![Website](https://img.shields.io/badge/Website-Link-blue)](https://ora-omni.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/amazon-far/Ora)

- **Robodive**, Robodive: Real-Time Zero-Oracle Robot-Use Agent Harness. [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robodives.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/OpenDCAI/Robodive)

- **SPAR**, Scaling Native Robot Control in Foundation Models from Pre-Training to Real-Time Deployment. [![arXiv](https://img.shields.io/badge/arXiv-2612.22941-b31b1b.svg)](https://arxiv.org/abs/2612.22941) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://manyuan97.github.io/spar/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/manyuan97/spar)

- **Bayesian-RUA**, Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2612.22791-b31b1b.svg)](https://arxiv.org/abs/2612.22791) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/DataArcTech/Bayesian-RUA)

- **TurboRUA**, Think Faster, Act Better: Scaling Down Tool-Free Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2612.21840-b31b1b.svg)](https://arxiv.org/abs/2612.21840) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://littleor.github.io/TurboRUA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Littleor/TurboRUA)

- **Self-Shot**, Self-Shot In-Context Learning for Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2612.20074-b31b1b.svg)](https://arxiv.org/abs/2612.20074) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://ai-nuts.github.io/self-shot/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ai-nuts/self-shot-code)

- **Lento 1.0**, Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces. [![arXiv](https://img.shields.io/badge/arXiv-2612.18627-b31b1b.svg)](https://arxiv.org/abs/2612.18627) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://lento-1.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RLinf/RPent)

- **PyRUA-Coder 1.0**, PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent. [![arXiv](https://img.shields.io/badge/arXiv-2612.17172-b31b1b.svg)](https://arxiv.org/abs/2612.17172) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dagroup-pku.github.io/PyRUA-Lean/coder/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Coder)

- **Unified-RUA**, Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent. [![arXiv](https://img.shields.io/badge/arXiv-2612.16356-b31b1b.svg)](https://arxiv.org/abs/2612.16356) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://altman-conquer.github.io/unified-rua/)

- **Robota-RSI**, Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2612.13193-b31b1b.svg)](https://arxiv.org/abs/2612.13193) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robota-ai.github.io/robota-rsi/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/robota-ai/robota)

- **EVA**, EVA: Geometry-Grounded Sparse Planning for Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2612.09399-b31b1b.svg)](https://arxiv.org/abs/2612.09399)

- **Cléo**, Cléo: From Robot-Use To Robot-Dev Agents. [![arXiv](https://img.shields.io/badge/arXiv-2612.07934-b31b1b.svg)](https://arxiv.org/abs/2612.07934) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://cleo.blog/)

- **FlashRobo**, FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning. [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://xiyuanyang45.github.io/FlashRobo/paper/FlashRobo.pdf) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://xiyuanyang45.github.io/FlashRobo/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/xiyuanyang45/FlashRobo)

- [⭐️] **Fast-RUA**, Fast-RUA: Post-Training a Real-Time Robot-Use Agent. [![arXiv](https://img.shields.io/badge/arXiv-2612.06021-b31b1b.svg)](https://arxiv.org/abs/2612.06021) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://roboterax.github.io/Fast-RUA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/roboterax/Fast-RUA)

- **StageCraft**, Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2612.04330-b31b1b.svg)](https://arxiv.org/abs/2612.04330) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://yy-yi.github.io/StageCraft/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/yy-yi/StageCraft)

- **RoMA**, RoMA: VLM as Universal Robot Policy via Environment Scaling. [![arXiv](https://img.shields.io/badge/arXiv-2611.41797-b31b1b.svg)](https://arxiv.org/abs/2611.41797) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://vlm-as-policy.github.io/RoMA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/vlm-as-policy/RoMA)

- **LEAP**, LEAP: Lean as Policy for Verifiable Robot Control. [![arXiv](https://img.shields.io/badge/arXiv-2611.36564-b31b1b.svg)](https://arxiv.org/abs/2611.36564) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://lean-as-policy.github.io/)

- [⭐️] **X-Harness**, Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2611.34778-b31b1b.svg)](https://arxiv.org/abs/2611.34778) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://google-research.github.io/x-as-policies/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/google-research/x-as-policies)

- **SEEK**, SEEK: Self-Evolution through Execution Knowledge for Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2611.33915-b31b1b.svg)](https://arxiv.org/abs/2611.33915) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://zeyangguan.github.io/SEEK-Agentic-Robot-Manipulation/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ZeyangGuan/SEEK-Agentic-Robot-Manipulation)

- **PyRUA-Dex**, PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents. [![arXiv](https://img.shields.io/badge/arXiv-2611.33144-b31b1b.svg)](https://arxiv.org/abs/2611.33144) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://vme0522.github.io/PyRUA-Dex/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/DAGroup-PKU/PyRUA-Lean/tree/dex)

- **AgentRoboCritic**, AgentRoboCritic: Understanding the Capability of Frontier Agents on Direct Robot Control. [![arXiv](https://img.shields.io/badge/arXiv-2611.26613-b31b1b.svg)](https://arxiv.org/abs/2611.26613) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://adu2021.github.io/blog/AgentRoboCritic/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/cxcscmu/AgentRoboCritic)

- **ACAP**, ACAP: Asynchronous Coding Agents for Efficient Robot Control. [![arXiv](https://img.shields.io/badge/arXiv-2611.31205-b31b1b.svg)](https://arxiv.org/abs/2611.31205) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://projects.zxhezexin.com/acap/)

- [🌟] **Embo-Harness**, Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness. [![arXiv](https://img.shields.io/badge/arXiv-2611.31201-b31b1b.svg)](https://arxiv.org/abs/2611.31201) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dravenalg.github.io/projects/Embo-Harness/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/DravenALG/Embo-Harness)

- **ForceHarness**, ForceHarness: Turning Force into Action and Physics for Frozen Frontier Models. [![arXiv](https://img.shields.io/badge/arXiv-2611.21099-b31b1b.svg)](https://arxiv.org/abs/2611.21099) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://showlab.github.io/ForceHarness/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/showlab/ForceHarness)

- [⭐️] **PEAR**, Training Reasoning Models in Simulation to Natively Use Real Robots. [![arXiv](https://img.shields.io/badge/arXiv-2611.18562-b31b1b.svg)](https://arxiv.org/abs/2611.18562) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://mit-han-lab.github.io/pear-blog/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/mit-han-lab/pear)

- **ACE-CaP-0**, ACE-CaP-0: Real-World Code-as-Policies in the Era of Experience. [![arXiv](https://img.shields.io/badge/arXiv-2611.16872-b31b1b.svg)](https://arxiv.org/abs/2611.16872) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://acerobotics2025.github.io/ACE-CaP/)

- **JustRUA**, JustRUA: A Controlled Study of GPT-6 Robot-Use Agents. [![arXiv](https://img.shields.io/badge/arXiv-2611.16009-b31b1b.svg)](https://arxiv.org/abs/2611.16009) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://zefanw.github.io/JustRUA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ZefanW/JustRUA)

- [🌟] **Embodied First Exam** [![arXiv](https://img.shields.io/badge/arXiv-2611.12177-b31b1b.svg)](https://arxiv.org/abs/2611.12177) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.embodied-first-exam.ai/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/mll-lab-nu/embodied-first-exam)

- **AMP1**, On Agentic Manipulation Policies. [![arXiv](https://img.shields.io/badge/arXiv-2611.09892-b31b1b.svg)](https://arxiv.org/abs/2611.09892) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://apple-aiml-research.github.io/ml-amp/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/apple-aiml-research/ml-amp)

- **CaPtain**, CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic. [![arXiv](https://img.shields.io/badge/arXiv-2610.40799-b31b1b.svg)](https://arxiv.org/abs/2610.40799) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://waltstephen.github.io/captain/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/waltstephen/CaPtain)

- **GPT-6-Astra on EBench**, Profiling a Frontier Agent with EBench: From Direct Control to Harness with Policy. [![arXiv](https://img.shields.io/badge/arXiv-2610.35832-b31b1b.svg)](https://arxiv.org/abs/2610.35832) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sage-physicalai.github.io/EBench-Astra-Tech-Report/)

- **ThinkLocoManip**, ThinkLocoManip: A Whole-Body Control Agentic Harness for Legged Loco-Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2610.34370-b31b1b.svg)](https://arxiv.org/abs/2610.34370)

- **FastHarness**, FastHarness: Experience-Driven Review Scheduling for Vision-Language-Action Policies. [![arXiv](https://img.shields.io/badge/arXiv-2610.31427-b31b1b.svg)](https://arxiv.org/abs/2610.31427) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://fastharness.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/FastHarness/fast-harness)

- **GPT-GEAR**, Large Multimodal Models for Direct Robot Control: GPT-6 as a Beginning. [![arXiv](https://img.shields.io/badge/arXiv-2610.28259-b31b1b.svg)](https://arxiv.org/abs/2610.28259) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://6uooon9.github.io/GPT-GEAR/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/6UOOON9/GPT-GEAR)

- [🌟] **Has GPT-6-Astra Achieved Embodied Intelligence?** [![arXiv](https://img.shields.io/badge/arXiv-2610.22471-b31b1b.svg)](https://arxiv.org/abs/2610.22471) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sensenova.ai/has-gpt-6-astra-achieved-embodied-intelligence) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/OpenSenseNova/SenseNova-RoboRSI)

- **COAP**, Embodied Turing Machines: Stateful Code for Robot Recursive Self-Improvement. [![arXiv](https://img.shields.io/badge/arXiv-2610.12369-b31b1b.svg)](https://arxiv.org/abs/2610.12369) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://etmcode-bit.github.io/)

- **Astranomy**, Astranomy: An Empirical Study of GPT-6 Astra as a Native Robot Policy. [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/srl/projects/astranomy/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVlabs/RoboLab/tree/main/policies/ai_native)

- **PhysEvo**, PhysEvo: Astra Can Act, Let It. [![arXiv](https://img.shields.io/badge/arXiv-2610.08995-b31b1b.svg)](https://arxiv.org/abs/2610.08995) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://anonymous-report-777.github.io/)

- **OpenRUA**, OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies. [![arXiv](https://img.shields.io/badge/arXiv-2610.02459-b31b1b.svg)](https://arxiv.org/abs/2610.02459) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://openrua.sh/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/terminalworld/OpenRUA)

- **RPG**, Reconstruct, Practice, Go Real: Guided Self-Improvement for Embodied Agents. [![arXiv](https://img.shields.io/badge/arXiv-2610.02204-b31b1b.svg)](https://arxiv.org/abs/2610.02204) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://rpg-robot.github.io/)

- **PyRUA-Lean**, Fewer Tokens, Better Action: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens. [![arXiv](https://img.shields.io/badge/arXiv-2610.01939-b31b1b.svg)](https://arxiv.org/abs/2610.01939) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dagroup-pku.github.io/PyRUA-Lean/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/DAGroup-PKU/PyRUA-Lean)

- **GPT-as-Policy**, Systematically Exploring the Capabilities of GPT-6 Astra as Embodied Policies. [![arXiv](https://img.shields.io/badge/arXiv-2609.38537-b31b1b.svg)](https://arxiv.org/abs/2609.38537) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://galaxygeneralrobotics.github.io/astra-policy/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/anonymous-report-421/GPT-as-Policy)

- **Spotter**, Spotter: Let the Embodied Model Lead, and the VLM Reflect for It. [![arXiv](https://img.shields.io/badge/arXiv-2609.36808-b31b1b.svg)](https://arxiv.org/abs/2609.36808) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://zqc3117.github.io/Spotter/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/zqc3117/Spotter)

- **GPT-6 Astra**, An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond. [![arXiv](https://img.shields.io/badge/arXiv-2609.24170-b31b1b.svg)](https://arxiv.org/abs/2609.24170) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://roboprobe.org/blog/gpt-6-astra-eval/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RoboProbe/RoboProbe)

- **GPT-Policy**, In-Context Robot Learning with VLM Agents. [![arXiv](https://img.shields.io/badge/arXiv-2609.19138-b31b1b.svg)](https://arxiv.org/abs/2609.19138) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://cheng-haha.github.io/GPT-Policy/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/cheng-haha/GPT-Policy)

- **Show-Harness**, Show-Harness: Just a VLM Agent Can Play Robots. [![arXiv](https://img.shields.io/badge/arXiv-2609.10522-b31b1b.svg)](https://arxiv.org/abs/2609.10522) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://showlab.github.io/Show-Harness/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/showlab/Show-Harness)

- **OpenETA**, ETA: A New Agentic Paradigm for Embodied Tasks. [![arXiv](https://img.shields.io/badge/arXiv-2608.03924-b31b1b.svg)](https://arxiv.org/abs/2608.03924) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://openmoss.ai/OpenETA/v1.html) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/OpenMOSS/OpenETA)

- **Gemini Robotics 2**, Gemini Robotics 2: The intelligence layer to power any kind of robot. [![Website](https://img.shields.io/badge/Website-Link-blue)](https://deepmind.google/blog/gemini-robotics-2-brings-whole-body-intelligence-to-robots/)

- **Harness VLA**, Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents. [![arXiv](https://img.shields.io/badge/arXiv-2607.08448-b31b1b.svg)](https://arxiv.org/abs/2607.08448) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://harnessvla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RLinf/RPent)

- **Guava**, Guava: Distilling Frontier VLMs into a Compact Agent through a Robotic Manipulation Harness. [![arXiv](https://img.shields.io/badge/arXiv-2606.18363-b31b1b.svg)](https://arxiv.org/abs/2606.18363) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://guava-harness.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/hdacnw/guava-release)

- **CaP-X**, CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2603.22435-b31b1b.svg)](https://arxiv.org/abs/2603.22435) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://capgym.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/capgym/cap-x)

- **Dream2Flow**, Dream2Flow: Bridging Video Generation and Open-World Manipulation with 3D Object Flow. [![arXiv](https://img.shields.io/badge/arXiv-2512.24766-b31b1b.svg)](https://arxiv.org/abs/2512.24766) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dream2flow.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/KDharmarajanDev/Dream2Flow)

- **VAGEN**, VAGEN: Reinforcing World Model Reasoning for Multi-Turn VLM Agents. [![arXiv](https://img.shields.io/badge/arXiv-2510.16907-b31b1b.svg)](https://arxiv.org/abs/2510.16907) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://vagen-ai.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/mll-lab-nu/VAGEN)

- [⭐️] **ReKep**, ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2409.01652-b31b1b.svg)](https://arxiv.org/abs/2409.01652) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://rekep-robot.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/huangwl18/ReKep)

- **Language Models as Zero-Shot Trajectory Generators**. [![arXiv](https://img.shields.io/badge/arXiv-2310.11604-b31b1b.svg)](https://arxiv.org/abs/2310.11604) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.robot-learning.uk/language-models-trajectory-generators) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/kwonathan/language-models-trajectory-generators)

- [⭐️] **VoxPoser**, VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models. [![arXiv](https://img.shields.io/badge/arXiv-2307.05973-b31b1b.svg)](https://arxiv.org/abs/2307.05973) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://voxposer.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/huangwl18/VoxPoser)

- **DoReMi**, DoReMi: Grounding Language Model by Detecting and Recovering from Plan-Execution Misalignment. [![arXiv](https://img.shields.io/badge/arXiv-2307.00329-b31b1b.svg)](https://arxiv.org/abs/2307.00329) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/doremi-paper)

- **MOO**, Open-World Object Manipulation using Pre-Trained Vision-Language Models. [![arXiv](https://img.shields.io/badge/arXiv-2303.00905-b31b1b.svg)](https://arxiv.org/abs/2303.00905) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robot-moo.github.io/)

- [⭐️] **ProgPrompt**, ProgPrompt: Generating Situated Robot Task Plans using Large Language Models. [![arXiv](https://img.shields.io/badge/arXiv-2209.11302-b31b1b.svg)](https://arxiv.org/abs/2209.11302) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://progprompt.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVlabs/progprompt-vh)

- [⭐️] **Code as Policies**, Code as Policies: Language Model Programs for Embodied Control. [![arXiv](https://img.shields.io/badge/arXiv-2209.07753-b31b1b.svg)](https://arxiv.org/abs/2209.07753) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://code-as-policies.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/google-research/google-research/tree/master/code_as_policies)

- [⭐️] **Inner Monologue**, Inner Monologue: Embodied Reasoning through Planning with Language Models. [![arXiv](https://img.shields.io/badge/arXiv-2207.05608-b31b1b.svg)](https://arxiv.org/abs/2207.05608) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://innermonologue.github.io/)

- [⭐️] **SayCan**, Do As I Can, Not As I Say: Grounding Language in Robotic Affordances. [![arXiv](https://img.shields.io/badge/arXiv-2204.01691-b31b1b.svg)](https://arxiv.org/abs/2204.01691) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://say-can.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/google-research/google-research/tree/master/saycan)

- [⭐️] **Zero-Shot Planner**, Language Models as Zero-Shot Planners: Extracting Actionable Knowledge for Embodied Agents. [![arXiv](https://img.shields.io/badge/arXiv-2201.07207-b31b1b.svg)](https://arxiv.org/abs/2201.07207) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://wenlonghuang.com/language-planner/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/huangwl18/language-planner)


## VLA Models

- [⭐️] **π1**, π1: Expanding the Horizon of Physical Autonomy. [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://www.pi.website/download/pi1.pdf) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.pi.website/blog/pi1)

- **RoLT**, RoLT: Robot Learning with Text. [![arXiv](https://img.shields.io/badge/arXiv-2612.30082-b31b1b.svg)](https://arxiv.org/abs/2612.30082) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/facebookresearch/RoLT)

- **ContrastFlow**, Improving Generalist Policies via Contrastive Flow at Test-Time. [![arXiv](https://img.shields.io/badge/arXiv-2612.27445-b31b1b.svg)](https://arxiv.org/abs/2612.27445) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://contrastflow.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/dwipddalal/ContrastFlow)

- **Robota-Embed**, Robota-Embed: Unified VLA Embeddings for Robot In-Context Learning and Evolution. [![arXiv](https://img.shields.io/badge/arXiv-2610.19495-b31b1b.svg)](https://arxiv.org/abs/2610.19495) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robota-ai.github.io/robota-embed/)

- [🌟] **MINERVA**, MINERVA: How Small Can a Manipulation Policy Be and Still Solve LIBERO? [![arXiv](https://img.shields.io/badge/arXiv-2609.03715-b31b1b.svg)](https://arxiv.org/abs/2609.03715) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/k1000dai/MINERVA)

- **ZETA**, ZETA: A Controlled Study of Zero-Shot Cross-Embodiment VLA Transfer for Tabletop Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2609.02546-b31b1b.svg)](https://arxiv.org/abs/2609.02546)

- **Gemini Robotics 2**, Gemini Robotics 2: The intelligence layer to power any kind of robot. [![Website](https://img.shields.io/badge/Website-Link-blue)](https://deepmind.google/blog/gemini-robotics-2-brings-whole-body-intelligence-to-robots/)

- **TurboVLA**, TurboVLA: Real-Time Vision-Language-Action Model at 32 Hz on an RTX 4090 with <1 GB VRAM. [![arXiv](https://img.shields.io/badge/arXiv-2607.27205-b31b1b.svg)](https://arxiv.org/abs/2607.27205) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://h-embodvis.github.io/TurboVLA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/H-EmbodVis/TurboVLA)

- [⭐️] **Xiaomi-Robotics-1**, Xiaomi-Robotics-1: Scaling Vision-Language-Action Models with over 100K Hours of Real-World Trajectories. [![arXiv](https://img.shields.io/badge/arXiv-2607.15330-b31b1b.svg)](https://arxiv.org/abs/2607.15330) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robotics.xiaomi.com/xiaomi-robotics-1.html) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/XiaomiRobotics/Xiaomi-Robotics-1)

- **VLA Grounder**, VLA Grounder: Language-Conditioning Space Optimization for Black-Box VLA Models. [![arXiv](https://img.shields.io/badge/arXiv-2607.04517-b31b1b.svg)](https://arxiv.org/abs/2607.04517) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://cognitiveaisystems.github.io/VLA-Grounder/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/CognitiveAISystems/VLA-Grounder)

- **Qwen-RobotManip**, Qwen-RobotManip Technical Report: Alignment Unlocks Scale for Robotic Manipulation Foundation Models. [![arXiv](https://img.shields.io/badge/arXiv-2606.17846-b31b1b.svg)](https://arxiv.org/abs/2606.17846) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://qwen.ai/blog?id=qwen-robotmanip)

- **FOCA-VLA** FOCA: Future-Oriented Conditioning for Data-Efficient Vision-Language-Action Adaptation. [![arXiv](https://img.shields.io/badge/arXiv-2606.20867-b31b1b.svg)](https://arxiv.org/abs/2606.20867) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://focavla.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/cair-vinuni/FOCA)

- **Provael**, Provael: an adversarial evaluation harness for vision-language-action policies. [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.provael.com/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/provael/provael)

- **Qwen-VLA**, Qwen-VLA: Unifying Vision-Language-Action Modeling across Tasks, Environments, and Robot Embodiments. [![arXiv](https://img.shields.io/badge/arXiv-2605.30280-b31b1b.svg)](https://arxiv.org/abs/2605.30280) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://qwen.ai/blog?id=qwenvla)

- **VLAConf**, VLAConf: Calibrated Task-Success Confidence for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2605.29605-b31b1b.svg)](https://arxiv.org/abs/2605.29605) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/vlaconf)

- **Pion**, Rethinking Muon Beyond Pretraining: Spectral Failures and High-Pass Remedies for VLA and RLVR. [![arXiv](https://img.shields.io/badge/arXiv-2605.19282-b31b1b.svg)](https://arxiv.org/abs/2605.19282) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://chongyu-fan.netlify.app/posts/pion/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/OPTML-Group/Pion)

- [⭐️] **MolmoAct2**, MolmoAct2 Action Reasoning Models for Real-World Deployment. [![arXiv](https://img.shields.io/badge/arXiv-2605.02881-b31b1b.svg)](https://arxiv.org/abs/2605.02881) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://allenai.org/blog/molmoact2) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/allenai/molmoact2)

- **RLDX-1**, RLDX-1 Technical Report. [![arXiv](https://img.shields.io/badge/arXiv-2605.03269-b31b1b.svg)](https://arxiv.org/abs/2605.03269) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.rlwrld.ai/en/rldx-1) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RLWRLD/RLDX-1/tree/v1.0.2)

- **GridS**, See What Matters: Differentiable Grid Sample Pruning for Generalizable Vision-Language-Action Model. [![arXiv](https://img.shields.io/badge/arXiv-2605.11817-b31b1b.svg)](https://arxiv.org/abs/2605.11817) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://fediory.com/Grid-Sampler/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Fediory/Grid-Sampler)

- [⭐️] **π0.7**, π0.7: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities. [![arXiv](https://img.shields.io/badge/arXiv-2604.15483-b31b1b.svg)](https://arxiv.org/abs/2604.15483) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.pi.website/blog/pi07)

- **PokeVLA**, PokeVLA: Empowering Pocket-Sized Vision-Language-Action Model with Comprehensive World Knowledge Guidance. [![arXiv](https://img.shields.io/badge/arXiv-2604.20834-b31b1b.svg)](https://arxiv.org/abs/2604.20834)

- **LaST-R1**, LaST-R1: Reinforcing Robotic Manipulation via Adaptive Physical Latent Reasoning. [![arXiv](https://img.shields.io/badge/arXiv-2604.28192-b31b1b.svg)](https://arxiv.org/abs/2604.28192) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://siriyep.github.io/last-r1/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/CHEN-H01/LaST-R1)

- **StarVLA-α**, StarVLA-α: Reducing Complexity in Vision-Language-Action Systems. [![arXiv](https://img.shields.io/badge/arXiv-2604.11757-b31b1b.svg)](https://arxiv.org/abs/2604.11757) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://starvla.github.io/#research) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/starVLA/starVLA-alpha)

- **StarVLA**, StarVLA: A Lego-like Codebase for Vision-Language-Action Model Developing. [![arXiv](https://img.shields.io/badge/arXiv-2604.05014-b31b1b.svg)](https://arxiv.org/abs/2604.05014) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://starvla.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/starVLA/starVLA)

- **DIAL** DIAL: Decoupling Intent and Action via Latent World Modeling for End-to-End VLA. [![arXiv](https://img.shields.io/badge/arXiv-2603.29844-b31b1b.svg)](https://arxiv.org/abs/2603.29844) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://xpeng-robotics.github.io/dial/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/xpeng-robotics/DIAL)

- **SG-VLA**, SG-VLA: Learning Spatially-Grounded Vision-Language-Action Models for Mobile Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2603.22760-b31b1b.svg)](https://arxiv.org/abs/2603.22760) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://trs07170.github.io/SG-VLA/)

- **DyQ-VLA**, DyQ-VLA: Dynamic Quantization and Compensation for VLA models with Runtime Error Awareness. [![arXiv](https://img.shields.io/badge/arXiv-2603.07904-b31b1b.svg)](https://arxiv.org/abs/2603.07904) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://zhengzihaopku.github.io/DyQ-VLA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/zhengzihaoPKU/DyQ-VLA)

- **Pri4R**, Pri4R: Learning World Dynamics for Vision-Language-Action Models with Privileged 4D Representation. [![arXiv](https://img.shields.io/badge/arXiv-2603.01549-b31b1b.svg)](https://arxiv.org/abs/2603.01549) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://jiiiisoo.github.io/Pri4R/)

- [⭐️] **VLANeXt**, VLANeXt: Recipes for Building Strong VLA Models. [![arXiv](https://img.shields.io/badge/arXiv-2602.18532v2-b31b1b.svg)](https://arxiv.org/abs/2602.18532v2) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dravenalg.github.io/projects/VLANeXt/#icml-title) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/DravenALG/VLANeXt)

- **LAP**, LAP: Language-Action Pre-Training Enables Zero-shot Cross-Embodiment Transfer. [![arXiv](https://img.shields.io/badge/arXiv-2602.10556-b31b1b.svg)](https://arxiv.org/abs/2602.10556) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://lap-vla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/lihzha/lap)

- **HBVLA**, HBVLA: Pushing 1-Bit Post-Training Quantization for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2602.13710-b31b1b.svg)](https://arxiv.org/abs/2602.13710)

- **CoVer-VLA**, Scaling Verification Can Be More Effective than Scaling Policy Learning for Vision-Language-Action Alignment. [![arXiv](https://img.shields.io/badge/arXiv-2602.12281-b31b1b.svg)](https://arxiv.org/abs/2602.12281) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://cover-vla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/cover-vla/cover-vla)

- **HoloBrain-0**, HoloBrain-0 Technical Report. [![arXiv](https://img.shields.io/badge/arXiv-2602.12062-b31b1b.svg)](https://arxiv.org/abs/2602.12062) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://horizonrobotics.github.io/robot_lab/holobrain/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/HorizonRobotics/RoboOrchardLab/tree/master/projects/holobrain)

- **ABot-M0**, ABot-M0: VLA Foundation Model for Robotic Manipulation with Action Manifold Learning. [![arXiv](https://img.shields.io/badge/arXiv-2602.11236-b31b1b.svg)](https://arxiv.org/abs/2602.11236) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://amap-cvlab.github.io/ABot-Manipulation/m0/index.html) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/amap-cvlab/ABot-Manipulation/tree/ABot-M0)

- **SimVLA**, SimVLA: Attributing Gains in VLA Models Through Controlled Ablation. [![arXiv](https://img.shields.io/badge/arXiv-2602.18224-b31b1b.svg)](https://arxiv.org/abs/2602.18224) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://frontierrobo.github.io/SimVLA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/LUOyk1999/SimVLA)

- **DynamicVLA**, DynamicVLA: A Vision-Language-Action Model for Dynamic Object Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2601.22153-b31b1b.svg)](https://arxiv.org/abs/2601.22153) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.infinitescript.com/project/dynamic-vla/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/hzxie/DynamicVLA)

- **Lingbot-VLA**, A Pragmatic VLA Foundation Model. [![arXiv](https://img.shields.io/badge/arXiv-2601.18692-b31b1b.svg)](https://arxiv.org/abs/2601.18692) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://technology.robbyant.com/lingbot-vla/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Robbyant/lingbot-vla)

- **ACoT-VLA**, ACoT-VLA: Action Chain-of-Thought for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2601.11404-b31b1b.svg)](https://arxiv.org/abs/2601.11404) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/AgibotTech/ACoT-VLA)

- **EVOLVE-VLA**, EVOLVE-VLA: Test-Time Training from Environment Feedback for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2512.14666-b31b1b.svg)](https://arxiv.org/abs/2512.14666) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://showlab.github.io/EVOLVE-VLA/)

- **FASTer**, FASTer: Toward Efficient Autoregressive Vision Language Action Modeling via Neural Action Tokenization. [![arXiv](https://img.shields.io/badge/arXiv-2512.04952-b31b1b.svg)](https://arxiv.org/abs/2512.04952)

- **GenieReasoner**, Unified Embodied VLM Reasoning with Robotic Action via Autoregressive Discretized Pre-training. [![arXiv](https://img.shields.io/badge/arXiv-2512.24125-b31b1b.svg)](https://arxiv.org/abs/2512.24125) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://geniereasoner.github.io/GenieReasoner/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/GenieReasoner/ERIQ)

- [⭐️] **π∗0.6**, π∗0.6: a VLA That Learns From Experience. [![arXiv](https://img.shields.io/badge/arXiv-2511.14759-b31b1b.svg)](https://arxiv.org/abs/2511.14759) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.pi.website/blog/pistar06)

- **METIS**, METIS: Multi-Source Egocentric Training for Integrated Dexterous Vision-Language-Action Model. [![arXiv](https://img.shields.io/badge/arXiv-2511.17366-b31b1b.svg)](https://arxiv.org/abs/2511.17366) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://aureleopku.github.io/METIS/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/AureleoPKU/Metis)

- **MergeVLA**, MergeVLA: Cross-Skill Model Merging Toward a Generalist Vision-Language-Action Agent. [![arXiv](https://img.shields.io/badge/arXiv-2511.18810-b31b1b.svg)](https://arxiv.org/abs/2511.18810) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://mergevla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/MergeVLA/MergeVLA)

- **TwinVLA**, TwinVLA: Data-Efficient Bimanual Manipulation with Twin Single-Arm Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2511.05275-b31b1b.svg)](https://arxiv.org/abs/2511.05275) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://jellyho.github.io/TwinVLA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/jellyho/TwinVLA)

- **SRPO**, SRPO: Self-Referential Policy Optimization for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2511.15605-b31b1b.svg)](https://arxiv.org/abs/2511.15605) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/sii-research/siiRL/tree/main/examples/embodied_srpo_trainer)

- **AVA-VLA**, AVA-VLA: Improving Vision-Language-Action models with Active Visual Attention. [![arXiv](https://img.shields.io/badge/arXiv-2511.18960-b31b1b.svg)](https://arxiv.org/abs/2511.18960) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://liauto-dsr.github.io/AVA-VLA-Page/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/LiAuto-DSR/AVA-VLA)

- **AsyncVLA**, AsyncVLA: Asynchronous Flow Matching for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2511.14148-b31b1b.svg)](https://arxiv.org/abs/2511.14148) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/YuhuaJiang2002/AsyncVLA)

- **VLA-0**, VLA-0: Building State-of-the-Art VLAs with Zero Modification. [![arXiv](https://img.shields.io/badge/arXiv-2510.13054-b31b1b.svg)](https://arxiv.org/abs/2510.13054) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://vla0.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVlabs/vla0)

- **X-VLA**, X-VLA: Soft-Prompted Transformer as Scalable Cross-Embodiment Vision-Language-Action Model. [![arXiv](https://img.shields.io/badge/arXiv-2510.10274-b31b1b.svg)](https://arxiv.org/abs/2510.10274) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://thu-air-dream.github.io/X-VLA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/2toinf/X-VLA)

- **FLOWER**, FLOWER: Democratizing Generalist Robot Policies with Efficient Vision-Language-Action Flow Policies. [![arXiv](https://img.shields.io/badge/arXiv-2509.04996-b31b1b.svg)](https://arxiv.org/abs/2509.04996) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://intuitive-robots.github.io/flower_vla/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/intuitive-robots/flower_vla_pret)

- **VLA-Adapter**, VLA-Adapter: An Effective Paradigm for Tiny-Scale Vision-Language-Action Model. [![arXiv](https://img.shields.io/badge/arXiv-2509.09372-b31b1b.svg)](https://arxiv.org/abs/2509.09372) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://vla-adapter.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/OpenHelix-Team/VLA-Adapter)

- [⭐️] **SimpleVLA-RL**, SimpleVLA-RL: Scaling VLA Training via Reinforcement Learning. [![arXiv](https://img.shields.io/badge/arXiv-2509.09674-b31b1b.svg)](https://arxiv.org/abs/2509.09674) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/PRIME-RL/SimpleVLA-RL)

- **ATE**, Align-Then-stEer: Adapting the Vision-Language Action Models through Unified Latent Guidance. [![arXiv](https://img.shields.io/badge/arXiv-2509.02055-b31b1b.svg)](https://arxiv.org/abs/2509.02055) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://align-then-steer.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/TeleHuman/Align-Then-Steer)

- **VLA-Reasoner**, VLA-Reasoner: Empowering Vision-Language-Action Models with Reasoning via Online Monte Carlo Tree Search. [![arXiv](https://img.shields.io/badge/arXiv-2509.22643-b31b1b.svg)](https://arxiv.org/abs/2509.22643) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://wkguo.github.io/VLA-Reasoner/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/wkguo/VLA-Reasoner)

- **Discrete Diffusion VLA**, Discrete Diffusion VLA: Bringing Discrete Diffusion to Action Decoding in Vision-Language-Action Policies. [![arXiv](https://img.shields.io/badge/arXiv-2508.20072-b31b1b.svg)](https://arxiv.org/abs/2508.20072) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Liang-ZX/DiscreteDiffusionVLA/tree/libero)

- **MemoryVLA**, MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2508.19236-b31b1b.svg)](https://arxiv.org/abs/2508.19236) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://shihao1895.github.io/MemoryVLA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/shihao1895/MemoryVLA)

- **ReconVLA**, ReconVLA: Reconstructive Vision-Language-Action Model as Effective Robot Perceiver. [![arXiv](https://img.shields.io/badge/arXiv-2508.10333-b31b1b.svg)](https://arxiv.org/abs/2508.10333) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://zionchow.github.io/ReconVLA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/OpenHelix-Team/ReconVLA)

- **MolmoAct**, MolmoAct: Action Reasoning Models that can Reason in Space. [![arXiv](https://img.shields.io/badge/arXiv-2508.07917-b31b1b.svg)](https://arxiv.org/abs/2508.07917) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://allenai.org/blog/molmoact) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/allenai/MolmoAct)

- **ThinkAct**, ThinkAct: Vision-Language-Action Reasoning via Reinforced Visual Latent Planning. [![arXiv](https://img.shields.io/badge/arXiv-2507.16815-b31b1b.svg)](https://arxiv.org/abs/2507.16815) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://jasper0314-huang.github.io/thinkact-vla/)

- **Tactile-VLA**, Tactile-VLA: Unlocking Vision-Language-Action Model's Physical Knowledge for Tactile Generalization. [![arXiv](https://img.shields.io/badge/arXiv-2507.09160-b31b1b.svg)](https://arxiv.org/abs/2507.09160) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://jialeihuang.github.io/tactileVLA.github.io/)

- **TGRPO**, TGRPO: Fine-tuning Vision-Language-Action Model via Trajectory-wise Group Relative Policy Optimization. [![arXiv](https://img.shields.io/badge/arXiv-2506.08440-b31b1b.svg)](https://arxiv.org/abs/2506.08440)

- [⭐️] **SmolVLA**, SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics. [![arXiv](https://img.shields.io/badge/arXiv-2506.01844-b31b1b.svg)](https://arxiv.org/abs/2506.01844) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://huggingface.co/blog/smolvla) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/huggingface/lerobot)

- **4D-VLA**, 4D-VLA: Spatiotemporal Vision-Language-Action Pretraining with Cross-Scene Calibration. [![arXiv](https://img.shields.io/badge/arXiv-2506.22242-b31b1b.svg)](https://arxiv.org/abs/2506.22242) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/LogosIntelligenceLab/4D-VLA)

- **CronusVLA**, CronusVLA: Towards Efficient and Robust Manipulation via Multi-Frame Vision-Language-Action Modeling. [![arXiv](https://img.shields.io/badge/arXiv-2506.19816-b31b1b.svg)](https://arxiv.org/abs/2506.19816) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://lihaohn.github.io/CronusVLA.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Sage-PhysicalAI/CronusVLA)

- **RoboMonkey**, RoboMonkey: Scaling Test-Time Sampling and Verification for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2506.17811-b31b1b.svg)](https://arxiv.org/abs/2506.17811) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robomonkey-vla.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/robomonkey-vla/RoboMonkey)

- **3D CAVLA**, 3D CAVLA: Leveraging Depth and 3D Context to Generalize Vision Language Action Models for Unseen Tasks. [![arXiv](https://img.shields.io/badge/arXiv-2505.05800-b31b1b.svg)](https://arxiv.org/abs/2505.05800) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://3d-cavla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/vineet2104/3dcavla)

- **VLA-RL**, VLA-RL: Towards Masterful and General Robotic Manipulation with Scalable Reinforcement Learning. [![arXiv](https://img.shields.io/badge/arXiv-2505.18719-b31b1b.svg)](https://arxiv.org/abs/2505.18719) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://congruous-farmhouse-8db.notion.site/VLA-RL-Toward-Masterful-and-General-Robotic-Manipulation-with-Scalable-Reinforcement-Learning-1953a2cd706280ecaad4e93a5bd2b8e3) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/GuanxingLu/vlarl)

- **X-ICM**, Exploring the Limits of Vision-Language-Action Manipulations in Cross-task Generalization. [![arXiv](https://img.shields.io/badge/arXiv-2505.15660-b31b1b.svg)](https://arxiv.org/abs/2505.15660) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://jiaming-zhou.github.io/AGNOSTOS/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/jiaming-zhou/X-ICM)

- **RIPT-VLA**, Interactive Post-Training for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2505.17016-b31b1b.svg)](https://arxiv.org/abs/2505.17016) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Ariostgx/ript-vla)

- **ForceVLA**, ForceVLA: Enhancing VLA Models with a Force-aware MoE for Contact-rich Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2505.22159-b31b1b.svg)](https://arxiv.org/abs/2505.22159) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/forcevla2025) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ft-robotic/ForceVLA)

- [⭐️] **π0.5**, π0.5: a Vision-Language-Action Model with Open-World Generalization. [![arXiv](https://img.shields.io/badge/arXiv-2504.16054-b31b1b.svg)](https://arxiv.org/abs/2504.16054) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.pi.website/blog/pi05) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Physical-Intelligence/openpi)

- **NORA**, NORA: A Small Open-Sourced Generalist Vision Language Action Model for Embodied Tasks. [![arXiv](https://img.shields.io/badge/arXiv-2504.19854-b31b1b.svg)](https://arxiv.org/abs/2504.19854) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://declare-lab.github.io/nora) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/declare-lab/nora)

- [⭐️] **Gemini Robotics**, Gemini Robotics: Bringing AI into the Physical World. [![arXiv](https://img.shields.io/badge/arXiv-2503.20020-b31b1b.svg)](https://arxiv.org/abs/2503.20020) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/)

- **CombatVLA**, CombatVLA: An Efficient Vision-Language-Action Model for Combat Tasks in 3D Action Role-Playing Games. [![arXiv](https://img.shields.io/badge/arXiv-2503.09527-b31b1b.svg)](https://arxiv.org/abs/2503.09527) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://combatvla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ChenVoid/CombatVLA)

- [⭐️] **OpenVLA-OFT**, Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success. [![arXiv](https://img.shields.io/badge/arXiv-2502.19645-b31b1b.svg)](https://arxiv.org/abs/2502.19645) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://openvla-oft.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/moojink/openvla-oft)

- **Humanoid-VLA**, Humanoid-VLA: Towards Universal Humanoid Control with Visual Integration. [![arXiv](https://img.shields.io/badge/arXiv-2502.14795-b31b1b.svg)](https://arxiv.org/abs/2502.14795)

- **ChatVLA**, ChatVLA: Unified Multimodal Understanding and Robot Control with Vision-Language-Action Model. [![arXiv](https://img.shields.io/badge/arXiv-2502.14420-b31b1b.svg)](https://arxiv.org/abs/2502.14420) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://chatvla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/tutujingyugang1/ChatVLA_public)

- **SpatialVLA**, SpatialVLA: Exploring Spatial Representations for Visual-Language-Action Model. [![arXiv](https://img.shields.io/badge/arXiv-2501.15830-b31b1b.svg)](https://arxiv.org/abs/2501.15830) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://spatialvla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/SpatialVLA/SpatialVLA)

- [⭐️] **FAST**, FAST: Efficient Action Tokenization for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2501.09747-b31b1b.svg)](https://arxiv.org/abs/2501.09747) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.pi.website/research/fast) [![Code](https://img.shields.io/badge/Code-Link-black)](https://huggingface.co/physical-intelligence/fast/blob/main/processing_action_tokenizer.py)


- **TraceVLA**, TraceVLA: Visual Trace Prompting Enhances Spatial-Temporal Awareness for Generalist Robotic Policies. [![arXiv](https://img.shields.io/badge/arXiv-2412.10345-b31b1b.svg)](https://arxiv.org/abs/2412.10345) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://tracevla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/umd-huang-lab/tracevla)

- **RoboVLMs**, What Matters in Building Vision-Language-Action Models for Generalist Robots. [![arXiv](https://img.shields.io/badge/arXiv-2412.14058-b31b1b.svg)](https://arxiv.org/abs/2412.14058) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robovlms.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Robot-VLAs/RoboVLMs)

- **CogACT**, CogACT: A Foundational Vision-Language-Action Model for Synergizing Cognition and Action in Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2411.19650-b31b1b.svg)](https://arxiv.org/abs/2411.19650) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://cogact.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/microsoft/CogACT)

- **GRAPE**, GRAPE: Generalizing Robot Policy via Preference Alignment. [![arXiv](https://img.shields.io/badge/arXiv-2411.19309-b31b1b.svg)](https://arxiv.org/abs/2411.19309) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://grape-vla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/aiming-lab/grape)

- [⭐️] **π0**, π0: A Vision-Language-Action Flow Model for General Robot Control. [![arXiv](https://img.shields.io/badge/arXiv-2410.24164-b31b1b.svg)](https://arxiv.org/abs/2410.24164) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.pi.website/blog/pi0) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Physical-Intelligence/openpi)

- [⭐️] **TinyVLA**, TinyVLA: Towards Fast, Data-Efficient Vision-Language-Action Models for Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2409.12514-b31b1b.svg)](https://arxiv.org/abs/2409.12514) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://tiny-vla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/liyaxuanliyaxuan/TinyVLA)

- [⭐️] **OpenVLA**, OpenVLA: An Open-Source Vision-Language-Action Model. [![arXiv](https://img.shields.io/badge/arXiv-2406.09246-b31b1b.svg)](https://arxiv.org/abs/2406.09246) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://openvla.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/openvla/openvla)

- [⭐️] **3D-VLA**, 3D-VLA: A 3D Vision-Language-Action Generative World Model. [![arXiv](https://img.shields.io/badge/arXiv-2403.09631-b31b1b.svg)](https://arxiv.org/abs/2403.09631) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/UMass-Embodied-AGI/3D-VLA)

- **RoboFlamingo**, Vision-Language Foundation Models as Effective Robot Imitators. [![arXiv](https://img.shields.io/badge/arXiv-2311.01378-b31b1b.svg)](https://arxiv.org/abs/2311.01378) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://roboflamingo.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RoboFlamingo/RoboFlamingo)

- [⭐️] **RT-2**, RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control. [![arXiv](https://img.shields.io/badge/arXiv-2307.15818-b31b1b.svg)](https://arxiv.org/abs/2307.15818) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robotics-transformer2.github.io)

## World Models

- **ContactFlow**, ContactFlow: A video action conditioning that transfers across embodiments. [![arXiv](https://img.shields.io/badge/arXiv-2607.26579-b31b1b.svg)](https://arxiv.org/abs/2607.26579) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://contactflow.lol)

- [⭐️] **MUNDO**, MUNDO: Towards Customizable World Models. [![arXiv](https://img.shields.io/badge/arXiv-2611.37932-b31b1b.svg)](https://arxiv.org/abs/2611.37932) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://mundo-world-model.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Luo-Yihang/Mundo)

- **Real2Worlds2Real**, Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2611.31098-b31b1b.svg)](https://arxiv.org/abs/2611.31098) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://real2worlds2real.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/real2worlds2real/real2worlds2real)

- **3D World Simulator**, Hybrid Particle-Voxel Dynamics for Multimodal 3D World Simulation. [![arXiv](https://img.shields.io/badge/arXiv-2611.04492-b31b1b.svg)](https://arxiv.org/abs/2611.04492) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://jwang771.github.io/3dworldsimulator/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/jwang771/3d-world-simulator)

- **Ropedia W0**, Ropedia W0: Scaling Loco-Manipulation World Models across Embodiments with Human Experience. [![arXiv](https://img.shields.io/badge/arXiv-2610.26855-b31b1b.svg)](https://arxiv.org/abs/2610.26855) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://ropedia.github.io/ropedia-w0/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Ropedia/ropedia-w0)

- [⭐️] **Puffin-World**, Puffin-World: Scaling a Unified Multimodal Model with Native 3D World States. [![arXiv](https://img.shields.io/badge/arXiv-2609.04196-b31b1b.svg)](https://arxiv.org/abs/2609.04196) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://kangliao929.github.io/projects/puffin-world/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/KangLiao929/Puffin/tree/main/Puffin-World)

- **Qwen-RobotWorld**, Qwen-RobotWorld Technical Report: Unifying Embodied World Modeling through Language-Conditioned Video Generation. [![arXiv](https://img.shields.io/badge/arXiv-2606.17030-b31b1b.svg)](https://arxiv.org/abs/2606.17030) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://qwen.ai/blog?id=qwen-robotworld)

- [⭐️] **Cosmos 3**, Cosmos 3: Omnimodal World Models for Physical AI. [![arXiv](https://img.shields.io/badge/arXiv-2606.02800-b31b1b.svg)](https://arxiv.org/abs/2606.02800) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/cosmos-lab/cosmos3/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/nvidia/cosmos)

- [⭐️] **DreamDojo**, DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos. [![arXiv](https://img.shields.io/badge/arXiv-2602.06949-b31b1b.svg)](https://arxiv.org/abs/2602.06949) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dreamdojo-world.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVIDIA/DreamDojo)

- **PointWorld**, PointWorld: Scaling 3D World Models for In-The-Wild Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2601.03782-b31b1b.svg)](https://arxiv.org/abs/2601.03782) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://point-world.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVlabs/PointWorld)

- **NitroGen**, NitroGen: An Open Foundation Model for Generalist Gaming Agents. [![arXiv](https://img.shields.io/badge/arXiv-2601.02427-b31b1b.svg)](https://arxiv.org/abs/2601.02427) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://nitrogen.minedojo.org) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/MineDojo/NitroGen)

- **Puffin**, Thinking with Camera: A Unified Multimodal Model for Camera-Centric Understanding and Generation. [![arXiv](https://img.shields.io/badge/arXiv-2510.08673-b31b1b.svg)](https://arxiv.org/abs/2510.08673) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://kangliao929.github.io/projects/puffin/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/KangLiao929/Puffin/tree/main/Puffin)

- **Yume**, Yume: An Interactive World Generation Model. [![arXiv](https://img.shields.io/badge/arXiv-2507.17744-b31b1b.svg)](https://arxiv.org/abs/2507.17744) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://web.archive.org/web/20250908094520/https://stdstu12.github.io/YUME-Project/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/stdstu12/YUME)

- **PlayerOne**, PlayerOne: Egocentric World Simulator. [![arXiv](https://img.shields.io/badge/arXiv-2506.09995-b31b1b.svg)](https://arxiv.org/abs/2506.09995) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://playerone-hku.github.io)

- **Matrix-Game**, Matrix-Game: Interactive World Foundation Model. [![arXiv](https://img.shields.io/badge/arXiv-2506.18701-b31b1b.svg)](https://arxiv.org/abs/2506.18701) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://matrix-game-homepage.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/SkyworkAI/Matrix-Game/tree/main/Matrix-Game-1)

- **WorldMem**, WorldMem: Long-term Consistent World Simulation with Memory. [![arXiv](https://img.shields.io/badge/arXiv-2504.12369-b31b1b.svg)](https://arxiv.org/abs/2504.12369) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://xizaoqu.github.io/worldmem/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/xizaoqu/WorldMem)

- **Cosmos Transfer1**, Cosmos-Transfer1: Conditional World Generation with Adaptive Multimodal Control. [![arXiv](https://img.shields.io/badge/arXiv-2503.14492-b31b1b.svg)](https://arxiv.org/abs/2503.14492) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/cosmos-lab/cosmos-transfer1/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/nvidia-cosmos/cosmos-transfer1)

- [⭐️] **Cosmos**, Cosmos World Foundation Model Platform for Physical AI. [![arXiv](https://img.shields.io/badge/arXiv-2501.03575-b31b1b.svg)](https://arxiv.org/abs/2501.03575) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/cosmos-lab/cosmos-predict1/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/nvidia-cosmos/cosmos-predict1)

- **GameFactory**, GameFactory: Creating New Games with Generative Interactive Videos. [![arXiv](https://img.shields.io/badge/arXiv-2501.08325-b31b1b.svg)](https://arxiv.org/abs/2501.08325) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://yujiwen.github.io/gamefactory/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/KlingAIResearch/GameFactory)

- **The Matrix**, The Matrix: Infinite-Horizon World Generation with Real-Time Moving Control. [![arXiv](https://img.shields.io/badge/arXiv-2412.03568-b31b1b.svg)](https://arxiv.org/abs/2412.03568) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://matrixteam-ai.github.io/pages/TheMatrix/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/MatrixTeam-AI/matrix)

- [⭐️] **Genie**, Genie: Generative Interactive Environments. [![arXiv](https://img.shields.io/badge/arXiv-2402.15391-b31b1b.svg)](https://arxiv.org/abs/2402.15391) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/genie-2024/)

- **Playable Environments**, Playable Environments: Video Manipulation in Space and Time. [![arXiv](https://img.shields.io/badge/arXiv-2203.01914-b31b1b.svg)](https://arxiv.org/abs/2203.01914) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://willi-menapace.github.io/playable-environments-website/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/willi-menapace/PlayableEnvironments)

- **CADDY**, Playable Video Generation. [![arXiv](https://img.shields.io/badge/arXiv-2101.12195-b31b1b.svg)](https://arxiv.org/abs/2101.12195) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://willi-menapace.github.io/playable-video-generation-website/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/willi-menapace/PlayableVideoGeneration)

- [⭐️] **ACVP**, Action-Conditional Video Prediction using Deep Networks in Atari Games. [![arXiv](https://img.shields.io/badge/arXiv-1507.08750-b31b1b.svg)](https://arxiv.org/abs/1507.08750) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://junhyuk.com/publication/2015_action_conditional/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/junhyukoh/nips2015-action-conditional-video-prediction)

## World Action Models

- **Gamma-Zero**, Gamma-Zero (γ₀): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2612.44265-b31b1b.svg)](https://arxiv.org/abs/2612.44265) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://gamma0-robotics.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Gamma-Robot/Gamma-Zero)

- **I-WAM**, I-WAM: Data-Efficient In-Context Learning from Human Videos with Supervised Interaction Tokens. [![arXiv](https://img.shields.io/badge/arXiv-2612.21000-b31b1b.svg)](https://arxiv.org/abs/2612.21000) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://primorlee.github.io/I-WAM/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/primorLee/I-WAM)

- **TouchWAM**, TouchWAM: Unification Unlocks Scale for Tactile Dexterous World Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2612.09653-b31b1b.svg)](https://arxiv.org/abs/2612.09653) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://touchwam.phanes-ai.com/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/PhanesAI/TouchWAM)

- **JEV-WAM**, JEV-WAM: In-Context Learning from Human Ego Demonstrations. [![arXiv](https://img.shields.io/badge/arXiv-2612.09104-b31b1b.svg)](https://arxiv.org/abs/2612.09104) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://primorlee.github.io/JEV-WAM/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/primorLee/JEV-WAM)

- **FoveaWAM**, FoveaWAM: Role-Aware 4D World-Action Modeling for Dynamic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2611.31705-b31b1b.svg)](https://arxiv.org/abs/2611.31705) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://foveawam.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ArrebolBlack/FoveaWAM)

- **MAWAM**, MAWAM: A Multi-Agent World-Action Model for Coordinated Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2611.25105-b31b1b.svg)](https://arxiv.org/abs/2611.25105) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/lpr/mawam/)

- **CloudRobo-WM**, CloudRobo-WM: A Simple Multi-Modal World Model for Robotic Manipulation. [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://github.com/Barry-Liang/CloudRobo-WM/blob/main/Cloudrobo_WM_20261113.pdf) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.huaweicloud.com/product/cloudrobo.html) [![Code](https://img.shields.io/badge/Code-Link-black)](https://gitcode.com/cloudrobo-lab/CloudRobo-WM)

- [⭐️] **GR00T 2**, GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation. [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://research.nvidia.com/labs/gear/gr00t-2/assets/gr00t2_whitepaper.pdf) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/gear/gr00t-2/)

- **AW-0**, Agentic World Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2610.30136-b31b1b.svg)](https://arxiv.org/abs/2610.30136) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://agentic-wam.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ZhuoyangLiu2005/agentic-wam)

- **Dream-1**, Zero-Shot to New Robots: Introducing Dream-1. [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dreamlabs.ai/research/dream-1/)

- **VPP2**, Video Prediction Policy 2: Predict Better, Act Better. [![arXiv](https://img.shields.io/badge/arXiv-2610.10270-b31b1b.svg)](https://arxiv.org/abs/2610.10270) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robert-gyj.github.io/video-prediction-policy-2/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/roboterax/video-prediction-policy-2)

- **OpenWAM**, OpenWAM: An Open Framework for Composable World-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2610.07922-b31b1b.svg)](https://arxiv.org/abs/2610.07922) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://openwam.stanford.edu/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/OpenWAM/OpenWAM)

- **LeWAM**, Latent Evolving World Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2609.27455-b31b1b.svg)](https://arxiv.org/abs/2609.27455) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/XuejiFang/LeWAM)

- **Zero-WAM**, Zero-WAM: In-Context World-Action Modeling from Human Videos for Open-Ended Task Generalization. [![arXiv](https://img.shields.io/badge/arXiv-2608.26103-b31b1b.svg)](https://arxiv.org/abs/2608.26103) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robbyant-research.github.io/Zero-WAM/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/robbyant-research/Zero-WAM)

- **Faster-WAM**, Faster-WAM: Efficient Inference-Time Future Conditioning for Robust World Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2608.04404-b31b1b.svg)](https://arxiv.org/abs/2608.04404) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/hustvl/FasterWAM)

- **Masked Visual Actions**, Masked Visual Actions for Unified World Modeling. [![arXiv](https://img.shields.io/badge/arXiv-2607.19343-b31b1b.svg)](https://arxiv.org/abs/2607.19343) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://masked-visual-actions.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/HadiZayer/masked-visual-actions)

- **Temporal Ratio**, Understanding and Mitigating the Video-Action Generalization Gap via Temporal Ratio. [![arXiv](https://img.shields.io/badge/arXiv-2607.08127-b31b1b.svg)](https://arxiv.org/abs/2607.08127) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://umishra.me/temporal-ratio/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/UtkarshMishra04/TemporalRatio)

- **LingBot-VA 2**, Native Video-Action Pretraining for Generalizable Robot Control. [![arXiv](https://img.shields.io/badge/arXiv-2607.08639-b31b1b.svg)](https://arxiv.org/abs/2607.08639) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://technology.robbyant.com/lingbot-va-v2)

- **FlowWAM**, FlowWAM: Optical Flow as a Unified Action Representation for World Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2607.13017-b31b1b.svg)](https://arxiv.org/abs/2607.13017) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://flow-wam.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/YixiangChen515/FlowWAM)

- **WAM-TTT**, WAM-TTT: Steering World-Action Models by Watching Human Play at Test Time. [![arXiv](https://img.shields.io/badge/arXiv-2607.06988-b31b1b.svg)](https://arxiv.org/abs/2607.06988) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://wam-ttt.github.io/)

- **LaWAM**, LaWAM: Latent World Action Models for Efficient Dynamics-Aware Robot Policies. [![arXiv](https://img.shields.io/badge/arXiv-2606.15768-b31b1b.svg)](https://arxiv.org/abs/2606.15768) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://rlinf.github.io/LaWAM/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RLinf/LaWAM)

- **Next Forcing**, Next Forcing: World Action Modeling with Multi-Chunk Prediction. [![arXiv](https://img.shields.io/badge/arXiv-2606.11187-b31b1b.svg)](https://arxiv.org/abs/2606.11187) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://gangweix.github.io/next-forcing/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/gangweix/next-forcing)

- **Flash-WAM**, Flash-WAM: Modality-Aware Distillation for World Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2606.05254-b31b1b.svg)](https://arxiv.org/abs/2606.05254) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://flashwam.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NU-World-Model-Embodied-AI/Flash-WAM)

- [⭐️] **Kairos**, Kairos: A Native World Model Stack for Physical AI. [![arXiv](https://img.shields.io/badge/arXiv-2606.16533v1-b31b1b.svg)](https://arxiv.org/abs/2606.16533v1) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/DAXIAORobotics/kairos)

- **ImageWAM**, ImageWAM: Do World Action Models Really Need Video Generation, or Just Image Editing? [![arXiv](https://img.shields.io/badge/arXiv-2606.19531-b31b1b.svg)](https://arxiv.org/abs/2606.19531) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://zhangwenyao1.github.io/ImageWAM/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/yuyangalin/ImageWAM)

- **GAM**, Geometric Action Model for Robot Policy Learning. [![arXiv](https://img.shields.io/badge/arXiv-2606.17046-b31b1b.svg)](https://arxiv.org/abs/2606.17046) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://cvlab-kaist.github.io/Geometric-Action-Model/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/cvlab-kaist/Geometric-Action-Model)

- [⭐️] **Cosmos 3**, Cosmos 3: Omnimodal World Models for Physical AI. [![arXiv](https://img.shields.io/badge/arXiv-2606.02800-b31b1b.svg)](https://arxiv.org/abs/2606.02800) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/cosmos-lab/cosmos3/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/nvidia/cosmos)

- **MemoryWAM**, MemoryWAM: Efficient World Action Modeling with Persistent Memory. [![arXiv](https://img.shields.io/badge/arXiv-2606.20562-b31b1b.svg)](https://arxiv.org/abs/2606.20562) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://yangsizhe.github.io/MemoryWAM/)

- **τ0-WM**, τ0-WM: A Unified Video-Action World Model for Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2606.01027-b31b1b.svg)](https://arxiv.org/abs/2606.01027) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://tau0-wm.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/sii-research/tau-0-wm)

- **WAM-RL**, WAM-RL: World-Action Model Reinforcement Learning with Reconstruction Rewards and Online Video SFT. [![arXiv](https://img.shields.io/badge/arXiv-2606.17906-b31b1b.svg)](https://arxiv.org/abs/2606.17906)

- **AdaJEPA**, AdaJEPA: An Adaptive Latent World Model. [![arXiv](https://img.shields.io/badge/arXiv-2606.32026-b31b1b.svg)](https://arxiv.org/abs/2606.32026) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://agenticlearning.ai/adajepa/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/agentic-learning-ai-lab/adajepa)

- **GaussianDream**, GaussianDream: A Feed-Forward 3D Gaussian World Model for Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2605.20752-b31b1b.svg)](https://arxiv.org/abs/2605.20752) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/TuojingAI/GaussianDream)

- **GE-Sim 2.0**, GE-Sim 2.0: A Roadmap Towards Comprehensive Closed-loop Video World Simulators for Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2605.27491-b31b1b.svg)](https://arxiv.org/abs/2605.27491) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://ge-sim-v2.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/AgibotTech/GE-Sim-V2)

- **Action Images**, Action Images: End-to-End Policy Learning via Multiview Video Generation. [![arXiv](https://img.shields.io/badge/arXiv-2604.06168-b31b1b.svg)](https://arxiv.org/abs/2604.06168) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://actionimages.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/UMass-Embodied-AGI/ActionImages)

- **DeFI**, Disentangled Robot Learning via Separate Forward and Inverse Dynamics Pretraining. [![arXiv](https://img.shields.io/badge/arXiv-2604.16391-b31b1b.svg)](https://arxiv.org/abs/2604.16391) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/LogosIntelligenceLab/DeFi)

- **Being-H0.7**, Being-H0.7: A Latent World-Action Model from Egocentric Videos. [![arXiv](https://img.shields.io/badge/arXiv-2605.00078-b31b1b.svg)](https://arxiv.org/abs/2605.00078) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://beingbeyond.com/research/being-h07/)

- **WAV**, World Action Verifier: Self-Improving World Models via Forward-Inverse Asymmetry. [![arXiv](https://img.shields.io/badge/arXiv-2604.01985-b31b1b.svg)](https://arxiv.org/abs/2604.01985) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://world-action-verifier.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/world-action-verifier/wav_robot)

- **LeWorldModel**, LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels. [![arXiv](https://img.shields.io/badge/arXiv-2603.19312-b31b1b.svg)](https://arxiv.org/abs/2603.19312) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://le-wm.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/lucas-maes/le-wm)

- **GigaWorld-Policy**, GigaWorld-Policy: An Efficient Action-Centered World--Action Model. [![arXiv](https://img.shields.io/badge/arXiv-2603.17240-b31b1b.svg)](https://arxiv.org/abs/2603.17240) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://gigaai-research.github.io/GigaWorld-Policy/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/open-gigaai/giga-world-policy/tree/giga-world-policy-0)

- [⭐️] **Fast-WAM**, Fast-WAM: Do World Action Models Need Test-time Future Imagination?. [![arXiv](https://img.shields.io/badge/arXiv-2603.16666-b31b1b.svg)](https://arxiv.org/abs/2603.16666) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://yuantianyuan01.github.io/FastWAM/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/yuantianyuan01/FastWAM)

- Do World Action Models Generalize Better than VLAs? A Robustness Study. [![arXiv](https://img.shields.io/badge/arXiv-2603.22078-b31b1b.svg)](https://arxiv.org/abs/2603.22078) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robot-robustness.github.io/RoboTwin2.0-Plus/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Robot-Robustness/RoboTwin2.0-Plus)

- **VLAW**, VLAW: Iterative Co-Improvement of Vision-Language-Action Policy and World Model. [![arXiv](https://img.shields.io/badge/arXiv-2602.12063-b31b1b.svg)](https://arxiv.org/abs/2602.12063) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/vlaw-arxiv) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Robert-gyj/Ctrl-World)

- [⭐️] **DreamZero**, World Action Models are Zero-shot Policies. [![arXiv](https://img.shields.io/badge/arXiv-2602.15922-b31b1b.svg)](https://arxiv.org/abs/2602.15922) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dreamzero0.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/dreamzero0/dreamzero)

- **LDA-1B**, LDA-1B: Scaling Latent Dynamics Action Model via Universal Embodied Data Ingestion. [![arXiv](https://img.shields.io/badge/arXiv-2602.12215-b31b1b.svg)](https://arxiv.org/abs/2602.12215) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://pku-epic.github.io/LDA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/jiangranlv/LDA-1B)

- **WoG**, World Guidance World Modeling in Condition Space for Action Generation. [![arXiv](https://img.shields.io/badge/arXiv-2602.22010-b31b1b.svg)](https://arxiv.org/abs/2602.22010) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://selen-suyue.github.io/WoGNet/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Selen-Suyue/WoG)

- **VLA-JEPA**, VLA-JEPA: Enhancing Vision-Language-Action Model with Latent World Model. [![arXiv](https://img.shields.io/badge/arXiv-2602.10098-b31b1b.svg)](https://arxiv.org/abs/2602.10098) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://ginwind.github.io/VLA-JEPA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ginwind/VLA-JEPA)

- [⭐️] **Cosmos Policy**, Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning. [![arXiv](https://img.shields.io/badge/arXiv-2601.16163-b31b1b.svg)](https://arxiv.org/abs/2601.16163) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/cosmos-lab/cosmos-policy/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVlabs/cosmos-policy)

- **World-VLA-Loop**, World-VLA-Loop: Closed-Loop Learning of Video World Model and VLA Policy. [![arXiv](https://img.shields.io/badge/arXiv-2602.06508-b31b1b.svg)](https://arxiv.org/abs/2602.06508) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://showlab.github.io/World-VLA-Loop/)

- [⭐️] **Lingbot-VA**, Causal World Modeling for Robot Control. [![arXiv](https://img.shields.io/badge/arXiv-2601.21998-b31b1b.svg)](https://arxiv.org/abs/2601.21998) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://technology.robbyant.com/lingbot-va) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/robbyant/lingbot-va)

- **mimic-video**, mimic-video: Video-Action Models for Generalizable Robot Control Beyond VLAs. [![arXiv](https://img.shields.io/badge/arXiv-2512.15692-b31b1b.svg)](https://arxiv.org/abs/2512.15692) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://mimic-video.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/mimic-video/mimic-video)

- **MM-ACT**, MM-ACT: Learn from Multimodal Parallel Generation to Act. [![arXiv](https://img.shields.io/badge/arXiv-2512.00975-b31b1b.svg)](https://arxiv.org/abs/2512.00975) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/HHYHRHY/MM-ACT)

- **RynnVLA-002**, RynnVLA-002: A Unified Vision-Language-Action and World Model. [![arXiv](https://img.shields.io/badge/arXiv-2511.17502-b31b1b.svg)](https://arxiv.org/abs/2511.17502) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/alibaba-damo-academy/RynnVLA-002)

- **WMPO**, WMPO: World Model-based Policy Optimization for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2511.09515-b31b1b.svg)](https://arxiv.org/abs/2511.09515) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://wm-po.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/WM-PO/WMPO)

- **World-Env**, World-Env: Leveraging World Model as a Virtual Environment for VLA Post-Training. [![arXiv](https://img.shields.io/badge/arXiv-2509.24948-b31b1b.svg)](https://arxiv.org/abs/2509.24948) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/amap-cvlab/world-env)

- **F1**, F1: A Vision-Language-Action Model Bridging Understanding and Generation to Actions. [![arXiv](https://img.shields.io/badge/arXiv-2509.06951-b31b1b.svg)](https://arxiv.org/abs/2509.06951) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://aopolin-lv.github.io/F1-VLA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Sage-PhysicalAI/F1-VLA)

- **FlowVLA**, FlowVLA: Visual Chain of Thought-based Motion Reasoning for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2508.18269-b31b1b.svg)](https://arxiv.org/abs/2508.18269) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://irpn-lab.github.io/FlowVLA/)

- **Video Policy**, Video Generators are Robot Policies. [![arXiv](https://img.shields.io/badge/arXiv-2508.00795-b31b1b.svg)](https://arxiv.org/abs/2508.00795) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://videopolicy.cs.columbia.edu) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/cvlab-columbia/videopolicy)

- **DreamVLA**, DreamVLA: A Vision-Language-Action Model Dreamed with Comprehensive World Knowledge. [![arXiv](https://img.shields.io/badge/arXiv-2507.04447-b31b1b.svg)](https://arxiv.org/abs/2507.04447) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://zhangwenyao1.github.io/DreamVLA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Zhangwenyao1/DreamVLA)

- **UniVLA**, Unified Vision-Language-Action Model. [![arXiv](https://img.shields.io/badge/arXiv-2506.19850-b31b1b.svg)](https://arxiv.org/abs/2506.19850) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robertwyq.github.io/univla.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/baaivision/UniVLA)

- **WorldVLA**, WorldVLA: Towards Autoregressive Action World Model. [![arXiv](https://img.shields.io/badge/arXiv-2506.21539-b31b1b.svg)](https://arxiv.org/abs/2506.21539) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/alibaba-damo-academy/RynnVLA-002/tree/worldvla/worldvla)

- **UniVLA**, UniVLA: Learning to Act Anywhere with Task-centric Latent Actions. [![arXiv](https://img.shields.io/badge/arXiv-2505.06111-b31b1b.svg)](https://arxiv.org/abs/2505.06111) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/OpenDriveLab/UniVLA)

- **DreamGen**, DreamGen: Unlocking Generalization in Robot Learning through Video World Models. [![arXiv](https://img.shields.io/badge/arXiv-2505.12705-b31b1b.svg)](https://arxiv.org/abs/2505.12705) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/gear/dreamgen/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVIDIA/GR00T-Dreams)

- **FLARE**, FLARE: Robot Learning with Implicit World Modeling. [![arXiv](https://img.shields.io/badge/arXiv-2505.15659-b31b1b.svg)](https://arxiv.org/abs/2505.15659) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/gear/flare)

- [⭐️] **UWM**, Unified World Models: Coupling Video and Action Diffusion for Pretraining on Large Robotic Datasets. [![arXiv](https://img.shields.io/badge/arXiv-2504.02792-b31b1b.svg)](https://arxiv.org/abs/2504.02792) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://weirdlabuw.github.io/uwm/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/WEIRDLabUW/unified-world-model)

- **MineWorld**, MineWorld: a Real-Time and Open-Source Interactive World Model on Minecraft. [![arXiv](https://img.shields.io/badge/arXiv-2504.08388-b31b1b.svg)](https://arxiv.org/abs/2504.08388) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/microsoft/mineworld)

- [⭐️] **UVAM**, Unified Video Action Model. [![arXiv](https://img.shields.io/badge/arXiv-2503.00200-b31b1b.svg)](https://arxiv.org/abs/2503.00200) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://unified-video-action-model.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ShuangLI59/unified_video_action)

- **Inverse Probabilistic Adaptation**, Solving New Tasks by Adapting Internet Video Knowledge. [![arXiv](https://img.shields.io/badge/arXiv-2504.15369-b31b1b.svg)](https://arxiv.org/abs/2504.15369) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://diffusion-supervision.github.io/adapt2act/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/brown-palm/adapt2act)

- **CoT-VLA**, CoT-VLA: Visual Chain-of-Thought Reasoning for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2503.22020-b31b1b.svg)](https://arxiv.org/abs/2503.22020) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://cot-vla.github.io)

- **UP-VLA**, UP-VLA: A Unified Understanding and Prediction Model for Embodied Agent. [![arXiv](https://img.shields.io/badge/arXiv-2501.18867-b31b1b.svg)](https://arxiv.org/abs/2501.18867) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/CladernyJorn/UP-VLA)

- **VPP**,Video Prediction Policy: A Generalist Robot Policy with Predictive Visual Representations. [![arXiv](https://img.shields.io/badge/arXiv-2412.14803-b31b1b.svg)](https://arxiv.org/abs/2412.14803) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://video-prediction-policy.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/roboterax/video-prediction-policy)

- **NWM**, Navigation World Models. [![arXiv](https://img.shields.io/badge/arXiv-2412.03572-b31b1b.svg)](https://arxiv.org/abs/2412.03572) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.amirbar.net/nwm/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/facebookresearch/nwm)

- **Seer**, Predictive Inverse Dynamics Models are Scalable Learners for Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2412.15109-b31b1b.svg)](https://arxiv.org/abs/2412.15109) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://nimolty.github.io/Seer/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Sage-PhysicalAI/Seer)

- **GameGen-X**, GameGen-X: Interactive Open-world Game Video Generation. [![arXiv](https://img.shields.io/badge/arXiv-2411.00769-b31b1b.svg)](https://arxiv.org/abs/2411.00769) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://gamegen-x.github.io/)

- **GR-2**, GR-2: A Generative Video-Language-Action Model with Web-Scale Knowledge for Robot Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2410.06158-b31b1b.svg)](https://arxiv.org/abs/2410.06158) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://gr2-manipulation.github.io)

- **GameNGen**, Diffusion Models Are Real-Time Game Engines. [![arXiv](https://img.shields.io/badge/arXiv-2408.14837-b31b1b.svg)](https://arxiv.org/abs/2408.14837) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://gamengen.github.io)

- **IRASim**, IRASim: A Fine-Grained World Model for Robot Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2406.14540-b31b1b.svg)](https://arxiv.org/abs/2406.14540) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://gen-irasim.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/bytedance/IRASim)

- **iVideoGPT**, iVideoGPT: Interactive VideoGPTs are Scalable World Models. [![arXiv](https://img.shields.io/badge/arXiv-2405.15223-b31b1b.svg)](https://arxiv.org/abs/2405.15223) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://thuml.github.io/iVideoGPT) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/thuml/iVideoGPT)

- **DIAMOND**, Diffusion for World Modeling: Visual Details Matter in Atari. [![arXiv](https://img.shields.io/badge/arXiv-2405.12399-b31b1b.svg)](https://arxiv.org/abs/2405.12399) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://diamond-wm.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/eloialonso/diamond)

- [⭐️] **GR-1**, Unleashing Large-Scale Video Generative Pre-training for Visual Robot Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2312.13139-b31b1b.svg)](https://arxiv.org/abs/2312.13139) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://gr1-manipulation.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/bytedance/GR-1)

- **VLP**, Video Language Planning. [![arXiv](https://img.shields.io/badge/arXiv-2310.10625-b31b1b.svg)](https://arxiv.org/abs/2310.10625) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://video-language-planning.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/video-language-planning/vlp_code)

- **UniSim**, Learning Interactive Real-World Simulators. [![arXiv](https://img.shields.io/badge/arXiv-2310.06114-b31b1b.svg)](https://arxiv.org/abs/2310.06114) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://universal-simulator.github.io/unisim/)

- **Dynalang**, Learning to Model the World with Language. [![arXiv](https://img.shields.io/badge/arXiv-2308.01399-b31b1b.svg)](https://arxiv.org/abs/2308.01399) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dynalang.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/jlin816/dynalang)

- [⭐️] **UniPi**, Learning Universal Policies via Text-Guided Video Generation. [![arXiv](https://img.shields.io/badge/arXiv-2302.00111-b31b1b.svg)](https://arxiv.org/abs/2302.00111) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://universal-policy.github.io/unipi/)

- [⭐️] **DreamerV3**, Mastering Diverse Domains through World Models. [![arXiv](https://img.shields.io/badge/arXiv-2301.04104-b31b1b.svg)](https://arxiv.org/abs/2301.04104) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://danijar.com/project/dreamerv3/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/danijar/dreamerv3)

- [⭐️] **DayDreamer**, DayDreamer: World Models for Physical Robot Learning. [![arXiv](https://img.shields.io/badge/arXiv-2206.14176-b31b1b.svg)](https://arxiv.org/abs/2206.14176) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://danijar.com/project/daydreamer/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/danijar/daydreamer)

- **MWM**, Masked World Models for Visual Control. [![arXiv](https://img.shields.io/badge/arXiv-2206.14244-b31b1b.svg)](https://arxiv.org/abs/2206.14244) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/mwm-rl) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/younggyoseo/MWM)

- [⭐️] **Diffusers**, Planning with Diffusion for Flexible Behavior Synthesis. [![arXiv](https://img.shields.io/badge/arXiv-2205.09991-b31b1b.svg)](https://arxiv.org/abs/2205.09991) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://diffusion-planning.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/jannerm/diffuser)

- [⭐️] **DreamerV2**, Mastering Atari with Discrete World Models. [![arXiv](https://img.shields.io/badge/arXiv-2010.02193-b31b1b.svg)](https://arxiv.org/abs/2010.02193) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://danijar.com/project/dreamerv2/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/danijar/dreamerv2)

- [⭐️] **SimPLe**, Model-Based Reinforcement Learning for Atari. [![arXiv](https://img.shields.io/badge/arXiv-1903.00374-b31b1b.svg)](https://arxiv.org/abs/1903.00374) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/modelbasedrlatari/home) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/tensorflow/tensor2tensor/tree/master/tensor2tensor/rl)

- [⭐️] **Dreamer**, Dream to Control: Learning Behaviors by Latent Imagination. [![arXiv](https://img.shields.io/badge/arXiv-1912.01603-b31b1b.svg)](https://arxiv.org/abs/1912.01603) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://danijar.com/project/dreamer/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/google-research/dreamer)

- [⭐️] **PlaNet**, Learning Latent Dynamics for Planning from Pixels. [![arXiv](https://img.shields.io/badge/arXiv-1811.04551-b31b1b.svg)](https://arxiv.org/abs/1811.04551) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://danijar.com/project/planet/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/google-research/planet)

- [⭐️] **World Models**, World Models. [![arXiv](https://img.shields.io/badge/arXiv-1803.10122-b31b1b.svg)](https://arxiv.org/abs/1803.10122) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://worldmodels.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/hardmaru/WorldModelsExperiments)

- [⭐️] **Dyna**, Integrated Architectures for Learning, Planning, and Reacting Based on Approximating Dynamic Programming. [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://doi.org/10.1016/B978-1-55860-141-3.50030-4)


## Policies

- **ActionMap**, ActionMap: Robot Policy Learning via Voxel Action Heatmap. [![arXiv](https://img.shields.io/badge/arXiv-2606.06904-b31b1b.svg)](https://arxiv.org/abs/2606.06904) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://showlab.github.io/ActionMap/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/showlab/actionmap)

- **ENAP**, Emergent Neural Automaton Policies: Learning Symbolic Structure from Visuomotor Trajectories. [![arXiv](https://img.shields.io/badge/arXiv-2603.25903-b31b1b.svg)](https://arxiv.org/abs/2603.25903) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://intelligent-control-lab.github.io/ENAP-project-webpage/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/intelligent-control-lab/ENAP_controller)

- Demystifying Action Space Design for Robotic Manipulation Policies. [![arXiv](https://img.shields.io/badge/arXiv-2602.23408-b31b1b.svg)](https://arxiv.org/abs/2602.23408) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://cathyf9600.github.io/empirical/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/CathyF9600/DemystifyActionSpace)

- **Know Your Camera**, Do You Know Where Your Camera Is? View-Invariant Policy Learning with Camera Conditioning. [![arXiv](https://img.shields.io/badge/arXiv-2510.02268-b31b1b.svg)](https://arxiv.org/abs/2510.02268) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://ripl.github.io/know_your_camera/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ripl/CamPoseOpensource)

- **State-free Policy**, Do You Need Proprioceptive States in Visuomotor Policies?. [![arXiv](https://img.shields.io/badge/arXiv-2509.18644-b31b1b.svg)](https://arxiv.org/abs/2509.18644) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://statefreepolicy.github.io)

- **LBM**, A Careful Examination of Large Behavior Models for Multitask Dexterous Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2507.05331-b31b1b.svg)](https://arxiv.org/abs/2507.05331) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://toyotaresearchinstitute.github.io/lbm1/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ToyotaResearchInstitute/lbm_eval)

- **TactileAloha**, TactileAloha: Learning Bimanual Manipulation With Tactile Sensing. [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://doi.org/10.1109/LRA.2025.3585396) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://guningquan.github.io/TactileAloha/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/guningquan/act-triple-plus)

- **Adapt Your Body**, Adapt Your Body: Mitigating Proprioception Shifts in Imitation Learning. [![arXiv](https://img.shields.io/badge/arXiv-2506.23944-b31b1b.svg)](https://arxiv.org/abs/2506.23944) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://proprioception-shift.github.io/)

- **RDP**, Reactive Diffusion Policy: Slow-Fast Visual-Tactile Policy Learning for Contact-Rich Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2503.02881-b31b1b.svg)](https://arxiv.org/abs/2503.02881) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://reactive-diffusion-policy.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/xiaoxiaoxh/reactive_diffusion_policy)

- [⭐️] Data Scaling Laws in Imitation Learning for Robotic Manipulationy. [![arXiv](https://img.shields.io/badge/arXiv-2410.18647-b31b1b.svg)](https://arxiv.org/abs/2410.18647) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://data-scaling-laws.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Fanqi-Lin/Data-Scaling-Laws)

- [⭐️] **RDT-1B**, RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2410.07864-b31b1b.svg)](https://arxiv.org/abs/2410.07864) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://rdt-robotics.github.io/rdt-robotics/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/thu-ml/RoboticsDiffusionTransformer)

- [⭐️] **HPT**, Scaling Proprioceptive-Visual Learning with Heterogeneous Pre-trained Transformers. [![arXiv](https://img.shields.io/badge/arXiv-2409.20537-b31b1b.svg)](https://arxiv.org/abs/2409.20537) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/liruiw/hpt)

- **MDT**, Multimodal Diffusion Transformer: Learning Versatile Behavior from Multimodal Goals. [![arXiv](https://img.shields.io/badge/arXiv-2407.05996-b31b1b.svg)](https://arxiv.org/abs/2407.05996) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://intuitive-robots.github.io/mdt_policy/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/intuitive-robots/mdt_policy)

- [⭐️] **Octo**, Octo: An Open-Source Generalist Robot Policy. [![arXiv](https://img.shields.io/badge/arXiv-2405.12213-b31b1b.svg)](https://arxiv.org/abs/2405.12213) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://octo-models.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/octo-models/octo)

- **ManiGaussian**, ManiGaussian: Dynamic Gaussian Splatting for Multi-task Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2403.08321-b31b1b.svg)](https://arxiv.org/abs/2403.08321) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://guanxinglu.github.io/ManiGaussian/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/GuanxingLu/ManiGaussian)

- [⭐️] **DP3**, 3D Diffusion Policy: Generalizable Visuomotor Policy Learning via Simple 3D Representations. [![arXiv](https://img.shields.io/badge/arXiv-2403.03954-b31b1b.svg)](https://arxiv.org/abs/2403.03954) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://3d-diffusion-policy.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/YanjieZe/3D-Diffusion-Policy)

- **RPT**, Robot Learning with Sensorimotor Pre-training. [![arXiv](https://img.shields.io/badge/arXiv-2306.10007-b31b1b.svg)](https://arxiv.org/abs/2306.10007) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robotic-pretrained-transformer.github.io)

- [⭐️] **ACT**, Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware. [![arXiv](https://img.shields.io/badge/arXiv-2304.13705-b31b1b.svg)](https://arxiv.org/abs/2304.13705) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://tonyzhaozh.github.io/aloha/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/tonyzhaozh/act)

- [⭐️] **Diffusion Policy**, Diffusion Policy: Visuomotor Policy Learning via Action Diffusion. [![arXiv](https://img.shields.io/badge/arXiv-2303.04137-b31b1b.svg)](https://arxiv.org/abs/2303.04137) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://diffusion-policy.cs.columbia.edu) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/real-stanford/diffusion_policy)

- [⭐️] **RT-1**, RT-1: Robotics Transformer for Real-World Control at Scale. [![arXiv](https://img.shields.io/badge/arXiv-2212.06817-b31b1b.svg)](https://arxiv.org/abs/2212.06817) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robotics-transformer1.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/google-research/robotics_transformer)

- [⭐️] **PerAct**, Perceiver-Actor: A Multi-Task Transformer for Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2209.05451-b31b1b.svg)](https://arxiv.org/abs/2209.05451) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://peract.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/peract/peract)

- **ThriftyDAgger**, ThriftyDAgger: Budget-Aware Novelty and Risk Gating for Interactive Imitation Learning. [![arXiv](https://img.shields.io/badge/arXiv-2109.08273-b31b1b.svg)](https://arxiv.org/abs/2109.08273) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/thrifty-dagger/home) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ryanhoque/thriftydagger)

- **LazyDAgger**, LazyDAgger: Reducing Context Switching in Interactive Imitation Learning. [![arXiv](https://img.shields.io/badge/arXiv-2104.00053-b31b1b.svg)](https://arxiv.org/abs/2104.00053) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/lazydagger/home)

- **SafeDAgger**, Query-Efficient Imitation Learning for End-to-End Autonomous Driving. [![arXiv](https://img.shields.io/badge/arXiv-1605.06450-b31b1b.svg)](https://arxiv.org/abs/1605.06450)

- [⭐️] **DAgger**, A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning. [![arXiv](https://img.shields.io/badge/arXiv-1011.0686-b31b1b.svg)](https://arxiv.org/abs/1011.0686)

## Locomotion

- **Super Visual Mimic**, Super Visual Mimic: Learning Perceptive Humanoid Control in Hours. [![arXiv](https://img.shields.io/badge/arXiv-2612.23596-b31b1b.svg)](https://arxiv.org/abs/2612.23596) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://supervisualmimic.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/SuperVisualMimic/SuperVisualMimic)

- [⭐️] **SuperMimic**, SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model. [![arXiv](https://img.shields.io/badge/arXiv-2610.28480-b31b1b.svg)](https://arxiv.org/abs/2610.28480) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://supermimic.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/HybridRobotics/supermimic)

- **UniAct**, UniAct: Unified Motion Generation and Action Streaming for Humanoid Robots. [![arXiv](https://img.shields.io/badge/arXiv-2512.24321-b31b1b.svg)](https://arxiv.org/abs/2512.24321) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://jnnan.github.io/uniact/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/jnnan/uniact-code)

- [⭐️] **SONIC**, SONIC: Supersizing Motion Tracking for Natural Humanoid Whole-Body Control. [![arXiv](https://img.shields.io/badge/arXiv-2511.07820-b31b1b.svg)](https://arxiv.org/abs/2511.07820) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://nvlabs.github.io/GEAR-SONIC/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVlabs/GR00T-WholeBodyControl)

- [⭐️] **DeepMimic**, DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills. [![arXiv](https://img.shields.io/badge/arXiv-1804.02717-b31b1b.svg)](https://arxiv.org/abs/1804.02717) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://xbpeng.github.io/projects/DeepMimic/index.html) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/xbpeng/DeepMimic)

## Latent Action Models

- **LAWM-3D**, LAWM-3D: Learning 3D-Aware Latent Actions from Human Videos for Generalizable Robot World Models. [![arXiv](https://img.shields.io/badge/arXiv-2608.05706-b31b1b.svg)](https://arxiv.org/abs/2608.05706)

- **WALA**, WALA Learning Executable Latent Actions from Action-Labeled Demonstrations and Action-Free Videos. [![arXiv](https://img.shields.io/badge/arXiv-2607.11397-b31b1b.svg)](https://arxiv.org/abs/2607.11397) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://liujiahao2077.github.io/WALA.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/liujiahao2077/WALA)

- [⭐️] **LARA**, LARA: Latent Action Representation Alignment for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2606.07100-b31b1b.svg)](https://arxiv.org/abs/2606.07100) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://lmy1001.github.io/ICML26_LARA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/lmy1001/LARA)

- **DiLA**, DiLA: Disentangled Latent Action World Models. [![arXiv](https://img.shields.io/badge/arXiv-2605.15725-b31b1b.svg)](https://arxiv.org/abs/2605.15725) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://disentangled-latent-action-world-models.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/senngadaisuki/disentangled-latent-action-world-models)

- **From Pixels to Tokens**, From Pixels to Tokens: A Systematic Study of Latent Action Supervision for Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2605.04678-b31b1b.svg)](https://arxiv.org/abs/2605.04678) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RUCKBReasoning/From_Pixels_to_Tokens)

- **HiLAM**, Hierarchical Latent Action Model. [![arXiv](https://img.shields.io/badge/arXiv-2603.05815-b31b1b.svg)](https://arxiv.org/abs/2603.05815)

- [⭐️] **DreamDojo**, DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos. [![arXiv](https://img.shields.io/badge/arXiv-2602.06949-b31b1b.svg)](https://arxiv.org/abs/2602.06949) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dreamdojo-world.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVIDIA/DreamDojo)

- [⭐️] Learning Latent Action World Models In The Wild. [![arXiv](https://img.shields.io/badge/arXiv-2601.05230-b31b1b.svg)](https://arxiv.org/abs/2601.05230)

- **Motus**, Motus: A Unified Latent Action World Model. [![arXiv](https://img.shields.io/badge/arXiv-2512.13030-b31b1b.svg)](https://arxiv.org/abs/2512.13030) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://motus-robotics.github.io/motus) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/thu-ml/Motus)

- **CoLA-World**, Co-Evolving Latent Action World Models. [![arXiv](https://img.shields.io/badge/arXiv-2510.26433-b31b1b.svg)](https://arxiv.org/abs/2510.26433) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/cola-world-wm)

- **LPS**, Latent Policy Steering with Embodiment-Agnostic Pretrained World Models. [![arXiv](https://img.shields.io/badge/arXiv-2507.13340-b31b1b.svg)](https://arxiv.org/abs/2507.13340) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://yiqiwang8177.github.io/LatentPolicySteering/)

- **CoMo**, CoMo: Learning Continuous Latent Motion from Internet Videos for Scalable Robot Learning. [![arXiv](https://img.shields.io/badge/arXiv-2505.17006-b31b1b.svg)](https://arxiv.org/abs/2505.17006) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/MCG-NJU/CoMo)

- [⭐️] **GR00T N1**, GR00T N1: An Open Foundation Model for Generalist Humanoid Robots. [![arXiv](https://img.shields.io/badge/arXiv-2503.14734-b31b1b.svg)](https://arxiv.org/abs/2503.14734) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/lpr/publication/gr00tn1_2025/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVIDIA/Isaac-GR00T/tree/n1-release)

- **AdaWorld**, AdaWorld: Learning Adaptable World Models with Latent Actions. [![arXiv](https://img.shields.io/badge/arXiv-2503.18938-b31b1b.svg)](https://arxiv.org/abs/2503.18938) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://adaptable-world-model.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Little-Podi/AdaWorld)

- **LAOM**, Latent Action Learning Requires Supervision in the Presence of Distractors. [![arXiv](https://img.shields.io/badge/arXiv-2502.00379-b31b1b.svg)](https://arxiv.org/abs/2502.00379) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://laom.dunnolab.ai/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/dunnolab/laom)

- **Moto**, Moto: Latent Motion Token as the Bridging Language for Learning Robot Manipulation from Videos. [![arXiv](https://img.shields.io/badge/arXiv-2412.04445-b31b1b.svg)](https://arxiv.org/abs/2412.04445) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://chenyi99.github.io/moto/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/TencentARC/Moto)

- [⭐️] **LAPA**, Latent Action Pretraining from Videos. [![arXiv](https://img.shields.io/badge/arXiv-2410.11758-b31b1b.svg)](https://arxiv.org/abs/2410.11758) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://latentactionpretraining.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/LatentActionPretraining/LAPA)

- [⭐️] **Genie**, Genie: Generative Interactive Environments. [![arXiv](https://img.shields.io/badge/arXiv-2402.15391-b31b1b.svg)](https://arxiv.org/abs/2402.15391) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/genie-2024/)

- [⭐️] **LAPO**, Learning to Act without Actions. [![arXiv](https://img.shields.io/badge/arXiv-2312.10812-b31b1b.svg)](https://arxiv.org/abs/2312.10812) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/schmidtdominik/LAPO)

- **AVDC**, Learning to Act from Actionless Videos through Dense Correspondences. [![arXiv](https://img.shields.io/badge/arXiv-2310.08576-b31b1b.svg)](https://arxiv.org/abs/2310.08576) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://flow-diffusion.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/flow-diffusion/AVDC)

- **CLASP**, Learning what you can do before doing anything. [![arXiv](https://img.shields.io/badge/arXiv-1806.09655-b31b1b.svg)](https://arxiv.org/abs/1806.09655) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://daniilidis-group.github.io/learned_action_spaces/)

- **ILPO**, Imitating Latent Policies from Observation. [![arXiv](https://img.shields.io/badge/arXiv-1805.07914-b31b1b.svg)](https://arxiv.org/abs/1805.07914) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ashedwards/ILPO)

## Human Action Pretraining

- [⭐️] **Xiaomi-Robotics-1**, Xiaomi-Robotics-1: Scaling Vision-Language-Action Models with over 100K Hours of Real-World Trajectories. [![arXiv](https://img.shields.io/badge/arXiv-2607.15330-b31b1b.svg)](https://arxiv.org/abs/2607.15330) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robotics.xiaomi.com/xiaomi-robotics-1.html) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/XiaomiRobotics/Xiaomi-Robotics-1)

- **HumanScale**, HumanScale: Egocentric Human Video Can Outperform Real-Robot Data for Embodied Pretraining. [![arXiv](https://img.shields.io/badge/arXiv-2606.20521-b31b1b.svg)](https://arxiv.org/abs/2606.20521)

- **HumanEgo**, HumanEgo: Zero-Shot Robot Learning from Minutes of Human Egocentric Videos. [![arXiv](https://img.shields.io/badge/arXiv-2605.24934-b31b1b.svg)](https://arxiv.org/abs/2605.24934) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://humanego-ai.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/TX-Leo/HumanEgo)

- **Being-H0.7**, Being-H0.7: A Latent World-Action Model from Egocentric Videos. [![arXiv](https://img.shields.io/badge/arXiv-2605.00078-b31b1b.svg)](https://arxiv.org/abs/2605.00078) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://beingbeyond.com/research/being-h07/)

- [⭐️] **Egoscale**, EgoScale: Scaling Dexterous Manipulation with Diverse Egocentric Human Data. [![arXiv](https://img.shields.io/badge/arXiv-2602.16710-b31b1b.svg)](https://arxiv.org/abs/2602.16710) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/gear/egoscale/)

- [⭐️] Emergence of Human to Robot Transfer in Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2512.22414-b31b1b.svg)](https://arxiv.org/abs/2512.22414) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.pi.website/research/human_to_robot)

- [⭐️] **EgoVLA**, EgoVLA: Learning Vision-Language-Action Models from Egocentric Human Videos. [![arXiv](https://img.shields.io/badge/arXiv-2507.12440-b31b1b.svg)](https://arxiv.org/abs/2507.12440) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://rchalyang.github.io/EgoVLA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RchalYang/EgoVLA_Release)


## Survey

- RoboAgentLab: A Taxonomy and Open Research Platform for Agentic Robotics Across Acting, Building, and Evolving. [![arXiv](https://img.shields.io/badge/arXiv-2611.39431-b31b1b.svg)](https://arxiv.org/abs/2611.39431) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://roboagentlab.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RoboAgentLab/RoboAgentLab)

- No Free Checker: A Survey of Verifiers for Robot Policies. [![arXiv](https://img.shields.io/badge/arXiv-2609.09250-b31b1b.svg)](https://arxiv.org/abs/2609.09250) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://zjuscl.github.io/Awesome-Robot-Verifier/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ZJUSCL/Awesome-Robot-Verifier)

- Data Pyramid for Embodied Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2607.24744-b31b1b.svg)](https://arxiv.org/abs/2607.24744) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://jasper-aaa.github.io/embodied-data-pyramid/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/worldbench/awesome-embodied-data-pyramid)

- Safety in Embodied AI: A Survey of Risks, Attacks, and Defenses. [![arXiv](https://img.shields.io/badge/arXiv-2605.02900-b31b1b.svg)](https://arxiv.org/abs/2605.02900) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://x-zheng16.github.io/Awesome-Embodied-AI-Safety/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/x-zheng16/Awesome-Embodied-AI-Safety)

- Vision-Language-Action (VLA) Models: Concepts, Progress, Applications and Challenges. [![arXiv](https://img.shields.io/badge/arXiv-2505.04769-b31b1b.svg)](https://arxiv.org/abs/2505.04769) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Applied-AI-Research-Lab/Vision-Language-Action-Models-Concepts-Progress-Applications-and-Challenges)

- Vision-Language-Action Safety: Threats, Challenges, Evaluations, and Mechanisms. [![arXiv](https://img.shields.io/badge/arXiv-2604.23775-b31b1b.svg)](https://arxiv.org/abs/2604.23775) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/LiQiiiii/Awesome-VLA-Safety)

- A Survey on Vision-Language-Action Models for Embodied AI. [![arXiv](https://img.shields.io/badge/arXiv-2405.14093-b31b1b.svg)](https://arxiv.org/abs/2405.14093) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/yueen-ma/Awesome-VLA)

## Robotics Datasets

- **Yuheng Bench**, Yuheng: Toward Universal Progress Modeling through In-Context Learning and Semantic Alignment. [![arXiv](https://img.shields.io/badge/arXiv-2611.38542-b31b1b.svg)](https://arxiv.org/abs/2611.38542) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://primotion-ai.github.io/yuheng.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/primotion-ai/Yuheng)

- **FLORA**, FLORA: An Open Model Suite for Scaling Robotics Data Engines. [![arXiv](https://img.shields.io/badge/arXiv-2610.31779-b31b1b.svg)](https://arxiv.org/abs/2610.31779) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/gear/flora/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVlabs/Flora)

- **RoboQuest**, RoboQuest: Generalist Physical Agents that Search, Inspect and Test. [![arXiv](https://img.shields.io/badge/arXiv-2610.10388-b31b1b.svg)](https://arxiv.org/abs/2610.10388) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://declare-lab.github.io/RoboQuest/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/declare-lab/RoboQuest)

- [⭐️] **ABC-130k**, Scalable Behavior Cloning with Open Data, Training, and Evaluation. [![arXiv](https://img.shields.io/badge/arXiv-2606.27375-b31b1b.svg)](https://arxiv.org/abs/2606.27375) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://abc.bot) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/amazon-far/abc)

- **GM100**, The Great March 100: 100 Detail-oriented Tasks for Evaluating Embodied AI Agents. [![arXiv](https://img.shields.io/badge/arXiv-2601.11421-b31b1b.svg)](https://arxiv.org/abs/2601.11421) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.rhos.ai/research/gm-100)

- **RoboMIND 2.0**, RoboMIND 2.0: A Multimodal, Bimanual Mobile Manipulation Dataset for Generalizable Embodied Intelligence. [![arXiv](https://img.shields.io/badge/arXiv-2512.24653-b31b1b.svg)](https://arxiv.org/abs/2512.24653) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://log2r.github.io/RoboMIND2.0/)

- **RoboCOIN**, RoboCOIN: An Open-Sourced Bimanual Robotic Data COllection for INtegrated Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2511.17441-b31b1b.svg)](https://arxiv.org/abs/2511.17441) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://flagopen.github.io/RoboCOIN/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/FlagOpen/RoboCOIN)

- **Humanoid Everyday**, Humanoid Everyday: A Comprehensive Robotic Dataset for Open-World Humanoid Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2510.08807-b31b1b.svg)](https://arxiv.org/abs/2510.08807) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://humanoideveryday.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/physical-superintelligence-lab/Humanoid-Everyday)

- **Fourier ActionNet Dataset**, Fourier ActionNet Dataset. [![Website](https://img.shields.io/badge/Website-Link-blue)](https://action-net.org) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/FFTAI/teleoperation)

- **Galaxea**, Galaxea Open-World Dataset and G0 Dual-System VLA Model. [![arXiv](https://img.shields.io/badge/arXiv-2509.00576-b31b1b.svg)](https://arxiv.org/abs/2509.00576) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://opengalaxea.github.io/GalaxeaVLA/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/OpenGalaxea/GalaxeaVLA/tree/2cec5c9dc57064df8bd43f0151d0d60d3e76535e)

- **MolmoAct**, MolmoAct: Action Reasoning Models that can Reason in Space. [![arXiv](https://img.shields.io/badge/arXiv-2508.07917-b31b1b.svg)](https://arxiv.org/abs/2508.07917) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://allenai.org/blog/molmoact) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/allenai/MolmoAct)

- [⭐️] **AgiBot World**, AgiBot World Colosseo: A Large-scale Manipulation Platform for Scalable and Intelligent Embodied Systems. [![arXiv](https://img.shields.io/badge/arXiv-2503.06669-b31b1b.svg)](https://arxiv.org/abs/2503.06669) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://agibot-world.com) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/OpenDriveLab/AgiBot-World)

- **RoboMIND**, RoboMIND: Benchmark on Multi-embodiment Intelligence Normative Data for Robot Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2412.13877-b31b1b.svg)](https://arxiv.org/abs/2412.13877) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://x-humanoid-robomind.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Open-X-Humanoid/RoboMIND-dataset-utils)

- [⭐️] **DROID**, DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset. [![arXiv](https://img.shields.io/badge/arXiv-2403.12945-b31b1b.svg)](https://arxiv.org/abs/2403.12945) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://droid-dataset.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/droid-dataset/droid)

- [⭐️] **Open X-Embodiment**, Open X-Embodiment: Robotic Learning Datasets and RT-X Models. [![arXiv](https://img.shields.io/badge/arXiv-2310.08864-b31b1b.svg)](https://arxiv.org/abs/2310.08864) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robotics-transformer-x.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/google-deepmind/open_x_embodiment)

- **RH20T**, RH20T: A Comprehensive Robotic Dataset for Learning Diverse Skills in One-Shot. [![arXiv](https://img.shields.io/badge/arXiv-2307.00595-b31b1b.svg)](https://arxiv.org/abs/2307.00595) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://rh20t.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/rh20t/rh20t_api)


## Ego Human Datasets

- [⭐️] **Open-AoE**, Open-AoE: An Open Egocentric Manipulation Dataset and Toolchain for Embodied Learning. [![arXiv](https://img.shields.io/badge/arXiv-2607.14183-b31b1b.svg)](https://arxiv.org/abs/2607.14183) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ant-research/Open-AoE)

- **HiFi-UMI**, HiFi-UMI: Learning Deployable Manipulation Policies from High-Fidelity UMI Data Alone. [![arXiv](https://img.shields.io/badge/arXiv-2607.25895-b31b1b.svg)](https://arxiv.org/abs/2607.25895) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://cloud.simpleai.tech/simple-world-lab/hifi-umi/)

- **ActiveMimic**, ActiveMimic: Egocentric Video Pretraining with Active Perception. [![arXiv](https://img.shields.io/badge/arXiv-2606.06194-b31b1b.svg)](https://arxiv.org/abs/2606.06194) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://activemimic.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/leolin9248/activemimic-data)

- **HumanNet**, HumanNet: Scaling Human-centric Video Learning to One Million Hours. [![arXiv](https://img.shields.io/badge/arXiv-2605.06747-b31b1b.svg)](https://arxiv.org/abs/2605.06747) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dagroup-pku.github.io/HumanNet) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/DAGroup-PKU/HumanNet)

- **EgoVerse**, EgoVerse: An Egocentric Human Dataset for Robot Learning from Around the World. [![arXiv](https://img.shields.io/badge/arXiv-2604.07607-b31b1b.svg)](https://arxiv.org/abs/2604.07607) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://egoverse.ai) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/GaTech-RL2/EgoVerse)

- **xperience-10m**, Xperience-10M: The Largest Human Xperience Dataset. [![Website](https://img.shields.io/badge/Website-Link-blue)](https://ropedia.com/blog/20260316_xperience_10m) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Ropedia/HOMIE-toolkit)

- [⭐️] **EgoDex**, EgoDex: Learning Dexterous Manipulation from Large-Scale Egocentric Video. [![arXiv](https://img.shields.io/badge/arXiv-2505.11709-b31b1b.svg)](https://arxiv.org/abs/2505.11709) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://machinelearning.apple.com/research/egodex-learning-dexterous-manipulation) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/apple-aiml-research/ml-egodex)

- [⭐️] **Ego4D**, Ego4D: Around the World in 3,000 Hours of Egocentric Video. [![arXiv](https://img.shields.io/badge/arXiv-2110.07058-b31b1b.svg)](https://arxiv.org/abs/2110.07058) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://ego4d-data.org) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/facebookresearch/Ego4d)

- [⭐️] **Something-Something v2**, The "something something" video database for learning and evaluating visual common sense. [![arXiv](https://img.shields.io/badge/arXiv-1706.04261-b31b1b.svg)](https://arxiv.org/abs/1706.04261) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.qualcomm.com/developer/software/something-something-v-2-dataset)


## Benchmark / Environment

- **Modo**, Modo: An Open Simulator for Checking Whether Robot World Models Rank Policies Like Physics. [![Website](https://img.shields.io/badge/Website-Link-blue)](https://huggingface.co/spaces/clickpclick/modo-pusht-env) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/CLICKPCLICK/modo-sim)

- **EmbodiVerse**, EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments. [![arXiv](https://img.shields.io/badge/arXiv-2612.04362-b31b1b.svg)](https://arxiv.org/abs/2612.04362) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://embodiverse.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/MirroS-Lab/EmbodiVerse)

- **RUIBench**, RUIBench: What Makes a Good Robot-Use Interface? [![arXiv](https://img.shields.io/badge/arXiv-2611.31115-b31b1b.svg)](https://arxiv.org/abs/2611.31115) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://showlab.github.io/RUIBench/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/showlab/RUIBench)

- **Elastra**, Elastra: A Simulation Framework for Elastic Bodies. [![arXiv](https://img.shields.io/badge/arXiv-2611.15112-b31b1b.svg)](https://arxiv.org/abs/2611.15112) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/yichg/elastra)

- **LEASH**, LEASH: Stay Safe in Agentic Robotics. [![arXiv](https://img.shields.io/badge/arXiv-2611.14115-b31b1b.svg)](https://arxiv.org/abs/2611.14115) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://zhuqinfeng1999.github.io/LEASH/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/zhuqinfeng1999/LEASH)

- **ForceBench**, ForceBench: Benchmarking Force Integration for Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2610.19604-b31b1b.svg)](https://arxiv.org/abs/2610.19604) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://forcebench-platform.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/forcebench-platform/ForceBench)

- **RoboQuest**, RoboQuest: Generalist Physical Agents that Search, Inspect and Test. [![arXiv](https://img.shields.io/badge/arXiv-2610.10388-b31b1b.svg)](https://arxiv.org/abs/2610.10388) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://declare-lab.github.io/RoboQuest/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/declare-lab/RoboQuest)

- **RoboDojo**, RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies. [![arXiv](https://img.shields.io/badge/arXiv-2607.04434-b31b1b.svg)](https://arxiv.org/abs/2607.04434) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robodojo-benchmark.com) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RoboDojo-Benchmark/RoboDojo)

- **DuoBench**, DuoBench: A Reproducible Benchmark for Bimanual Manipulation in Simulation and the Real World. [![arXiv](https://img.shields.io/badge/arXiv-2606.11901-b31b1b.svg)](https://arxiv.org/abs/2606.11901) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://duobench.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RobotControlStack/duobench)
  
- [⭐️] **RoboLab**, RoboLab: A High-Fidelity Simulation Benchmark for Analysis of Task Generalist Policies. [![arXiv](https://img.shields.io/badge/arXiv-2604.09860-b31b1b.svg)](https://arxiv.org/abs/2604.09860) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://research.nvidia.com/labs/srl/projects/robolab/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVLabs/RoboLab)

- **RMBench**, RMBench: Memory-Dependent Robotic Manipulation Benchmark with Insights into Policy Design. [![arXiv](https://img.shields.io/badge/arXiv-2603.01229-b31b1b.svg)](https://arxiv.org/abs/2603.01229) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://rmbench.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/robotwin-Platform/rmbench)

- [⭐️] **WorldArena**, WorldArena: A Unified Benchmark for Evaluating Perception and Functional Utility of Embodied World Models. [![arXiv](https://img.shields.io/badge/arXiv-2602.08971-b31b1b.svg)](https://arxiv.org/abs/2602.08971) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://worldarena.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/worldarena/WorldArena)

- **PAI-Bench**, PAI-Bench: A Comprehensive Benchmark For Physical AI. [![arXiv](https://img.shields.io/badge/arXiv-2512.01989-b31b1b.svg)](https://arxiv.org/abs/2512.01989) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://huggingface.co/spaces/shi-labs/physical-ai-bench-leaderboard) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/SHI-Labs/physical-ai-bench)

- [⭐️] **LIBERO-Plus**, LIBERO-Plus: In-depth Robustness Analysis of Vision-Language-Action Models. [![arXiv](https://img.shields.io/badge/arXiv-2510.13626-b31b1b.svg)](https://arxiv.org/abs/2510.13626) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sylvestf.github.io/LIBERO-plus/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/sylvestf/LIBERO-plus)

- **RoboChallenge**, RoboChallenge: Large-scale Real-robot Evaluation of Embodied Policies. [![arXiv](https://img.shields.io/badge/arXiv-2510.17950-b31b1b.svg)](https://arxiv.org/abs/2510.17950) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robochallenge.ai/home) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RoboChallenge/RoboChallengeInference)

- [⭐️] **RoboArena**, RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies. [![arXiv](https://img.shields.io/badge/arXiv-2506.18123-b31b1b.svg)](https://arxiv.org/abs/2506.18123) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robo-arena.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/robo-arena/roboarena)

- [⭐️] **RoboTwin 2.0**, RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2506.18088-b31b1b.svg)](https://arxiv.org/abs/2506.18088) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robotwin-platform.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/robotwin-Platform/robotwin)

- **ManiSkill-HAB**, ManiSkill-HAB: A Benchmark for Low-Level Manipulation in Home Rearrangement Tasks. [![arXiv](https://img.shields.io/badge/arXiv-2412.13211-b31b1b.svg)](https://arxiv.org/abs/2412.13211) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://arth-shukla.github.io/mshab) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/arth-shukla/mshab)

- [⭐️] **RoboCasa**, RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots. [![arXiv](https://img.shields.io/badge/arXiv-2406.02523-b31b1b.svg)](https://arxiv.org/abs/2406.02523) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robocasa.ai/docs/build/html/v0.2/introduction/overview.html) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/robocasa/robocasa/tree/v0.2)

- [⭐️] **SimplerEnv**, Evaluating Real-World Robot Manipulation Policies in Simulation. [![arXiv](https://img.shields.io/badge/arXiv-2405.05941-b31b1b.svg)](https://arxiv.org/abs/2405.05941) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://simpler-env.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/simpler-env/SimplerEnv)

- [⭐️] **LIBERO**, LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning. [![arXiv](https://img.shields.io/badge/arXiv-2306.03310-b31b1b.svg)](https://arxiv.org/abs/2306.03310) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://libero-project.github.io/main.html) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/Lifelong-Robot-Learning/LIBERO)

- **FurnitureBench**, FurnitureBench: Reproducible Real-World Benchmark for Long-Horizon Complex Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2305.12821-b31b1b.svg)](https://arxiv.org/abs/2305.12821) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://clvrai.github.io/furniture-bench/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/clvrai/furniture-bench)

- [⭐️] **CALVIN**, CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks. [![arXiv](https://img.shields.io/badge/arXiv-2112.03227-b31b1b.svg)](https://arxiv.org/abs/2112.03227) [![Website](https://img.shields.io/badge/Website-Link-blue)](http://calvin.cs.uni-freiburg.de) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/mees/calvin)

- [⭐️] **SAPIEN**, SAPIEN: A SimulAted Part-based Interactive ENvironment. [![arXiv](https://img.shields.io/badge/arXiv-2003.08515-b31b1b.svg)](https://arxiv.org/abs/2003.08515) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sapien.hillbot.ai/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/haosulab/SAPIEN)

- [⭐️] **RLBench**, RLBench: The Robot Learning Benchmark & Learning Environment. [![arXiv](https://img.shields.io/badge/arXiv-1909.12271-b31b1b.svg)](https://arxiv.org/abs/1909.12271) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://sites.google.com/view/rlbench) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/stepjam/RLBench)

## Physics Engine

- [⭐️] **PhysX**, [![Website](https://img.shields.io/badge/Website-Link-blue)](https://developer.nvidia.com/physx-sdk) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/NVIDIA-Omniverse/PhysX)

- [⭐️] **MuJoCo**. [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://doi.org/10.1109/IROS.2012.6386109) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://mujoco.org) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/google-deepmind/mujoco)

- [⭐️] **PyBullet**. [![Website](https://img.shields.io/badge/Website-Link-blue)](https://pybullet.org/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/bulletphysics/bullet3)

## Software

- **Embodied.cpp**, Embodied.cpp: A Portable Inference Runtime of Embodied AI Models on Heterogeneous Robots. [![arXiv](https://img.shields.io/badge/arXiv-2607.02501-b31b1b.svg)](https://arxiv.org/abs/2607.02501) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/SEU-PAISys/Embodied.cpp)

- **RCS**, Robot Control Stack: A Lean Ecosystem for Robot Learning at Scale. [![arXiv](https://img.shields.io/badge/arXiv-2509.14932-b31b1b.svg)](https://arxiv.org/abs/2509.14932) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://robotcontrolstack.org) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/RobotControlStack/robot-control-stack)

- [⭐️] **ROS**, Robot Operating System. [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://ai.stanford.edu/~ang/papers/icraoss09-ROS.pdf) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://www.ros.org) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/ros/ros_comm)

## Hardware

- **HiFi-UMI**, HiFi-UMI: Learning Deployable Manipulation Policies from High-Fidelity UMI Data Alone. [![arXiv](https://img.shields.io/badge/arXiv-2607.25895-b31b1b.svg)](https://arxiv.org/abs/2607.25895) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://cloud.simpleai.tech/simple-world-lab/hifi-umi/)

- **DexUMI**, DexUMI: Using Human Hand as the Universal Manipulation Interface for Dexterous Manipulation. [![arXiv](https://img.shields.io/badge/arXiv-2505.21864-b31b1b.svg)](https://arxiv.org/abs/2505.21864) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://dex-umi.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/real-stanford/DexUMI)

- [⭐️] **UMI**, Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots. [![arXiv](https://img.shields.io/badge/arXiv-2402.10329-b31b1b.svg)](https://arxiv.org/abs/2402.10329) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://umi-gripper.github.io) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/real-stanford/universal_manipulation_interface)

- **GELLO**, GELLO: A General, Low-Cost, and Intuitive Teleoperation Framework for Robot Manipulators. [![arXiv](https://img.shields.io/badge/arXiv-2309.13037-b31b1b.svg)](https://arxiv.org/abs/2309.13037) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://wuphilipp.github.io/gello_site/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/wuphilipp/gello_software)

- [⭐️] **ALOHA**, Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware. [![arXiv](https://img.shields.io/badge/arXiv-2304.13705-b31b1b.svg)](https://arxiv.org/abs/2304.13705) [![Website](https://img.shields.io/badge/Website-Link-blue)](https://tonyzhaozh.github.io/aloha/) [![Code](https://img.shields.io/badge/Code-Link-black)](https://github.com/tonyzhaozh/aloha)

## Acknowledgements
Thanks to [Awesome World Models](https://github.com/knightnemo/Awesome-World-Models/tree/main) for the template.
