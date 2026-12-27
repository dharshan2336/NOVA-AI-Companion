# NOVA V4 Companion

NOVA V4 pairs an ESP32-S3-N16R8 device with a laptop application. The board captures camera and microphone data and shows status on an OLED. The laptop runs the Flask API, processing services and local storage.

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

The firmware README lists these components:

- ESP32-S3-N16R8 development board
- OV3660 camera module
- 0.96-inch SSD1306 OLED, 128 × 64, I2C address `0x3C`
- INMP441 digital microphone using I2S

TTP223 appears in the earlier project outline. The V4 firmware pin map does not include it, so this README does not list it as a confirmed V4 connection.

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
2. The HTTP client sends the frame to `/api/vision/detect` on the laptop.
3. The route passes the frame to the vision manager, which calls the YOLO detector.
4. The route returns detection data and stores the latest frame for the dashboard.

The face API uses DeepFace for face analysis and enrollment through `/api/face/analyze` and `/api/face/enroll`.

### Voice paths

The ESP32-S3 and laptop voice modes use separate paths.

On the ESP32-S3, the INMP441 microphone supplies audio over I2S. The firmware checks voice activity, records the audio and sends it to `/api/voice/transcribe`. The route uses Faster-Whisper and returns the transcript. The firmware reads that response and displays the transcript on the OLED.

The laptop voice pipeline records audio from the laptop microphone, transcribes it with Faster-Whisper, sends the text to Ollama and plays the Edge-TTS output through Pygame.

### Conversation and local data

- The chat route accepts messages through `/api/chat`.
- `NovaBrain` connects to the configured Ollama service.
- The context manager keeps the conversation context.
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

The firmware configuration sets a QVGA camera frame, a 20 MHz camera clock and 16 kHz microphone sampling. It also sets the OLED refresh interval and periodic health checks.

## Software requirements

The supplied `requirements.txt` lists:

- Python packages: Flask, Requests and python-dotenv
- Conversation service: Ollama
- Voice: Faster-Whisper, Edge-TTS, Pygame, sounddevice and SciPy
- Vision: OpenCV, Ultralytics, DeepFace, PyTorch and TorchVision
- Testing / serial: pytest and PySerial

The ESP32 sketch also requires the Adafruit SSD1306, Adafruit GFX and ArduinoJson libraries. The ESP32 board core supplies the Wi-Fi, HTTP, camera, I2C and I2S interfaces.

## Run and check

Run these commands from the project root:

```bash
python scripts/verify_dependencies.py
python -m unittest discover -s tests
python run_nova.py --verify
```

Use `python run_nova.py --help` to see the other launcher options, including chat, voice, vision, face, ESP32 simulator, server and full-run modes.

The archive includes test files and a dependency checker. `data/test_results.txt` contains progress dots, with no summary or exit code. Run the commands in your environment and keep their output before recording a test result.

## Setup notes

1. Create a Python environment and install the packages from `requirements.txt`.
2. Review `.env.example` and set the local service configuration for your machine.
3. Install the listed Arduino libraries and select an ESP32-S3 Dev Module board with the documented flash and PSRAM settings.
4. Review the firmware network configuration before flashing. Keep Wi-Fi passwords, local addresses and other private settings out of public source files.
5. Test each peripheral and the laptop-to-device connection on the actual hardware.

## Verification status

The archive contains the backend modules, firmware source, dashboard and test code. It does not include a final test summary or evidence that every hardware feature has been tested on the physical device. Add test output and hardware results as those checks are completed.

## Repository

[GitHub repository](https://github.com/dharshan2336/NOVA-AI-Companion)
