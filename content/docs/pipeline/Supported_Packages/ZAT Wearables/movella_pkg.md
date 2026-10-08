---
title: "Movella"
weight: 2
bookCollapseSection: false
---


# ROS2 Package: movella_xSens_dot

This ROS2 package provides an integration mechanism for working with Movella Xsens Dot Sensors and the Proxy server. It is included in the [consor](https://github.com/zat-mumos/consor) repository.
 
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
The custom ROS messages required by the *movella_xSens_dot* are contained in the [zat_ros2_msgs](https://github.com/zat-mumos/zat_ros2_msgs.git) repository. This is included in the releases.

## Movella First Connection

> [!TIP]
> Skip to the next section if you have already connected Movella DOT to your system.

### 1. Download Movella SDK
- From [Xsens Software](https://www.xsens.com/support/software-documentation) under the Xsens DOT section, in the "Latest stable software - PC" subsection, and click on the Linux version

    {{<figure src="/images/MovellaSDK_Webpage.png" alt="Webpage for Movella SDK">}}

- Extract the Movella SDK package
- Run `sudo ./< PC SDK Install Script Name >.sh`
- Install extra dependencies using: 
    ```
    sudo apt-get install build-essential curl cmake libgfortran4 libxcb-xkb-dev libcurl4-openssl-dev libbluetooth-dev
    ```
- Copy your Movella SDK so that the directory structure looks as follows:

    ```
    zat_ws/src/consor/Sensors/movella_xSense_dot/movella_pkg/
    ├── launch/              
    ├── movella_pkg/
    │   ├── __init__.py
    │   ├── imu_batch_node.py
    │   ├── my_node.py
    │   ├── publisher_node_test.py
    │   └── (ADD MOVELLA SDK FILES HERE!)
    ├── resource/              
    ├── movella_dependencies.sh  
    ├── package.xml
    ├── setup.cfg
    ├── setup.py
    ```
- For more information refer to [Movella DOT PC SDK Guide](https://base.xsens.com/s/article/Movella-DOT-PC-SDK-Guide?language=en_US)

### 2. Connect Movella DOT to Your PC via Bluetooth
- Turn on the device by pressing and holding the power button on the Movella DOT for about five seconds until the light turns green for two seconds
- After turning the device on, it will start blinking yellow one time per second showing it is ready to connect
- Make sure the Bluetooth on your PC is turned on
- Run the provided SDK sample scripts to handle the BLE scanning, pairing, and handshake data streams

## Hardware Setup
Our setup consist on connecting the Movella Dot sensors throguh Bluetooth to the PC as follows:
1. Long press each Movella Dot sensor to turn it on. The LED will turn on green for two seconds
2. Turn on the PC and ensure the Bluetooth is turned on
3. Follow the 'Installation and Usage' section to connect your Movella DOT to your PC. When the sensors are connected and ready for use, they will blink green once every 10 seconds

> [!TIP]
> If you see a different LED behavior during this process, consult the **Xsens DOT  user manual** which can be found on the [Xsens webpage](https://www.xsens.com/support/software-documentation). Refer to the [Movella](docs/sensors/movella/#sensors-setup-and-error-handling) page in [Sensors](docs/sensors/_index.md) section for information on finding the user manual.

 
## Installation and Usage

### 1. Clone repository
- Go inside the `zat_ws/src`

```
cd zat_ws/src
```

- Clone the repo:

```
git clone https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/consor.git
```


### 2.Install dependencies:

- Navigate to `movella_pkg` package directory

```
cd consor/Sensors/movella_xsens_dot/movella_pkg
```

- Make the `movella_dependencies.sh` executable

```
chmod +x ./movella_dependencies.sh
```

- Navigate to the `movella_pkg` directory

```
cd movella_pkg
```

- Ensure that the Movella SDK package is here

- Return to `movella_xsens_dot` package directory and run the bash script 

```
cd ..
./movella_dependencies.sh
```


### 3. Build the ROS 2 package:

- Navigate to the `~/zat_ws` and build the movella package

```
cd ~/zat_ws
colcon build --packages-select movella_pkg
```

### 4. Run the launch file with parameters:

```
ros2 launch movella_pkg movella_launch
```

## Troubleshooting Movella

**"No devices found"**
- Make sure sensors are on and in Bluetooth range
- Check if they are already connected to something else

**"Can't import xdpchandler"**
- You forgot to add `Movella SDK` to the `movella_pkg/movella_pkg` folder