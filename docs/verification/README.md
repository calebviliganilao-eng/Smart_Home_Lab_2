# VS Code PlatformIO evidence

These nine screenshots show the PlatformIO results in the Windows VS Code terminal. The native tests ran on the PC, and the firmware builds produced images for each board. The screenshots and saved logs came from separate runs, so their timings can differ.

## Sensor

| Command | Evidence | What it verifies |
| --- | --- | --- |
| `pio test` | [Unit test results](sensor-test.png) | All four tests passed. Bright input maps to relay OFF and covered input maps to relay ON. |
| `pio check` | [Cppcheck results](sensor-check.png) | The ESP32 and native environments passed with six low severity style notices and no medium or high severity findings. |
| `pio run` | [Firmware build](sensor-firmware-build.png) | The ESP32 firmware built successfully. It used 13.8% of RAM and 30.4% of the application flash partition. |
| `pio run` | [Build summary](sensor-build-summary.png) | The final summary confirms both the ESP32 firmware and the native test executable built successfully. |

## Relay switch

| Command | Evidence | What it verifies |
| --- | --- | --- |
| `pio test` | [Unit test results](switch-test.png) | Both tests passed. The active high relay logic drives the GPIO high for ON and low for OFF. |
| `pio check` | [Cppcheck results](switch-check.png) | The ESP32 and native environments passed with six low severity style notices and no medium or high severity findings. |
| `pio run` | [Firmware build](switch-firmware-build.png) | The ESP32 firmware built successfully. It used 13.9% of RAM and 30.8% of the application flash partition. |
| `pio run` | [Build summary](switch-build-and-gateway-test.png) | The upper part of the screenshot shows both the switch firmware and the native test executable built successfully. |

## ESP32-S3 gateway

| Command | Evidence | What it verifies |
| --- | --- | --- |
| `pio test` | [Dashboard unit test results](switch-build-and-gateway-test.png) | All four gateway tests passed in the lower part of the screenshot. They check the Living Room view, the Smart light control, the status endpoint reference, and the ON/OFF buttons in the embedded page. |
| `pio check` | [Saved Cppcheck log](gateway-check.txt) | The ESP32-S3 and native environments passed with six low severity style notices and no medium or high severity findings. |
| `pio run` | [Build summary](gateway-build-summary.png) | The ESP32-S3 N16R8 firmware and native test executable built successfully. The firmware used 17.5% of RAM and 46.4% of the application flash partition. |

Live light readings, physical relay movement, dashboard connectivity, and Bluetooth Mesh delivery require a bench test. See the [lab report](../LAB_2_REPORT.md) for the verification scope and the [saved results](PlatformIO%20Results.txt) for exit codes.
