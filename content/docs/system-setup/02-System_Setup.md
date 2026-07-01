# System Setup

This section covers instructions to setup the pipeline for this project on a new system.


## System requirements

The CPU should be 64-bit (x86_64) architecture (amd64). The system should have Ubuntu 22.04 LTS cleanly installed with full desktop version. The system should be capable of connecting to the internet (either wired or wireless). The system must support Bluetooth 5.0 or higher (BLE required). Administrator or **sudo** access to the system must be provided.

## Prerequisites

Before starting, ensure that the *python* version installed is 3.7 or higher. 
```
python3 --version
```
ROS2 Humble, pip and CMake must also be installed. The instructions to install ROS2 Humble is on the [Installation](https://docs.ros.org/en/humble/Installation.html) page on the official ROS2 Humble documentation.
```
# Check if ROS2 Humble is installed
echo $ROS_DISTRO
```
To install pip and CMake, run the following commands in the terminal:
```
sudo apt install python3-pip
sudo apt install cmake
```

<!-- ## Sensor Dependencies

These are the steps for installing all the sensor dependencies:

```
cd src/consor/Sensors
chmod +x sensor_dependencies.sh
./sensor_dependencies.sh
``` -->

<!-- (_Do not give sudo access to the shell scripts!_) -->


<!-- ## Python Virtual Environment

- Create a new virtual environment (for e.g. `zat_venv`): `python3 -m venv zat_venv`
- Activating the environment: `source zat_venv/bin/activate`
- The new virtual enviroment would not have pip: `pip install --upgrade pip` -->

To know more about the sensors supported by the project pipeline, refer to **<< link to Section III: Sensors >>**. There are detailed instructions on installing the sensor-specific dependencies in **<< link to Section IV: ZAT Pipeline >>**.

<!-- 
## Clone Repository (ZAT-Launcher [readme](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_launcher/-/blob/main/README.md?ref_type=heads))

- Create a workspace folder (for e.g. `zat_ws`): `mkdir -p zat_ws/src && cd zat_ws/src`

- Clone the `zat-launcher` repository (through HTTPS):
```
git clone 'https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_launcher.git'

```

## Installation

- Follow  the zat-launcher [README](../../../zat_launcher/README.md) to install the dependencies and build the project 

### For running all the sensor dependencies installation:

```
cd src/consor/Sensors
chmod +x sensor_dependencies.sh
./sensor_dependencies.sh
```

(_Do not give sudo access to the shell scripts!_)

### For running _ONLY_ the Movella xSens DOT sensor installtion:
```
cd src/consor/Sensors
chmod +x sensor_dependencies.sh
./sensor_dependencies.sh movella
```


### For running _ONLY_ the eSense sensor installtion:
```
cd src/consor/Sensors
chmod +x sensor_dependencies.sh
./sensor_dependencies.sh esense
```

### For running _ONLY_ the EmotiBit sensor installtion:
```
cd src/consor/Sensors
chmod +x sensor_dependencies.sh
./sensor_dependencies.sh emotibit
```

### For running _ONLY_ the OpenBCI sensor installtion:
```
cd src/consor/Sensors
chmod +x sensor_dependencies.sh
./sensor_dependencies.sh openbci
```



## Build the Project

### Source the ROS2 Humble if not added in the bashrc:

`source /opt/ros/humble/setup.bash`
- Build the project using `colcon build` (_outside the workspace!_)

- **If the build fails due to missing ‘vision_msgs’**

Try: `sudo apt install ros-humble-vision-msgs`

- Source the setup.bash : `source install/setup.bash`

**Follow the readme of the respective sub-repositories for launching it** -->