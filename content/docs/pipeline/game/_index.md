---
title: "Camera Pipeline"
weight: 1
bookCollapseSection: false
---

# Camera Pipeline
The camera pipeline uses multiple packages from the ZAT MuMoS repostiory to run a German language learning game. 

# Language Learning Game

The Language Learning Game is part of the ZAT repository  and is designed to help users learn German through gameplay with the QT Robot. The game presents learners with multiple choice questions allowing them to test their language skills and get feedback from the QT robot. 

The section below outlines the steps required to set up and run the Language Learning Game pipeline.

# Setting up

## Requirements & Dependencies

Before running the Language Learning Game, ensure that the following dependencies are installed on your system.

## Dependencies
1. ROS2 Humble
2. zat_ros2_msgs
3. npm
4. librealsense2

### ROS 2 Humble Installation

ROS 2 Humble serves as the middleware for communication between the different components of the system. Follow the official ROS 2 Humble installation guide to install it on your machine:

- [ROS 2 Humble Documentation](https://docs.ros.org/en/humble/index.html)
- [Installation Guide](https://docs.ros.org/en/humble/Installation.html)

### zat_ros2_msgs Installation

[zat_ros2_msgs](https://github.com/zat-mumos/zat_ros2_msgs) contains the custom ROS 2 message definitions used by the Language Learning Game. You can download the repository as it is avilable in the release and move it to your workspace or you could git clone and build this repository in your ROS 2 workspace before running the game.

### npm Installation

The frontend applications (Student Game Interface and Teacher Control Panel) are built using React and require **npm** for dependency management and development.

Install npm using:

```bash
sudo apt install npm
```
### librealsense2 Installation
librealsense2 is a ROS wrapper for the Realsense camera. To install the package, follow the instructions provided in the official documentation: 
- [Installation](https://docs.ros.org/en/humble/p/librealsense2/doc/installation.html)

## Setting up ROS workspace & downloading repositories

Here are the instructions for setting up the ROS workspace and downloading the repositories required to run the pipeline

<br><br>
Start by downloading the latest release from the **<< release_link >>**. 
<br>

Follow the instructions below to setup the ROS2 workspace after downloading the latest release:

1. Create a workspace with source folder:

```bash
mkdir zat_ws/src

```

If the *src* folder already excists navigate to it

2. Navigate to the *src* folder:

```bash
cd  zat_ws/src

```
 3. Move the downloaded relase into the *src* folder

 ## Building the workspace

After installing the dependencies and moving the release into the workspace the next step is to build the workspace, to do that follow the steps given bellow:
1. Navigate to the zat ws
```bash
cd zat_ws
```
2. Source ROS2
```bash
source /opt/ros/humble/setup.bash
```

3. Build the ROS2 packages
```bash
colcon build
```
4. Source the workspace
```bash
source install/setup.bash
```
## Running the Pipeline

### 1. To run the pipeline follow the bellow commands:

```bash
# To launch the pipeline

ros2 launch zat_launcher camera_sensor_launch.py
```

### 2. To start the backend

```bash
cd $HOME
cd zat_ws/src/zat_http_server/src/zat_http_server
python app.py
```

### 2. To start the control panel webpage:
```bash
cd $HOME
cd zat/src/zat_user_interface/control_panel/

# Run install only if running the first time

npm install

# To launch the control panel webpage

npm start

```
### 3. To start the student's language learning webpage:

```bash
cd $HOME
cd zat/src/zat_user_interface/language_learning/

# Run install only if running the first time

npm install

# To launch the language learning webpage

npm start

```

## Game Scenario
To learn how to play the language learning game and navigate the frontend during gameplay, read the [Language learning game scenario](./docs/scenarios/language_learning_scenario/_index.md)

## Troubleshooting

- **If the build fails due to missing ‘vision_msgs’**: 
    ```
    sudo apt install ros-humble-vision-msgs
    ```

## ROS2 packages

The list of ROS2 packagaes used in this pipeline includes:
1. [zat_games](./docs/pipeline/Supported_Packages/zat_games.md)
2. [zat_user_interface](./docs/pipeline/Supported_Packages/zat_user_interface.md)
3. [zat_rag](./docs/pipeline/Supported_Packages/zat_rag.md)
4. [zat_perception](./docs/pipeline/Supported_Packages/zat_perception.md)
5. [zat_servers](./docs/pipeline/Supported_Packages/zat_servers.md)