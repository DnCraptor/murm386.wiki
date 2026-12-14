# PC device architecture

The XRIP CPU interpreter and native FreeDOS cooperate with firmware implementations of PC devices. These are software emulation components, not separate physical PC chips attached to RP2350. The guest-visible device and its physical output/input driver are different layers.

| Guest subsystem | Implementation in src/ |
| --- | --- |
| PC integration, dispatch | [pc.c](https://github.com/DnCraptor/murm386/blob/main/src/pc.c), [main.c](https://github.com/DnCraptor/murm386/blob/main/src/main.c) |
| x86 CPU | [xrip386/](https://github.com/DnCraptor/murm386/tree/main/src/xrip386) |
| Programmable interrupt controller (PIC) | [i8259.c](https://github.com/DnCraptor/murm386/blob/main/src/i8259.c) |
| Programmable interval timer (PIT) | [i8254.c](https://github.com/DnCraptor/murm386/blob/main/src/i8254.c) |
| DMA controller | [i8257.c](https://github.com/DnCraptor/murm386/blob/main/src/i8257.c) |
| Keyboard controller | [i8042.c](https://github.com/DnCraptor/murm386/blob/main/src/i8042.c) |
| Floppy and ATA/ATAPI | [fdd.c](https://github.com/DnCraptor/murm386/blob/main/src/fdd.c), [ide.c](https://github.com/DnCraptor/murm386/blob/main/src/ide.c), [disk.c](https://github.com/DnCraptor/murm386/blob/main/src/disk.c) |
| VGA registers, planes and aperture | [vga.c](https://github.com/DnCraptor/murm386/blob/main/src/vga.c) |
| Sound Blaster and speaker | [sb16.c](https://github.com/DnCraptor/murm386/blob/main/src/sb16.c), [pcspk.c](https://github.com/DnCraptor/murm386/blob/main/src/pcspk.c) |
| OPL, Tandy/PSG, MIDI, DSS | [adlib.c](https://github.com/DnCraptor/murm386/blob/main/src/adlib.c), [sn76489.c](https://github.com/DnCraptor/murm386/blob/main/src/sn76489.c), [mpu401.c.inl](https://github.com/DnCraptor/murm386/blob/main/src/mpu401.c.inl), [dss.c](https://github.com/DnCraptor/murm386/blob/main/src/dss.c) |
| Game port | [gameport.c](https://github.com/DnCraptor/murm386/blob/main/src/gameport.c) |
| Native BIOS and DOS | [bios/](https://github.com/DnCraptor/murm386/tree/main/src/bios), [fdos/](https://github.com/DnCraptor/murm386/tree/main/src/fdos) |

## Timing and interrupt ownership

The RP2350 periodic sources and guest PIT/PIC are separate clocks and mechanisms. In the direct periodic configuration, core0 has a TSR0 deadline and an independent audio deadline. Guest interrupts must still respect x86 architectural interrupt state. The optional NVIC-to-XRIP bridge and JIT deadline guards are part of that integration; they do not make every guest instruction run in an ARM interrupt handler.

Sound Blaster PCM requires coordinated DSP, DMA, IRQ and mixer state. Sample delivery to I2S/PWM/HDMI is a further downstream stage. The [SB16 DMA clock](https://github.com/DnCraptor/murm386/blob/main/docs/SB16-DMA-clock.md) and [fixed timeline](https://github.com/DnCraptor/murm386/blob/main/docs/SB16-fixed-timeline.md) documents record implementation decisions and experiments; consult their status when debugging audio.

## Physical I/O boundary

Guest disk requests are handled through disk/BIOS and storage backends; a physical SD card is distinct from a mounted image. VGA aperture operations pass through register/latch logic, whereas native physical VRAM operations address the backing store. Physical output drivers in [drivers/](https://github.com/DnCraptor/murm386/tree/main/drivers) select VGA/HDMI and audio transport appropriate to the board.

With EXT HOST, the remote video adapter owns guest graphics state and communicates with SLAVE over RPC; it is not an ordinary second framebuffer. See [Coprocessor](Coprocessor).

## Diagnosing a peripheral problem

Record both the guest configuration (e.g. selected sound device or video mode) and physical output path. Reproduce with the same program and media, compare one variable at a time, and collect matching firmware diagnostics. A symptom in the physical output is not sufficient evidence of a fault in the guest device, or vice versa.

Related: [Audio](Audio), [Video modes](Video-Modes), [Input devices](Input-Devices), [USB and storage](USB-and-Storage), [Troubleshooting](Troubleshooting).

See [Guest PC hardware reference](PC-Hardware-Reference) for the guest-visible port, IRQ and DMA assignments.
