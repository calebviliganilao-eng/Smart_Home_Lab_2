# Documentation — Making Your Home Smart (ESP32 BLE Mesh)

## 1. Project Overview

This project implements a distributed smart home system using three **ESP32** development boards connected through a **Bluetooth Low Energy (BLE) Mesh** wireless personal area network (WPAN, IEEE 802.15 series). Rather than combining every sensor and actuator onto a single IP-connected device, responsibilities are split across physically separate nodes:

1. **Light Sensor Node** — Measures ambient light every second using a TSL2561 sensor and broadcasts high/low state changes to the mesh network.
2. **Switch Node** — Drives a physical relay to toggle a lamp on or off in response to either light sensor notifications or manual commands from the gateway.
3. **Gateway Node** — Bridges the local Wi-Fi IP network and the BLE mesh network, serving an HTML control form over HTTP.

### Reference Resources

* Chapter source code: `https://github.com/PacktPublishing/Internet-of-Things-with-ESP32/tree/main/ch9`
* External/common libraries: `https://github.com/PacktPublishing/Internet-of-Things-with-ESP32/tree/main/common`
* Demo video: `https://bit.ly/3yxFBae`
* Relay wiring reference (for optional high-voltage lamp control): `https://ncd.io/relay-logic`

---

## 2. System Architecture

### Node Interaction Flow

```text
[User Browser] --(HTTP GET/POST)--> [Gateway Node]
                                      Generic OnOff Client
                                              |
                                     (User ON/OFF cmds)
                                              v
                                       [Switch Node]
                                    Generic OnOff Server
                                    Generic OnOff Client
                                              ^
                                 (Light-level notifications)
                                              |
                                    [Light Sensor Node]
                                    Generic OnOff Server
```

* **Gateway → Switch (Client → Server):** The gateway sends explicit `Generic OnOff` requests triggered by the user through the web interface.
* **Light Sensor → Switch (Server → Client):** The light sensor publishes `Generic OnOff` state change notifications to `All Nodes` when ambient light crosses the threshold, and the switch's `Generic OnOff Client` model consumes them.

### BLE Mesh Models per Node

| Node | Configuration Server | Health Server | Generic OnOff Server | Generic OnOff Client |
| :--- | :---: | :---: | :---: | :---: |
| **Light Sensor** | Yes | Yes | Yes | No |
| **Switch** | Yes | Yes | Yes | Yes |
| **Gateway** | Yes | Yes | No | Yes |

* **Configuration Server:** Mandatory for BLE mesh interoperability. Allows a provisioner (nRF Mesh app) to transmit network/application keys and configuration data.
* **Health Server:** Handles fault reporting, diagnostics, and user attention signaling during provisioning (mapped to the LED on `GPIO19`).
* **Generic OnOff Server:** Publishes/exposes a binary ON/OFF state to the mesh network.
* **Generic OnOff Client:** Sends ON/OFF requests to or listens for notifications from Generic OnOff Server models.

---

## 3. Hardware & Wiring

### Components

* 3× ESP32 DevKits (`az-delivery-devkit-v4`)
* 3× LEDs with current-limiting resistors (one per node)
* 1× 1-Channel Relay Module (`SRD-05VDC-SL-C` or equivalent)
* 1× TSL2561 Ambient Light (Lux) Sensor (I2C)
* Breadboard and jumper wires
* Smartphone with **nRF Mesh** (Nordic Semiconductor ASA, iOS/Android)

### Pinout Summary

| Node | Peripheral | Signal | ESP32 GPIO |
| :--- | :--- | :--- | :--- |
| All Nodes | Attention LED | Digital Out | `GPIO19` |
| Light Sensor | TSL2561 | `SDA` | `GPIO21` |
| Light Sensor | TSL2561 | `SCL` | `GPIO22` |
| Switch | Relay Module | `IN1` | `GPIO4` |

> **Safety Note:** The switch node can drive a mains-powered lamp through the relay. Ensure proper isolation and follow high-voltage safety precautions if connecting AC loads.

---

## 4. Software Modules & API Reference

### Directory Layout

```text
.
├── common/
│   ├── ble/
│   │   ├── app_blecommon.c
│   │   └── app_blecommon.h
│   ├── led/
│   │   ├── app_ledattn.c
│   │   └── app_ledattn.h
│   └── esp-idf-lib/components/   # TSL2561 & I2C drivers
├── light_sensor/
│   ├── platformio.ini
│   ├── sdkconfig
│   └── src/
│       ├── app_ble.c / app_ble.h
│       ├── app_sensor.c / app_sensor.h
│       ├── CMakeLists.txt
│       ├── component.mk
│       └── main.c
├── switch/
│   ├── platformio.ini
│   ├── sdkconfig
│   └── src/
│       ├── app_ble.c / app_ble.h
│       ├── app_sw.c / app_sw.h
│       ├── CMakeLists.txt
│       └── main.c
└── gateway/
    ├── platformio.ini
    ├── partitions.csv
    ├── sdkconfig
    └── src/
        ├── app_ble.c / app_ble.h
        ├── app_ip.c / app_ip.h
        ├── app_web.c / app_web.h
        ├── CMakeLists.txt
        └── main.c
```

