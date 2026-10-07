---
title: "SROS"
weight: 8
bookCollapseSection: false
---
# SROS Information

SROS is a DDS-Security integration built into ROS 2 that enhances security by implementing a Service Plugin Interface (SPI) architecture. This integration currently includes the following components:

- **Authentication:** Each domain participant must have a public and private key to verify their identity.
- **Access Control:** Governance and permissions files (XML) are required for each domain participant to define and enforce restrictions.
- **Cryptography:** This component manages encryption, decryption, signing, hashing, and more. Both authentication and access control rely on this plugin to validate signatures.

When you execute the `security.launch.py` file, it generates a `keystore` folder that contains three additional folders: `enclave`, `public`, and `private`. The `public` and `private` folders are essential for the authentication plugin, while the `enclave` folder includes all the necessary security files for each existing node.

After the keystore files are created, three environment variables are set:
- `ROS_SECURITY_KEYSTORE`: points to the root of the keystore directory tree
- `ROS_SECURITY_ENABLE`: works as a master on/off switch for the security features
- `ROS_SECURITY_STRATEGY`: manages the communication between participants according to their security features

All specified nodes are now running in secure mode. To test the security feature, open a new terminal and attempt to access the nodes or topics information. Since all data is encrypted, you will not be able to access it until you activate the environment variables in the new terminal.

> [!TIP]
> For more detailed information about ROS 2 Security Integration visit: [ROS 2 DDS-Security integration](http://design.ros2.org/articles/ros2_dds_security.html)

## Enable SROS step by step

- Install required packages
``` 
sudo apt update
sudo apt install libssl-dev
```

- Enable security features in the default ROS Middleware Interface (RMW) layer:
```
colcon build --symlink-install --cmake-args -DSECURITY=ON --packages-select fastrtps rmw_fastrtps_cpp rmw_fastrtps_dynamic_cpp rmw_fastrtps_shared_cpp
```

> [!TIP]
> Further information on "Setting up Security" can be found at [Ros 2 Documentation](https://docs.ros.org/en/humble/Tutorials/Advanced/Security/Introducing-ros2-security.html)


### Create keys, get the nodes enclaves, and run the full pipeline
- Inside `zat_ws` run the following command to run the pipeline without the SROS encryption
```
ros2 launch zat_launcher wearable_sensor_launch.py
```

- SROS is by default set as "false". To enable the security while running the full pipeline add the security value "true"
```
ros2 launch zat_launcher wearable_sensor_launch.py security:=true
```

- Any other value added to security, will throw an error

> [!NOTE]
> Security feature can only be set before running the pipeline. After that, the process has to be stopped to change it.

### View information

- For every new terminal you open, source your workspace and run
```
cd src/zat_launcher
security_setup.sh
```

- To check nodes or topics use the following commands:
```
ros2 topic list --no-daemon --spin-time 3
ros2 node list --no-daemon --spin-time 3
```

- If everything is setup correctly, you will be able to visualize nodes and topics information. For `echo` use also `--no-daemon` as in the following example:
```
ros2 topic echo </topic_name> --no-daemon --spin-time 3
```


> [!NOTE]
> Public key and enclaves have to be shared among systems for a correct decryption. Private key should remain private and not be shared.
