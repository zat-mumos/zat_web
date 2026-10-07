# EmotiBit Sensor

The [EmotiBit sensors](https://www.emotibit.com/) are a wearable sensor module that is capable of collecting emotional, psychological and movement data. In the sensorkoffer, we use [BrainFlow](https://brainflow.org/) to communicate with the sensor and collect data. The following modalities can be obtained from the sensor with this setup:
- Accelerometer
- Gyroscope
- Magnetometer
- PPG
- EDA
- Temperature


## Components

The components used in this project are shown in the diagram below:
<br><br>
{{<figure src="/images/ComponentsEmotibit2.jpg" alt="Components: EmotiBit Sensor">}}

- EmotiBit Sensor
- microSD card
- microSD card reader
- 400mAh battery
- USB Charger
- Emoti-stretch Straps
- MicroUSB cable

## Sensor Setup Procedure

### Setting up the EmotiBit Sensor

Refer to the EmotiBit documentation page: [Getting Started with EmotiBit](https://github.com/EmotiBit/EmotiBit_Docs/blob/master/Getting_Started.md#getting-started-with-emotibit) for information about EmotiBit and instructions on setting up the EmotiBit sensor.

### Running the EmotiBit Sensor

Once the EmotiBit sensor is setup, the following steps can be used to start the EmotiBit sensor.

1. The EmotiBit sensor can be switched ON using a battery. This can also be done with the help of a USB cable, one end of which can be plugged to the sensor and the other end to the laptop.
2. Once the sensor turns on, on its left side, a BLUE light will turn on. Wait for the BLUE light to start blinking.
3. Once the BLUE light is blinking, it means that the sensor was able to find and connect to an available WiFi network.
4. If the BLUE light does not blink and is steady on starting the sensors, there could be different reasons (have a look at section A on [EmotiBit support](https://help.emotibit.com/support/solutions/articles/51000440124-help-i-m-having-trouble-connecting-to-emotibit-)) page.

To know more, refer to the [EmotiBit documentation](https://github.com/EmotiBit/EmotiBit_Docs).

## Integration to the SensorKoffer pipeline

To know more about this setup, refer to this [Section on EmotiBit ROS2 package](../pipeline/Supported_Packages/ZAT%20Wearables/emotibit_sdk.md) in [Pipeline](../pipeline/_index.md)
