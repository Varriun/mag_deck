# mag_deck carrier board (KiCad)

Carrier board built around a **Seeed Studio XIAO RP2040** module. There's no custom silicon: the RP2040 runs the firmware, and this board is the hardware around it.

- **Trackpads:** 2x Cirque GlidePoint (Pinnacle) modules, each on its own I2C bus + data-ready line
- **Buttons:** ~14 digital inputs through an I2C I/O expander
- **Triggers:** analog (Hall sensor + magnet), with a bumper-switch footprint as a fallback
- **Phone link:** pull-out male USB-C plug -> XIAO's USB-C socket (USB 2.0 HID)

Design decisions and the pin plan are tracked in the project notes and will be summarized here as the schematic firms up.

## Libraries
Project-specific libraries live in `lib/` and are referenced as `${KIPRJMOD}/lib/...`, so a fresh clone opens with no missing parts.
- XIAO symbol and footprint: copied from Seeed's [OPL_Kicad_Library](https://github.com/Seeed-Studio/OPL_Kicad_Library)
