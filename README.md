This file is intended as a quick overview of what’s included in this project and how to get started.

---

CONTENTS

This pack includes:

* CAD files and STL files for the hopper, display mount, and drop gate assembly
* Firmware for the ESP32 controller
* Firmware for the Nextion display

These are the same components and files currently used in my own working brass annealer.

---

FIRMWARE SETUP

ESP32:

* Flash using Arduino IDE or a similar tool
* Ensure all required libraries are installed before uploading

Nextion Display:

1. Copy the display firmware file onto an SD card
2. Insert the SD card into the display
3. Power on the display (it will automatically install the firmware)
4. Once complete, power off and remove the SD card

After this, the display should communicate properly with the ESP32 running the annealer firmware.

NOTE: I plan to include a wiring/pinout diagram for the ESP32 in the future to make setup easier.

---

HARDWARE NOTES

* Requires a mix of metric fasteners ranging from approximately M2 through M6

* Various types are used, including:

  * Button head
  * Socket head cap screws
  * Countersunk (conical seat) screws

* The design uses a **NEMA 17 stepper motor** (not NEMA 23 as originally stated in an earlier Reddit post)

---

PROJECT NOTES

I don’t have a ton of free time, but I wanted to get these files out so others can start using, modifying, or improving the design.

This is an open, evolving project—expect to make adjustments depending on your specific setup.

---

RESOURCES

Reddit post (build overview + discussion):
https://www.reddit.com/r/reloading/s/pXrVtSpmpd

---

PROJECT OVERVIEW (FROM REDDIT POST)

This is a fully custom, ground-up hopper-style induction annealer built around an ESP32.

Key features:

* Custom-written control firmware and touchscreen UI
* Packaged inside a repurposed micro-ATX PC case
* 3D-printed functional components
* Stepper-driven case feeding system with hall-effect indexing
* Adjustable drop gate using M6 lead screw design
* Liquid-cooled induction coil with temperature monitoring and auto-pause
* Up to 6 programmable annealing profiles
* Adjustable cycle timing down to 0.01 seconds
* Batch counter with real-time progress tracking

Safety features include:

* Coolant temperature interlock
* 30A breaker on induction board input
* Emergency stop (cuts SSR trigger + stops cycle)
* 15A fast-blow fuse on main power input

Current status:

* System is operating reliably
* Hopper capacity: 100+ cases
* Cooling system performing well under initial testing
* Induction coil design is functional but not yet optimized

Planned improvements:

* More efficient induction coil design
* Additional documentation (wiring diagrams, etc.)

---
