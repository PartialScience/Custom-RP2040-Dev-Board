# Custom RP2040 Dev Board

A minimal RP2040 microcontroller board with on-board flash, crystal, regulator,
and USB. This was the first PCB I designed end-to-end and had manufactured --
the goal was to learn the full toolchain (schematic capture, layout,
fabrication, paste-and-reflow assembly) on a small but non-trivial board, so
the design is intentionally close to the Raspberry Pi reference application.

## Design

| Block | Part |
| --- | --- |
| MCU | Raspberry Pi **RP2040** (QFN-56) |
| Flash | Winbond **W25Q128JVSIM** -- 128 Mbit / 16 MB QSPI NOR |
| Crystal | Abracon **ABM8-272-T3** -- 12 MHz, 10 pF, 30 ppm |
| Regulator | onsemi **NCP1117-3.3** (SOT-223) -- 5 V → 3.3 V |
| USB | Hirose **ZX62D-B-5PA8** micro-B receptacle |

R4/R5 (27 Ω) are the USB D+/D− series terminations and C15/C16 (15 pF) form
the crystal load network. Bulk and decoupling are split between 0402 100 nF /
1 µF parts on the rails and 0805 10 µF tantalum-equivalent caps near the
regulator and the USB input.

See [`RP2040 Test/RP2040 Board BOM.csv`](RP2040%20Test/RP2040%20Board%20BOM.csv)
for the full bill of materials.

## Assembly

The board was assembled by hand using stencil-printed solder paste and a
PID-controlled heating mantle (originally built for chemistry projects)
serving as a poor-man's reflow oven. All passives are 0402/0805, so the only
real challenges are the QFN-56 RP2040 and the SOIC-8 flash -- both go down
fine with paste and a careful preheat/peak/cool profile.

## Repository contents

- `RP2040 Test/` -- main KiCad project
  - `*.kicad_sch`, `*.kicad_pcb`, `*.kicad_pro` -- schematic, PCB, project
  - `RP2040 Board BOM.csv` -- bill of materials
  - `*.svg` -- exported plot of every fabrication layer
  - `RP2040 Test.step`, `RP2040 Test.wrl` -- 3D models
  - `bom/ibom.html` -- interactive HTML bill of materials
- `Logo.kicad_sym` -- silkscreen logo symbol
- `Custom RP2040 Board Enclosure.ipt` -- Inventor model of an enclosure for
  the assembled board

## License

Released under the MIT License -- see [`LICENSE`](LICENSE).
