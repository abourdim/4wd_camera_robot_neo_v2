# NEO v2: the risers

The eyes of the robot stand on a small board, the riser, that plugs into the main board. There are five risers, and one way
to do without. This page: which one to choose, the KiCad projects, dimensions, weights, soldering, ordering.

![All the risers side by side, same scale](png/neo_v2_all_risers.png)

**State on 31 December 2026:** the five boards are drawn and checked with KiCad 9, 0 errors. None has been made or tested yet.
The robot itself: [README](../README.md), [design](design.md).

## 1. Which one?

| What matters to you | Take | Weight on the robot |
|---|---|---|
| As light as possible, with camera and sensor on top | **One OLED, light** | 9 g |
| Two screens, and light | **Two eyes, light** | 14 g |
| The steadiest camera picture | **Two eyes** or **One OLED**, normal | 22 g or 14 g |
| No long camera ribbon | **Eyes only, light** | 13 g |
| No board to order | **One OLED straight in J25** | 7 g |

These weights count the camera and the distance sensor too, wherever they sit. All versions use the same sockets and the same
firmware, so you can change later.

## 2. In KiCad

Open the main project, `kicad/4wd_camera_robot_neo_v2.kicad_pro`:

- **Schematics:** in the schematic editor, the five risers are pages 2 to 6 of the hierarchy, on the left. In the main project their
  parts have other numbers: R1 of the first riser is R1001, of the second R2001, and so on.
- **Boards:** KiCad has one board per project. In the main KiCad window, open the folder `risers` in the tree on the left, then
  double-click the `.kicad_pcb` of the riser.

Each riser is also a project of its own, with the same files. Use it to order the board:

| Riser | Project file | Schematic |
|---|---|---|
| Two eyes | `kicad/risers/eyes_riser/neo_eyes_riser.kicad_pro` | [PDF](../kicad/outputs/neo_eyes_riser_schematic.pdf) · [picture](png/neo_v2_schematic_3_eyes_riser.png) |
| One OLED | `kicad/risers/one_oled_riser/neo_one_oled_riser.kicad_pro` | [PDF](../kicad/outputs/neo_one_oled_riser_schematic.pdf) · [picture](png/neo_v2_schematic_4_one_oled_riser.png) |
| Two eyes, light | `kicad/risers/eyes_riser_light/neo_eyes_riser_light.kicad_pro` | [PDF](../kicad/outputs/neo_eyes_riser_light_schematic.pdf) |
| One OLED, light | `kicad/risers/one_oled_riser_light/neo_one_oled_riser_light.kicad_pro` | [PDF](../kicad/outputs/neo_one_oled_riser_light_schematic.pdf) |
| Eyes only, light | `kicad/risers/eyes_only_light/neo_eyes_only_light.kicad_pro` | [PDF](../kicad/outputs/neo_eyes_only_light_schematic.pdf) |

- Every riser has a schematic and a routed board. In the board editor, **Alt+3** shows the board in 3D.
- The light projects explain themselves: a box with notes on the schematic, and the dimensions on the board (layer
  `User.Drawings`, not part of the order files).
- The parts come from `kicad/kicad_parts/`. Move or copy the folder `kicad` as a whole.

## 3. What they share

