---
title: "Wearable Pipeline"
weight: 2
bookCollapseSection: false
---
# Wearable Pipeline

Wearable Pipeline uses the CONSOR repository from ZAT MuMoS to run multiple wearable sensors.

# CONSOR

Consor stands for 'Connectivity for Sensor Network'. The overall idea of this repository is to act as generalized middleware component mainly designed to connect different sensor drivers with a ROS Node on different modes of communication (such as Bluetooth, WiFi, etc.)
<br>
All supported sensors have a publisher that publishes the sensor data to specific ROS Topics. The steps to install dependencies and set up sensors that are supported by SensorKoffer is mentioned in this section.

# Setting up
## Requirements & Dependencies

The Sensorkoffer is tested with [ROS2 Humble](https://docs.ros.org/en/humble/index.html). It can be installed using instructions from the [Installation](https://docs.ros.org/en/humble/Installation.html) page on the official ROS2 Humble documentation.
Another dependency to ensure consor runs as expected is [zat_ros2_msgs](https://github.com/zat-mumos/zat_ros2_msgs) which contains custom ROS messages that are utlilised by consor. 

1. ROS2 Humble ([Installation Instructions](https://docs.ros.org/en/humble/Installation.html))
2. [zat_ros2_msgs](https://github.com/zat-mumos/zat_ros2_msgs)


## Setting up ROS workspace & downloading repositories

Here are the instructions to set up the ROS workspace for the pipeline and download repositories that are required to run the wearable pipeline. 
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

## Building the workspace

The workspace should be built before the code can be executed. This can be done by:
```
# Navigate to the home directory
cd $HOME

# go to zat workspace
cd zat_ws

# source ROS
source /opt/ros/humble/setup.bash

# build the workspace
colcon build

# source the workspace
source install/setup.bash
```

## Running the pipeline

There are 2 ways to run this pipeline.
1. Using only the consor repository packages
    <details>
    <summary> Run each package in CONSOR separately </summary>

        In separate terminals run the following commands:

        ```
        # Launch ROS2 package for esense sensors
        ros2 launch esense_pkg launch.py
        ```

        ```
        # Launch ROS2 package for emotibit sensors
        ros2 launch emotibit_sdk launch.py
        ```

        ```
        # Launch ROS2 package for movella sensors
        ros2 launch movella_pkg launch.py
        ```

        ```
        # Launch ROS2 package for openbci sensors
        ros2 launch openbci_pkg launch.py
        ```
    </details>

2. Using the wearable launch file

    <details>
    <summary> Run all packages by using a single file </summary>

    ```
    ros2 launch zat_launcher wearable_sensor_launch.py
    ```

    This command can also be run with SROS. It is a DDS-Security built into ROS 2. Enabling it authenticates and encrypts traffic between nodes. To know more about SROS, go to [Section: SROS](../../sros/sros.md).

    ```
    # with SROS enabled
    ros2 launch zat_launcher wearable_sensor_launch.py security:=true
    ```
    </details>


This will launch all the ROS2 nodes for acquiring and publishing sensor data. Assuming that the sensors are all connected to the system, the sensor data will be published to the specific ROS2 topics. This can be checked by running the commands:

```
# List available ROS2 topics
ros2 topic list
```

```
# Echo data published to ROS message
ros2 topic echo  <ROS2 topic name>
```

To visualise the data published, UI will have to be run. In separate terminals, run the following commands:

```bash
cd $HOME
cd zat_ws
source install/setup.bash
cd src/zat_servers/zat_http_server/src
python -m zat_http_server.app
```

```bash
cd $HOME
cd zat_ws
source install/setup.bash
cd src/zat_user_interface/control_panel
npm start
```

Refer to the [Supported Packages: zat_launcher](../Supported_Packages/zat_launchers.md) for more information.

# Supported Sensors & ROS2 packages

Each sensor supported by the Sensorkoffer has a ROS2 package. The data acquired from the sensors are published to ROS2 topics. The ROS2 packages for the supported sensors are mentioned below:

| Sensor Name | ROS2 Package Name |
| :---: | :---: |
| EmotiBit | [emotibit_sdk](/docs/pipeline/Supported_Packages/ZAT-Wearables/emotibit_sdk.md)|
| eSense | [esense_pkg](/docs/pipeline/Supported_Packages/ZAT-Wearables/esense_pkg.md)|
| OpenBCI | [openbci_pkg](./docs/pipeline/Supported_Packages/ZAT-Wearables/openbci_pkg.md) |
| Movella | [movella_pkg](./docs/pipeline/Supported_Packages/ZAT-Wearables/movella_pkg.md) |


Refer to the respective sections for instructions on installation and usage. The EmotiBit sensor in combination with [zat_stress](../Supported_Packages/zat_stress.md) package, can be used for stress detection and prediction.


# Troubleshooting
<details>
<summary>If the build fails due to missing ‘vision_msgs’: </summary>

```
sudo apt install ros-humble-vision-msgs
```

</details>
