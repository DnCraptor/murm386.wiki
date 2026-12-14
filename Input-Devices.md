# Input devices

Keyboard and mouse support depends on the selected board and available ports. USB HID input requires HOST mode. PS/2 is not present on every board (for example, C2 has no PS/2 input path).

## Mouse

Use Win+F11 to enable the mouse, adjust Mouse speed (1/4x through 4x) or change Invert Mouse Y. The mouse sources feed an emulated guest mouse rather than exposing the physical USB or PS/2 transport to the DOS application.

NumPad Mouse enables mouse input while the guest NumLock is off. It can coexist with a real mouse or NES Mouse. NumLock restores ordinary numeric keypad operation.

NES Mouse uses the gamepad as a mouse. Enabling it disables the normal PS/2/USB mouse selection and NES Joystick; enabling NES Joystick disables NES Mouse. This reflects the shared pad role.

## Joystick

- NES Joystick and USB Joystick enable their respective gamepad inputs; both can drive the emulated stick.
- Mouse as Joystick offers Disabled, Only and Both.
- Joystick buttons selects Normal or Swapped.

Save the settings and restart when requested. The keyboard shortcuts remain firmware controls, distinct from the guest application's own input bindings.

Implementation: [settingsui.c](https://github.com/DnCraptor/murm386/blob/main/src/settingsui.c), [main.c](https://github.com/DnCraptor/murm386/blob/main/src/main.c), [board_config.h](https://github.com/DnCraptor/murm386/blob/main/src/board_config.h).

See [Board pinouts](Board-Pinouts) for firmware GPIO assignments and [External peripherals](External-Peripherals) for connection considerations.

## Practical USB mouse setup

A USB mouse was reported working on M1. Use HOST mode and an appropriate host adapter. Where the board cannot source peripheral VBUS, use a compatible externally powered OTG hub; the exact power wiring depends on the hardware revision. Do not short a diode or connect power rails without board-specific electrical documentation.

With native BIOS and mouse enabled, INT 33h is already implemented; loading CTMOUSE can replace the INT 33h/IRQ12 vectors. For a missing mouse, distinguish USB detection, guest driver availability and application support. With joysticks, calibrate axes and buttons inside the game as well as checking the emulated gameport. See [bios_33h.c](https://github.com/DnCraptor/murm386/blob/main/src/bios/bios_33h.c) and [Community test reports](Community-Test-Reports).
