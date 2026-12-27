# NOVA V4 — ESP32-S3 Firmware

## Active Arduino sketch

Open `nova_main/nova_main.ino` in Arduino IDE. The other folders in `reference_modules/` contain separate reference implementations; they are not compiled into the active sketch.

## Local firmware configuration

The active sketch includes `config.h`, which is intentionally not tracked because it contains local Wi-Fi and server settings. Before compiling:

1. Copy `nova_main/config.h.example` to `nova_main/config.h`.
2. Set `WIFI_SSID` to your 2.4 GHz network name.
3. Set `WIFI_PASSWORD` to the network password.
4. Set `SERVER_IP` to the laptop's IPv4 address on the same network.
5. Keep the new `config.h` private; `.gitignore` excludes it.

## Active sketch files

| File | Responsibility |
|---|---|
| `nova_main.ino` | Main loop and task coordination |
| `camera_init.cpp/.h` | OV3660 setup and camera recovery |
| `mic_capture.cpp/.h` | INMP441 I2S capture and voice activity detection |
| `oled_display.cpp/.h` | SSD1306 display and status animations |
| `http_client.cpp/.h` | Wi-Fi and HTTP communication |
| `system_health.cpp/.h` | Heap, PSRAM, Wi-Fi and module diagnostics |
| `config.h.example` | Public configuration template without private credentials |

## Hardware pin map

See [Hardware and pin map](../docs/hardware-and-pin-map.md) for the complete camera, OLED and microphone connections.

## Arduino libraries

Install through Arduino IDE Library Manager:

1. Adafruit SSD1306
2. Adafruit GFX Library
3. ArduinoJson (6.x or 7.x)

The Espressif ESP32 core supplies the Wi-Fi, HTTP, I2C, camera and I2S interfaces used by the sketch.

## Board settings

- Board: `ESP32S3 Dev Module`
- Flash Size: `16MB (128Mb)`
- PSRAM: `OPI PSRAM`
- Partition Scheme: use a scheme with at least 3 MB app space
- Upload Speed: start with `921600`; lower this if uploads are unreliable

After flashing, start the laptop server and check the serial output, `/status` endpoint and OLED status. See [Setup and flashing](../docs/setup-and-flashing.md).
