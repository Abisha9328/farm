# FarmGuard AI – Live Demo

**FarmGuard AI** is a real-time web interface and simulation system designed for early animal intrusion detection in agriculture. The system models a 7-step multi-sensor detection, AI classification, alert dispatch, and automated deterrent workflow to prevent crop damage and human-wildlife conflict.

---

## 🌟 Key Features

* **Multi-Sensor Dashboard**: Tracks status for Acoustic, PIR Motion, Infrared Camera, and GPS modules.
* **Interactive Perimeter & Distance Visualization**: Live distance hero bar and visual radar map showing real-time proximity to farm boundaries (0–200m).
* **7-Step Workflow Pipeline**: Simulates the exact state transitions from initial acoustic detection to automated deterrent activation.
* **AI Species Classification (YOLO Simulation)**: Displays animal species detection, classification confidence score, zone location, and calculated time-to-boundary.
* **Alert System**: Simulates visual banner alerts, real-time alert logs, and Telegram/SMS notification overlays for farmers, local communities, and forest departments.
* **One-Click Simulations**: Included presets for testing responses to **Elephants**, **Wild Boars**, and **Monkeys**.

---

## 🔄 7-Step Detection Workflow

| Step | Stage | Description |
| --- | --- | --- |
| **1** | **Acoustic Detection** | Detects distant animal acoustic signatures up to ~200m away. |
| **2** | **Motion Confirmation** | PIR sensors confirm real physical movement, filtering false alarms. |
| **3** | **Camera Activation** | Activates camera with IR night vision for frame capture. |
| **4** | **AI Processing** | Runs YOLO object detection to identify species and calculate confidence. |
| **5** | **Alert Dispatch** | Triggers visual and system alerts with GPS location and boundary ETA. |
| **6** | **Smart Notification** | Dispatches SMS and Telegram alerts to the farmer and authorities. |
| **7** | **Deterrent Activation** | Triggers strobe lights and acoustic alarms to safely turn back animals. |

---

## 🛠️ Tech Stack

* **Frontend**: HTML5, CSS3 (CSS Variables, Flexbox/Grid, Keyframe Animations)
* **Typography**: Google Fonts (*JetBrains Mono*, *Sora*)
* **Scripting**: Native JavaScript (ES6+, Async/Await event handling)
* **Design System**: Dark-mode tactical UI optimized for mobile and desktop screens.

---

## 🚀 Quick Start

1. **Download the File**: Save the project code as `index.html`.
2. **Launch in Browser**: Open `index.html` directly in any modern web browser (Chrome, Firefox, Safari, Edge). No local web server or build tool required.
3. **Run a Demo**:
* Click **🐘 Elephant**, **🐗 Wild Boar**, or **🐒 Monkey** to execute the multi-step detection cycle.
* Click **📱 Test Telegram Alert** to test the push notification overlay.
* Click **🔄 Reset System** to clear states and restore monitoring mode.



---

## 📊 Dashboard Components

* **Distance Hero**: Shows active animal distance in meters with color-coded safety indicators (`Safe`, `Warning`, `Critical`).
* **Live Farm Map**: Interactive grid map depicting sensor nodes, range perimeters, and animal positioning.
* **System Stats**: Tracks total detections, active deterrent events, and system uptime.
* **Alert Log**: Real-time timestamped event log tracking sensor status changes and system activity.

---