- Three 1 × 4 sockets on the main board. **J25** carries the signals; **J26** and **J27** only hold the riser, all their pins are GND.
- J25 seen from the front, left to right: SDA, SCL, 3.3 V, GND.
- **Switch the robot off** before plugging or unplugging a riser.
- The robot finds out by itself what is plugged in: an answer at address 0x71 means two screens, else one
  ([firmware, section 9](design.md#9-firmware)).
- The modules are at the same height on every riser:

| Height above the main board | What is there |
|---|---|
| 8.5 mm | top of the sockets J25 to J27; the plastic of the 90° headers rests on it |
| 8.8 mm | bottom edge of the riser |
| 12.54 mm | solder row of the headers |
| 14 to 16 mm | slot for the camera ribbon, 14 mm wide |
| 16.4 to 44.2 mm | OLED modules, 27.3 × 27.8 mm, pins at 17.9 mm |
| 44.8 to 56.8 mm | VL53L0X module, pins at 46.07 mm |
| 57.7 to 66.3 mm | camera head, lens at 62 mm |
| 67.2 mm | top edge: the ribbon folds over it. Normal risers have two ears up to 68.6 mm that keep it in place |

"Eyes only" ends at 21.3 mm; its two OLEDs reach 44.2 mm like the others.

## 4. The normal risers

Boards of 1.6 mm with a ground plane.

![Both normal risers in place, 3D](png/neo_v2_risers_3d.png)

### Two eyes (`kicad/risers/eyes_riser/`)

![Two-eye riser, KiCad board](png/neo_v2_riser_two_eyes_board.png)

[Plan and side view](png/neo_v2_riser_two_eyes.png)

- 57.2 × 59.8 mm, 2 layers. All small parts on the back.
- Both OLEDs answer at 0x3C, so a PCA9546A switch (address **0x71**) connects one at a time: channel 0 = left eye,
  1 = right eye (as v1), **2 = VL53L0X**, 3 = free. Left and right are those of the robot.
- Address 0x71 and not 0x70, because 0x70 is the all-call address of the PCA9685.
- One PCB, two versions. Without the distance sensor, leave U2, R5, R6 and R8 empty.

### One OLED (`kicad/risers/one_oled_riser/`)

![One-OLED riser, KiCad board](png/neo_v2_riser_one_oled_board.png)

[Plan, ribbon and wiring](png/neo_v2_riser_one_oled.png)

- 40.0 × 59.8 mm, 2 layers.
- One OLED (0x3C) with both eyes drawn on it, and the VL53L0X (0x29). The addresses are different, so both sit directly on
  the main I²C bus: **no chip**. One resistor (XSHUT pull-up) and two capacitors.
- Without the distance sensor, leave U1 and R1 empty.
- Lower alternative, not kept: camera and sensor side by side, 11 mm less high, but the camera is then not centred.

## 5. The light risers

![The three light risers, boards and weights](png/neo_v2_light_risers.png)

[3D view in place](png/neo_v2_light_risers_3d.png)

"Two eyes, light" and "One OLED, light" have exactly the circuit of the normal risers. "Eyes only" is the two-eye circuit without
the distance sensor. What changes is the board:

| | Normal | Light |
|---|---|---|
| Thickness | 1.6 mm | **0.8 mm**, to choose in the order form (the usual default is 1.6 mm) |
| Size, two eyes | 57.2 × 59.8 mm | 39.4 × 58.4 mm; eyes only 39.4 × 12.5 mm |
| Size, one OLED | 40.0 × 59.8 mm | 29.2 × 58.4 mm |
| Shape | full plate | a frame, with a window behind the OLEDs; "eyes only" is a plain bar |
| Copper | ground plane on both sides | tracks only: 0.4 mm for 3.3 V and GND, 0.2 mm for the signals |
| Supports J2 and J3 | 4 pins each | 2 pins each: one 1 × 4 header cut in two |
| Holes used in J26 and J27 | all 4 | two eyes and eyes only: the 2 outer ones. One OLED: the 2 inner ones. The others stay empty |
| Chip of the two-eye riser | on the back, beside the ribbon | on the back, just above the slot, **under the ribbon** |
| Top edge | two ears hold the ribbon | no ears: hold the ribbon with tape |

![Dimensions of the three light risers](png/neo_v2_light_risers_dimensions.png)

### Eyes only (`kicad/risers/eyes_only_light/`)

- No tower: the camera stays on the ESP32-CAM with its own short ribbon, as on v1. The distance sensor goes on the nose, in J23
  (VL53L0X) or J24 (HC-SR04P).
- It has the lightest board (0.7 g, about 11 g with its two OLEDs). With the camera and the sensor, which then sit
  elsewhere, the robot is only about 1 g lighter than with "Two eyes, light". The real gain: no long ribbon, and nothing high
  that can shake.

### Stiffness

The camera stands on top of a thin frame, so it can swing. First vibration, **calculated, not measured**; higher is stiffer:

| | 0.8 mm | 0.8 mm, OLED taped to the frame | 1.0 mm | Normal riser, 1.6 mm |
|---|---|---|---|---|
| Two eyes | 49 Hz | 67 Hz | 59 Hz | 83 Hz |
| One OLED | 43 Hz | 59 Hz | 54 Hz | 89 Hz |

If the camera picture shakes:

1. Put foam tape between the back of each OLED and the upright behind it. The gap is 2.5 mm, so take tape of about 3 mm.
2. If it still shakes, order the same files in **1.0 mm**: 0.3 g more.

Hold a light riser by its bottom bar when you plug or unplug it, not by the tower.

The calculation is a simple beam: a strip held at its foot by the headers, with the modules as weights on it. It is good for
comparing the boards, not for exact values.

### Not kept

| Idea | Why not |
|---|---|
| 0.6 mm board | saves only 0.3 g more, and falls to 31 to 35 Hz |
| The normal shape in 0.8 mm | 5.5 g and 3.6 g: more than three times the weight of the frames |
| The chip on the tower, or beside the slot | no room for the tracks |

## 6. One OLED without a riser

A single OLED can go straight into J25. The pins supplied with the module are straight and would lay it flat, so solder a **90° 1 × 4
header** (C91552, in stock) on its **back**, pins down. The screen then stands from about 11 to 39 mm above the main board, 5 mm lower
than on a riser. Compare the pin names first: SDA, SCL, 3.3 V, GND from the left, seen from the front.

Camera on the ESP32-CAM, distance sensor on the nose.

## 7. Weights

In grams:

| | Board | OLED | Sensor | Camera, ribbon | Headers, small parts | Riser complete | On the robot, camera and sensor included |
|---|---|---|---|---|---|---|---|
| Two eyes | 9.3 | 9.0 | 1.3 | 1.3 | 1.3 | **22** | 22 |
| One OLED | 6.1 | 4.5 | 1.3 | 1.3 | 1.1 | **14** | 14 |
| Two eyes, light | 1.5 | 9.0 | 1.3 | 1.3 | 1.0 | **14** | 14 |
| One OLED, light | 1.1 | 4.5 | 1.3 | 1.3 | 0.8 | **9** | 9 |
| Eyes only, light | 0.7 | 9.0 | – | – | 0.9 | **11** | 13 |
| One OLED in J25 | – | 4.5 | – | – | 0.3 | **5** | 7 |

- **Boards:** calculated from the KiCad files. Board area × thickness × 1.85 g/cm³, plus the copper (35 µm) and the solder mask.
- **Modules:** estimates. Shops give 4.2 g and 5 g for similar 0.96 inch OLED modules; the sensor and the camera are estimated from
  their size.
- On the light risers, the OLEDs are now half of the weight or more. Weigh one of yours to know better.

## 8. Parts

For one riser. Everything is in the stock, with order numbers in [neo_v2_parts.csv](../kicad/outputs/neo_v2_parts.csv):

| Part | LCSC | Two eyes, normal or light | One OLED, normal or light | Eyes only |
|---|---|---|---|---|
| OLED 0.96 inch, I²C, 4 pins | – | 2 | 1 | 2 |
| VL53L0X module (option) | – | 1 | 1 | – |
| PCA9546A | C149507 | 1 | – | 1 |
| 4.7 kΩ, 0805 | C17673 | 6 (4 without the sensor) | – | 4 |
| 10 kΩ, 0805 | C2930231 | 2 (1 without the sensor) | 1 (0 without the sensor) | 1 |
| 100 nF, 0805 | C314285 | 1 | 1 | 1 |
| 10 µF, 0805 | C386085 | 1 | 1 | 1 |
| 1 × 4 header, 90° | C91552 | 3 normal, 2 light | 3 normal, 2 light | 2 |

To buy: the boards, and one camera with a long ribbon (not for "Eyes only").

## 9. Soldering

1. Small parts on the back, the chip first.
2. The 90° headers: plastic on the **back**, pins down. Light risers: cut one 1 × 4 header in two for J2 and J3. Plug the headers into
   the sockets of the main board while you solder, so that they stay in line.
3. OLED and VL53L0X on the **front**, straight pins. First compare the pin names of each module with the names printed on
   the riser: some OLEDs are sold with 3.3 V and GND swapped.
4. Cut every pin flush on the back where the ribbon passes, and tape them. On the light two-eye riser, tape the chip too.
5. Light risers: foam tape between OLED and frame.
6. Smooth the slot and the top edge, or tape them. Then the ribbon, and the camera on double-sided tape.

## 10. Camera and ribbon

The camera sits on top of the riser and looks over everything. The ribbon leaves the ESP32-CAM towards its antenna, turns
back over the module, goes through the slot, up behind the riser and over the top; the camera hangs in front.

- Path: about 105 to 110 mm (calculated). Use an **OV2640 for ESP32-CAM, 24 pins, with a ribbon of 120 mm or more**. The usual
  one is about 20 mm; 75 mm is too short.
- The picture may arrive upside down: the firmware turns it.
- A ribbon this long is at the limit of what the camera bus likes. Test it before ordering the boards. A slower camera
  clock can help.
- The slot takes a ribbon up to 14 mm wide.

## 11. Distance sensor: riser or nose

| | Riser | Nose (J23, or HC-SR04P on J24) |
|---|---|---|
| For | protected, one thing to plug, clean front | sees low obstacles |
| Against | can miss things lower than about 5 cm, close to the robot | exposed |

Fit **one** sensor only. On the riser it stands about 56 mm behind the nose sensor: the firmware subtracts that.

## 12. Ordering

- **Test first**: the ribbon direction on the ESP32-CAM, a camera with a 120 mm ribbon, and the pin names of your modules
  ([list, section 11](design.md#11-to-measure-to-buy-to-test)). "Eyes only" needs only the last one.
- The order files are not made yet. To make them yourself: open the board, then the Fabrication Toolkit plugin as for v1, or
  **File → Fabrication Outputs → Gerbers** and **Drill Files**.
- In the order form: 2 layers. Thickness **1.6 mm** for the normal risers, **0.8 mm** for the light ones.
- The dimensions on `User.Drawings` are for you: that layer does not belong in the order.

## 13. Checks

With KiCad 9.0.8, on the five risers, alone and as pages of the main project: electrical rules 0, board rules 0, missing connections 0, differences between schematic and
board 0. Reports: [kicad9_checks.txt](../kicad/outputs/kicad9_checks.txt).

Compared by program with a list written by hand:

- every connection, on the five boards;
- J1 of every riser on J25, the supports on holes of J26 and J27;
- OLEDs and sensor in the same places on normal and light risers;
- the circuit of the two light versions, equal to the normal ones.

Fit checked in 3D with the ESP32-CAM, the sockets and the two cells, the normal risers also with the standing IMU behind them. Not done: anything on real hardware.
