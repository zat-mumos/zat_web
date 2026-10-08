---
title: "ZAT Perception"
weight: 2
bookCollapseSection: false
---

# ROS2 package: [zat_perception](https://github.com/zat-mumos/zat_perception.git)

This package includes all the ROS2 nodes related to perception. It has three main nodes which are used in this pipeline
1. **zat_face_feature_detector**
    - ROS2 node for detecting facial features
2. **zat_human_state_estimator**
    - ROS2 node for estimating user engagement and recognizing emotions
3. **zat_pose_estimator**
    - ROS2 node for estimating user pose

## Dependencies
- ROS2 Humble
- zat_ros2_msgs
- librealsense2


To install the **ROS2 Humble** dependency follow the steps mentioned in [ROS2 Humble installation](https://docs.ros.org/en/humble/Installation.html).

To install **zat_ros2_msgs** follow theses steps: 
- Move the **zat_ros2_msgs** package to the src folder from the downloaded release or Git clone with the comand bellow:
    ```
    # navigate to work space
    cd $HOME
    cd zat_ws/src

    # git clone the package
    git clone https://github.com/zat-mumos/zat_ros2_msgs.git
 
    ```
 To install librealsense2 follow the steps mentioned in [librealsense2 installation](https://github.com/realsenseai/librealsense/blob/master/doc/distribution_linux.md)

## Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher

## Installation

To install Realsense hardware follow the instruction given in the official page

To install ROS wrapper for Realsense
```
sudo apt install ros-humble-realsense2-camera
```

The installation steps are mentioned below. Use **BASH** shell to execute this commands.If the *src* folder does not exist, create one with the step bellow and navigate to it.
```
# create src in the workspace

mkdir -p zat_ws/src
``` 

```
# go to the src folder
cd zat_ws/src
```
Copy or move the *zat_perception* package from the downloaded release into the src directory.
<br>
The *zat_perception* package requires additional Python dependencies. Install them by running the following command:

```
# to install python dependencies
cd zat_perception
pip install -r requirements.txt
cd ..
```
## Build and source the workspace
Once the *zat_perception* package has been added to the src directory and the dependencies has been installed, build the workspace and source the environment:

```
# build and source the workspace
cd $HOME
cd zat_ws
colcon build
source install/setup.bash
```

## Usage

To run the zat_perception nodes, the RealSense camera must always be launched first.

Launch the realsense camera:
```
ros2 launch realsense2_camera rs_launch.py camera_name:=cam_1 serial_no:=_<camera_id>

```
{{< hint info >}}
Update the `serial_no` according to your camera's serial number (It could be found on the Realsense camera)
{{< /hint >}}

### 1. **zat_face_feature_detector**

To run the `zat_face_feature_detector` node, follow the steps below. This node is used to detect facial features of a person.

Using launch file:
```
ros2 launch face_feature_detector.py

```


As a ROS node:

```
ros2 run zat_face_feature_detector face_feature_detector
```

### 2. **zat_human_state_estimator**

To run the `zat_human_state_estimator` node, follow the steps below. This node is used to detect the emotion of a person.

```
ros2 run zat_human_state_estimator emotion_recognition
```

### 3. **zat_pose_estimator**

To run the `zat_pose_estimator` node, follow the steps below. This node is used to detect the pose of a person.

```
ros2 run zat_pose_estimator pose_estimator
```

