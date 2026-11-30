# Dropbear Simulation Meta Repository

[Dropbear](https://github.com/Hyperspawn/Dropbear) › Simulation › **dropbear_sim**

[![code: PolyForm Noncommercial](https://img.shields.io/badge/code-PolyForm%20Noncommercial%201.0-1f6feb)](LICENSE) [![assets: CC BY-NC-SA 4.0](https://img.shields.io/badge/assets-CC%20BY--NC--SA%204.0-8250df)](LICENSE-ASSETS)


This is a meta repository that contains all the Dropbear simulation components as git submodules.

## Pick your simulator

| I want to… | Use | Dropbear v2 model |
|---|---|---|
| train whole-body control (the full robot: 27 closed loops, motor twin) | Isaac Lab: [dropbear-wbc](https://github.com/Hyperspawn/dropbear-wbc) | the plant USD (`python tools/fetch_assets.py`) |
| simulate quickly on any machine | MuJoCo: [dropbear_mjcf](https://github.com/Hyperspawn/dropbear_mjcf) | `serial/scene_v2.xml` |
| use ROS 2, a URDF tool or another simulator | [dropbear_urdf](https://github.com/Hyperspawn/dropbear_urdf) | `serial/dropbear_v2.urdf` |
| see the robot with joint sliders | RViz: [dropbear_rviz](https://github.com/Hyperspawn/dropbear_rviz) | the URDF |
| run it in Gazebo with ros2_control | [dropbear_gazebo](https://github.com/Hyperspawn/dropbear_gazebo), [dropbear_ros](https://github.com/Hyperspawn/dropbear_ros) | the URDF |
| reproduce the 2025 work | [dropbear_isaac](https://github.com/Hyperspawn/dropbear_isaac), [dropbear_rl](https://github.com/Hyperspawn/dropbear_rl), [hyperspawn_isaacstack](https://github.com/Hyperspawn/hyperspawn_isaacstack) | v1 |

The serial MuJoCo and URDF models collapse the closed loops into 22 joints and carry each version's motors (v1, v1.1,
v2); the Isaac Lab plant is the full closed-loop robot. Every simulation repository is tagged by hardware version.

## Submodules

This repository includes the following submodules:

- **dropbear_gazebo** - Gazebo simulation components
- **dropbear_urdf** - URDF robot description files
- **dropbear_rviz** - RViz visualization configurations
- **dropbear_mjcf** - MuJoCo model files
- **dropbear_isaac** - Isaac Sim integration
- **dropbear_rl** - Reinforcement learning components

## Getting Started

To clone this repository with all submodules:

```bash
git clone --recursive https://github.com/Hyperspawn/dropbear_sim.git
```

If you've already cloned the repository, initialize and update the submodules:

```bash
git submodule update --init --recursive
```

## Updating Submodules

To update all submodules to their latest versions:

```bash
git submodule update --remote
```

## How it fits

Part of **Simulation** (Robot models for Isaac Lab, MuJoCo, Gazebo, RViz and ROS 2). Hub: [dropbear_sim](https://github.com/Hyperspawn/dropbear_sim). Neighbours: [dropbear_urdf](https://github.com/Hyperspawn/dropbear_urdf), [dropbear_mjcf](https://github.com/Hyperspawn/dropbear_mjcf), [dropbear_rviz](https://github.com/Hyperspawn/dropbear_rviz), [dropbear_gazebo](https://github.com/Hyperspawn/dropbear_gazebo), [dropbear_ros](https://github.com/Hyperspawn/dropbear_ros), [hyperspawn_isaacstack](https://github.com/Hyperspawn/hyperspawn_isaacstack), [dropbear_isaac](https://github.com/Hyperspawn/dropbear_isaac), [dropbear_rl](https://github.com/Hyperspawn/dropbear_rl).
The whole ecosystem: [Dropbear](https://github.com/Hyperspawn/Dropbear) (start there) · docs: [dropbear_docs](https://github.com/Hyperspawn/dropbear_docs).

## Licence

Code: [PolyForm Noncommercial 1.0.0](LICENSE). Everything else (CAD, models, docs, images, video, data, weights): [CC BY-NC-SA 4.0](LICENSE-ASSETS). Noncommercial use, sharing and remixing are welcome; commercial use needs a license from [Hyperspawn](https://hyperspawn.co) (priyanshu@hyperspawn.co). Files published here before 2026-11-30 keep the MIT licence they were published under (LICENSE-2025). "Dropbear" and "Hyperspawn" are trademarks: see [TRADEMARKS.md](TRADEMARKS.md).
