# Setup and flashing

## Laptop software

1. Install Python 3.10 or newer, Git and Ollama.
2. Create and activate a virtual environment from the repository root.
3. Install dependencies with `pip install -r requirements.txt`.
4. Copy `.env.example` to `.env`; set a unique `SECRET_KEY` and any machine-specific paths or model settings.
5. Start Ollama and download the configured model, for example `ollama pull gemma3:1b`.
6. Run `python scripts/verify_dependencies.py`, then `pytest`.
7. Start the Flask service with `python run_server.py`. The dashboard is at `http://127.0.0.1:5000/`.

## Firmware preparation

1. Install Arduino IDE 2.x and the Espressif ESP32 board package.
2. Install Adafruit SSD1306, Adafruit GFX Library and ArduinoJson using Library Manager.
3. Copy `esp32/nova_main/config.h.example` to `esp32/nova_main/config.h`.
4. Set `WIFI_SSID`, `WIFI_PASSWORD` and `SERVER_IP` in the local file. Use a 2.4 GHz Wi-Fi network and the laptop's reachable IPv4 address.
5. Keep the laptop and ESP32 on a network where they can reach one another; allow the configured Flask port through the host firewall if required.
6. Open `esp32/nova_main/nova_main.ino`.
7. Select `ESP32S3 Dev Module`, `16MB (128Mb)` flash and `OPI PSRAM`. Choose a partition scheme with at least 3 MB application space. Start at `921600` upload speed; reduce it if flashing is unstable.
8. Build and upload. Open Serial Monitor at the baud rate configured in the sketch and check initialization messages.
9. Start the laptop server and verify the device can reach `/status` and the documented API routes.

## Launcher options

```bash
python run_nova.py --help
python run_nova.py --verify
pyton run_nova.py --chat
python run_nova.py --voice
python run_nova.py --vision
python run_nova.py --face
python run_nova.py --esp32
python run_nova.py --server
python run_nova.py --full
```

`run_server.py` also accepts `--host`, `--port` and `--debug`. Use debug mode only for local development.

## Network configuration

The firmware default port is `5000`; in config.h. The IP value is supplied by the local `config.h`. The server host and port are set through `.env` or command-line options. Use the actual laptop address on the shared network, not a value copied from another device.

## Local-only files

Do not commit `.env`, `esp32/nova_main/config.h`, local databases, system logs, face images or recorded audio. `.gitignore` excludes these paths.

## YOLOv8 model weights

The default model identifier is `yolov8n.pt`. Ultralytics downloads the pretrained weight file to its local cache the first time the detector loads. For a locally managed model file, place it under `models/` and set `YOLO_MODEL` in `.env` to its path.
