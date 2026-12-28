# Table Zamboni

Custom electronics for a small tabletop robot. An ESP32-S3 handles the motors, sensors and user panel. A Raspberry Pi 4B with a camera handles vision.

## How it runs

1. **Mapping:** the Pi uses the camera to find the edges of the table and sends the boundary to the ESP32.
2. **Pi shutdown:** the ESP32 asks the Pi to shut down, waits for its halted signal, then switches off the Pi's power to save battery.
3. **Cleaning:** the ESP32 drives back-and-forth lanes inside the boundary, like a zamboni, using the wheel encoders and IMU. The downward ultrasonic sensors detect the real table edge at the end of each lane, which stops the robot safely and corrects position drift.

> **Status:** work in progress. The schematics are being redesigned on the `redesign` branch. Neither board has been laid out or manufactured yet.

## Boards

| Board | Folder | Purpose |
|---|---|---|
| Main | `Main_PCB/` | Microcontroller, motor driver, IMU, servos, Pi connections and power (4 layers) |
| Panel | `Peripherals_PCB/` | Start button, power switch, status LED and battery LEDs (2 layers) |

Both boards are designed in KiCad 9. The reasons behind each part choice, with calculations, are in [`DESIGN_NOTES.md`](DESIGN_NOTES.md). Current and power estimates are in `PowerBudgetting.xlsx`.

## System diagram

```mermaid
flowchart LR
    CAM[Camera] --> PI[Raspberry Pi 4B]
    PI <-->|UART and halted signal| MCU[ESP32-S3]
    MCU --> DRV[DRV8833 motor driver]
    DRV --> MOT[2x N20 motors]
    MOT -->|Encoders| MCU
    IMU[LSM6DSVTR IMU] <-->|SPI| MCU
    SONAR[2x ultrasonic sensors, facing down] <--> MCU
    MCU -.-> SERVO[2x SG90 servos, optional]
    PANEL[Panel board] <--> MCU
```

Dashed lines are optional parts, fitted later.

## Power

Runs from two protected 18650 Li-ion cells in series (2S): 8.4 V full, 7.4 V typical, 6.6 V cutoff. The cells are removed for charging.

```mermaid
flowchart LR
    BAT[2S Li-ion battery] --> FUSE[7.5 A fuse]
    FUSE --> RP[Reverse-polarity MOSFET]
    RP --> SW[MOSFET power switch]
    SW --> DRV[DRV8833 and motors]
    SW --> BUCK1[5.1 V converter]
    SW -.-> BUCK2[5.0 V converter]
    BUCK1 --> PISW[Pi power switch]
    PISW -->|USB-C| PI[Raspberry Pi 4B]
    BUCK1 --> REG[3.3 V regulator]
    REG --> LOGIC[ESP32-S3 and sensors]
    BUCK2 -.-> SERVO[2x SG90 servos]
```

| Block | Part | Notes |
|---|---|---|
| Fuse | 7.5 A slow-blow mini blade | Worst-case current is 5.3 A |
| Reverse-polarity protection | FDS6681Z (UMW) | P-channel MOSFET |
| Power switch | FDS6681Z (UMW) | Controlled by the switch on the panel board |
| Pi and logic supply (+5V) | TPS56637 | 5.1 V, 3.5 A peak |
| Servo supply (+5V_SERVO) | TPS56637 | 5.0 V, 1.3 A peak. Switched off with the motors. Optional |
| Pi power switch | FDS6681Z (UMW) + BSS138 | ESP32 turns the Pi off after mapping. The ESP32 and sensors stay powered |
| Logic supply (+3.3V) | TLV62569 | 3.3 V, 0.54 A peak. Runs from +5V |
| Motors | DRV8833 | Run from the battery; PWM limits them to their 6 V rating |


The servos have their own converter so that their current spikes cannot crash the Pi. The panel switch only controls the MOSFET: battery current does not flow through the panel cable.

## Main board

