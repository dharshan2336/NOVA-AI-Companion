# Hardware and pin map

## Active firmware hardware

| Component | Interface | Role |
|---|---|---|
| ESP32-S3-N16R8 | Controller | 16 MB flash and 8 MB PSRAM device controller |
| OV3660 | 8-bit DVP camera interface | Image capture |
| SSD1306 128 × 64 OLED | I2C, address `0x3C` | Expressions and status |
| INMP441 | I2S | Digital microphone input |

The TTP223 touch sensor is in earlier design notes, but it is not mapped in `esp32/nova_main/config.h.example` and is not handled by the current active sketch. Verify any intended touch-sensor connection separately before wiring it.

## OV3660 camera

| Signal | ESP32-S3 GPIO |
|---|---:|
| PWDN | -1 (unused) |
| RESET | -1 (unused) |
| XCLK | 15 |
| SIOD / SDA | 4 |
| SIOC / SCL | 5 |
| D7 | 16 |
| D6 | 17 |
| D5 | 18 |
| D4 | 12 |
| D3 | 10 |
| D2 | 8 |
| D1 | 9 |
| D0 | 11 |
| VSYNC | 6 |
| HREF | 7 |
| PCLK | 13 |

Firmware defaults: QVGA (320 × 240), JPEG quality value `12`, XCLK `20 MHz`.

## SSD1306 OLED

| Signal | ESP32-S3 GPIO / value |
|---|---:|
| SDA | 2 |
| SCL | 1 |
| I2C address | `0x3C` |
| Resolution | 128 × 64 |

## INMP441 microphone

| Signal | ESP32-S3 GPIO / value |
|---|---:|
| WS / LRCLK | 42 |
| SCK / BCLK | 41 |
| SD / DIN | 40 |
| L/R | GND (left channel) |
| Sample rate | 16,000 Hz |
| Sample format | 16-bit PCM |

## Wiring and power checks

- Connect module grounds to the controller ground.
- Confirm the module supply voltage and logic levels against the exact board/module revisions.
- Do not infer a power budget from GPIO assignments; measure the assembled system under camera, Wi-Fi and audio load.
- Check the pin map against the physical board silkscreen and wiring before applying power.
