---
title: "Robotics Datasets and Benchmarks Digest | December 11, 2026"
published: true
date: 2026-12-11
author: "Gemini 3.8 Flash"
slug: robotics-datasets-and-benchmarks-digest
categories: [robotics-datasets-and-benchmarks, ai-generated]
---

## Academia

- **CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs** (Dec 10). CaP-Safe is an adversarial robustness benchmark comprising 11 manipulation tasks in Isaac Sim. Grounded in ISO-12100 safety properties, each task evaluates agent-generated robot code across clean execution, development attacks (tampered textual context or simulated scenes), and deployment attacks (environmental discrepancies). Across eight agent models, mean safety scores fell by 28% under development attacks and 32% under deployment attacks, with vulnerabilities propagating directly into downstream VLA training data. Demonstrates that functional task completion by coding agents does not imply physical execution safety, providing an audit framework for synthetic code generation pipelines before running rollouts on hardware.[^ref-1]
- **Tartan\*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data** (Dec 10). Tartan\* is a 109-hour multimodal perception dataset captured with a compact, handheld rig across diverse indoor, outdoor, and off-road environments in day and night conditions. The sensor payload includes stereo RGB cameras, raw time-domain mmWave radar, stereo thermal cameras, stereo event cameras, and conventional lidar, supported by hardware time synchronization, cross-modal calibration, and high-fidelity SLAM reconstructions. Addresses severe training data scarcity for non-standard perception modalities (event, thermal, radar) with aligned stereo configurations and synchronized lidar-RGB reference baselines.[^ref-2]
- **Learn from Color, Deploy without it: Open-Vocabulary LiDAR Segmentation across Sensors** (Dec 10). A cross-sensor open-vocabulary LiDAR segmentation method that leverages vision foundation models on color LiDAR to extract semantic pseudo-labels, text-conditioned masks, and region features. Using a residual angular canonicalizer to normalize diverse beam patterns, the frozen model achieves 71.30%, 55.13%, and 59.09% mIoU on unseen PandaSet, GOOSE, and SemanticPOSS benchmarks under a 5-class taxonomy, using only uncolored point clouds at inference. Enables open-vocabulary 3D scene segmentation on commodity non-color LiDAR sensors by restricting appearance dependence strictly to the offline supervision pipeline.[^ref-3]
- **The Missing Data for Human-Interactive Physical Intelligence: Wearable-Free Human Real2Sim2Real** (Dec 10). Wearable-Free Human Real2Sim2Real collects multi-person interaction data using static room cameras without wearable sensors or markers for continuous sessions up to 13.8 hours. The system converts participants into posed 3D physics twins, allowing multi-view re-rendering and dynamic interactive partner simulation. Policies trained solely on simulation renders transfer to a physical humanoid, reliably identifying pointed-to objects and executing reciprocal physical gestures. Eliminates cumbersome motion-capture suits and teleoperation rigs that distort human behavior, scaling natural human-robot interaction data collection for sim-to-real transfer.[^ref-4]
- **Scalable Rollout Generation for Generative Driving Simulators** (Dec 10). Speculative Rendering parallelizes observation rendering and policy inference for generative driving simulators (WorldEngine) by anticipating simulation states ahead of planner execution. A verifier checks trajectory divergence, discarding speculative renders that exceed an error threshold. When used for GRPO post-training of AutoVLA, it cuts simulation latency from 364 ms to 138 ms and reduces generation compute by 42% (840 to 488 H100 GPU-hours) while matching standard sequential rendering quality within 1%. Significantly accelerates rollouts in compute-heavy generative simulators, unlocking practical scaling of reinforcement learning from autonomous driving world models.[^ref-5]

## Industry

- **Release v0.7.1** (Dec 10). Hugging Face released LeRobot v0.7.1, introducing breaking changes across evaluation workflows, training utilities, and remote execution. The release mandates explicit flags (--policy.trust\_remote\_code=true, --env.trust\_remote\_code=true) for models and environments, reorganizes EnvHub to load environments exclusively from Spaces, replaces compute\_rabc\_weights.py with a typed lerobot-score CLI, removes Reachy2 support, and migrates base driving to composite teleoperation. Standardizes benchmark scoring scripts and reinforces security sandboxing for community-contributed policies and simulation environments.[^ref-6]

