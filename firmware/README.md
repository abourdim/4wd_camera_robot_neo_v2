# Firmware of the 4WD camera robot NEO v2

ESPHome firmware for the ESP32-CAM on the NEO v2 board: two 18650 in series, 6 V motors, eyes on a plug-in riser. Made from the
[v1 firmware](https://github.com/abourdim/4wd_camera_robot_neo/tree/master/firmware): same web page, same demos, same 35 apps. Drive it
from a phone, watch its camera, start a demo with a button. It also runs while the board is only partly soldered: a missing chip only
switches off its own functions, and the web page lists what is missing.

**Status (31 December 2026):** every file goes through the ESP32 compiler without an error, and the robot, the board test and the web page
pass their simulations. The first complete build is the one you start with `./launch.sh robot`. Not yet tried on a real board.

> **One firmware per board.** On a v2 board, the v1 firmware measures the battery wrongly and switches off after some seconds. On a
> v1 board, this one says "Battery reads too high" and keeps the motors off.

## Start

```bash
./launch.sh robot        # first time: Wi-Fi, compile, flash over USB (J4)
./launch.sh robot open   # the web page
./launch.sh robot ota    # later updates over Wi-Fi
./launch.sh tests        # check the board part by part
```

New board? The soldering order and the first tests are in [build](../docs/build.md).

`./launch.sh` alone shows the menu. The page is also at `http://neo-robot-v2.local`. Without your Wi-Fi, the robot opens its own
network, `neo-robot-v2 fallback`. ESPHome is the same as for v1: nothing to install again.

**To flash over USB:** robot off, cable out. Hold BOOT, plug the cable into J4, let go of BOOT. The cable feeds the board, the cells
are not needed. After flashing, pull the cable out and plug it in again.

## Power

| | What happens |
|---|---|
| Cells in, hold **POWER** until the four notes | On. The firmware keeps the power on |
| Hold **POWER** for 2 s | Off: the cells are cut off when you let go |
| **USB alone** | ESP32, screens, web page and dimmed lights work. **The wheels do not turn**: "USB only: motors off" |
| On USB with the cells in, hold **POWER** until three notes | Now on the cells: the wheels work |
| Switched off with USB plugged in | The cells are cut off. The ESP32 sleeps until a button or a bumper is pressed |
| Cells put in while on USB | They stay off until POWER is pressed |

**Low battery:** at 3.3 V per cell the wheels stop, at 3.1 V (10 s) the robot switches off. The weaker cell decides. After 10 minutes
without use it switches off too. *Power* says "cells not equal" when the two differ by more than 0.35 V: charge them together, or take
another pair.

**Check the measurement once.** Compare *Battery voltage* and *Cell 2* (tab Sensors) with a multimeter. If one is off by more than 0.1 V,
correct `PACK_X` or `CELL2_X` at the top of `neo_board.h`: new number = old number × multimeter ÷ shown value.

## Which riser

The firmware finds out by itself, at the start only: plug a riser in with the robot off.

| Plugged into J25 to J27 | Eyes | VL53L0X |
|---|---|---|
| Two-eye riser | one eye on each screen | on the riser if it has one, else on the nose |
| One-OLED riser, or one OLED | both eyes on the one screen, values in turn | on the riser if it has one, else on the nose |
| Nothing | none | on the nose (J23) |

With two VL53L0X the one on the riser is used and the one on the nose sleeps. On a riser the sensor stands 5.6 cm further back: the
distance is corrected, so "12 cm" always means 12 cm in front of the nose.

**Camera on a riser** (long ribbon), tab Camera: picture upside down → *Camera upside down*. Stripes or broken pictures → *Camera clock*
to 10 MHz, with half as many pictures per second.

## First: set up the wheels

Which way a wheel turns depends on how its two wires are soldered. Lift the robot, switch it on with the cells, open the group **Wheel
setup** and press *Try front left*. The wheel must turn **forward**. If not, switch on *Front left reversed*. Do this for all four:
"drive straight", the turns and the demos rely on it.

Then put the robot on the floor, run `F100` in the Turtle tab and measure: set *Turtle: cm per second* so that 100 cm is 100 cm. The
short moves of the demos use this number too. The start values (35 cm/s, 280 °/s) are calculated for 300 rpm motors and 43 mm wheels.

## On the robot

| | Short press | Long press |
|---|---|---|
| **USER1** (SW4) | Stops whatever runs. If nothing runs: next demo, it starts 2 s after the last press | |
| **USER2** (SW5) | Horn | 1 s: next light show. 3 s: quick test |
| **POWER** (SW2) | | 2 s: off |

**The two knobs** behind the cells: turned right = more. The left one (RV1) sets *Speed*, the right one (RV2) the *Brightness* of the lights.
For another job, open the tab Sensors: *Knob 1 sets* and *Knob 2 sets* also offer servo M1, servo M2, or nothing. A knob takes over only
while it is turned, so the page and the demos can still change the same setting. Without knobs on the board nothing changes by itself.

## Demos

| Demo | What it does | Needs |
|---|---|---|
| Explorer 🤖 | Drives around, slows down near things, turns away from the side that was hit | bumpers or distance sensor |
| Moth 🦋 | Looks for the brightest light | light sensor or camera |
| Guard dog 🚨 | Watches for motion, then siren, police lights and a lunge | camera |
| Follow 👋 | Turns towards what moves | camera |
| Keep distance 📏 | Stays in front of your hand | distance sensor |
| Turtle 🐢 | Drives a program: `REPEAT 4 [F30 R90]` | gyro for exact turns |
| Sumo 🥊 | Looks for the other robot and pushes, for one minute | bumpers or distance sensor |
| Simon 🎵 | Memory game: the rings play, repeat it on the bumpers | bumpers, NeoPixels |
| Theremin 🎶 | Your hand plays notes | distance sensor |
| Dance 💃 | Wheels, lights and servos to a tune | |
| Max power ⚡ | Battery test with everything on. Lift the robot | |
| Line follower 🛣️ | Follows tape on the floor. Tape across the track = finish line, lap times | camera |
| Colour cards 🎨 | Paper cards on the floor are orders: green dash, red stop, blue left, yellow right | camera |
| Maze 🧩 | Right hand on the wall | bumpers or distance sensor |
| Colour hunt 🎯 | Finds the *Hunt colour* and drives to it | camera |
| Card coder 🃏 | Show colour cards one by one, press USER2: they run as a Turtle program | camera |
| Jedi 🖐️ | Wave a hand: it turns, or backs away | camera |

Also: photo booth, peekaboo, eyes that follow motion, Morse key and sender, a clock now and then.

A camera on a riser looks straight forward from 9 cm above the floor. For the line follower and the colour cards on the floor it may
have to point down a little.

## The web page

One tab per group, in English, French or Arabic (🌐 at the top). At the bottom, four buttons:

- **🎮 Drive pad**: camera, joystick, phone tilt, keyboard.
- **🔬 Apps**: the learning apps, see below.
- **📷 Studio**: photos, videos, stop-motion, time-lapse, fun filters, a colour picker that lights the robot, and
  the camera settings (size, brightness, effect...). The video has one viewer place: close the Drive pad first.
- **❓ Help**: one sentence for every option. The small **?** beside an option shows the same.

Three tabs have a panel of their own: **🚗 Drive** (arrows, record and replay, live map, dance DJ), **🐢 Turtle**
(blocks, draw a path, write your name, light painting, film each step, open and save) and **🎮 Demos** (a card each).

The page is `web_page.js`, made by `make_web_js.py` from ESPHome's own page and our scripts. `launch.sh` makes it
before each compile. If you compile without `launch.sh`, run `make_web_js.py` first after changing a script.

## Apps 🔬

The **🔬 Apps** button (above the Drive pad) opens 35 apps for learning, in French, English or Arabic. The page is
also at `http://neo-robot-v2.local/neo/`. Each app says what it does and what it teaches, shows its values live, and
most can download their measurements as a CSV file for a spreadsheet. The big **STOP** button stops the app and the
wheels, and a running demo too.

| | Apps |
|---|---|
| **Control** | 1 Video driving · 2 Telemetry dashboard (every sensor live) · 3 Status screens · 4 Car lights · 5 Emergency stop (measures the reaction time) |
| **Measuring lab** | 6 Distance sensor test (against a ruler, on different materials) · 7 Light logger · 8 Inclinometer · 9 Wi-Fi signal map · 10 Motor test bench · 11 Speed test · 12 Battery endurance |
| **Autonomy** | 13 Obstacle avoidance · 14 Parking assistant · 15 Straight line (with and without the gyro) · 16 Precise turns · 17 Radar scan · 18 Follow a target · 19 Line follower (camera) · 20 Colour-card commands (camera) |
| **Security** | 21 Intrusion guard (photo + siren) · 22 Lift and fall alarm · 23 Collision log · 24 Timelapse |
| **Programming** | 25 Record and replay · 26 Waypoint mission (`forward 50`, `turn 90`, `wait 2`… in French or English) |
| **Lab games** | 27 Chameleon · 28 Wi-Fi hunt · 29 Binary clock · 30 Binary quiz · 31 Game of Life · 32 QR code · 33 Robot pet · 34 Colour Simon (with cards) · 35 Wi-Fi treasure (hide and seek between robots) |

- An app keeps the safety rules of the robot (falls, low battery, USB alone, wheels in the air) but not the obstacle brake:
  avoidance, parking and following do their own. Apps that drive towards a wall stop at their set distance.
- A fall or a low battery stops the wheels but keeps the app open, with its measurements. Apps made to be carried or
  tipped (inclinometer, Wi-Fi map, lift alarm, dashboard, light logger...) do not count a tilt as a fall.
- An app stops the wheels when the Apps page is silent for 3 s (phone locked, out of range, page closed). Only the
  battery endurance test goes on without a phone.
- The robot does not switch off for "no use" while the Apps page is open.
- Battery endurance measures the cells also with USB plugged in. It keeps its last result (minutes, volts) after a power-off. The
  full table is lost: download the CSV before the robot switches off.
- Precise turns, radar, avoidance, and missions with a turn need the gyro (GY-521) and refuse to start without it.
- Photos (timelapse, guard) stay in the robot's memory, 20 at most, and are lost when it switches off: the microSD
  pins are used by the board.
- Settings that the apps change (wheel directions, *Wheels start turning at*, headlights) are the robot's own
  settings, so they are kept.
- Closing the Apps page, driving with the Drive pad, or starting a demo ends the running app.

**To check on the first robot**, in `neo_apps.h`:
- which way the GY-521 points (`IMU_STANDING`): the module stands across the robot, its chips to the rear. In the Inclinometer,
  the nose up must give a positive angle, the left side up a positive roll. If both are reversed, set it to 1. "Up" is measured
  by itself at the start;
- that the XL9535 interrupt reaches IO13: without it, the Emergency stop app shows `--` for the reaction time
  (the stop itself still works), and no button wakes the robot from its sleep on USB;
- the line follower, colour cards, colour hunt and card games: the thresholds depend on the floor and the light.

To try the page without a robot: copy the HTML between the two `NEOHTML` markers of `neo_apps_page.h` into a file
and open it in a browser with `?demo` at the end of the address. It then answers with made-up values.

## Safety

- Motors are off at start, and stop when no command arrives for 1 s or the connection drops.
- On USB alone the motors never turn.
- The robot brakes for obstacles (12 cm). A pressed bumper blocks that direction only, so you can drive away.
- It stops when it falls over, and when the weaker cell is at 3.3 V. At 3.1 V, or after 10 minutes without use, it switches off.
- The motors are 6 V types on up to 8.4 V: their average voltage is limited to 6 V (*Motor voltage limit*), so the speed is the same
  with full and nearly empty cells.
- All NeoPixels together stay under 900 mA on the cells and 150 mA on USB (`led_max_ma`, `led_max_ma_usb` in the YAML).
- There is no password on the web page, on updates or on the fallback network: anyone on the same network can drive the robot and see
  its camera.

## Different from v1

- Two cells: voltages, percentage and limits per cell, the weaker one decides. Values for each cell and for the 5 V supply.
- Power: held only while the cells feed the board. USB alone never drives the motors. The slide switch is in series with the button: on `OFF` the robot is always off, and the firmware cannot hold the power.
- 6 V motors: limited to 6 V, about 1.5 times the speed of v1 at the same *Speed* (calculated). The short moves of the demos are shortened to match.
- The riser is found by itself: two screens, one screen with both eyes, VL53L0X on the riser or on the nose.
- *Camera clock* for a long camera ribbon. Lights up to 900 mA.
- Colour hunt aims with the gyro. With v1's timed turns it swung from one side of the target to the other in the simulation.

## Servos

They need 50 Hz PWM, and all 16 PCA9685 channels share one frequency. *Servos on* therefore also slows the motor PWM
from 1.5 kHz to 50 Hz, and the motors run a little rougher. Leave it off without servos.

## If something is wrong

| | |
|---|---|
| **Missing parts** starts with "I2C bus:" | A wire of the bus is stuck, joined or without pull-up: [I²C guide of v1](https://github.com/abourdim/4wd_camera_robot_neo/blob/master/docs/troubleshooting/i2c_bus.md), same wires and same parts |
| Wheels do not turn, "USB only: motors off" | Cells in the right way round? Then hold POWER until three notes. Fuse F1? |
| Robot goes off when you let go of POWER | Hold it longer, until the four notes. If that does not help: ADS7830, R25, R26 |
| "Battery reads too high" | Not a v2 board, or a wrong resistor at R7, R17, R25 or R26 |
| A knob shows no value, or does not reach 0 and 100 | `./launch.sh board knobs` names the parts to check |
| No eyes, or only one | Riser plugged in while running: restart. Then `./launch.sh board eyes` |
| Eyes upside down, or left and right swapped | Switches in **Eyes and screens** |
| Wheels only hum at low speed | Raise *Wheels start turning at* |
| Drifts to one side with "Drive straight" on | A wheel is reversed: do the wheel setup again |
| No camera | *Camera: try again*, then check the ribbon cable |
| Stripes or broken pictures | *Camera clock* to 10 MHz |
| Restarts when the motors start | Weak cells: charge them |
| Video slow, or the page is lost far from the router | Look at the signal in the app *Wi-Fi signal map*. Below −70 dBm it is weak: go closer, or fix an [external antenna](../docs/design.md#external-antenna) |

## Files

| File | |
|---|---|
| `4wd_camera_robot_neo_v2.yaml` | Pins, web page, settings |
| `neo_board.h` | Motors, servos, buttons, knobs, power, cells, which riser, gyro, HC-SR04P |
| `neo_robot.h` | Driving, safety, demos |
| `neo_lights.h`, `neo_eyes.h`, `neo_ui.h` | NeoPixels, eyes, screens |
| `neo_vision.h`, `neo_games.h` | Camera picture; Turtle, Morse, Simon |
| `neo_apps.h`, `neo_apps_page.h` | The 35 apps and their page |
| `page.js`, `help.js`, `drive.js`, `studio.js` | The web page: tabs, languages and panels; help; Drive pad and Apps button; Studio |
| `make_web_js.py`, `web_page.js` | Joins them with ESPHome's page; the result (do not edit) |
| `launch.sh` | Everything from the command line |
| `*_test.*` | The board tests |
| `secrets.yaml` | Your Wi-Fi, written by `launch.sh robot wifi`. Not in git |

The chain of the 24 NeoPixels is shorter than on v1 and has another order; `neopixel_test.yaml` lists it. The table `CHAIN` in `neo_lights.h` translates it, so all light effects look the same as on v1.
