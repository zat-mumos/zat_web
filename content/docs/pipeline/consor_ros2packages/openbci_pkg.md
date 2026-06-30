## 2.2. Supported Sensors & ROS2 packages

### 2.2.3. ROS2 package: openbci_pkg


The **openbci_pkg** is the ROS2 package that integrates the OpenBCI sensors to the SensorKoffer. 


#### 2.2.2.1. Hardware Setup

The SensorKoffer communicates with the OpenBCI sensors using BrainFlow. The data acquired is then published to ROS2 topics. 


#### 2.2.2.2. Requirements & Dependencies

The custom ROS messages required by the *openbci_pkg* are contained in the [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs.git) repository. This is included in the releases. Another dependency is [BrainFlow](https://brainflow.org/) which enables the system to connect to the OpenBCI sensor. The documentation for Brainflow can be found on [BrainFlow's Documentation](https://brainflow.readthedocs.io/en/stable/index.html) webpage. OpenBCI sensor also requires a Bluetooth Low Energy (BLE) Dongle to find and recognize the system to connect to. 

1. zat_ros2_msgs
2. BrainFlow

#### 2.2.2.3. Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher
- BrainFlow (5.18.0)

#### 2.2.2.4. Installation

**brainflow** can be installed using *pip*. 
    ```
    python -m pip install brainflow
    ```

#### 2.2.2.5. Usage

##### 2.2.2.5.2. Run the 'openbci_pkg' package

- Build the workspace as mentioned in **<< link to Section: Building the workspace >>**
- Run the launch file
    ```
    ros2 launch openbci_pkg launch.py
    ```

