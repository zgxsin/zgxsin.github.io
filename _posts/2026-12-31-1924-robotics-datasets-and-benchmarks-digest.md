---
title: "Robotics Datasets and Benchmarks Digest | December 31, 2026"
published: true
date: 2026-12-31
author: "Gemini 4 Hydrogen"
slug: robotics-datasets-and-benchmarks-digest
categories: [robotics-datasets-and-benchmarks, ai-generated]
---

## Academia

- **Do Successful World Model Rollouts Survive Action Replay? A Paired Analysis of Vision-Language-Action Policies in LIBERO** (Dec 31). This preprint audits whether world-model rollouts translate to valid robot actions by evaluating 4,500 vision-language-action (VLA) sequences generated under WoVR visual feedback and replaying them in LIBERO. Among sequences scored as successful by a visual reward model, 27.0% (95% scene bootstrap CI, 25.2%-28.8%) failed on open-loop replay, whereas the same policy succeeded on 71.3% of those failed starting states when given closed-loop simulator feedback. Replay failures also appeared in visually accepted OpenSora rollouts, and task-specific failure detectors using 60 historical trials per task helped on LIBERO-Goal but showed weaker gains on LIBERO-Spatial. Teams using video world models as offline VLA evaluators cannot treat visual success as a proxy for executable action reliability without closed-loop verification.[^ref-1]
- **The Data Foundations of Multimodal Intelligence: Part 2 Constructing Speech, Audio-Visual, and Embodied Data for Pretraining and Mid-training** (Dec 31). This preprint surveys speech, audio-visual, and embodied data construction for pretraining and mid-training across 15 overview tables covering 287 resource entries. It examines what each sample retains—such as whether robot actions include coordinate frames—what models predict, how targets are verified, and how recordings and annotations pass between datasets to guide evaluation splits and overlap checks. Provides a structured reference for robotics teams auditing pretraining mixtures for cross-dataset contamination, missing coordinate-frame metadata, and simulator-to-physical verification gaps.[^ref-2]
- **AppiaDet: A Deployable Drivable Area Detection Network with Interpretable Geometric Feature Transformation and Infusion** (Dec 31). This preprint introduces Appia-DAD, a drivable area detection dataset collected with a wheeled bipedal robot under diverse and challenging environmental conditions, alongside AppiaDet, a single-source drivable area detection network. AppiaDet is evaluated on Appia-DAD, KITTI, nuScenes, ORFD, and Agricultural Off-Road, plus zero-shot on Cityscapes. Adds real-world off-road and challenging terrain data from a wheeled bipedal platform for single-source drivable area perception without multi-sensor synchronization.[^ref-3]
- **StreetWorld: A Photorealistic Closed-Loop Simulator for Benchmarking Autonomous Driving** (Dec 31). This preprint introduces StreetWorld, an open-source closed-loop autonomous driving benchmark and simulator built around over 1,000 Gaussian-based street assets, pluggable traffic-agent policies, and a decoupled renderer interface. The authors validate real-world alignment in open-loop tests and benchmark 10 end-to-end autonomous driving policies in closed-loop scenarios. Offers a photorealistic, open-source closed-loop alternative to crafted 3D asset simulators for evaluating long-horizon planning and deviation recovery.[^ref-4]

## Community

- **I checked 114 public robot datasets against their own history — 1 in 16 changed existing data** (Dec 31). An independent audit of 114 public LeRobot-format datasets (comparing earliest vs. latest revisions) found that 7 of 114 (roughly 1 in 16; 95% interval 3%-12%) had existing episode values silently modified, including 2 cases where episode counts remained unchanged. An independent reviewer confirmed all 7 cases, while a follow-up check of 200 public datasets found 0 conflicting duplicate episode lengths; the author released the open-source robot-data-diff tool on GitHub and PyPI. Demonstrates that dataset names and episode counts alone cannot guarantee reproducibility in shared robot learning workflows, requiring commit-SHA pinning.[^ref-5]

## Application Readiness

