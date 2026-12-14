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

## Architecture and validation

The EXT project is separate from the FRANK Core 2 `slave/` project. The transport, video RPC and physical VRAM layout are described in the repository's engineering notes. The HOST executes the guest and owns its DOS environment; the SLAVE implements the remote graphics adapter and physical scanout. Text-only presentation, remote graphics and OSD integration have evolved through multiple development stages. Do not treat early local diagnostic-mirror descriptions as a current wiring specification.

The SLAVE memory layout reserves 501 KiB of SRAM for physical VRAM (including the 500 KiB 640×400 RGB565 framebuffer), with an optional 11 KiB PSRAM tail for the 512 KiB address space. The documented missing-tail behavior is discarded writes and `0xff` reads. A complete physical VRAM access must remain within the implemented address range. See the current SLAVE source and linker configuration before changing the reservation.

## Bring-up and recovery

Qualify the transport with the dedicated test builds before testing the guest emulator. Keep HOST and SLAVE binaries from the same source revision. Do not confuse successful electrical discovery with successful RPC or correct VGA/SVGA output.

A re-established transport session alone is not proof that VGA registers, VRAM and guest display state are synchronized. Record the fault code, link statistics and whether either board restarted. Do not blindly replay commands with unknown completion status. Use a fresh start for a clean comparison after a persistent fault.

The autonomous SLAVE demo (without EXT_LINK_TEST) exercises local scanout and VRAM without requiring a connected HOST; consult the source notes for the diagnostic colors and board-specific LED codes. It is not a live RPC test.

- [EXT integration and development history](https://github.com/DnCraptor/murm386/blob/main/coprocessor/README.md)
- [RPC protocol](https://github.com/DnCraptor/murm386/blob/main/coprocessor/EXT_RPC.md)
- [Transport wiring, discovery and qualification](https://github.com/DnCraptor/murm386/blob/main/coprocessor/EXT2_TEST.md)

These engineering notes contain historical stages as well as implementation details; use the matching revision and board for an actual wiring procedure. C0 remains an experimental bring-up profile, not a claim of universal WeAct board compatibility.

The bench connector wiring is tabulated in [External peripherals](External-Peripherals); see [Diagnostics reference](Diagnostics-Reference) for HOST RPC errors.
