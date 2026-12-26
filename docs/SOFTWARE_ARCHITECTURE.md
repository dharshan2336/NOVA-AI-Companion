# NOVA AI Companion
## Software Architecture and Technology Stack

### 1. Introduction

NOVA is designed with a laptop-hosted Python processing environment that provides AI inference, backend coordination, and data storage. The embedded ESP32-S3 unit acts as the hardware interface.

This document describes the intended software architecture. Exact implementation details must be confirmed against the original source code.

### 2. Software Architecture Overview

The software is organized into the following logical layers:

1. Embedded device firmware
2. Backend communication service
3. AI processing modules
4. Conversation and data storage
5. Output and interaction layer

### 3. Technology Stack

| Technology | Intended role |
|---|---|
| Python | Main backend programming language |
| Flask | Backend server and API routing |
| OpenCV | Image and video processing |
| Ultralytics YOLOv8 | Object detection |
| DeepFace | Face analysis and recognition |
| OpenAI Whisper | Speech-to-text processing |
| Ollama | Local language-model inference |
| Edge-TTS | Text-to-speech generation |
| SQLite | Local structured data storage |

### 4. Backend Service

Flask is intended to provide the backend service that coordinates communication and processing tasks.

Expected responsibilities include:
- Receiving input from the embedded device or client.
- Routing requests to the appropriate processing module.
- Managing AI model interactions.
- Returning results to the relevant output component.
- Handling errors and service availability.

The actual routes, request formats, and response schemas are not yet documented because the original backend source is not currently available.

### 5. AI Processing Modules

#### 5.1 Object Detection — YOLOv8

YOLOv8 is intended to process image frames and identify objects. Detection results may include class labels, confidence scores, and bounding-box coordinates.

#### 5.2 Face Analysis and Recognition — DeepFace

DeepFace is intended to support face analysis and recognition functionality. The exact recognition pipeline, database, and matching thresholds must be confirmed from the implementation.

#### 5.3 Speech Recognition — Whisper

Whisper is intended to convert captured speech into text so that spoken input can be processed by the conversational system.

#### 5.4 Conversational AI — Ollama

Ollama is intended to provide local language-model inference. The selected model, prompt configuration, context window, and runtime settings remain to be verified.

#### 5.5 Text-to-Speech — Edge-TTS

Edge-TTS is intended to convert generated text responses into speech output. Voice selection and audio playback routing must be confirmed from the original implementation.

### 6. Data Storage — SQLite

SQLite is intended to provide local persistent storage for conversation-related information.

The database design has not yet been verified. Tables, fields, retention rules, and privacy controls should be documented after inspecting the original database code.

### 7. Intended Processing Workflow

A typical planned voice interaction may follow this sequence:

1. Audio is captured by the embedded microphone or another configured audio input.
2. Audio is made available to the laptop processing service.
3. Whisper converts the audio into text.
4. The backend passes the recognized text and relevant context to Ollama.
5. Ollama generates a response.
6. Edge-TTS converts the response text into speech.
7. The response is delivered through the configured audio output.
8. Relevant conversation information may be stored in SQLite.

Other input workflows, such as object detection and face recognition, may invoke their respective processing modules.

This is a conceptual workflow, not a verified execution trace.

### 8. Runtime and Integration Considerations

- Confirm compatible Python and library versions.
- Load AI models in a controlled manner and avoid unnecessary repeated initialization.
- Handle unavailable models and backend service failures.
- Validate incoming image and audio data.
- Define clear interfaces between the embedded firmware and laptop backend.
- Avoid storing credentials or personal data in source control.
- Apply appropriate access controls to any face-related data.
- Keep logs useful while avoiding sensitive content.

### 9. Configuration Requirements

The following configuration details remain to be established from the original project:

- Python version
- Dependency versions and package list
- Ollama model name and configuration
- Flask host, port, and endpoint definitions
- Device-to-server communication protocol
- SQLite database schema and location
- Audio input and output configuration
- Model and media file paths

Secrets, API credentials, and local machine-specific settings should be stored outside tracked source files.

### 10. Verification Checklist

The following checks are pending:

- [ ] Backend starts successfully.
- [ ] Flask routes respond as expected.
- [ ] Camera frames can be processed.
- [ ] YOLOv8 inference works.
- [ ] DeepFace workflow works.
- [ ] Whisper transcription works.
- [ ] Ollama produces responses.
- [ ] Edge-TTS generates playable audio.
- [ ] SQLite reads and writes correctly.
- [ ] Embedded device communicates with the backend.
- [ ] End-to-end interaction works.

### 11. Current Status

This document records the intended software architecture based on the known project design. It does not establish that the listed modules are currently installed, integrated, or operational.

The original source code and runtime environment must be inspected before implementation details, dependency versions, or test results can be confirmed.

---

**Document status:** Initial software architecture draft.
