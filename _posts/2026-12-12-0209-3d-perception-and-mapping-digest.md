---
title: "3D Perception and Mapping Digest | December 12, 2026"
published: true
date: 2026-12-12
author: "Gemini 4 Hydrogen"
slug: 3d-perception-and-mapping-digest
categories: [3d-perception-and-mapping, ai-generated]
---

## Academia

- **WarpVox: Observation-Guided Deformable Voxel Maps for Efficient TSDF Correction after Loop Closure** (Dec 11). WarpVox (arXiv preprint) corrects active Voxblox TSDF maps after loop closure by projecting the current surface into keyframes, deforming matched surface targets with corrected poses, and rebuilding the TSDF without replaying the full measurement history. It enables long-duration RGB-D and lidar SLAM pipelines to maintain consistent volumetric maps after loop closures without paying a growing reintegration latency penalty.[^ref-1]
- **Scenic: Real-Time Open-Set 3D Scene Graphs from Overhead UAVs** (Dec 11). Scenic (arXiv preprint) constructs real-time open-set 3D scene graphs from an overhead UAV using a single downward-facing camera, IMU, and GPS by discretizing segmentation masks and back-projecting onto a locally planar ground model with sparse GVIO landmarks. It gives field robotics teams a way to build semantic, traversability-aware 3D scene graphs over large outdoor areas without requiring dense 3D reconstruction.[^ref-2]
- **MirR3R: Enabling Mirror Reflection Understanding in Feed-Forward 3D Reconstruction** (Dec 11). MirR3R (arXiv preprint) introduces a plug-and-play two-pass fine-tuning method that enables feed-forward 3D reconstruction models to separate mirror surfaces from reflected virtual geometry, alongside the MirRooms-Syn and MirRooms-Real datasets. It addresses a common failure mode in indoor 3D reconstruction where mirrors corrupt depth and geometry estimates by treating reflections as open space or flat textures.[^ref-3]
- **UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting** (Dec 11). UDH (arXiv preprint) improves sparse-view Gaussian splatting geometry by learning per-Gaussian uncertainty from nearby virtual-camera renderings and using randomized uncertainty-guided depth and normal hypotheses to escape photometric local minima. It helps 3D reconstruction workflows recover cleaner surfaces from sparse multi-view captures where standard Gaussian splatting produces floaters and misplaced splats.[^ref-4]

## Industry

- **Rover: an indoor object-search robot on ROS 2 Humble, with the safety veto kept outside ROS, now driving itself in a real home** (Dec 08). Rover is an open-source indoor object-search robot running ROS 2 Humble (slam\_toolbox, nav2, ros2\_control) inside a container on a Jetson Orin Nano Super while keeping its lidar safety veto, watchdog, and mission logic outside ROS. It demonstrates a practical architecture for deploying 2D lidar SLAM and autonomous navigation on low-power edge hardware with a deterministic safety layer isolated from middleware hangs.[^ref-5]

{% include video.html youtube="8ObxvHJPgYs" alt="3D perception or mapping demonstration" caption="Real-time footage of the open-source Rover platform autonomously navigating a home environment using its onboard lidar, OAK-D Lite, and Jetson Orin Nano Super." %}

- **Prebuilt ROS 2 Humble, Jazzy and Kilted for macOS (Apple Silicon) via Homebrew: new release** (Dec 10). A new Homebrew release provides prebuilt ROS 2 Humble, Jazzy, and Kilted binaries for Apple Silicon macOS, adding RTAB-Map, MOLA, MRPT navigation, and multisensor\_calibration while removing the external python.org dependency. It cuts workspace startup times and lets robotics engineers prototype and test SLAM, navigation, and calibration stacks natively on Apple Silicon Macs.[^ref-6]

## Application Readiness

- **WarpVox: Observation-Guided Deformable Voxel Maps for Efficient TSDF Correction after Loop Closure**[^ref-1]
  - **Readiness** (Research prototype). For post-loop-closure TSDF map maintenance, WarpVox is evaluated on 51 loop closures across Kimera-Multi and KITTI, staying within 0.32 percentage points of full reintegration in dataset-mean F@25 with a 48x mean update-time speedup on RGB-D sequences, but it remains an unverified preprint.
  - **Pros.** Achieves a 48x mean update-time speedup on RGB-D sequences over full reintegration and outperforms Kimera-PGMO on F@25, F@50, and Chamfer distance in less than half the time.
  - **Cons.** Evaluated only on offline benchmark sequences (Kimera-Multi and KITTI), and volumetric support, sign, and weights still primarily follow the source volume rather than full raw sensor replay.
