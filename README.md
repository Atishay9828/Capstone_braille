# Braillix

Braillix is a capstone project for accessible mathematics. It combines an offline-capable
classroom app with a separately demonstrated, 3D-printed single-cell refreshable Braille display.
The display uses an ESP32 and one stepper motor to move six dots through a 64-state cam.

## Live demos

| Classroom frontend | Hardware mechanism |
|:--:|:--:|
| [<img src="frontend/docs/shots/board-hero.jpeg" alt="Screenshot of the Braillix classroom frontend" width="100%">](https://braillix.vercel.app) | [<img src="docs/img/mechanism.png" alt="3D render of the Braillix refreshable Braille cell mechanism" width="100%">](https://mridulnegi2005.github.io/Capstone/) |
| [Open the live classroom app](https://braillix.vercel.app) | [Open the live hardware simulator](https://mridulnegi2005.github.io/Capstone/) |

## What works as of 5 December 2026

| Component | Demonstrated or tested | Limits |
| --- | --- | --- |
| Classroom app | Typed, photographed and handwritten maths; teacher confirmation of recognised input; Nemeth maths, Grade 1 English, Bharati Hindi, speech and virtual Braille. Works offline after the first successful load and asset caching. | USB/Wi-Fi transport, physical-style navigation buttons and two-pod mirroring were exercised with virtual pods. The app does **not** drive the current physical cell. Handwritten Hindi and Grade 2 English contractions are unsupported. |
| Mechanism simulator and tactile prototype | The separate mechanism simulator controlled the ESP32 over USB and the single cell displayed tactile letters. Dots returned without manual assistance in the demo. | No Hall sensor was fitted. The prototype needed repeated recalibration. Dot lift is nominally 0.5 mm; all 64 physical patterns, refresh timing, endurance and reader usability have not been verified. The exact demo firmware and simulator build were not recorded. |
| Python API | Earlier FastAPI prototype with translation, OCR endpoints and in-memory WebSocket classroom sessions. | The submitted frontend does not use it. Its OCR tests used mocks, its cam HAL is unimplemented and database schema setup does not establish session persistence. |

**Source repositories:** [Shaurya's classroom app](https://github.com/SHV27/braillix)
([submitted revision](https://github.com/SHV27/braillix/commit/5206eab82770f22389fa305010f2a17b7466ddac)) and
[Mridul's hardware and simulator](https://github.com/MridulNegi2005/Capstone)
([reviewed hardware snapshot](https://github.com/MridulNegi2005/Capstone/tree/39cd3d1a4e034f84f92ae52f1b664c35c324d999)). This repository keeps
the earlier imported copies. The hardware snapshot is a source reference, not proof of the
exact firmware flashed to the demonstration unit or the version running on GitHub Pages.

**Verification:** The 4 December classroom-app rerun passed **727/727 unit tests**, including
**232 curriculum translation and readback cases across 27 topics**. The **101 browser journeys**
are August evidence. These results do not measure OCR accuracy or reader usability.
The earlier school visit provided qualitative concept feedback, not a test of the submitted app.

## Software components

### Frontend classroom app (`frontend/`)

The React and TypeScript app provides a teacher-facing lesson blackboard. The teacher can review
recognised content before putting it on the board and use speech and virtual Braille to navigate
the lesson. FormulaNet handles mathematical recognition and Tesseract.js handles printed English
and Hindi. Recognition and lesson translation run locally after the required assets are cached.

The frontend was imported with its commit history from [SHV27/braillix](https://github.com/SHV27/braillix/commit/5206eab82770f22389fa305010f2a17b7466ddac). It uses Node.js 20.19 or newer. To run it:

```bash
cd frontend
npm install
npm run fetch:model                 # one-time download of the math recognition model
node tools/fetch-tesseract-langs.mjs # one-time download of English and Hindi OCR data
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). For architecture,
feature details, optional pod simulation, and all frontend commands, see
[`frontend/README.md`](frontend/README.md) and [`frontend/ARCHITECTURE.md`](frontend/ARCHITECTURE.md).

### Earlier backend prototype (`backend/`)

The Python service is built with FastAPI. It provides:

- Text and LaTeX mathematics translation to Braille, including converted cam-angle data.
- Image and PDF OCR endpoints for extracting lesson content and converting images to Braille.
- Classroom sessions with teacher and student WebSocket connections.
- A health endpoint and interactive API documentation.

SQLite schema initialisation is present, but classroom sessions in this prototype are kept in memory. Translation depends on the
system `liblouis` library and its tables. On Linux or macOS, the setup helper installs that
library, creates a virtual environment, and installs the Python dependencies:

```bash
bash scripts/setup.sh
source .venv/bin/activate
make dev
```

The service listens on `http://localhost:8000`; interactive documentation is at
[`/docs`](http://localhost:8000/docs). Main routes include `POST /translate`,
`POST /translate-math`, `POST /translate/cam-angles`, `POST /ocr/image`,
`POST /ocr/image-to-braille`, `POST /ocr/process-pdf`, `POST /classroom/sessions`, and the
`/classroom/teacher/{code}` and `/classroom/student/{code}` WebSocket routes. Starting without
`liblouis` is possible, but translation endpoints that need it report that the dependency is
unavailable. The setup helper currently supports Linux and macOS; on other systems install
`liblouis` and its tables manually before installing `requirements.txt` and running `make dev`.

### Hardware and simulator

This repository retains an earlier CAD, firmware and simulator import in `cad/`, `firmware/`,
`hal/` and `sim/`. For the newer docked hardware, see [print files and CAD](https://github.com/MridulNegi2005/Capstone/tree/39cd3d1a4e034f84f92ae52f1b664c35c324d999/hardware),
the [hardware design record](https://github.com/MridulNegi2005/Capstone/blob/39cd3d1a4e034f84f92ae52f1b664c35c324d999/docs/HARDWARE_DESIGN.md), and the [bench Wi-Fi firmware source](https://github.com/MridulNegi2005/Capstone/tree/39cd3d1a4e034f84f92ae52f1b664c35c324d999/firmware/bench_wifi)
in Mridul's repository. The newer wiring uses an ESP32, PCA9306 level shifter, MCP23017 I/O expander,
ULN2003 driver and 28BYJ-48 motor. Do not use the older direct-GPIO wiring below for that I²C build.

The [classroom pod protocol](frontend/docs/PROTOCOL.md) is a separate interface from the
demonstrated USB path. A future adapter must frame the expected serial command and map the
app's dot bits to the device's track-state order; the inspected serial firmware converts that
track state to the Gray-code cam slice itself.

## How the mechanism works

The heart of the device is a **cam disc**. A cam is a shaped part that converts
rotation into linear movement.

### The disc

The disc carries six circular **tracks**. One track drives one dot. Each track has
high sections and low sections around its circumference.

The disc turns to 64 angular positions. Each position is one **slice**. Each slice
carries one of the 64 dot patterns.

### The follower

A **linkage** rests on each track. The linkage is a rigid crank. Its **foot** sits
on the track. Its other end carries the braille dot.

![The mechanism](docs/img/mechanism.png)

*The cam disc below, the six linkages above it, and the reading surface on top.
One linkage is gold. Its foot stands on a high section of its track, so its dot is
raised. The other five are down. The comb and the enclosure are left out of this
view.*

When the foot meets a high section, the linkage moves up. The dot rises above the
reading surface. When the foot meets a low section, the linkage moves down. The
dot becomes flush with the surface.

A return spring holds each linkage down against the disc.

### One motor for six dots

The six tracks turn together, because they are on one disc. One rotation of the
motor therefore sets all six dots at once. This removes the need for six
actuators.

The motor is a 28BYJ-48 stepper. It makes 4096 steps for each revolution. One
slice is 64 steps. The firmware turns the motor to the slice that holds the wanted
pattern.

### The guide

The foot rests on the disc. It does not clamp to it. A rotating disc therefore
drags the linkage sideways. A **comb** stops this. The comb is a fixed plate above
the disc. It has one closed pocket for each foot. The linkage slides up and down
in its pocket, and it cannot turn.

### Gray order

The slices do not carry the patterns in counting order. They carry them in **Gray
order**. In Gray order, two neighbour slices differ by exactly one bit. Only one
dot therefore moves for each step of the disc.

This gives two results. The dots do not flicker as much between letters. The motor
also lifts one dot at a time, not six, so it needs less torque.

The cam, the firmware and the simulator all share this order. All three must agree.

### Homing

The mechanical design allows a magnet and Hall sensor to establish the zero position.
The demonstrated unit did not have the Hall sensor fitted and required repeated recalibration.

---

## Repository layout

    Capstone/
    |
    +-- frontend/                    browser app and classroom interface
    |   +-- app/                      React + TypeScript lesson experience
    +-- backend/                     API, OCR, translation, and classroom services
    +-- hal/                          boundary between software and the display
    +-- cad/                        the design
    |   +-- scad/                   OpenSCAD source, 35 files. This IS the design.
    |   |   +-- mech_layout.scad        every shared dimension lives here
    |   |   +-- braille_cam.scad        the cam disc and its six tracks
    |   |   +-- linkage.scad            the six followers
    |   |   +-- linkage_comb.scad       the guide that stops them turning
    |   |   +-- outer_box.scad          the enclosure
    |   |   +-- base_plate.scad         holds the motor and the cam
    |   |   +-- mid_plate.scad          the motor shelf
    |   |   +-- top_plate.scad          the reading surface
    |   |   +-- dot_insert.scad         resin tile, six dot holes
    |   |   +-- esp32_pod_*.scad        housing for the controller
    |   +-- stl/                    meshes exported from scad/. Print these.
    |   +-- dxf/                    2D outlines
    |   +-- models/                 third-party component models
    |
    +-- firmware/                   firmware snapshots
    |   +-- braille_cell/
    |   |   +-- braille_cell.ino        legacy direct-GPIO sketch
    |   +-- breadboard_test/            earlier bring-up sketch
    |   +-- braille_mapping.py          text to dot patterns
    |   +-- braille_converter.py
    |
    +-- sim/                        the simulator
    |   +-- 3d/
    |   |   +-- index.html              the page
    |   |   +-- app.js                  cam maths and animation
    |   |   +-- braillix.glb            the 3D model
    |   |   +-- vendor/                 a local copy of Three.js
    |   +-- braillix_params.json        the CAD-to-software bridge
    |   +-- extract_params.py           writes that file from the OpenSCAD source
    |
    +-- printing/                   getting parts made
    |   +-- orca/                       slicer profiles and the slice script
    |   +-- gcode_kobra_neo_checked/    released G-code
    |   +-- gcode_HOLD_*/               G-code held back, fit not yet proven
    |
    +-- docs/                       the engineering record, 32 notes
    |   +-- BRAILLE_READABILITY.md      measured against braille standards
    |   +-- MEASUREMENTS_NEEDED.md      every measurement, in plain words
    |   +-- BREADBOARD_STEP_BY_STEP.md  the wiring, one wire at a time
    |   +-- PRINT_DAY_MONDAY.md         the print procedure
    |   +-- MULTICELL_ARCHITECTURE.md   how to reach more than one cell
    |   +-- img/                        images used by this README
    |
    +-- tools/
    |   +-- validate_print_assets.py    checks meshes and G-code before release
    |
    +-- renders/                    images, and the scripts that make them
    +-- print_batch/                files prepared for a print shop
    +-- _archive/                   superseded work, kept for history

---

## Key files

### Design

The tree above names each part. Three of them need a word of explanation.

- **`cad/scad/mech_layout.scad`** is the single source of truth. Dot positions, the
  vertical stack, spring sizes and arm geometry live here, and every other file
  includes it. Change a number here, and every part follows. A dimension copied
  into a second file has caused real errors in this project, so nothing is copied.
- **`cad/scad/linkage.scad`** builds all six followers at once. Each one has a
  different arm length, because each foot sits on a different track.
- **`cad/scad/dot_insert.scad`** builds a small resin tile. It carries the six dot
  holes and the six spring pockets. Those features are too fine for an FDM printer,
  so they move out of the top plate and into one small part.

### Firmware

- **`firmware/braille_cell/braille_cell.ino`** is the current sketch. Type a letter
  into the Serial Monitor, and the cam turns to that letter.
- **`firmware/braille_mapping.py`** and **`braille_converter.py`** convert text to
  dot patterns on a computer.

### Simulator

- **`sim/3d/index.html`** and **`sim/3d/app.js`** are the simulator. The app reads
  the cam profile from the parameter file, and drives a 3D model with it.
- **`sim/braillix_params.json`** is the bridge between the CAD and the software.
  `sim/extract_params.py` writes it from the OpenSCAD source.

### Checks

- **`tools/validate_print_assets.py`** checks the printable files. It confirms that
  each mesh is closed, and that each G-code file matches the mesh it came from.
- **`printing/orca/slice_kobra_neo_checked.sh`** makes the G-code, and runs those
  checks.

### Documentation

The `docs/` directory holds the engineering record. These files are the most
useful:

- `BRAILLE_READABILITY.md` compares the design against braille standards.
- `MEASUREMENTS_NEEDED.md` lists every measurement, in plain words.
- `BREADBOARD_STEP_BY_STEP.md` gives the wiring, one wire at a time.
- `PRINT_DAY_MONDAY.md` gives the print procedure.
- `MULTICELL_ARCHITECTURE.md` studies how to reach more than one cell.

---

## Legacy hardware reference

| Part | Detail |
|---|---|
| Controller | ESP32 DevKit, 30 pins, USB-C |
| Motor | 28BYJ-48 stepper, 5 V |
| Driver | ULN2003 module |
| Sensor option | A3144 Hall sensor for homing; not fitted on the demonstrated cell |
| Power | 5 V supply, or the USB cable for a bench test |
| Printed parts | PETG for the enclosure, resin for the cam and the linkages |

---

## Build and run the legacy local snapshot

These instructions refer to the older direct-GPIO prototype and browser simulator in
this repository. For the newer docked hardware, use the upstream hardware guide linked above.
The Hall wiring and automatic homing below apply only if that sensor is fitted.

### 1. Connect the electronics (legacy direct-GPIO prototype)

Disconnect all power first. Then make these connections.

| From | To |
|---|---|
| ESP32 `GPIO 18` | ULN2003 `IN1` |
| ESP32 `GPIO 19` | ULN2003 `IN2` |
| ESP32 `GPIO 21` | ULN2003 `IN3` |
| ESP32 `GPIO 22` | ULN2003 `IN4` |
| ESP32 `GND` | ULN2003 `-` |
| ESP32 `5V` | ULN2003 `+` |
| Hall sensor `AO` | ESP32 `GPIO 34` |
| Hall sensor `VCC` | ESP32 `3V3` |
| Hall sensor `GND` | ESP32 `GND` |

Push the motor plug into the socket on the ULN2003 module. The plug fits one way.

Two warnings apply:

- The ground connection between the ESP32 and the driver is essential. Without it,
  the driver cannot read the control signals.
- Connect the hall sensor to `3V3`, not to `5V`. A 5 V signal on `GPIO 34` damages
  the ESP32.

An external 5 V supply is optional for a bench test. The USB cable gives enough
current for one motor. Do not connect an external supply and the USB cable to the
same rail.

### 2. Prepare the Arduino IDE

1. Install the Arduino IDE.
2. Open **File > Preferences**.
3. Add this URL to **Additional boards manager URLs**:
   `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
4. Open **Tools > Board > Boards Manager**.
5. Search for `esp32`. Install the Espressif package.
6. Open **Tools > Manage Libraries**.
7. Search for `AccelStepper`. Install it.

### 3. Set the board options

Open the **Tools** menu. Set these options.

| Option | Value |
|---|---|
| Board | ESP32 Dev Module |
| Port | your COM port, or your `/dev/tty` port |
| Partition Scheme | **Huge APP (3MB No OTA/1MB SPIFFS)** |

The partition scheme matters. The default scheme gives the sketch 1.25 MB only.
The sketch needs more, because it includes the WiFi stack and the Bluetooth stack.
The `Huge APP` scheme gives 3 MB. The sketch does not use a filesystem, and it does
not use wireless upload, so this scheme costs nothing.

### 4. Flash the firmware

1. Open `firmware/braille_cell/braille_cell.ino`.
2. Press **Upload**.
3. Hold the **BOOT** button if the upload stops at `Connecting...`.
4. Open **Tools > Serial Monitor**.
5. Set the speed to **115200 baud**.
6. Set the line ending to **Newline**.

### 5. Drive the cell

The board searches for the homing magnet at start. It reports that no magnet is
present when no disc is on the shaft. This report is correct, and motion still
works.

Type a letter or a word, and press Enter. The motor turns to each character.

These commands are also available:

| Command | Action |
|---|---|
| `!spin` | Turn one full revolution |
| `!home` | Search for the homing magnet again |
| `!zero` | Set the current position to zero |
| `!hall` | Print the hall sensor reading |
| `!speed V A` | Set the maximum speed and the acceleration |
| `!gap MS` | Set the pause between letters |

The sketch also defines an access point name and password near the top of the
file. Change both values before any public demonstration.

### 6. Rebuild the printable files

Install OpenSCAD to change the design. Then export a part:

    openscad -o cad/stl/braille_cam.stl cad/scad/braille_cam.scad

Check every printable file:

    python tools/validate_print_assets.py --skip-gcode

### 6b. Rebuild the images in this file

Both pictures come from the CAD, not from a drawing program. Regenerate them after
any change to the mechanism, or they become wrong without any warning.

    cd renders
    openscad -D only=\"cam\"           -o /tmp/b/cam.stl           readme_mechanism.scad
    openscad -D only=\"linkages_down\" -o /tmp/b/linkages_down.stl readme_mechanism.scad
    openscad -D only=\"linkage_up\"    -o /tmp/b/linkage_up.stl    readme_mechanism.scad
    openscad -D only=\"insert\"        -o /tmp/b/insert.stl        readme_mechanism.scad

    blender -b -P blender_mechanism.py -- /tmp/b ../docs/img/mechanism.png 220 0 hero
    blender -b -P blender_mechanism.py -- /tmp/b ../docs/img/dot_raised.png 220 0 dot

The Blender step uses the GPU if one is present. It falls back to the processor
otherwise, and takes longer.

### 7. Run the simulator on your own machine

The simulator needs a web server. A browser blocks the 3D model over a `file://`
address.

    cd sim/3d
    python -m http.server 8777

Then open `http://localhost:8777/`.

---

## Next steps

- Verify the classroom-to-cell adapter on the assembled hardware.
- Make homing repeatable and record results for all 64 physical patterns.
- Measure dot lift, refresh time and endurance, then evaluate reading with Braille users.
