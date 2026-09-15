---
title: "System Setup"
weight: 1
bookCollapseSection: true
---

# System Setup

This section covers instructions to setup the pipeline for this project on a new system.


## System requirements

- CPU 64-bit (x86_64) architecture (amd64)
- Ubuntu 22.04 LTS cleanly installed with full desktop version
- Internet connectivity (wired or wireless)
- Bluetooth 5.0 or higher (BLE required)
- Administrator or **sudo** access to the system

## Prerequisites
- Git installation + Git identity configuration:

´´´
git config --global user.name "Your Full Name"
git config --global user.email "your_email@example.com"
´´´

To verify the configuration use:
```
git config --global -list
```
- Python 3.7 or higher + pip installation. Check the version with the following command:

```
python3 --version
sudo apt install python3-pip
```
- CMake installation

```
sudo apt install cmake
```
- ROS 2 Humble. Check distribution with:
```
echo $ROS_DISTRO
```
> [!TIP]
> The instructions to install ROS2 Humble is on the [Installation](https://docs.ros.org/en/humble/Installation.html) page on the official ROS2 Humble documentation.


## SSH setup
1. Generate SSH key for git
2. Print the public key and copy it on the git ssh settings
3. Verify in using:
```
ssh -T git@git.inf.h-brs.de
```

## Clone Repository (ZAT-Launcher)
- Create a workspace folder (e.g. `zat_ws`)

```
mkdir -p zat_ws/src && cd zat_ws/src
```

- Create the zat-launcher repository (through HTTPS)
```
git clone 'https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_launcher.git'
```

## Installation
Follow the zat-launcher README to install the dependencies and build the project.
```
cd consor/Sensors
chmod +x sensor_dependencies.sh
```

### For running all the sensor dependencies installation:
```
./sensor_dependencies.sh
```

### For running ONLY the Movella xSesns DOT sensors:
```
./sensor_dependencies.sh movella
```

### For running ONLY the eSense sensors:
```
./sensor_dependencies.sh esense
```

### For running ONLY the EmotiBit sensors:
```
./sensor_dependencies.sh emotibit
```

### For running ONLY the OpenBCI sensors:
```
./sensor_dependencies.sh openbci
```

## Build the Project

### Source the ROS2 Humble if not added in the bashrc:

`source /opt/ros/humble/setup.bash`
- Build the project using `colcon build` (_outside the workspace!_)

- **If the build fails due to missing ‘vision_msgs’**

Try: `sudo apt install ros-humble-vision-msgs`

- Source the setup.bash : `source install/setup.bash`

**Follow the readme of the respective sub-repositories for launching it**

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