- **Microcontroller:** ESP32-S3-WROOM-1-N8
- **Motor driver:** DRV8833, driving two N20 motors with encoders
- **IMU:** LSM6DSVTR over SPI
- **Table-edge detection:** two Adafruit 4007 (RCWL-1601) ultrasonic sensors facing down, powered from 3.3 V
- **Servos (optional, fitted later):** two SG90s on their own 5 V supply, with signals buffered to 5 V
- **Raspberry Pi power:** USB-C socket (power only) feeding the Pi's USB-C power port
- **Raspberry Pi data:** 4-pin header wired to the Pi's GPIO header (UART5 and a halted signal)
- **Programming and debug:** USB-C (data only) to the ESP32-S3's built-in USB, plus BOOT and RESET buttons. The laptop does not power the board, so switch the robot on from its battery first

### Raspberry Pi connections

The Pi's fan uses header pins 4, 6 and 8, so the Pi is powered through its USB-C port and the data link uses UART5.

| Connector | Pin | Signal | Pi |
|---|---|---|---|
| PI 5V OUT (USB-C) | VBUS | +5V_PI, switched by the ESP32 | USB-C power port |
| J5 Pi Data | 1 | `PI_TX` (Pi transmits) | Pin 32, GPIO 12 |
| J5 Pi Data | 2 | `PI_RX` (Pi receives) | Pin 33, GPIO 13 |
| J5 Pi Data | 3 | GND | Pin 34 |
| J5 Pi Data | 4 | `PI_HALTED` | Pin 37, GPIO 26 |

> PI 5V OUT is live whenever the Pi switch is on. Do not plug a laptop into it.

Pi settings in `/boot/firmware/config.txt`: `dtoverlay=uart5` and `dtoverlay=gpio-poweroff,gpiopin=26`.

### ESP32-S3 pin map

| Function | Signal | GPIO |
|---|---|---|
| Left motor | `LEFT_MTR_IN1`, `LEFT_MTR_IN2` | 14, 21 |
| Right motor | `RIGHT_MTR_IN1`, `RIGHT_MTR_IN2` | 47, 48 |
| Motor driver | `ACTUATOR_ENABLE`, `MOTOR_FAULT` | 1, 2 |
| Left encoder | `ENCODER_LEFT_A`, `ENCODER_LEFT_B` | 35, 36 |
| Right encoder | `ENCODER_RIGHT_A`, `ENCODER_RIGHT_B` | 37, 38 |
| IMU (SPI) | CS, MOSI, SCK, MISO | 10, 11, 12, 13 |
| IMU interrupt | `IMU_INT1` | 17 |
| Left sonar | `SONAR_L_TRIG`, `SONAR_L_ECHO` | 6, 7 |
| Right sonar | `SONAR_R_TRIG`, `SONAR_R_ECHO` | 4, 5 |
| Battery voltage | `BATT_SENSE` | 8 |
| Start button | `BUTTON_DATA` | 39 |
| Status LED | `STATUS_DATA` | 40 |
| Battery LEDs | `BATT_DATA`, `BATT_CLK` | 41, 42 |
| Servos | `SERVO1_PWM`, `SERVO2_PWM` | 16, 18 |
| Debug USB | `USB_DBG_D-`, `USB_DBG_D+` | 19, 20 |
| Pi UART | TX to `PI_RX`, RX from `PI_TX` | 43, 44 |
| Boot button | `ESP_IO0` | 0 |
| Pi power | `PI_HALTED` (input), `PI_EN` (output) | 9, 15 |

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
- [x] Power budget and part selection
- [x] Main board: battery input, fuse and power switch
- [x] Main board: 5 V converters (Pi and servos)
- [x] Main board: Pi power switch and USB-C power output
- [x] Main board: Pi data link (UART5 header, instead of the CP2102N)
- [x] Main board: 3.3 V converter
- [x] Main board: servo headers
- [x] Main board: Motors and motor driver
- [x] Main board: IMU
- [x] Main board: debug USB port
- [x] Main board: Ultrasonic sensor to replace MaxSonar sensors for edge detection
- [ ] Assign footprints
- [ ] Panel board layout
- [ ] Main board layout
- [ ] Manufactured and tested

## Older versions

Earlier designs are saved as Git tags, including `v1-old`, `v2-before-cleanup` and the `archive/` tags. The time-of-flight sensor board was replaced by ultrasonic sensors and is available under `v2-before-cleanup`.