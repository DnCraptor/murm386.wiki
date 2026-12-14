# EXT coprocessor

The EXT coprocessor configuration separates the emulator HOST and a video SLAVE into two firmware builds. It is a distinct configuration from the standalone firmware.

| Role | Board | CMake configuration |
| --- | --- | --- |
| HOST | M1 | `HOST=ON`, `BOARD=M1` |
| SLAVE | M2 | `SLAVE=ON`, `BOARD=M2` |
| SLAVE | C0 | `SLAVE=ON`, `BOARD=C0` (experimental bring-up) |

HOST and SLAVE are mutually exclusive. Use separate CMake build directories for the two roles. The emulator HOST build requires the RP2350 Arm platform at 504 MHz. C0 is restricted to SLAVE builds.

`EXT_LINK_TEST` enables the transport test bench and requires either HOST or SLAVE. `EXT_HOST_BENCH` selects the HOST transport benchmark configuration.

This page documents build roles only; it is not a qualified wiring or interoperability guide.

- [Build constraints](https://github.com/DnCraptor/murm386/blob/main/CMakeLists.txt)
- [Coprocessor source](https://github.com/DnCraptor/murm386/tree/main/coprocessor)
