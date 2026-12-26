# NOVA AI Companion
## Hardware architecture and components

### 1. Overview

The NOVA hardware unit is built around the ESP32-S3-N16R8 development board. It connects the physical inputs and display to the AI software running on a laptop.

### 2. Main controller

**ESP32-S3-N16R8**

The board details recorded for this project are:

- Controller: ESP32-S3
- Flash memory: 16 MB
- PSRAM: 8 MB
- Wireless connectivity: Wi-Fi and Bluetooth LE
- Camera interface support
- GPIO connections for external modules

### 3. Components

| Component | Role in NOVA |
|---|---|
| ESP32-S3-N16R8 | Main embedded controller |
| Camera module | Captures images and video |
| SSD1306 OLED | Displays expressions and status |
| TTP223 | Detects touch input |
| INMP441 | Captures digital audio |

### 4. Component details

#### 4.1 Camera

The camera is used to capture image frames for computer vision tasks. The design sends these frames to the laptop for processing.

#### 4.2 SSD1306 OLED display

The OLED acts as the small visual interface on the device. It is planned to show:

- Facial expressions and animations
- Current interaction status
- Processing indicators
- Response feedback

#### 4.3 TTP223 touch sensor

The TTP223 is a capacitive touch sensor. It provides a touch signal to the ESP32-S3, which can be used to trigger actions configured in the firmware.

#### 4.4 INMP441 microphone

The INMP441 is a digital MEMS microphone that uses the I2S interface. It is intended to capture audio for voice interaction.

### 5. Connecting the components

The planned interfaces are:

- Camera: ESP32-S3 camera interface
- OLED: I2C
- Touch sensor: digital GPIO
- Microphone: I2S

### 6. Pin connections

The GPIO numbers have not been added yet. They need to be checked against the original firmware and the actual wiring before this table is used to build the circuit.

| Component pin | Interface | ESP32-S3 GPIO |
|---|---|---|
| OLED SDA | I2C | To be verified |
| OLED SCL | I2C | To be verified |
| TTP223 OUT | Digital GPIO | To be verified |
| INMP441 SCK | I2S | To be verified |
| INMP441 WS | I2S | To be verified |
| INMP441 SD | I2S | To be verified |

### 7. Power and wiring notes

- Check each module's operating voltage before connecting it.
- Make sure the signals are compatible with the ESP32-S3 GPIO voltage levels.
- Use a power supply that can handle the connected modules.
- Connect the grounds of the modules and controller together.
- Do not apply signals above the electrical limits of the board.

### 8. Items to check

The component list comes from the current project design notes. These details still need confirmation:

- GPIO pin assignments
- Actual wiring
- Total power consumption
- Camera operation and stability
- Microphone input
- OLED display and touch response
- Full hardware operation

### 9. Possible hardware improvements

- Design a suitable enclosure.
- Review power use and battery options.
- Improve the position of the camera and microphone.
- Consider a custom PCB to reduce wiring.
- Plan cable routing and heat management.

**Document status:** Initial hardware documentation. Pin assignments and hardware tests are pending verification.
