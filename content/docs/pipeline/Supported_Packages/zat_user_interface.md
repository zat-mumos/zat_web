---
title: "ZAT User Interface"
weight: 2
bookCollapseSection: false
---

# ROS2 package: [zat_user_interface](https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_user_interface.git)
This package maintains the front end part of the game pipeline. It includes to pages **control panel** webpage **Game Interface** webpage. 

#### 3.2.2.1 Dependencies
 - npm package

 To install the npm package dependency follow the steps mentioned in [npm installation](.game.md#####-3.1.1.3-npm-Installation)

#### 3.2.2.2. Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher

#### 3.2.2.3. Installation

To clone the repository

```
# go to src in the workspace
cd zat_ws/src
# git clone the repository in src folder (if not already done)
git clone https://git.inf.h-brs.de/zat-rhein-ruhr/zat-prototype-demo/zat_games.git
```

#### 3.2.2.4. Server Configuration

This project uses a centralized configuration system to manage the server address. The configuration file is in: `control_panel/src/configs/config.js`.
Default Configuration (Local Development):
```
export const SERVER_CONFIG = {
  BASE_URL: "http://localhost:5000"
};

```

For the network access (other computers), you would need to update the cofig file with your servers IP

```
export const SERVER_CONFIG = {
  BASE_URL: "http://{YOUR_SERVER_IP}:5000"
};

```

> [!NOTE]
> 
> For local development you can set it to localhost.
> **Always include http:// in the URL.**

#### 3.2.2.5. Server Configuration (Ubuntu)

If you are using Ubuntu system make sure to all port 5000 through the firewall:
```
sudo ufw allow 5000/tcp
sudo ufw status

```

#### 3.2.2.6 Usage

##### 3.2.2.6.1 For control pannel
1. Navigate to the control panel directory
```
cd src/zat_user_interface/control_panel/
```
2. Install dependencies 
```
npm install
```
3. To start
```
npm start
```

##### 3.2.2.6.2 For language learning game interface
1. Navigate to the control panel directory
```
cd src/zat_user_interface/language_learning/
```
2. Install dependencies 
```
npm install
```
3. To start
```
npm start
```
