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
- Numpy (1.26.4)
- Scikit-learn (v.1.17.2)
- Neurokit2 (v0.2.12)
- PyTorch (v2.2.0)

## Installation

The installation steps are mentioned below. Use **BASH** shell to execute this commands. If the *src* folder does not exist, create one with the step bellow and navigate to it.
```
pip install numpy==1.26.4
```
```
pip install neurokit2
```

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


## Troubleshooting

### 'No Module named neurokit2' in zat_ws/install/...

If this error occurs even after installing neurokit2, it is probably because the ros2 node is executed in an environment

1. Check where the module was installed using
    ```
    which pip
    ```
2. Confirm that neurokit2 was installed
    ```
    pip show neurokit2
    ```
    If no output, then run `pip install neurokit2` to install the module
3. If neurokit is installed but no found by the ros2 node, run
    ```
    # check if the environment/location path where neurokit2 is installed is in the list
    echo $PYTHONPATH
    ```
    If the output does not include the path/location where neurokit is installed, run
    ```
    export PYTHONPATH="/home/\<user\>/\<path to enviroment\>/lib/python3.10/site-packages:$PYTHONPATH"
    ```

### Numpy/Neurokit version error

If any errors occur due to numpy, uninstall the installed version and install numpy version 1.26.4 
```
pip install numpy==1.26.4
```

If there are any errors due to neurokit versions, first install numpy 1.26.4 as mentioned above and then install neurokit2 again
```
pip install neurokit2==0.2.12
```