# Configuration reference

This reference describes the INI readers and writers in firmware 1.38. It is not a list of every historical option. Back up the existing configuration before editing it; normally use [Hardware settings](BIOS-Setup) and [Disk Manager](Disk-Manager).

## Location and sections

The current configuration lives at `/.config/386/<BOARD>/config.ini`, where `<BOARD>` is the CMake board name (for example `M2`, not `m2p2`). Disk images and BIOS files normally live in `/386/`. The firmware creates its configuration directories on demand.

- `[pc]` (also `[386]`): BIOS and disks.
- `[cpu]`: FPU.
- `[murm-286]` (also `[murm386]`): firmware-specific hardware settings. The legacy section name is still written by the current firmware.
- `[display]`: legacy width and height inputs.

The section and key names are case-sensitive. The normal save path rewrites the configuration; parser-only options are not necessarily retained. Safe Setup preserves the original INI and appends the editable values, which take precedence when the file is read in order.

## `[pc]` and `[cpu]`

| Key | Values / meaning | Initial default |
| --- | --- | --- |
| `bios` | `native`, empty, or external BIOS filename | native |
| `vga_bios` | VGA BIOS filename | `vgabios.bin` |
| `fda`, `fdb` | Floppy images | absent |
| `hda`, `hdb`, `hdc`, `hdd` | HDD images in ATA slots 0–3 | absent |
| `cda`, `cdb`, `cdc`, `cdd` | CD images in the same ATA slots; empty value creates an empty CD drive | absent |
| `raw_sd_hdd` | 0 = off; 1 = last; 2 = first in BIOS HDD list | 1 |
| `enable_serial` | Legacy numeric serial input | 0 |
| `vga_force_8dm` | Legacy numeric VGA input | 0 |
| `mem`, `mem_size` | Obsolete, ignored; PSRAM is detected | — |
| `[cpu] fpu` | 0/1, guest FPU | 0 |
| `[display] width`, `height` | Legacy parsed dimensions; not physical output timing selectors | 640, 400 |

Use absolute SD paths such as `/386/disks/dos.img` for clarity. Do not configure both `hdX` and `cdX` for one slot. Back up the card before exposing the whole physical SD to guest disk utilities.

## `[murm-286]`: machine and video

| Key | Values / meaning | Initial default |
| --- | --- | --- |
| `native_dos` | 1 = native FreeDOS; 0 = guest boot | 1 |
| `video` | MCGA, EGA128, EGA256, VGA128, VGA256; fixed to VGA256 in no-paging builds | build profile |
| `stretch_350` | 0 = 1:1; 1 = stretch 350-line modes | 0 |
| `svga_refresh` | 60 or 72 Hz for applicable 800×600 output | 72 |
| `cpu_freq` | RP2350 clock in MHz | build default |
| `psram_freq` | PSRAM clock in MHz | build default |
| `flash_freq` | Flash clock in MHz | build default |
| `voltage` | -1 = Auto; otherwise SDK voltage enum, not millivolts | -1 |
| `mips_limit` | `-` = unlimited; decimal 0.001–1000 accepted by parser | - |
| `psram_size` | Cached detected size, 1/2/4/8/16 MiB | not cached |
| `psram_test_freq` | Frequency associated with cached PSRAM test | 0 |

The accepted numeric range is not a guarantee of attainable speed or electrically safe operation. Use the UI to change clocks, not arbitrary parser values. The CPU speed preset is a guest instruction-rate target, distinct from the physical RP2350 clock. Do not manually inflate the detected PSRAM size; the last two PSRAM fields are firmware-maintained cache metadata.

Voltage values displayed by the UI: `15` = 1.30 V, `16` = 1.35 V, `17` = 1.40 V, `18` = 1.50 V, `19` = 1.60 V, `20` = 1.65 V, `21` = 1.70 V, `22` = 1.80 V. These are supported menu encodings, **not** recommended operating voltages. Overclocking and elevated voltage can damage hardware or corrupt data.

## `[murm-286]`: sound

| Key | Meaning | Initial default |
| --- | --- | --- |
| `volume` | UI range 0–16 | 15 |
| `pcspeaker` | PC speaker, 0/1 | 1 |
| `adlib` | AdLib, 0/1 | 1 |
| `soundblaster` | Sound Blaster, 0/1 | 1 |
| `mpu401` | MPU-401, 0/1 | 1 |
| `tandy` | Tandy sound, 0/1 | 0 |
| `dss` | Disney Sound Source, 0/1 | 0 |
| `covox` | 0 = off; 1 = Speech Thing LPT2; 2 = Sound Master 240h; 3 = Sound Master 220h | 1 |

## `[murm-286]`: input and USB

| Key | Meaning | Initial default |
| --- | --- | --- |
| `mouse` | PS/2 or USB mouse, 0/1 | 1 |
| `nes_mouse` | NES pad as mouse, 0/1 | 0 |
| `numpad_mouse` | Numeric keypad as mouse, 0/1 | 0 |
| `nes_joystick` | NES joystick, 0/1 | 0 |
| `usb_joystick` | USB joystick, 0/1 | 0 |
| `mouse_joystick` | 0 = disabled; 1 = only joystick; 2 = mouse and joystick | 0 |
| `joystick_swap_buttons` | Swap buttons, 0/1 | 0 |
| `mouse_invert_y` | Invert Y, 0/1 | 0 |
| `mouse_sensitivity` | Index 0–8; 4 = 1× | 4 |
| `usb` | HOST or DEVICE | HOST |
| `usb_modem` | NONE or COM1 | NONE |
| `esp_firmware` | ESP32 modem firmware filename or none; see [Wi-Fi modem](WiFi-Modem) | none |

Sensitivity indices 0–8 correspond to 1/4×, 1/3×, 1/2×, 2/3×, 1×, 1.5×, 2×, 3× and 4×. Availability depends on the board and build.

## Boot markers

Physical output selection uses empty marker files in the same directory as `config.ini`, not keys in the INI. See [Video modes](Video-Modes) and [Audio](Audio).

| File | Selection |
| --- | --- |
| `force_vga` | VGA |
| `force_dvi` | Digital video (HDMI/DVI path) |
| `force_pwm` | PWM audio |
| `force_i2s` | I2S audio |
| `force_hdmi_audio` | HDMI audio in supported HSTX builds |
| `force_hway` | Hardware AY-3-8910 |
| `force_hway8930` | Hardware AY8930 |

Do not keep conflicting markers. Autodetect removes the markers in the corresponding group; available automatic and forced outputs depend on hardware. Build-time forced video can restrict selection. Safe Setup commits marker changes only when saving.

## Source references

- [INI save, defaults and firmware-specific parser](https://github.com/DnCraptor/murm386/blob/main/src/config_save.c)
- [PC/CPU/display parser](https://github.com/DnCraptor/murm386/blob/main/src/pc.c)
- [Configuration directory macros](https://github.com/DnCraptor/murm386/blob/main/src/board_config.h)
- [Menu encodings and choices](https://github.com/DnCraptor/murm386/blob/main/src/settingsui.c)
- [Raw SD numbering](https://github.com/DnCraptor/murm386/blob/main/src/disk.h)
