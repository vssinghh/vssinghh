Software engineer building open source projects in robotics simulation, policy training, and real robot deployment.

## Robotics Projects

| Project | What it does |
| :--- | :--- |
| **[so101-mjlab](https://github.com/vssinghh/so101-mjlab)** | Trains a cube lifting policy for the SO-ARM101 arm across 2,048 parallel MuJoCo Warp environments and deploys it at 50 Hz over ONNX on real hardware, including servo system identification. Listed in [`mujocolab/mjlab`](https://github.com/mujocolab/mjlab/blob/main/docs/source/research.rst). |
| **[floraflow](https://github.com/vssinghh/floraflow)** | Multi camera flow matching policy for a Franka Panda arm pouring water in MuJoCo, running in 5.2 ms at 20 Hz with keypoint and camera attention telemetry across 17 ablations. |
| **[alloyflow](https://github.com/vssinghh/alloyflow)** | Vision flow matching on the SO-ARM101 arm comparing simulation only, real only, fine tuning, and mixed sim and real training across three tabletop tasks. |
| **[pelican-eval](https://github.com/vssinghh/pelican-eval)** | Benchmark testing how well vision language models control the SO-ARM101 arm to draw on a whiteboard in MuJoCo simulation and on real hardware. |

## Open Source Robotics Contributions

* **[mujocolab/mjlab](https://github.com/mujocolab/mjlab):** Fixed `feet_swing_height` reset state ([`#1205`](https://github.com/mujocolab/mjlab/pull/1205)), velocity command override logic ([`#1214`](https://github.com/mujocolab/mjlab/pull/1214)), and material matching for unnamed geoms ([`#1256`](https://github.com/mujocolab/mjlab/pull/1256)); added `so101-mjlab` to community projects ([`#1260`](https://github.com/mujocolab/mjlab/pull/1260)).
* **[zauberzeug/rosys](https://github.com/zauberzeug/rosys):** Fixed camera calibration ray checks ([`#488`](https://github.com/zauberzeug/rosys/pull/488)), GNSS reconnect crash handling ([`#489`](https://github.com/zauberzeug/rosys/pull/489)), `GeoPoint.shift_by` angle precedence ([`#492`](https://github.com/zauberzeug/rosys/pull/492)), and `Steerer` speed resets on stop ([`#506`](https://github.com/zauberzeug/rosys/pull/506)).
* **[arounamounchili/linkforge](https://github.com/arounamounchili/linkforge):** Fixed scaled mesh centering in Blender URDF export ([`#318`](https://github.com/arounamounchili/linkforge/pull/318)).
* **[huggingface/lerobot](https://github.com/huggingface/lerobot):** Added joint sign and offset mapping between motors and URDF models in `RobotKinematics` ([`#4788`](https://github.com/huggingface/lerobot/pull/4788), open).

## Stack

Python, PyTorch, ONNX Runtime, MuJoCo, MuJoCo Warp, mjlab, LeRobot, Rust, Go.
