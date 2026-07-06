## 3.2. ROS2 packages

### 3.2.3. [zat_rag](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_rag.git)

This package includes Retrieval-Augmented Generation for language learning scenario. This package is used to give feedback to the students based on their answers

#### 3.2.3.1 Dependencies
 - ROS2 Humble
 - zat_ros2_msgs

 To install the ROS2 Humble dependency follow the steps mentioned in [ROS2 Humble installation](.game.md#####-3.1.1.1-ROS-2-Humble-Installation). And to install `zat_ros2_msgs` follow the steps mentioned in [zat_ros2_msgs installation](./game.md#####-3.1.1.2-zat_ros2_msgs-Installation)

 #### 3.2.3.2 Python dependencies

To install the python dependencies of the package run the command bellow
```
cd zat_ws/src/zat_rag
pip install -r requirements.txt

```

 #### 3.2.3.3. Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher

#### 3.2.3.4 Installation

To clone the repository

```
# go to src in the workspace
cd zat_ws/src
# git clone the repository in src folder (if not already done)
git clone https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_rag.git
```
```
To build and source the workspace

cd ..
colcon build --packages-select zat_rag
source install/setup.bash
```
#### 3.2.3.5 Usage

To test RAG without ROS, run the below command:

```
python -m zat_rag.rag.llm_manager

```
To run the ROS node

```
ros2 run zat_rag rag
```

TO run the package with ROS launch

```
ros2 launch zat_rag rag.py

```