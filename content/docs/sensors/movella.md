# Movella DOT Sensor

Movella DOT sensor is a wearable device that features a 3D accelerometer, gyroscope, and magnetometer. It transmits information via Bluetooth Low Energy (BLE), providing accurate real-time data on three-dimensional orientation, linear acceleration, angular velocity, and magnetic fields.

Further information related to Movella DOT sensors is provided in the [XSens Documentation](https://www.xsens.com/support/software-documentation). To find the manual scroll down to the "Xsens DOT" documentation and clic the download in the subsection "Xsens DOT user manual". This document contains specifications, and detailed information to get started with the sensors.

## Sensors setup and error handling
Our setup consist on connecting the Movella Dot sensors throguh bluetooth to a Next Unit of Computing (NUC). When connecting the sensors, take the following poing in consideration:
- The battery of the sensors are fully charged and never drop less than 20%.
- The sensors are no more than 4 meters away from the NUC, for a successful connection.
- Once connected, check the frequency rate of the sensors. They were tested at both 60 Hz and 15 Hz. In both cases, the sesnors worked well at around 2 meters. Although the maximum distance measured was 8 meters, the sample rate significantly decreased at 60 Hz. Therefore, it is recommended to keep the sensors at a closer distance.
- Conduct an initial test before starting data collection to verify the BLE handshake was successful.
- If the sensors are kept static for more than 10 minutes, the sensors will enter "sleep mode" and stop streaming.
