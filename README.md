# Vipin Singh (`vssinghh`)

Robotics software engineer working on GPU simulation, policy training, and sim-to-real deployment infrastructure (MuJoCo, mjlab, PyTorch, ONNX).

Engineering notes: [vipins.pages.dev](https://vipins.pages.dev)

## Robotics Projects

| Project | Focus | Highlights |
| :--- | :--- | :--- |
| **[so101-mjlab](https://github.com/vssinghh/so101-mjlab)** | GPU RL & 50 Hz Sim-to-Real | Cube-lifting policy for the 6-DoF SO-ARM101 trained across 2048 parallel MuJoCo-Warp environments, 50 Hz Feetech STS3215 servo system identification, and real ONNX deployment. Featured in [`mujocolab/mjlab`](https://github.com/mujocolab/mjlab/blob/main/docs/source/research.rst). |
| **[floraflow](https://github.com/vssinghh/floraflow)** | Vision Flow Matching (OT-CFM) | Multi-camera 7-DoF Franka Panda pouring policy running a 10-step ODE action-chunk solver in 5.2 ms at 20 Hz, with SpatialSoftmax keypoints, cross-camera attention telemetry, and 17 logged ablations. |
| **[alloyflow](https://github.com/vssinghh/alloyflow)** | Sim + Real Co-Training | Multi-task 3-camera Vision Flow Matching policy for SO-ARM101 benchmarking Sim-Only, Real-Only, Finetune, and 50/50 Co-Training across 3 manipulation tasks. |
| **[pelican-eval](https://github.com/vssinghh/pelican-eval)** | Embodied VLM Benchmark | Closed-loop evaluation harness testing frontier VLMs controlling a 6-DoF SO-ARM101 in 500 Hz MuJoCo simulation and on physical hardware. |

## Open-Source Robotics Contributions

* **[mujocolab/mjlab](https://github.com/mujocolab/mjlab):** Fixed `feet_swing_height` episode reset state ([`#1205`](https://github.com/mujocolab/mjlab/pull/1205)), velocity command override precedence ([`#1214`](https://github.com/mujocolab/mjlab/pull/1214)), and `MaterialCfg` spec matching for unnamed geoms ([`#1256`](https://github.com/mujocolab/mjlab/pull/1256)); added `so101-mjlab` to community research projects ([`#1260`](https://github.com/mujocolab/mjlab/pull/1260)).
* **[zauberzeug/rosys](https://github.com/zauberzeug/rosys):** Fixed camera calibration ray projection ([`#488`](https://github.com/zauberzeug/rosys/pull/488)), GNSS reconnect loop crash recovery ([`#489`](https://github.com/zauberzeug/rosys/pull/489)), `GeoPoint.shift_by` direction precedence ([`#492`](https://github.com/zauberzeug/rosys/pull/492)), and `Steerer` velocity reset on stop ([`#506`](https://github.com/zauberzeug/rosys/pull/506)).
* **[arounamounchili/linkforge](https://github.com/arounamounchili/linkforge):** Fixed scaled Blender mesh export centering math for URDF generation ([`#318`](https://github.com/arounamounchili/linkforge/pull/318)).
* **[huggingface/lerobot](https://github.com/huggingface/lerobot):** Added per-joint motor-to-URDF sign and offset mapping in `RobotKinematics` ([`#4788`](https://github.com/huggingface/lerobot/pull/4788), open).

## Core Stack

* **Robotics & ML:** MuJoCo, MuJoCo-Warp, mjlab, PyTorch, ONNX Runtime, LeRobot, Feetech STS3215 hardware control
* **Systems:** Python, Rust, Go, Linux, Docker, CI/CD
