# Getting started

[На русском языке](Getting-Started-ru)

1. Select a UF2 matching your board and memory configuration from the [releases](https://github.com/DnCraptor/murm386/releases).
2. Put the RP2350 into BOOTSEL mode and copy the UF2 to the USB mass-storage boot drive.
3. Prepare the SD card and connect the display and keyboard supported by your board.
4. Start the firmware. Use the settings and disk manager to configure the system.

See [Supported hardware](Supported-Hardware) before selecting a build and [Keyboard shortcuts](Keyboard-Shortcuts) for the setup controls.

## SD card directories

Current firmware uses `386` as its CPU-specific data directory. Configuration is isolated by CPU and board:

```text
SD root/
  386/
  .config/
    386/
      <board variant>/
        config.ini
        force_vga      (optional)
        force_dvi      (optional)
```

The board-specific directory is determined by `BOARD_VARIANT_STR`, not necessarily by the UF2 filename prefix. The path is constructed by `CONFIG_BOARD_DIR` and `CONFIG_FILE_PATH` in [src/board_config.h](https://github.com/DnCraptor/murm386/blob/main/src/board_config.h).

## Recovery

Hold Delete at power-on to enter Safe Setup. The recovery path opens settings without applying saved hardware parameters and reboots after exiting. It is separate from normal guest execution.

For common questions about build selection, first boot, disk letters and USB peripherals, see [FAQ](FAQ). The `SWAP` startup indication does not mean QSPI PSRAM is present. Old `/286` setup instructions and unrelated `/murmulator` configuration files should not be used as current Murm386 configuration paths.
