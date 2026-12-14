# Guest PC hardware reference

These are resources visible to x86 software in firmware 1.38, not physical RP2350 GPIOs. Addresses are hexadecimal; IRQ and DMA channel numbers are decimal. The list describes implemented dispatch paths, not full register compatibility with every real device revision.

## System resources

| Device | Guest I/O ports | IRQ | DMA |
| --- | --- | --- | --- |
| Master / slave PIC | 20–21, A0–A1 | Cascade IRQ2 | — |
| PIT | 40–43 | 0 (channel 0) | — |
| PC speaker / PPI-compatible control | 61; PIT channel 2 | — | — |
| CMOS / RTC | 70–71 | 8 | — |
| i8042 keyboard / mouse | 60, 64 | 1 / 12 | — |
| Fast A20 / system control | 92 | — | — |
| Low ISA DMA controller | 00–0F; page 81,82,83,87 | — | 0–3 |
| High ISA DMA controller | C0–DE (even ports, C1 alias); page 89,8A,8B,8F | — | 4–7 |
| Floppy controller | 3F0–3F5, 3F7 | 6 | 2 |
| Primary IDE / ATAPI | 1F0–1F7, 3F6 | 14 | — |
| Secondary IDE / ATAPI | 170–177, 376 | 15 | — |
| COM1 (when enabled) | 3F8–3FF | 4 | — |
| VGA | Selected ports in 3B0–3DF | — | — |
| VBE DISPI | 1CE, 1CF | — | — |
| Analog game port | 200–207 | — | — |

`3F6` belongs to IDE, not FDC. The native BIOS also uses virtual disk services; a raw SD or USB disk exposed through BIOS INT 13h is not necessarily an ATA device. COM2/3/4 read as absent in the current dispatch, and the old NE2000 network adapter has been removed. Do not select one of those devices in a DOS setup program merely because the address is a standard PC address.

## Sound setup values

| Device selected in the game | Port | IRQ | DMA | Firmware setting |
| --- | --- | --- | --- | --- |
| Sound Blaster / SB Pro-compatible digital path | 220 | 5 | 1 | SoundBlaster enabled |
| Sound Blaster 16 | 220 | 5 | 1 (8-bit), 5 (16-bit) | SoundBlaster enabled |
| AdLib FM | 388 | — | — | AdLib enabled |
| MPU-401 / General MIDI | 330 | Not specified for this setup | — | MPU-401 enabled |
| Covox Speech Thing | 278 (LPT2) | — | — | Covox = Speech Thing |
| Disney Sound Source | 378 (LPT1) | — | — | DSS enabled |
| Covox Sound Master | 240 or 220 | 7 | 1 | Matching Sound Master base |
| Tandy 3-voice PSG | C0 (aliases C1, 1E0, 2C0) | — | — | Tandy enabled |
| PC speaker | 61 / PIT channel 2 | — | — | PC Speaker enabled |

For software using the conventional BLASTER environment variable, the firmware's default SB16 resource assignment corresponds to:

```bat
SET BLASTER=A220 I5 D1 H5 T6
```

This sets the application's environment, not the firmware's hardware. Older games without a high-DMA option can use their 8-bit Sound Blaster setup. Music and digital audio may use different devices in the same game. Physical HDMI/I2S/PWM output does not change these guest settings.

## Resource conflicts

- Sound Master owns DMA1 and its selected I/O block. The settings layer disables AdLib and SB16 when selecting it. Do not configure a game to use SB16 digital audio together with Sound Master.
- When Tandy is enabled, C0/C1 are dispatched to the PSG instead of the high DMA controller. Enable Tandy for a workload that needs it rather than as a general compatibility enhancement.
- LPT1 is shared by printer-compatible status/control and DSS; LPT2 carries Covox. The hardware AY output is a physical backend, not another guest Sound Master card.
- MPU-401 is a guest interface. MIDI sound production and optional wavetable memory depend on the firmware build and backend.

For troubleshooting, record the exact music device, digital device, port, IRQ and DMA chosen in the game's setup, together with the enabled firmware devices. A screenshot of the firmware audio menu alone does not establish the guest configuration.

Sources: [PC I/O dispatch and initialization](https://github.com/DnCraptor/murm386/blob/main/src/pc.c), [SB16 defaults](https://github.com/DnCraptor/murm386/blob/main/src/sb16.c), [Sound Master resources](https://github.com/DnCraptor/murm386/blob/main/src/csm.h), [settings conflict handling](https://github.com/DnCraptor/murm386/blob/main/src/config_save.c).

See [Audio](Audio), [PC device architecture](PC-Device-Architecture), [Input devices](Input-Devices), [Disk Manager](Disk-Manager).
