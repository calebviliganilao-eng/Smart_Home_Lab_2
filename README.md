# Making Your Home Smart — ESP32 BLE Mesh Smart Home

## Current Lab 2 firmware and verification

This checkout uses a GPIO27 digital light sensor, a GPIO4 relay, and an ESP32-S3 N16R8 Wi-Fi gateway. Use the current setup guide for these boards. The original design notes below describe a TSL2561 lux sensor and three ESP32 DevKits.

- [Windows setup and verification guide](docs/LAB_2_SETUP.md)
- [Lab report](docs/LAB_2_REPORT.md) and [editable Word copy](docs/Lab%202%20Report.docx)
- [PlatformIO results screenshot](docs/verification/platformio-results.png)

A three-node smart home system built with **ESP32** and **ESP-IDF** (via **PlatformIO**) that communicates over a **Bluetooth Low Energy (BLE) Mesh** network. It features an ambient light sensor, a relay-controlled switch, and a Wi-Fi-to-BLE gateway with a built-in web interface.

> For detailed architecture, BLE mesh model mappings, firmware APIs, and test scenarios, see [Documentation](docs/Lab_2-documentation.md).

---

## Features

- **BLE Mesh Networking:** Three ESP32 nodes communicate wirelessly via standard Bluetooth SIG mesh models.
- **Visual Provisioning Indicator:** Each node blinks an LED on `GPIO19` during provisioning using the Health Server attention callback.
- **Automated Light Control:** The light sensor reads ambient brightness every second and broadcasts state changes when the reading crosses the **30 lux** threshold.
- **Relay Switch Actuator:** Toggles a connected relay (and optional lamp) based on light sensor notifications or manual gateway commands.
- **Wi-Fi Web Gateway:** Connects to your local Wi-Fi network and serves an HTML form to manually toggle the switch **ON** or **OFF** from a browser.

---

## Hardware Requirements

- **3× ESP32 DevKits** (configured for `az-delivery-devkit-v4` in `platformio.ini`)
- **3× LEDs** (one provisioning attention indicator per node) + current-limiting resistors
- **1× Relay Module** (for the Switch node)
- **1× TSL2561 Light Sensor** (for the Light Sensor node)
- Breadboard and jumper wires
- Smartphone with the **nRF Mesh** app (Nordic Semiconductor ASA, available on iOS and Android)

### Pin Wiring

| Node | Component | ESP32 Pin |
| :--- | :--- | :--- |
| **All Nodes** | Attention LED | `GPIO19` |
| **Light Sensor** | TSL2561 `SDA` | `GPIO21` |
| **Light Sensor** | TSL2561 `SCL` | `GPIO22` |
| **Switch** | Relay `IN1` | `GPIO4` |

*(If wiring a mains lamp to the relay, follow standard high-voltage safety precautions.)*

---

## Repository Structure

```text
.
├── README.md
├── docs/
│   └── DOCUMENTATION.md
├── common/
│   ├── ble/
│   │   ├── app_blecommon.c
│   │   └── app_blecommon.h
│   ├── led/
│   │   ├── app_ledattn.c
│   │   └── app_ledattn.h
│   └── esp-idf-lib/          # External driver library (TSL2561, etc.)
├── light_sensor/
│   ├── platformio.ini
│   ├── sdkconfig
│   └── src/
├── switch/
│   ├── platformio.ini
│   ├── sdkconfig
│   └── src/
└── gateway/
    ├── platformio.ini
    ├── partitions.csv        # Custom 2 MB factory app partition
    ├── sdkconfig
    └── src/
```

---

## Prerequisites & Setup

1. **PlatformIO Core** installed with the `espressif32` platform and `espidf` framework.
   ```bash
   source ~/.platformio/penv/bin/activate
   pio --version
   ```
2. **External Libraries:** Ensure the `common/` directory (including `esp-idf-lib/components`) is placed at the repo root. Reference repository:
   - Chapter code: `https://github.com/PacktPublishing/Internet-of-Things-with-ESP32/tree/main/ch9`
   - Common libraries: `https://github.com/PacktPublishing/Internet-of-Things-with-ESP32/tree/main/common`
3. **Copy `sdkconfig`:** Each node uses Bluetooth/BLE Mesh settings configured in `sdkconfig` (copy from the reference repository).

---

## Building & Flashing Each Node

### 1. Light Sensor Node
```bash
cd light_sensor
pio run -t upload && pio device monitor
```
You should see ambient light readings printed over the serial monitor (`115200` baud) every second.

### 2. Switch Node
```bash
cd switch
pio run -t upload
```

### 3. Gateway Node
The gateway firmware exceeds the default 1 MB app partition, so `partitions.csv` sets the factory app partition to **2 MB**.

1. Set your Wi-Fi credentials as environment variables:
   ```bash
   export WIFI_SSID='"<your_ssid>"'
   export WIFI_PASS='"<your_passwd>"'
   ```
2. Open `menuconfig` and increase the HTTP header limit:
   ```bash
   cd gateway
   pio run -t menuconfig
   ```
   Navigate to: **`(Top) → Component config → HTTP server → Max HTTP Request Header Length`** and set it to **`4096`**.
3. Build, flash, and monitor to get the gateway's local IP address:
   ```bash
   pio run -t upload && pio device monitor
   ```

---

## BLE Mesh Provisioning (nRF Mesh App)

1. Power on all three ESP32 nodes and open **nRF Mesh** on your phone.
2. Go to the **Network** tab and tap **`+`** to scan for unprovisioned `ESP-BLE-MESH` devices.
3. Select a device — its LED on `GPIO19` will blink/turn on to identify it. Rename it (`gateway`, `sensor`, or `switch`) and tap **Provision**.
4. Add/assign **App Key 1** (bound to the Primary Network Key) to each node.
5. Open **Element 1** on each node and bind **App Key 1** to the required models:
   - **Gateway:** Bind to **Generic OnOff Client**.
   - **Switch:** Bind to **both** **Generic OnOff Server** and **Generic OnOff Client**.
   - **Light Sensor:** Bind to **Generic OnOff Server**, then set **Publication** to **All Nodes** using **App Key 1**.
6. Mark each node as **Configured**.

---

## Testing Scenarios

1. **Web UI → ON:** Open the gateway's local IP in a browser, select **ON**, and submit → switch relay turns **ON**.
2. **Web UI → OFF:** Select **OFF** and submit → switch relay turns **OFF**.
3. **Dark Environment (< 30 lux):** Cover the TSL2561 sensor → switch relay turns **ON**.
4. **Bright Environment (≥ 30 lux):** Expose the TSL2561 sensor to light → switch relay turns **OFF**.
