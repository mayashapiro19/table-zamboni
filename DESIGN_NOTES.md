# Design notes and calculations

## PMOS circuits (Reverse-polarity and power-switch MOSFETs: FDS6681Z)

Part: 2 x FDS6681Z (UMW, SO-8; pins 1-3 S, 4 G, 5-8 D)


[Link to datasheet](https://www.umw-ic.com/static/pdf/c9de4d8319fac7d64d48855b40b11e83.pdf)

### Requirements
- Full battery: 8.4 V. Empty: 6.6 V
- Worst-case current: 5.3 A (Pi at 3 A, both servos stalled, battery empty)
- Temperature rise: under 30 °C (80 °C chip, 50 °C air)

### Reverse-polarity protection
- Drain to BATT_FUSED, source to BATT_PROT
- Gate to GND through 100k
- Battery correct: gate is 6.6 to 8.4 V below source, so the MOSFET is on
- Battery reversed: the MOSFET stays off and its body diode blocks current

### Power switch
- Source to BATT_PROT, drain to VBAT
- 100k gate to source: keeps the MOSFET off when the switch is open or unplugged
- 10k gate to PWR_SW: lets the panel switch pull the gate low
- C1: 1 µF gate to source, keeps the MOSFET off when the battery is first connected
- C3: 100 nF gate to drain, slows the output rise to limit the current surge
  (about 30 A without it, about 4 A with it; simple simulation, check with a scope)
- Time constant: (100k || 10k) x 1.1 µF = 10 ms
- Panel switch current: 8.4 V / 110k = 0.08 mA
- 10k is fine here (the Pi switch needed 2.2k): the battery rail is higher,
  so VGS is still -6.0 V at an empty battery

| Battery | Gate voltage when on | VGS |
|---|---|---|
| 8.4 V | 0.76 V | -7.6 V |
| 6.6 V | 0.60 V | -6.0 V |

### Checks (each MOSFET)
- VDS: 8.4 V, rated 30 V. Pass
- VGS: 8.4 V worst case, rated ±20 V. Pass
- RDS(on): 8 mohm max at VGS = -4.5 V (conservative: gate gets at least -6 V)
- Heat: 5.3² x 0.008 = 0.22 W
- Temperature rise: 0.22 W x 85 °C/W (steady-state max) = 19 °C. Pass

### Why they face opposite ways
Each MOSFET has a body diode that conducts even when it is off.
First one blocks a reversed battery. Second one blocks power when switched off.

### Backup
- onsemi FDS6681Z: 6.5 mohm at -4.5 V, ±25 V, same footprint.
  UMW's version is a second source with slightly different specs: use the UMW datasheet.

### Rejected
- DMP3004SSS: unavailable
- DMP3007LSS: not in stock
- DMG3415U: gate limit is ±8 V, below the 8.4 V battery
- AO4407A: 0.47 W at 5.3 A, about 36 °C rise, above the 30 °C limit
- CPH6350: 82 mohm at -4.5 V, different package
- SI4485DY: 72 mohm at -4.5 V
- SI7619DN: 34 mohm at -4.5 V, leadless PowerPAK package
- Rule used: RDS(on) at -4.5 V of 10 mohm or less (battery path), 15 mohm or less (Pi switch).
  Always read RDS(on) at the gate voltage the circuit actually gives.

## Fuse: 7.5 A slow-blow mini blade
- Worst-case current: 5.3 A (with 2 x SG90 stalled)
- Rule: copper must carry at least twice the fuse rating (15 A)
- Voltage rating above 8.4 V (mini blade fuses are normally rated 32 V)

### Copper sizing (4-layer board, 1 oz copper)
- Positive path: one 9 mm zone per net on the top layer
  (BATT_RAW, BATT_FUSED, BATT_PROT, VBAT)
- Sized for 15 A at 20 °C rise; 15 A only flows during a fault, until the fuse blows
- Normal 5.3 A needs only 3.0 mm at 10 °C rise
- Keep XT30, fuse, both MOSFETs and the TVS close together near a board edge
- Ground return: wide pour at the XT30 negative pin, at least 15 vias (0.3 mm)
  to the inner ground layer

### Other parts in the path
- XT30 connector: about 15 A continuous
- Battery holder: rated 10 A or more
- Cells: must supply at least 5.3 A (check the discharge rating)

## Battery: 2 x Fenix batteries in series (ARB-L18-3000P – 18650 Battery, Rechargeable)
- 2S Li-ion: 8.4 V full, 7.4 V typical, 6.6 V cutoff
- Peak need is 5.3 A
- Holder: 2-cell series, rated 10 A or more, fits protected cells
- Cell protection does not replace the fuse, transistor or the 6.6 V cutoff

## 5 V converters: 2 x TPS56837 (TPS56837RPAR)
One for the Pi and logic (+5V), one for the servos (+5V_SERVO).
Separate rails so servo current spikes cannot crash the Pi.

| | Pi (+5V) | Servos (+5V_SERVO) |
|---|---|---|
| Output | 5.1 V | 5.0 V |
| Peak output current | 3.5 A | 1.3 A |
| Duty cycle needed (6.6 V in) | 81% | 80% |
| R top / R bottom | 75k / 10k (0.1%) | 73.2k / 10k (1%) |
| Lowest input that holds the output (full load) | 5.33 V | 5.15 V |
| Estimated temperature rise, TI 4-layer board | 13 °C | 2 °C |
| Estimated temperature rise, JEDEC board (no thermal vias) | 30 °C | 4 °C |

### Requirements
- Input 6.6 to 8.4 V; output current with 25% margin: 4.36 A (Pi rail)
- Temperature rise under 30 °C (80 °C chip, 50 °C air)

### Why TPS56837
- Rated 8 A, 4.5 to 28 V input
- Maximum duty cycle 98%: above about 62% duty it lowers its frequency to lengthen the on-time
- Holds 5.1 V down to 5.33 V in at full load, so there is margin below the 6.6 V firmware cutoff
- Same footprint and pinout as the TPS56637 it replaced

### Rejected
- TPS56637 (used until December 2026): maximum duty about 84-89%, so it can need about 6.3 V in at full load.
  Too little margin on a low battery, and larger +5V dips when the load jumps
- TPS56837HA: no output discharge, so +5V_SERVO could stay charged after the servos are switched off
- TPS564208: rated 4 A, below the 4.36 A needed
- TPS565208: maximum duty cycle 80%, below the 81% needed at 6.6 V

### Calculations
- Duty cycle = Vout / Vin / 0.95
- Switch heat = I² x [D x 20.4 mohm + (1 - D) x 9.5 mohm]
- Total heat = switch heat x 2 (rough allowance for switching losses and a warm chip)
- Temperature rise = total heat x 30 °C/W (TI 4-layer board) or 68.1 °C/W (JEDEC board)

### Inductor: Codaca CSBA0650-3R3M (both converters)
- 3.3 µH, Isat 10.7 A, rated 9 A, DCR 9.8 mohm max, 7.0 x 6.9 x 4.7 mm
- Ripple at 8.4 V in: 1.21 A (35% on the Pi rail); normal peak 4.07 A
- Peak at current limit: 8.5 A valley + 1.21 A ripple = 9.7 A, below 10.7 A
- Heat: about 0.12 W
- Backup: CSBX0650-3R3M (Isat 15.3 A, same size)
<br>

[Link to datasheet](https://www.codaca.com/Private/Pdf/CSBA0650.pdf)

### Capacitors (each converter)
- Output: 3 x Murata GRM31CZ71C226M (22 µF, 16 V, X7R, 1206)
  - 15.4 µF each at 5.1 V; with temperature (x0.85) and tolerance (x0.8): 10.5 µF
  - Total 31.4 µF effective, 55 µF highest; datasheet range 1 to 10 x 22 µF
  - +5V rail total with the Pi switch on: 68.5 µF highest
    (C9-C11 55.4 µF + C12 3.8 µF + C30 9.2 µF), below the 220 µF limit
  - Leaves about 150 µF for the Pi's own input capacitance, which is not included.
    To test: scope +5V and +5V_PI while the Pi switches on
  - Output ripple: about 10 mV
- Input: 3 x Murata GRM31CR71E106KA (10 µF, 25 V, X7R, 1206), plus 0.1 µF beside VIN
  - 5.6 µF each at 8.4 V; with temperature (x0.85) and tolerance (x0.9): 4.3 µF
  - Total 12.9 µF effective; datasheet minimum 10 µF
  - Input ripple: 134 mV (Pi), 50 mV (servo); RMS current 1.73 A (Pi), shared by 3
- Boot: 0.1 µF, X7R, 10 V or more, BOOT to SW
- Soft-start: 22 nF from SS to GND (C40 Pi, C42 servo): 22 nF x 0.6 V / 6 µA = 2.2 ms.
  Also lets the TPS56837HRPAR be fitted instead, which must have this capacitor
- Feedforward: 150 pF + 0 ohm across R top (C39/R55 Pi, C41/R57 servo)
  - C39, C41: KEMET C0603C151J5GACTU (150 pF, 50 V, C0G, ±5%, 0603)
  - R55, R57: Yageo RC0805JR-070RL (0 ohm jumper, 0805)
  - The datasheet gives only the value (100 to 200 pF, 150 pF typical). C0G chosen because
    its value stays stable with voltage and temperature
- Feedback: 75k (Pi) or 73.2k (servo) over 10k, 1%

### Pin choices
| Pin | Pi converter | Servo converter |
|---|---|---|
| EN | 39k from VBAT / 8.87k to GND (UVLO) | ACTUATOR_ENABLE (GPIO 1), 100k to GND |
| MODE | 10k 1% to GND (500 kHz, lower current limit) | 10k 1% to GND (500 kHz, lower current limit) |
| SS | 22 nF to GND | 22 nF to GND |

- Eco-mode: better efficiency at light load. The Pi is off most of the run,
  and the servos are mostly idle. This is fixed in the TPS56837 and is not set by the MODE pin.
- MODE: do not use 30.1k. Its current limit reaches 11.1 A, which could saturate the inductor.

### Pi converter UVLO (EN divider)
- 39k (VBAT to EN) / 8.87k (EN to GND), 1%
- Starts at 6.33 V, stops at 5.62 V (typical)
- Across chip tolerance: starts as high as 6.76 V, stops as low as 5.24 V
- EN at 8.4 V: 1.59 V, below the 5.5 V limit
- Backup only: the firmware cutoff at 6.6 V is the main protection

### Details
- EN must stay below 5.5 V: never connect it to VBAT
- Servo converter EN to ACTUATOR_ENABLE with 100k to GND,
  so servos are off during boot and when motors are disabled

### Known risks
- Pi converter: up to 30 °C rise against a 30 °C limit without good copper. Estimate is conservative
  (hottest air, full 3 A, heat doubled), but give the chip large copper
  areas with many vias, and measure its temperature under full load.
- Battery sag: at full peak load the robot resets at a resting battery voltage of about 6.6 V,
  assuming 0.16 ohm of battery and wiring resistance. Measure this on the first board.
<br>

[Link to datasheet](https://www.ti.com/lit/ds/symlink/tps56837.pdf)

## 3.3 V converter: TLV62569DBV
Powers the ESP32, sensors, encoders and LEDs from the +5V rail (not directly from the battery).

| | Value | Limit | Result |
|---|---|---|---|
| Input voltage | 5.1 V | 2.5 to 5.5 V | Pass |
| Peak output current with 25% margin | 0.68 A (0.54 A x 1.25) | 2 A | Pass |
| Duty cycle needed | 68% | 100% | Pass |
| Output ripple | 5.9 mV | 50 mV | Pass |
| Input ripple | 29 mV | 50 mV | Pass |
| Temperature rise at peak (0.54 A) | 20 °C | 30 °C | Pass |
| Temperature rise at typical (0.13 A) | 5 °C | 30 °C | Pass |

### Output voltage
- R12 (top) 453k, R13 (bottom) 100k, both 1%: 0.6 x (1 + 453 / 100) = 3.32 V
- 3.20 to 3.44 V across chip and resistor tolerance
- 450k is the exact calculated value for 3.3 V but is not a standard value
- C14 6.8 pF across R12: feedforward capacitor recommended in the datasheet
- EN connects directly to +5V, so the converter is on whenever the 5 V rail is up
- The datasheet's R3 (499k) is not needed: it is for the PG pin, which the DBV package does not have

### Inductor: Bourns SRP4020T-2R2M (L2)
- 2.2 µH, Isat 8.5 A, rated 5.8 A, DCR 37.9 mohm max, 4.45 x 4.06 x 2.0 mm, shielded
- Ripple: 3.32 x (1 - 3.32 / 5.1) / (2.2 µH x 1.5 MHz) = 0.35 A
- Normal peak: 0.54 + 0.35 / 2 = 0.72 A
- Isat must be above the chip's 3 A current limit. This is a peak limit, so ripple is not
  added (the TPS56837 limit is a valley limit, so ripple is added there)
- Datasheet inductor (Coilcraft XAL4020-222ME) was not available
- Rejected: SRP4020TA-2R2M (note the extra "A"), out of stock at DigiKey

### Capacitors
- Output (C13): Murata GRM21BR71A106MA73 (10 µF, 10 V, X7R, 0805)
  - 7.28 µF at 3.3 V; with temperature (x0.85) and tolerance (x0.8): 4.95 µF
- Input (C12): Murata GRM21BR71A475KE51 (4.7 µF, 10 V, X7R, 0805)
  - 3.48 µF at 5.1 V; with temperature (x0.85) and tolerance (x0.9): 2.67 µF
- Datasheet recommends 10 to 47 µF rated output and 4.7 µF rated input

### Heat
- Efficiency: 94.5%, read from the datasheet graph (5 V in, 3.3 V out)
- Power lost = Vout x I x (1 / efficiency - 1) = 0.105 W peak, 0.025 W typical
- Temperature rise = power lost x 188.2 °C/W
- The graph is for 25 °C air, so losses will be slightly higher in 50 °C air
<br>

[Link to datasheet](https://www.ti.com/lit/ds/symlink/tlv62569.pdf)

## ACTUATOR_ENABLE (GPIO 1)
- Renamed from MOTOR_ENABLE
- Wakes the DRV8833 and turns on the servo converter together
- One pin turns off everything that moves: countdown, faults, edge detected, low battery
- 100k pull-downs keep both off while the ESP32 boots
- Enabling does not move anything: motors need PWM, servos need a signal
- Works the same with no servos plugged in

## Servos: 2 x SG90 (firmware added last)
- All servo parts are fitted on the first build. Servos stay unplugged until the firmware is ready;
  the board works without them
- Signals on GPIO 16 and 18, through a 74AHCT2G125 powered from +5V_SERVO
- 100k from SERVO1_PWM and SERVO2_PWM to GND, on the buffer inputs. ACTUATOR_ENABLE also powers
  the buffer, so without them its inputs would float until the servo firmware drives the pins
- C36: 10 µF capacitor at the headers. A large bulk capacitor could exceed the converter's 220 µF limit
- Current (estimate): 0.01 A holding, 0.2 A moving, 0.65 A stalled each
- Plug servos in only with the robot switched off

## Motors: run from VBAT with PWM
- Maximum duty = 6 V / measured battery voltage (71% full, 91% empty)
- Keeps the N20s at their 6 V rating and gives the same top speed at any charge
<br>

[Link to motors](https://ca.robotshop.com/products/e-s-motor-6v-1501-micro-metal-gearmotor-w-encoder-cable-100rpm?qd=v1.l_Jc5EuL7eKuBu26hKT-eA.ca-en.1798491743.60.fa7d8e359ef6e43f.FjEYQCtW6fQd5BLa3z3vuQsshRs_KNVFPa45d70grs4~a1.53.product.f78e45a9-5b06-4f3d-94b7-a712b5d69f3e.search.cI0y44PzXPMgYuyOfDNxvg)

## Battery sense divider: 100k / 47k, 100 nF
- Needs: 8.4 V scaled below the 3.1 V ADC limit
- Result: 2.69 V at full battery, reads up to 9.7 V
- Filter: 32k x 100 nF = 3.2 ms, blocks motor noise
- Rejected: 100k / 56k, because it leaves only 3% headroom

## Pi power switch: FDS6681Z + BSS138
- Turns the Pi off after mapping; ESP32 and sensors stay on +5V
- FDS6681Z (same part as the battery MOSFETs): source +5V, drain +5V_PI
- Gate: 100k gate to source (keeps the Pi off by default),
  C28 1 µF gate to source, C29 100 nF gate to drain (soft start), 2.2k gate to BSS138 drain
- BSS138: source GND, gate PI_EN (GPIO 15) with 100k to GND
- Shutdown: ESP32 asks over UART, waits for PI_HALTED, sets GPIO 43 to input,
  then turns off PI_EN

### Checks
| | Value | Limit | Result |
|---|---|---|---|
| VDS | 5.1 V | 30 V (5.9x margin) | Pass |
| VGS at 5.1 V rail | -4.99 V | ±20 V max | Pass |
| VGS at 4.75 V rail (worst case) | -4.65 V | 4.5 V for RDS(on) spec | Fully on |
| Heat at 3 A | 3² x 0.008 = 0.072 W | | |
| Temperature rise | 0.072 x 85 = 6 °C | 30 °C | Pass |
| Voltage drop at 3 A | 0.024 V | | Pi gets 5.08 V |
| Soft start | (100k parallel 2.2k) x 1.1 µF = 2.4 ms | | |
| Turn-off | 100k x 1.1 µF = 110 ms | | Fine: Pi already halted |

### Gate resistor choice
- Gate voltage is set by the divider: VGS = rail x 100k / (100k + series)
- 10k series rejected: only 4.32 V at a 4.75 V rail, below the 4.5 V RDS(on) spec
- 4.7k passes by only 0.04 V; 2.2k chosen for margin (4.65 V)
- C29 (gate to drain) sets how fast +5V_PI rises, so the surge does not pull down the +5V rail
- The datasheet's few-ohm "gate resistance" is inside the MOSFET; ignored here

### Force Pi On jumper (J4)
- Connects the BSS138 drain to GND, so the Pi stays on whatever the ESP32 does
- An ESP32 reset releases PI_EN, which would otherwise cut the Pi's power without a shutdown
- Development: fit the jumper before switching the robot on
- Normal runs: remove it (with the robot off) so the ESP32 can turn the Pi off after mapping

### Level shifter: BSS138
- ESP32 output high is only guaranteed to 2.64 V (0.8 x 3.3 V)
- BSS138 VGS(th) max about 1.5 V: 1.1 V margin. Pass
- Peak current at turn-on: 5.1 V / 2.2k = 2.3 mA
- VDS when off: 5.1 V
- 2N7002 rejected: VGS(th) max 3 V is above the 2.64 V minimum output high

## Pi power output
- USB-C socket J5 "PI 5V OUT", power only: VBUS = +5V_PI, GND and shield to GND
- R35 and R36: 10k 1% from CC1 and CC2 to +5V_PI, one resistor for each pin
  because the plug can go in either way up
- C30: Murata GRM31CR71E106KA (10 µF, 25 V, X7R, 1206) from VBUS to GND, close to the socket
  - Same part as the converter input capacitors
  - 8.37 µF at 5.1 V (SimSurfing); with temperature (x0.85) and tolerance (x0.9): 6.4 µF
  - 10 µF instead of 22 µF leaves more of the +5V converter's 220 µF limit for the Pi's own capacitors
- Pull-ups because this port is the source. 10k advertises 3 A (22k is 1.5 A, 56k is default USB power)
- CC voltage with the Pi's 5.1k to GND: 5.1 x 5.1 / (10 + 5.1) = 1.72 V, inside the 0.85-2.45 V range for 3 A
- Cable, connectors and copper: 0.11 ohm total at most, to keep 4.75 V at the Pi at 3 A
  ((5.076 - 4.75) / 3). Use a short, thick cable
- Wide copper on +5V -> switch -> +5V_PI -> VBUS (3 A)
- 3 A USB-C cable to the Pi's USB-C power port
- The fan heatsink uses the header 5V and GND, so the Pi is powered through USB-C
- Always live while the Pi switch is on: label it so a laptop is never plugged in

## Pi data link
- Moved from USB (CP2102N) to Pi UART5 on header pins 32 (GPIO 12 TX) and 33 (GPIO 13 RX).
  Pin 8 (GPIO 14, main UART TX) is used by the fan.
- J3 "Pi Data" (1x4, 2.54 mm, jumper wires to the Pi):
  1 Pi TX (Pi pin 32) -> R27 10k -> PI_TX -> U0RXD (ESP32 pin 36); R31 100k pull-up PI_TX to +3.3V
  2 Pi RX (Pi pin 33) <- R29 10k <- PI_RX <- U0TXD (ESP32 pin 37)
  3 GND (Pi pin 34)
  4 PI_HALTED_CONN (Pi pin 37, GPIO 26) -> 1k -> PI_HALTED -> IO9; 100k pull-down PI_HALTED to GND
- Net names are from the Pi's point of view: PI_TX = Pi transmits (to the ESP32 RX)
- Series resistors sit next to J3 in the layout

### Series resistors: 10k
- Purpose: limit current into the Pi's internal protection diodes when the Pi is off
  and the ESP32 is still driving its pin (back-powering)
- Back-power current = (3.3 - 0.6) / 10k = 0.27 mA (1k would give 2.7 mA)
- RC = 10k x 10 pF = 100 ns, well under 10% of the 8.7 µs bit time at 115200 baud

### Pull-up on PI_TX (ESP32 RX)
- External 100k to +3.3V on the ESP32 side of R27, so RX is not left floating
  when the Pi is unplugged
- It does not hold RX high while the Pi is connected but unpowered: the Pi's protection diode
  clamps the line, leaving RX at about 0.85 V (0.6 + 2.7 x 10 / 110). This is not a valid high or low,
  so the firmware must turn off UART receive before PI_EN goes low and keep it off until the Pi is on
  (a low idle line looks like a serial start bit)
- Low level when the Pi sends 0: 3.3 x 10k / 110k = 0.3 V (ESP32 reads low below about 0.8 V)
- Back-power through it: 2.7 V / 110k = 25 µA
- Internal pull-up not used

### PI_HALTED
- 1k series + 100k pull-down: reads low while the Pi is off or unplugged
- No pull-up: it would feed 3.3 V into the unpowered Pi
- Pi drives GPIO 26 high once shutdown is complete
- The ESP32 only acts on PI_HALTED after asking the Pi to shut down

### Pi setup
- /boot/firmware/config.txt: dtoverlay=uart5 and dtoverlay=gpio-poweroff,gpiopin=26
  (check pins with `dtoverlay -h uart5`)
- GPIO 43/44 is also the ESP32 boot UART: the Pi will see boot messages on reset and should ignore them

## Programming and debug
- CP2102N, its USB connector, ESD chip and support parts removed
- Auto-program transistors removed: the ESP32-S3's built-in USB (GPIO 19/20)
  handles automatic download mode
- BOOT (GPIO 0, 10k pull-up) and RESET (EN, 10k + 1 µF) buttons kept for manual recovery
- USB ports on the board: 2 (Pi 5V out, ESP32 debug)

### Debug USB port
- USB-C socket for programming from a laptop
- D+ to GPIO 20 and D- to GPIO 19. Both D+ pins are joined, and both D- pins are joined
- 5.1k resistor from CC2 and CC1 to GND. Pull-downs because this port is the sink
- TPD2E2U06DCK ESD protection on D+ and D-, close to the socket
- R21 (D-) and R22 (D+): 22 ohm in series, close to the ESP32 (Espressif recommendation)
- VBUS is not connected. This stops the board pushing 5 V into the laptop, and stops the laptop
  trying to power the whole +5V rail
- The robot must be switched on from its battery while programming
- SBU1 and SBU2 not connected

## Status LED data (panel board)
- 100k from STATUS_DATA_IN_CONN to GND, at the 74AHCT1G125 input, so the LED does not get
  random data while the ESP32 boots or the cable is unplugged

## Table-edge sensors: 2 x Adafruit 4007 (RCWL-1601)
- Ultrasonic, facing straight down, one ahead of each front wheel
- On the table: short echo. Past the edge: long echo or none, so the robot stops
- Must work on dark and glossy tables. Sound is not affected by colour or gloss
- Glass tables are not a requirement

### Specifications
- Supply: 3.0 to 5.5 V
- Current: 2.2 mA each (datasheet does not say typical or peak)
- Range: 2 to 450 cm. Adafruit recommends 10 to 250 cm for best results

### Connections
| Pin | Signal | Left (J10) | Right (J11) |
|---|---|---|---|
| 1 | VCC, filtered 3.3 V | R49, C37 | R50, C38 |
| 2 | TRIG | GPIO 6 | GPIO 4 |
| 3 | ECHO | GPIO 7 | GPIO 5 |
| 4 | GND | GND | GND |

- Powered from 3.3 V, not 5 V: ECHO follows VCC, and 5 V could damage the ESP32
- 100 ohm in series with each signal, and ESD protection (U11 left, U12 right) at the connectors

### Supply filter: 10 ohm + 100 µF each
- Keeps supply noise out of the sensor. Cutoff: 1 / (2 x pi x 10 x 100 µF) = 160 Hz
- Drop: 2.2 mA x 10 ohm = 0.02 V
- Lowest sensor voltage: 3.20 - 0.02 = 3.18 V, above the 3.0 V minimum
- 100 ohm (the MaxSonar value) rejected: 3.20 - 0.22 = 2.98 V, below the minimum

### Firmware
- Trigger: 10 µs pulse, left and right in turn to avoid cross-talk
- Distance in cm = echo time in µs / 58
- Missing or unusually short echo: treat as a fault and stop

### To test later (breadboard, before layout)
- Mounting height, and whether readings are reliable below 10 cm
- Edge detection on the shiniest and darkest tables
- Echo time that counts as a cliff
- Time between triggers
- Distance needed between the sensors and wheels to stop in time
- Peak current

### Rejected
- MaxSonar-EZ: 6 inch minimum range, and needs at least 7 inches clear to calibrate
- SparkFun 24049 (HC-SR04): 3.3 V minimum supply, but the rail can be 3.20 V
- RCWL-1005: 25 cm minimum range
- TDK ICU-10201: 10 cm minimum range
- VL53L4CD (time-of-flight): dark or glossy tables may give invalid readings.
  Backup choice if the ultrasonic sensors fail the tests

[Product page](https://www.adafruit.com/product/4007)