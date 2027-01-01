# ESP32 Based Stepper Controller Board

A 2-layer board (95 x 40 mm) that holds an ESP32 DevKit V1 and two A4988 stepper drivers. It currently runs on my self-balancing robot.

I first tried building this on a zero board. There were too many wires, so I designed a PCB in EasyEDA. The idea was to make it closer to plug and play, so I don't have to solder wires every time.

![2D layout](layout/2D_layout.png)

## What is on the board

- Two A4988 drivers
- Two JST connectors for the stepper motors
- Mini360 buck converter that makes 3.3 V from the 12 V input
- Battery voltage measurement through a 1:4 resistor divider
- Four LEDs for battery level and status
- I2C header (SCL, SDA, 3.3 V, GND)

## Pin connections

| Function | ESP32 GPIO |
|---|---|
| Stepper 1 STEP, DIR | 32, 33 |
| Stepper 1 MS1, MS2, MS3 | 16, 17, 18 |
| Stepper 2 STEP, DIR | 25, 26 |
| Stepper 2 MS1, MS2, MS3 | 19, 4, 13 |
| I2C SDA, SCL | 21, 22 |
| Battery voltage | 34 |
| LEDs 1 to 4 | 27, 14, 23, 2 |

## Parts

| Part | Qty |
|---|---|
| ESP32 DevKit V1 | 1 |
| A4988 stepper driver | 2 |
| Mini360 buck converter | 1 |
| 10 kΩ resistor | 4 |
| 1 kΩ resistor | 4 |
| LED (any colour) | 4 |
| 0.1 µF ceramic capacitor | 5 |
| 220 µF electrolytic capacitor | 2 |
| Screw terminal | 1 |
| JST connector (stepper motors) | 2 |

## How it went

- Designed on 27 Sep 2026 and ordered from Lion Circuits on 28 Sep.
- The fab flagged manufacturing (DFM) issues. It took 7 rounds of fixes to clearances, vias, holes and silkscreen.
- The board arrived on 8 Oct. I soldered it and tested both steppers, the LEDs, and the battery reading against a meter.

## Known problem

The A4988 footprint is wrong in this version: the pins are spaced 2.74 mm apart instead of 2.54 mm, the two rows are 13.5 mm apart instead of 12.7 mm, and the 0.65 mm holes are too small for header pins. I connected the drivers with cut resistor legs. If you use these Gerbers, fix the footprint first.

## Files

| Folder | Contents |
|---|---|
| `schematic/` | Schematic (PDF) |
| `layout/` | 2D layout and top/bottom layers |
| `gerber/` | Gerber files (zip) |

## Credits

The schematic and layout are mine. Footprints are from EasyEDA's open-source libraries. The ESP32, drivers and buck converter are bought modules. I used AI only to cross-check schematic connections.