### 4.1 Common Modules (`common/`)

#### LED Attention Module — `common/led/app_ledattn.h`

Abstracts the provisioning attention LED indicator shared by all three nodes.

* `#define ATTN_LED_PIN 19`
* `void appled_init(void);` — Configures `GPIO19` as an output.
* `void appled_set(bool);` — Turns the attention LED on (`true`) or off (`false`).

#### Common BLE Module — `common/ble/app_blecommon.h`

Shared BLE mesh initialization, UUID retrieval, event handlers, and attention callback registration.

* `void appble_get_dev_uuid(uint8_t *dev_uuid);` — Reads the device unique identifier used during provisioning.
* `esp_err_t appble_bt_init(void);` — Initializes the Bluetooth controller/host stack.
* `void appble_provisioning_handler(esp_ble_mesh_prov_cb_event_t event, esp_ble_mesh_prov_cb_param_t *param);`
* `void appble_config_handler(esp_ble_mesh_cfg_server_cb_event_t event, esp_ble_mesh_cfg_server_cb_param_t *param);`
* `void appble_health_evt_handler(esp_ble_mesh_health_server_cb_event_t event, esp_ble_mesh_health_server_cb_param_t *param);`
* `appble_attn_cbs_t` struct containing `attn_on` and `attn_off` function pointers.
* `void appble_set_attn_cbs(appble_attn_cbs_t);` — Registers attention callbacks invoked by the Health Server event handler.

---

### 4.2 Light Sensor Node (`light_sensor/`)

#### PlatformIO Configuration (`platformio.ini`)

```ini
[env:az-delivery-devkit-v4]
platform = espressif32
board = az-delivery-devkit-v4
framework = espidf
monitor_speed = 115200
lib_extra_dirs =
    ../../common/esp-idf-lib/components
    ../common
build_flags =
    -DCONFIG_I2CDEV_TIMEOUT=100000
```

#### Modules & APIs

* **`src/app_ble.h`**
  * `void init_ble(appble_attn_cbs_t);` — Registers provisioning, config server, generic server, and health server callbacks and initializes BLE mesh models (`CFG_SRV`, `GEN_ONOFF_SRV`, `HEALTH_SRV`).
  * `void appble_update_state(bool onoff);` — Updates the Generic OnOff Server state and publishes the change to the BLE mesh network.
* **`src/app_sensor.h`**
  * `#define LIGHT_THRESHOLD 30` (30 lux)
  * `#define LIGHT_SDA 21`
  * `#define LIGHT_SCL 22`
  * `#define LIGHT_ADDR TSL2561_I2C_ADDR_FLOAT`
  * `void init_hw(light_changed_f);` — Initializes the TSL2561 sensor over I2C, polls readings every second, and invokes the callback when ambient light crosses the 30 lux threshold.
  * `bool is_light_low(void);` — Returns whether current ambient light is below threshold.
* **`src/main.c`**
  * Calls `init_hw(appble_update_state)`, initializes the LED via `appled_init()`, and starts BLE mesh via `init_ble(cbs)` with `attn_on` / `attn_off` mapped to `appled_set(true/false)`.

---

### 4.3 Switch Node (`switch/`)

#### PlatformIO Configuration (`platformio.ini`)

```ini
[env:az-delivery-devkit-v4]
platform = espressif32
board = az-delivery-devkit-v4
framework = espidf
monitor_speed = 115200
lib_extra_dirs = ../common
```

#### Modules & APIs

* **`src/app_ble.h`**
  * `app_ble_cb_t` struct: `sw_set`, `sw_get`, `attn_on`, `attn_off`.
  * `void init_ble(app_ble_cb_t callbacks);` — Registers provisioning, config server, health server, generic server (`generic_server_cb` for gateway commands), and generic client (`generic_client_cb` for light sensor notifications) callbacks.
  * Root models: `CFG_SRV`, `GEN_ONOFF_SRV`, `GEN_ONOFF_CLI`, `HEALTH_SRV`.
* **`src/app_sw.h`**
  * `#define RELAY_PIN 4`
  * `void init_hw(void);` — Initializes `GPIO4` for relay control.
  * `void switch_set(bool);` — Drives the relay ON or OFF.
  * `bool switch_get(void);` — Returns the current relay state.
* **`src/main.c`**
  * Initializes relay and LED, then binds `switch_set`, `switch_get`, `attn_on`, and `attn_off` into `init_ble(cbs)`.

