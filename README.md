# Meteor Mess

An arcade space-defense game written in **Motorola 6809 assembly language** for the **TRS-80 Color Computer (CoCo 1, 2, and 3)**, inspired by *Astroblast*.

Defend your base from falling meteors, homing pulsars, spinners, and bomb-dropping UFOs across five escalating difficulty levels—complete with double-buffered `SG12` semi-graphics, 6-bit DAC sound effects, and disk-based high score persistence.

---

## Features & Technical Highlights

* **Graphics Mode:** `SG12` Semi-Graphics (`64 × 96` resolution, 8 colors) with VSYNC-synchronized double buffering (`Screen1Loc` at `$0E00` and `Screen2Loc` at `$1A00`).
* **High-Speed Sprite Rendering:** Uses stack-blasting (`puls` / `pshu`) and even/odd horizontal sub-byte sprite tables for smooth, flicker-free animation.
* **Physics & Progression:** 16-bit fixed-point `8.8` sub-pixel positioning/velocities, 4-byte BCD scoring (`daa`), extra lives every `1,000` points, and dynamic difficulty scaling across 5 levels (Levels `0`–`4`).
* **Persistent High Scores:** Automatically reads and writes the top 3 high scores (`HISCORES.DAT`) directly to Drive 0, Track 34, Sector 10 (`mm.dsk`), and registers the sector in the DECB Granule Allocation Table and Directory.
* **CoCo 3 Monitor Selection:** Automatically detects a CoCo 3 ROM (`$FFFE == $8C`) at startup and prompts to choose **RGB (`R`)** or **Composite (`C`)** palette mode.

---

## Controls

### Title Screen
* **Fire / `Space`:** Start a new game
* **`C`:** Open the Controls & Options menu
* **`H`:** View the High Scores table
* **`1`–`5`:** Select starting difficulty level (`0`–`4`)

### Controls Menu (`C`)
* **Up / Down Arrows (or Joystick Left / Right):** Select control scheme:
  1. **Analog Joystick** *(default)*
  2. **Digital Joystick**
  3. **Keyboard**
* **`A`:** Toggle **Autofire** (`ON` / `OFF`)
* **`Enter` / `Space` / Fire:** Save settings and return to Title Screen

### In-Game Controls

| Action | Analog / Digital Joystick | Keyboard |
| :--- | :--- | :--- |
| **Move Left / Right** | Joystick X-Axis | `Left` / `Right` Arrow Keys |
| **Fire Laser** | Button 1 | `Spacebar` |
| **Toggle Base Speed** *(Digital / Keyboard)* | Button 2 | `Up` Arrow Key |

---

## Scoring & Enemies

| Target / Event | Level 0 | Level 1 | Level 2 | Level 3 | Level 4 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Big Rock** *(splits into 2 Small Rocks)* | +10 | +20 | +30 | +40 | +50 |
| **Small Rock** | +20 | +40 | +60 | +80 | +100 |
| **Spinner** *(instant loss of life if it lands)* | +40 | +80 | +120 | +160 | +200 |
| **Pulsar** *(tracks player horizontally)* | +80 | +160 | +240 | +320 | +400 |
| **UFO** *(appears Level 1+, drops bombs)* | — | +50 | +200 | +400 | +500 |
| **Big Rock Hits Ground** | −5 | −10 | −15 | −20 | −25 |
| **Small Rock Hits Ground** | −10 | −20 | −30 | −40 | −50 |
| **Player Base Hit** | −100 | −200 | −300 | −400 | −500 |

* **Level Thresholds:** `1,000` (Level 1), `5,000` (Level 2), `20,000` (Level 3), `50,000` (Level 4). Dropping below a threshold steps the difficulty back down.
* **Extra Lives:** Awarded every `1,000` points (up to 99 lives; player starts with 10 lives).

---

## Building & Assembling from Source

