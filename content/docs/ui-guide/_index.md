---
title: "UI Guide"
weight: 6
bookCollapseSection: true
---

# UI Guide

This section documents every screen and panel in the Session Manager interface. Use the sidebar to navigate to a specific component, or read the pages in order for a complete walkthrough.

<details>

<summary> Steps to run the UI application </summary>

### Running the Application

Start the development server:

Navigate to respective directory:
cd src/zat_user_interface/control_panel/
```bash
npm start
```

The app will be available at [http://localhost:3000](http://localhost:3000) by default. It will automatically reload when you make changes to source files.

#### Building for Production

To create an optimised production build:

```bash
npm run build
```

The output will be placed in the `build/` directory and can be served with any static file server.

---

### Verifying the Setup

Once the app is running, open it in your browser. You should see the Session Manager home screen:

{{< figure src="/images/HomeScreen.png" alt="Topic Configuration" >}}


If the UI loads but sensor panels show no data, check that:

1. The backend server is running.
2. The `BASE_URL` in `config.js` is correct.
3. Your browser console (F12 → Console) shows no network errors.

---

### Troubleshooting

#### 1. Sensor data does not appear
Open the browser developer console and look for failed network requests. The UI polls the backend every 500 ms; a connection error will be logged there.

#### 2. Blank page after `npm start`
Ensure you are using a supported Node.js version. Run `node -v` and compare against the table above.

</details>

## Overview

The Session Manager is a React-based web application for monitoring live sensor streams and controlling data recording sessions. It connects to a backend server that aggregates data from multiple sensor devices.

The interface is divided into two areas:

- **Side Panel (navigation)** — links to each sensor view and the saver controls
- **Main Content Area** — displays the active page (graphs, controls, etc.)

{{< hint info >}}
{{< figure src="/images/MovellaPanel.png" alt="Topic Configuration" >}}
{{< /hint >}}

## Pages at a Glance

| Page | Purpose |
|---|---|
| [Home]({{< relref "/docs/ui-guide/home" >}}) | Landing screen shown on startup |
| [Movella Sensors]({{< relref "/docs/ui-guide/movella" >}}) | Live IMU data from up to 5 Movella sensors |
| [EmotiBit]({{< relref "/docs/ui-guide/emotibit" >}}) | Live biometric streams from the EmotiBit device |
| [eSense]({{< relref "/docs/ui-guide/esense" >}}) | Live temperature from the eSense earable |
| [Saver Panel]({{< relref "/docs/ui-guide/saver-panel" >}}) | Topic selection and recording start/stop |
