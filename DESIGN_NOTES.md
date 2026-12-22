## PMOS circuits (Reverse-polarity and power-switch MOSFETs: DMP3004SSS)

Part: 2 x DMP3004SSS (Diodes Inc., SO-8)
[Link to datasheet](https://www.mouser.com/datasheet/2/115/DMP3004SSS-1387537.pdf)

### Requirements
- Full battery: 8.4 V. Empty: 6.6 V
- Worst-case current: 5.3 A (Pi at 3 A, both servos stalled, battery empty)
- Temperature rise: under 30 °C (80 °C chip, 50 °C air)

### Reverse-polarity protection
- Drain to BATT_FUSED, source to BATT_PROT
- Gate to GND through 100k
- Battery correct: gate is 6.6 to 8.4 V below source, so Q2 is on
- Battery reversed: Q2 stays off and its body diode blocks current

### Power switch
- Source to BATT_PROT, drain to VBAT
- 100k gate to source: keeps Q3 off when the switch is open or unplugged
- 10k gate to PWR_SW: lets the panel switch pull the gate low
- 100 nF gate to source: slows turn-on to limit the current surge
- Time constant: (100k || 10k) x 100 nF = 0.9 ms
- Panel switch current: 8.4 V / 110k = 0.08 mA

| Battery | Gate voltage when on | VGS |
|---|---|---|
| 8.4 V | 0.76 V | -7.6 V |
| 6.6 V | 0.60 V | -6.0 V |

### Checks (each MOSFET)
- VDS: 8.4 V, rated 30 V. Pass
- VGS: 8.4 V worst case, rated ±20 V. Pass
- RDS(on): 6.5 mohm max at VGS = -4.5 V (conservative: gate gets at least -6 V)
- Temperature rise: 0.18 W x 78 °C/W = 18.7 °C. 

### Why they face opposite ways
Each MOSFET has a body diode that conducts even when it is off.
First one blocks a reversed battery. Second one blocks power when switched off.

### Rejected
- DMG3415U: gate limit is ±8 V, below the 8.4 V battery
- AO4407A: 0.48 W at 5.3 A, about 29 °C rise, too close to the 30 °C limit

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

## Battery: 2 x Fenix batteries in series
- 2S Li-ion: 8.4 V full, 7.4 V typical, 6.6 V cutoff
- Peak need is 5.3 A
- Holder: 2-cell series, rated 10 A or more, fits protected cells
- Cell protection does not replace the fuse, transistor or the 6.6 V cutoff
[Link to website](https://www.canadianoutdoorequipment.com/fenix-3400-mah-rechargeable-18650-li-ion-battery.html)


## 5 V converters: 2 x TPS56637
One for the Pi and logic (+5V), one for the servos (+5V_SERVO).
Separate rails so servo current spikes cannot crash the Pi.

| | Pi (+5V) | Servos (+5V_SERVO) |
|---|---|---|
| Output | 5.1 V | 5.0 V |
| Peak output current | 3.5 A | 1.3 A |
| Duty cycle needed (6.6 V in) | 81% | 80% |
| R top / R bottom | 75k / 10k (1%) | 73.2k / 10k (1%) |
| Estimated temperature rise | 28 °C | 2 °C |

### Requirements
- Input 6.6 to 8.4 V; output current with 25% margin: 4.36 A (Pi rail)
- Temperature rise under 30 °C (80 °C chip, 50 °C air)

### Why TPS56637
- Rated 6 A, 4.5 to 28 V input
- Maximum duty cycle about 85%: 1 - (300 ns min off-time x 500 kHz)

### Rejected
- TPS564208: rated 4 A, below the 4.36 A needed
- TPS565208: maximum duty cycle 80%, below the 81% needed at 6.6 V

### Calculations
- Duty cycle = Vout / Vin / 0.95
- Switch heat = I² x [D x 26 mohm + (1 - D) x 12 mohm]
- Total heat = switch heat x 2 (rough allowance for switching losses and a warm chip)
- Temperature rise = total heat x 49.1 °C/W

### Known risks
- Pi converter: 28 °C rise against a 30 °C limit. Estimate is conservative
  (hottest air, full 3 A, heat doubled), but give the chip large copper
  areas with many vias, and measure its temperature under full load.
- Duty cycle: 81% needed against about 85% available. Do not run the
  battery below 6.6 V.

### Details
- EN must stay below 5.5 V: never connect it to VBAT
- Servo converter EN to MOTOR_ENABLE with 100k to GND,
  so servos are off during boot and when motors are disabled

[Datasheet](https://www.ti.com/lit/ds/symlink/tps56637.pdf)

## Servos: 2 x SG90
- Signals on GPIO 16 and 17, through a 74AHCT2G125 powered from +5V
- 470 µF bulk capacitor at the headers
- Current (estimate): 0.01 A holding, 0.2 A moving, 0.65 A stalled each

## Motors: run from VBAT with PWM
- Maximum duty = 6 V / measured battery voltage (71% full, 91% empty)
- Keeps the N20s at their 6 V rating and gives the same top speed at any charge

## Battery sense divider: 100k / 47k, 100 nF
- Needs: 8.4 V scaled below the 3.1 V ADC limit
- Result: 2.69 V at full battery, reads up to 9.7 V
- Filter: 32k x 100 nF = 3.2 ms, blocks motor noise
- Rejected: 100k / 56k, because it leaves only 3% headroom