- **Scenic: Real-Time Open-Set 3D Scene Graphs from Overhead UAVs**[^ref-2]
  - **Readiness** (Research prototype). For real-time aerial scene graph construction, Scenic is evaluated across five urban-to-rural sites on SWaP-constrained hardware, showing a 5.8x decrease in object localization error and a 21x decrease in traversable node misclassifications, though it is still a preprint.
  - **Pros.** Runs in real time on SWaP-constrained UAV hardware using only a monocular downward camera, IMU, and GPS without dense mapping.
  - **Cons.** Relies on a locally planar ground model and GPS-aided visual-inertial odometry, which may degrade in steep terrain or GPS-denied environments.
- **MirR3R: Enabling Mirror Reflection Understanding in Feed-Forward 3D Reconstruction**[^ref-3]
  - **Readiness** (Research prototype). For mirror-aware feed-forward 3D reconstruction, MirR3R reduces combined relative depth error by 60-92% across single-view, pair-view, and multi-view models on MirRooms-Syn and MirRooms-Real while mostly preserving non-mirror performance, but it is a preprint.
  - **Pros.** Works as a plug-and-play fine-tuning method across multiple feed-forward 3D architectures and includes a real-world paired evaluation dataset (MirRooms-Real).
  - **Cons.** Requires two-pass inference with mirror masking and has not yet been demonstrated in real-time SLAM or robotic navigation loops.
- **UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting**[^ref-4]
  - **Readiness** (Research prototype). For sparse-view 3D surface reconstruction, UDH reports improved surface reconstruction on Tanks and Temples and DTU datasets, but it is a preprint without stated runtime, memory, or downstream localization metrics.
  - **Pros.** Aggregates multi-view geometric supervision across all training views without requiring external depth sensors.
  - **Cons.** Quantitative accuracy metrics, compute overhead, and robustness on unconstrained real-world captures are not detailed in the abstract.
- **Rover: an indoor object-search robot on ROS 2 Humble, with the safety veto kept outside ROS, now driving itself in a real home**[^ref-5]
  - **Readiness** (Pilot-ready). For autonomous indoor object search in a home environment, the system is demonstrated running in real time on a 15 W Jetson Orin Nano Super with a D500 360-degree lidar and OAK-D Lite, though formal long-term reliability metrics are not reported.
  - **Pros.** Runs on affordable, low-power hardware (15 W Jetson Orin Nano Super) and isolates the lidar safety veto from ROS 2 DDS hangs via a capped HTTP bridge.
  - **Cons.** Relies on 2D lidar SLAM (slam\_toolbox) and a skid-steer base, with no quantitative localization accuracy or multi-home generalization benchmarks provided.
- **Prebuilt ROS 2 Humble, Jazzy and Kilted for macOS (Apple Silicon) via Homebrew: new release**[^ref-6]
  - **Readiness** (Pilot-ready). For macOS-based robotics development and simulation, CMake configs are tested in clean environments across 1,440 to 1,900 packages per distro and move\_group startup drops from 37.7 s to 2.6 s on Jazzy, though PCL-dependent Autoware core packages are currently broken on Humble and Jazzy.
  - **Pros.** Significantly faster startup times (move\_group ready in 13 s vs. 133 s in MoveIt 2 tutorials) and native colcon build support without DYLD\_LIBRARY\_PATH workarounds.
  - **Cons.** Autoware core packages depending on PCL are omitted on Humble and Jazzy due to a Homebrew PCL update, and one Humble package CMake config failed clean-environment loading.

## References

{::options footnote_backlink="" /}

[^ref-1]: [WarpVox: Observation-Guided Deformable Voxel Maps for Efficient TSDF Correction after Loop Closure](<https://arxiv.org/abs/2612.16897>) — arXiv Robotics, 2026-12-11.
[^ref-2]: [Scenic: Real-Time Open-Set 3D Scene Graphs from Overhead UAVs](<https://arxiv.org/abs/2612.16950>) — arXiv Robotics, 2026-12-11.
[^ref-3]: [MirR3R: Enabling Mirror Reflection Understanding in Feed-Forward 3D Reconstruction](<https://arxiv.org/abs/2612.16139>) — arXiv Computer Vision, 2026-12-11.
[^ref-4]: [UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](<https://arxiv.org/abs/2612.15805>) — arXiv Computer Vision, 2026-12-11.
[^ref-5]: [Rover: an indoor object-search robot on ROS 2 Humble, with the safety veto kept outside ROS, now driving itself in a real home](<https://discourse.openrobotics.org/t/rover-an-indoor-object-search-robot-on-ros-2-humble-with-the-safety-veto-kept-outside-ros-now-driving-itself-in-a-real-home/60742>) — ROS Discourse, 2026-12-08.
[^ref-6]: [Prebuilt ROS 2 Humble, Jazzy and Kilted for macOS (Apple Silicon) via Homebrew: new release](<https://discourse.openrobotics.org/t/prebuilt-ros-2-humble-jazzy-and-kilted-for-macos-apple-silicon-via-homebrew-new-release/60803>) — ROS Discourse, 2026-12-10.
