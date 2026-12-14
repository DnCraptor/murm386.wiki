# Hardware settings and Safe Setup

[На русском языке](BIOS-Setup-ru)

## Opening the settings

Press **Win+F11** during normal operation. Use Up/Down to select a row and Left/Right to change its value. Enter applies changes or opens the CPU speed submenu. Follow the confirmation prompt: some changes need a reboot, others can be saved without one. Esc may also open a save confirmation; it is not a universal undo operation.

Win+F12 switches to the [Disk Manager](Disk-Manager).

## Settings reference

| Menu item | Meaning |
| --- | --- |
| Volume | Sound output level |
| Video adapter | Guest-visible video hardware; fixed to VGA256 in standalone no-paging builds |
| Stretch 350-line modes | Enable or disable stretching of 350-line video modes |
| 800x600 refresh | Select 60 or 72 Hz where supported |
| FPU (387) | Enable the emulated floating-point unit |
| PC Speaker, AdLib, SoundBlaster, Roland MPU-401, Tandy Sound, Covox, Disney Sound Source | Select emulated sound devices; see [Audio](Audio) |
| PS/2 or USB Mouse, NES Mouse, NumPad Mouse | Choose mouse input sources |
| Mouse speed, Invert Mouse Y | Adjust mouse sensitivity and Y direction |
| NES Joystick, USB Joystick, Mouse as Joystick, Joystick buttons | Configure game-port input; see [Input devices](Input-Devices) |
| USB modem | Enable the USB HOST serial modem on COM1 or disable it; see [Wi-Fi modem](WiFi-Modem) |
| CPU | Guest execution speed limit, expressed as an approximate MIPS class |
| RP2350 Freq, CPU Voltage | Physical microcontroller clock and core voltage |
| PSRAM Freq, Flash Freq | External memory clock settings |
| Audio output | Physical audio backend |
| VGA/HDMI | Physical video output for the next boot |
| USB role on next boot | HOST or DEVICE; editable in Safe Setup |

Some items are fixed or unavailable depending on the board, firmware variant and HOST/SLAVE configuration.

## Guest CPU speed versus physical clock

The CPU submenu offers approximate speed classes from XT to DX4-100 and Unlimited. These are execution-rate limits, not separate CPU cores or cycle-accurate emulations of the named processors. Unlimited does not guarantee any particular benchmark result.

RP2350 Freq instead changes the actual microcontroller clock. The current menu contains 252, 378, 504, 524 and 564 MHz, subject to output-mode constraints. PSRAM and Flash frequency menus contain 66, 84, 100, 133 and 166 MHz. These are selectable targets, not guaranteed stable operating points or measured frequencies. High clock and voltage settings are overclocking options and can cause instability or hardware damage. Do not treat the maximum menu value as a recommended setting.

## Safe Setup (boot-time recovery)

1. Hold **Delete** while powering on or resetting the board. The early keyboard path supports PS/2 and USB HID where available.
2. The firmware enters Safe Setup using its basic video path without applying the saved hardware parameters or starting the guest.
3. Change the problematic clock, output or device setting. The SD card must be accessible.
4. Press Enter and confirm with Y to save and reset. Esc discards pending Safe Setup edits and resets; N in the Safe Setup confirmation also discards and resets.

Safe Setup defers output-marker changes until saving. The normal settings menu differs: changing VGA/HDMI or a selectable audio backend updates its boot marker immediately. Do not rely on Esc to roll back those normal-menu marker changes.

## Configuration storage

The per-board configuration is stored in `.config/386/<board variant>/config.ini` on the SD card. The firmware constructs the directory from `BOARD_VARIANT_STR` in `src/board_config.h`. Safe Setup has its own save/recovery logic for the configuration file.

Implementation: [settingsui.c](https://github.com/DnCraptor/murm386/blob/main/src/settingsui.c), [config_save.c](https://github.com/DnCraptor/murm386/blob/main/src/config_save.c), [main.c](https://github.com/DnCraptor/murm386/blob/main/src/main.c).
