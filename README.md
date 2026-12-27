# NOVA V4 Companion

NOVA V4 is a laptop-and-device companion system. The ESP32-S3-N16R8 handles camera capture, microphone input and OLED status output. A Python application on the laptop provides the Flask API, vision and face-processing modules, voice processing, conversation service, local storage and browser dashboard.

## System overview

```text
ESP32-S3-N16R8
  ├── OV3660 camera
  ├── INMP441 I2S microphone
  └── SSD1306 OLED
          │ Wi-Fi / HTTP
          ▼
Laptop application
  ├── Flask API and dashboard
  ├── Vision: OpenCV and YOLOv8
  ├── Face processing: DeepFace
  ├── Voice: Faster-Whisper and Edge-TTS
  ├── Conversation: Ollama and context manager
  └── Local storage: SQLite
```

## Repository structure

```text
NOVA-V4/
├── README.md
├── .gitignore
├── .env.example
├── requirements.txt
├── pytest.ini
├── run_nova.py
├── run_server.py
├── backend/
│   ├── api/                 # Flask routes and middleware
│   ├── conversation/        # Ollama service and conversation context
│   ├── core/                # Orchestration, state, logs and display manager
│   ├── esp32/               # Device monitoring and frame receiver
│   ├── memory/              # SQLite data access and memory manager
│   ├── vision/              # Detection and face processing
│   ├── voice/               # Speech recognition, synthesis and pipeline
│   └── config.py
├── esp32/
│   ├── nova_main/            # Active Arduino sketch and its modules
│   └── reference_modules/    # Separate reference implementations
├── frontend/                # HTML, CSS and JavaScript dashboard
├── models/                  # YOLO model weights
├── scripts/                 # Dependency check and manual test utilities
├── tests/                   # Automated test suite
├── docs/                    # Architecture, API, hardware, setup and validation
└── data/                    # Runtime data (ignored except placeholders)
```

## Hardware used by the active firmware

| Part | Purpose |
|---|---|
| ESP32-S3-N16R8 | Embedded controller (16 MB flash, 8 MB PSRAM) |
| OV3660 | Camera input |
| SSD1306 128 × 64 OLED | Device expressions and status |
| INMP441 | Digital I2S microphone |

The current active firmware pin assignments are documented in [Hardware and pin map](docs/hardware-and-pin-map.md). TTP223 appears in earlier design notes but is not configured by the active V4 sketch.

## Software prerequisites

- Python 3.10 or newer (use a version supported by the installed PyTorch and DeepFace packages).
- Ollama installed and running locally, with the configured model downloaded.
- Arduino IDE 2.x and the Espressif ESP32 board package for firmware work.
- A working camera, microphone and speaker on the laptop for laptop-only voice and vision tests.

## Laptop setup

Run these commands from the repository root.

### 1. Create a virtual environment

Windows PowerShell:

```powershell
py -3.10 -m venv .venv
.venv\Scripts\Activate.ps1
```

Ubuntu / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install Python packages

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

PyTorch installation can vary by operating system and GPU. When installing a CUDA-enabled build, follow the current PyTorch installation selector, then install the remaining requirements.

### 3. Configure environment values

```bash
cp .env.example .env
```

On Windows PowerShell use `Copy-Item .env.example .env`. Edit `.env` and set a new random `SECRET_KEY`. Keep `.env` local; it is ignored by Git.

### 4. Start Ollama

Make sure the Ollama service is running, then download the model specified in `.env` (default: `gemma3:1b`):

```bash
ollama pull gemma3:1b
```

### 5. Verify and launch

```bash
python scripts/verify_dependencies.py
pytest
python run_nova.py --verify
python run_server.py
```

Open `http://127.0.0.1:5000/` for the dashboard. For launcher modes and API routes, see [Setup and flashing](docs/setup-and-flashing.md) and [API reference](docs/api-reference.md).

## ESP32 firmware setup

1. Open `esp32/nova_main/nova_main.ino` in Arduino IDE.
2. Copy `esp32/nova_main/config.h.example` to `esp32/nova_main/config.h`.
3. Edit the local `config.h` with your 2.4 GHz Wi-Fi SSID, Wi-Fi password and laptop IPv4 address. Do not commit this file.
4. Install Adafruit SSD1306, Adafruit GFX and ArduinoJson libraries.
5. Select **ESP32S3 Dev Module**, 16 MB flash and OPI PSRAM.
6. Build, flash and verify each peripheral on the actual hardware.

Detailed steps are in [Setup and flashing](docs/setup-and-flashing.md).

## Test commands

```bash
pytest                         # automated test suite
python run_nova.py --verify    # dependency check
python run_nova.py --chat      # terminal chat mode
python run_nova.py --voice     # laptop microphone / speaker mode
python run_nova.py --vision    # synthetic vision check
python run_nova.py --face      # synthetic face-processing check
python run_nova.py --esp32     # ESP32 simulator check
python run_nova.py --server    # Flask server and dashboard
python run_nova.py --full      # end-to-end orchestrator turn
```

Test results depend on the local environment, installed models, hardware and network. No passing result is claimed until the relevant command has been run successfully. See [Validation](docs/validation.md).

## Security and data handling

- Never commit `.env`, `esp32/nova_main/config.h`, passwords, API tokens or private network settings.
- Keep personal face images and runtime databases out of the repository; the `data/` runtime paths are ignored.
- The Flask development fallback secret is not suitable for deployment. Set a unique `SECRET_KEY` in `.env`.
- Restrict access to the laptop server and stored personal data on trusted networks.

## Current implementation notes

- The active firmware is `esp32/nova_main/nova_main.ino`; files under `esp32/reference_modules/` are separate reference code and are not compiled by that sketch.
- The default YOLOv8n weights are downloaded by Ultralytics on first use; custom weights can be placed in `models/` and selected with `YOLO_MODEL`.
- The firmware configuration template contains the pin map but placeholder network values.
- Hardware operation and full end-to-end behaviour still need to be verified on the target setup.
