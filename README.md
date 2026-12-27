# NOVA V4 Companion

NOVA V4 is a laptop-connected companion device built around an ESP32-S3-N16R8. The embedded unit handles camera capture, microphone input and OLED status output. A Python application on the laptop provides the web API and runs the vision, voice, conversation and local storage modules.

## System layout

```text
ESP32-S3-N16R8
  ├── OV3660 camera
  ├── INMP441 I2S microphone
  └── SSD1306 OLED
          │
          │ Wi-Fi / HTTP
          ▼
Laptop application
  ├── Flask API
  ├── Vision: YOLOv8 and DeepFace
  ├── Voice: Faster-Whisper and Edge-TTS
  ├── Conversation: Ollama and context manager
  ├── Local data: SQLite
  └── HTML / CSS / JavaScript dashboard
```

## Main functions in the source tree

| Area | Source location | Responsibility |
|---|---|---|
| Web API | `backend/api/routes/` | Chat, display, face, health, memory, vision and voice routes |
| Conversation | backend modules | Ollama service and conversation context |
| Coordination | `backend/core/` | Orchestration, state, logging and display manager |
| Vision | `backend/vision/` | Image preparation, YOLO detection and face analysis |
| Voice | `backend/voice/` | Speech-to-text, text-to-speech and voice pipeline |
| Local data | `backend/memory/` | SQLite database and memory operations |
| Device communication | `backend/esp32/` | ESP32 monitoring and frame reception |
| Dashboard | `frontend/` | Browser interface, styles and client-side scripts |
| Firmware | `esp32/nova_main/` | ESP32-S3 device firmware |
| Checks | `tests/`, `scripts/` | Automated tests and component / dependency checks |

## Hardware

The firmware documentation specifies these components:

- ESP32-S3-N16R8 development board
- OV3660 camera module
- 0.96-inch SSD1306 OLED, 128 × 64, I2C address `0x3C`
- INMP441 digital microphone using I2S

The V4 firmware documentation does not list the TTP223 touch sensor in its current pin map. The older project outline mentioned it, so it is not included here as a confirmed V4 connection.

### Pin map

**OV3660 camera**

| Signal | GPIO |
|---|---:|
| XCLK | 15 |
| SIOD / SDA | 4 |
| SIOC / SCL | 5 |
| D7 / D6 / D5 / D4 | 16 / 17 / 18 / 12 |
| D3 / D2 / D1 / D0 | 10 / 8 / 9 / 11 |
| VSYNC | 6 |
| HREF | 7 |
| PCLK | 13 |

**SSD1306 OLED**

| Signal | GPIO / value |
|---|---:|
| SDA | 2 |
| SCL | 1 |
| I2C address | `0x3C` |

**INMP441 microphone**

| Signal | GPIO / value |
|---|---:|
| WS / LRCLK | 42 |
| SCK / BCLK | 41 |
| SD / DIN | 40 |
| L/R | GND (left channel) |
| Audio format | 16 kHz, 16-bit PCM |

## Data flow

### Camera path

1. The ESP32-S3 firmware captures a JPEG frame from the OV3660 camera.
2. The HTTP client sends the frame to the laptop endpoint `/api/vision/detect`.
3. The vision manager calls the YOLO detector.
4. The route returns detection data and maintains the latest frame state for the dashboard.

The separate face API provides DeepFace analysis and face enrollment through `/api/face/analyze` and `/api/face/enroll`.

### Voice path

1. The INMP441 microphone supplies audio over I2S.
2. Firmware microphone code measures the audio level and applies voice activity checks.
3. The firmware sends recorded audio to `/api/voice/transcribe`.
4. The backend voice modules use Faster-Whisper for transcription.
5. The speech output route uses Edge-TTS and the configured server audio output.

The Python voice pipeline also links microphone recording, transcription, conversation response generation and speech output for the laptop-side voice mode.

### Conversation and local data

- The chat route accepts messages through `/api/chat`.
- `NovaBrain` connects to the configured Ollama service.
- The context manager maintains conversation context.
- The memory manager stores conversation and memory records in SQLite.

## Firmware layout

The Arduino sketch is `esp32/nova_main/nova_main.ino`.

| File | Responsibility |
|---|---|
| `nova_main.ino` | Main loop and coordination of device tasks |
| `camera_init.cpp/.h` | OV3660 setup, JPEG checks and camera recovery |
| `mic_capture.cpp/.h` | INMP441 I2S capture, RMS level checks and voice activity detection |
| `oled_display.cpp/.h` | SSD1306 expressions, status text and display refresh |
| `http_client.cpp/.h` | Wi-Fi connection, HTTP requests, retries and response parsing |
| `system_health.cpp/.h` | Heap, PSRAM, Wi-Fi and module diagnostics |

The firmware configuration specifies a QVGA camera frame, a 20 MHz camera clock, 16 kHz microphone sampling, OLED refresh throttling and periodic health logging.

## Software requirements

The supplied `requirements.txt` lists:

- Python packages: Flask, Requests and python-dotenv
- Conversation service: Ollama
- Voice: Faster-Whisper, Edge-TTS, Pygame, sounddevice and SciPy
- Vision: OpenCV, Ultralytics, DeepFace, PyTorch and TorchVision
- Testing / serial: pytest and PySerial

The ESP32 sketch also requires the Adafruit SSD1306, Adafruit GFX and ArduinoJson libraries. ESP32 board-core libraries provide Wi-Fi, HTTP, camera, I2C and I2S interfaces.

## Run and check

From the project root:

```bash
python scripts/verify_dependencies.py
python -m unittest discover -s tests
python run_nova.py --verify
```

Other launcher options are available through `python run_nova.py --help`, including chat, voice, vision, face, ESP32 simulator, server and full-run modes.

The dependency checker and test files are included in the archive. The archive's `data/test_results.txt` does not contain a readable test summary, so no overall test-pass claim is made in this README. Run the commands above in the target environment and record the actual output before reporting test status.

## Setup notes

1. Create a Python environment and install the packages from `requirements.txt`.
2. Review `.env.example` and set the local service configuration required by your machine.
3. Install the listed Arduino libraries and select an ESP32-S3 Dev Module board with the documented flash and PSRAM settings.
4. Review the firmware network configuration locally before flashing. Keep Wi-Fi passwords, local addresses and other private settings out of public source files.
5. Verify each peripheral and the laptop-to-device connection on the actual hardware.

## Current verification status

This repository is being documented against the NOVA V4 source archive. The archive contains implementation modules, firmware source, dashboard files and test code. The presence of those files does not, by itself, establish that every service or hardware feature has passed an operational test. Record test logs, hardware checks and end-to-end results as they are completed.

## Repository

[ N O V A - A I - C o m p a n i o n ](https://github.com/dharshan2336/NOVA--Companion)
