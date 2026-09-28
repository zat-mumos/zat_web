---
title: "Combined Pipeline"
weight: 2
bookCollapseSection: false
---

# Combined Pipeline

This combined pipeline launches both the wearable pipeline and camera pipeline together. The figure beloow shows the basic idea of the pipelines.

{{< figure src="/images/pipeline.png" alt="Abstract structure of the pipeline" >}}

In the figure the Sensors includes all the wearable sensors as well as the camera.


# Dependencies
1. ROS2 Humble
2. zat_ros2_msgs
3. npm
4. librealsense2

## ROS 2 Humble Installation

ROS 2 Humble serves as the middleware for communication between the different components of the system. Follow the official ROS 2 Humble installation guide to install it on your machine:

- [ROS 2 Humble Documentation](https://docs.ros.org/en/humble/index.html)
- [Installation Guide](https://docs.ros.org/en/humble/Installation.html)

## zat_ros2_msgs Installation

[zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs) contains the custom ROS 2 message definitions used by the Language Learning Game. You can download the repository from the  release and move it to your workspace or you could git clone and build this repository in your ROS 2 workspace before running the game.

## npm Installation

The frontend applications (Student Game Interface and Teacher Control Panel) are built using React and require **npm** for dependency management and development.

Install npm using:

```
sudo apt install npm
```
## librealsense2 Installation
librealsense2 is a ROS wrapper for the Realsense camera. To install the package, follow the instructions provided in the official documentation: 
- [Installation](https://github.com/realsenseai/librealsense/blob/master/doc/distribution_linux.md)

# Setting up ROS workspace & downloading repositories

Here are the instructions for setting up the ROS workspace and downloading the repositories required to run the pipeline

Start by downloading the latest release from the « release_link ».

Follow the instructions below to setup the ROS2 workspace after downloading the latest release (if the workspace is already setup just move the downloaded reales to the `src` folder and move to [building_the_ workspace](./_index.md#building-the-workspace) :

1. Create a workspace with source folder:
```
# create src in the workspace

mkdir -p zat_ws/src
``` 
2. Navigate to the `src` folder
```
# go to the src folder
cd zat_ws/src
```
3. Move the downloaded relase into the src folder

# Building the workspace

After installing the dependencies and moving the release into the workspace the next step is to build the workspace, to do that follow the steps given bellow:

1. Navigate to the zat_ws
```
cd $HOME
cd zat_ws
```
2. Source ROS2
```
source /opt/ros/humble/setup.bash
```

3. Build the ROS2 packages
```
colcon build
```
4. Source the workspace
```
source install/setup.bash
```

# Launch the pipeline

Run the commands bellow to launch the combined pipeline

Note: For every new terminal, make sure to navigate to the workspace `zat_ws` and source it with this command `source install/setup.bash`


## HTTP server
 To run the HTTP server run this command in a terminal:

 ```
 cd $HOME
 cd zat_ws/src/zat_servers/zat_http_server/src
 python -m zat_http_server.app
 ```
## RealSense camera
To launch the Realsense camera run this command in a new terminal:
```
cd $HOME
cd zat_ws/
source install/setup.bash
ros2 launch realsense2_camera rs_launch.py camera_name:=cam_1 serial_no:=_<camera_id>
```
{{< hint info >}}
Update the `serial_no` according to your camera's serial number (It could be found on the Realsense camera)
{{< /hint >}}

Example:
```
ros2 launch realsense2_camera rs_launch.py camera_name:=cam_1 serial_no:=_234222303363
```

## Launch file
To run the launch file (after building and sourcing the workspace) use the bellow command in a new terminal:

```
cd $HOME
cd zat_ws/
source install/setup.bash
ros2 launch zat_launcher pipeline.py
```

## Control panel Interface
1. If you are running the control pannel interface for the **first time** please install it with the command bellow

```
cd $HOME
cd zat_ws/src/zat_user_interface/control_panel/
npm install
```
In case of dependency problems try:
```
npm install --force
```

2. After installing once you can run the bellow comman to start the interface:

```
# navigate to the repository
cd $HOME
cd zat_ws/src/zat_user_interface/control_panel/

# start the interface
npm start
```
## Language-learning game interface
1. If you are running the language learning game interface for the **first time** please install it with the command bellow

```
cd $HOME
cd zat_ws/src/zat_user_interface/language_learning/
npm install
```
In case of dependency problems try:
```
npm install --force
```

2. After installing once you can run the bellow comman to start the interface:

```
# navigate to the repository
cd $HOME
cd zat_ws/src/zat_user_interface/language_learning/

# start the interface
npm start
```
> [!NOTE]
>The language_learning intgerface will be a blank screen when initialised, Once the game is started from the controll >panel, the questions will be displayed


# Troubleshooting

- **If the build fails due to missing ‘vision_msgs’**: 
    ```
    sudo apt install ros-humble-vision-msgs
    ```

# List of Packages

This table lists the packages used in the combined pipeline. For more information about each package, click on its name in the table to visit the corresponding package webpage.

| Repository | Role |
|---|---|
| [zat_perception](./docs/pipeline/Supported_Packages/zat_perception.md) | Face features, pose, emotion, and engagement estimation |
| [zat_servers](./docs/pipeline/Supported_Packages/zat_servers.md) | HTTP server, ROS1↔ROS2 bridge, and proxy node |
| [zat_user_interface](./docs/pipeline/Supported_Packages/zat_user_interface.md) | Control panel and language-learning game front ends |
| [zat_games](./docs/pipeline/Supported_Packages/zat_games.md) | Quiz logic and scoring for the language-learning game |
| [zat_rag](./docs/pipeline/Supported_Packages/zat_rag.md) | Retrieval-augmented feedback on learner answers |
| [emotibit_sdk](./docs/pipeline/Supported_Packages/ZAT-Wearables/emotibit_sdk.md) | ROS2 package that integrates the EmotiBit sensors to the pipeline |
| [esense_pkg](./docs/pipeline/Supported_Packages/ZAT-Wearables/esense_pkg.md) | ROS2 package that integrates the eSense sensors to the pipeline |
| [movella_pkg](./docs/pipeline/Supported_Packages/ZAT-Wearables/movella_pkg.md) | ROS2 package that integrates the Movella sensors to the pipeline |
| [openbci_pkg](./docs/pipeline/Supported_Packages/ZAT-Wearables/openbci_pkg.md) | ROS2 package that integrates the OpenBCI to the pipeline |
| [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs.git) | Custom ROS message definitions shared across the pipeline |

{{< hint info >}}
`zat_saver` (rosbag recording) is also cloned as a dependency — see the Saver Panel documentation for its web control panel.
{{< /hint >}}
