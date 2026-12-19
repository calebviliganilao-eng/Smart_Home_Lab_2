# VS Code PlatformIO evidence

These nine screenshots show the PlatformIO output in the Windows VS Code terminal. They were captured during a separate run from the saved text logs, so the displayed timings can differ.

## Sensor

| Command | Evidence |
| --- | --- |
| `pio test` | [4/4 tests passed](sensor-test.png) |
| `pio check` | [ESP32 and native checks passed](sensor-check.png) |
| `pio run` | [Firmware build and memory use](sensor-firmware-build.png), [ESP32 and native build summary](sensor-build-summary.png) |

## Relay switch

| Command | Evidence |
| --- | --- |
| `pio test` | [2/2 tests passed](switch-test.png) |
| `pio check` | [ESP32 and native checks passed](switch-check.png) |
| `pio run` | [Firmware build and memory use](switch-firmware-build.png), [ESP32 and native build summary](switch-build-and-gateway-test.png) |

## ESP32-S3 gateway

| Command | Evidence |
| --- | --- |
| `pio test` | [4/4 tests passed](switch-build-and-gateway-test.png) |
| `pio check` | [Saved Cppcheck log](gateway-check.txt) |
| `pio run` | [ESP32-S3 and native build summary](gateway-build-summary.png) |

[Full lab report](../LAB_2_REPORT.md) · [Saved results and exit codes](PlatformIO%20Results.txt)
