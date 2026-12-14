# External peripherals and connections

Use the actual board's schematic for connector positions, voltages, power and protection. The firmware GPIO assignments are in [Board pinouts](Board-Pinouts); they do not specify a safe electrical interface by themselves. Power off before changing connections. Do not join independently powered rails or drive a pin used by another active peripheral.

## Display and sound

Connect the intended video output before boot to allow autodetection. Hold V or H at boot to select VGA or HDMI on applicable builds. Persistent selection is in Win+F11, VGA/HDMI; hold Delete at boot for [Safe Setup](BIOS-Setup) when a saved mode prevents normal operation. HDMI and VGA share the output GPIO block on M1/M2; use the appropriate board circuit, not a direct interchange of connector signals. On M2 HSTX HDMI sound is selected under Audio output; selecting HDMI video does not automatically select HDMI audio. I2S, PWM and hardware AY share pins on applicable boards and are alternatives.

## Input and storage

The PS/2 keyboard and mouse use the board's clock/data lines, with availability depending on the physical board. USB HID requires USB HOST mode; Win+F10 switches roles and reboots. A USB keyboard is not available as a USB HID host input while the controller is in DEVICE mode. The NES/SNES pad may be assigned to mouse or joystick, not both. NumPad Mouse is independent. See [Input devices](Input-Devices) for controls.

Use a FAT-formatted SD card for firmware data. Use the Disk Manager to attach images. USB DEVICE exposes the first attached image, or the raw SD fallback when enabled. Treat it like removable storage: flush and safely eject on the computer before returning to HOST. Do not edit a mounted filesystem concurrently. See [USB and storage](USB-and-Storage).

## USB Wi-Fi modem

An external USB serial modem can provide DOS COM1 access to Wi-Fi. No direct RP2350 UART wiring is required for the tested USB-connected ESP32/CH340C arrangement. See [Wi-Fi modem and DOS networking](WiFi-Modem) for the supported connection, ZiModem firmware and DOSPPP/mTCP setup.

## Experimental M1P2 HOST to M2P2 SLAVE connection

This table is the fixed-direction EXT test wiring specified in [EXT2_TEST.md](https://github.com/DnCraptor/murm386/blob/main/coprocessor/EXT2_TEST.md). It is not the C2 bus or a finished C0 production PCB design.

| J2 EXT position | HOST M1P2 | SLAVE M2P2 | Direction / mask bit |
| --- | --- | --- | --- |
| 2 | GP14 | GP20 | Forward / 1 |
| 4 | GP15 | GP21 | Forward / 2 |
| 6 | GP16 | GP26 | Forward / 4 |
| 8 | GP17 | GP27 | Forward / 8 |
| 18 | GP22 | GP22 | Return / 1 |
| 22 | GP26 | GP10 | Return / 2 |
| 24 | GP27 | GP11 | Return / 4 |
| 26 | GP28 | GP9 | Return / 8 |
| 1 and other GND pins | GND | GND | Common reference |

For this bench, disconnect NES, tape and external audio accessories, use separate supplies and do not connect power rails. EXT8 and EXT18 are the required forward and return START references for discovery. Other listed lanes are optional for discovery; validated data masks can vary after qualification. A successful training pattern does not prove that there are no shorts between lanes. Keep wiring correct before enabling independent parallel outputs. Use matching firmware revisions and separate HOST/SLAVE build directories. See [Coprocessor](Coprocessor) for build roles and recovery, and [Diagnostics reference](Diagnostics-Reference) for RPC errors.
