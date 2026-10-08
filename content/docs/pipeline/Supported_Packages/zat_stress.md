---
title: "ZAT Stress"
weight: 2
bookCollapseSection: false
---
# ROS2 package: zat_stress

**zat_stress** is a ROS2 package with ROS2 nodes related to processing the signals for stress detection and predicting labels.  This is included in the [consor](https://github.com/zat-mumos/consor) repository. This pipeline is divided into 3 parts. They are:
1. Extract features
2. Predict/Infer labels
3. Get responses based on the predictions 


### Requirements & Dependencies

This package integrates code from repository [Stress-Management-using-Physiological-Signals-and-conversational-agents](https://github.com/prachi0711/Stress-Management-using-Physiological-Signals-and-conversational-agents.git).  The required files from this repository is added in a separate *vendor* folder along with its LICENSE.

### Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.10
- Scikit-learn (v.1.17.2)

## Installation

The installation steps are mentioned below. Use **BASH** shell to execute this commands. If the *src* folder does not exist, create one with the step bellow and navigate to it.
```
# create src in the workspace
cd $HOME
mkdir -p zat_ws/src
``` 

```
# go to the src folder
cd zat_ws/src
```
Copy or move the *consor* folder from the downloaded release into the src directory. This should include the *zat_stress* package.

## Build and source the workspace
Once the *zat_stress* package has been added to the src directory, build the workspace and source the environment:

```
cd ..
colcon build --packages-select zat_stress
source install/setup.bash
```

## Usage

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
