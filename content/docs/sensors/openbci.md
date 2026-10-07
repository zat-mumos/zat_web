# OpenBCI Sensor

[OpenBCI](https://openbci.com/) is an open source platform that provides tools for brain-computer interfacing. In the sensorkoffer, we utilise [BrainFlow](https://brainflow.org/) to communicate with the sensor and collect data. The following modalities can be obtained from the sensor with this setup:
- EEG
- ECG
- EMG
- EOG

## Components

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

## Sensor Setup Procedure

Refer to the links below to setup the OpenBCI sensor
- [Ganglion board](https://docs.openbci.com/Ganglion/GanglionLanding/)
- [EEG Headband Kit](https://docs.openbci.com/AddOns/Headwear/HeadBand/)

### EEG Setup

Refer to the [OpenBCI Getting Started page for EEG Setup](https://docs.openbci.com/GettingStarted/Biosensing-Setups/EEGSetup/) for instructions on setting up OpenBCI for EEG. 


## Integration to the SensorKoffer pipeline

To know more about running the ROS2 package for openBCI, check this [Section on OpenBCI ROS2 package](../pipeline/Supported_Packages/ZAT%20Wearables/openbci_pkg.md) in [Pipeline](../pipeline/_index.md).
