# USB and storage

The native USB controller has two runtime roles. It cannot act as USB HOST and USB DEVICE simultaneously through the same controller.

## HOST

HOST is used for supported USB peripherals, including HID keyboard/mouse, USB mass-storage host support and USB serial modems mapped to guest COM1. Device compatibility depends on the hardware and firmware build. See [Wi-Fi modem and DOS networking](WiFi-Modem) for connection, ESP32 flashing and PPP.

## DEVICE (export a disk image to a computer)

1. In the Disk Manager, attach the image you intend to export. Save the configuration first.
2. Ensure the image is the first attached image in the order FDD-0, FDD-1, ATA0-0, ATA0-1, ATA1-0, ATA1-1.
3. Press Win+F10 to switch the USB role and reboot. Alternatively select DEVICE in the Disk Manager and save/reboot.
4. Connect the native USB port to the computer. DEVICE mode opens the Disk Manager and exports the selected image as USB mass storage.
5. Complete file operations and safely eject the USB storage from the computer before returning to HOST. Esc in the DEVICE Disk Manager saves HOST, shuts down USB and reboots. Disconnect handling also returns the firmware to HOST; the menu documents an automatic exit after 30 seconds without a USB host.

If no floppy or ATA image is attached, DEVICE falls back to the entire physical SD card. The Disk Manager enables raw SD (Last) if it was Off, before binding the USB medium. To copy new images onto the card rather than into an image, detach all floppy/ATA images, save the configuration, then enter DEVICE. Confirm the highlighted medium before writing; this fallback exposes the card itself, including its filesystem. See [USB mass-storage implementation](https://github.com/DnCraptor/murm386/blob/main/drivers/usbhid/usbmsc_device.c). Do not use an image simultaneously from two filesystems. Before USB export, shut down software that writes to it and keep a backup of important data.

A USB keyboard attached to the native USB port cannot remain a HOST peripheral while that port is operating as DEVICE. Use PS/2 where supported or allow the automatic return path to complete.

The USB role is persisted in the board-specific configuration. Safe Setup also offers the USB role for the next boot. See [Disk Manager](Disk-Manager) and [Hardware settings](BIOS-Setup).

Implementation: [main.c](https://github.com/DnCraptor/murm386/blob/main/src/main.c), [diskui.c](https://github.com/DnCraptor/murm386/blob/main/src/diskui.c), [USB drivers](https://github.com/DnCraptor/murm386/tree/main/drivers/usbhid).
