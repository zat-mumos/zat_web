---
title: "Quick Start"
weight: 2
---

# Quick Start

This page gives you a fast walkthrough of a typical session - from launching the app and connecting the sensors to recording and saving your data.

Before getting started, please make sure all prerequisites are installed. Follow the steps in the [Setting Up the System](../system-setup/_index.md) page to set up your environment.

## Launching the Pipelines

ZAT MuMoS includes implementation of mutliple pipelines. Follow the instructions in the [Pipeline Section](./docs/pipeline/_index.md) to run the required one and return back to the Quick start to launch the app.

## Launching the app
### Step 1 — Start the Backend

To launch the backend:
```bash
# Example — replace with your actual backend start command
ros2 launch session_manager session_manager.launch.py
```

<!-- TODO: replace with actual backend launch command -->

### Step 2 — Launch the UI

In order to launch the GUI, npm should be installed.
To see the version of npm and verify it’s installed on the system:
```bash
$ npm --version
or
$ npm -v
```

To install npm on Ubuntu, Debian, and Linux Mint:
```bash
$ sudo apt install npm
OR
$ sudo apt install npm nodejs
```

Navigate to respective directory:
`cd src/zat_user_interface/control_panel/`


Then run:
```bash
npm install
```

In case of dependency problems try:
```bash
npm install --force
```

### Starting

**Make sure your backend server is running before opening the UI. All sensor data and recording commands flow through it.**

To launch the GUI, go to the respective directory and run:
```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

{{< figure src="/images/HomeScreen.png" alt="Home Screen" >}}


### Step 3 — Check Your Sensors

Use the side panel to navigate to each sensor view and confirm live data is streaming:

- **Movella** — Roll, Pitch, Yaw graphs should be updating
- **EmotiBit** — PPG, EDA, and other streams should appear
- **eSense** — Temperature graph should be updating

If a graph is empty, the corresponding sensor may not be connected or publishing data yet.

### Step 4 — Configure Topics to Record

Navigate to **Saver Panel** from the side menu.

1. The panel will list all available ROS topics and their active status.
2. Check the topics you want to record. Leave all boxes unchecked to record **everything**.
3. Click **Send** to apply your selection.

{{< figure src="/images/SaverPanel.png" alt="Saver Panel" >}}


### Step 5 — Start Recording

Click the green **START** button in the Saver Panel. The LED indicator next to the heading will turn green to confirm recording is active.

{{< hint warning >}}
⚠️ Always confirm the LED indicator is green before beginning an experiment session.
{{< /hint >}}

### Step 6 — Stop Recording

Click the red **STOP** button when your session is complete. The status message below the buttons will confirm the recording has stopped.

---

## What's Next?

- Read the full [UI Guide](./docs/ui-guide/_index.md) for a detailed breakdown of every panel and for steps to run the UI application.
- To know more about the compatible sensors, read the [Sensors page](./docs/sensors/_index.md)
