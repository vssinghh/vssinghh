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

## Other Systems & Open Source Work

* **[leaktap](https://github.com/vssinghh/leaktap):** Rust CLI, terminal dashboard, and local HTTP proxy wiretap that scans local configs, SQLite stores, and live API traffic from coding agents and MCP servers for leaked secrets.
* **[MobilityData/gtfs-validator](https://github.com/MobilityData/gtfs-validator):** Built four Java spec validators for station pathways, stop proximity, child stop distances, and continuous transit trips ([`#2170`](https://github.com/MobilityData/gtfs-validator/pull/2170), [`#2173`](https://github.com/MobilityData/gtfs-validator/pull/2173), [`#2218`](https://github.com/MobilityData/gtfs-validator/pull/2218), [`#2244`](https://github.com/MobilityData/gtfs-validator/pull/2244)).
* **[philterd/phileas](https://github.com/philterd/phileas):** Implemented HIPAA Safe Harbor zip code redaction and multi locale ISO 4217 currency detection filters in Java ([`#328`](https://github.com/philterd/phileas/pull/328), [`#487`](https://github.com/philterd/phileas/pull/487), [`#488`](https://github.com/philterd/phileas/pull/488)).
* **[uswds/uswds](https://github.com/uswds/uswds):** Fixed a modal teardown bug in the U.S. Web Design System where pages stayed locked behind `aria-hidden` after the modal trigger left the DOM ([`#6786`](https://github.com/uswds/uswds/pull/6786)).

## Stack

Python, PyTorch, ONNX Runtime, MuJoCo, MuJoCo Warp, mjlab, LeRobot, Rust, Go, Java.
