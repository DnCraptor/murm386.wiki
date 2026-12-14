# Troubleshooting

[На русском языке](Troubleshooting-ru)

Start with the exact UF2 filename and board. The steps below distinguish firmware configuration, hardware and guest-program failures rather than assuming that all hangs are emulator bugs.

## No picture or no boot

- Use the correct board build and connect a known working display before startup. The physical video path and guest video adapter are independent.
- Hold V or H at startup to request VGA or digital output on builds that support the override. A compile-time forced output can restrict this.
- Hold Delete during power-on to enter Safe Setup. It runs without applying the saved guest hardware parameters. Use it to correct a problematic setting, then save and reboot.
- For digital-display problems, distinguish loss of sync from a black picture with valid sync. Record the requested resolution and the physical output. HDMI audio selection and digital-video compatibility are separate issues.

See [Hardware settings](BIOS-Setup) and [Video modes](Video-Modes).

## PSRAM and SD errors

A no-paging build needs working QSPI PSRAM. A startup message `QSPI PSRAM not detected (>= 4 MB is required)` indicates that the firmware cannot continue on its direct-memory path. Verify board profile, actual chip/package and CS wiring against [board_config.h](https://github.com/DnCraptor/murm386/blob/main/src/board_config.h). A paging build is a separate option, not a guarantee of equivalent speed.

The startup code reports PSRAM readback, retries and detection failures. Record the entire message rather than just the apparent capacity. An unstable overclock may cause failures even with correctly connected hardware. Use conservative, hardware-appropriate clocks/voltage and back up the SD card before stability testing.

For `SD Card Error`, distinguish card not ready, unsupported filesystem and a numeric FatFS error. Use a supported FAT filesystem. A `Directory Error` indicates failure to create the required data/configuration directory; investigate write protection and filesystem integrity. Back up the card before formatting or repair.

## Cannot recover configuration

Safe Setup requires a mountable card. The current per-board INI lives in `/.config/386/<BOARD>/config.ini`. With power off, back up that directory, including marker files. Restore a known working configuration or temporarily move the configuration aside to allow firmware defaults, retaining the backup. Disk selections will also be affected by removal of the INI. Safe Setup uses `.safe.tmp` and `.safe.bak` files during its save operation; the firmware can recover a backup when the main INI is missing.

## DOS application hangs

Record the last message, whether the cursor still blinks, whether input works, and whether the firmware menu is accessible. This is evidence about the scope of the hang, not a proof of which core or subsystem is responsible. Test native and guest boot paths separately as applicable. For a suspected JIT regression compare matched builds with and without translation; record whether it occurs with a cold or warm cache.

## Missing or distorted audio

Confirm both the guest sound device and the physical audio output in Win+F11. The application must select the corresponding guest device. Distinguish digital PCM from music, and compare direct monitor audio with capture-device audio to separate capture latency from firmware timing. Record the exact scene that reproduces clicks or dropouts. See [Audio](Audio).

## USB DEVICE recovery

Esc in the DEVICE-mode Disk Manager requests a return to HOST and reboot. Disconnect after safely ejecting the exported medium on the computer. A DEVICE session with no host mount times out after 30 seconds. Back up disk images before permitting external writes.

## Diagnostic builds

| CMake option | Purpose |
| --- | --- |
| `DIAG_ENABLED` | Core0 lockup/fault catcher, with on-screen diagnostic dump |
| `DEBUG_ENABLED` | Verbose debug output |
| `XLAT_LOG` | JIT diagnostics in `xlat.log` |
| `PC_SAMPLE` | ARM-PC statistical profiling (JIT diagnostic log) |
| `AUDIO_TRACE` | Audio timing and click diagnostics; requires XLAT_LOG |
| `EZ_LOAD_DIAG` | EZ loader/startup diagnostics |
| `SUBSYS_PROFILE` | Core0 subsystem cycle profiling |

A diagnostic build is not the same binary as a production performance build. Preserve the exact ELF/MAP files for address resolution and the corresponding UF2, log and firmware commit. For fault reports photograph the complete dump, including register and fault status fields; do not report only the PC value. The diagnostic IRQ can observe some stuck native loops but cannot guarantee capture of every lockup.

Report problems in [GitHub Issues](https://github.com/DnCraptor/murm386/issues), with the configuration and reproducible steps described in [Game compatibility](Game-Compatibility). See [diagnostic implementation](https://github.com/DnCraptor/murm386/blob/main/src/diag.c) and [CMake options](https://github.com/DnCraptor/murm386/blob/main/CMakeLists.txt).

See [Diagnostics reference](Diagnostics-Reference) for exact boot messages, native fault fields and EXT error namespaces.

For systematic regression testing and a copyable issue template, see [UAT guide](UAT-Guide).

## Practical support cases

- A USB keyboard that stops responding immediately after Win+F10 is expected in DEVICE mode. A keyboard that stops responding during ordinary HOST operation is a different problem. Record whether the firmware OSD opens, and whether reconnecting the keyboard restores input.
- For a blank DVI monitor, test HDMI audio disabled and compare a matching PIO/DVI build where available. Repeat Delete during the USB startup input window if a held key was missed. Do not assume an HDMI TV or capture device proves DVI compatibility.
- An SD directory that appears stale after removing and reinserting the card is not a file-manager refresh bug by itself. Power off before removing the card; use controlled USB export for file transfer.

More examples and original reports: [FAQ](FAQ), [Community test reports](Community-Test-Reports).
