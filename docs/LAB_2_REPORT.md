# Lab 2 — ESP32 Smart Home

**Lab report by Caleb Viliganilao**

December 19, 2026

## Objective

Verify that the sensor, relay switch, and Wi-Fi gateway projects pass their native unit tests and static analysis and compile for their assigned boards.

## System design

| Node | Board | Role |
| --- | --- | --- |
| SMART_SENSOR | ESP32 DevKit | Reads the light module on GPIO27. The configured logic publishes ON when covered (DO = 1) and OFF when bright (DO = 0). |
| SMART_SWITCH | ESP32 DevKit | Receives Bluetooth Mesh messages and drives the relay input on GPIO4. The default is active high. |
| SMART_GATEWAY | ESP32-S3 N16R8 | Serves a dashboard over 2.4 GHz Wi-Fi, sends relay commands through Bluetooth Mesh, and displays the reported relay state. Its optional status LED uses GPIO18. |

The sensor publishes to a mesh group that the switch subscribes to. The gateway gives Wi-Fi clients a browser interface and sends commands to the switch's unicast address. The automatic light response can operate through the sensor and switch without the gateway.

## Verification method

I ran `pio test`, `pio check`, and `pio run` in each project folder on a Windows PC using PlatformIO Core 6.2.0, ESP-IDF 5.1.1, and MSYS2 GCC 16.2.0. The run used firmware commit `e9e7d8e`. `pio test` ran the Unity suites on the PC. `pio check` ran Cppcheck for the firmware and native environments. `pio run` built both environments, including the firmware image for each board.

## Results

| Project | `pio test` | `pio check` | `pio run` | Firmware RAM / app flash |
| --- | --- | --- | --- | --- |
| Sensor | 4/4 passed | Passed | ESP32 and native passed | 13.8% / 30.4% |
| Switch | 2/2 passed | Passed | ESP32 and native passed | 13.9% / 30.8% |
| Gateway | 4/4 passed | Passed | ESP32-S3 and native passed | 17.5% / 46.4% |

All nine commands exited with code 0. Cppcheck reported six low severity style notices per project and zero medium or high severity findings. Flash percentages use the application partition capacity reported by PlatformIO.

![Windows screenshot showing all nine PlatformIO results](verification/platformio-results.png)

Windows screenshot of the result summary extracted from the saved PlatformIO logs. See the [text results](verification/PlatformIO%20Results.txt) for exit codes and timings.

## Conclusion

All 10 tests passed. They cover the sensor's bright and covered mappings, the relay's configured output polarity, and the presence of the dashboard controls and status endpoint in the embedded page. The run verifies the software checks and firmware builds. Live sensor input, relay motion, Wi-Fi access, and Bluetooth Mesh delivery require separate bench observations. See the [setup and verification guide](LAB_2_SETUP.md) for the procedure.
