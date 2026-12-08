# Repository layout

Why the repository is split into these folders and what goes in each one. The folder list comes from issue #2.

## Why these folders

Each folder maps to a different tool and a different life cycle:

| Folder | Tooling | What it is | Why it is separate |
|---|---|---|---|
| `firmware/` | Rust `no_std`, Embassy, espflash | Code that runs inside the ESP32-C3 | Different target and toolchain; cannot live in the same workspace (see [rust-targets-toolchain-std.md](rust-targets-toolchain-std.md)) |
| `server/` | Rust on the PC | Backend | Runs 24/7 and deploys to stg |
| `ai/` | Python, PyTorch | Model training pipeline | Produces a quantized model for the firmware |
| `analysis/` | Python, ObsPy | Scientific data analysis | Exploration and comparison with JMA; produces conclusions, not a product |
| `web/` | Frontend | Dashboard | Its own build |
| `cad/` | FreeCAD / Fusion | 3D models of the sensor case | Hardware files, not code |
| `pcb/` | KiCad | Printed circuit board | Hardware files, not code |
| `docs/` | Markdown | Project doc, journal and notes | Documentation |

The split matches the "Area" checkboxes in the PR template and the issue labels (firmware, ai, analysis, hardware...).

**Why a single repository (monorepo):** when the message format or the exported model changes, firmware, server and AI change in the same PR, so nothing gets out of sync. CI can also run only what changed, filtering by folder.

## `firmware/` vs `server/`

The firmware runs on the hardware; the server runs on the PC. They do different jobs:

| firmware (on the sensor) | server (on the PC) |
|---|---|
| Reads the accelerometer ~100 times per second | Receives messages from the 5 sensors |
| Filters the signal and runs STA/LTA | Stores them in the database |
| Runs the AI model (earthquake or noise?) | Cross-checks the 5 sensors: just one, or all of them? |
| Syncs the clock and connects to Wi-Fi | Computes epicenter and magnitude |
| **Builds and sends the message** | **Reads the message** |
| | Sends the alert to the phone and the dashboard |

The shared part is small: the **message format**, some **constants** (such as the sampling rate) and possibly the **detector**, if the server wants to reprocess data. That part goes into a shared library.

## `pcb/`: printed circuit board

A PCB (*printed circuit board*) is the green board the components are soldered onto.

- **Phases 0 to 5:** ESP32-C3 DevKit on a breadboard, with the accelerometer connected by jumper wires. It works, but it is fragile.
- **Phase 6:** design a custom board in **KiCad** :
  1. **schematic**: what connects to what;
  2. **layout**: where each component and each copper trace goes;
  3. export **Gerber** files and send them to a manufacturer (for example, JLCPCB), which ships back finished boards.

The `pcb/` folder holds the KiCad project.

## `cad/`: sensor case

3D models of the sensor case: source files from the CAD program and the exported `.stl` files for the 3D printer.

## `analysis/`: the science side

Python notebooks and scripts that **answer questions**:

- **What does a real earthquake look like?** Download real seismograms from seismic networks through **FDSN** (a standard web API used by networks such as NIED and IRIS) with the **ObsPy** library. Pick the arrival of the **P wave** (fast and weak) and the **S wave** (slow and destructive). Issue #12.
- **How much noise does the sensor pick up?** Plots of people walking, doors slamming, trucks on the street.
- **Did the system warn in time?** Phase 5: compare detections with official JMA data (time, intensity, epicenter).

Difference from `ai/`:

- **`analysis/`** produces **knowledge**: plots, numbers, conclusions for the report. It also helps build the training data.
- **`ai/`** produces **an artifact**: the trained, quantized model that runs inside the firmware.


Things to watch later:

1. **Old sensors in the field.** Changing the struct means reflashing the firmware on all 5 sensors. A `version: u8` field in the message lets the server know which format is arriving.
2. **One format per hop.** From sensor to server, a compact binary format such as **postcard** (works in `no_std` and is much smaller than JSON). From server to `web/`, JSON.
