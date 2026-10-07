---
title: "ZAT Servers"
weight: 2
bookCollapseSection: false
---

# ROS2 package: [zat_servers](https://github.com/zat-mumos/zat_servers.git)

**zat_servers** is a ROS 2 package includes the servers and proxies used in this pipeline. 
This package includes:
1. **zat_http_server** 
  - A flask web server
2. **zat_bridge** 
  - This package creates a bridge between ROS1 and ROS2 using a MQTT broker.
3. **zat_proxy** 
  - A proxy between the flask server and ROS2

## Dependencies
- ROS2 Humble
- zat_ros2_msgs

To install the **ROS2 Humble** dependency follow the steps mentioned in [ROS2 Humble installation](https://docs.ros.org/en/humble/Installation.html). 
 
 To install **zat_ros2_msgs** follow theses steps:
 
 Move the **zat_ros2_msgs** package to the src folder from the downloaded release or Git clone with the comand bellow:
 
 ```
 # navigate to work space
 cd $HOME
 cd zat_ws/src

 # git clone the package
 git clone https://github.com/zat-mumos/zat_ros2_msgs.git
 
 ```


## Installation

The installation steps are mentioned below. Use **BASH** shell to execute this commands.If the *src* folder does not exist, create one with the step bellow and navigate to it.
```
# create src in the workspace

mkdir -p zat_ws/src
``` 

```
# go to the src folder
cd zat_ws/src
```
Copy or move the **zat_servers** package from the downloaded release into the src directory.

The package includes additional dependeincies for the *http_server* node, *zat_bridge* node and *zat_proxy* node. Follow the step bellow to install the requirements:

1. **To install the http_server dependencies**

To install the **http_server** node dependencies follow the steps mentioned bellow:

```
cd zat_ws/src/zat_servers/zat_http_server
python -m build
cd dist
pip install zat_http_server-0.0.1-py3-none-any.whl
zat_http_server

```

3. **To install zat_bridge dependencies**

To install the **zat_bridge** dependencies, follow the steps mentioned bellow:

To install Mosquitto (MQTT) Broker:

```
  sudo apt install mosquitto mosquitto-clients

```
To install Paho-MQTT client:

```
pip install paho-mqtt
```
4. **To install zat_proxy dependencies**

To install **zat_proxy** dependencies follow the steps mentioned below:


To install nlohmann-json (JSON for Modern C++):

```
  sudo apt-get install nlohmann-json3-dev

```

To install cpr (C++ Requests: Curl for People):

```
  cd $HOME
  git clone https://github.com/libcpr/cpr.git
  cd cpr && mkdir build && cd build
  cmake .. -DCPR_USE_SYSTEM_CURL=ON
  cmake --build . --parallel
  sudo cmake --install .

```

## Build and source the workspace

Follow the beloow mentioned steps to build and source the workspace after installing all dependenciies.

```
# build and source the workspace
cd $HOME
cd zat_ws
colcon build
source install/setup.bash
```

## 3.2.5.4 Usage
### 1. To run zat_proxy

As a ROS node:
```
ros2 run zat_proxy python_proxy
```

With ROS launch:
```
ros2 launch zat_proxy ros_http_proxy.py
```

### 2. To run zat_http_server

```
cd $HOME
cd zat_ws/src/zat_http_server/src
python -m zat_http_server.app
```
### 3. To run zat_bridge

To enable and start the MQTT server

```
sudo systemctl enable mosquitto
sudo systemctl start mosquitto

```

To run ROS1 bridge:

```
rosrun zat_mqtt_ros1 zat_mqtt_ros1.py

```

To run ROS2 bridge:

```
 ros2 run zat_mqtt_ros2 zat_mqtt_ros2

```