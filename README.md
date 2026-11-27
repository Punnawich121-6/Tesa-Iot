<div align="center">

# 🔥 FireBot — Firefighter Robot IoT Demo

**A firefighting robot digital twin with a 3D drive console, LiDAR mapping, and an MQTT bridge to Bitstream Studio.**

Built for the TESA IoT Hackathon.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

## ✨ Features

- **3D model viewer** (`index.html`): inspect the firefighter robot STL model with orbit controls
- **Drive console** (`console.html`): drive the robot in a 3D scene with a simulated RPLIDAR A1 and a live occupancy-grid map
- **MQTT telemetry**: publishes wheel RPM, odometry, and pose so a digital twin can follow the robot in real time
- **Fire Control dashboard** (`Pancabo Fire Control.html`): fleet monitoring dashboard patched to read live data instead of random simulation
- **Debug tools** (`tools/`): Python scripts to watch topics, probe subscribers, and publish fake wheel data

## 🏗️ Architecture

```
console.html ──ws://127.0.0.1:8883──► Bitstream MQTT Broker ──► MQTT Subscriber node
 (browser)                              (VS Code extension)        ├─► Part Spin ×2
                                                                   └─► Part Transform
```

| Port | Protocol | Used by |
|---|---|---|
| `1883` | MQTT over TCP | Python scripts, ESP32 |
| `8883` | MQTT over WebSocket | `console.html` |

## 📁 Project Structure

```
├── index.html                   # 3D model viewer
├── console.html                 # Drive console + LiDAR map + MQTT publisher
├── mqtt-test.html               # Minimal MQTT connection test
├── Pancabo Fire Control.html    # Fleet monitoring dashboard
├── model/                       # Robot body and wheel STL models
├── tools/
│   ├── firebot_bridge.js        # Live data bridge for the dashboard
│   ├── patch_pancabo.py         # Injects the bridge into the dashboard bundle
│   ├── mqtt_watch.py            # Watch traffic on the broker
│   ├── mqtt_probe.py            # Find which topic a subscriber listens to
│   └── mqtt_fake_wheels.py      # Publish fake wheel data for testing
└── BITSTREAM-SETUP.md           # Step-by-step Bitstream Studio setup (Thai)
```

## 🚀 Getting Started

1. Open Bitstream Studio in VS Code and start its MQTT broker.
2. Serve this folder locally:
   ```bash
   python3 -m http.server 8000
   ```
3. Open `http://localhost:8000/console.html` and drive the robot.
4. Test the broker without a browser:
   ```bash
   pip install paho-mqtt
   python3 tools/mqtt_watch.py 'firebot/#'
   python3 tools/mqtt_fake_wheels.py --hz 5
   ```

See [`BITSTREAM-SETUP.md`](BITSTREAM-SETUP.md) for the full digital twin wiring guide.

## 📡 MQTT Topics

| Topic | Payload |
|---|---|
| `firebot/tesa-demo/robot/R1/twin` | Flat telemetry for the digital twin (`rpmL`, `rpmR`, `x`, `y`, `thetaDeg`, …) |
| `firebot/tesa-demo/robot/R1/drive` | Full drive state (`currentA`, `tempC`, `slip`, `stalled`) |
| `firebot/tesa-demo/robot/R1/scan` | LiDAR scan data |
