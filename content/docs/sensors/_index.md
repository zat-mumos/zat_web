---
title: "Sensors"
weight: 1
bookCollapseSection: true
---

# Sensors

The SensorKoffer supports multiple sensors. This section provides detailed information about the setting up these sensors.

### Supported Sensors

The SensorKoffer currently supports the following sensors:
1. eSense
2. Movella
3. EmotiBit
4. OpenBCI


## 1. eSense Sensor

The [eSense sensors](https://mindfield-esense.com/en/) are biofeedback devices from mindfield. The eSense sensors currently supported by the SensorKoffer pipeline is as follows:
- eSense Skin Response
- eSense Temperature
- eSense Respiration

### 1.1 Sensor Setup Procedure

eSense sensors can be connected via an Android or an iOS device. We have used the eSense SDK with an Android tablet. The eSense SDK for Android is modified to be able to send data using Lab Streaming Layer (LSL). The SensorKoffer communicates with the Android application using LSL. The conductance, temperature and respiration data can be obtained from the sensor with this setup.


#### 1.1.1. Skin Response Sensor

The skin response sensor measures skin conductance. Skin conductance is dependent on the activity of the sweat glands. The more sweaty the hands are, the more moisture it has, higher the skin conductance is. The unit for measuring skin conductance is microSiemens. More information about skin conductance can be found in [section: General information about skin conductance](https://help.mindfield.de/en/skin-response-manual#General%20information%20about%20skin%20conductance) on the [eSense Skin Response Manual](https://help.mindfield.de/en/skin-response-manual). 

##### Components
eSense provides with a standardised push button electrode connector that can be used with different kinds of electrodes. There are Velcro electrodes, Fingerclips and Gel electrodes using which skin conductance can be measured. More information about the electrodes can be found in [section: Electrode types](https://help.mindfield.de/en/skin-response-manual#Electrode%20types) on the [eSense Skin Response Manual](https://help.mindfield.de/en/skin-response-manual).<br><br>
The components used in this project are shown in the diagram below:

{{<figure src="/images/ComponentsEsenseConductance.jpg" alt="Components: eSense Skin Response Sensor">}}

- Mindfield eSense Skin Response Sensor
- Velcro Electrodes
- Finger Clips
- Adapter for headphone jack to USB-C

eSense provides gel electrodes as well and they can be used to measure skin conductance. However, since they are disposable and single-use, we have only used the other electrodes.  

##### Electrodes
To measure skin conductance, eSense provides velcro electrodes and finger clips. We have noticed that finger clips are more comfortable and easy to use.
The electrodes can be placed as shown in diagrams below. This information is also available in [section: Possible electrode positions](https://help.mindfield.de/en/skin-response-manual#Possible%20electrode%20positions) on the [eSense Skin Response Manual](https://help.mindfield.de/en/skin-response-manual).

###### Velcro Electrodes

<!-- ![Position-eSense Skin Response- VelcroElectrodes1](Conductance6.jpg) ![Position-eSense Skin Response- VelcroElectrodes2](Conductance7.jpg) -->
<p>
    {{<figure src="/images/Conductance6.jpg" alt="Position-eSense Skin Response- VelcroElectrodes1" width="30%">}} 
    {{<figure src="/images/Conductance7.jpg" alt="Position-eSense Skin Response- VelcroElectrodes2" width="30%">}}
</p>

###### Finger Clips
<p>
    {{<figure src="/images/Conductance1.jpg" alt="Position-eSense Skin Response- FingerClips1" width="30%">}}
    {{<figure src="/images/Conductance5.jpg" alt="Position-eSense Skin Response- FingerClips2" width="30%">}}
</p>



#### 1.1.2. Temperature Sensor

The eSense temperature sensor measures the skin temperature. The unit of measurement is degree Celsius (<sup>o</sup>C). More information about this sensor can be found in [section: Skin temperature in general](https://help.mindfield.de/en/temperature-manual#Skin%20temperature%20in%20general) in the [eSense Temperature Manual](https://help.mindfield.de/en/temperature-manual).

##### Components

The components used in this project are shown in the diagram below:

{{<figure src="/images/ComponentsEsenseTemperature.jpg" alt="Components: eSense Temperature Sensor">}}

- Mindfield eSense Temperature Sensor
- Velcro Electrodes
- Finger Clips
- Adapter for headphone jack to USB-C

##### Sensor positions

There are a few ways in which the eSense temperature sensor can be used.
1. Hold the sensor between index and thumb<br><br>
{{<figure src="/images/Temperature2.jpg" alt="Position1-eSense Temperature Sensor" width="30%">}}

2. A velcro strap provided from esense can be used to attach the sensor to the finger<br><br>
{{<figure src="/images/Temperature3.jpg" alt="Position1-eSense Temperature Sensor" width="30%">}}

3. eSense recommends using the fingerclips that is included in the kit.<br><br>
{{<figure src="/images/Temperature4.jpg" alt="Position1-eSense Temperature Sensor" width="30%">}}

<br>
Another way to place the sensor is to attach it using a medical tape. This information is also available in [section: Possible fixations of the sensor](https://help.mindfield.de/en/temperature-manual#Possible%20fixations%20of%20the%20sensor) in the [eSense Temperature Manual](https://help.mindfield.de/en/temperature-manual).



#### 1.1.3. Respiration Sensor

The respiration sensor is to be fitted around the chest with a belt. When breathing, our abdomen and chest rise and fall. So when we breathe, this belt will also stretch. This is used to measure respiration. The unit of measurement is Respiration Amplitude (RA). More information about respiration can be found in [section: General Information about Breathing and Breathing Training](https://help.mindfield.de/en/respiration-manual#General%20Information%20about%20Breathing%20and%20Breathing%20Training) and respiration sensor can be found in [section: Introduction to eSense Respiration](https://help.mindfield.de/en/respiration-manual#Introduction%20to%20eSense%20Respiration) on the [eSense Respiration Manual](https://help.mindfield.de/en/respiration-manual).

##### Components

The components used in this project are shown in the diagram below:
<br><br>
{{<figure src="/images/ComponentsEsenseRespiration.jpg" alt="Components: eSense Respiration Sensor">}}

- Mindfield eSense Respiration Sensor
- Mindfield eSense Skin Response Sensor
- eSense Respiration Stretch Strap
- Adapter for headphone jack to USB-C

###### Sensor position

The respiration sensor is to be fitted on the belt worn across the chest or abdomen. The fitting of the belt should not be too tight. The respiration sensor should then be connected to the push button electrode connector for the skin response sensor as shown in the diagram below. More information can be found in [section: Instructions for eSense Respiration](https://help.mindfield.de/en/respiration-manual#Operating%20Instructions%20for%20eSense%20Respiration) on the [eSense Respiration Manual](https://help.mindfield.de/en/respiration-manual).
<br><br>
{{<figure src="/images/Respiration4.jpg" alt="Position-eSense Respiration Sensor" width="30%">}}

### 1.2. Integration to the SensorKoffer pipeline

To know more about this setup, refer to **<< link to Section 04 - ZAT-Pipeline >>**


## 3. EmotiBit Sensor

The [EmotiBit sensors](https://www.emotibit.com/) are a wearable sensor module that is capable of collecting emotional, psychological and movement data. In the sensorkoffer, we use [BrainFlow](https://brainflow.org/) to communicate with the sensor and collect data. The following modalities can be obtained from the sensor with this setup:
- Accelerometer
- Gyroscope
- Magnetometer
- PPG
- EDA
- Temperature

### 3.1 Components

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

### 3.2. Sensor Setup Procedure

#### Setting up the EmotiBit Sensor

Refer to the EmotiBit documentation page: [Getting Started with EmotiBit](https://github.com/EmotiBit/EmotiBit_Docs/blob/master/Getting_Started.md#getting-started-with-emotibit) for information about EmotiBit and instructions on setting up the EmotiBit sensor.

#### Running the EmotiBit Sensor

Once the EmotiBit sensor is setup, the following steps can be used to start the EmotiBit sensor.

1. The EmotiBit sensor can be switched ON using a battery. This can also be done with the help of a USB cable, one end of which can be plugged to the sensor and the other end to the laptop.
2. Once the sensor turns on, on its left side, a BLUE light will turn on. Wait for the BLUE light to start blinking.
3. Once the BLUE light is blinking, it means that the sensor was able to find and connect to an available WiFi network.
4. If the BLUE light does not blink and is steady on starting the sensors, there could be different reasons (have a look at section A on [EmotiBit support](https://help.emotibit.com/support/solutions/articles/51000440124-help-i-m-having-trouble-connecting-to-emotibit-)) page.

To know more, refer to the [EmotiBit documentation](https://github.com/EmotiBit/EmotiBit_Docs).

### 3.3. Integration to the SensorKoffer pipeline

To know more about this setup, refer to **<< link to Section 04 - ZAT-Pipeline >>**


## 4. OpenBCI Sensor

[OpenBCI](https://openbci.com/) is an open source platform that provides tools for brain-computer interfacing. In the sensorkoffer, we utilise [BrainFlow](https://brainflow.org/) to communicate with the sensor and collect data. The following modalities can be obtained from the sensor with this setup:
- EEG
- ECG
- EMG
- EOG

### 4.2. Components

The components used in this project are shown in the diagram below:
<br><br>
{{<figure src="/images/ComponentsOpenbci2.jpg" alt="Components: OpenBCI Sensor">}}

- Ganglion board with a board case
- Ganglion dongle
- Snap electrode cables
- Gold cup electrodes
- Flat snap electrodes
- Comb electrodes
- Earclip electrodes
- Headband
- Battey
- USB charger

### 4.3. Sensor Setup Procedure

Refer to the links below to setup the OpenBCI sensor
- [Ganglion board](https://docs.openbci.com/Ganglion/GanglionLanding/)
- [EEG Headband Kit](https://docs.openbci.com/AddOns/Headwear/HeadBand/)

#### EEG Setup

Refer to the [OpenBCI Getting Started page for EEG Setup](https://docs.openbci.com/GettingStarted/Biosensing-Setups/EEGSetup/) for instructions on setting up OpenBCI for EEG. 


### 4.4. Integration to the SensorKoffer pipeline

To know more about this setup, refer to **<< link to Section 04 - ZAT-Pipeline >>**
