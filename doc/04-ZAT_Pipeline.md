# SensorKoffer Pipeline

## Consor

Consor stands for 'Connectivity for Sensor Network'. The overall idea of this repository is to act as generalized middleware component mainly designed to connect different sensor drivers with a ROS Node on different modes of communication (such as Bluetooth, WiFi, etc.)
<br>
All supported sensors have a publisher that publishes the sensor data to specific ROS Topics. To install dependencies and set up sensors that is supported by SensorKoffer, follow the steps in this section.

#### Requirements & Dependencies

To run consor with the SensorKoffer pipeline, there are some requirements and dependencies.
- [ROS2 Humble](https://docs.ros.org/en/humble/index.html) can be installed using instructions from [this webpage](https://docs.ros.org/en/humble/Installation.html) 
- [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs)


#### Setting up ROS workspace & downloading repositories

Follow the instructions below to set up ROS workspace for the pipeline and download repositories that are required to run *ONLY* consor.

- Create a ROS2 workspace using `mkdir -p zat_ws/src` or if a ROS2 workspace already exists use `cd zat_ws/src` 
- In the src folder, download **consor** and **zat_ros2_msgs** repositories.
    - If GitLab is [setup preferably with SSH](https://docs.gitlab.com/user/ssh/) and access to [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs) is granted then clone the repositories using the following command:
        ```
        # Clone zat_ros2_msgs repository
        git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs.git

        # Clone consor repository
        git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/consor.git
        ```
    - If GitLab is not setup, you can either setup GitLab, [preferably with SSH](https://docs.gitlab.com/user/ssh/) and follow the above instructions or manually download the repositories and copy them in `zat_ws/src`.


#### Building the workspace
Go to the home directory using command `cd`
```
# go to zat workspace
cd zat_ws
```
```
# source ROS
source /opt/ros/humble/setup.bash
```
```
# build the workspace
colcon build
```
```
# source the workspace
source install/setup.bash
```

##### Troubleshooting

- **If the build fails due to missing ‘vision_msgs’**
    Try running the following command in the terminal: 
    ```
    sudo apt install ros-humble-vision-msgs
    ```



### 1. eSense Sensors

eSense sensors are capable of transferring data via Lab Streaming Layer (LSL) from the Android device and then publish it to a ROS2 topic. The ROS2 package for esense is **esense_pkg** which is a part of the consor repository. 

#### Hardware Setup

![eSense Hardware Setup](../images/eSense_HardwareSetup_LSL.jpg)

#### Requirements/Dependencies 

Here are the dependencies or requirements for running the setup with the SensorKoffer. 

- Android device
- eSense SDK for ZAT
- WiFi connectivity ***(Android device and the Linux System must be connected to the same WiFi/Network)***
- [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs)
- [pylsl](https://github.com/labstreaminglayer/pylsl)
- [liblsl](https://github.com/sccn/liblsl)
- Either conda environment (for installation of liblsl) or the source code (.deb) for liblsl from the [releases](https://github.com/sccn/liblsl/releases) page.

#### Tested environment 

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher
- pylsl (v1.17.6)
- liblsl ([v1.16.2](https://github.com/sccn/liblsl/releases/tag/v1.16.2)) < Requirement for pylsl library

#### Installation

1. Install *Pylsl* using: 
    ```
    pip install pylsl
    ```
2. There are 2 ways to install *Liblsl*:    
    - Option 1: (Conda installation is required.)
    1. 
        ```
        # Activate an existing conda environment
        conda activate <environment name>
        ```
        or 
        ```
        # create a new environment 
        conda create --name <new env name> --clone <existing environment such as base>
        conda activate <new_env_name>
        ```
    2. 
        ```
        conda install -c conda-forge liblsl
        ```
    - Option 2:
    1. Go to the [liblsl GitHub repository](https://github.com/sccn/liblsl).
    2. Navigate to the [Release page](https://github.com/sccn/liblsl/releases)
    3. Download the .deb file specific to your system.  (For example, if the system is Jammy, download: liblsl-1.16.2-jammy_amd64.deb)
    4. Go to the Downloads folder and open a terminal
    5. Run the command: 
        ```
        sudo dpkg -i liblsl-1.16.2-jammy_amd64.deb
        ```

##### ROS2 packages

Refer to Section: Setting up ROS workspace & downloading repositories.

#### Usage/Steps

##### Sensor Setup

Connect the sensor to the Android tablet as mentioned in the previous Section (III. Sensors).

##### Run the 'esense_pkg' package


###### *Follow these steps if 'liblsl' was installed using Option 1 (in the section above).  (Scroll down to see how to run the emotibit_pkg in case 'liblsl' was installed using Option 2)*

1. Get the liblsl path
- We use `pylsl` library which depends on `liblsl`.  However, `liblsl` is not found outside the conda environment, causing errors when running the ROS node outside the environment.
- Hence, we want to export the path for the code to find `liblsl` when it runs.  To do this, follow the steps:

    1.1. Activate the conda environment using either of the steps mentioned below:
    ```
    # Activate an existing conda environment 
    conda activate <environment name>
    ```
    or 
    ```
    # Create a new environment  
    conda create --name <new env name> --clone <existing environment such as base>
    conda activate <new_env_name>
    ```
    1.2. Install `pylsl` and `liblsl` using commands mentioned in previous section.
    
    1.3. Deactivate the conda environment
    ```
    conda deactivate
    ```
    1.4. Run the following command to return the path where this library is installed.
    ```
    find / -name "liblsl.so*" 2>/dev/null
    ``` 
    This command returns the path, for example, */home/<user>/anaconda3/envs/<environment-name>/lib/liblsl.so*

2. Running the ROS node
    ```
    # go to zat workspace
    cd zat_ws
    ```
    ```
    # source ROS
    source /opt/ros/humble/setup.bash
    ```
    ```
    # This adds the path to the library liblsl to the list of paths that the system will search.
    export LD_LIBRARY_PATH=<path to liblsl found in step 4 of Get the liblsl path>:$LD_LIBRARY_PATH
    ``` 
    These commands have to be run in any terminal where this package is to be run, this command should be run similar to how ros2 is sourced.<br>
    For example, *export LD_LIBRARY_PATH=/home/\<user\>/anaconda3/envs/\<environment-name\>/lib:$LD_LIBRARY_PATH*.  Note that we only gave the folder name and not the file name here.<br>
    Once this is done, continue the nexr steps.
    ```
    # build the workspace
    colcon build
    ```
    ```
    # source the workspace
    source install/setup.bash
    ```
    ```
    # launch the package
    ros2 launch esense_pkg launch.py
    ```

###### *Follow these steps if 'liblsl' was installed using Option 2 (in the section above)*

- Once the application is set, we can run the ROS2 package.
- Open a terminal
- Build the workspace as mentioned in Section: Building the workspace
- Run the launch file
    ```
    # launch the package
    ros2 launch esense_pkg launch.py
    ```

Once the Android device starts sampling data, the sensor data should be received by the System and published to the ROS2 topics.

##### Run the eSense android application

1. Name of the eSense application: ***eSense_sdk_2*** 
<br><br>
<img src="../images/Application1.jpg" alt="eSense application1" width="50%">

2. Open the application on the android device.
<br><br>
<img src="../images/Application4.jpg" alt="eSense application2" width="50%">

3. The application currently supports transferring data only via LSL. By default, LSL is selected in the application as shown in the diagram below:
<br><br>
<img src="../images/Application4-1.jpg" alt="eSense application" width="50%">

4. Select the sample rate and sensor type. Possible sample types are 1, 2, 5, 10 and 20 Hz. Possible sensor types are conductance, respiration, temperature, condSimulator, tempSimulator and respSimulator. To simulate the sensor data, use one of the Simulator sensor types and to get data from the actual sensor, select the respective sensor type.
<br><br>
<img src="../images/Application5.jpg" alt="eSense application" width="50%">
<br>
In this example, we have selected sensor type as 'tempSimulator' and sample rate as 5 Hz.

5. Next click on 'Select Sampling' to start sampling the data.
<br><br>
<img src="../images/Application5-1.jpg" alt="eSense application" width="50%">
<br>
If the sampling does not start, then refer to the 'Troubleshooting eSense' for possible issues and solutions.<br><br>
This application requires microphone permissions. A dialog box is prompted asking the user to allow permissions if not already granted as shown in the diagram below:
<br><br>
<img src="../images/Application9.jpg" alt="eSense application" width="50%">
<br>
Allow permissions. If the permissions are not allowed them on clicking 'Start Sampling', the error 'Permission required: RECORD_AUDIO' will be shown. <br><br>
Once the permissions are granted, click 'Start Sampling' again to start sampling the data, if not already started.

6. To stop sampling the data, click on 'Stop Sampling'
<br><br>
<img src="../images/Application6.jpg" alt="eSense application" width="50%">
<br>
Once the sampling stops, the message "LSL Streaming Stopped" is shown in the application.
<br><br>
<img src="../images/Application7.jpg" alt="eSense application" width="50%">
<br>

- To test the application, follow the steps:
    - Set the sampling rate (to 1 or 2 Hz for simplicity)
    - Set sensor type to any sensor (If not connected to any sensor, then set the sensor type to a simulator e.g. tempSimulator)
    - Click start sampling.  This should prompt a dialog box asking to allow permissions if not already granted.  If the sampling does not start after granting permission, click start sampling again. 
    - Click stop sampling to stop the sampling. 



#### Notes

- After ros2 launch, there can be a delay where the system is trying to find the LSL streamer (android device) that streams the sensor data.
- Ensure permissions are provided to the android application.
- Ensure that the application starts sampling first before running the ROS node.
    - This is because, on clicking 'Start Sampling', the application initiates and starts streaming the data using LSL.
    - The ROS node is a receiver script for the data streamed by the LSL streamer.
    - Hence, the application needs to start streaming the data before the ROS node script can find and receive this streamed data.
- If there are any other issues, try troubleshooting. Some troubleshooting steps are mentioned in Section 04.2.1: Troubleshooting eSense

#### Troubleshooting eSense

##### Issues related to ROS2
- If the package does not build then check 
    - whether consor is downloaded in *_ws/src
    - whether zat_ros2_msgs is downloaded in the same workspace and folder as consor (i.e., *_ws/src)
- If there is no output after ros2 launch then check
    - if the application is running on the Android device (i.e., *Start sampling* is clicked and data is being sampled)
    - whether the correct Android application is in use (Application name: eSense_sdk_2 or eSense SDK 2 Demo (ZAT))

##### Issues related to Android Application
On clicking 'Start Sampling', the sampling does not start and the error 'Permission required: RECORD_AUDIO' is visible as shown in the diagram below:
<br><br>
<img src="../images/Application8.jpg" alt="eSense application" width="50%">
<br>
The application requires the Microphone permissions to function correctly. This error means that this permission is not allowed by the Android device. To resolve this issue, go to the App Settings by clicking on the 'i' (info) icon as shown in the diagram:
<br><br>
<img src="../images/Application2.jpg" alt="eSense application" width="50%">
<br>
This opens the App settings/App info. Notice that there are no permissions allowed. 
<br><br>
<img src="../images/Application10.jpg" alt="eSense application" width="50%">
<br>
Allow 'Microphone' permission.
<br><br>
<img src="../images/Application3.jpg" alt="eSense application" width="50%">
<br>
Open the Application again. The data will be sampled without raising any errors.

### 2. EmotiBit Sensors

The SensorKoffer communicates with the EmotiBit sensors using BrainFlow. The data acquired is then published to ROS2 topics. The ROS2 package for esense is **emotibit_sdk** which is a part of the consor repository. 

#### Data Streams

The EmotiBit sensors provide data from the following streams:

- Accelerometer (3 channels)
- Gyroscope (3 channels)
- Magnetometer (3 channels)
- PPG (3 channels)
- EDA (1 channel)
- Temperature (1 channel)


#### Requirements & Dependencies

- WiFi connectivity ***(EmotiBit and the Linux System(s) must be connected to the same WiFi)***
- [BrainFlow](https://brainflow.org/)
- [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs.git)

#### Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher
- BrainFlow (5.18.0)

#### Installation

##### Python package

- Install brainflow using 
    ```
    python -m pip install brainflow
    ```
    The documentation for Brainflow can be found on [this webpage](https://brainflow.readthedocs.io/en/stable/index.html).

##### ROS2 packages

Refer to Section: Setting up ROS workspace & downloading repositories

#### Usage

##### Sensor Setup

Setup the EmotiBit sensor as mentioned in the previous section (III. Sensors)

##### Running the emotibit_pkg

- Build the workspace as mentioned in Section: Building the workspace
- Run the launch file
    ```
    # launch the package
    ros2 launch emotibit_sdk launch.py
    ```

###### Notes

- Ensure that all devices (EmotiBit sensors + Linux system(s)) are all connected to the same WiFi. If there are any problems, try troubleshooting. Some troubleshooting steps are mentioned in Section 04.2.2: Troubleshooting EmotiBit.


##### Troubleshooting EmotiBit

- If the package does not build using colcon build, check 
    - whether consor is downloaded in *_ws/src
    - whether zat_ros2_msgs is downloaded in the same folder as consor (i.e., in *_ws/src)
- If the WiFi connected blue LED is blinking but no EmotiBit found, 
    - Ensure you or the system is connected to the correct WiFi.
    - If there are multiple networks that are configured on the EmotiBit config file, ensure that the credentials for the network that the Linux system(s) is connected to is at the beginning of all other networks. But it is always better to configure only a single network in the config file of the EmotiBit that the EmotiBit sensor connects to. 
    - If still facing issues, try connecting all devices (EmotiBit sensors + Linux system(s)) to a local WiFi hotspot. 
- If any error (such as BOARD_NOT_READY_ERROR) occurs, wait for a few seconds and run the launch file again.


### 4. OpenBCI Sensors

The SensorKoffer communicates with the OpenBCI sensors using BrainFlow. The data acquired is then published to ROS2 topics. The ROS2 package for esense is **openbci_pkg** which is a part of the consor repository. 

#### Sensor Setup

Setup the OpenBCI sensor as mentioned in the previous section (III. Sensors)

#### Requirements & Dependencies

- BLE dongle that is included in the kit
- [brainflow](https://brainflow.readthedocs.io/en/stable/)
- [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs.git)

#### Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher
- brainflow (5.18.0)


### Installation

##### Python packages

```
python3 -m pip install brainflow
```

For more information on installing the BrainFlow library can be found on [this webpage](https://brainflow.readthedocs.io/en/stable/BuildBrainFlow.html).

##### ROS2 packages

Refer to Section: Setting up ROS workspace & downloading repositories

### Usage

#### Setting up the OpenBCI sensors

Setup the EmotiBit sensor as mentioned in the previous section (III. Sensors)

#### Running the openbci_pkg

- Open a terminal
- Build the workspace as mentioned in Section: Building the workspace
- Run the launch file
    ```
    ros2 launch openbci_pkg launch.py
    ```

