# ⚡ INNOVEX Core

> **Author:** Sameer Ahmed Ansari ([@sameerahmedansari](https://github.com/sameerahmedansari))

**Lightweight Experimental Operating System Kernel & Process Architecture** — Built by Sameer Ahmed Ansari.

INNOVEX Core is a modular, multi-domain resilience operating system architecture that unifies 6 real-time Edge AI subsystems inside an isolated, browser-native micro-kernel controller with trilingual i18n (`English`, `Hindi`, `Kannada`) and hands-free Web Speech voice command scheduling.

---

## 🧩 Subsystem & Process Modules

1. **`js/tracks/agri_tech.js` — AgriTech Process Hub**: In-browser plant leaf disease diagnostics, organic Jeevamrutha formulation engine, and regional APMC Mandi price arbitrage telemetry.
2. **`js/tracks/health_tech.js` — HealthTech Telemetry**: Emergency donor geo-radar, clinical ASV dosage calculator, 60 FPS Lead-II ECG waveform renderer, and 110-BPM CPR metronome.
3. **`js/tracks/smart_city.js` — Smart City & Scam Sentinel**: Live Open-Meteo telemetry sync, emergency green-corridor routing, and heuristic phishing/scam URL & SMS detector.
4. **`js/tracks/drone_swarm.js` — Robotics & Drone Mission Scheduler**: Leaflet.js GPS waypoint mission planner, Haversine flight distance calculator, thermal vision mode, and Return-to-Launch (RTL).
5. **`js/tracks/industrial_iot.js` — Industrial IoT SCADA**: HTML5 Canvas FFT vibration harmonic spectrogram, bearing fault detection, and toxic gas interlock monitor.
6. **`js/tracks/open_innovation.js` — AI Copilot Process**: Trilingual offline-capable domain copilot answering 50+ operational queries.

---

## 📁 Architecture

```text
innovex-core/
├── index.html
├── css/
│   └── styles.css
├── js/
│   ├── app.js               # Master OS process & navigation controller
│   ├── i18n.js              # Trilingual internationalization engine (EN/HI/KN)
│   ├── voice_commands.js    # Web Speech Recognition command scheduler
│   └── tracks/
│       ├── agri_tech.js
│       ├── drone_swarm.js
│       ├── health_tech.js
│       ├── industrial_iot.js
│       ├── open_innovation.js
│       └── smart_city.js
└── README.md
```

---

## 🚀 Quick Start

Serve the directory with any static HTTP server:

```bash
npx serve .
```

Then open `http://localhost:3000` in a modern browser.

---
*Built by Sameer Ahmed Ansari*
