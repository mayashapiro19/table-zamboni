## PMOS circuits (Reverse-polarity and power-switch MOSFETs: AO4407A)

### Requirements
- Full battery: 8.4 V. Empty: 6.6 V
- Worst-case current: 4.15 A
- Temperature rise: under 30 °C (80 °C chip, 50 °C air)

### Reverse-polarity protection
- Drain to BATT_FUSED, source to BATT_PROT
- Gate to GND through 100k
- Battery correct: gate is 6.6 to 8.4 V below source, so transistor is on
- Battery reversed: transistor stays off and its body diode blocks current

### Power switch
- Source to BATT_PROT, drain to VBAT
- 100k gate to source: keeps transistor off when the switch is open or unplugged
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
- VGS: 8.4 V worst case, rated ±25 V. Pass
- Heat: 4.15² x 0.017 ohm = 0.29 W
- Temperature rise: 0.29 W x 60 °C/W = 18 °C. Pass

### Why they face opposite ways
Each MOSFET has a body diode that conducts even when it is off.
Q8 blocks a reversed battery. Q9 blocks power when switched off.

### Rejected
- DMG3415U: gate limit is ±8 V, and it would run about 102 °C hotter than the air

### To confirm
- [ ] Symbol pins match SO-8: 1-3 source, 4 gate, 5-8 drain

[Link to datasheet](https://www.aosmd.com/res/datasheets/AO4407A.pdf)


## Fuse
- Needs: Tolerate current of 4.15 A and blow for current of 8 A
- Choose: 5 A mini blade fuse with a PCB-mount holder. Voltage rating must be above 8.4 V (these are normally rated at 32 V).


## Battery sense divider: 100k / 47k, 100 nF
- Needs: 8.4 V scaled below the 3.1 V ADC limit
- Result: 2.69 V at full battery, reads up to 9.7 V
- Filter: 32k x 100 nF = 3.2 ms, blocks motor noise
- Rejected: 100k / 56k, because it leaves only 3% headroom