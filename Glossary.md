# Glossary

| Term | Meaning in Murm386 |
| --- | --- |
| ARM / Thumb-2 | Native instruction set used by RP2350 Cortex-M33 firmware and applications |
| XRIP | Current x86 interpreter core |
| RM16 / PM32 | 16-bit real-mode / 32-bit protected-mode JIT paths; not every guest mode is translated |
| JIT / XLAT | Dynamic x86-to-ARM translator and its build-time option |
| HLE | High-level emulation of recognized, audited guest routines |
| FDOS / FCOM | Native FreeDOS kernel port / native command shell |
| MZ / COM | Conventional DOS executable formats; filename extensions alone do not determine the code architecture |
| ELF / ET_REL | Executable and Linkable Format; the native loader accepts supported ARM relocatable objects |
| EZ | Native executable container produced by elf2ez |
| ABI / API | Binary calling/data contract / programming interface |
| SRAM / PSRAM / QMI | Internal static RAM / external pseudo-static RAM / RP2350 QSPI memory interface |
| XIP | Execute in place from mapped memory, e.g. Flash-backed EZ code |
| XMS / EMS / UMB / HMA | Extended memory / expanded memory / upper memory blocks / high memory area |
| Paging / `-np` | Guest memory paging / direct QSPI guest memory build without paging |
| VGA aperture / VRAM | Guest mapped video window / physical video backing storage; not interchangeable |
| VBE / SVGA | VESA BIOS Extensions / extended VGA modes |
| PIO / HSTX | Programmable I/O state machines / RP2350 high-speed transmit peripheral |
| TMDS / DVI / HDMI | Digital video encoding / display interface / interface supporting video and audio |
| I2S / PWM / PCM | Serial digital audio / pulse-width modulation / sampled audio |
| PIT / PIC / DMA | Programmable interval timer / interrupt controller / direct memory access |
| IRQ / ISR / NVIC | Interrupt request / service routine / ARM interrupt controller |
| TSR0 / TSR1 | Native service callbacks on core0 timer path / core1 video IRQ path |
| FDD / ATA / ATAPI | Floppy drive / disk device interface / packet-command devices such as CD-ROM |
| USB HID / MSC | Human interface device / mass storage class |
| OSD / Safe Setup | On-screen display / early boot configuration recovery interface |
| EXT / HOST / SLAVE | Experimental external bus / emulator side / video coprocessor side |
| RPC | Remote procedure call over the EXT transport |
| WINN / NE / PE | Native Windows API environment / Win16 New Executable / Win32 Portable Executable |
| UAT | User acceptance testing on hardware, distinct from host or compilation tests |

See [Overview](Overview) for the documentation index.
