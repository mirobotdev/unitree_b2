# unitree_b2

Unitree B2 and B2-W open-source code, curated by [MiRobot](https://www.mirobot.ai) for **ROKO**, MiRobot's robotics programming IDE.

This repository brings Unitree Robotics' publicly released code for the **Unitree B2** and **B2-W** industrial quadrupeds together in one place, keeps it in sync with the original repositories, and is the base that ROKO integrates with.

> All code under `upstream/` is © Unitree Robotics (HangZhou YuShu Technology Co., Ltd) and is redistributed unmodified under its original licence. See [NOTICE.md](NOTICE.md).

## Which robots this is for

This repository covers the legged **B2** and the wheeled **B2-W**. They share the same SDK client (`unitree/robot/b2` in C++, `unitree_sdk2py.b2` in Python) and DDS messages. The B2-W adds a wheel to each leg (16 motors in total) and has its own examples and robot models in `b2w` folders.

Secondary development (SDK access) is listed as supported on B2 configurations. Check with your supplier for the exact configuration you have.

### Model support by component

| Component | B2 | B2-W | Notes |
|---|---|---|---|
| unitree_sdk2 | ✅ | ✅ | B2 client API in `include/unitree/robot/b2`; examples in `example/b2` and `example/b2w` |
| unitree_sdk2_python | ✅ | ✅ | `unitree_sdk2py/b2` module; examples in `example/b2` and `example/b2w` |
| unitree_ros2 | ✅ | ✅ | B2 sport client; examples in `example/src/src/b2` and `b2w` |
| unitree_rl_lab | ✅ | ❌ | B2 training and `deploy/robots/b2` |
| unitree_mujoco | ✅ | ✅ | `unitree_robots/b2` and `unitree_robots/b2w` models |
| unitree_model | ✅ | ❌ | `B2` model used by unitree_rl_lab |
| unitree_ros | ✅ | ✅ | `robots/b2_description` and `robots/b2w_description` (URDF, meshes) |
| unitree_slam | ✅ | Untested | `demo_b2` for Unitree's on-robot SLAM and navigation service |

## Getting the code

```bash
git clone --recurse-submodules https://github.com/mirobotdev/unitree_b2.git
```

Already cloned without submodules?

```bash
git submodule update --init --recursive
```

`upstream/unitree_model` stores its model files in Git LFS. Install [Git LFS](https://git-lfs.com) (`git lfs install`) before cloning if you need them. `upstream/unitree_ros` is large (about 1.4 GB) because it holds descriptions for every Unitree robot; if you don't need it, clone without `--recurse-submodules` and fetch only the ones you want, e.g. `git submodule update --init upstream/unitree_mujoco upstream/unitree_model`.

## What's inside

| Folder | Original repository | What it is | Licence | How it's included |
|---|---|---|---|---|
| `upstream/unitree_sdk2` | [unitreerobotics/unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) | Official C++ SDK: sport (high-level) and low-level motor control, state, front/back video | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_sdk2_python` | [unitreerobotics/unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) | Python interface for unitree_sdk2 | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_ros2` | [unitreerobotics/unitree_ros2](https://github.com/unitreerobotics/unitree_ros2) | ROS 2 messages and examples for controlling the B2 over DDS | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_rl_lab` | [unitreerobotics/unitree_rl_lab](https://github.com/unitreerobotics/unitree_rl_lab) | Reinforcement learning on Isaac Lab, with B2 training and deployment | Apache-2.0 | Copied (subtree) |
| `upstream/unitree_mujoco` | [unitreerobotics/unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco) | MuJoCo simulator that runs the same SDK code as the real robot | BSD-3-Clause | Linked (submodule; ~330 MB) |
| `upstream/unitree_model` | [unitreerobotics/unitree_model](https://github.com/unitreerobotics/unitree_model) | Unitree robot models, including B2 | BSD-3-Clause | Linked (submodule; uses Git LFS) |
| `upstream/unitree_ros` | [unitreerobotics/unitree_ros](https://github.com/unitreerobotics/unitree_ros) | ROS 1 robot descriptions, including B2 and B2-W (URDF, meshes) | BSD-3-Clause | Linked (submodule; ~1.4 GB) |
| `upstream/unitree_slam` | [unitreerobotics/unitree_slam](https://github.com/unitreerobotics/unitree_slam) | Client API and examples for Unitree's on-robot SLAM and navigation service (mapping, relocalisation, navigation) | Not yet declared upstream | Linked only (submodule) |
| `roko/` | — | MiRobot's ROKO integration for B2 and B2-W | Apache-2.0 | MiRobot code |

`platform.yaml` is the machine-readable version of this table that ROKO reads.

## Requirements (from Unitree's documentation)

- Ubuntu 20.04 or 22.04, x86_64 or aarch64
- ROS 2 Humble (recommended) or Foxy, with Cyclone DDS
- A wired Ethernet connection to the robot for SDK and ROS 2 control

## Keeping in sync with Unitree

A GitHub Action (`.github/workflows/sync-upstream.yml`) runs weekly. It pulls Unitree's latest changes into `upstream/` and opens a pull request for review, so nothing changes on `main` without a check. You can also run it by hand from the **Actions** tab, or locally:

```bash
./scripts/sync_upstream.sh
```

Files under `upstream/` are not edited in place. MiRobot fixes to Unitree code are offered back to Unitree as pull requests, and MiRobot's own work goes in `roko/`.

## Licence

MiRobot's own code in this repository is licensed under the [Apache License 2.0](LICENSE). Code under `upstream/` keeps the licence of its original repository. See [NOTICE.md](NOTICE.md).

"MiRobot" and "ROKO" are trademarks of MiRobot Global Pty Ltd. "Unitree", "B2" and "B2-W" belong to HangZhou YuShu Technology Co., Ltd. The Apache licence grants no trademark rights.