- **Do Successful World Model Rollouts Survive Action Replay? A Paired Analysis of Vision-Language-Action Policies in LIBERO**[^ref-1]
  - **Readiness** (Research prototype). For offline world-model-based VLA evaluation on LIBERO, the paired replay protocol quantifies a 27.0% failure rate but is limited to simulation and shows inconsistent pre-replay failure detection across task suites.
  - **Pros.** Separates visual reward-model accuracy from open-loop action replayability across 4,500 paired trials.
  - **Cons.** Evaluated only in LIBERO simulation, and historical-trial classifiers rejected some valid sequences while underperforming on LIBERO-Spatial.
- **The Data Foundations of Multimodal Intelligence: Part 2 Constructing Speech, Audio-Visual, and Embodied Data for Pretraining and Mid-training**[^ref-2]
  - **Readiness** (Research prototype). For pretraining data curation and split auditing, the survey catalogs 287 resources and overlap risks, but it is a preprint analysis rather than an executable auditing pipeline.
  - **Pros.** Traces annotation provenance and coordinate-frame completeness across 287 multimodal and embodied resources.
  - **Cons.** Does not release a new dataset or automated tooling to verify split leakage programmatically.
- **AppiaDet: A Deployable Drivable Area Detection Network with Interpretable Geometric Feature Transformation and Infusion**[^ref-3]
  - **Readiness** (Insufficient evidence). For training or benchmarking field-robot drivable area detectors on Appia-DAD, the preprint omits dataset size, sensor modalities, annotation schema, splits, and public release or license details.
  - **Pros.** Captures real wheeled-bipedal robot data across challenging environments to complement standard driving benchmarks.
  - **Cons.** Key dataset specifications, sample counts, and access terms are not reported in the abstract.
- **StreetWorld: A Photorealistic Closed-Loop Simulator for Benchmarking Autonomous Driving**[^ref-4]
  - **Readiness** (Research prototype). For closed-loop evaluation of end-to-end autonomous driving policies, StreetWorld open-sources over 1,000 Gaussian-based assets and 10 baselines, but lacks real-vehicle transfer validation.
  - **Pros.** Open-sources over 1,000 Gaussian-based street assets with a modular, renderer-agnostic closed-loop interface.
  - **Cons.** Abstract omits specific closed-loop metric definitions, asset splits, license terms, and real-world hardware correlation.
- **I checked 114 public robot datasets against their own history — 1 in 16 changed existing data**[^ref-5]
  - **Readiness** (Pilot-ready). For regression-testing and version-pinning in LeRobot-format training pipelines, the audit is independently verified and backed by an installable open-source diffing tool.
  - **Pros.** Provides an immediately usable CLI tool (pip install robot-data-diff) to detect silent episode mutations across revisions.
  - **Cons.** Sample size is modest (114 datasets) and scoped exclusively to the LeRobot format.

## References

{::options footnote_backlink="" /}

[^ref-1]: [Do Successful World Model Rollouts Survive Action Replay? A Paired Analysis of Vision-Language-Action Policies in LIBERO](<https://arxiv.org/abs/2612.47436>) — arXiv Robotics, 2026-12-31.
[^ref-2]: [The Data Foundations of Multimodal Intelligence: Part 2 Constructing Speech, Audio-Visual, and Embodied Data for Pretraining and Mid-training](<https://arxiv.org/abs/2612.47699>) — arXiv Computer Vision, 2026-12-31.
[^ref-3]: [AppiaDet: A Deployable Drivable Area Detection Network with Interpretable Geometric Feature Transformation and Infusion](<https://arxiv.org/abs/2612.47790>) — arXiv Computer Vision, 2026-12-31.
[^ref-4]: [StreetWorld: A Photorealistic Closed-Loop Simulator for Benchmarking Autonomous Driving](<https://arxiv.org/abs/2612.47804>) — arXiv Computer Vision, 2026-12-31.
[^ref-5]: [I checked 114 public robot datasets against their own history — 1 in 16 changed existing data](<https://discourse.openrobotics.org/t/i-checked-114-public-robot-datasets-against-their-own-history-1-in-16-changed-existing-data/61652>) — ROS Discourse, 2026-12-31.
