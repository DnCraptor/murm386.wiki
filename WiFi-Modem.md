# USB Wi-Fi modem and DOS networking

[На русском языке](WiFi-Modem-ru)

Murm386 can expose an external Wi-Fi serial modem to DOS as COM1. The RP2350 does not emulate an Ethernet adapter for this purpose: DOS communicates with the modem through the emulated UART and the RP2350's USB HOST serial driver.

```text
DOS terminal / DOSPPP + mTCP
          |
     COM1 (3F8h, IRQ4)
          |
     RP2350 USB HOST
          |
     USB-to-UART bridge
          |
     ESP32 + ZiModem
          |
       Wi-Fi network
```

## Hardware and connection

The September 2026 maintainer test used an external USB-connected ESP32 modem with a modified ZiModem firmware. The USB serial code explicitly handles the CH340C-connected ZiModem and its automatic reset circuit. The host build enables CDC-ACM, CH34x, CP210x and FTDI serial support; this is not a hardware qualification of every bridge or ESP board. The driver uses the first mounted serial interface.

1. Use the ESP32 board with its USB-to-UART bridge, and a USB HOST/OTG adapter for the RP2350 board. The tested connection is USB, not a direct GPIO UART cable.
2. Supply the modem through an appropriately powered USB host connection. Where the carrier cannot provide peripheral VBUS, use a compatible powered OTG hub. A hub can also accommodate the keyboard and mouse. Follow the board's power circuit; do not join unrelated power supplies.
3. Set USB role to **HOST** and open **Win+F11**. Set **USB modem** to **COM1**, save the settings and reboot. `None` disables the guest serial port.
4. Start a DOS terminal on COM1, matching the modem's serial settings. The maintainer's successful PPP test used 9600 baud. The USB driver initially enumerates at 1200 baud and applies the requested guest baud rate; 1200 is not the required DOSPPP speed.

No separate DOS USB driver is required to access the emulated COM1. USB DEVICE mode cannot provide this modem connection. The modem setting is stored as `usb_modem=COM1` (or `NONE`) in the board's `config.ini`.

## ZiModem firmware and on-device programming

The tested modified firmware was posted [here](https://t.me/ZX_MURMULATOR/287575/288566). The maintainer noted that unmodified ZiModem had not been established to work with the tested PPP configuration. ESP8266 was not tested with the built-in flasher in the September discussion.

For the supported classic ESP32 auto-reset arrangement, Murm386 includes a ROM bootloader programmer; no RP2350-to-ESP GPIO0 wire is required for that arrangement. DTR/RTS on the USB bridge control the ESP32's boot and reset circuit. A bridge that lacks this circuit is not equivalent to the tested hardware.

1. Obtain the correct **merged ESP32 flash image**, not an arbitrary application `.bin` or a UF2. The current programmer writes from flash address zero and checks for the bootloader magic `E9` at file offset `0x1000`. This check is not a guarantee of compatibility with a particular board.
2. Copy the image to `/386` on the SD card (or choose its directory in the browser).
3. Keep USB in HOST mode with the modem attached. Open **Win+F12**, select the **USB modem / ESP32 Modem Firmware** row (shortcut H), then select the `.bin` file.
4. Choose **Flash and Exit**. Wait for completion; do not disconnect or remove power during programming. The flasher uses the ESP32 ROM protocol at 115200 baud, independently of the DOS terminal speed.
5. Read the result screen. A failed update leaves the pending selection available for retry. The configured filename changes on success. Selecting `[none]` disables firmware management without erasing the modem.

The current implementation only programs a changed firmware selection on an explicit Flash and Exit action in HOST mode. It does not compare the installed modem firmware on every boot or automatically reflash it. `esp_firmware` is the selected filename, not a detected firmware version. When testing a new image, use a distinct filename.

## Internet access from DOS (PPP)

The following workflow was reported working on 6 September 2026. It is a historical tested configuration, not a newly repeated v1.38 hardware test.

1. Obtain the [dosPPP-mTCP.zip package](https://t.me/ZX_MURMULATOR/285125/288862) referenced in the discussion. Extract the DOS tools onto an accessible drive.
2. Edit its `9600.BAT` to supply your Wi-Fi network name and password. Do not publish the edited file with credentials.
3. Run the supplied DOSPPP connection script to establish the serial PPP connection through ZiModem.
4. Configure `mTCP.cfg` for the resulting connection. In the tested setup, DHCP inside DOS did not work: the modem had already obtained its IP address from Wi-Fi and the PPP client and server shared that address. The maintainer reported that this ZiModem configuration had no built-in NAT. Use the actual connection parameters rather than assuming a second independent DHCP lease. Do not copy another user's IP configuration verbatim.
5. Run the mTCP tools after PPP is established. Internet access and SNTP time synchronization were reported successful.

The export does not include the ZIP contents, so the exact DOSPPP command line, packet-driver interrupt, modem AT commands, mTCP configuration values and SNTP invocation cannot be reproduced from the conversation alone. Use the original package for these details. The reported successful serial speed is 9600 baud; higher rates were not established by that test.

## Synchronizing DOS time

The modem can be used to obtain network time with the mTCP SNTP utility after the PPP connection works. A battery-backed RTC is not necessary for this method of setting the clock. It does not provide persistent time while powered off. Without networking, use the ordinary DOS `DATE` and `TIME` commands. Network time synchronization is not required to run native applications.

## Troubleshooting

| Symptom | What to distinguish |
| --- | --- |
| No guest COM1 | USB role must be HOST, USB modem must be COM1, and the changed settings must be applied by rebooting. |
| COM1 exists but modem does not answer | Check USB power, serial bridge enumeration and matching modem/terminal baud rate. A guest COM1 setting alone does not prove that the USB device is attached. |
| Flasher says modem/CH340 not connected | The USB serial interface was not acquired; check HOST role, power and the USB cable/bridge. |
| Not a merged ESP32 image | Use the correct merged image for the supported board. Renaming an ordinary binary does not make it a merged image. |
| ROM synchronization fails | Check the ESP32 auto-reset circuit and supported ROM-loader arrangement. Do not assume all USB-to-UART adapters can program ESP32 automatically. |
| PPP connects but DHCP fails | The reported modified ZiModem setup requires manual network configuration; see the PPP section above. |

## References

- [September PPP and mTCP test](https://t.me/ZX_MURMULATOR/285125/288862), [modified modem firmware](https://t.me/ZX_MURMULATOR/287575/288566), [DHCP caveat](https://t.me/ZX_MURMULATOR/285125/288869), [SNTP result](https://t.me/ZX_MURMULATOR/285125/288865).
- [Built-in flasher announcement, 11 September](https://t.me/ZX_MURMULATOR/285125/289967), [9600 baud report](https://t.me/ZX_MURMULATOR/285125/289973).
- Source: [USB serial driver](https://github.com/DnCraptor/murm386/blob/main/drivers/usbhid/usbserial.c), [USB host configuration](https://github.com/DnCraptor/murm386/blob/main/drivers/usbhid/tusb_config.h), [ESP32 programmer](https://github.com/DnCraptor/murm386/blob/main/src/espflash.c), [Disk Manager](Disk-Manager), [Hardware settings](BIOS-Setup), [USB and storage](USB-and-Storage).
