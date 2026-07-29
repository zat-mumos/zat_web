---
title: "openbci_pkg"
weight: 1
bookCollapseSection: false
---

# ROS2 package: openbci_pkg


The **openbci_pkg** is the ROS2 package that integrates the OpenBCI sensors to the SensorKoffer. 


## Hardware Setup

The SensorKoffer communicates with the OpenBCI sensors using BrainFlow. The data acquired is then published to ROS2 topics. 


## Requirements & Dependencies

The custom ROS messages required by the *openbci_pkg* are contained in the [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs.git) repository. This is included in the releases. Another dependency is [BrainFlow](https://brainflow.org/) which enables the system to connect to the OpenBCI sensor. The documentation for Brainflow can be found on [BrainFlow's Documentation](https://brainflow.readthedocs.io/en/stable/index.html) webpage. OpenBCI sensor also requires a Bluetooth Low Energy (BLE) Dongle to find and recognize the system to connect to. 

1. zat_ros2_msgs
2. BrainFlow

## Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher
- BrainFlow (5.18.0)

## Installation

**brainflow** can be installed using *pip*.
```
python -m pip install brainflow
```

## Usage

### Sensor Setup

Connect the sensor as mentioned in the previous **<< link to Section (III. Sensors) >>**.


### Run the 'openbci_pkg' package

- Build the workspace as mentioned in **<< link to Section: Building the workspace >>**
- Run the launch file
    ```
    ros2 launch openbci_pkg launch.py
    ```

