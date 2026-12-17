# Disk Manager

[На русском языке](Disk-Manager-ru)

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

## What boots from where

| BOOT OS | What boots | From where |
| --- | --- | --- |
| Native | The firmware's integrated DOS | From the SD card: only with BIOS `[native]` and BOOT OS `Native`. Set SD-CARD to First or Last so DOS sees its partitions. |
| Guest | A guest OS (MS-DOS, Windows etc.) | Only from a floppy image (FDD-0/FDD-1) or a hard disk image (ATA). |

A guest OS cannot boot from the SD card itself. For example, MS-DOS 7.22 installed directly on the SD will not boot as Guest: install it into a floppy or hard disk image, attach the image in Win+F12, select BOOT OS `Guest`, save and reboot. Only the integrated DOS (Native) boots from the SD.

Native applications (such as [native Doom](Native-Doom) and [X-COM](Native-XCOM)) run only under the integrated DOS (Native).

## Raw SD and USB DEVICE mode

The SD-CARD option exposes the raw card through the BIOS disk interface, with its position set to First or Last. This is distinct from mounting an ordinary image file. Back up the card before allowing guest software to modify raw storage.

USB DEVICE mode exports the first attached image, checked in this order: FDD-0, FDD-1, ATA0-0, ATA0-1, ATA1-0, ATA1-1. With no attached image, DEVICE falls back to raw SD and enables SD-CARD if necessary. It opens the Disk Manager at startup. See [USB and storage](USB-and-Storage) for the role-switching procedure.

The modem firmware row accepts `.bin` files. It is a separate flashing operation, not a guest drive; the programmer expects a merged classic ESP32 image and USB HOST mode. See [Wi-Fi modem](WiFi-Modem) for the programming procedure and limitations.

Implementation: [diskui.c](https://github.com/DnCraptor/murm386/blob/main/src/diskui.c), [diskui.h](https://github.com/DnCraptor/murm386/blob/main/src/diskui.h).

## Why a DOS drive letter is missing

First/Last control BIOS ordering, not a fixed drive letter. The current BIOS lists raw SD in addition to attached ATA HDDs and appends a detected USB mass-storage disk after them. DOS assigns letters to recognized partitions at boot; an optical ATA slot is not an ordinary HDD. In a v1.27-2 report, four attached HDD images plus SD left one drive inaccessible; using three images was the suggested workaround. This report is not proof of a current four-disk BIOS limit. Reproduce with First and Last and record the boot partition listing before filing an issue. See [Community test reports](Community-Test-Reports) and [disk.c](https://github.com/DnCraptor/murm386/blob/main/src/disk.c#L625-L705).

Do not hot-remove the physical SD card. Refreshing a file manager does not invalidate firmware or DOS filesystem state. Use the controlled USB export workflow or power off first.
