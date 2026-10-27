---
title: "Setting Up the System"
weight: 3
bookCollapseSection: false
---


This section covers instructions to setting up the pipeline for this project on a new system.


# System requirements

- CPU 64-bit (x86_64) architecture (amd64)
- Ubuntu 22.04 LTS cleanly installed with full desktop version
- Internet connectivity (wired or wireless)
- Bluetooth 5.0 or higher (BLE required)
- Administrator or **sudo** access to the system

# Set up ROS2 packages

| Repository | Role |
|---|---|
| zat_perception | Face features, pose, emotion, and engagement estimation |
| zat_servers | HTTP server, ROS1↔ROS2 bridge, and proxy node |
| zat_user_interface | Control panel and language-learning game front ends |
| zat_games | Quiz logic and scoring for the language-learning game |
| zat_rag | Retrieval-augmented feedback on learner answers |
| consor | Middleware connecting wearable sensor drivers to ROS topics |
| zat_ros2_msgs | Custom ROS message definitions shared across the pipeline |

{{< hint info >}}
`zat_saver` (rosbag recording) is also cloned as a dependency — see the Saver Panel documentation for its web control panel.
{{< /hint >}}

These packages are included in the releases on the **<< link to releases page >>**.

- Download the .zip file from the releases page
- Extract its contents. Rename the extracted folder to `src`
- Create a ROS2 workspace. In a terminal, 
    ```bash
    cd $HOME
    mkdir zat_ws
    cd zat_ws
    ```

**Build the workspace**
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

At this stage, all dependent repositories are downloaded and set up. However, other dependencies specific to each ROS2 package is not installed. Follow instructions in next section to install other dependencies.

# Install ROS2 package specific dependencies

The entire pipeline can be run in 3 ways: 
1. camera pipeline
2. wearable pipeline
3. Combined pipeline (both camera & wearable)


## Wearable pipeline dependencies

To run only wearable pipeline, ensure the dependencies for the following packages are installed:

<details>
<summary> Suppored packages for wearable pipeline </summary>

### consor

Consor is a repository which comprises of all sensor related ROS2 packages. To know more about the sensors, refer to << link to Sensors >>. Supported sensors are eSense, Movella and EmotiBit sensors.

To install sensor dependencies follow the steps below:

```
cd $HOME
cd zat_ws/src/consor/Sensors
```