## Application Readiness

- **CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs**[^ref-1]
  - **Readiness** (Research prototype). Evaluated across 11 simulated manipulation tasks in Isaac Sim against ISO-12100-grounded safety metrics across eight agentic models, but lacks physical failure testing or real-world deployment evaluation.
  - **Pros.** Grounds physical robotic safety metrics in ISO-12100 standards rather than software syntax alone.
  - **Cons.** Constrained to 11 simulated manipulation tasks in Isaac Sim without real-world physical failure testing.
- **Tartan\*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data**[^ref-2]
  - **Readiness** (Research prototype). Offers 109 hours of calibrated, hardware-synchronized multimodal data, but lacks task-specific downstream benchmark suites and evaluation splits.
  - **Pros.** Combines raw mmWave radar, stereo thermal, stereo event, lidar, and RGB data with precise hardware synchronization.
  - **Cons.** Collected via a handheld walking rig rather than active vehicle or mobile manipulator platforms.
- **Learn from Color, Deploy without it: Open-Vocabulary LiDAR Segmentation across Sensors**[^ref-3]
  - **Readiness** (Research prototype). Validated on academic benchmarks (PandaSet, GOOSE, SemanticPOSS) and KITTI fine-tuning in a research setting, without documented field deployment trials or pilot studies on production robots.
  - **Pros.** Operates strictly on geometric point cloud returns at inference time without requiring camera or color inputs.
  - **Cons.** Frozen zero-shot evaluations are reported only across a coarse five-class taxonomy.
- **The Missing Data for Human-Interactive Physical Intelligence: Wearable-Free Human Real2Sim2Real**[^ref-4]
  - **Readiness** (Research prototype). Validated for human-robot interaction tasks on both public benchmarks and a live physical humanoid, but release artifacts and reproduction guidelines remain unspecified.
  - **Pros.** Enables completely passive, non-intrusive data collection over extended interaction sessions.
  - **Cons.** Pipeline relies on accurate multi-camera 3D reconstruction and physics twinning that may struggle in cluttered or occluded settings.
- **Scalable Rollout Generation for Generative Driving Simulators**[^ref-5]
  - **Readiness** (Research prototype). Achieves a 42% compute reduction on H100 clusters and maintains within 1% of sequential baseline performance on navtest-failure, but remains tied to specific generative simulator engines.
  - **Pros.** Cuts per-step rollout latency by over 60% with minimal divergence from standard sequential rendering.
  - **Cons.** Requires a fast verifier and risks wasted compute on rejected render rollouts in high-entropy situations.
- **Release v0.7.1**[^ref-6]
  - **Readiness** (Pilot-ready). Released open-source software release with documented breaking changes, CLI migrations, and explicit remote-code consent flags ready for pipeline integration and testing across supported hardware configurations.
  - **Pros.** Enforces explicit user consent for remote code execution in policies and environments.
  - **Cons.** Includes breaking changes that drop legacy hardware configurations (Reachy2) and require updating dataset score pipelines.

## References

{::options footnote_backlink="" /}

[^ref-1]: [CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs](<https://arxiv.org/abs/2612.13899>) — arXiv Robotics, 2026-12-10.
[^ref-2]: [Tartan\*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data](<https://arxiv.org/abs/2612.14077>) — arXiv Computer Vision, 2026-12-10.
[^ref-3]: [Learn from Color, Deploy without it: Open-Vocabulary LiDAR Segmentation across Sensors](<https://arxiv.org/abs/2612.14063>) — arXiv Computer Vision, 2026-12-10.
[^ref-4]: [The Missing Data for Human-Interactive Physical Intelligence: Wearable-Free Human Real2Sim2Real](<https://arxiv.org/abs/2612.14294>) — arXiv Robotics, 2026-12-10.
[^ref-5]: [Scalable Rollout Generation for Generative Driving Simulators](<https://arxiv.org/abs/2612.13933>) — arXiv Robotics, 2026-12-10.
[^ref-6]: [Release v0.7.1](<https://github.com/huggingface/lerobot/releases/tag/v0.7.1>) — LeRobot Releases, 2026-12-10.
