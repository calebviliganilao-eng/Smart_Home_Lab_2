# Lab 2 setup and verification guide

This guide covers the ESP32 Smart Home lab at [commit e9e7d8e](https://github.com/calebviliganilao-eng/Smart_Home_Lab_2/tree/e9e7d8e559b48ca5ff0b23ea4a4581d4b0e1a2b9).

## Verify on Windows

Use PowerShell with Git, PlatformIO Core, and GCC on `PATH`. The verification PC used MSYS2 UCRT64 GCC. Check that `pio --version` and `gcc --version` both return a version before running the tests.

```powershell
git clone https://github.com/calebviliganilao-eng/Smart_Home_Lab_2.git
Set-Location -LiteralPath '.\Smart_Home_Lab_2'
```

Run this block from the repository root. It opens each project folder, checks each command's exit code, and stops on failure. No ESP or COM port is required.

```powershell
foreach ($project in @('01_sensor', '02_switch', '03_gateway')) {
    Push-Location -LiteralPath $project
    try {
        foreach ($command in @('test', 'check', 'run')) {
            Write-Host "$project — pio $command"
            pio $command
            if ($LASTEXITCODE -ne 0) {
                throw "pio $command failed in $project with exit code $LASTEXITCODE"
            }
        }
    } finally {
        Pop-Location
    }
}
```

| Project | Native Unity tests | Default firmware target |
| --- | ---: | --- |
| `01_sensor` | 4 | `esp32dev` |
| `02_switch` | 2 | `esp32dev` |
| `03_gateway` | 4 | `esp32s3_n16r8` |

Look for the test counts above and a successful summary for both environments in each `pio check` and `pio run`. `pio check` uses Cppcheck. `pio run` produces firmware for the target and builds a native test executable. The first firmware build can take several minutes.

## Configure the lab boards

1. Wire the sensor's digital output to GPIO27 and the relay module input to GPIO4. Use GPIO18 for the optional ESP32-S3 gateway status LED. See the [repository setup and circuit diagram](https://github.com/calebviliganilao-eng/Smart_Home_Lab_2/tree/e9e7d8e559b48ca5ff0b23ea4a4581d4b0e1a2b9#build-and-upload) for board wiring and upload commands. Keep the relay load terminals open during the initial bench check.
2. If the gateway has no saved Wi-Fi settings, copy `03_gateway/src/wifi_secrets.example.h` to `03_gateway/src/wifi_secrets.h` and enter the local 2.4 GHz Wi-Fi settings. Keep that file local. Run `pio device list` to identify the port before an actual firmware upload.
3. Provision all three nodes into the same nRF Mesh network. Bind the same AppKey to the sensor's Generic OnOff Server, the switch's Generic OnOff Client and Server, and the gateway's Generic OnOff Client. Publish the sensor Server to the SmartHome group with publication period 0. Subscribe the switch Client to that group.
4. Read the gateway's IP from its serial monitor at 115200 baud. Open it from the same LAN and enter SMART_SWITCH's primary unicast address in **Gateway settings**.

## Verify on the bench

| Action | Expected result |
| --- | --- |
| Cover the light sensor | The switch energizes the relay. |
| Shine light on the sensor | The switch releases the relay. |
| Select **Turn ON** in the dashboard | The switch energizes the relay and reports ON. |
| Select **Turn OFF** in the dashboard | The switch releases the relay and reports OFF. |

If the dashboard shows **Relay state unknown**, check switch power, the unicast address, and AppKey binding on the switch Server and gateway Client. If covering the sensor has no effect, verify that its DO level changes and check the SmartHome publication and subscription. Use the serial monitors to confirm board behavior during these checks.

The PC run covers software logic, static analysis, and compilation. Record separate observations for relay motion, live sensor input, Wi-Fi, and BLE Mesh delivery.