---

### 4.4 Gateway Node (`gateway/`)

Because the gateway runs Wi-Fi, an HTTP server, and BLE Mesh simultaneously, the firmware exceeds the default 1 MB app partition and requires a custom `partitions.csv` and expanded HTTP header buffer.

#### PlatformIO Configuration (`platformio.ini`)

```ini
[env:az-delivery-devkit-v4]
platform = espressif32
board = az-delivery-devkit-v4
framework = espidf
monitor_speed = 115200
lib_extra_dirs = ../common
board_build.partitions = partitions.csv
build_flags =
    -DWIFI_SSID=${sysenv.WIFI_SSID}
    -DWIFI_PASS=${sysenv.WIFI_PASS}
```

#### Custom Partition Table (`partitions.csv`)

```csv
nvs,      data, nvs,      0x9000,  16k
otadata,  data, ota,      0xd000,  8k
phy_init, data, phy,      0xf000,  4k
factory,  app,  factory,  0x10000, 2M
```

#### Required `menuconfig` Setting

1. Set environment variables before building:

   ```bash
   export WIFI_SSID='"<your_ssid>"'
   export WIFI_PASS='"<your_passwd>"'
   ```
2. Run `pio run -t menuconfig` and set:
   * **`(Top) → Component config → HTTP server → Max HTTP Request Header Length`** → **`4096`**

#### Modules & APIs

* **`src/app_ble.h`**
  * `void init_ble(appble_attn_cbs_t);` — Initializes BLE mesh models (`CFG_SRV`, `GEN_ONOFF_CLI`, `HEALTH_SRV`).
  * `void appble_set_switch(bool);` — Sends a Generic OnOff message over the BLE mesh to toggle the switch.
* **`src/app_ip.h`**
  * `connect_wifi_params_t` struct: `on_connected`, `on_failed`.
  * `void appip_connect_wifi(connect_wifi_params_t);` — Connects to the configured local Wi-Fi network.
* **`src/app_web.h`**
  * `void appweb_init(set_switch_f);` — Registers the callback triggered when a user submits ON/OFF via HTTP.
  * `void appweb_start_server(void);` — Starts the HTTP server serving a simple HTML `<form method="post">` dropdown (`ON` / `OFF`) and Submit button.
* **`src/main.c`**
  * Initializes LED, passes `appble_set_switch` to `appweb_init()`, connects to Wi-Fi (starting the web server in `wifi_connected()`), and initializes BLE mesh.

---

## 5. Build, Flash & Provisioning Procedure

### Environment Activation

```bash
source ~/.platformio/penv/bin/activate
pio --version   # Developed with PlatformIO Core 5.1.0
```

### Flashing Commands

* **Light Sensor:** `cd light_sensor && pio run -t upload && pio device monitor`
* **Switch:** `cd switch && pio run -t upload`
* **Gateway:** `cd gateway && pio run -t upload && pio device monitor`

### BLE Mesh Provisioning (nRF Mesh App)

1. Power on all three devkits and open **nRF Mesh**.
2. Open the **Network** tab and tap **`+`** to list unprovisioned `ESP-BLE-MESH` devices.
3. Tap each device to connect. Its `GPIO19` LED turns on/blinks for visual identification.
4. Rename each node (`gateway`, `sensor`, `switch`) and tap **Provision**.
5. Assign **App Key 1** (bound to Primary Network Key) to all three nodes.
6. Bind **App Key 1** under **Element 1** for each node:
   * **`gateway`** (3 models, e.g., `0x002B`): Bind **App Key 1** to **Generic OnOff Client** (`0x1001`).
   * **`sensor`** (3 models, e.g., `0x002C`): Bind **App Key 1** to **Generic OnOff Server** (`0x1000`), and set **Publication** to **All Nodes** using **App Key 1**.
   * **`switch`** (4 models, e.g., `0x002D`): Bind **App Key 1** to **both** **Generic OnOff Server** (`0x1000`) and **Generic OnOff Client** (`0x1001`).
7. Toggle **Configured** on for each node and return to the **Network** view to confirm all three appear under **Configured Nodes**.

---

## 6. Test Plan & Expected Results

| Test Case | Input / Action | Expected Switch / Relay State |
| :--- | :--- | :--- |
| **TC-01: Manual ON** | Open gateway local IP in a browser, select `ON`, click Submit | Relay turns **ON** |
| **TC-02: Manual OFF** | Open gateway local IP in a browser, select `OFF`, click Submit | Relay turns **OFF** |
| **TC-03: Low Ambient Light** | Cover the TSL2561 sensor (light < 30 lux) | Relay turns **ON** |
| **TC-04: Bright Ambient Light** | Expose the TSL2561 sensor to light (light ≥ 30 lux) | Relay turns **OFF** |