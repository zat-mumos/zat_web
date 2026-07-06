## 2.2. Supported Sensors & ROS2 packages

### 2.2.2. ROS2 package: emotibit_sdk

The **emotibit_sdk** is the ROS2 package that integrates the EmotiBit sensors to the SensorKoffer. 

The EmotiBit sensors provide data from the following streams:

- Accelerometer (3 channels)
- Gyroscope (3 channels)
- Magnetometer (3 channels)
- PPG (3 channels)
- EDA (1 channel)
- Temperature (1 channel)


#### 2.2.2.1. Hardware Setup

The SensorKoffer communicates with the EmotiBit sensors using [BrainFlow](https://brainflow.org/). BrainFlow is a library that provides an interface for obtaining data from the sensors. The data acquired is then published to ROS2 topics. 


#### 2.2.2.2. Requirements & Dependencies

The custom ROS messages required by the *emotibit_sdk* are contained in the [zat_ros2_msgs](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_ros2_msgs.git) repository. This is included in the releases. Another dependency is [BrainFlow](https://brainflow.org/) which enables the system to connect to the EmotiBit sensor. Since BrainFlow requires WiFi/network to communicate with the sensor, it is imperative that the EmotiBit sensor and linux system are connected to the same WiFi. The documentation for Brainflow can be found on [BrainFlow's Documentation](https://brainflow.readthedocs.io/en/stable/index.html) webpage.

1. zat_ros2_msgs
2. BrainFlow

#### 2.2.2.3. Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher
- BrainFlow (5.18.0)

#### 2.2.2.4. Installation

**brainflow** can be installed using *pip*.
```
python -m pip install brainflow
```

#### 2.2.2.5. Usage

##### 2.2.2.5.1. Sensor Setup

Connect the sensor to the Android device as mentioned in the previous **<< link to Section (III. Sensors) >>**.

##### 2.2.2.5.2. Run the 'emotibit_sdk' package

- Build the workspace as mentioned in **<< link to Section: Building the workspace >>**
- Run the launch file
    ```
    ros2 launch emotibit_sdk launch.py
    ```

> [!NOTE]
> 
> Ensure that the EmotiBit sensors and the Linux system(s) are all connected to the same WiFi network. 


In case of any issues, try troubleshooting. Some troubleshooting steps are mentioned in **<< link to Section: Troubleshooting EmotiBit >>**.


#### 2.2.2.6. Troubleshooting EmotiBit

<details>

<summary> Issues related to ROS2 </summary>

- If the *emotibit_sdk* throws errors and  does not build, check if consor exists in *_ws/src and whether zat_ros2_msgs exists in the same workspace and folder as consor (i.e., *_ws/src)

- If any errors (such as BOARD_NOT_READY_ERROR) occurs, it is probably because the connection was initiated before the sensor was ready. Wait for a few seconds and run the launch file again.

</details>

<details>

<summary> Issues related to EmotiBit sensor </summary>

If the blue LED indicating WiFi connectivity is blinking but no EmotiBit found error occurs, then ensure that both EmotiBit sensor and the linux system are connected to the correct WiFi. If there are multiple networks that are configured on the EmotiBit config file, ensure that the credentials for the network that the Linux system(s) is connected to, is at the beginning of the file. This is because EmotiBit connects to the first network that it finds. However, it is always better to configure only a single network in the EmotiBit config file . If there are still any issues, try connecting the EmotiBit sensor and linux system(s) to a local WiFi hotspot.

</details>

