## 3.2. ROS2 packages

### 3.2.4. [zat_perception](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_perception.git)

This package includes all the ROS2 nodes related to perception. It has three main nodes which are used in this pipeline
1. zat_face_feature_detector: ROS 2 nodes for detecting facial features
2. zat_human_state_estimator: ROS 2 node for estimating user engagement and recognizing emotions
3. zat_pose_estimator: ROS 2 nodes for estimating user pose

##### 3.2.4.1 Dependencies
- ROS2 Humble
- zat_ros2_msgs
- librealsense2
To install the ROS2 Humble dependency follow the steps mentioned in [ROS2 Humble installation](.game.md#####-3.1.1.1-ROS-2-Humble-Installation), to install `zat_ros2_msgs` follow the steps mentioned in [zat_ros2_msgs installation](./game.md#####-3.1.1.2-zat_ros2_msgs-Installation) and to install librealsense2 follow the steps mentioned in [librealsense2 installation](./game.md#####-3.1.1.4-librealsense2-Installation)

#### 3.2.4.2. Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher

#### 3.2.4.3. Installation

To install Realsense hardware follow the instruction given in the official page

To install ROS wrapper for Realsense
```
sudo apt install ros-humble-realsense2-camera
```
The installation steps are mentioned below. Use **BASH** shell to execute this commands

```
# go to src in the workspace

mkdir -p zat_ws/src
cd zat_ws/src
```
```
# git clone the repository in src folder (if not already done)
git clone https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_perception.git
```
```
# to install python dependencies
cd zat_perception
pip install -r requirements.txt
cd ..
```

```
# build and source the workspace

cd ..
colcon build --packages-select zat_perception
source install/setup.bash
```

#### 3.2.4.4 Usage

To run the zat_perception nodes, the RealSense camera must always be launched first.

Launch the realsense camera:
```console
ros2 launch realsense2_camera rs_launch.py camera_name:=cam_1 serial_no:=_234222303363

```
1. **zat_face_feature_detector**

To run the `zat_face_feature_detector` node, follow the steps below. This node is used to detect facial features of a person.

Using launch file:
```
ros2 launch face_feature_detector.py

```


As a ROS node:

```console
ros2 run zat_face_feature_detector face_feature_detector
```

2. **zat_human_state_estimator**

To run the `zat_human_state_estimator` node, follow the steps below. This node is used to detect the emotion of a person.

```console
ros2 run zat_human_state_estimator emotion_recognition
```

3. **zat_pose_estimator**

To run the `zat_pose_estimator` node, follow the steps below. This node is used to detect the pose of a person.

```console
ros2 run zat_pose_estimator pose_estimator
```

