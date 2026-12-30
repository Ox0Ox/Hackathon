# Hackathon Projects Monorepo

![Hackezee 2025](https://img.shields.io/badge/Hackezee_2025-Runner--Up_(Recon_Bot)-FF9800?style=flat-square)
![Embedded](https://img.shields.io/badge/Embedded-Arduino_Mega_%2B_ESP8266-00979D?style=flat-square)
![Web](https://img.shields.io/badge/Web-Next.js_14_%7C_MongoDB_%7C_React-000000?style=flat-square)
![Extension](https://img.shields.io/badge/Chrome-Manifest_V3-4285F4?style=flat-square)

A collection of rapid hardware, embedded IoT, full-stack web, and AI browser-extension prototypes built during competitive 8-to-24-hour hackathons.

---

## 📂 Sub-Projects Overview

### 1. [`Hackezee25/`](./Hackezee25) — Recon-Bot / EcoBot-Crawler *(Runner-Up, Hackezee Hackathon 2025)*
An 8-hour hardware build of a teleoperated hazard-zone reconnaissance rover designed to scout toxic gas leaks and structural collapses before human first responders enter.
- **Dual-MCU Hardware Architecture:**
  - **ESP8266 Gateway ([`Rover full/ESP/ESP.ino`](./Hackezee25/Rover%20full/ESP/ESP.ino)):** Hosts an embedded HTML5 dashboard on HTTP Port `80` and a bidirectional `WebSocketsServer` on Port `81`. Sweeps two back-to-back `HC-SR04` ultrasonic sensors (`dist1` Rear, `dist2` Front) across $180^\circ$ every $25\text{ ms}$ on a servo (`GPIO 2`) to achieve a **full $360^\circ$ polar radar scan**.
  - **Arduino Mega 2560 Controller ([`Rover full/ARDUINO/ARDUINO.ino`](./Hackezee25/Rover%20full/ARDUINO/ARDUINO.ino)):** Communicates with the ESP8266 over a `115200` baud hardware UART JSON bridge (`Serial1`). Drives 4 DC motors via dual L298N H-bridges (differential drive & zero-radius skid-steer rotation) and samples `DHT11` (Temp/Humidity), `MQ135` (Air Quality), `MQ3` (Alcohol/Vapor), and `MQ7` (Carbon Monoxide, with automatic $>400$ ADC high-CO motor cutoff in [`Wheels.ino`](./Hackezee25/Wheels/Wheels.ino)).
  - **Real-Time Radar & Teleop Dashboard ([`Radar1.html`](./Hackezee25/Radar1.html) & [`Radar.html`](./Hackezee25/Radar.html)):** HTML5 Canvas phosphor-style persistence radar (`lifespan` decay) with 2D virtual joystick differential-drive mixing and live gas sensor cards.
  - 📊 **Presentation:** [`Hackezee-Hackathon-Entry-or-Robotics-Domain.pptx`](./Hackezee25/Hackezee-Hackathon-Entry-or-Robotics-Domain.pptx)

---

### 2. [`CodeFusion/grievance/`](./CodeFusion/grievance) — "VoiceIT" Civic Grievance Platform
A centralized civic issue reporting and tracking web application built with **Next.js 14 (App Router)**, **NextAuth.js** (Google & GitHub OAuth), **MongoDB / Mongoose**, **Tailwind CSS**, and **`react-easy-crop`**.
- **Features:**
  - OAuth sign-in with automatic MongoDB user provisioning and live username availability checking (`/api/check-username`).
  - 7 civic grievance categories (`waste-drainage`, `road`, `electricity`, `community`, `transport`, `water`, `other`) with pincode filtering.
  - Client-side `1000:384` banner photo cropping (`getCroppedImg.js`) and multi-file Base64 attachment uploads (`/api/issue`).
- 📊 **Presentation:** [`CodeFusion/PackAByte.pdf`](./CodeFusion/PackAByte.pdf)

---

### 3. [`vigil-extension/`](./vigil-extension) & [`VigilAI/`](./VigilAI) — Vigil AI Browser Extension & Engine
- **`vigil-extension`:** Chrome/Edge **Manifest V3** extension that injects an in-page floating `"Fact Check"` button (`#vigil-fact-check-btn`) across YouTube, Instagram, X/Twitter, and news articles, communicating via a background service worker (`service-worker.js`) with the local FastAPI backend (`http://localhost:8000/analyze`) to render an in-page trust score and verification modal.
- **`VigilAI`:** Full-stack hackathon deployment of the multimodal misinformation detection engine ([`./VigilAI`](./VigilAI)) combining FastAPI, `yt-dlp`, OpenCV, SerpAPI live web/news verification, Google Gemini, and a React + Tailwind CSS interface.
