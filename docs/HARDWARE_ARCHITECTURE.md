# NOVA AI Companion
## Hardware Architecture and Component Specifications

### 1. Introduction

The NOVA hardware unit is designed around the ESP32-S3-N16R8 development board. It acts as the embedded interface between the user and the laptop-based AI processing system.

### 2. Main Controller

**ESP32-S3-N16R8**

Known board specifications:
- Controller: ESP32-S3
- Flash memory: 16 MB
- PSRAM: 8 MB
- Wireless connectivity: Wi-Fi and Bluetooth LE
- Camera interface support
- GPIO-based peripheral interfacing

### 3. Hardware Components

| Component | Purpose |
|---|---|
| ESP32-S3-N16R8 | Main embedded controller |
| Camera module | Image and video capture |
| SSD1306 OLED | Visual expressions and status |
| TTP223 | Touch input |
| INMP441 | Digital audio input |

### 4. Component Descriptions

#### 4.1 ESP32-S3 Camera

The camera module is intended to capture image frames for computer vision operations. Captured data can be transferred to the laptop-based processing server.

#### 4.2 SSD1306 OLED Display

The OLED display provides a visual interface for NOVA.

Planned display functions:
- Animated facial expressions
- Interaction status
- Processing indicators
- Response feedback

#### 4.3 TTP223 Touch Sensor

The TTP223 provides capacitive touch input. It is intended to support user interaction and trigger configured actions.

#### 4.4 INMP441 Microphone

The INMP441 is a digital MEMS microphone with an I2S interface. It is intended to capture audio input for voice interaction.

### 5. Hardware Integration

The components are intended to interface with the ESP32-S3 through their respective communication interfaces:

- Camera: ESP32-S3 camera interface
- OLED: I2C
- Touch sensor: Digital GPIO
- Microphone: I2S

### 6. Pin Connection Specification

Exact GPIO assignments are pending verification from the original NOVA source code and wiring configuration.

| Component | Interface | ESP32-S3 GPIO |
|---|---|---|
| OLED SDA | I2C | To be verified |
| OLED SCL | I2C | To be verified |
| TTP223 OUT | Digital GPIO | To be verified |
| INMP441 SCK | I2S | To be verified |
| INMP441 WS | I2S | To be verified |
| INMP441 SD | I2S | To be verified |

### 7. Power and Electrical Considerations

- Verify the operating voltage of every module before connecting it.
- Confirm ESP32-S3 GPIO voltage compatibility.
- Use a stable power supply suitable for the connected peripherals.
- Ensure a common ground between connected modules.
- Avoid connecting external signals beyond the board's electrical limits.

### 8. Verification Status

The component list reflects the known NOVA design.

The following remain unverified:
- Exact GPIO pin mapping
- Actual wiring configuration
- Power consumption
- Camera stability
- Microphone acquisition
- OLED and touch integration
- Complete hardware operation

### 9. Future Hardware Improvements

- Improve enclosure design.
- Optimize power management.
- Improve microphone and camera placement.
- Develop a compact integrated PCB.
- Improve thermal and cable management.

---

**Document status:** Initial hardware specification draft.
