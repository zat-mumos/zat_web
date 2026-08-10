## 3.2. ROS2 packages

### 3.2.1. [zat_games](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_games.git)

**zat_games** is a ROS2 packages which includes the implementation of game logics in the pipeline.It is responsible for managing quiz questions and maintaining the scoring system throughout the gameplay.

##### 3.2.1.1 Dependencies
For the **zat_games** package the dependencies are listed below:
- ROS2 Humble
- zat_ros2_msgs

To install the **ROS2 Humble** dependency follow the steps mentioned in [ROS2 Humble installation](.game.md#####-3.1.1.1-ROS-2-Humble-Installation). And to install **zat_ros2_msgs** follow the steps mentioned in [zat_ros2_msgs installation](./game.md#####-3.1.1.2-zat_ros2_msgs-Installation)

#### 3.2.1.2. Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher

#### 3.2.1.3. Installation

The installation steps are mentioned below. Use **BASH** shell to execute this commands. If the *src* folder does not exist, create one with the step bellow and navigate to it.
```
# create src in the workspace

mkdir -p zat_ws/src
``` 

```
# go to the src folder
cd zat_ws/src
```
Copy or move the *zat_games* package from the downloaded release into the src directory.

#### 3.2.1.4. Build and source the workspace
Once the *zat_games* package has been added to the src directory, build the workspace and source the environment:

```
cd ..
colcon build --packages-select zat_games
source install/setup.bash
```

#### 3.2.1.5. Usage
As a ROS node:
```console
ros2 run zat_games language_learning
```

With ROS launch:
```console
ros2 launch zat_games language_learning.py
```

