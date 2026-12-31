# NEO v2: design of the main board

Two 18650 cells in series (6.0 to 8.4 V, "2S"), charged **outside** the robot, 6 V motors, a real 5 V supply for the lights and
the servos, and the eyes on a plug-in riser. v2 is a project of its own, made from [board v1](https://github.com/abourdim/4wd_camera_robot_neo), which is not changed.

![Layout plan of the main board](png/neo_v2_board_layout.png)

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
| Board | v1 outline, 134.9 × 157.8 mm | [new chassis](#6-layout), 134.9 × **167.8 mm** |

## 2. The boards

| Board | Folder | What it is |
|---|---|---|
| Main board | `kicad/`, project `4wd_camera_robot_neo_v2` | chassis, power, drivers, sensors, sockets for a riser |
| Two-eye riser | `kicad/risers/eyes_riser/` | 2 OLEDs, their I²C switch, camera, VL53L0X as an option |
| One-OLED riser | `kicad/risers/one_oled_riser/` | 1 OLED, VL53L0X, camera; no chip |
| Two-eye riser, light | `kicad/risers/eyes_riser_light/` | the same on a frame: board 1.5 g instead of 9.3 g |
| One-OLED riser, light | `kicad/risers/one_oled_riser_light/` | the same on a frame: board 1.1 g instead of 6.1 g |
| Eyes only, light | `kicad/risers/eyes_only_light/` | 2 OLEDs and their switch, board 0.7 g. Camera on the ESP32-CAM, sensor on the nose |

All risers plug into the same three sockets. A single OLED can also go straight into the middle socket, with a 90° header on it.
**Which riser to choose, dimensions, weights, soldering: [risers](risers.md).**

The schematics of the five risers are pages 2 to 6 of the main project. They are excluded from the main board and from its
parts list.

## 3. Rules of this design

These come from the design review of 30 and 31 December 2026:

- Parts come from the workshop stock first. Exception: the SMD fuse holder F1, chosen on LCSC.
- **Everything is on top.** Only exception: the 4 centre NeoPixels, below, as on v1.
- **The NeoPixels do not move** on their round corners: their places are read from the v1 board file. On the new chassis these corners
  stand 5 mm further out.
- **No parts under the ESP32-CAM.** The module may move forward (it stands 13 mm closer to the nose than on v1).
- The eyes stand **behind** the ESP32-CAM. The IMU is on the centre line, behind the eyes, not between them, and it **stands upright**.
- **The I²C chips stand near each other**, beside the I²C pins of the ESP32-CAM.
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
| Cells | BT1, BT2 (or J1, or J3) | two single holders in series. For an external 2S pack **instead of** the cells: J1 (JST-PH) or J3 (screw terminal) |
| Fuse | F1, 5 A, in an SMD holder (Littelfuse 154) | against a short circuit. The fuse can be changed without soldering |
| Reverse block | Q2 + Q8 (AO3401A), Q9, R56, R57 | cells upside down: nothing happens, even with USB plugged in and POWER pressed |
| Switch | Q1 + Q7 (AO3401A), R16, C56 | on / off with a soft start of about 10 ms |
| On / off logic | SW2, D3, D4, Q3, R10, R11, R19 | press = on; the firmware holds `PWR_HOLD`; letting go = off |
| Battery rail `VSYS` | C68, C69 (220 µF 16 V) | 4 motor drivers and the 5 V converter |

**J1** is the battery connector of v1, with the same polarity: pin 1 = plus. JST-PH is made for 2 A: enough for normal driving. For long, hard
driving take the cells or J3.

Two transistors side by side share the current: at 4 A each one heats 0.24 W instead of 0.96 W for a single one. The
gates of both pairs are driven together, so "off" isolates the cells in both directions, even with USB plugged in. Q9 lets the
button and the firmware reach these gates only when the cells are the right way round.

### The 5 V and 3.3 V rails

| What | Value |
|---|---|
| 5 V converter | U15 [TPS565208](https://www.ti.com/lit/ds/symlink/tps565208.pdf) (5 A), coil L1 4.7 µH, R53 40.2 kΩ and R54 7.15 kΩ |
| Output | 0.760 V × (1 + 40.2 / 7.15) = **5.03 V**; 4.90 to 5.17 V with the worst tolerances |
| Full 5 V down to | about 6.06 V of battery (3.03 V per cell) |
| 5 V feeds | 24 NeoPixels, servos, ESP32-CAM, U6, LED buffer U16, header J5 |
| 3.3 V | U6 AP2112K from the 5 V rail: chips, sensors, OLEDs |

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

Cell 1 = pack − cell 2. Without the middle point (external pack on J1 or J3) CH0 reads 0 V: use half of the pack.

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

SDA is pin 3 of the ESP32-CAM, SCL pin 4. The pull-ups R3 and R4 stand beside the PCA9685. On this layout the bus needs about 15 cm of
track on the main board, against about 25 cm on the plan before (distances added up from part to part).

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

NeoPixel data: IO12 → U16 (74AHCT1G125, 3.3 V in, 5 V out) → R14 33 Ω → first LED D11.

### References

Parts kept from v1 keep their reference; new parts have higher numbers.

| What | References |
|---|---|
| Removed | U3, U4, U12, Q4 to Q6, D2, D5 to D7, J2, J10, J11, J13, J14, SW3, R8, R9, R12, R15, R18, R20 to R23, R41 to R45, C2, C3, C6, C13 to C16, C25 |
| New | BT2, F1, L1, RV1, RV2, U15, U16, Q7 to Q10, D32 to D34, J25 to J27, R48 to R60, C56 to C72 |
| Other value | R17, R26: 100k · R25: 470k · J5: 6 pins |
| Other job | R16 is now the gate resistor of the switch (soft start). J1 is now for a 2S pack |
| Motor names | now at the real place: v1 had left and right swapped on the schematic. Wiring and PWM channels are the same |

## 6. Layout

The picture at the top is to scale, on the chassis of [`chassis.svg`](../chassis.svg) (LightBurn: `chassis.lbrn2`). The plan was
checked by program: no block overlaps another, a NeoPixel, a hole or the edge. All 200 parts of the schematic have a place, and the parts of each
block fit into it.

**The new chassis against v1:**

| Part | Place |
|---|---|
| Nose, front wheels, front bumpers, front NeoPixels, front edge | 5 mm forward |
| The two servo windows and their arms | not moved |
| Rear wheels, rear bumpers, rear corners, rear NeoPixels, rear edge | 5 mm back |
| Opening under the antenna of the ESP32-CAM, three wire slots in the middle | gone |

- Front to rear wheel: 96 mm (v1: 86 mm).
- **No opening under the antenna.** The plan keeps it closed: the board gets an area without copper there (28 × 11 mm, dashed on the
  picture), and stays stronger. v1 has both.
- Coordinates are those of the v1 board file, so the servos keep their numbers. Centre line x = 132.43, front = small y, y from 1.9 to 169.8.
- ESP32-CAM: module y 23.4 to 63.4.
- Left of the ESP32-CAM: power switch, fuse, BOOT, front left driver. Right: the I²C chips, front right driver. Behind the cells: rear drivers,
  5 V converter, the two knobs, USB, buttons. BOOT is near its pin IO0, because this line also carries the clock of the camera.
- Cells: two places of **22 mm** each, y 78.0 to 122.0. The holder is drawn 20.4 mm wide.
- Riser: back face y = 68.6, front face y = 67.0 (light risers, 0.8 mm: y = 67.8). Sockets J25 to J27: **centre y = 69.87**, x = 118.23 / 132.43 / 146.63.
  A 90° header puts its pins 1.27 mm behind the riser, so the sockets touch its back.
- IMU: socket J12 on the centre line, y 72.3 to 74.9, between the riser sockets and cell 1. The module **stands upright**, as on v1, on a
  90° header, and reaches 27.4 mm above the board. Between the back of the riser and the module there are 6 mm.
- J12: pin 1 (VCC) on the left, so the chips of the module look to the rear. The firmware expects this.
- Knobs: shafts at x = 123.7 and 141.1, y = 139.7, so 17.4 mm apart and centred. They are 6 mm thick and end 15 mm above the board, below the
  cells (20 mm). Caps up to 15 mm fit.
- If the IMU shakes in its socket, solder it without the socket: firmer, and 8.5 mm lower.
- Rear edge at y = 157.4. USB-C and the POWER button stand between the rear bumper arms, which end 12 mm further back, as on v1.
- 3D view: the ESP32-CAM model already contains its socket. The v1 board file lifts it 8.5 mm more, so v1 shows it too
  high (display only). The v2 board must use 0.
- `kicad/4wd_camera_robot_neo_v2.kicad_pcb` contains this chassis: outline, 33 holes and the two servo windows. No other parts yet.

<details><summary>All blocks, in mm (x from, to / y from, to / height)</summary>

| Block | x | y | Height |
|---|---|---|---|
| J23, VL53L0X socket (nose) | 124.3 to 140.6 | 10.6 to 13.1 | 8.5 |
| J24, HC-SR04P socket | 126.8 to 138.0 | 17.2 to 20.2 | 8.5 |
| U16, LED data buffer and its parts | 154.0 to 162.4 | 18.1 to 24.9 | 1.6 |
| BZ1, buzzer | 101.7 to 114.3 | 18.6 to 31.2 | 6.5 |
| R46, light sensor | 147.0 to 152.7 | 19.2 to 24.2 | 5 |
| Driver front right | 151.6 to 163.6 | 25.3 to 34.5 | 1.8 |
| J6, motor front right, at the driver | 148.4 to 151.0 | 26.0 to 31.1 | 1 |
| R6, buzzer | 114.9 to 117.0 | 27.2 to 31.1 | 0.6 |
| Driver front left | 100.8 to 112.8 | 32.0 to 41.2 | 1.8 |
| J8, motor front left, at the driver | 113.6 to 116.2 | 32.6 to 37.7 | 1 |
| U8, PCA9685 and its parts | 146.0 to 158.4 | 35.0 to 47.1 | 1.2 |
| J9, motor front left, at the motor | 75.2 to 77.8 | 36.9 to 42.0 | 1 |
| J7, motor front right, at the motor | 185.5 to 188.1 | 37.0 to 42.1 | 1 |
| ESP32-CAM socket, left | 119.0 to 121.7 | 39.8 to 60.3 | 8.5 |
| ESP32-CAM socket, right | 141.8 to 144.5 | 39.8 to 60.3 | 8.5 |
| SW1, BOOT | 100.8 to 112.2 | 41.7 to 48.6 | 5 |
| R3, R4, I²C pull-ups | 158.8 to 162.9 | 42.8 to 47.1 | 1.2 |
| U9, XL9535 and its parts | 146.0 to 162.0 | 47.5 to 63.3 | 1.2 |
| C68, 220 µF | 103.2 to 110.4 | 49.2 to 60.7 | 7.7 |
| C12, 470 µF | 110.8 to 118.0 | 49.2 to 60.7 | 7.7 |
| C38, 5 V for the LEDs | 100.2 to 102.6 | 49.4 to 53.4 | 1.4 |
| U7, ADS7830 and the dividers | 162.4 to 173.9 | 50.4 to 77.4 | 1.2 |
| Q9, R56, R57 | 93.9 to 99.7 | 55.4 to 63.4 | 1.6 |
| Q1, Q2, Q3, Q7, Q8 and their parts | 100.0 to 112.4 | 61.2 to 77.8 | 1.6 |
| JP1, solder jumper | 113.6 to 117.6 | 61.6 to 64.6 | 0.5 |
| C1, C5, at the 5 V pin of the ESP32-CAM | 146.0 to 150.2 | 63.6 to 67.8 | 1.4 |
| U6, 3.3 V and its capacitors | 152.4 to 162.0 | 63.7 to 72.1 | 1.6 |
| F1, fuse in its SMD holder | 93.9 to 99.7 | 63.8 to 77.0 | 3.9 |
| J26 or J27, riser support, left | 113.1 to 123.4 | 68.6 to 71.1 | 8.5 |
| J25, riser I²C | 127.3 to 137.6 | 68.6 to 71.1 | 8.5 |
| J26 or J27, riser support, right | 141.5 to 151.8 | 68.6 to 71.1 | 8.5 |
| J12, IMU socket | 122.1 to 142.7 | 72.3 to 74.9 | 8.5 |
| J5, PWM header | 145.7 to 162.1 | 73.4 to 77.0 | 8.5 |
| Cell 1 | 93.6 to 171.2 | 78.8 to 99.2 | 20 |
| J20, servo M1 | 82.5 to 85.9 | 83.2 to 91.8 | 8.5 |
| J19, servo M2 | 87.1 to 90.5 | 83.2 to 91.8 | 8.5 |
| J21, spare servo | 174.4 to 177.8 | 83.3 to 91.9 | 8.5 |
| J22, spare servo | 178.6 to 182.0 | 83.3 to 91.9 | 8.5 |
| Cell 2 | 93.6 to 171.2 | 100.8 to 121.2 | 20 |
| J17, motor rear left, at the driver | 94.6 to 97.2 | 122.5 to 127.6 | 1 |
| Driver rear left | 98.0 to 110.0 | 122.5 to 131.7 | 1.8 |
| Q10, D34, R58 | 110.3 to 116.4 | 122.5 to 130.7 | 1.6 |
| U15, L1 and their parts | 117.9 to 147.0 | 122.5 to 132.7 | 3 |
| Driver rear right | 153.6 to 165.6 | 122.5 to 131.7 | 1.8 |
| J15, motor rear right, at the driver | 166.9 to 169.5 | 122.5 to 127.6 | 1 |
| U5, CH340C, C7, R24 | 101.2 to 110.1 | 132.3 to 145.0 | 1.8 |
| C69, 220 µF | 110.4 to 117.6 | 132.3 to 143.8 | 7.7 |
| SW4, USER1 | 147.3 to 154.2 | 132.3 to 143.7 | 5 |
| SW5, USER2 | 154.5 to 161.4 | 132.3 to 143.7 | 5 |
| J18, motor rear left, at the motor | 75.2 to 77.8 | 132.8 to 137.9 | 1 |
| J16, motor rear right, at the motor | 185.5 to 188.1 | 132.8 to 137.9 | 1 |
| RV1, knob 1 (left) | 117.9 to 132.4 | 133.0 to 146.4 | 15 |
| RV2, knob 2 (right) | 132.4 to 146.9 | 133.0 to 146.4 | 15 |
| SW2, POWER button | 147.3 to 163.3 | 144.3 to 156.8 | 7.3 |
| U2, D1, R1, R2 | 118.4 to 126.1 | 146.9 to 156.8 | 1.6 |
| R59, knob 1 | 139.2 to 143.1 | 147.3 to 149.3 | 0.6 |
| J4, USB-C | 126.4 to 138.4 | 147.6 to 158.0 | 3.2 |
| J1, JST-PH for a 2S pack | 108.2 to 115.2 | 149.2 to 157.9 | 6 |
| J3, screw terminal | 101.4 to 108.0 | 149.7 to 156.9 | 8 |
| R60, knob 2 | 139.2 to 143.1 | 149.7 to 151.7 | 0.6 |

</details>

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
| SMD fuse holder with a 5 A fuse in it, Littelfuse 0154005.DR | [C206916](https://www.lcsc.com/product-detail/C206916.html) | 1 | **to buy** |
| Spare fuse 5 A, Littelfuse 0451005.MRL | [C48467](https://www.lcsc.com/product-detail/Surface-Mount-Fuses_Littelfuse_0451005-MRL_5A-125V-Super-fast-break_C48467.html) | 2 | **to buy** |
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
| 3.3k for the knobs | C2930266 | 2 | 1000 |
| 40.2k / 7.15k / 51k, 1 % | C325815 / C325868 / C325782 | 1 each | 100 each |
| 1 × 4 socket | C2718488 | 3, or 4 with J24 | 1000 |
| 1 × 4 header, 90° | C91552 | 3 on a normal riser, 2 on a light one | 100 |
| 1 × 8 header, 90°, for the IMU: 8 pins cut from a strip of 40 | C74252 | 1 piece | 50 strips |
| PCA9546A | C149507 | 1 (two-eye riser) | 25 |
| N20 motor, 6 V, 300 rpm | AliExpress | 4 | 20, more coming |

\* bought for the Quad2S and Hexa2S boards: one set less for them.

The orders cover **4 robots**: NeoPixels (100, shared with v1) and 22 µF capacitors (20) run out first. For more, C29277
(22 µF 10 V, 100 bought) can replace C10, C11 and C65 to C67. These are quantities bought, not counted on the shelf.

**To buy:** the PCBs, the fuse holders and spare fuses, and one camera with a long ribbon. List with quantities and prices:
[missing parts](../missing_parts_to_order_31122026.html).

**The fuse F1.** The holder is 9.7 × 5 mm and 3.8 mm high. Its pads are those of the
[datasheet](https://www.littelfuse.com/~/media/electronics/datasheets/fuses/littelfuse_fuse_154_154t_154l_154tl_datasheet.pdf.pdf), 1 mm longer at the outside for the
soldering iron. The glass fuses of the kit do not fit. If the fuse ever opens at hard starts, the slow version 0154005.DRT
([C206917](https://www.lcsc.com/product-detail/C206917.html)) has the same pads.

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

Done on 31 December 2026 with **KiCad 9.0.8**, with the board rules of v1. The project was also opened in the KiCad window:

| Check | Main board | Two-eye riser | One-OLED riser | Three light risers |
|---|---|---|---|---|
| Electrical rules (ERC) | 0 errors, 0 warnings, riser pages included | 0 | 0 | 0 |
| Board rules (DRC) | 0, chassis only | 0 | 0 | 0 |
| Missing connections | no parts yet | 0 | 0 | 0 |
| Schematic against board | no parts yet | 0 differences | 0 differences | 0 differences |

KiCad reports of 20:40, with the risers as last saved: [kicad9_checks.txt](../kicad/outputs/kicad9_checks.txt). Two ERC messages of the main board are excluded in the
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
- Layout on the new chassis: 0 overlaps. A program placed the parts of every block inside it, with KiCad's own part outlines.
- Chassis in the board file: closed outline, 0 KiCad errors, at most 0.03 mm away from `chassis.svg`.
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
for f in risers/*/*.kicad_pcb; do "$K" pcb drc --schematic-parity -o outputs/drc_riser.rpt "$f"; done
```

## 11. To measure, to buy, to test

| What | Why |
|---|---|
| 18650 holder C5290175: pins and plastic pegs (distance, size), outside size | drawn 77.6 × 20.4 mm; there is room for 22 mm of width each |
| ESP32-CAM: does the ribbon leave its connector towards the antenna? | the ribbon path assumes yes |
| Camera with a 120 mm ribbon: buy one, test the picture | before ordering the risers |
| OLED and VL53L0X modules: compare the pin names with the riser pictures | before ordering the risers |
| Wi-Fi with the ball caster fitted | the antenna is over the tip of the caster plate |
| Level where the converter stops | calculated near 5 V, to measure on the first board |

## 12. Safety

- Charge the cells outside, both together, in the 2-slot charger. Always use the same two cells: same type, same age.
- The cells in stock are sold as 9800 mAh. No 18650 holds that much (good ones are around 3000 to 3500 mAh): measure them
  and pair two similar ones.
- Cells in the holders **or** one pack on J1 **or** one pack on J3: never two of them.
- Never replace F1 by a wire or a bigger fuse. Spare: 0451005.MRL, 5 A.

## 13. Files

| File | What |
|---|---|
| `chassis.svg`, `chassis.lbrn2` | the chassis: drawing and LightBurn file |
| `kicad/4wd_camera_robot_neo_v2.kicad_pro` | the main project. Open this one in KiCad 9 |
| `kicad/risers/` | the five risers, one folder each: a KiCad project with schematic and board |
| `kicad/kicad_parts/` | the parts library: the one of v1 (`4wd_camera_robot`), unchanged, and the new parts (`neo_v2`) |
| `kicad/outputs/` | schematic PDFs, parts list, KiCad check reports |
| `firmware/` | the [firmware](../firmware/README.md), the board tests, `launch.sh` |
| `docs/` | this page, [the risers](risers.md), and their pictures in `docs/png/` |

After editing a page: `python3 kicad/scripts/md2html.py docs/design.md docs/risers.md README.md firmware/README.md`.
