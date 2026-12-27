# NOVA V4 architecture

## System split

NOVA V4 uses an ESP32-S3-N16R8 device and a laptop application. The device captures camera and microphone input and renders status on an SSD1306 OLED. The laptop hosts the Flask service, model-backed processing, local SQLite storage and web dashboard.

```text
OV3660 camera ─┐
INMP441 mic ───┼─ ESP32-S3 ── Wi-Fi / HTTP ── Laptop Flask application
SSD1306 OLED ──┘                               ├─ API routes
                                               ├─ Vision / face processing
                                               ├─ Voice processing
                                               ├─ Ollama conversation service
                                               ├─ SQLite storage
                                               └─ Browser dashboard
```

## Software layers

| Layer | Location | Responsibility |
|---|---|---|
| HTTP API | `backend/api/` | Flask application factory, middleware and route blueprints |
| Conversation | `backend/conversation/` | Conversation context and Ollama chat requests |
| Coordination | `backend/core/` | Orchestrator, state manager, logger and OLED/display manager |
| Device communication | `backend/esp32/` | ESP32 monitor and camera frame receiver |
| Local memory | `backend/memory/` | SQLite initialization, conversation records and memory operations |
| Vision | `backend/vision/` | Image preparation, YOLO detection, face analysis and recognition |
| Voice | `backend/voice/` | Speech recognition, text-to-speech and voice interaction pipeline |
| Browser interface | `frontend/` | HTML dashboard, CSS and JavaScript |
| Firmware | `esp32/nova_main/` | Active ESP32-S3 Arduino sketch and C++ modules |

## Main interaction paths

### Camera and vision

The active firmware captures a JPEG frame and sends it to the laptop vision route. The route passes the frame through the vision manager and detector, and returns detection information. The face routes provide analysis and enrollment operations through DeepFace-backed modules.

### Voice input and output

The ESP32 microphone path uses the INMP441 over I2S. Firmware records speech, applies its configured voice-activity thresholds and submits audio to the laptop transcription route. The laptop voice pipeline also supports local microphone capture, Faster-Whisper transcription, Ollama response generation and Edge-TTS playback. These are separate execution paths in the source.

### Text conversation

The chat route accepts user text and delegates response generation to `NovaBrain`. The conversation context module formats messages for Ollama. The memory manager stores conversation messages and related records in SQLite.

### Display

The ESP32 OLED module renders device expressions and status. The laptop also exposes OLED preview, status and emotion routes for the browser dashboard and device coordination.

## Hardware boundary

The active firmware pin assignments and wiring are listed in [Hardware and pin map](hardware-and-pin-map.md). The TTP223 touch sensor is mentioned in earlier project notes, but no TTP223 pin or handling is present in the current active sketch configuration; treat it as unconfirmed for this firmware revision.

## Configuration boundary

- Python service settings are loaded by `backend/config.py`, with optional overrides from a local `.env` file.
- Embedded Wi-Fi and laptop server settings are stored in a local `esp32/nova_main/config.h`, copied from the tracked `config.h.example`.
- The local `.env`, `config.h`, generated databases, logs, frames and face images must remain untracked.

## Runtime entry points

- `python run_server.py`: Flask API and browser dashboard.
- `python run_nova.py --verify`: dependency check.
- `python run_nova.py --chat`, `--voice`, `--vision`, `--face`, `--esp32`, `--full`: selected interactive or diagnostic modes.
