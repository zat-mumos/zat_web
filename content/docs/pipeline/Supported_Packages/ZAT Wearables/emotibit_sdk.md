---
title: "Emotibit"
weight: 1
bookCollapseSection: false
---

# ROS2 package: emotibit_sdk

The **emotibit_sdk** is the ROS2 package that integrates the EmotiBit sensors to the SensorKoffer. It is included in the [consor](https://github.com/zat-mumos/consor) repository. 

The EmotiBit sensors provide data from the following streams:

- Accelerometer (3 channels)
- Gyroscope (3 channels)
- Magnetometer (3 channels)
- PPG (3 channels)
- EDA (1 channel)
- Temperature (1 channel)


## Hardware Setup

The SensorKoffer communicates with the EmotiBit sensors using [BrainFlow](https://brainflow.org/). BrainFlow is a library that provides an interface for obtaining data from the sensors. The data acquired is then published to ROS2 topics. 


## Requirements & Dependencies

The custom ROS messages required by the *emotibit_sdk* are contained in the [zat_ros2_msgs](https://github.com/zat-mumos/zat_ros2_msgs.git) repository. This is included in the releases. Another dependency is [BrainFlow](https://brainflow.org/) which enables the system to connect to the EmotiBit sensor. Since BrainFlow requires WiFi/network to communicate with the sensor, it is imperative that the EmotiBit sensor and linux system are connected to the same WiFi. The documentation for Brainflow can be found on [BrainFlow's Documentation](https://brainflow.readthedocs.io/en/stable/index.html) webpage.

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

Connect the sensor as mentioned on the [Emotibit](../../../sensors/emotibit.md) page in the [Sensors](../../../sensors/_index.md) section.

### Run the 'emotibit_sdk' package

- Build the workspace as mentioned [here](docs/pipeline/consor/#building-the-workspace)
- Run the launch file
    ```
    ros2 launch emotibit_sdk launch.py
    ```

> [!NOTE]
> 
> Ensure that the EmotiBit sensors and the Linux system(s) are all connected to the same WiFi network. 

<details>

<summary> Running the stress detection pipeline </summary>

The Emotibit sensors (using the *emotibit_sdk* package) in combination with *[zat_stress](../zat_stress.md)* package can be used to detect stress and predict labels. <br>
In separate terminals run, 

1. To extract features, run
    ```
    ros2 run zat_stress extract_features
    ```
2. To infer/predict labels, run
    ```
    ros2 run zat_stress predict_labels
    ```
3. To get responses based on predictions, run
    ```
    ros2 run zat_stress get_response
    ```
</details>


In case of any issues, try troubleshooting. Some troubleshooting steps are mentioned in [Troubleshooting EmotiBit](#troubleshooting-emotibit) section.


## Troubleshooting EmotiBit

### Issues related to ROS2

<details>

<summary> ROS2 package build issues </summary>

If the *emotibit_sdk* throws errors and  does not build, check if consor exists in *_ws/src and whether zat_ros2_msgs exists in the same workspace and folder as consor (i.e., *_ws/src)

</details>

<details>
<summary> BrainFlow Error: BOARD_NOT_READY_ERROR </summary>

If any errors (such as BOARD_NOT_READY_ERROR) occurs, it is probably because the connection was initiated before the sensor was ready. Wait for a few seconds and run the launch file again.
</details>


### Issues related to EmotiBit sensor

<details>
<summary> The blue LED indicating WiFi connectivity is blinking but no EmotiBit found error </summary>
 
- ensure that both EmotiBit sensor and the linux system are connected to the correct WiFi. 
- if there are multiple networks that are configured on the EmotiBit config file,ensure that the credentials for the network that the Linux system(s) is connected to, 
    - is added to the configuration file
    - is at the beginning of the file. 

    > [!NOTE] 
    > This is because EmotiBit connects to the first network that it finds. However, it is always better to configure only a single network in the EmotiBit config file . 
- If the issue persists, try connecting the EmotiBit sensor and linux system(s) to a local WiFi hotspot.

</details>

