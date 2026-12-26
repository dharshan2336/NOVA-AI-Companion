# NOVA AI Companion
## Software architecture and technology stack

### 1. Overview

NOVA uses a laptop as the main AI processing unit. The laptop is intended to run the Python backend, load the AI models and store conversation data. The ESP32-S3 handles the embedded side of the project and connects the hardware inputs and display.

This document describes the planned software structure. The original source code still needs to be reviewed before the implementation details can be confirmed.

### 2. Main software parts

The software can be divided into these areas:

1. Firmware running on the ESP32-S3
2. Backend service on the laptop
3. AI processing modules
4. Conversation data storage
5. Audio and display output

### 3. Technologies

| Technology | Planned use |
|---|---|
| Python | Backend programming |
| Flask | Server and API routes |
| OpenCV | Image and video processing |
| Ultralytics YOLOv8 | Object detection |
| DeepFace | Face analysis and recognition |
| OpenAI Whisper | Speech-to-text |
| Ollama | Local language-model responses |
| Edge-TTS | Text-to-speech |
| SQLite | Local data storage |

### 4. Flask backend

Flask is planned as the main service that connects the different software modules. It is expected to receive input, pass it to the correct module and return the result to the relevant part of the system.

Its responsibilities are expected to include:

- Receiving data from the device or another client.
- Sending requests to the required AI module.
- Managing communication with the models.
- Returning results to the output interface.
- Reporting errors when a service or model is unavailable.

The actual API routes, request fields and response formats have not yet been checked because the original backend files are not available at the moment.

### 5. AI modules

#### 5.1 Object detection with YOLOv8

YOLOv8 is planned for detecting objects in camera frames. Its output can include the object class, confidence score and bounding-box coordinates.

#### 5.2 Face analysis with DeepFace

DeepFace is planned for face analysis and recognition. The recognition workflow, stored face data and matching thresholds need to be confirmed from the code.

#### 5.3 Speech recognition with Whisper

Whisper converts captured speech into text. The recognised text can then be passed to the conversational module.

#### 5.4 Conversational responses with Ollama

Ollama is intended to run a language model locally on the laptop and generate responses. The model name and its settings still need to be identified.

#### 5.5 Voice output with Edge-TTS

Edge-TTS is planned to convert the generated response into speech. The selected voice and the way audio is played back need to be checked in the original implementation.

### 6. Conversation storage with SQLite

SQLite is planned for storing conversation-related information on the laptop.

The database structure has not been reviewed yet. Its tables, fields, storage location and data-retention rules will be added after the database code is available.

### 7. Planned voice interaction flow

A typical voice interaction is expected to work as follows:

1. The microphone captures the user's speech.
2. Audio is made available to the laptop processing service.
3. Whisper converts the audio into text.
4. The backend sends the recognised text and any relevant context to Ollama.
5. Ollama generates a response.
6. Edge-TTS converts the response text into speech.
7. The audio is played through the configured output.
8. Relevant conversation information may be saved in SQLite.

Object detection and face recognition use their own processing modules when those functions are requested.

This sequence describes the intended workflow. It has not yet been confirmed by running the original application.

### 8. Integration and runtime notes

- Check that the Python version works with the selected packages.
- Avoid loading the same AI model repeatedly when it can remain available in memory.
- Handle cases where a model or backend service is unavailable.
- Check incoming image and audio data before processing it.
- Define the communication format between the ESP32-S3 and the laptop.
- Keep passwords, tokens and other credentials out of the repository.
- Restrict access to any stored face-related data.
- Avoid writing sensitive user information to application logs.

### 9. Configuration still needed

These settings need to be collected from the original project:

- Python version
- Package names and versions
- Ollama model and settings
- Flask host, port and API routes
- Communication method between the device and laptop
- SQLite database structure and location
- Audio input and output settings
- Paths used for models and media files

Credentials and settings that are specific to one computer should be kept outside the tracked source files.

### 10. Testing checklist

The following checks are still pending:

- [ ] Start the backend successfully.
- [ ] Check that the Flask routes respond.
- [ ] Process a camera frame.
- [ ] Run YOLOv8 object detection.
- [ ] Test the DeepFace workflow.
- [ ] Transcribe audio with Whisper.
- [ ] Generate a response with Ollama.
- [ ] Generate and play audio with Edge-TTS.
- [ ] Read and write data in SQLite.
- [ ] Check communication between the ESP32-S3 and laptop.
- [ ] Test a complete interaction from input to response.

### 11. Current status

This document records the planned software design based on the project information currently available. It does not confirm that the packages are installed or that the modules are connected and working.

The original source code and laptop environment need to be reviewed before adding exact versions, API details or test results.

**Document status:** Initial software architecture documentation. Implementation details and tests are pending verification.
