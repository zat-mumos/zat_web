---
title: "System Setup"
weight: 1
bookCollapseSection: true
---

<!-- # System Setup -->

This section covers instructions to setup the pipeline for this project on a new system.


# System requirements

- CPU 64-bit (x86_64) architecture (amd64)
- Ubuntu 22.04 LTS cleanly installed with full desktop version
- Internet connectivity (wired or wireless)
- Bluetooth 5.0 or higher (BLE required)
- Administrator or **sudo** access to the system

# Prerequisites
- Git installation + Git identity configuration:

```
git config --global user.name "Your Full Name"
git config --global user.email "your_email@example.com"
```

To verify the configuration use:
```
git config --global -list
```
- Python 3.7 or higher + pip installation. Check the version with the following command:

```
python3 --version
sudo apt install python3-pip
```
- CMake installation

```
sudo apt install cmake
```
- ROS 2 Humble. Check distribution with:
```
echo $ROS_DISTRO
```
> [!TIP]
> The instructions to install ROS2 Humble is on the [Installation](https://docs.ros.org/en/humble/Installation.html) page on the official ROS2 Humble documentation.


# SSH setup
1. Generate SSH key for git
2. Print the public key and copy it on the git ssh settings
3. Verify in using:
```
ssh -T git@git.inf.h-brs.de
```

# Clone Repository (ZAT-Launcher)
- Create a workspace folder (e.g. `zat_ws`)

```
mkdir -p zat_ws/src && cd zat_ws/src
```

- Create the zat-launcher repository (through HTTPS)
```
git clone 'https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_launcher.git'
```

# Installation

Follow the instructions to setup the system to run the complete pipeline.

## Setup ROS2 packages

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

```bash
# The script clones all seven sibling repositories alongside it and installs the Python requirements.
./dependencies.sh. 
```

<details>

<summary> To manually clone the repositories instead, run the commands: </summary>


The below-mentioned commands are run by `dependencies.sh`. To manually clone the repositories, run them using the below commands:
```bash
cd ..
git clone git@git.inf.h-brs.de:zat-rhein-ruhr/mumos/zat_ros2_msgs.git
git clone git@git.inf.h-brs.de:zat-rhein-ruhr/mumos/zat_perception.git
git clone git@git.inf.h-brs.de:zat-rhein-ruhr/mumos/zat_servers.git
git clone git@git.inf.h-brs.de:zat-rhein-ruhr/mumos/zat_user_interface.git
git clone git@git.inf.h-brs.de:zat-rhein-ruhr/mumos/zat_games.git
git clone git@git.inf.h-brs.de:zat-rhein-ruhr/mumos/consor
git clone git@git.inf.h-brs.de:zat-rhein-ruhr/mumos/zat_rag
git clone git@git.inf.h-brs.de:zat-rhein-ruhr/mumos/zat_saver
cd zat_launcher
pip install -r requirements.txt
```

</details>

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

At this stage, all dependent repositories are downloaded and setup. However, other dependencies specific to each ROS2 package is not installed. Follow instructions in next section to install other dependencies.

## Install ROS2 package specific dependencies

The entire pipeline can be run in 3 ways: 
1. camera scenario pipeline
2. wearable scenario pipeline
3. full pipeline (both camera & wearable)

<br>

1. To run only wearable scenario pipeline, ensure the dependencies for the following packages are installed:

    <details>
    <summary> Suppored packages for wearable scenario pipeline </summary>

    ### consor

    Consor is a repository which comprises of all sensor related ROS2 packages. To know more about the sensors, refer to << link to Sensors >>. Supported sensors are eSense, Movella and EmotiBit sensors.

    To install sensor dependencies follow the steps below:

    ```
    cd $HOME
    cd zat_ws/src/consor/Sensors
    ```

    > [!NOTE]
    > For Movella sensors you need to download the [Movella SDK](https://www.xsens.com/support/software-documentation). If you are not familiarized with Movella, check the [Movella Documentation](../pipeline) before running the `all sensor dependencies` or `Movella dependencies`.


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

<br>

2. To run only camera scenario pipeline, ensure the dependencie for the following packages are installed:

    <details>

    <summary> Supported packages for camera scenario pipeline </summary>

    ### zat_perception

    ```
    # To register the server’s public key
    sudo mkdir -p /etc/apt/keyrings
    curl -sSf https://librealsense.intel.com/Debian/librealsense.pgp | sudo tee /etc/apt/keyrings/librealsense.pgp > /dev/null

    # to install HTTPS support
    sudo apt-get install apt-transport-https

    # to install REalSense drivers and libraries
    sudo apt update
    sudo apt install librealsense2-dkms
    sudo apt install librealsense2=2.55.1-0~realsense.12474

    # to install ROS wrapper for RealSense
    sudo apt install ros-humble-realsense2-camera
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


    #### zat_bridge

    ```
    sudo apt install mosquitto mosquitto-clients
    pip install paho-mqtt
    ```

    </details>

<br>

3. To run both pipeline, camera and wearable scenario dependencies should be installed. 

<br>

Further, the following packages are common for both scenarios. Their dependecies can be installed using the below-mentioned steps:
<details>

<summary> Common packages for both scenarios </summary>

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
python -m build
cd dist
pip install zat_http_server-0.0.1-py3-none-any.whl
zat_http_server
```

### zat_user_interface

```
sudo apt install npm
```

</details>

<br>

To know more about the sensors supported by the project pipeline, refer to **<< link to Section III: Sensors >>** and refer to **<< link to Section IV: Pipeline >>** for instructions on running the pipeline.