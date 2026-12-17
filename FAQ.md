# Frequently asked questions

[На русском языке](FAQ-ru)

These answers address questions raised in the [Murm386 community topic](https://t.me/ZX_MURMULATOR/285125) between August and December 2026, reviewed against the v1.38 source. Older experimental UF2 names and configuration instructions are not necessarily applicable to current releases.

## Which firmware should I install?

**What does `-np` mean?** No guest-RAM paging. It requires working QSPI PSRAM, not just a Pico with a large flash chip or the Murmulator's separate SPI PSRAM. Choose a paging build when the direct-memory requirement cannot be met. A paging build can use a swap file; `SWAP` is not evidence that QSPI PSRAM was detected. See [Supported hardware](Supported-Hardware) and [Getting started](Getting-Started).

**When do I need an `-emm` build?** For software that needs expanded memory (EMS), notably The Incredible Machine 2 (TIM2). Enable EMM in CMake or select the `-emm` UF2, and load `DEVICEHIGH=C:\LTEMM.EXE /P:D000` in the active DOS startup configuration. The emulated card alone is not the DOS EMS driver. Prefer the ordinary firmware for software that does not require EMS, because EMM adds overhead and reserves memory. See [EMS / LTEMM setup](DOS-Compatibility#expanded-memory-ems--ltemm).

**Is it ARM or x86?** Both, at different layers. The microcontroller executes ARM firmware, including the integrated BIOS, FreeDOS and FCOM. Ordinary DOS x86 binaries remain guest code (XRIP interpreter and eligible JIT regions). Native ARM ELF/EZ applications are a separate execution path. Native BIOS/DOS particularly benefit programs that frequently call disk or console services; CPU-intensive guest workloads depend on the emulator and translator. There is no universal equivalent PC clock. See [CPU and JIT](CPU-and-JIT).

**Why does the guest adapter not change in my VGA256-np build?** Direct-memory builds use the VGA256 profile. Runtime adapter selection is intended for paging builds. Do not confuse the guest adapter with VGA versus digital physical output.

**Why does firmware use an overclock?** Video serialization, scanline rendering and guest execution have real-time deadlines. Available clocks depend on the physical output and build; a clock that works on one board is not guaranteed on another. Do not copy voltage numbers from old chat posts: the current menu and [Configuration reference](Configuration-Reference) are authoritative. Guest CPU speed limiting is separate from RP2350 clock selection.

## Disks and boot

**How do I boot from an SD card with DOS (e.g. 7.22) installed on it?** You cannot: only the integrated DOS (BIOS `[native]`, BOOT OS `Native`) boots from the SD. A guest OS boots only from a floppy or hard disk image with BOOT OS `Guest`. See [what boots from where](Disk-Manager#what-boots-from-where).

**Do I need to install DOS from a floppy?** Not for Native boot. Select the integrated BIOS and Native boot OS in Win+F12, and configure accessible DOS storage. A floppy or hard disk may still supply startup files and applications. Native boot does not execute the DOS kernel from that floppy. See [DOS compatibility](DOS-Compatibility).

**Why is the SD card not visible as H:?** SD-CARD must be First or Last in Win+F12. These are BIOS disk positions, not fixed DOS letters. In the simple case of one recognized primary partition on each of three HDD images, First places the card before those images (normally C:); Last places it after them (normally F:). Partition layout, boot order and DOS configuration determine actual letters. The four ATA slots are distinct from the additional raw BIOS disk. A November user report found that all four images plus SD were not usable together in that configuration; use three images as a practical workaround if a drive is missing. See [Disk Manager](Disk-Manager).

**Can a folder on the card be mapped as the root of C:?** Raw SD exposes a disk, not a host-directory mapping such as DOSBox's MOUNT. A folder is not a separate BIOS disk; use a disk image if a separate filesystem is needed.

**Can I remove the card, add a file on my PC and insert it again while DOS or WINN is running?** Do not do this. DOS, the firmware and applications may retain filesystem state and open handles. A directory refresh is not a remount. Shut down the running software and power off before removing the card, or use the controlled USB DEVICE workflow. Optical image hot-swap is a different feature.

## USB keyboard and mouse

**Why does Win+F10 leave my keyboard dead in Disk Manager?** It deliberately switches the native USB controller to DEVICE mode and reboots. USB keyboards need HOST mode; a USB keyboard cannot operate the same controller while it exports storage. A PS/2 keyboard can use Esc on supported boards. Without a connected USB host, current DEVICE firmware has a 30-second automatic return path. See [USB and storage](USB-and-Storage).

**How can I connect a USB mouse to M1?** USB HOST and a compatible HID mouse are required. If the Pico/carrier cannot supply VBUS to USB peripherals, use a compatible externally powered OTG hub and host adapter. A connector adapter alone is not a power supply. Do not bridge a diode or join power rails based on a generic chat suggestion: board revisions differ. See [Input devices](Input-Devices).

**Do I need CTMOUSE?** With the integrated BIOS mouse enabled, the firmware already provides INT 33h. Start without CTMOUSE; a guest mouse driver may replace the native vectors. With an external BIOS, mouse driver requirements may differ.

**Why does my joystick not work in a game?** Enable the relevant NES/USB/Mouse as Joystick option in Win+F11 and calibrate inside the guest game. Recognizing a USB device, exposing gameport axes/buttons and passing a game's calibration are separate tests. A mouse used as a joystick may not behave like a centered analog stick.

## Wi-Fi modem and networking

**How can I access the Internet or set DOS time through Wi-Fi?** Connect a supported USB serial modem in HOST mode, enable COM1 in Win+F11, and use the tested modified ZiModem with DOSPPP and mTCP. DHCP in DOS did not work in that reported configuration; SNTP did. See [Wi-Fi modem and DOS networking](WiFi-Modem) for the complete available procedure and original package links.

## Video and sound

**HDMI TV works but a DVI monitor does not. What now?** Test with HDMI audio disabled and, where available, a DVI-oriented/PIO firmware. Older PIO builds worked on monitors that rejected particular HSTX test builds; this is not a universal monitor compatibility result. If the menu becomes invisible, use Delete during startup to enter Safe Setup. With USB, repeat Delete during the startup input window if a held key was missed. See [Troubleshooting](Troubleshooting).

**Why is VGA not displaying 256 distinct colors?** The guest's VGA palette and physical DAC are separate. The RGB222 analog path has six color bits; digital output uses a different renderer/encoding. The emulator generates scanlines from VGA registers and VRAM rather than simply streaming a conventional framebuffer. See [Video modes](Video-Modes).

**Why is an old game running too fast?** Use the guest CPU speed limiter in Win+F11, not the physical clock. Lode Runner was specifically reported to need XT (0.330 MIPS) after its December hang fix. See [Game compatibility](Game-Compatibility).

## Applications

**Why is native Doom faster than DOS Doom?** The native port runs ARM code directly; the original x86 executable still runs through the guest CPU. They are not interchangeable benchmark workloads. See [Running native Doom](Native-Doom).

**How do I start native X-COM?** Under the integrated DOS (BIOS `[native]`, BOOT OS `Native`) change to the game directory and run `UFO.BAT`; the native `GEOSCAPE.EXE` and `TACTICAL.EXE` replace the originals, which are renamed to `.ORG`. See [Native X-COM](Native-XCOM).

**Is WINN Microsoft Windows or a leaked Windows build?** No. It is a native reimplementation of Windows APIs with guest executable support. The project discussion explicitly describes use of public SDK/DDK information and existing reimplementation projects, not leaked Windows sources. `SYSTEM.INI` beside WINN is not the firmware `config.ini`. See [WINN guide](WINN-Guide).

**How do I start a C source file from Frank DEV Commander?** Install FDC and its companions and the appropriate compiler/headers, then select the source or project and press Enter to build/run, or use the IDE's F9/Ctrl+F9 actions. See [Frank DEV Commander](Frank-DEV-Commander). The source file itself is not a DOS executable.

For a reproducible problem not covered here, follow the [UAT guide](UAT-Guide). For the original discussions, see the dated references in [Community test reports](Community-Test-Reports).
