# RealSense Camera

The Intel RealSense camera is used in the Sensor Koffer to capture images of users participating in the ZAT game pipeline.

The captured images are processed to extract information about the person playing the language-learning game, including:

- Body pose
- Facial features
- Emotions
- Eye gaze direction

This information is then used to estimate the user's engagement during the game.


## Installation

Follow the steps below to install the Intel RealSense drivers, libraries, and ROS 2 wrapper.

### Prerequisites
- Ubuntu with ROS 2 Humble installed
- A working internet connection
- A user account with sudo privileges

Run the bellow commands in a Bash shell 

#### 1. Register the RealSense repository key

Create the APT keyring directory and download the Intel RealSense public key:

```
# To register the server’s public key

sudo mkdir -p /etc/apt/keyrings
curl -sSf https://librealsense.intel.com/Debian/librealsense.pgp | sudo tee /etc/apt/keyrings/librealsense.pgp > /dev/null
```
#### 2. Install HTTPS support

Install the package required to access HTTPS-based APT repositories:
```
# to install HTTPS support

sudo apt-get install apt-transport-https
```
#### 3. Install the RealSense drivers and libraries

Update the package lists and install the Intel RealSense kernel module, then install the required version of the RealSense library:

```
# to install RealSense drivers and libraries

sudo apt update
sudo apt install librealsense2-dkms
sudo apt install librealsense2=2.55.1-0~realsense.12474
```

#### 4. Install the ROS 2 RealSense wrapper
Install the ROS 2 Humble wrapper for the Intel RealSense camera:
```
# to install ROS wrapper for RealSense

sudo apt install ros-humble-realsense2-camera

```
### Integration to the SensorKoffer pipeline

To know more about running the camera with the SensorKoffer, check the [Camera Pipeline](../pipeline/game/_index.md) in [Pipeline](../pipeline/_index.md).
