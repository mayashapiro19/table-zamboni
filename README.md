# Table Zamboni

Custom electronics for a small tabletop robot. An ESP32-S3 handles the motors, sensors and user panel. A Raspberry Pi 4B with a camera handles vision.

> **Status:** work in progress. The schematics are being redesigned on the `redesign` branch. Neither board has been laid out or manufactured yet.

## Boards

| Board | Folder | Purpose |
|---|---|---|
| Main | `Main_PCB/` | Microcontroller, motor driver, IMU, USB and power |
| Panel | `Peripherals_PCB/` | Start button, power switch, status LED and battery LEDs |

Both boards are designed in KiCad 9.

## System diagram

```mermaid
flowchart LR
    CAM[Camera] --> PI[Raspberry Pi 4B]
    PI <-->|USB| UART[CP2102N USB to UART]
    UART <--> MCU[ESP32-S3]
    MCU --> DRV[DRV8833 motor driver]
    DRV --> MOT[2x N20 motors]
    MOT -->|Encoders| MCU
    IMU[LSM6DSO32X IMU] <-->|SPI| MCU
    SONAR[2x MaxSonar, facing down] <--> MCU
    PANEL[Panel board] <--> MCU
```

## Power (planned)

The power section is still being designed. This is the intended layout.

```mermaid
flowchart LR
    BAT[2S battery] --> PROT[Fuse and reverse-polarity protection]
    PROT --> SW[MOSFET power switch]
    SW --> DRV[DRV8833 and motors]
    SW --> BUCK[5 V buck converter]
    BUCK --> PI[Raspberry Pi 4B]
    BUCK --> PANEL[Panel status LED]
    BUCK --> REG[3.3 V regulator]
    REG --> LOGIC[ESP32-S3 and sensors]
```

The panel switch only controls the MOSFET. Battery current does not flow through the panel cable.

## Main board

- **Microcontroller:** ESP32-S3-WROOM-1-N8
- **Motor driver:** DRV8833, driving two N20 motors with encoders
- **IMU:** LSM6DSO32X over SPI
- **Table-edge detection:** two MaxBotix MaxSonar-EZ sensors facing down, powered from 3.3 V
- **Raspberry Pi link:** USB-C through a CP2102N USB-to-UART bridge

### ESP32-S3 pin map

| Function | Signal | GPIO |
|---|---|---|
| Left motor | `LEFT_MTR_IN1`, `LEFT_MTR_IN2` | 14, 21 |
| Right motor | `RIGHT_MTR_IN1`, `RIGHT_MTR_IN2` | 47, 48 |
| Motor driver | `MOTOR_ENABLE`, `MOTOR_FAULT` | 1, 2 |
| Left encoder | A, B | 35, 36 |
| Right encoder | A, B | 37, 38 |
| IMU (SPI) | CS, MOSI, SCK, MISO | 10, 11, 12, 13 |
| IMU interrupt | `IMU_INT1` | 18 |
| Left sonar | RX, PW | 6, 7 |
| Right sonar | RX, PW | 4, 5 |
| Battery voltage | `BATT_SENSE` | 8 |
| Start button | `BUTTON_DATA` | 39 |
| Status LED | `STATUS_DATA` | 40 |
| Battery LEDs | `BATT_DATA`, `BATT_CLK` | 41, 42 |
| Debug USB | D-, D+ | 19, 20 |
| USB to UART | TX, RX | 43, 44 |
| Boot button | `ESP_IO0` | 0 |
| Unused | | 9, 15, 16, 17 |

## Panel board

- **Start button** with hardware debounce
- **Status LED:** WS2812B, driven through a 74AHCT1G125 buffer that shifts 3.3 V data to 5 V
- **Battery level:** four green LEDs driven by a 74HC164 shift register
- **Power switch:** slide switch that controls the main board's power MOSFET

### Panel connector

Both boards use the same 9-pin order.

| Pin | Signal |
|---|---|
| 1 | +5V |
| 2 | GND |
| 3 | `STATUS_DATA` |
| 4 | `BATT_DATA` |
| 5 | `BATT_CLK` |
| 6 | `BUTTON_DATA` |
| 7 | +3.3V |
| 8 | GND |
| 9 | `PWR_SW` |

> `PWR_SW` can be at battery voltage. Never connect it to a GPIO.

## Progress

- [x] Main board: microcontroller, motor, IMU, sonar and USB schematics drafted
- [x] Panel board: schematic drafted
- [ ] Main board: power section
- [ ] Main board: debug USB port
- [ ] MaxSonar table-edge test
- [ ] Footprints assigned
- [ ] Panel board layout
- [ ] Main board layout
- [ ] Manufactured and tested

## Older versions

Earlier designs are saved as Git tags, including `v1-old`, `v2-before-cleanup` and the `archive/` tags. The time-of-flight sensor board was replaced by the MaxSonar sensors and is available under `v2-before-cleanup`.