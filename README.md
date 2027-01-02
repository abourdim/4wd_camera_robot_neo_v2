# 4WD camera robot NEO v2

Second version of the NEO robot: **two 18650 cells in series**, charged outside the robot, **6 V motors**, a real 5 V supply for the
lights and the servos, and the eyes on a **plug-in riser**. Started on 31 December 2026 from
[4wd_camera_robot_neo](https://github.com/abourdim/4wd_camera_robot_neo) (v1). v1 is not changed, and v2 does not need its folder.

![The main board in 3D, seen from behind, with an external antenna](docs/png/neo_v2_main_board_3d.png)

More pictures: [top](docs/png/neo_v2_main_board_top.png) · [bottom](docs/png/neo_v2_main_board_bottom.png) ·
[copper](docs/png/neo_v2_main_board_copper.png) · [soldering map](docs/png/neo_v2_soldering_map.png) · [layout](docs/png/neo_v2_board_layout.png)

## Status

1 January 2027:

| Step | State |
|---|---|
| Chassis | [`chassis.svg`](chassis.svg), 134.9 × 167.8 mm |
| Layout of the main board on this chassis | done |
| Main board, schematic | drawn, KiCad checks clean |
| Main board, PCB | all 213 parts placed and connected, and empty places for large capacitors and for [one double battery holder](docs/design.md#the-double-holder) instead of two single ones. KiCad checks clean. Parts with the same function stand in one frame with its name. **Validated on 1 January 2027**: [the board](docs/design.md#the-finished-board), [how to solder and test it](docs/build.md) |
| Five risers for the eyes | schematic and board done. To be ordered first: **"eyes only, light"**. [risers](docs/risers.md) |
| Parts | in stock, except the fuses, the slide switches, the 47 Ω resistors and a few more: [list](missing_parts_to_order_31122026.html) |
| Order files | main board: ready, [how to order it](docs/build.md#order-the-board). Riser "eyes only, light": ready, `kicad/risers/eyes_only_light/production/`, **0.8 mm thick**. The other risers: after validation |
| Cost | about €46 per robot for 5, €39 for 100: [what it costs](docs/build.md#what-it-costs) |
| Firmware | made: [firmware](firmware/README.md). Compiles, passes its simulation. **Do not flash the v1 firmware on v2** |

Nothing has been built or tested on real hardware yet.

## New against v1

| | v1 | v2 |
|---|---|---|
| Battery | one 18650, charged on the board | two 18650 in series, 6.0 to 8.4 V, charged outside |
| Motors | N20, 3 V | N20, 6 V, 300 rpm |
| NeoPixels, servos | on the cell, 3.0 to 4.2 V | steady 5 V |
| Protection | cell protection chip | fuse, reverse block, low-battery cut-off, each cell is measured |
| Eyes | 2 OLEDs on the board | on a riser: two OLEDs, or one with both eyes |
| Camera | on the ESP32-CAM | on top of the riser, or on the ESP32-CAM |
| Distance sensor | on the nose | on the nose or on the riser |
| Knobs | none | two potentiometers, for speed and lights or another job |
| Wi-Fi antenna | the one of the ESP32-CAM | the same, or an external one: [two holes for it](docs/design.md#external-antenna) |
| USB-C | charge and data | programming only |
| Board | 134.9 × 157.8 mm | 134.9 × 167.8 mm: front 5 mm forward, rear 5 mm back |

The same as v1: ESP32-CAM, 24 NeoPixels at the same places on the round corners, motor drivers, sensors, I²C addresses, buttons, bumpers.

## Open it in KiCad 9

Open **`kicad/4wd_camera_robot_neo_v2.kicad_pro`**.

- **Schematic editor:** page 1 is the main board, pages 2 to 6 are the five risers (hierarchy on the left).
- **Riser boards:** in the main KiCad window, open the folder `risers` in the tree on the left, then double-click a `.kicad_pcb`. KiCad
  has one board per project, so each riser is also a small project of its own.
- **PCB editor of the main project:** the finished board. Alt+3 shows it in 3D.
- **Before ordering:** print [`4wd_camera_robot_neo_v2_real_size.pdf`](kicad/outputs/4wd_camera_robot_neo_v2_real_size.pdf) at 100 % and put your battery holder on it,
  and the connector of your antenna if you use one. Then: [order the board](docs/build.md#order-the-board).

## Folders

| Folder | What |
|---|---|
| `chassis.svg`, `chassis.lbrn2` | the chassis: drawing and LightBurn file |
| [`missing_parts_to_order_31122026.html`](missing_parts_to_order_31122026.html) | what is still to order, with quantities and prices |
| `kicad/` | the main project: `4wd_camera_robot_neo_v2.kicad_pro / .kicad_sch / .kicad_pcb` |
| `kicad/risers/` | the five risers: `eyes_riser`, `one_oled_riser`, `eyes_riser_light`, `one_oled_riser_light`, `eyes_only_light` |
| `kicad/kicad_parts/` | symbols, footprints and 3D models: the v1 library, unchanged, and the new parts of v2 |
| `kicad/outputs/` | schematic PDFs, board in real size and soldering map (PDF), parts list with order numbers, KiCad check reports |
| `kicad/production/` | order files of the main board: `4wd_camera_robot_neo_v2.zip` for the board maker, parts lists, part positions |
| `kicad/scripts/` | `md2html.py` makes the HTML pages, `split_bom.py` the two short parts lists |
| `firmware/` | the [firmware](firmware/README.md) and its `launch.sh`: robot, board tests |
| `docs/` | [design](docs/design.md) (power, connections, layout, parts, safety), [build](docs/build.md) (ordering, soldering order, tests) and [risers](docs/risers.md) (which one, dimensions, weights, soldering) |

Every page has an HTML twin. After editing a `.md` file: `python3 kicad/scripts/md2html.py README.md docs/design.md docs/build.md docs/risers.md firmware/README.md`.

## Safety

- Charge the two cells outside, together, in the 2-slot charger. Always use the same two cells: same type, same age.
- Two single holders **or** one double holder **or** one pack on J1 **or** one pack on J3: never two of them.
- Leave the slide switch at the rear (optional) on `OFF` and use the POWER button. On `ON` the robot cannot switch itself off when the cells are empty: [why](docs/design.md#button-and-slide-switch).
- Never replace the fuse F1 by a wire or a bigger fuse.
- Leave C13 to C16 on the rear ears empty, and put no metal screw in the hole of an ear: [why](docs/design.md#large-capacitors-on-the-rear-ears).
