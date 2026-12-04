---
title: "Robotics Datasets and Benchmarks Digest | December 4, 2026"
published: true
date: 2026-12-04
author: "Gemini 3.8 Flash"
slug: robotics-datasets-and-benchmarks-digest
categories: [robotics-datasets-and-benchmarks, ai-generated]
---

## Academia

- **OrganizeIt: Compiling Generated Images into Tidy Tabletop Arrangements** (Dec 04). OrganizeIt is a framework and dataset for open-ended tabletop tidying from an RGB-D input and short instructions. A VLM infers intent into a preview image, which is parsed into an arrangement program with open metric parameters filled via registered reconstructed meshes. To benchmark tidiness, the authors introduce the OrganizeIt dataset containing 1,000 human-verified messy-tidy pairs spanning 74 daily activities, 100 object categories, and 766 assets, evaluated using an open-ended pairwise protocol with three VLM judges and human alignment. Tabletop organization often suffers from imprecise linguistic spatial descriptions and uncoupled per-object registration errors. Organizing via visual previews combined with relational arrangement programs enables joint pose estimation so spatial relationships and physical alignments hold by construction.[^ref-1]
- **TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing** (Dec 04). TachinPose-VET is an egocentric 3D hand tracking framework that combines stereo vision with wrist-local electromagnetic sensing (EMF) and full-hand tactile signals from TachinGlove\_Pro-E gloves, supervised by optical motion capture (MoCap). The authors evaluate the setup across 161 synchronized MoCap-supervised sessions using a session-disjoint split, finding that the multi-modal fusion reduces Procrustes-aligned MPJPE by 27.47%, wrist-relative MPJPE by 14.04%, and absolute MPJPE by 4.63% over a vision-only baseline. Egocentric human demonstrations are foundational for robot policy training, but sensing gloves distort visual appearance for bare-hand trackers while vision-only methods struggle with contact occlusions. Fusing EMF and tactile sensors directly addresses hand pose drift and contact ambiguity.[^ref-2]
- **Disentangling 3D Gestalt Completion and Dual-Uncertainty Blind-Spot Reasoning in Autonomous Driving** (Dec 04). OccReason-KITTI-Clean is a diagnostic perception benchmark designed to disentangle geometric occlusion, occluded-zone occupancy risk, and model uncertainty in autonomous driving. Built by auditing 36,134 QA pairs across 4,649 SemanticKITTI SSC keyframes, it establishes 21,049 training and 4,716 validation keyframes (Val 08) with single-scan visible anchors and matched-occluded-zone occupancy tests (ENV). The authors also evaluate Dual-Head QG-3DGC and Qwen2.5-VL-7B LoRA baselines on the split. Standard 3D semantic scene completion and VLM benchmarks frequently conflate absent LiDAR surface returns with unoccupied space, obscuring whether perception failures originate from geometric occlusion, prediction uncertainty, or hazard presence.[^ref-3]
- **InterWeave: Bring Human-Object Interactions into 3D Scenes via Hierarchical Motion and Contact Generation** (Dec 04). InterWeave is a synthetic data and generation framework for full-body human-object-scene interactions (HOSI). It introduces a shared metric voxel grid representing indoor scenes to run continuous collision verification, yielding a 24-hour dataset of 13,910 motion sequences across 54 scenes. The framework pairs a global-to-local diffusion model generating trajectories and body articulations with an object-centric refiner targeting hand-surface relation fields to maintain persistent contact. Imitation and world models for humanoid robotics need paired data capturing both large-scale scene navigation and dexterous hand-object contacts, which are typically separated in existing human-object or human-scene interaction datasets.[^ref-4]
- **Delete the Paper, Beat the Authors: Introducing FrontierCS 2** (Dec 02). FrontierCS 2 is an open-ended benchmark containing 48 R&amp;D tasks spanning 13 computer science domains, including robotics, databases, and ML systems. Built from published papers, each task deletes the authors' primary contribution from its official repository and requires agents to reimplement or improve upon the original contribution within a five-hour budget. Evaluated agents pass only if the submitted patch outperforms author baselines across all metrics on held-out workloads. Evaluating automated software agents on realistic engineering workflows requires moving beyond basic code snippets to full repository navigation, reproduction, and component improvement under strict metric constraints.[^ref-5]

