# Building from source

The current CMake configuration uses Pico SDK 2.3.1 and the RP2350 Arm platform for the M2 HSTX target. The VS Code Pico extension integration specifies toolchain 14_2_Rel1 and picotool 2.3.1.

Clone the source:

```sh
git clone --recurse-submodules https://github.com/DnCraptor/murm386.git
cd murm386
```

Example using the Unix build wrapper:

```sh
./build.sh -M2 -VGA256 -504 -p 66 --no-paging
```

Use `./build.sh --help` for the wrapper options. Direct CMake configuration exposes additional settings such as HOST, SLAVE and XLAT options.

| CMake setting | Description |
| --- | --- |
| `BOARD` | Physical board profile |
| `CPU_SPEED` | Build CPU clock in MHz |
| `PSRAM_SPEED` | Maximum QSPI PSRAM clock in MHz |
| `VIDEO_MODE` | Guest video adapter profile |
| `NO_PAGING` | Direct QSPI PSRAM guest memory |
| `FORCE_HDMI`, `FORCE_VGA` | Physical output override |
| `M2P2_HSTX_AUDIO` | M2 HSTX video/audio path; requires 504 MHz |

CMake writes firmware outputs under `bin/<CMAKE_BUILD_TYPE>/`. Firmware filenames encode the board, video profile, clock, PSRAM setting, version and relevant feature suffixes such as `-np`.

Use the [current CMakeLists.txt](https://github.com/DnCraptor/murm386/blob/main/CMakeLists.txt) and [build.sh](https://github.com/DnCraptor/murm386/blob/main/build.sh) as the reference. Overclocked builds are not guaranteed to work on every board.

See [CMake reference](CMake-Reference) for defaults, dependencies, role constraints and reproducible configuration examples.
