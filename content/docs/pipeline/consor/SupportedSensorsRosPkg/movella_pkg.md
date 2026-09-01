---
title: "movella_pkg"
weight: 2
bookCollapseSection: true
---


# ROS2 Package: movella_xSens_dot

This ROS2 package provides an integration mechanism for working with Movella Xsens Dot Sensors and the Proxy server
 
The Movella sensors provide data from the following streams:
- linear acceleration
- angular velocity
- magnetic fields

Each sensor sends 16 numbers:
- Quaternion (x,y,z,w)
- Euler angles (roll, pitch, yaw)
- Acceleration (x,y,z)
- Gyroscope (x,y,z)
- Magnetometer(x,y,z)

## System Requirements
- CPU 64-bit (x86_64) architecture (amd64)
- Internet connectivity (wired or wireless)
- Bluetooth 5.0 or higher (BLE required)

## Hardware Setup
Our setup consist on connecting the Movella Dot sensors throguh bluetooth to the CPU as follows:
1. Long press each Movella Dot sensor to turn it on. The LED will turn on green for 2 seconds.
2. Turn on the NUC. If the sensors were previously connected to the NUC, they will automatically try to connect.
3. Once the sensors are connected to the NUC and ready to use, they will blink green once every 10 seconds.

> [!TIP]
> If you see a different LED behavior during this process, consult the [Xsens DOT  user manual](https://www.xsens.com/support/software-documentation).


## Prerequisites
- Ubuntu 22.04 LTS + ROS2 Humble
- Git installation + Git identity configuration

```
git config --global user.name "Your Full Name"
git config --global user.email "your_email@example.com"
```
- Python 3.8 or higher
- CMake installation
- Movella SDK. This package lets you connect Movella DOT IMU sensors and stream their data (orientation, acceleration, gyroscope, etc.)

## Dependencies
The custom ROS messages required by the *movella_xSens_dot* are contained in the [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs.git) repository. This is included in the releases.
 
## Installation and Usage
### 1. Download Movella SDK
- From [Xsens Software](https://www.xsens.com/support/software-documentation?hsCtaTracking=39d661fa-2ea8-4478-955e-01d0d8885f14%7C3ad1c7d6-9c3a-42e9-b424-5b15b9d0924e) under the Xsens DOT section, in the "Latest stable software - PC" subsection, and clic on the Linux version.
- Unzip the Movella SDK package
### 2. Clone repository
- Go inside the zat_ws/src

```cd zat_ws/src```

- Clone the repo:

```git clone https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/consor.git```


### 3.Install dependencies:

- Navigate to the movella_xsens_dot package directory

```cd movella_xsens_dot```

- Make the movella_dependencies.sh executable

```chmod +x ./movella_dependencies.sh```

- Navigate to the movella_pkg directory

```cd movella_pkg```

- Copy the Movella SDK package here

- Return to movella_xsens_dot package directory and run the bash script 

```
cd ..
./movella_dependencies.sh
```


### 4. Build the ROS2 package:

- Go outside the ~/zat_ws and build the movella package

```colcon build --packages-select movella_pkg```

### 5. Run the launch file with parameters:

```ros2 launch movella_pkg movella_launch```

## Troubleshooting Movella

**"No devices found"**
- Make sure sensors are on and in Bluetooth range
- Check if they're already connected to something else

**"Can't import xdpchandler"**
- You forgot to add `xdpchandler.py` to the movella_Pkg folder