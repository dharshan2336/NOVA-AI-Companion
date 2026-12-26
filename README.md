# NOVA AI Companion

An AI-powered interactive companion integrating embedded systems, computer vision, speech recognition, and conversational AI.

## 1. Project Overview

NOVA AI Companion is an intelligent interactive system designed to combine an ESP32-S3-based embedded device with a laptop-hosted AI processing server.

The system is designed to support voice interaction, object detection, face recognition, touch-based interaction, and visual emotional responses through an OLED display.

## 2. Project Objectives

- Develop an interactive AI companion using embedded hardware.
- Integrate voice-based human-computer interaction.
- Implement real-time object detection.
- Explore face recognition and identification.
- Provide visual feedback through an OLED display.
- Maintain conversational context using local storage.
- Integrate embedded hardware with a Python-based AI backend.

## 3. System Architecture

NOVA follows a two-part architecture:

### A. Embedded Device

The embedded module is designed around the ESP32-S3-N16R8.

Components:
- ESP32-S3-N16R8
- ESP32-S3 camera
- SSD1306 OLED display
- TTP223 touch sensor
- INMP441 microphone

### B. AI Processing Server

The laptop acts as the main AI processing and backend platform.

Technologies:
- Python
- Flask
- YOLOv8
- DeepFace
- OpenAI Whisper
- Ollama
- Edge-TTS
- SQLite

## 4. Planned Features

| Feature | Technology |
|---|---|
| Object detection | YOLOv8 |
| Face recognition | DeepFace |
| Speech recognition | Whisper |
| Conversational AI | Ollama |
| Text-to-speech | Edge-TTS |
| Conversation memory | SQLite |
| OLED expressions | SSD1306 |
| Touch interaction | TTP223 |

## 5. Working Principle

1. The embedded device captures user interaction through its available input hardware.
2. Input data is intended to be transferred to the laptop processing server.
3. The Python backend processes the incoming data.
4. AI models handle the relevant recognition or conversational task.
5. The system generates an appropriate response.
6. Voice and visual feedback are intended to be delivered through the laptop and embedded device.

The exact communication protocol and data flow will be documented after reviewing the original source code.

## 6. Hardware Requirements

- ESP32-S3-N16R8 development board
- Compatible camera module
- 0.96-inch SSD1306 OLED display
- TTP223 touch sensor
- INMP441 microphone
- Suitable power supply and connecting wires

## 7. Software Requirements

- Python
- Flask
- OpenCV
- Ultralytics YOLO
- DeepFace
- Whisper
- Ollama
- Edge-TTS
- SQLite

Exact package versions and installation commands will be added after source-code inspection.

## 8. Project Status

**Documentation status:** Initial draft.

**Original source code:** Not yet recovered for this documentation session.

**Hardware validation:** Not yet verified.

**Software validation:** Not yet verified.

Features listed above describe the project design and should not be interpreted as confirmed test results.

## 9. Future Improvements

- Improve real-time interaction performance.
- Optimize communication between the ESP32-S3 and laptop.
- Improve face recognition reliability.
- Add additional OLED animations and expressions.
- Improve conversational memory management.
- Explore standalone embedded AI processing.

## 10. Repository

GitHub: https://github.com/dharshan2336/NOVA-AI-Companion

---

**NOVA AI Companion**  
Embedded Intelligence Meets Conversational AI.
