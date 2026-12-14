# Disk Manager

Open the Disk Manager with **Win+F12**. Use Up/Down to move between rows. Enter selects an image or ejects the currently attached image; Left/Right changes the toggle rows. The file browser uses Up/Down, Enter to open a directory or select a file, and Esc to return to the drive list.

## Drive and device rows

| Row | Function | Quick select |
| --- | --- | --- |
| FDD-0 | First floppy drive | A |
| FDD-1 | Second floppy drive | B |
| ATA0-0 | Primary ATA master | C |
| ATA0-1 | Primary ATA slave | D |
| ATA1-0 | Secondary ATA master | E |
| ATA1-1 | Secondary ATA slave | F |
| SD-CARD | Raw SD card via BIOS: Off, First or Last | |
| USB mode | HOST or DEVICE | |
| USB modem | ESP32 modem firmware selection | H |
| BIOS | System BIOS selection; `[native]` means integrated BIOS | G |
| BOOT OS | Native or Guest boot | |

The letters select rows, not DOS drive letters. The file browser normally starts in `/386` when no previous image path is available.

## Attaching and ejecting media

1. Select an empty drive and press Enter.
2. Navigate to the image and press Enter to select it.
3. Choose the bottom action, **Save and Exit** or **Save and Reboot**, to commit the configuration.

For a populated drive, Enter first requests ejection. ATA slots can hold a disk image or an optical device; `[CD-ROM]` represents an optical drive without inserted media. Image contents determine whether a selected file is optical or an ordinary disk image. The browser accepts `.img`, `.ima`, `.vhd`, `.iso` and `.bin`; this extension filter does not guarantee that every variant of those image formats is supported. BIOS selection accepts `.bin` and `.rom`.

Floppy changes can take effect without rebooting. Changes to HDDs, ATA device types, BIOS, raw SD placement, USB role or boot OS normally require rebooting. An existing ATAPI CD-ROM device can exchange optical media without changing the device type or rebooting.

**Esc is not a general cancel command:** in normal HOST mode it applies pending floppy changes temporarily and exits without saving them to the persistent configuration. Other pending drive changes are discarded. In USB DEVICE mode Esc exits to HOST and reboots instead.

## Native and Guest boot

- **Native** selects the integrated FreeDOS environment.
- **Guest** selects booting an operating system from guest boot media.

This is independent of the BIOS row. Save and reboot after changing the boot OS.

## Raw SD and USB DEVICE mode

The SD-CARD option exposes the raw card through the BIOS disk interface, with its position set to First or Last. This is distinct from mounting an ordinary image file. Back up the card before allowing guest software to modify raw storage.

USB DEVICE mode exports the first attached image, checked in this order: FDD-0, FDD-1, ATA0-0, ATA0-1, ATA1-0, ATA1-1. It opens the Disk Manager at startup. See [USB and storage](USB-and-Storage) for the role-switching procedure.

The modem firmware row accepts `.bin` files. It is a separate flashing operation, not a guest drive; select Flash and Exit only with the correct modem firmware.

Implementation: [diskui.c](https://github.com/DnCraptor/murm386/blob/main/src/diskui.c), [diskui.h](https://github.com/DnCraptor/murm386/blob/main/src/diskui.h).
