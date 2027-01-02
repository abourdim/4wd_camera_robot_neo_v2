# NEO v2: design of the main board

Two 18650 cells in series (6.0 to 8.4 V, "2S"), charged **outside** the robot, 6 V motors, a real 5 V supply for the lights and
the servos, and the eyes on a plug-in riser. v2 is a project of its own, made from [board v1](https://github.com/abourdim/4wd_camera_robot_neo), which is not changed.

![The main board in 3D, seen from behind, with an external antenna](png/neo_v2_main_board_3d.png)

What is done and what is left: [README](../README.md#status). The study that led here:
[two-cell battery study](https://github.com/abourdim/4wd_camera_robot_neo/blob/master/docs/design/battery_2cell_study.md) (7 December 2026, in the v1 repository).

## 1. What changes from v1

| | v1 | v2 |
|---|---|---|
| Battery | one 18650, 3.0 to 4.2 V | two 18650 in series, 6.0 to 8.4 V |
| Charging | on the board, by USB-C | outside, in a 2-slot charger |
| Motors | N20, 3 V | N20, **6 V, 300 rpm** |
| Motor drivers | L9110S-MS on the cell | same part, on the battery rail (up to 8.4 V) |
| NeoPixels, servos | on the cell, 3.0 to 4.2 V | **5 V rail** |
| ESP32-CAM | 3.3 V from the board | 5 V on its pin 8, it makes its own 3.3 V |
| Logic and sensors | 3.3 V from the cell | 3.3 V from the 5 V rail |
| USB-C | two ports: charge, data | one port, programming only |
| Eyes | 2 OLEDs plugged into the board | on a riser: two eyes, or one OLED |
| Camera | on the ESP32-CAM | on top of the riser, with a long ribbon |
| Distance sensor | on the nose | on the nose **or** on the riser |
| Knobs | none | two potentiometers, behind the cells |
| Wi-Fi antenna | the printed one of the ESP32-CAM | the same, or an [external one](#external-antenna) in its own hole |
| Board | v1 outline, 134.9 × 157.8 mm | [new chassis](#6-layout), 134.9 × **167.8 mm** |

## 2. The boards

| Board | Folder | What it is |
|---|---|---|
| Main board | `kicad/`, project `4wd_camera_robot_neo_v2` | chassis, power, drivers, sensors, sockets for a riser |
| Two-eye riser | `kicad/risers/eyes_riser/` | 2 OLEDs, their I²C switch, camera, VL53L0X as an option |
| One-OLED riser | `kicad/risers/one_oled_riser/` | 1 OLED, VL53L0X, camera; no chip |
| Two-eye riser, light | `kicad/risers/eyes_riser_light/` | the same on a frame: board 1.6 g instead of 9.3 g |
| One-OLED riser, light | `kicad/risers/one_oled_riser_light/` | the same on a frame: board 1.2 g instead of 6.1 g |
| Eyes only, light | `kicad/risers/eyes_only_light/` | 2 OLEDs and their switch, board 0.8 g. Camera on the ESP32-CAM, sensor on the nose |

All risers plug into the same three sockets. A single OLED can also go straight into the middle socket, with a 90° header on it.
**Which riser to choose, dimensions, weights, soldering: [risers](risers.md).**

The schematics of the five risers are pages 2 to 6 of the main project. They are excluded from the main board and from its
parts list.

## 3. Rules of this design

These come from the design review of 30 December 2026 to 1 January 2027:

- Parts come from the workshop stock first. Exception: the SMD fuse F1, chosen on LCSC.
- **Everything is on top.** Only exception: the 4 centre NeoPixels, below, as on v1.
- **The NeoPixels do not move** on their round corners: their places are read from the v1 board file. On the new chassis these corners
  stand 5 mm further out.
- **No parts under the ESP32-CAM.** The module may move forward (it stands 13 mm closer to the nose than on v1).
- **The NeoPixel chain takes the shortest way**: front right, front left, rear left, rear right. The order is not the one of v1; the firmware knows it, and [build](build.md#step-4-lights) lists it.
- The eyes stand **behind** the ESP32-CAM. The IMU is on the centre line, behind the eyes, not between them, and it **stands upright**.
- **The I²C chips stand near each other**, beside the I²C pins of the ESP32-CAM.
- **Parts with the same function stand together**, in straight rows and columns, inside a white frame with their name.
- **All chips lie the same way: pin 1 at the top right**, seen from above with the nose up. The switch chip on the two-eye risers too, seen from its own side.
- The board has a hole to fix an [external antenna](#external-antenna).
- The eyes are on a riser with a simple 4-pin I²C connector. The chip that drives two OLEDs is on the riser.
- The two potentiometers are **centred**: side by side on the centre line, behind the cells.
- The outline is the new chassis of 31 December 2026, [`chassis.svg`](../chassis.svg), 10 mm longer than v1.

## 4. Power

![Power diagram](png/neo_v2_power_blocks.png)

Schematic: [power](png/neo_v2_schematic_1_power.png) · [other changes](png/neo_v2_schematic_2_other_changes.png) ·
[full PDF](../kicad/outputs/4wd_camera_robot_neo_v2_schematic.pdf)

### From the cells to the motors

| Block | Parts | What it does |
|---|---|---|
| Cells | BT1, BT2 (or BT3, or J1, or J3) | two single holders in series, or [one double holder with wires](#the-double-holder) on the same place. For an external 2S pack **instead of** the cells: J1 (JST-PH) or J3 (screw terminal) |
| Fuse | F1, 5 A fast, SMD, soldered on the board (Littelfuse 0451005.MRL) | against a short circuit. A new fuse must be soldered |
| Reverse block | Q2 + Q8 (AO3401A), Q9, R56, R57 | cells upside down: nothing happens, even with USB plugged in and POWER pressed |
| Switch | Q1 + Q7 (AO3401A), R16, C56 | on / off with a soft start of about 10 ms |
| On / off logic | SW2, SW3, D3, D4, Q3, R10, R11, R19 | press POWER (SW2) = on; the firmware holds `PWR_HOLD`; letting go = off. Or the optional [slide switch](#button-and-slide-switch) SW3: ON = always on |
| Battery rail `VSYS` | C68, C69 (220 µF 16 V) | 4 motor drivers and the 5 V converter |
| Reserve on the rear ears, **not fitted** | left C13 (4700 µF) or C16 (10000 µF), right C14 (4700 µF) or C15 (10000 µF) | places for large capacitors on `VSYS`, [see below](#large-capacitors-on-the-rear-ears) |

### Large capacitors on the rear ears

As on v1, each rear ear has two capacitor places on top of each other: fit **one, not both**. They stand crosswise, so each has its own two
holes and its own `+`. All four stay **empty** for now:

- **The switch-on is too fast for them.** Two times 4700 µF at 8.4 V take 0.35 J, four times more than on v1 (4.2 V). By estimate the current
  can reach 30 A or more for some milliseconds, near or above what Q1 and Q7 can take (27 A, short pulse). The soft start (R16, C56) was made for the
  440 µF of C68 and C69. It must become much slower first, and be measured.
- **No metal screw in the hole of an ear.** The `+` pads are 2.5 mm from its centre and carry the battery voltage: a screw head would touch them.

**J1** is the battery connector of v1, with the same polarity: pin 1 = plus. JST-PH is made for 2 A: enough for normal driving. For long, hard
driving take the cells or J3.

Two transistors side by side share the current: at 4 A each one heats 0.24 W instead of 0.96 W for a single one. The
gates of both pairs are driven together, so "off" isolates the cells in both directions, even with USB plugged in. Q9 lets the
button and the firmware reach these gates only when the cells are the right way round.

### The two regulators: 5 V and 3.3 V

| | 5 V | 3.3 V |
|---|---|---|
| Chip | **U15, [TPS565208](https://www.ti.com/lit/ds/symlink/tps565208.pdf)** | **U6, [AP2112K-3.3](https://www.diodes.com/part/view/AP2112)** |
| LCSC number | C2650336 (5 bought, for Quad2S and Hexa2S too) | C51118 (50 bought) |
| Kind | switching converter with a coil (L1, 4.7 µH): little heat | linear regulator (LDO): simple, no coil |
| Takes its power from | `VSYS`, 6.0 to 8.4 V (the chip allows 4.5 to 17 V) | the 5 V rail (the chip allows 2.5 to 6 V) |
| Gives | **5.03 V**, up to 5 A | **3.3 V** ± 1.5 %, up to 0.6 A |
| Feeds | 24 NeoPixels, servos, ESP32-CAM, U6, LED buffer U16, header J5 | I²C chips, sensors, OLEDs, USB serial chip, knobs |
| Frame on the board | `5V CONVERTER`, behind cell 2. Green LED D33 = it works | `3.3V`, just behind the ESP32-CAM |

- R53 and R54 set the 5 V: 0.760 V × (1 + 40.2 / 7.15) = 5.03 V. With the worst tolerances 4.90 to 5.17 V.
- The output stays at 5 V down to about 6.06 V of battery (3.03 V per cell).
- The ESP32-CAM gets 5 V and makes its own 3.3 V on the module. It does not load U6.
- v1 has the same 3.3 V chip, but fed by the cell, and it also feeds the ESP32-CAM there. v1 has no 5 V converter.

### Low battery: three levels

1. The firmware measures each cell: **warning at 3.3 V**.
2. At **3.1 V** on the weakest cell the robot switches itself off.
3. If the firmware is stuck, D32 + R52 stop the converter near 5 V of battery (about 2.5 V per cell). The 3.3 V
   disappears, `PWR_HOLD` lets go, and the robot stays off until the next press. This level is approximate: measure it
   on the first board. The converter surely runs above about 6.1 V.

Switched off, the board takes about 20 µA from the cells.

### USB

USB-C is for programming. It does not charge the cells.

- **On USB alone**, D1 and Q10 feed the 5 V rail (about 4.6 V), and some of it reaches `VSYS` through the converter (about 4 V). The
  ESP32-CAM, the screens and the lights work, and **the firmware keeps the motors off**.
- **With the cells switched on**, `VSYS` turns Q10 off (D34, R58), and USB no longer feeds the rail. This is needed because the
  converter can also work backwards. With D1 alone, a USB supply above about 5.3 V would push current through U15 into the cells.
  After switching off, `VSYS` would then rise until a motor driver breaks (13.2 V maximum).

### Choices that were not kept

| Not kept | Why |
|---|---|
| DW01A or HY2120 protection chip | after a change of cells they can stay blocked until a charger is connected |
| A single AO3401A | too hot if the wheels are stuck |
| CJ2333 (in stock, stronger) | its gate accepts 8 V only; two full cells give 8.4 V |
| Slide switch | the robot could not switch itself off |
| Glass fuse 5 × 20 mm in the PTF-77 holder | in stock, but it takes 26 × 9.4 mm of board, and its pins had to be measured |
| PTC instead of the fuse | not in stock |

**Motor drivers: fit only MSKSEMI L9110S-MS (LCSC C19272815, 12 V).** Its inputs read 2.0 V as high
([datasheet](https://uploadcdn.oneyac.com/attachments/files/brand_pdf/msksemi/B6/E0/L9110SMS.pdf)), so the 3.3 V of the PCA9685 is enough. Other
L9110S are rated 6.5 V and see up to 8.4 V here.

## 5. Connections that changed

### Measurements (ADS7830, U7, 2.5 V reference)

| Channel | Net | Divider | Multiply by | Reads |
|---|---|---|---|---|
| CH0 | `CELL_SENSE` | R48 / R49, 470k / 470k | 2 | cell 2 alone, 4.2 V → 2.10 V |
| CH1 | `V5_SENSE` | R50 / R51, 470k / 100k | 5.7 | 5 V rail |
| CH2 | `KNOB1` | R59 3.3k above RV1 10k | – | knob 1 (left): 0 to 2.48 V, turned right = more |
| CH3 | `KNOB2` | R60 3.3k above RV2 10k | – | knob 2 (right): the same |
| CH4 | – | – | – | free |
| CH5 | `AIN5` | light sensor | – | as v1 |
| CH6 | `BAT_SENSE` | R7 / R17, 470k / **100k** | **5.7** (v1: 2) | whole pack, 8.4 V → 1.47 V |
| CH7 | `VSYS_SENSE` | R25 / R26, **470k / 100k** | **5.7** (v1: 2) | after the switch; about 4 V = USB only |

Cell 1 = pack − cell 2. Without the middle point (external pack on J1 or J3, or a double holder without the `MID` wire) CH0 reads 0 V: use half of the pack.

### The I²C bus

| Address | Part | Place |
|---|---|---|
| 0x20 | U9, XL9535: buttons, bumpers | right of the ESP32-CAM |
| 0x40 | U8, PCA9685: motors, servos | right of the ESP32-CAM |
| 0x48 | U7, ADS7830: voltages, light | right of the ESP32-CAM |
| 0x68 | IMU module GY-521, in J12 | standing behind the riser |
| 0x29 | VL53L0X | on the nose (J23) or on the riser |
| 0x3C | OLED | on the riser, or straight in J25 |
| 0x71 | PCA9546A, switch for two OLEDs | on the two-eye risers |

SDA is pin 3 of the ESP32-CAM, SCL pin 4. The pull-ups R3 and R4 stand beside the PCA9685. The bus has 19.1 cm of track for SDA and 15.9 cm for SCL. On
the v1 board it was 25.7 and 34.4 cm.

**At the three sockets for modules** (eyes J25, IMU J12, distance sensor J23) stand:

- 47 Ω in SDA and in SCL (R61 to R66): they damp the edges, and a module cannot pull hard on the lines. Data sheets of I²C parts allow such resistors.
- 10 µF and 100 nF from 3.3 V to GND (C73 to C78), for the current pulses of an OLED.

This makes the bus more robust. It is **not** a proven cure for the I²C fault of the v1 robot: its cause is not known yet.

### Headers and sockets

| Connector | Pins |
|---|---|
| J1, 2S pack, JST-PH | 1 **plus**, 2 GND. Same as v1 |
| J3, 2S pack, screw terminal | 1 **plus**, 2 GND |
| J25, riser I²C | 1 SDA, 2 SCL, 3 3.3 V, 4 GND. **From the front, left to right**, same order as the OLED |
| J26, J27, riser support | all pins GND, they only hold the riser |
| J5 | now 6 pins: PWM 8 to 11, 5 V, GND (12 to 15 are on J19 to J22) |
| J19 to J22, servos | signal, **5 V**, GND |
| U1 (ESP32-CAM) | pin 8 = 5 V, pin 9 = open |

NeoPixel data: IO12 → U16 (74AHCT1G125, 3.3 V in, 5 V out) → R14 33 Ω → first LED D15.

### References

Parts kept from v1 keep their reference; new parts have higher numbers.

| What | References |
|---|---|
| Removed | U3, U4, U12, Q4 to Q6, D2, D5 to D7, J2, J10, J11, J13, J14, SW3, R8, R9, R12, R15, R18, R20 to R23, R41 to R45, C2, C3, C6, C25 |
| New | BT2, F1, L1, RV1, RV2, U15, U16, Q7 to Q10, D32 to D34, J25 to J27, R48 to R60, C56 to C72 |
| Other value | R17, R26: 100k · R25: 470k · J5: 6 pins |
| Other job | R16 is now the gate resistor of the switch (soft start). J1 is now for a 2S pack |
| Motor names | now at the real place: v1 had left and right swapped on the schematic. Wiring and PWM channels are the same |

## 6. Layout

![Layout of the main board](png/neo_v2_board_layout.png)

To scale, on the chassis of [`chassis.svg`](../chassis.svg) (LightBurn: `chassis.lbrn2`), with the blocks where they are on
[the finished board](#the-finished-board).

**The new chassis against v1:**

| Part | Place |
|---|---|
| Nose, front wheels, front bumpers, front NeoPixels, front edge | 5 mm forward |
| The two servo windows and their arms | not moved |
| Rear wheels, rear bumpers, rear corners, rear NeoPixels, rear edge | 5 mm back |
| Opening under the antenna of the ESP32-CAM, three wire slots in the middle | gone |

- Front to rear wheel: 96 mm (v1: 86 mm).
- **No large opening under the antenna of the ESP32-CAM.** The board has an area without copper there (28 × 11 mm, dashed on the
  picture), and stays stronger. v1 has both. The only hole in this area is the 6 mm one for the cable of an
  [external antenna](#external-antenna).
- Coordinates are those of the v1 board file, so the servos keep their numbers. Centre line x = 132.43, front = small y, y from 1.9 to 169.8.
- ESP32-CAM: module y 23.4 to 63.4.
- Left of the ESP32-CAM: power switch, fuse, antenna hole, BOOT, front left driver. Right: the I²C chips, front right driver, 3.3 V. Just behind it: only
  the two capacitors of its 5 V pin.
  Behind the cells: rear drivers, 5 V converter, the two knobs, USB, buttons. BOOT is near its pin IO0, because this line also carries the
  clock of the camera.
- Cells: two places of **22 mm** each, y 78.0 to 122.0. The holder BH-18650-A1AJ006 is 75.5 × 21.0 mm (±1) and 18.2 mm high
  ([datasheet](https://www.lcsc.com/datasheet/C5290175.pdf)). Its two flat pins, 5.1 mm wide, stand 70 mm apart (x = 97.4 and 167.4). They are 7.5 mm
  long: cut them below the board.
- Double holder BT3, instead of the two single ones: middle at 132.43 / 102.25, about 77 × 40 × 21 mm: [details](#the-double-holder).
- Riser: back face y = 68.6, front face y = 67.0 (light risers, 0.8 mm: y = 67.8). Sockets J25 to J27: **centre y = 69.87**, x = 118.23 / 132.43 / 146.63.
  A 90° header puts its pins 1.27 mm behind the riser, so the sockets touch its back.
- IMU: socket J12 on the centre line, y 72.3 to 74.9, between the riser sockets and cell 1. The module **stands upright**, as on v1, on a
  90° header, and reaches 27.4 mm above the board. Between the back of the riser and the module there are 6 mm.
- J12: pin 1 (VCC) on the left, so the chips of the module look to the rear. The firmware expects this.
- Knobs: shafts at x = 123.7 and 141.1, y = 138.9, so 17.4 mm apart and centred. They are 6 mm thick and end 15 mm above the board, below the
  cells (20 mm). Caps up to 15 mm fit.
- If the IMU shakes in its socket, solder it without the socket: firmer, and 8.5 mm lower.
- **Ball caster: keep its two 6.5 mm standoffs.** The pins of J23 and J24 end above its plate. Screwed straight onto the board, a metal
  plate would short them.
- Rear edge at y = 157.4. USB-C, the POWER button and, at its right, the slide switch SW3 stand between the rear bumper arms, which end 12 mm further back, as on v1.
- 3D view: the ESP32-CAM model already contains its socket. The v1 board file lifts it 8.5 mm more, so v1 shows it too
  high (display only). The v2 board uses 0.

### The finished board

`kicad/4wd_camera_robot_neo_v2.kicad_pcb`: two copper layers, 213 parts, 5 test pads, 3 alignment marks and 4 empty capacitor places, all connections made, 0 messages in the KiCad check.

![The main board from the top](png/neo_v2_main_board_top.png)

[Bottom view](png/neo_v2_main_board_bottom.png). The names of all pins are also on the bottom, as on v1. The QR code opens the v2 repository.
A thick bar shows which way round the diodes and the NeoPixels go: band of the diode, cut corner of the LED. v1 has no such marks.

**Pin 1 of every chip is at the top right**, seen from above with the nose up. So all twelve chips can be checked with one look.

**How to solder it and test it step by step: [build](build.md).**

**Frames.** Parts with the same function stand together, in straight rows and columns, inside a white frame with its name. The four
motor drivers have the same pattern; left and right are mirrored, but the chips are not.

| Name on the board | What it does | Parts |
|---|---|---|
| **POWER SWITCH** | fuse, protection against cells the wrong way round, on / off by the POWER button or the slide switch | F1, Q1 to Q3, Q7 to Q9, D3, D4, R7, R10, R11, R16, R19, R25, R56, R57, C56 |
| **5V CONVERTER** | makes 5 V from the cells, up to 5 A. Green LED D33 = 5 V is there | U15, L1, C60 to C67, R52 to R55, D32, D33 |
| **3.3V** | makes 3.3 V from the 5 V, for chips and sensors | U6, C8 to C11 |
| **5V CAM** | two capacitors right behind the 5 V pin of the ESP32-CAM | C1, C5 |
| **MOTOR FL** | motor driver, front left | U11, C28, C29, C31, R34, R35, J8 |
| **MOTOR FR** | front right | U10, C26, C27, C30, R32, R33, J6 |
| **MOTOR RL** | rear left | U14, C43, C44, C46, R39, R40, J17 |
| **MOTOR RR** | rear right | U13, C41, C42, C45, R36, R38, J15 |
| **PWM** | speed of the motors, the servos, and four free outputs on J5 | U8, C19, J5, and R3, R4: pull-ups of the I²C lines |
| **INPUTS** | reads the bumpers, the two USER buttons, the POWER button and some lines of the sensors | U9, C17, R5, R31, R37 |
| **BUMPERS** | one resistor and one capacitor for each bumper | R27 to R30, C20 to C23 |
| **MEASURE** | measures each cell, 5 V, VSYS, the knobs and the light. Capacitors left, resistors right, mostly one row for one input | U7, C4, C18, C24, C55, C57 to C59, C71, C72, R17, R26, R47, R49 to R51 |
| **LED DATA** | makes the data signal of the NeoPixels strong enough | U16, C70, R13, R14 |
| **BUZZER** | sound | BZ1, R6 |
| **USB-C** | the USB-C socket and its protection | J4, U2, D1, R1, R2 |
| **USB SERIAL** | USB to the serial port of the ESP32-CAM | U5, C7, R24 |
| **KNOB 1, KNOB 2** | two potentiometers and their resistors | RV1, RV2, R59, R60 |
| **USER 1, USER 2** | two push buttons, free for your use | SW4, SW5 |
| **2S PACK** | connectors for a 2S pack, instead of the cells in the holders | J1, J3 |

Without a frame: the sockets, the ESP32-CAM, SW1 `BOOT`, SW2 `POWER`, the slide switch SW3, D34, R58 and Q10 (5 V from USB, in front of the battery connectors), the light sensor R46, the large capacitors C12 (5 V), C68 and C69 (`VSYS`), the empty places C13 to C16 on the rear ears, C38
(5 V for the LEDs), JP1, and R48 at the right edge. Each round corner has 6 NeoPixels, one of them below, and 4 capacitors between them.

![Copper of the main board, both sides](png/neo_v2_main_board_copper.png)

| Connection | Copper |
|---|---|
| Cells, fuse, power switch | areas about 3 mm wide. The part before the fuse keeps 0.4 mm distance from everything else |
| `VSYS`, after the switch | one area on top, from the switch to all four drivers and the converter: 3.8 mm wide to the rear, 1.1 to 1.3 mm to the front right driver |
| 5 V | 2.8 mm on the bottom, from the converter to the front; 1.5 mm to the servos; 0.8 mm to the NeoPixels |
| 3.3 V | 0.4 mm |
| Motors | 0.7 to 0.8 mm |
| Signals | 0.25 mm, at least 0.2 mm apart |
| Ground | all the rest, on both sides, joined by 515 small holes |
| Under the antenna of the ESP32-CAM | no copper, on both sides |

**Voltage lost in the copper**, calculated with 6 A from the cells (motors near their limit, all LEDs on):

| Path | Loss |
|---|---|
| Cell 1 to the fuse | 17 mV |
| Between the two cells | 25 mV |
| `VSYS`, switch to the farthest driver | 44 mV |
| 5 V, converter to the farthest part | 49 mV |
| Ground | 51 mV |
| Pack on J3 / J1 to the fuse | 93 / 95 mV |
| Wire pads of the double holder: plus to the fuse / ground to the farthest part | 7 / 44 mV |

**Why some parts stand where they stand:**

- JP1, the solder jumper, stands beside pin 16 of the ESP32-CAM, the pin it connects.
- R48, which measures cell 2, stands at the right edge, right beside the holder: the line before the fuse stays short.
- R7 and R25 stand at the power switch, beside the voltages they measure, not in the frame MEASURE.
- J6, J8, J15 and J17, the motor pads at the drivers: on the left side of the robot `A` is in front, on the right side `A` is behind. The
  letters are on the board.
- J5: pin 8 is at the rear, GND in front.

**What moved on 1 January 2027**, when the frames were made and then all chips were turned to pin 1 at the top right. The circuit kept its parts and connections, except for 13 new parts: the slide switch SW3, and 12 small ones at the sockets for modules. New are also four empty places for [large capacitors](#large-capacitors-on-the-rear-ears) on the rear ears, and the order of the NeoPixels in their chain: 41 cm of data track instead of 56 cm.

| | Parts |
|---|---|
| Stayed at their place (70) | ESP32-CAM, both battery holders, all NeoPixels with their capacitors, servos, bumpers, IMU, all sockets for modules (J12, J19 to J27), motor pads at the motors, USB-C, J1, J3, USER buttons, buzzer, R48. The outline too |
| Moved a little | POWER button: 6.9 mm to the left, for the slide switch. Knobs: 0.85 mm forward, still centred. Light sensor: 1 mm to the left. BOOT: 3 mm back |
| Moved into their frames (the other parts) | U6 with its capacitors to its own frame between INPUTS and BUMPERS. Q10, D34 and R58 from the rear left driver to the free place in front of the battery connectors J3 and J1. J5 from behind the I²C chips to the side of its chip U8. All small parts of the drivers, of the power switch and of the measuring |
| New | [resistors and capacitors at the module sockets](#the-i2c-bus), C73 to C78 and R61 to R66. Five test pads beside the left end of the cells: `BAT` (after the fuse), `VSYS`, `5V`, `3V3`, `GND`. Three alignment marks for the placing machine, FID1 to FID3. Five more ground vias at the 5 V converter and three at the rear left motor driver. The [slide switch](#button-and-slide-switch) SW3, at the right of POWER. The two holes for an [external antenna](#external-antenna), H1 and H2, which exist only on the board, not on the schematic. The empty capacitor places C13 to C16 on the rear ears. The place for a [double holder](#the-double-holder), BT3, for which three signal tracks under the cells were moved a little (`M_RL_IA`, `BUMP_RL`, `PWR_BTN`) |

**Print it before you order it:** [the board in real size](../kicad/outputs/4wd_camera_robot_neo_v2_real_size.pdf), A4 at 100 %. Put your battery holder
on it. Single holder: its two pins must fall on the two slots. Double holder: its two screw holes must lie over the two M3 slots. Put your antenna connector on it too, if you use one. Then: [order the board](build.md#order-the-board).

<details><summary>All blocks of the finished board, in mm (x from, to / y from, to / height)</summary>

| Block | x | y | Height |
|---|---|---|---|
| J23, VL53L0X socket (nose) | 124.4 to 140.6 | 10.1 to 13.6 | 8.5 |
| J24, HC-SR04P socket | 126.8 to 138.0 | 17.0 to 20.5 | 8.5 |
| BZ1, buzzer | 101.7 to 114.3 | 18.6 to 31.2 | 6.5 |
| R46, light sensor | 146.0 to 151.6 | 19.7 to 24.3 | 5 |
| U16, LED data buffer and its parts | 152.4 to 162.7 | 19.8 to 24.6 | 1.6 |
| R6, buzzer | 115.4 to 117.2 | 23.1 to 26.7 | 0.6 |
| Driver front right | 148.3 to 159.5 | 26.0 to 34.5 | 1.8 |
| J6, motor front right, at the driver | 159.6 to 163.1 | 27.5 to 33.5 | 1 |
| Driver front left | 104.2 to 115.4 | 32.6 to 41.1 | 1.8 |
| J8, motor front left, at the driver | 100.6 to 104.1 | 34.1 to 40.1 | 1 |
| U8, PCA9685 and its parts | 146.3 to 158.3 | 35.8 to 49.2 | 1.2 |
| J5, PWM header | 159.5 to 163.0 | 35.8 to 52.1 | 8.5 |
| J9, motor front left, at the motor | 74.7 to 78.2 | 36.4 to 42.5 | 1 |
| J7, motor front right, at the motor | 185.0 to 188.5 | 36.5 to 42.6 | 1 |
| JP1, solder jumper, at pin 16 of the ESP32-CAM | 116.3 to 118.7 | 39.0 to 42.2 | 0.5 |
| ESP32-CAM socket, left | 119.0 to 121.7 | 39.8 to 60.3 | 8.5 |
| ESP32-CAM socket, right | 141.8 to 144.5 | 39.8 to 60.3 | 8.5 |
| SW1, BOOT | 104.2 to 111.0 | 42.8 to 54.1 | 5 |
| C12, 470 µF | 111.1 to 118.2 | 42.8 to 54.1 | 7.7 |
| C38, 5 V for the LEDs | 99.8 to 103.6 | 43.5 to 45.5 | 1.4 |
| R3, R4, I²C pull-ups | 151.5 to 155.4 | 45.5 to 49.2 | 1.2 |
| U7, ADS7830 and the dividers | 164.7 to 172.5 | 52.3 to 77.7 | 1.2 |
| U9, XL9535 and its parts | 146.3 to 162.9 | 53.7 to 76.7 | 1.2 |
| C68, 220 µF | 111.1 to 118.2 | 54.3 to 65.6 | 7.7 |
| Q9, R56, R57 | 91.5 to 101.0 | 60.7 to 64.4 | 1.6 |
| Q1, Q2, Q3, Q7, Q8 and their parts, R7, R25 | 98.2 to 121.0 | 60.7 to 77.5 | 1.6 |
| C1, C5, at the 5 V pin of the ESP32-CAM | 141.0 to 145.6 | 63.7 to 67.4 | 1.4 |
| F1, fuse (area for a holder) | 92.6 to 98.1 | 64.4 to 77.6 | 3.9 |
| U6, 3.3 V and its capacitors | 149.6 to 162.9 | 64.7 to 69.5 | 1.6 |
| J26 or J27, riser support, left | 112.6 to 123.8 | 68.1 to 71.6 | 8.5 |
| J25, riser I²C | 126.8 to 138.0 | 68.1 to 71.6 | 8.5 |
| J26 or J27, riser support, right | 141.0 to 152.2 | 68.1 to 71.6 | 8.5 |
| J12, IMU socket | 121.7 to 143.1 | 71.9 to 75.4 | 8.5 |
| Cell 1 | 94.7 to 170.2 | 78.5 to 99.5 | 20 |
| J19, servo M2 | 87.0 to 90.5 | 83.1 to 91.7 | 8.5 |
| J20, servo M1 | 82.5 to 86.0 | 83.2 to 91.8 | 8.5 |
| J21, spare servo | 174.4 to 177.9 | 83.3 to 91.9 | 8.5 |
| J22, spare servo | 178.5 to 182.1 | 83.3 to 91.9 | 8.5 |
| R48, next to the minus of cell 1 | 171.7 to 173.5 | 93.2 to 96.8 | 0.6 |
| Cell 2 | 94.7 to 170.2 | 100.5 to 121.5 | 20 |
| U15, L1 and their parts | 116.8 to 145.7 | 122.4 to 131.5 | 3 |
| Driver rear left | 104.2 to 115.4 | 122.5 to 131.1 | 1.8 |
| Driver rear right | 148.3 to 159.5 | 122.5 to 131.1 | 1.8 |
| J17, motor rear left, at the driver | 100.6 to 104.1 | 124.0 to 130.1 | 1 |
| J15, motor rear right, at the driver | 159.6 to 163.1 | 124.0 to 130.1 | 1 |
| U5, CH340C, C7, R24 | 100.4 to 110.8 | 132.2 to 143.9 | 1.8 |
| RV1, knob 1 (left) | 118.0 to 132.4 | 132.2 to 145.5 | 15 |
| RV2, knob 2 (right) | 132.5 to 146.9 | 132.2 to 145.5 | 15 |
| J18, motor rear left, at the motor | 74.8 to 78.3 | 132.3 to 138.4 | 1 |
| J16, motor rear right, at the motor | 185.1 to 188.6 | 132.3 to 138.4 | 1 |
| C69, 220 µF | 110.8 to 117.9 | 132.4 to 143.7 | 7.7 |
| SW4, USER1 | 147.4 to 154.1 | 132.4 to 143.6 | 5 |
| SW5, USER2 | 154.6 to 161.3 | 132.4 to 143.6 | 5 |
| SW2, POWER button | 140.5 to 156.5 | 144.8 to 157.2 | 7.3 |
| SW3, slide switch | 157.1 to 163.8 | 144.8 to 157.5 | 11.3 |
| R59, knob 1 | 128.7 to 132.3 | 145.6 to 147.4 | 0.6 |
| R60, knob 2 | 132.5 to 136.2 | 145.6 to 147.4 | 0.6 |
| J4, USB-C | 126.4 to 138.4 | 147.6 to 158.4 | 3.2 |
| U2, D1, R1, R2 | 116.2 to 124.7 | 147.7 to 156.3 | 1.6 |
| Q10, D34, R58 | 105.8 to 117.3 | 145.4 to 149.7 | 1.6 |
| J3, screw terminal | 101.4 to 108.0 | 149.7 to 156.9 | 8 |
| J1, JST-PH for a 2S pack | 108.3 to 115.1 | 149.8 to 158.4 | 6 |
| R65, R66, C77, C78, at J23 | 134.5 to 143.3 | 5.9 to 9.9 | 1.4 |
| C73, C74, R61, R62, at J25 | 125.0 to 135.5 | 63.5 to 66.9 | 1.4 |
| C75, C76, R63, R64, at J12 | 123.7 to 143.6 | 76.1 to 78.0 | 1.4 |
| Test pads TP1 to TP5 | 91.9 to 93.8 | 94.5 to 117.5 | 0 |

</details>

### Button and slide switch

As on v1, there are two ways to switch the robot on, side by side at the rear edge. They work **in parallel**:

| | POWER button (SW2) | Slide switch (SW3) |
|---|---|---|
| On | press: the firmware then holds the power | slide to `ON`, towards the rear edge |
| Off | the firmware lets go | slide to `OFF`, and the firmware must have let go too |
| Empty cells | the robot switches itself off | **the robot cannot switch itself off** |

- **SW3 is optional.** Leave its place empty if you do not want it: the button works without it.
- **Normal use: leave the slide switch on `OFF`** and use the button. Only then the low-battery protection of the firmware can switch the robot off.
- `ON` is for tests, and for a robot without firmware. Do not leave it on `ON`: the cells would be emptied too far.
- The switch carries no motor current. It only connects `PWR_PULL` to ground, as the transistor Q3 does. The firmware does not see it as a pressed button.
- The reverse block works in both cases: with the cells the wrong way round, nothing switches on.
- Part: SS12D10G5 of SHOU HAN, [C7431054](https://www.lcsc.com/product-detail/C7431054.html), 12.7 × 6.7 mm, lever 5 mm, 3 pins at 4.8 mm. The middle pin is the common one; the pin at the side of `OFF` is not connected.
- Before you solder it, check with a meter: lever towards the rear edge = middle pin and rear pin connected.

### The double holder

Instead of the two single holders BT1 and BT2, **one plastic holder for 2 × 18650 with two wires** fits on the same place (BT3). Use one or the other, never both.

![Place for the double holder](png/neo_v2_double_holder.png)

| | |
|---|---|
| Size | about 77 × 40 × 21 mm. The dashed outline on the board shows its place |
| Screws | two slots of 3.3 × 6.4 mm for M3, in the middle of the length, one below each cell: x = 132.43, y = 92.25 and 112.25. They fit holes that are **17 to 23 mm** apart across the width. Measured on the holder: about 20 mm |
| Red wire | the square pad `+`, top left of the cells |
| Black wire | the round pad `-`, beside it |
| `MID`, top right | optional: a wire from the contact between the two cells, to measure each cell |

- **Put the holder on the print in real size before you order the board.** The distance of the holes was measured. The outside size is that of [a shop](https://www.rcshopbd.com/product/18650-battery-holder-case-1-2-3-4-slots/) for this type, and the holes are drawn in the middle of the length.
- **It must be wired in series.** Two charged cells give about 8 V on the wires. About 4 V means parallel: do not use it.
- **Use plastic screws and nuts,** or a plastic washer: copper runs near the slots on the bottom.
- **The thin wires** of these holders carry about 3 A, and F1 is a 5 A fuse. With blocked motors they can get hot before the fuse melts: solder thicker wires (0.5 mm² or more) to the contacts.
- Without the `MID` wire the robot sees the whole pack only, not each cell.

### External antenna

The ESP32-CAM has its own printed antenna. For a longer Wi-Fi range, the board has two holes for an external one:

![How to fix the external antenna](png/neo_v2_antenna.png)

| Hole | Diameter | Centre (x / y) | For |
|---|---|---|---|
| `ANTENNA`, left of the ESP32-CAM | 6.5 mm | 98.0 / 53.3 | SMA panel connector: 1/4"-36 thread, 8 mm nut |
| under the front end of the ESP32-CAM | 6 mm | 131.8 / 29.35, centred under it, just behind the tip of the ball caster plate | its thin cable, with the small U.FL (IPEX) plug |

**The parts are there already:** 12 ESP32-CAM were bought on AliExpress "with antenna" (2 in July 2023, 10 in December 2023). The shop pictures show, with each one, a
2.4 GHz antenna with an SMA plug and a U.FL to SMA cable with nut and washers. Measure the cable: it needs about 12 cm. In the pictures the cables of
December look long enough (about 13 cm), the two of July shorter.

**How to fix it:**

1. On the ESP32-CAM, look at the tiny 0 Ω resistor beside the U.FL plug. It chooses the antenna: the printed one or the plug ([photos](https://randomnerdtutorials.com/esp32-cam-connect-external-antenna/)).
   Move it if it is not on the side of the plug. Do this first: on the robot this side looks down.
2. Push the small U.FL plug of the cable through the 6 mm hole from below and press it onto the ESP32-CAM. Then plug the ESP32-CAM into its sockets.
3. Push the SMA connector through the 6.5 mm hole from below. Washers and nut on top. Hold the connector below with one 8 mm spanner and turn the nut with
   another, then screw the antenna on.
4. Tape the rest of the cable under the board, away from the wheels and the ball caster.

**Is it better?** Leave the robot in one place and read the app *Wi-Fi signal map* with each antenna: −60 dBm is better than −70 dBm. Below −70 dBm the firmware calls
the signal weak.

- **More needed?** LCSC: cable [C784404](https://www.lcsc.com/product-detail/C784404.html) (15 cm, with nut and two washers) and antenna
  [C497017](https://www.lcsc.com/product-detail/C497017.html) (SMA, 105 mm, can be folded), about $2 for both. Their datasheets were read, the parts were not tried. The thread is
  1/4"-36 and 11 mm long: after the board, the washers and the nut, about 6 mm are left for the antenna.
- **Another antenna?** Both ends must be of the same kind: SMA or RP-SMA. The hole is made for the 1/4"-36 thread (6.35 mm), and 6.5 mm is the smallest hole on
  [a maker's drawing](https://www.l-com.com/Images/Downloadables/2D/LCCN45957_2D.pdf). For another thread, the hole must change before you order the board.
- No track runs within 5.8 mm of the centre of the antenna hole, on both sides, so the nut cannot cut one.
- The place is 35 mm beside the camera and 25 mm in front of the cells, and outside the picture of the camera.
- In KiCad the holes are the footprints H1 and H2. H1 contains a 3D model of an antenna, hidden at first: properties of H1, tab *3D Models*, tick *Show*.
- Not used? Leave both holes empty.

## 7. The risers

![All the risers side by side, same scale](png/neo_v2_all_risers.png)

Two normal risers, three light ones, and one way to do without. They plug into the same sockets J25 to J27, and the modules are at
the same height on all of them. Switch the robot off before plugging or unplugging one.

Everything about them is on its own page, **[risers](risers.md)**: which one to choose, the KiCad projects, dimensions, weights,
soldering, camera ribbon, distance sensor, ordering.

## 8. Parts

Complete list with order numbers and quantities bought: [neo_v2_parts.csv](../kicad/outputs/neo_v2_parts.csv), made from
the schematics and the LCSC orders. New or changed parts for one robot:

| Part | LCSC | One robot | Bought |
|---|---|---|---|
| 18650 holder BH-18650-A1AJ006 | C5290175 | 2 | 40 |
| Fuse 5 A, Littelfuse 0451005.MRL | [C48467](https://www.lcsc.com/product-detail/C48467.html) | 1 + 1 spare | **to buy** |
| 5 V converter TPS565208DDCR | C2650336 | 1 | 5 * |
| Coil SRP7028A-4R7M | C840529 | 1 | 5 * |
| AO3401A | C347476 | 5 | 60 |
| AO3400A | C347475 | 2 | 60 |
| LED data buffer SN74AHCT1G125DBVR | C7484 | 1 | 20 |
| Zeners BZT52C5V1 / BZT52C3V3 | C353516 / C353528 | 1 each | 100 each |
| 220 µF 16 V | C3342 | 2 | 20 * |
| 22 µF 25 V, 0805 | C45783 | 5 | 20 |
| Potentiometer 10k, 15 mm shaft, RK09K1130A6S | C209770 | 2 | 10 |
| JST-PH connector S2B-PH-K-S | C173752 | 1 | 200 |
| Slide switch SS12D10G5 | C7431054 | 1 | none, to order |
| 47 Ω 0805, 0805W8F470JT5E | C17714 | 6 | none, to order |
| 3.3k for the knobs | C2930266 | 2 | 1000 |
| 40.2k / 7.15k / 51k, 1 % | C325815 / C325868 / C325782 | 1 each | 100 each |
| 1 × 4 socket | C2718488 | 3, or 4 with J24 | 1000 |
| 1 × 4 header, 90° | C91552 | 3 on a normal riser, 2 on a light one | 100 |
| 1 × 8 header, 90°, for the IMU: 8 pins cut from a strip of 40 | C74252 | 1 piece | 50 strips |
| PCA9546A | C149507 | 1 (two-eye riser) | 25 |
| N20 motor, 6 V, 300 rpm | AliExpress | 4 | 20, more coming |
| NeoPixel XL-5050RGBC-2812B | C2843785 | 24 | 100, shared with v1 |
| Antenna 2.4 GHz and cable U.FL to SMA, only for the [external antenna](#external-antenna) | AliExpress, came with ESP32-CAM | 1 each | 12 |

\* bought for the Quad2S and Hexa2S boards: one set less for them.

The orders cover **4 robots**: NeoPixels (100, shared with v1) and 22 µF capacitors (20) run out first. For more, C29277
(22 µF 10 V, 100 bought) can replace C10, C11 and C65 to C67. These are quantities bought, not counted on the shelf.

**More NeoPixels:** LCSC has only 20 of C2843785 left (1 January 2027). [C22461793](https://www.lcsc.com/product-detail/C22461793.html), XL-5050RGBC-2812B-**S**, is from the same maker
and has the same size, the same pins and the same cut corner in its datasheet. It is a little less bright: use one type per robot.

**To buy:** the PCBs, the fuses, the slide switches, the 47 Ω resistors, NeoPixels for more than four robots, and one camera with a long ribbon. List with quantities and prices:
[missing parts](../missing_parts_to_order_31122026.html).

**The fuse F1** is the small 0451005.MRL, 6.1 × 2.7 mm, soldered **directly on the two large pads**, in the middle. It has no direction. To change
it, unsolder it. The glass fuses of the kit do not fit.
The pads were drawn for a holder with a fuse in it, 9.7 × 5 mm. By the datasheets the bare fuse fits too: the gap between the pads is 2.1 mm, and the
metal ends of the fuse lie fully on them. So a holder can still be used later, for example JDTfuse 0154005.JF
([C55170030](https://www.lcsc.com/product-detail/C55170030.html)) with a 5 A fuse in it.

## 9. Firmware

In [`firmware/`](../firmware/README.md): the v1 firmware, adapted to this board. Same web page, same demos, same 35 apps. How to flash and
use it: [firmware](../firmware/README.md).

| | What the v2 firmware does |
|---|---|
| Power | holds `PWR_HOLD` only while the cells feed the board, never on USB alone. Cells put in upside down with USB plugged in stay cut off |
| POWER button | on the cells: 2 s = off. On USB: held until three notes = the cells come on |
| USB alone | motors off, NeoPixels limited to 150 mA (900 mA on the cells) |
| Low battery | the weaker cell decides: motors off at 3.3 V, on again at 3.55 V, robot off at 3.1 V |
| Motors | average voltage limited to 6 V, whatever the charge of the cells |
| Riser | 0x71 answers = two eyes; only 0x3C = one OLED with both eyes; nothing = no eyes |
| Distance sensor | the one on the riser first, the nose sensor then sleeps (XSHUT). On a riser 56 mm are subtracted |
| Camera | upside down, and a slower clock for a long ribbon |
| Knobs | the left one sets the speed, the right one the lights; another job can be chosen on the page. They take over only while they are turned |
| IMU | made for the standing module: pitch and roll use its Z axis as front and back |

Unchanged: I²C addresses, motor and servo channels, NeoPixel order, buttons, bumpers.

Checked: every file goes through the ESP32 compiler without an error. The robot, the board test and the web page run in a simulation:
power on and off, USB, weak or unequal cells, each riser, all demos and apps. Not done: a complete build (the first one is
`./launch.sh robot` on your PC) and a real board.

**One firmware per board:** do not flash the v1 firmware on v2, nor this one on v1.

## 10. Checks

Done with **KiCad 9.0.8**, with the board rules of v1. The project was also opened in the KiCad window:

| Check | Main board | Two-eye riser | One-OLED riser | Three light risers |
|---|---|---|---|---|
| Electrical rules (ERC) | 0 errors, 0 warnings, riser pages included | 0 | 0 | 0 |
| Board rules (DRC) | 0 | 0 | 0 | 0 |
| Missing connections | 0 | 0 | 0 | 0 |
| Schematic against board | 0 differences | 0 differences | 0 differences | 0 differences |

KiCad reports of 2 January 2027, 09:15, with the risers as last saved: [kicad9_checks.txt](../kicad/outputs/kicad9_checks.txt). Two ERC messages of the main board are excluded in the
project, with their reason: U1 pin 16 reaches GND only through solder jumper JP1 (as v1), and the 5 V pin of the ESP32-CAM is
used as a supply input.

Other checks:

- Main board: all 47 connections of the new and changed parts match a list written by hand from the design. 108 connections
  are identical to v1. Two independent readers agree on all 133 connections.
- JST connector and knobs, added in the evening of 31 December: 0 ERC messages, and only the connections of the new parts changed.
- Power part simulated with ngspice, the simulator inside KiCad, with simplified models: on and off, cells upside down, one cell
  upside down, USB from 4.75 to 5.5 V, cells from 6.1 to 8.4 V. The first schematic of 31 December failed with cells upside down and
  USB, and with USB at 5.5 V. Q9 and Q10 correct this: a schematic without them is out of date.
- Risers, normal and light: all connections match a list written by hand. J25 of the board and J1 of every riser carry the
  same 4 signals in the same places; the supports fall on holes of J26 and J27.
- Eye pin order checked on the v1 board file.
- Fit of the risers checked in 3D with the ESP32-CAM, the sockets, the standing IMU and the two cells
  ([picture](png/neo_v2_risers_3d.png)).
- Board against v1: NeoPixels, servos, bumpers and the outer motor pads are at their places of v1, moved only by the 5 mm of the new chassis.
  USB-C and JST stand at the rear edge exactly as on v1.
- Copper: a second program, not KiCad, measured all distances between different connections, and found one single piece of ground.
- Order files: a third program (gerbv) drew every layer from the zip again. No difference to the board in KiCad. All 879 plated and 10 unplated holes and slots
  are in the drill files, the outline is closed, with its 35 cut-outs.
- Chassis in the board file: closed outline, at most 0.03 mm away from `chassis.svg`. Copper stays 0.5 mm away from the edge and the holes.
- Every diode, LED, chip and large capacitor has a mark for its direction. The cut corner of the NeoPixel was read in its
  [datasheet](https://www.lcsc.com/datasheet/C2843785.pdf) (XL-5050RGBC-2812B): it is the GND pin.
- No hole in a solder pad. The QR code can be read, from the KiCad file and from the 3D picture.
- Every part with an LCSC number is in the orders, except F1.
- The riser pages do not reach the main board: the list of parts and connections of the main board is the same with and
  without them.
- The two light versions with a tower have exactly the circuit of the normal risers.

In the projects of the risers, the test "power pin without a source" is off, because their 3.3 V comes from the main board. The
main project makes that test for all of them.

Not done: anything on real hardware. To repeat the KiCad checks (Git Bash, in the folder `kicad`):

```bash
K="/c/Program Files/KiCad/9.0/bin/kicad-cli.exe"
"$K" sch erc -o outputs/erc.rpt 4wd_camera_robot_neo_v2.kicad_sch
"$K" pcb drc --schematic-parity -o outputs/drc_main.rpt 4wd_camera_robot_neo_v2.kicad_pcb
for f in risers/*/*.kicad_pcb; do "$K" pcb drc --schematic-parity -o outputs/drc_riser.rpt "$f"; done
```

## 11. To measure, to buy, to test

| What | Why |
|---|---|
| 18650 holder, single or double: put it on [the print in real size](../kicad/outputs/4wd_camera_robot_neo_v2_real_size.pdf) | before ordering the main board. The datasheet allows ±3 mm on the pin distance |
| ESP32-CAM: does the ribbon leave its connector towards the antenna? | the ribbon path assumes yes |
| Camera with a 120 mm ribbon: buy one, test the picture | before ordering the risers |
| OLED and VL53L0X modules: compare the pin names with the riser pictures | before ordering the risers |
| Wi-Fi with the ball caster fitted | the printed antenna is over the tip of the caster plate. Compare it with the [external antenna](#external-antenna) |
| External antenna: put its connector on the print in real size, and measure its cable | before ordering the main board: hole 6.5 mm, cable about 12 cm |
| Level where the converter stops | calculated near 5 V, to measure on the first board: [build, test 1](build.md#step-1-power) |

## 12. Safety

- Charge the cells outside, both together, in the 2-slot charger. Always use the same two cells: same type, same age.
- The cells in stock are sold as 9800 mAh. No 18650 holds that much (good ones are around 3000 to 3500 mAh): measure them
  and pair two similar ones.
- Two single holders **or** one double holder **or** one pack on J1 **or** one pack on J3: never two of them.
- Slide switch SW3 on `OFF` when you do not use the robot: on `ON` nothing protects the cells against being emptied.
- Never replace F1 by a wire or a bigger fuse. Take the same one: 0451005.MRL, 5 A.

## 13. Files

| File | What |
|---|---|
| `chassis.svg`, `chassis.lbrn2` | the chassis: drawing and LightBurn file |
| `kicad/4wd_camera_robot_neo_v2.kicad_pro` | the main project. Open this one in KiCad 9 |
| `kicad/risers/` | the five risers, one folder each: a KiCad project with schematic and board |
| `kicad/kicad_parts/` | the parts library: the one of v1 (`4wd_camera_robot`), unchanged, and the new parts (`neo_v2`) |
| `kicad/outputs/` | schematic PDFs, board in real size and soldering map (PDF), parts list, KiCad check reports |
| `kicad/production/` | order files of the main board: [how to order it](build.md#order-the-board) |
| `firmware/` | the [firmware](../firmware/README.md), the board tests, `launch.sh` |
| `docs/` | this page, [build](build.md), [the risers](risers.md), and their pictures in `docs/png/` |

After editing a page: `python3 kicad/scripts/md2html.py docs/design.md docs/build.md docs/risers.md README.md firmware/README.md`.
