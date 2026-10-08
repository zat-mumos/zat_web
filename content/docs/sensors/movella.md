# Movella DOT Sensor

The Movella DOT sensor is a wearable device that collects accurate data on human motion tracking, orientation estimation, and kinematic analysis. It features a 3D accelerometer, gyroscope, and magnetometer. These sensors transmit information via Bluetooth Low Energy (BLE), providing accurate real-time data on three-dimensional orientation, linear acceleration, angular velocity, and magnetic fields.

Each sensor sends 16 numbers:
- Quaternion (x,y,z,w)
- Euler angles (roll, pitch, yaw)
- Acceleration (x,y,z)
- Gyroscope (x,y,z)
- Magnetometer(x,y,z)

To capture motion, Movella sensors contain wireless IMU units and a dongle that connects them to a PC. They are also equipped with velcro straps for attaching them to the wrists, ankles and upper arms.

## Hardware Requirements

A dedicated Host PC with the following characteristics is necessary to process the motion data:

- CPU 64-bit (x86_64) architecture (amd64)
- Ubuntu 22.04 LTS cleanly installed with full desktop version
- Internet connectivity (wired or wireless)
- Bluetooth 5.0 or higher (BLE required)
- Administrator or sudo access to the system

### Sensors Setup and Error Handling
Our setup consist on connecting the Movella Dot sensors through Bluetooth to a PC. When connecting the sensors, consider the following:
- Performance will decrease if the battery of the sensors drops below 20%. Before turning on the sensors, ensure they are charged. Under normal circumstances, a green LED will turn on when the battery is fully charged. If the battery is between 20% and 90%, the LED will fade in and out every two seconds. If the battery is less than 20%, a yellow LED will fade in and out every two seconds.
- The sensors are no more than 4 meters away from the PC for a successful connection.
- Once connected, check the frequency rate of the sensors by calling `output_rate`. They were tested at both 60 Hz and 15 Hz. In both cases, the sensors worked well at around 2 meters. Although the maximum distance measured was 8 meters, the sample rate significantly decreased at 60 Hz. Therefore, it is recommended to keep the sensors at a closer distance.
- Run the `movella_launch.py` file to conduct an initial test before starting data collection to verify the BLE handshake was successful.
- If the sensors are kept static for more than 10 minutes, the sensors will enter in "power saving mode" (LED turns off) and stop streaming. Press the power button or shake it to wake it up.


Further information related to Movella DOT sensors is provided in the [XSens Documentation](https://www.xsens.com/support/software-documentation). 
{{<figure src="/images/MovellaUserManual.png" alt="Webpage for Movella User Manual">}}
To find the manual scroll down to the "Xsens DOT" documentation and click the download in the subsection "Xsens DOT user manual". This document contains specifications, and detailed information to get started with the sensors.


## Integration to the SensorKoffer pipeline

To know more about running the ROS2 package for movella, check this [Section on Movella ROS2 package](../pipeline/Supported_Packages/ZAT%20Wearables/movella_pkg.md) in [Pipeline](../pipeline/_index.md).