> [!NOTE]
> For Movella sensors you need to download the [Movella SDK](https://www.xsens.com/support/software-documentation). If you are not familiarized with Movella, check the [Movella Documentation](../pipeline/Supported_Packages/ZAT%20Wearables/movella_pkg/#1-download-movella-sdk) before running the `all sensor dependencies` or `Movella dependencies`.


#### For running all the sensor dependencies installation:
```
./sensor_dependencies.sh
```

<details>

<summary> Install dependencies only for a few supported sensors </summary>

#### For running ONLY the Movella xSesns DOT sensors:
```
./sensor_dependencies.sh movella
```

#### For running ONLY the eSense sensors:
```
./sensor_dependencies.sh esense
```

#### For running ONLY the EmotiBit sensors:
```
./sensor_dependencies.sh emotibit
```

#### For running ONLY the OpenBCI sensors:
```
./sensor_dependencies.sh openbci
```

</details>
</details>

## Camera pipeline dependencies

To run only camera pipeline, ensure the dependencie for the following packages are installed:

<details>

<summary> Supported packages for camera pipeline </summary>

### zat_perception

Refer to the LibRealsense2 [installation](https://github.com/realsenseai/librealsense/blob/master/doc/distribution_linux.md) section for instructions to install required dependencies for the camera sensor.

```
# to install ROS wrapper for RealSense
sudo apt install ros-humble-realsense2-camera

pip install fer
```

```
# install dependencies for zat_perception
cd $HOME
cd zat_ws/src/zat_perception
pip install -r requirements.txt
```

### zat_rag

```
cd $HOME
cd zat_ws/src/zat_rag
pip install -r requirements.txt
```

#### zat_servers (zat_bridge)

This package is required only if working with the QT robot.
#### zat_bridge

```
sudo apt install mosquitto mosquitto-clients
pip install paho-mqtt
```

</details>

<br>

## Combined pipeline

To run both (camera and wearable) pipeline, all dependencies should be  installed. 

<br>

## Common packages for both pipelines

Further, the following packages are common for both pipelines. Their dependecies can be installed using the below-mentioned steps:
<details>

<summary> Common packages for both pipelines </summary>

### zat_servers

#### zat_proxy

```
cd $HOME
sudo apt-get install nlohmann-json3-dev
git clone https://github.com/libcpr/cpr.git
cd cpr && mkdir build && cd build
cmake .. -DCPR_USE_SYSTEM_CURL=ON
cmake --build . --parallel
sudo cmake --install .
```

#### zat_http_server

```
cd $HOME
pip install flask
pip install flask_cors
```
---

### zat_user_interface

Before installing the Session Manager UI, make sure the following are available on your machine.

#### System Requirements

| Requirement | Minimum Version | Notes |
|---|---|---|
| Node.js | v18.0.0 | LTS version recommended |
| npm | v9.0.0 | Comes bundled with Node.js |
| Git | any recent version | For cloning the repository |
| A modern browser | Chrome  / Firefox | Required for Plotly rendering |

> **Tip:** You can check your installed versions by running `node -v` and `npm -v` in a terminal.

#### Installing the UI

##### 1. Install npm
```
sudo apt install npm
```

##### 2. Install dependencies for UI
If running the wearable pipeline, navigate to `control panel` 
```
cd zat_ws/src/zat_user_interface/control_panel
```

or, if running the camera pipeline, navigate to `language_learning` and `control panel`
```
cd zat_ws/src/zat_user_interface/language_learning
```

After navigating to the respective folder, do
```
npm install
```
This will install all required packages, including React, Plotly, and routing libraries.

##### 3. Configure the Backend URL

The UI reads the backend server address from a configuration file located at:

```
src/configs/config.js
```

The **backend** in this project refers to the server-side components that provide functionality to the user interface (UI). For example, [zat_servers](../pipeline/Supported_Packages/zat_servers.md) includes `zat_http_server`, which enables communication between the UI and the pipeline through HTTP requests. The UI uses the backend URL to connect to the appropriate server.

Configure BASE_URL with the IP address of the computer running the relevant server and the port on which it listens. If the UI and server run on the same computer, use localhost; otherwise, use the server computer's network IP address. Check the server's startup logs or configuration to determine the correct port.

Open this file and set `BASE_URL` to point to your running backend instance:

```js
export const SERVER_CONFIG = {
  BASE_URL: "http://<YOUR_BACKEND_HOST>:<PORT>"
};
```

For example, if your backend runs locally on port `8000`:

```js
export const SERVER_CONFIG = {
  BASE_URL: "http://localhost:8000"
};
```
> **Note:** If you are running the UI and backend on different machines, use the backend machine's IP address instead of `localhost`.

</details>

<br>

# Troubleshooting

## Colcon build errors

### Error while building zat_ros2_msgs

```
pip install lark catkin_pkg empy==3.3.4
```
```
rm -rf build/ log/ install/
colcon build
```
### Warning: pytest not found

```
pip install pytest
```

## zat_perception

### pyyaml not installed

```
pip install pyyaml
```

### typeguard not installed

```
pip install typeguard
```

## zat_proxy

### Errors installing 'cpr'

In case of errors while installing 'cpr' package such as,
- fatal: destination path 'cpr' already exists and is not an empty path
- mkdir: cannot create directory 'build': File exists
- Cmake Error: The source directory "/home/user" does not appear to contain CMakeLists.txt
- CMake Error: Error processing file: /home/user/cpr/cmake_install.cmake

These errors occurred because the folder 'cpr' and 'build' already exists. Run the following command:

```
cd build
cmake .. -DCPR_USE_SYSTEM_CURL=ON
cmake --build . --parallel
sudo cmake --install .
```

## zat_user_interface

### `npm install` fails with peer dependency errors

Try running with the legacy peer deps flag:
```bash
npm install --legacy-peer-deps
```


To know more about the sensors supported by the project pipeline, refer to [Sensors](../sensors/_index.md) and refer to [Pipeline](../pipeline/_index.md) for instructions on running the pipeline.