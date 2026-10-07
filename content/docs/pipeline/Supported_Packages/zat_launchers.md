---
title: "ZAT Launcher"
weight: 2
bookCollapseSection: false
---

# ROS2 package: [zat_launcher](https://git.inf.h-brs.de/zat-rhein-ruhr/mumos/zat_launcher.git) 

`zat_launcher` is the **master switchboard** of the ZAT sensor box. It is a ROS 2 Humble package with no logic of its own - instead it **includes the right combination of nodes** for whichever scenario you're running, camera-based or wearable-based, and exposes a single command to bring the whole pipeline up.

{{< figure src="/images/pipeline.png" alt="Abstract structure of the pipeline" >}}

---

## Overview

The package orchestrates seven sibling repositories rather than shipping the sensor logic itself:

| Repository | Role |
|---|---|
| [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs.git) | Custom ROS message definitions shared across the pipeline |
| [zat_perception](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_perception) | Face features, pose, emotion, and engagement estimation |
| [zat_servers](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_servers) | HTTP server, ROS1↔ROS2 bridge, and proxy node |
| [zat_user_interface](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_user_interface) | Control panel and language-learning game front ends |
| [zat_games](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_games) | Quiz logic and scoring for the language-learning game |
| [zat_rag](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_rag) | Retrieval-augmented feedback on learner answers |
| [consor](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/consor) | Middleware connecting wearable sensor drivers to ROS topics |

{{< hint info >}}
`zat_saver` (rosbag recording) is also cloned as a dependency — see the Saver Panel documentation for its web control panel.
{{< /hint >}}

---

## Installation

1. **Create a workspace**
   ```bash
   mkdir -p zat_ws/src
   ```

2. **Download `zat_launcher`** into `zat_ws/src` and run `dependencies.sh`. The script clones all seven sibling repositories alongside it and installs the Python requirements.
   ```bash
   cd ..
   git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs.git
   git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/zat_perception.git
   git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/zat_servers.git
   git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/zat_user_interface.git
   git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/zat_games.git
   git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/consor
   git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/zat_rag
   git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/zat_saver
   cd zat_launcher
   pip install -r requirements.txt
   ```

3. **Build the workspace**
   ```bash
   source /opt/ros/humble/setup.bash
   colcon build
   ```

{{< hint warning >}}
⚠️ Make sure `ros-humble-vision-msgs` is installed before building, or `colcon build` will fail:
```bash
sudo apt install ros-humble-vision-msgs
```
{{< /hint >}}

---

## Launch Files

{{< figure src="/images/rosgraph.png" alt="Low-level pipeline structure (rosgraph)" >}}

Four launch files ship in this package:

| File | Type | Description |
|---|---|---|
| `main_launcher.py` | **Master** | Includes the camera or wearable launch file based on the `scenario` argument. Default is `camera`. Use this unless you have a reason not to. |
| `camera_sensor_launch.py` | Scenario | Language-game pipeline: face feature detection, pose estimation, emotion recognition, engagement estimation, the language-learning game, RAG feedback, the saver, and the proxy. |
| `wearable_sensor_launch.py` | Scenario | Wearable pipeline: eSense, EmotiBit, and Movella IMU data synced by `zat_consor_sync`, recorded by the saver, and relayed through the proxy. |
| `pipeline.py` | **Legacy** | The original combined launch file — runs a fixed camera + wearable configuration together. Kept for reference. |

### Launch Arguments

| Argument | Values | Default | Description |
|---|---|---|---|
| `scenario` | `camera`, `wearable` | `camera` | Selects which sensor pipeline `main_launcher.py` includes |
| `server_ip_arg` | `IP:PORT` | — | Address of the server the proxy reports to — required for the wearable scenario |
| `security` | `true`, `false` | `false` | Turns SROS encryption on for wearable-pipeline nodes. Any other value raises an error |

{{< hint warning >}}
⚠️ The argument is declared in code as `server_ip`, though the launch examples pass it as `server_ip_arg`. If `server_ip_arg:=…` doesn't take effect, try `server_ip:=…` instead.
{{< /hint >}}

### Running It

```bash
# Master launcher, wearable scenario
ros2 launch zat_launcher main_launcher.py scenario:=wearable server_ip_arg:=192.168.1.5

# Camera-only pipeline
ros2 launch zat_launcher camera_sensor_launch.py

# Wearable-only pipeline
ros2 launch zat_launcher wearable_sensor_launch.py

# Legacy combined pipeline
ros2 launch zat_launcher pipeline.py
```

