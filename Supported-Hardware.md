# Supported hardware

Select firmware for the physical board and its wiring, not just the RP2350 chip.

| CMake board | Filename prefix | Profile |
| --- | --- | --- |
| M1 | `m1p2-` | Murmulator / FRANK M1 pinout |
| M2 | `m2p2-` | Murmulator / FRANK M2 pinout |
| PC | `PCp2-` | Olimex PICO-PC profile |
| Z2 | `z0p2-` | Waveshare RP2350-PiZero |
| C2 | `c2p2-` | FRANK Core 2 |
| C0 | `c0p2-` | Experimental WeAct RP2350B SLAVE profile only |

## PSRAM selection

The board configuration selects the QMI PSRAM chip-select pin according to the chip package and board. The RP2350B default is GPIO47, with GPIO8 for PC and GPIO0 for C0. On RP2350A, M1 uses GPIO19 and M2 uses GPIO8. The firmware contains runtime detection logic; consult the actual board wiring before modifying a board.

## Video and audio

Physical output and the guest-visible video adapter are separate settings. The M2 HSTX build requires the RP2350 Arm platform and a 504 MHz build clock. Other video paths use PIO. Audio backend availability depends on the physical board.

The authoritative wiring reference is [src/board_config.h](https://github.com/DnCraptor/murm386/blob/main/src/board_config.h). Build-time constraints are in [CMakeLists.txt](https://github.com/DnCraptor/murm386/blob/main/CMakeLists.txt).

See [Board pinouts](Board-Pinouts) for GPIO assignments and [External peripherals](External-Peripherals) for connection guidance.
