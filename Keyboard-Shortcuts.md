# Keyboard shortcuts and setup

| Shortcut | Function |
| --- | --- |
| Win+F10 | Toggle USB HOST/DEVICE role, save it and reboot |
| Win+F11 | Open hardware settings, or switch to them from Disk Manager |
| Win+F12 | Open Disk Manager, or switch to it from settings |
| Ctrl+Alt+Delete | Reset the emulated PC |
| Hold Delete at power-on | Enter Safe Setup |
| Hold V at power-on | Request VGA output |
| Hold H at power-on | Request HDMI output |

Boot-time overrides are subject to the selected build and available hardware. Forced video builds can restrict output selection.

Safe Setup uses the early keyboard input path and does not apply saved hardware parameters before opening settings. It requires readable SD configuration storage and reboots on exit.

The current hotkey and boot-input implementation is in [src/main.c](https://github.com/DnCraptor/murm386/blob/main/src/main.c). Consult that source when updating this page.
