## 2.2. Supported Sensors & ROS2 packages


### 2.2.1. ROS2 package: esense_pkg

The **esense_pkg** is the ROS2 package that integrates eSense sensors to the SensorKoffer. 
The supported eSense sensors and their usage are mentioned on **<< link to sensors webpage >>**. 

#### 2.2.1.1. Hardware Setup

![eSense Hardware Setup](../../../../images/eSense_HardwareSetup_LSL.jpg)

The eSense sensors are physically connected to the Android device using a USB-C cable. This device runs an application that acquires data from the sensor and transfers this data to the SensorKoffer/linux system via Lab Streaming Layer (LSL). The data received by the linux system is published to a ROS2 topic. 

#### 2.2.1.2. Requirements/Dependencies 

The custom ROS messages required by the *esense_pkg* are contained in the [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs) repository. This is included in the releases. Another dependency is the [pylsl](https://github.com/labstreaminglayer/pylsl) library which enables communication via LSL. **pylsl** is dependent on the [liblsl](https://github.com/sccn/liblsl) library. The **liblsl** library can be installed using a conda environment or directly via the source code (.deb) from the [liblsl releases page](https://github.com/sccn/liblsl/releases). The steps to install these dependencies are mentioned in the next section.

Moreover, LSL requires WiFi connectivity to communicate between the linux system and the Android device. Hence, it is imperative that the Android device and the linux system are both connected to the same WiFi/Network.

The **eSense for ZAT** application must be installed on the Android device.

1. Android device with eSense application
2. WiFi/Network connectivity
3. pylsl
4. liblsl

#### 2.2.1.3. Tested environment 

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher
- pylsl (v1.17.6)
- liblsl ([v1.16.2](https://github.com/sccn/liblsl/releases/tag/v1.16.2))

#### 2.2.1.4. Installation

**pylsl** can be installed using *pip*.
```
pip install pylsl
```

**liblsl** can be installed either using a conda installation or using the source file.

##### 2.2.1.4.1. Option 1: Install using conda enviornment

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

##### 2.2.1.4.2. Option 2: Install using source code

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

#### 2.2.1.5. Usage

##### 2.2.1.5.1. Setup the Sensor

Connect the sensor to the Android device as mentioned in the previous **<< link to Section (III. Sensors) >>**.

##### 2.2.1.5.2. Run the 'esense_pkg' package

Based on how the **liblsl** was installed, the execution instructions for the esense_pkg varies. 

<!-- ###### 2.2.1.5.2.1. liblsl installed using conda environment (i.e., Option 1) -->

<details>

<summary> How to run the pipeline if liblsl was installed using conda environment (i.e., Option 1) </summary>

**liblsl** is a requirement for the **pylsl** library. However, **liblsl** is not found outside the conda environment, causing errors when running the ROS node. Hence, the path to the liblsl library should be exported and added to the environment variable *LD_LIBRARY_PATH* so that ROS is able it while running the ROS node.

Run the **find** command to get the path where the *liblsl* library is installed. The path returned is for example: */home/<user>/anaconda3/envs/<environment-name>/lib/liblsl.so*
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
- Build the workspace as mentioned in **<< link to Section: Building the workspace >>**
- Run the launch file
    ```
    ros2 launch esense_pkg launch.py
    ```

Once the Android device starts sampling data, the sensor data should be received by the System and published to the ROS2 topics.

</details>

##### 2.2.1.5.3. Run the eSense android application

The name of the Android application that is installed on the Android device is ***eSense_sdk_2***. Follow the steps below to run the Android application to acquire the eSense sensor data.

<img src="../../../../images/Application1.jpg" alt="eSense application1" width="50%">

1. Open the application on the android device.

<img src="../../../../images/Application4.jpg" alt="eSense application2" width="50%">

2. The application currently supports transferring data only via LSL. By default, LSL is selected in the application as shown in the diagram below:

<img src="../../../../images/Application4-1.jpg" alt="eSense application" width="50%">

3. Select the sample rate and sensor type. Possible sample types are 1, 2, 5, 10 and 20 Hz. Possible sensor types are conductance, respiration, temperature, condSimulator, tempSimulator and respSimulator. To simulate the sensor data, use one of the Simulator sensor types and to get data from the actual sensor, select the respective sensor type.

<img src="../../../../images/Application5.jpg" alt="eSense application" width="50%">

In this example, we have selected sensor type as 'tempSimulator' and sample rate as 5 Hz.

4. Click on 'Select Sampling' to start sampling the data. If the sampling does not start, then refer to the <**<< link to 'Troubleshooting eSense section' >>**> for possible issues and solutions.

<img src="../../../../images/Application5-1.jpg" alt="eSense application" width="50%">

This application requires microphone permissions. A dialog box is prompted asking the user to allow permissions if not already granted as shown in the diagram below:

<img src="../../../../images/Application9.jpg" alt="eSense application" width="50%">

Allow permissions. If the permissions are not allowed then on clicking 'Start Sampling', the error 'Permission required: RECORD_AUDIO' will be shown. 
<br>
Once the permissions are granted, click 'Start Sampling' again to start sampling the data, if not already started.

5. To stop sampling the data, click on 'Stop Sampling'

<img src="../../../../images/Application6.jpg" alt="eSense application" width="50%">

Once the sampling stops, the message "LSL Streaming Stopped" is shown in the application.

<img src="../../../../images/Application7.jpg" alt="eSense application" width="50%">


<br>

To test if the Android application works as expected, 
- Set a sampling rate of 1 or 2 Hz (for simplicity).
- Set the sensor type to a connected sensor. If no sensor is connected, select sensor type to a simulator for example: tempSimulator. 
- Sample the data by clicking on start sampling. If the application prompts a dialog box to allow permission, allow them. If the sampling has still not started, click on start sampling again. 
- To stop sampling the data, click on stop sampling.

<br>

> [!NOTE]
>
> After launching the file, there can be a delay where the system is trying to find the LSL streamer/android device that streams the sensor data.
>
> Ensure permissions are provided to the android application.
> 
> Ensure that the application starts sampling first before running the ROS node. This is because on starting the sampling, the application starts streaming the data using LSL. The ROS node is a receiver script for the data streamed by the LSL streamer. Hence, it is better if the application starts streaming the data before the ROS node runs.


In case of any issues, try troubleshooting. Some troubleshooting steps are mentioned in **<< link to Section: Troubleshooting eSense >>**

#### 2.2.1.6. Troubleshooting eSense

<!-- ##### 2.2.1.6.1. Issues related to ROS2 -->

<details>

<summary> Issues related to ROS2 </summary>

If the *esense_pkg* throws errors and does not build, check if consor exists in *_ws/src and whether zat_ros2_msgs exists in the same workspace and folder as consor (i.e., *_ws/src)

If there is no output after launching the file, check if the application is running on the Android device (i.e., data is being sampled after clicking 'Start Sampling') and if the correct Android application is in use (Application name: eSense_sdk_2 or eSense SDK 2 Demo (ZAT))

</details>

<!-- ##### 2.2.1.6.2. Issues related to Android Application -->

<details>

<summary> Issues related to Android Application </summary>

The sampling does not start when the 'Start Sampling' button is clicked and the error 'Permission required: RECORD_AUDIO' is visible as shown in the diagram below:

<img src="../../../../images/Application8.jpg" alt="eSense application" width="50%">

The application requires the Microphone permissions to function correctly. This error means that this permission is not allowed by the Android device. To resolve this issue, go to the App Settings by clicking on the 'i' (info) icon as shown in the diagram:

<img src="../../../../images/Application2.jpg" alt="eSense application" width="50%">

This opens the App settings/App info. Notice that there are no permissions allowed. 

<img src="../../../../images/Application10.jpg" alt="eSense application" width="50%">

Allow 'Microphone' permission.

<img src="../../../../images/Application3.jpg" alt="eSense application" width="50%">

Open the Application again. The data will be sampled without raising any errors.

</details>