---

## Servers & Interfaces

Launching the ROS graph does not start the web pieces — the HTTP server and the two React front ends run independently.

**HTTP server**
```bash
cd zat_ws/src/zat_servers/zat_http_server/src
python -m zat_http_server.app
```

**Control panel**
```bash
cd zat_ws/src/zat_user_interface/control_panel
npm start
```

**Language-learning game interface**
```bash
cd zat_ws/src/zat_user_interface/language_learning
npm start
```

**RealSense camera** (camera scenario only — launch before the perception nodes)
```bash
ros2 launch realsense2_camera rs_launch.py camera_name:=cam_1 serial_no:=_234222303363
```

{{< hint info >}}
Install the ROS RealSense driver first, following the [realsense-ros](https://github.com/realsenseai/realsense-ros) guide.
{{< /hint >}}

---

## SROS Security

SROS is DDS-Security built into ROS 2. Enabling it authenticates and encrypts traffic between nodes using three plugins:

| Plugin | Purpose |
|---|---|
| **Authentication** | Public / private key per domain participant |
| **Access Control** | XML governance and permissions files |
| **Cryptography** | Encryption, decryption, signing, and hashing |

Running `security.launch.py` (or the security-aware `wearable_sensor_launch.py`) generates a `keystore/` folder containing `enclave`, `public`, and `private` subfolders, and sets three environment variables:

| Variable | Purpose |
|---|---|
| `ROS_SECURITY_KEYSTORE` | Root of the keystore directory tree |
| `ROS_SECURITY_ENABLE` | Master on/off switch for security features |
| `ROS_SECURITY_STRATEGY` | How participants negotiate security — `Permissive` or `Enforce` |

### Enabling It

1. **Install dependencies**
   ```bash
   sudo apt update
   sudo apt install libssl-dev
   ```

2. **Rebuild the DDS layer with security on**
   ```bash
   colcon build --symlink-install --cmake-args -DSECURITY=ON \
     --packages-select fastrtps rmw_fastrtps_cpp rmw_fastrtps_dynamic_cpp rmw_fastrtps_shared_cpp
   ```

3. **Run the pipeline**
   ```bash
   # without SROS
   ros2 launch zat_launcher wearable_sensor_launch.py

   # with SROS enabled
   ros2 launch zat_launcher wearable_sensor_launch.py security:=true
   ```

{{< hint warning >}}
⚠️ The `security` value can only be set before launch. To change it, stop the pipeline first.
{{< /hint >}}

4. **Inspect a running secure system** — in every new terminal, source your workspace and run:
   ```bash
   cd src/zat_launcher
   security_setup.sh
   ```
   Then query the graph (the `--no-daemon --spin-time 3` flags are required under SROS):
   ```bash
   ros2 topic list --no-daemon --spin-time 3
   ros2 node list --no-daemon --spin-time 3
   ros2 topic echo <topic_name> --no-daemon --spin-time 3
   ```

{{< hint warning >}}
⚠️ Public keys and enclave files need to be shared across the system for decryption to work. The private key should never leave its machine.
{{< /hint >}}

---

## Typical Workflow

A standard session looks like this:

1. Build the workspace and confirm `ros-humble-vision-msgs` is installed.
2. Start the HTTP server and the relevant front end(s) (control panel, language-learning UI).
3. If using the camera scenario, launch the RealSense camera first.
4. Launch the pipeline with `main_launcher.py`, setting `scenario` (and `server_ip_arg` for wearable).
5. If encryption is required, add `security:=true` and confirm the keystore/enclave files exist.
6. Run your experiment.
7. Stop the launch process when the session is complete.

---

## Troubleshooting

**Build fails due to missing `vision_msgs`**
Install the package before building:
```bash
sudo apt install ros-humble-vision-msgs
```

**Permission denied when launching**
Make the launch files executable:
```bash
chmod +x launch/*.py
```

**Need more detail on a failing launch**
Run with debug logging enabled:
```bash
ROS_LOG_DIR=/tmp ros2 launch -d zat_launcher main_launcher.py scenario:=camera
```

**Not sure the build actually installed the launch files**
Check the install space directly:
```bash
ls install/zat_launcher/share/zat_launcher/launch/
```

**`security:=true` throws an error**
Only `true` or `false` are accepted values — check for typos or extra whitespace in the argument.

**Wearable scenario can't reach the server**
Confirm the argument name — try `server_ip:=<ip>` if `server_ip_arg:=<ip>` has no effect.