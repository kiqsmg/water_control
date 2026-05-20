# Water Control — Aquarium Monitor

A web-focused project that monitors aquarium sensor data (temperature, etc.) and sends automated WhatsApp alerts via a Node.js server using the [Baileys](https://github.com/WhiskeySockets/Baileys) library whenever readings fall outside safe thresholds.

---

## Project Overview

The goal is to keep a real-time watch over an aquarium's environmental data — starting with water temperature — and immediately notify a responsible person through WhatsApp when something goes wrong (e.g. the temperature drops below 18 °C).

### How it works (high-level)

```
[Arduino / sensor board]
        |
        | HTTP POST  (JSON payload with sensor readings)
        v
[Node.js Web Server]
        |
        | Checks thresholds (temp < 18 °C, etc.)
        |
        v
[Baileys WhatsApp Client]
        |
        | Sends WhatsApp message
        v
[Target WhatsApp Number]
  "⚠️ Temperature is 16.3 °C — below safe threshold!"
```

### Components

| Layer | Technology | Responsibility |
|---|---|---|
| Sensor hardware | Arduino Nano (or similar) + temperature sensor | Read water data and POST it to the server |
| Web server | Node.js + Express | Receive sensor data, evaluate thresholds, trigger alerts |
| WhatsApp messaging | [Baileys](https://github.com/WhiskeySockets/Baileys) | Send/receive WhatsApp messages programmatically |

> **Scope note:** The embedded systems side (wiring the sensor, flashing the Arduino, etc.) is **out of scope** for this project. The main focus is the **web server** and **WhatsApp integration**.

---

## Planned Features

- **REST endpoint** to receive sensor data from any HTTP-capable device
- **Threshold engine** — configurable alert rules (e.g. `temperature < 18`, `temperature > 32`)
- **WhatsApp alerts** via Baileys — sends a message to a configured number with the current reading
- **Incoming message handling** — optionally reply to WhatsApp queries like *"What is the current temperature?"*
- **Simple dashboard** (optional) — a web UI to view recent readings and alert history

---

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express
- **WhatsApp:** Baileys (`@whiskeysockets/baileys`)
- **Database (TBD):** SQLite or MongoDB for storing historical readings

---

## Project Structure (planned)

```
water_control/
├── src/
│   ├── server.js          # Express server entry point
│   ├── routes/
│   │   └── sensor.js      # POST /sensor — receives data from the board
│   ├── services/
│   │   ├── threshold.js   # Evaluates readings against alert rules
│   │   └── whatsapp.js    # Baileys client and message sending logic
│   └── config.js          # Thresholds, target phone number, port, etc.
├── package.json
└── README.md
```

---

## Alert Rules (initial)

| Parameter | Condition | Message sent |
|---|---|---|
| Temperature | `< 18 °C` | "⚠️ Temperature dropped to X °C — check the heater!" |
| Temperature | `> 32 °C` | "🔥 Temperature is too high: X °C — check the aquarium!" |

More parameters (pH, water level, etc.) can be added later by extending the threshold engine.

---

## Getting Started (coming soon)

Setup instructions will be added once the initial server implementation is complete.

---

## References

- [Baileys — WhatsApp Web API](https://github.com/WhiskeySockets/Baileys)
- [Express.js](https://expressjs.com/)
- [Arduino Nano](https://docs.arduino.cc/hardware/nano/)
