# NEO v2: order, solder and test the main board

Seven steps, with a test after each important one: a mistake shows up before it can damage the next parts.

**State on 1 January 2027:** no board has been made yet. The voltages on this page are calculated and simulated, not measured.

![Soldering map: which part in which step, and where to measure](png/neo_v2_soldering_map.png)

To zoom in: [the map as PDF](../kicad/outputs/4wd_camera_robot_neo_v2_soldering_map.pdf). Order numbers: [neo_v2_parts.csv](../kicad/outputs/neo_v2_parts.csv).

## Order the board

1. **Try it on paper first.** Print [the board in real size](../kicad/outputs/4wd_camera_robot_neo_v2_real_size.pdf) on A4 at 100 %. Put your battery holder on it. Single
   holder: its two pins must fall on the two slots. Double holder: its two screw holes must lie over the two M3 slots. With an external antenna, put its connector on the hole too.
2. At [JLCPCB](https://cart.jlcpcb.com/quote), upload [`4wd_camera_robot_neo_v2.zip`](../kicad/production/4wd_camera_robot_neo_v2.zip) from `kicad/production/`. This one file is
   enough for bare boards.
3. Choose the options of this table. Then compare their picture with the one below: it is drawn from the same file.

| Option | Choose |
|---|---|
| Layers, size | 2 layers, about 135 × 168 mm. Both are read from the file |
| Quantity | 5 is the smallest |
| Thickness | **1.6 mm** |
| Copper | **1 oz**: the wide tracks are calculated for it |
| Colour | any, green is the cheapest |
| Surface | HASL lead-free |
| The rest | leave it as it is |

![The order file of the main board, top and bottom](png/neo_v2_order_file.png)

**The other files in `kicad/production/`:**

| File | What |
|---|---|
| `bom.csv` | all parts with their LCSC numbers. `bom_cms.csv`: only the 176 surface-mount parts. `bom_tht.csv`: the 36 others |
| `positions.csv` | place and direction of each part. Only needed if JLCPCB solders the parts |
| `designators.csv`, `netlist.ipc` | list of the part names, and the connections for an electrical test |

**If JLCPCB solders the parts:** top side only, with `bom_cms.csv` and `positions.csv`. D8, D19, D23 and D28 are on the bottom: solder them by hand. In their preview,
look at every chip, diode, LED and large capacitor before you pay: pin 1 and the plus must be as on the board. The directions were compared with the part drawings
of LCSC, and 31 parts needed a correction: U2, U6, U8, U9, C12, C68, C69 and all NeoPixels. All were seen correct in the JLCPCB preview on 1 January 2027.

**Ready for JLCPCB, 1 January 2027:** `kicad/production/jlc_assembly/` has a parts list and a position file made for their stock of that day. `..._all_smd_top`:
172 parts, type *Standard*. `..._without_neopixels`: 152 parts, type *Economic*. Use the two files of one pair together: their NeoPixel C22461793 needs another angle than C2843785.
In their parts list, U5 must be C84681.

**After a change on the board,** make all these files again: button *Fabrication Toolkit* in the KiCad PCB editor, then `scripts/split_bom.py` as written in it. The
corrections are in the KiCad files (field `FT Rotation Offset`).

## What it costs

Estimate of 1 January 2027, for robots with the riser "eyes only, light". You solder the boards yourself.

**Full value**, as if nothing were in stock:

| Robots | Boards, with shipping | Electronic parts | Modules, motors, wheels, cells | Total | Per robot |
|---|---|---|---|---|---|
| 5 | €47 | €68 | €114 | **€230** | **€46** |
| 20 | €94 | €264 | €457 | **€814** | **€41** |
| 50 | €175 | €646 | €1,141 | **€1,963** | **€39** |
| 100 | €302 | €1,271 | €2,283 | **€3,856** | **€39** |

**With the workshop stock**, only the boards and the missing electronic parts. Modules and motors are not in this table:

| Robots | Boards | Missing parts | Sum |
|---|---|---|---|
| 5 | €47 | €2 | **€49** |
| 20 | €94 | €57 | **€151** |
| 50 | €175 | €357 | **€533** |
| 100 | €302 | €966 | **€1,268** |

**Motors:** 30 of 6 V, 300 rpm were bought, 10 of them still on the way: enough for 7 robots. More cost about €8.80 per robot.

**JLCPCB, before shipping**, lead-free, green:

| Quantity | Main board, 1.6 mm | Riser, 0.8 mm | Shipping, estimate |
|---|---|---|---|
| 5 | $16.60 | $3.20 | $30.43 |
| 20 | $50.80 | $7.00 | $41.47 |
| 50 | $109.40 | $16.90 | $59.67 |
| 100 | $199.70 | $20.50 | $100.29 |

- **Boards:** JLCPCB price calculator, from the board sizes, without uploading the files. Shipping is for the main boards by UPS; the risers are assumed to travel in the same parcel.
- **Parts:** LCSC price of the day for the fuse, the NeoPixels, the 5 V chip and its coil. The others: the last price paid.
- **Modules:** AliExpress prices paid, with shipping where the order shows it: ESP32-CAM, 2 OLEDs, 4 motors with brackets and wheels, IMU, VL53L0X, 2 cells.
- **Exchange rate:** €1 = $1.0597 (30 December 2026).
- **Not counted:** LCSC shipping, customs or VAT, ball caster, screws, external antenna, servos, charger.

Order 5 first: v2 has not been tested on real hardware yet.

## Before you start

- For test 1: a bench supply with an adjustable current limit, and a multimeter.
- Each step fills whole **frames**: the white frames on the board, with their names. In each frame: chips first, then the small parts around
  them, tall parts last.
- JP1, the solder jumper on the left of the ESP32-CAM, stays **open**, as on v1.
- F1 is a bare fuse (0451005.MRL): solder it in the middle of its two large pads, one metal end on each. No direction.
- C13 to C16 on the rear ears stay **empty**, and no metal screw goes into the hole of an ear: [why](design.md#large-capacitors-on-the-rear-ears).

**Which way round:**

| Part | Mark on the board |
|---|---|
| Diodes D1, D3, D4, D32, D34 | thick bar = the band of the diode |
| NeoPixels D8 to D31 | thick bar = the **cut corner** of the LED (GND), from its [datasheet](https://www.lcsc.com/datasheet/C2843785.pdf) |
| LED D33 | closed end of the frame = minus (cathode) |
| Chips and transistors | triangle or circle = pin 1. On every chip it is at the **top right**, seen from above with the nose up |
| C12, C68, C69 | `+` = plus. The black stripe on the can is the minus |

v1 has no marks for the diodes and the NeoPixels.

## Parts of each step

| Step | Frames on the board | Parts |
|---|---|---|
| **1. Power** | POWER SWITCH, 5V CONVERTER, 2S PACK | F1, U15, Q1 to Q3, Q7 to Q9, D3, D4, D32, D33, L1, R7, R10, R11, R16, R19, R25, R52 to R57, C12, C56, C60 to C69, J1, J3, SW2, SW3 |
| **2. USB and 3.3 V** | USB-C, USB SERIAL, 3.3V | U2, U5, U6, Q10, D1, D34, R1, R2, R24, R58, C7 to C11, J4 |
| **3. Chips, ESP32-CAM** | MEASURE, PWM, INPUTS, BUMPERS, 5V CAM | U7 to U9, R3 to R5, R17, R26 to R31, R37, R47 to R51, R61 to R66, C1, C4, C5, C17 to C24, C55, C57 to C59, C71 to C78, J5, SW1, two 1 × 8 sockets for the ESP32-CAM |
| **4. Lights** | LED DATA | U16, D8 to D31, R13, R14, C32 to C40, C47 to C54, C70 |
| **5. Motor drivers** | MOTOR FL, MOTOR FR, MOTOR RL, MOTOR RR | U10, U11, U13, U14, R32 to R36, R38 to R40, C26 to C31, C41 to C46 |
| **6. Sockets, buttons, knobs** | BUZZER, KNOB 1, KNOB 2, USER 1, USER 2 | R6, R46, R59, R60, RV1, RV2, J12, J19 to J27, SW4 to SW9, BZ1 |
| **7. Cells, motors, servos** | – | J6 to J9, J15 to J18, BT1, BT2, the two servos, the four motors |

| Value | Parts |
|---|---|
| 100 nF | every other capacitor |
| 1 µF | C24, C56 |
| 2.2 µF | C63 |
| 10 µF | C1, C8, C27, C29, C38, C42, C44, C60, C61, C73, C75, C77 |
| 22 µF | C10, C11, C65 to C67 |
| 220 µF, 16 V | C68, C69 |
| 470 µF, 10 V | C12 |
| 0 Ω | R24 |
| 33 Ω | R14 |
| 47 | R61, R62, R63, R64, R65, R66 |
| 1 kΩ | R55 |
| 3.3 kΩ | R59, R60 |
| 4.7 kΩ | R3, R4 |
| 5.1 kΩ | R1, R2 |
| 7.15 kΩ, 1 % | R54 |
| 10 kΩ | every other resistor |
| 40.2 kΩ, 1 % | R53 |
| 51 kΩ, 1 % | R52 |
| 100 kΩ | R10, R17, R19, R26, R51, R56, R57 |
| 470 kΩ | R7, R25, R48 to R50 |
| Diodes | D1 B5819W; D3, D4 1N4148W; D32 Zener 5.1 V; D34 Zener 3.3 V |
| Transistors | AO3401A: Q1, Q2, Q7, Q8, Q10. AO3400A: Q3, Q9 |
| Small chips | U2 USBLC6-2SC6, U6 AP2112K-3.3, U15 TPS565208, U16 74AHCT1G125 |
| Large chips | U5 CH340C, U7 ADS7830, U8 PCA9685, U9 XL9535, U10, U11, U13, U14 L9110S |

**Look alike, but are not the same:** AO3401A (5) and AO3400A (2); the two Zener diodes D32 and D34; the small chips U2, U6, U15 and U16.
Take one type out of its bag at a time.

## Step 1: power

Solder the parts of step 1 and nothing else. Then **test 1**. Supply on J3, **plus on the left** as on the map (`+` on the board): 7.4 V, current
limit 1 A.

**Test pads:** the points A (`GND`), B (`5V`), C (`3V3`), D (`VSYS`) and E (`BAT`) are also there as five round gold pads beside the left end of the cells.

| Do | Expect |
|---|---|
| Nothing | E: 7.4 V. D and B: 0 V. No current |
| Slide switch SW3 (if fitted) on `OFF`, hold POWER | D: 7.4 V. **B: 4.9 to 5.2 V.** The green LED D33 lights. Current below 0.03 A |
| Let go | D33 goes out after about a second |
| Hold POWER, turn the supply down slowly | D33 goes out near 5 V. Write the value down: it is the last protection of the cells |
| Slide SW3 to `ON`, without touching POWER | as with POWER held: D 7.4 V, B 4.9 to 5.2 V. On `OFF` it goes out again |
| Supply off, swap its two wires, supply on, press POWER, then SW3 on `ON` | D and B: 0 V, no current. Then SW3 on `OFF`, and put the wires back |

**Do not go on if B is above 5.3 V:** it would destroy the next parts. Check R53 (40.2 kΩ), R54 (7.15 kΩ) and U15.

No bench supply? Two charged cells in a separate holder, with a 4.7 Ω / 5 W resistor in the plus wire. If the resistor gets hot, there is a
short circuit: take the cells out.

## Step 2: USB and 3.3 V

Solder the parts of step 2. Then **test 2**. Supply off, USB cable in J4:

| Do | Expect |
|---|---|
| USB alone | B: about 4.7 V (4.3 to 5.1 V). D: about 4 V. **C: 3.25 to 3.35 V.** The PC finds a new COM port (CH340) |
| Supply on J3 as well, hold POWER | B goes up to 4.9 to 5.2 V |

## Step 3: chips and ESP32-CAM

Solder the parts of step 3. Then **test 3**. First without any power and without the ESP32-CAM, with the multimeter on J23 (the names are on the board):

| Between | Expect |
|---|---|
| SDA and VIN, SCL and VIN | 4.7 kΩ each |
| SDA and SCL | about 9.4 kΩ |
| SDA and GND, SCL and GND | more than 4 kΩ. Near 0: a solder bridge at U7, U8 or U9 |
| VIN and GND | no short circuit |

With an external antenna: [fix it](design.md#external-antenna) before you plug in the ESP32-CAM. Its plug and the tiny resistor that chooses the antenna are on the side
that looks down, and its cable goes through the hole below.

Now plug in the ESP32-CAM, **its printed antenna towards the nose**, and flash the board test over USB ([how to flash](../firmware/README.md#start)):

```bash
cd firmware
./launch.sh board flash
./launch.sh board scan
```

`scan` must find three chips: 0x20 (XL9535), 0x40 (PCA9685) and 0x48 (ADS7830).

## Step 4: lights

First U16 with its parts and C38, then the LEDs in the order of the chain, and the 100 nF between them, four on each round corner. **D8, D19, D23 and D28 are on the bottom.**

| LED number | Parts |
|---|---|
| 1 to 6, front right | D15, D16, D14, D8, D9, D10 |
| 7 to 12, front left | D17, D13, D12, D19, D11, D18 |
| 13 to 18, rear left | D30, D29, D25, D31, D23, D24 |
| 19 to 24, rear right | D21, D22, D20, D28, D26, D27 |

Test after the first six with `./launch.sh neo 6`, at the end with `./launch.sh all`. The chain stops at the first bad LED: look at that one and at the
one before it.

## Step 5: motor drivers

Only **L9110S-MS from MSKSEMI** (C19272815): other L9110S are made for 6.5 V. Check without power: no short circuit between D and A. The motors
are tested in step 7, because they never run on USB alone.

## Step 6: sockets, buttons, knobs

- J25, J26 and J27 must stand in one line: plug a riser into them while you solder.
- J12: the IMU stands upright on its 90° header, chips to the rear.
- On USB: `./launch.sh board buttons`, then `knobs`, `buzzer` and `levels` (light sensor). With the modules plugged in: `imu`, `eyes`, and
  `tof` or `sonar`.

## Step 7: cells, motors, servos

1. Battery holders (or [one double holder](design.md#the-double-holder): red wire on `+`, black wire on `-`, plastic M3 screws): plus of the holder at the `+` of the board. The two cells lie in opposite directions. Solder, then cut the pins below the
   board.
2. Ball caster, on its two 6.5 mm standoffs. Motors: their wires go to J9, J7, J18 and J16, at the outside. J8, J6, J17 and J15 are the same
   lines at the drivers. `A` and `B` are printed beside the pads.
3. Double holder: measure its wires with both cells before you solder them, about 8 V. **Take the supply or the pack off J1 and J3.** From now on never together with the cells.
4. Slide switch SW3 on `OFF`. Put both cells in. E: 6.0 to 8.4 V. D: 0 V.
5. USB cable in, press POWER for a second. `./launch.sh board levels` shows each cell. Then, wheels in the air: `./launch.sh board motors`, and
   `./launch.sh board servos`.
6. `./launch.sh robot` puts the robot firmware on the board: [firmware](../firmware/README.md).

**With the cells in, the lines up to the switch are always live, also when the robot is off. Take both cells out before you solder.**

## If a test fails

| What you see | Look at |
|---|---|
| E: 0 V | polarity of the supply, F1, J3 |
| D: 0 V while POWER is held | D3 (band), Q9, R56, R57, SW2, then Q1, Q2, Q7, Q8 |
| D stays on after letting go | slide switch SW3 on `ON`? Then Q3, R10, R19 |
| D is good, B is 0 V | U15, L1, C64, D32, R52, C63 |
| B is wrong by more than 0.2 V | R53, R54 |
| D33 stays on far below 5 V | D32 (band) |
| On USB: B is 0 V | D1 (band), J4 |
| On USB: B only about 4 V | D34 (band), Q10, R58 |
| C: 0 V | U6, C10, C11 |
| No COM port | a USB cable without data lines, U5, U2, R1, R2, R24, C7 |
| `scan` finds nothing | R3, R4, then the resistances of test 3 |
| `scan` misses one chip | the pins of that chip, its 100 nF |

More, once the robot runs: [firmware, "If something is wrong"](../firmware/README.md#if-something-is-wrong).
