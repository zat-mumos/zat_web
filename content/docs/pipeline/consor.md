# SensorKoffer Pipeline

# 2. Consor

Consor stands for 'Connectivity for Sensor Network'. The overall idea of this repository is to act as generalized middleware component mainly designed to connect different sensor drivers with a ROS Node on different modes of communication (such as Bluetooth, WiFi, etc.)
<br>
All supported sensors have a publisher that publishes the sensor data to specific ROS Topics. The steps to install dependencies and set up sensors that are supported by SensorKoffer is mentioned in this section.

## 2.1. Setting up consor
### 2.1.1. Requirements & Dependencies

The Sensorkoffer is tested with [ROS2 Humble](https://docs.ros.org/en/humble/index.html). It can be installed using instructions from the [Installation](https://docs.ros.org/en/humble/Installation.html) page on the official ROS2 Humble documentation.
Another dependency to ensure consor runs as expected is [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs) which contains custom ROS messages that are utlilised by consor. 

1. ROS2 Humble ([Installation Instructions]((https://docs.ros.org/en/humble/Installation.html)))
2. [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs)


### 2.1.2. Setting up ROS workspace & downloading repositories

Here are the instructions to set up the ROS workspace for the pipeline and download repositories that are required to run *ONLY* consor. 
<br><br>
Start by downloading the latest release from the **<< release_link >>**. 
<br>
Then, create a ROS2 workspace. A ROS workspace is a folder or directory with all ROS packages. To know more about ROS workspaces, refer to [Creating a workspace](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html) on the official ROS2 Humble documentation. If the workspace already exists, navigate to the *src* folder within the workspace.<br>

- Create the ROS workspace
    ```
    mkdir -p zat_ws/src
    ```

- Navigate to the src folder
    ```
    cd zat_ws/src
    ```

Move the downloaded contents from the releases page to the *src* folder. 

### 2.1.3. Building the workspace

The workspace should be built before the code can be executed. This can be done by:
```
# Navigate to the home directory
cd

# go to zat workspace
cd zat_ws

# source ROS
source /opt/ros/humble/setup.bash

# build the workspace
colcon build --packages-select zat_irl

# source the workspace
source install/setup.bash
```

#### 2.1.3.1. Troubleshooting
<details>
<summary>If the build fails due to missing ‘vision_msgs’: </summary>

```
sudo apt install ros-humble-vision-msgs
```

</details>

## 2.2. Supported Sensors & ROS2 packages

Each sensor supported by the Sensorkoffer has a ROS2 package. The data acquired from the sensors are published to ROS2 topics. The ROS2 packages for the supported sensors are mentioned below:

| Sensor Name | ROS2 Package Name |
| :---: | :---: |
| eSense | [esense_pkg](./consor_ros2packages/esense_pkg.md)|
| EmotiBit | [emotibit_sdk](./consor_ros2packages/emotibit_sdk.md) |
| OpenBCI | [openbci_pkg](./consor_ros2packages/openbci_pkg.md) |

Refer to the respective sections for instructions on installation and usage.
