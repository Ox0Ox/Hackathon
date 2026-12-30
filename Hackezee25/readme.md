# Recon-Bot / EcoBot-Crawler — Hackezee 2025 (Runner-Up, Robotics Domain)

An 8-hour rapid physical build of a teleoperated hazard-zone reconnaissance rover engineered to scout toxic gas leaks and structural obstructions ahead of human first responders.

📊 **Pitch & Architecture Deck:** [`Hackezee-Hackathon-Entry-or-Robotics-Domain.pptx`](./Hackezee-Hackathon-Entry-or-Robotics-Domain.pptx)

---

## System Architecture

```text
[Browser Dashboard: Radar1.html / ESP Port 80]
        ▲  Bidirectional JSON over WebSockets (Port 81)
        ▼
[ESP8266 Wi-Fi Gateway: Rover full/ESP/ESP.ino]
   ├── Sweeps dual back-to-back HC-SR04 ultrasonics across 180° (25 ms/step) -> 360° Polar Radar
   └── Bridges motor joystick commands & sensor telemetry over 115200-baud UART (Serial1)
        ▲
        ▼
[Arduino Mega 2560 Controller: Rover full/ARDUINO/ARDUINO.ino]
   ├── Dual L298N H-Bridges -> 4-wheel differential drive & zero-radius skid-steer
   └── Environmental Array -> DHT11 (Temp/Humidity), MQ135 (Air Quality), MQ3 (Vapors), MQ7 (CO)
```

---

## Folder Guide

| Path | Role |
| :--- | :--- |
| [`Rover full/ESP/ESP.ino`](./Rover%20full/ESP/ESP.ino) | ESP8266 HTTP (`:80`) + WebSocket (`:81`) server, dual ultrasonic 360° radar sweep, and UART JSON relay. |
| [`Rover full/ARDUINO/ARDUINO.ino`](./Rover%20full/ARDUINO/ARDUINO.ino) | Arduino Mega 2560 motor mixing (dual L298N) and multi-gas/DHT11 sensor polling. |
| [`Wheels/Wheels.ino`](./Wheels/Wheels.ino) | Standalone locomotion & safety test firmware with automatic high-CO (`MQ7 > 400` ADC) motor cutoff. |
| [`Radar1.html`](./Radar1.html) / [`Radar.html`](./Radar.html) | Standalone HTML5 Canvas phosphor-decay 360° radar UI with virtual joystick teleop and live gas readouts. |
| [`rover/`](./rover) & [`sketch_oct11a/`](./sketch_oct11a) | Early hardware bring-up and subsystem test sketches from the 8-hour build. |
