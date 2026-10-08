---
title: "Esense"
weight: 1
bookCollapseSection: false
---

# ROS2 package: esense_pkg

The **esense_pkg** is the ROS2 package that integrates eSense sensors to the SensorKoffer. It is included in the [consor](https://github.com/zat-mumos/consor) repository. The supported eSense sensors and their usage are mentioned on the [Esense](../../../sensors/esense.md) page in the [Sensors](../../../sensors/_index.md) section.

## Hardware Setup

{{<figure src="/images/eSenseHardwareSetupLSL.jpg" alt="eSense Hardware Setup">}}

The eSense sensors are physically connected to the Android device using a USB-C cable. This device runs an application that acquires data from the sensor and transfers this data to the SensorKoffer/linux system via Lab Streaming Layer (LSL). The data received by the linux system is published to a ROS2 topic. 

## Requirements/Dependencies 

The custom ROS messages required by the *esense_pkg* are contained in the [zat_ros2_msgs](https://github.com/zat-mumos/zat_ros2_msgs) repository. This is included in the releases. Another dependency is the [pylsl](https://github.com/labstreaminglayer/pylsl) library which enables communication via LSL. **pylsl** is dependent on the [liblsl](https://github.com/sccn/liblsl) library. The **liblsl** library can be installed using a conda environment or directly via the source code (.deb) from the [liblsl releases page](https://github.com/sccn/liblsl/releases). The steps to install these dependencies are mentioned in the next section.

Moreover, LSL requires WiFi connectivity to communicate between the linux system and the Android device. Hence, it is imperative that the Android device and the linux system are both connected to the same WiFi/Network.

The **eSense SDK (ZAT)** application must be installed on the Android device.

1. Android device with eSense application
2. WiFi/Network connectivity
3. pylsl
4. liblsl

## Tested environment 

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher
- pylsl (v1.17.6)
- liblsl ([v1.16.2](https://github.com/sccn/liblsl/releases/tag/v1.16.2))

## Installation

**pylsl** can be installed using *pip*.
```
pip install pylsl
```

**liblsl** can be installed either using a conda installation or using the source file.

### Option 1: Install using conda enviornment

<details>

<summary> Steps to install liblsl using conda environment </summary>

If the linux system already has conda installed, then activate an existing environment or create a new environment.
- Activate an existing conda environment (replace <environment name> with the actual environment name) 
```
conda activate <environment name>
```
- Create a new environment (replace <new environment> and <existing environment> with actual names of the new environment and existing environment)
``` 
conda create --name <new env name> --clone <existing environment such as base>
conda activate <new_env_name>
```
Once, the environment is setup and activated, liblsl can be installed.
```
conda install -c conda-forge liblsl
```

</details>

### Option 2: Install using source code

<details>

<summary> Steps to install liblsl using source code </summary>

1. Go to the [liblsl GitHub repository](https://github.com/sccn/liblsl).
2. Navigate to the [Release page](https://github.com/sccn/liblsl/releases)
3. Download the .deb file specific to your system.  (For example, if the system is Jammy, download: liblsl-1.16.2-jammy_amd64.deb)
4. Go to the Downloads folder and open a terminal
5. Run the command: 
    ```
    sudo dpkg -i liblsl-1.16.2-jammy_amd64.deb
    ```

</details>

## Usage

### Setup the Sensor

Set up the sensor with the Android device as mentioned on the [Esense](../../../sensors/esense.md) page in the [Sensors](../../../sensors/_index.md) section.

### Run the ROS2 package: esense_pkg

Based on how the **liblsl** was installed, the execution instructions for the esense_pkg varies. 

<!-- ###### 2.2.1.5.2.1. liblsl installed using conda environment (i.e., Option 1) -->

<details>

<summary> How to run the pipeline if liblsl was installed using conda environment (i.e., Option 1) </summary>

**liblsl** is a requirement for the **pylsl** library. However, **liblsl** is not found outside the conda environment, causing errors when running the ROS node. Hence, the path to the liblsl library should be exported and added to the environment variable *LD_LIBRARY_PATH* so that ROS is able it while running the ROS node.

Run the **find** command to get the path where the *liblsl* library is installed. The path returned is for example: */home/\<user\>/anaconda3/envs/<environment-name>/lib/liblsl.so*
```
find / -name "liblsl.so*" 2>/dev/null
``` 

Next, to run the ROS node, navigate to the ROS workspace, source ros and before building the workspace, export the path returned to *LD_LIBRARY_PATH* environment variable. These commands have to be run in any terminal where this package is to be run, this command should be run similar to how ros2 is sourced. 

```
# navigate to ROS workspace
cd zat_ws

# source ROS
source /opt/ros/humble/setup.bash
```
In the next step, replace < path returned > with the actual path that is returned from the earlier step. For example, *export LD_LIBRARY_PATH=/home/\<user\>/anaconda3/envs/\<environment-name\>/lib:$LD_LIBRARY_PATH*.  Note that we only gave the folder name and not the file name here. 

```
# This adds the path to the library liblsl to the list of paths that the system will search.
export LD_LIBRARY_PATH=<path returned >:$LD_LIBRARY_PATH
```

Once this is done, build, source and launch the workspace.
```
# build the workspace
colcon build

# source the workspace
source install/setup.bash

# launch the package
ros2 launch esense_pkg launch.py
```

</details>

<!-- ###### 2.2.1.5.2.1. liblsl installed using source code (i.e., Option 2) -->

<details>

<summary> How to run the pipeline if liblsl was installed using the source code (i.e., Option 2) </summary>

If the liblsl library was installed using the source code, there are no additional steps to take care of. The ROS2 package can be run directly using the following steps:
- Open a terminal
- Build the workspace as mentioned [here](docs/pipeline/consor/#building-the-workspace)
- Run the launch file
    ```
    ros2 launch esense_pkg launch.py
    ```

Once the Android device starts sampling data, the sensor data should be received by the System and published to the ROS2 topics.

</details>

### Run the eSense application

The name of the Android application that is installed on the Android device is ***esense_zat***. Follow the steps below to run the Android application to acquire the eSense sensor data.

<!-- {{<figure src="/images/esenseApplication1.png" alt="eSense application name">}} -->

1. Open the application on the android device.


    > [!NOTE]
    > The application currently supports transferring data only via LSL. By default, LSL is selected in the application.
    >

    The layout of the eSense application in lanscape orientation is shown below:

    {{<figure src="/images/esenseApplicationOrientationLanscape.jpg" alt="Landscape orientation of esense applicaton">}}


    The layout of the eSense application in portrait orientation is shown below:

    {{<figure src="/images/esenseApplicationOrientationPortrait.jpg" alt="Landscape orientation of esense applicaton">}}

    >[!NOTE]
    > Changing the layout in the middle of sampling will stop sampling and reset the communication. Ensure that the '*Auto Rotate*' is disabled and the orientation is locked to either portrait or landspace on the Android device before proceeding further.
    >

2. Select the sample rate and sensor type. Possible sample types are 1, 2, 5, 10 and 20 Hz. 

    {{<figure src="/images/esenseApplicationSrateOptions.jpg" alt="Possible sampling rates in the eSense application">}}

    Possible sensor types are conductance, respiration, temperature, condSimulator, tempSimulator and respSimulator. 

    {{<figure src="/images/esenseApplicationSensorOptions.jpg" alt="Possible sensor types in the eSense application">}}

    To simulate the sensor data, use one of the Simulator sensor type. In this example, we have selected sensor type as 'tempSimulator' and sample rate as 5 Hz.

    {{<figure src="/images/esenseApplication3.jpg" alt="eSense application (selected sampling rate and sensor)">}}

    <details>
    <summary>Connect sensor to Android device and select respective sensor</summary>

    To get data from the actual sensor, connect the sensor to the Android device and select the respective sensor type. For example, temperature as shown in diagram below:

    {{<figure src="/images/esenseApplication4.jpg" alt="eSense application (selected sampling rate and sensor 2)">}}

    </details>


3. Click on '**START SAMPLING**' to start sampling the data. If the sampling does not start, then refer to the [Troubleshooting Section](docs/pipeline/Supported_Packages/ZAT-Wearables/esense_pkg/#troubleshooting-esense) for possible issues and solutions.

{{<figure src="/images/esenseApplication5.jpg" alt="eSense application (start sampling)">}}

4. This application requires microphone permissions. A dialog box is prompted asking the user to allow permissions if not already granted as shown in the diagram below:

    {{<figure src="/images/esenseApplication6.jpg" alt="eSense application (request audio permissions)">}}

    Allow permissions using any of the two options. Either select '*While using the app*' or '*Only this time*'. Once the permissions are granted, the message '*All Permissions Granted*' will be shown on screen.

    {{<figure src="/images/esenseApplication7.jpg" alt="eSense application (audio permissions granted)">}}


    On allowing permissions, if the sampling does not start then click '**START SAMPLING**' again to start sampling the data.

5. Once the sampling starts, LSL communication is initiated. To stop sampling the data, click on '**STOP SAMPLING**'

    {{<figure src="/images/esenseApplication8.jpg" alt="eSense application (stop sampling)">}}

    Once the sampling stops, the message "*Sampling Stopped! LSL Streaming Stopped*" is shown in the application.

    {{<figure src="/images/esenseApplication9.jpg" alt="eSense application (sampling stopped)">}}


### Test the eSense application

To test if the Android application works as expected, 
- Set a sampling rate of 1 or 2 Hz (for simplicity).
- Set the sensor type to a connected sensor. If no sensor is connected, select sensor type to a simulator for example: tempSimulator. 
- Sample the data by clicking on start sampling. If the application prompts a dialog box to allow permission, allow them. If the sampling has still not started, click on start sampling again. 
- To stop sampling the data, click on stop sampling.



> [!NOTE]
>
> After launching the file, there can be a delay where the system is trying to find the LSL streamer/android device that streams the sensor data.
>
> Ensure permissions are provided to the android application.
> 
> Ensure that the application starts sampling first before running the ROS node. This is because on starting the sampling, the application starts streaming the data using LSL. The ROS node is a receiver script for the data streamed by the LSL streamer. Hence, it is better if the application starts streaming the data before the ROS node runs.


In case of any issues, try troubleshooting. Some troubleshooting steps are mentioned in the [Troubleshooting eSense](#troubleshooting-esense) section.

## Troubleshooting eSense

### Issues related to ROS2

<details>
<summary> ROS2 package build issues </summary>

If the *esense_pkg* throws errors and does not build, check if consor exists in *_ws/src and whether zat_ros2_msgs exists in the same workspace and folder as consor (i.e., *_ws/src)

</details>

<details>
<summary> There is no output after launching the file </summary>

- check if the application is running on the Android device (i.e., data is being sampled after clicking '**START SAMPLING**')
- check if the correct Android application is in use (Application name: esense_zat or eSense SDK (ZAT))
- check if the Android device and the linux system are connected to the same network or WiFi

</details>

### Issues related to Android Application

<details>

<summary> One or more permissions denied. Allow required permissions to proceed </summary>

The sampling does not start when the '**START SAMPLING**' button is clicked and the message '*One or more permissions denied. Allow required permissions to proceed*' is visible on the screen as shown in the diagram below:
{{<figure src="/images/esenseApplication10.jpg" alt="eSense application (permissions denied message)">}}
The application requires the Microphone permissions to function correctly. This error means that this permission is not allowed by the Android device. To resolve this issue, go to the App Settings by clicking on the 'i' (info) icon as shown in the diagram:
{{<figure src="/images/esenseApplication2.jpg" alt="eSense application (information)">}}

This opens the App settings/App info. Notice that there are no permissions allowed. 

{{<figure src="/images/esenseApplication11.jpg" alt="eSense application (no permission allowed)">}}

Allow 'Microphone' permission.

{{<figure src="/images/esenseApplication12.jpg" alt="eSense application (microphone permission allowed)">}}

Open the Application again. The data will be sampled without raising any errors.

</details>

<details>
<summary> LSL communication is interrupted & Sampling stops suddenly </summary>

Sampling and LSL communication stops in the middle of sampling. This happens if the Android device's layout changes in the middle of sampling. The communication from the Android device is reset. The ROS2 package tries to reconnect to the Android device. If '**START SAMPLING**' is clicked again in the new layout, the communication between the linux device (ROS2 package) and the Android device (eSense application) will resume. 

However, it is preferred to lock the Android device in either Landscape or Portrait orientation before starting the sampling.

</details>