### Prerequisites
1. **[LWTOOLS (`lwasm`)](http://l-w.ca):** Motorola 6809 cross-assembler (`--6809 --6800compat --format=decb`).
2. **[ToolShed (`decb`)](https://sourceforge.net):** Disk image utility to create `mm.dsk` and copy the compiled binary and BASIC files onto it.
3. **CoCo Emulator (Optional for testing):** [MAME](https://mamedev.org), [VCC](https://github.com), or [XRoar](https://6809.org.uk).

### Manual Command-Line Assembly
From the source directory, assemble the main source file into a Disk Extended Color BASIC binary:

```bat
lwasm METEOR.asm --6809 --list --symbols --6800compat --output=MM.BIN --format=decb --includedir=.
```

### Building the Disk Image (`mm.dsk`)
Use ToolShed (`decb`) to create a standard 35-track single-sided DECB disk image (`mm.dsk`), copy and tokenize the BASIC programs (`MM.BAS` and `ERASEHS.BAS`), and copy the compiled machine-language binary (`MM.BIN`):

```bat
decb dskini -3 mm.dsk
decb copy -0 -t -r MM.BAS mm.dsk,MM.BAS
decb copy -0 -t -r ERASEHS.BAS mm.dsk,ERASEHS.BAS
decb copy -2 -b -r MM.BIN mm.dsk,MM.BIN
```

### Using the Included Windows Build Script (`assem.bat`)
The repository includes `assem.bat`, which assembles the source, writes the game files to `mm.dsk`, and launches the selected emulator:

1. Edit the tool and directory paths at the top of `assem.bat` (`LWTOOLS_PATH`, `TOOLSHED_PATH`, `MAME_PATH` / `VCC_PATH` / `XROAR_PATH`, `DISKETTE_PATH`, and `CODE_PATH`).
2. Run from Command Prompt:
   ```bat
   :: Assemble only
   assem.bat meteor

   :: Assemble, copy to mm.dsk, and launch in MAME (coco, coco2, coco2b, or coco3)
   assem.bat meteor coco2b
   assem.bat meteor coco3 -rgb

   :: Assemble and launch in VCC or XRoar
   assem.bat meteor vcc
   assem.bat meteor xroar
   ```

### Running on Real Hardware or Emulator
With `mm.dsk` mounted in Drive 0 (`DRIVE 0`), run the loader from Disk Extended Color BASIC (or load the binary directly):

```basic
RUN "MM"
```
*(Or load and execute the machine-language binary directly with `LOADM "MM":EXEC`.)*

### Disk & High Score Persistence (`disk.asm`)
* **Automatic Disk Initialization:** On startup, `ReadScores` checks **Drive 0, Track 34, Sector 10** for the `"MM"` (`$4D4D`) header signature.
* **DECB Directory & GAT Registration:** If no high-score sector exists yet on the disk, the game automatically marks Granule `$43` as used in the Disk BASIC **Granule Allocation Table (Track 17, Sector 2)** and writes a `HISCORES.DAT` file entry into the **Directory (Track 17, Sector 3)** so Disk Extended Color BASIC will not overwrite the high scores.
* **Resetting High Scores:** Run `RUN "ERASEHS"` from Disk Extended Color BASIC to clear the saved high scores on `mm.dsk`.
* **Drive 0 Requirement:** Because `ReadScores` and `WriteScores` call the DECB disk I/O vector (`[$C004]`) directly on **Drive 0**, make sure a formatted `.dsk` image (such as `mm.dsk`) is mounted in Drive 0 with write-protection disabled before running.

---

## Project Structure

| File | Description |
| :--- | :--- |
| `assem.bat` | Windows build script to assemble `METEOR.asm`, update `mm.dsk`, and launch an emulator |
| `MM.BAS` | Disk Extended Color BASIC loader that displays the loading screen and executes `MM.BIN` (`LOADM"MM":EXEC`) |
| `ERASEHS.BAS` | Disk Extended Color BASIC utility to clear/reset saved high scores on `mm.dsk` |
| `meteor.asm` *(main)* | Master `INCLUDE` file tying all assembly modules together |
| `objects.asm` | Constants, game state bitmasks, and `STRUCT` definitions (`BigRock`, `SmallRock`, `Shot`, `Bomb`, `Spinner`) |
| `directpage.asm` | Direct Page (`$2600`) zero-overhead variables, timers, and object pointers |
| `start.asm` | Entry point, main state machine (`Normal`, `Exploding`, `Wait`, `GameOver`, `TitleScreen`, `ControlScreen`, `HighScoreScreen`, `HighScoreEntry`, `Monitor`) |
| `screen.asm` | `SG12` VDG/SAM video setup, VSYNC page flipping, and fast stack-based screen clearing |
| `interrupts.asm` | 60Hz NTSC / 50Hz PAL VSYNC IRQ setup and acknowledgment (`$010D` vector) |
| `base.asm` | Player base rendering, movement, explosion trigger, and collision detection |
| `shot.asm` | Player laser movement, rendering, and hit detection against all enemies |
| `bigrock.asm` / `smallrock.asm` | Meteor spawning, movement, screen-bottom clipping, and split/explosion debris |
| `spinner.asm` | Animated spinner enemy logic and bottom-landing detection |
| `pulsar.asm` | Homing pulsar enemy AI and 4-frame animation |
| `ufo.asm` / `bomb.asm` | Level 1+ saucer movement, edge clipping, and bomb dropping |
| `mountain.asm` | Level-colored background mountain ridge renderer |
| `score.asm` / `numbers.asm` | 4-byte BCD score arithmetic, extra life awards, level progression, and HUD digits |
| `letters.asm` / `title.asm` | `3×5` font renderer and custom multicolor `SG12` title/menu banners |
| `input.asm` | Analog/digital joystick successive-approximation ADC (`$FF00`/`$FF20`) and keyboard matrix scanning |
| `sound.asm` | 6-bit DAC (`$FF20`) sound effect synthesizer |
| `level.asm` | Per-level point tables, velocity tables, spawn rates, and mountain colors |
| `random.asm` | Fast 8-bit pseudo-random number generator |
| `disk.asm` | Direct DECB disk controller (`[$C004]`) routines for reading/writing `HISCORES.DAT` |
| `addressoffset.asm` / `absolutevalue.asm` | `SG12` screen coordinate-to-address math and 8-bit absolute value helpers |
| `end.asm` | Program `END Start` execution vector |