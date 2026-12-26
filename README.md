# NOVA AI Companion

NOVA is an interactive AI companion built around an ESP32-S3 device and a laptop that handles the main AI processing. The project brings together embedded hardware, computer vision and voice interaction.

## Project overview

The device is planned to interact with a user through a camera, microphone and touch sensor. A small OLED display provides visual feedback. AI tasks such as object detection, face recognition and speech processing are handled by software running on the laptop.

## Project goals

- Build an interactive companion using an ESP32-S3.
- Add voice-based interaction.
- Use a camera for object detection and face recognition.
- Display expressions and status information on an OLED.
- Use local storage to retain conversation-related information.
- Connect the embedded device to a Python-based backend.

## System setup

NOVA has two main parts.

### Embedded device

The hardware unit is based on the ESP32-S3-N16R8 and is planned to use these components:

- ESP32-S3-N16R8 development board
- Camera module
- SSD1306 OLED display
- TTP223 touch sensor
- INMP441 microphone

### Laptop processing unit

The laptop is intended to run the backend and AI software. The technologies selected for the project include:

- Python and Flask
- OpenCV
- YOLOv8
- DeepFace
- OpenAI Whisper
- Ollama
- Edge-TTS
- SQLite

## Planned features

| Feature | Technology |
|---|---|
| Object detection | YOLOv8 |
| Face recognition | DeepFace |
| Speech recognition | Whisper |
| Conversational responses | Ollama |
| Voice output | Edge-TTS |
| Conversation data storage | SQLite |
| OLED display | SSD1306 |
| Touch input | TTP223 |

## How it is expected to work

The ESP32-S3 device collects input from the connected hardware. The input is then sent to the laptop, where the Python backend selects the required AI module. The system prepares a response and sends the relevant output to the user through the configured audio or display interface.

The exact communication method and data flow still need to be checked against the original source code.

## Hardware

- ESP32-S3-N16R8 development board
- Compatible camera module
- 0.96-inch SSD1306 OLED display
- TTP223 touch sensor
- INMP441 microphone
- Suitable power supply and connecting wires

## Software

- Python
- Flask
- OpenCV
- Ultralytics YOLO
- DeepFace
- Whisper
- Ollama
- Edge-TTS
- SQLite

The exact package versions and installation steps will be added after the original project files have been reviewed.

## Current project status

The README and initial architecture documents are being prepared from the available project design information. The original source code has not yet been recovered in this work session.

Hardware operation, software integration and end-to-end behaviour still need to be checked. The features listed above describe the intended design and are not test results.

## Possible improvements

- Improve the speed of camera and voice processing.
- Make communication between the ESP32-S3 and laptop more reliable.
- Improve face recognition performance.
- Add more OLED expressions.
- Review how conversation data is stored.
- Explore running more functions directly on the embedded device.

## Repository

[ N O V A - A I - C o m p a n i o n ](https://github.com/dharshan2336/NOVA-AI-Companion)
