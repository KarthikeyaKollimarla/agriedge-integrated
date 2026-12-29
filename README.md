# AgriEdge — Physical AI Precision Agriculture & Live Sensor Dashboard

An integrated precision agriculture command center combining an interactive **Physical AI Field Simulation** with **live Arduino Mega multi-sensor hardware telemetry** over the Web Serial API.

---

## Key Features

- **Live Arduino USB Telemetry (Web Serial API @ 9600 baud)**
  - Streams real-time readings directly from an Arduino Mega in Chrome/Edge without any backend server.
  - Includes a **Live Sensor Lock / Manual Pitch Override** toggle for seamless switching between live hardware data and interactive pitch-deck simulation.
- **Sector 4 Live Field Grid & Autonomous Drone Dispatch**
  - 3×3 interactive crop grid with real-time plant state visualization (Healthy, Wet, Wilted, Windy, Fungal Blight, Pest Outbreak).
  - Autonomous quadcopter drone dispatches to infected cells, executes precision spraying, and tracks pesticide reduction and cost savings (`₹`).
  - **Wind Safety Interlock:** Automatically grounds or aborts drone missions when wind speed exceeds `25 km/h`.
- **Weather Engine & Open-Meteo Live Sync**
  - Uses **DHT11** temperature & relative humidity (`% RH`) when connected, or interactive sliders in simulation mode.
  - **Live Weather** button fetches real-time local rainfall (`mm/h`) and wind speed (`km/h`) from Open-Meteo using the GPS node's coordinates.
  - **High-Humidity Blight Risk Alert:** Flags elevated fungal blight risk when humidity is `≥ 75%`.
- **Closed-Loop Irrigation, Buzzer & NPK Fertigation**
  - **Soil Moisture (`A0`):** Mirrors the Arduino `< 50%` dry-soil threshold—activating the **Water Pump** (unless overridden by `OFF (RAIN)`) and **Pin 8 Active-HIGH Buzzer**.
  - **Auto-Fertigation:** Automatically opens **N-Valve** / **P-Valve** (`INJECTING`) whenever Nitrogen or Phosphorus drops below `25%`.
- **GPS Field Node (`TinyGPS++` / `Serial1`)**
  - Displays live 6-decimal Latitude/Longitude, satellite lock count, a direct Google Maps link, and a **Device GPS** browser geolocation fallback for indoor demos.
- **Real-Time Sensor Waveform & Serial Monitor**
  - Live SVG waveform plotting **Soil VWC %**, **Temperature °C**, and **Humidity %** against the `50%` buzzer/pump threshold.
  - **Events / Serial** tab switcher in System Activity for inspecting raw 9600-baud serial output.

---

## Hardware Pinout (Arduino Mega)

| Component | Pin / Interface | Notes |
| :--- | :--- | :--- |
| Soil Moisture Sensor | `A0` (Analog) | Calibrated `1023` (dry) to `300` (wet) |
| DHT11 Temp & Humidity | `Pin 2` (Digital) | Ambient canopy temp (°C) & RH (%) |
| Active-HIGH Buzzer | `Pin 8` (Digital) | `HIGH` when soil moisture `< 50%` |
| GPS Module (NEO-6M) | `Serial1` (`Pins 18 & 19`) | `TinyGPS++` @ `9600` baud |

---

## Quick Start

> **Note:** The Web Serial API (`navigator.serial`) requires **Google Chrome** or **Microsoft Edge** served over `http://localhost` or `HTTPS` (browsers block Web Serial on `file://` URLs).

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/agriedge-integrated.git
   cd agriedge-integrated
   ```

2. **Start a local HTTP server:**
   ```bash
   python -m http.server 8000
   ```
   *(Or use any static file server such as VS Code Live Server or `npx serve`.)*

3. **Open in Chrome or Edge:**
   Navigate to `http://localhost:8000` and click **Connect Arduino USB** to stream live sensor data, or use the interactive sliders in Simulation Mode.

---

## Project Structure

```text
agriedge-integrated/
├── index.html   # Standalone AgriEdge dashboard (HTML, Tailwind CDN, Vanilla JS)
└── README.md    # Project documentation
```