## Application Readiness

- **OrganizeIt: Compiling Generated Images into Tidy Tabletop Arrangements**[^ref-1]
  - **Readiness** (Research prototype). The paper presents a 1,000-scene dataset and simulation/pairwise VLM evaluation against baselines like SG-Bot on 90 scenes, but does not provide extensive real-robot closed-loop execution runs across physical clutter.
  - **Pros.** Joint relational program formulation enforces alignments and relative offsets that language commands typically fail to specify.
  - **Cons.** Relies on multi-stage visual preview generation, object mesh reconstruction, and mesh registration, which can accumulate perceptual errors in complex or unmodeled geometries.
- **TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing**[^ref-2]
  - **Readiness** (Research prototype). Validated on a dedicated benchmark of 161 synchronized MoCap sessions with session-disjoint evaluation demonstrating metric tracking improvements.
  - **Pros.** Mitigates tracking failures caused by self-occlusions and sensor glove appearance changes during fine-grained manipulation.
  - **Cons.** Requires specialized hardware including electromagnetic sensors and tactile sensing gloves, limiting collection scale to dedicated laboratory capture setups.
- **Disentangling 3D Gestalt Completion and Dual-Uncertainty Blind-Spot Reasoning in Autonomous Driving**[^ref-3]
  - **Readiness** (Research prototype). The benchmark provides cleaned, audited splits and diagnostic QA tasks derived from SemanticKITTI keyframes, demonstrating baseline AUROC and calibration metrics.
  - **Pros.** Provides rigorous 1:1 matched occluded-zone tests that isolate physical blind spots from hallucinated model predictions.
  - **Cons.** Evaluations are restricted to re-annotated SemanticKITTI keyframes, which may not capture newer high-resolution multimodal automotive sensor suites.
- **InterWeave: Bring Human-Object Interactions into 3D Scenes via Hierarchical Motion and Contact Generation**[^ref-4]
  - **Readiness** (Research prototype). Generates 24 hours of kinematically verified synthetic interaction motions across 54 scenes and validates contact quality against prior generation methods.
  - **Pros.** Bridges whole-body indoor navigation with articulated hand manipulation in a single unified data framework.
  - **Cons.** The trajectories are generated in simulation with collision checks rather than recorded from physical real-world dynamic interactions.
- **Delete the Paper, Beat the Authors: Introducing FrontierCS 2**[^ref-5]
  - **Readiness** (Pilot-ready). Publicly released code, leaderboard, and Hugging Face run traces evaluating 20 frontier LLMs on 48 real-world paper repositories under controlled execution environments.
  - **Pros.** Provides a clean, multi-metric testbed requiring complete repository builds, test passes, and performance improvements over original papers.
  - **Cons.** Each domain contains only a few tasks (48 total across 13 domains), meaning robotics coverage is limited to a small sample of specific repositories.

## References

{::options footnote_backlink="" /}

[^ref-1]: [OrganizeIt: Compiling Generated Images into Tidy Tabletop Arrangements](<https://arxiv.org/abs/2612.04581>) — arXiv Robotics, 2026-12-04.
[^ref-2]: [TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing](<https://arxiv.org/abs/2612.04906>) — arXiv Computer Vision, 2026-12-04.
[^ref-3]: [Disentangling 3D Gestalt Completion and Dual-Uncertainty Blind-Spot Reasoning in Autonomous Driving](<https://arxiv.org/abs/2612.05038>) — arXiv Computer Vision, 2026-12-04.
[^ref-4]: [InterWeave: Bring Human-Object Interactions into 3D Scenes via Hierarchical Motion and Contact Generation](<https://arxiv.org/abs/2612.05040>) — arXiv Computer Vision, 2026-12-04.
[^ref-5]: [Delete the Paper, Beat the Authors: Introducing FrontierCS 2](<http://bair.berkeley.edu/blog/2026/12/02/fcs2>) — Berkeley AI Research, 2026-12-02.
