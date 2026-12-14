# CPU, JIT and memory

The current x86 execution engine is XRIP. Native FreeDOS services and the x86 interpreter cooperate with an optional hybrid translator targeting Arm Thumb-2.

## Memory models

- `NO_PAGING=ON`: direct QSPI PSRAM guest memory. The default video profile is VGA256.
- `NO_PAGING=OFF`: paging memory model. The default video profile is RUNTIME.

RUNTIME includes MCGA, EGA128, EGA256, VGA128 and VGA256 guest-visible profiles. CMake rejects RUNTIME with NO_PAGING.

## Translation configuration

| CMake option | Purpose |
| --- | --- |
| `XLAT` | Enable dynamic x86-to-Arm translation |
| `XLAT_PM32` | Enable flat unpaged 32-bit protected-mode translation |
| `XLAT_PRECOMPILE` | Prepare real-mode regions during DOS EXEC |
| `XLAT_HLE` | Recognize audited guest library functions |
| `XLAT_TRACES` | Translate hot code without loops |
| `XLAT_ARENA_KB` | Main translation arena size |
| `XLAT_SRAM_ARENA_KB` | Standalone SRAM code cache size |
| `XLAT_HOST_SRAM_ARENA_KB` | EXT HOST SRAM code cache size |

These are build settings, not performance or compatibility guarantees. Consult the current CMake configuration for defaults and dependencies.

## Developer references

- [Build configuration](https://github.com/DnCraptor/murm386/blob/main/CMakeLists.txt)
- [Hybrid translation architecture](https://github.com/DnCraptor/murm386/blob/main/docs/FDOS-JIT-architecture.md)
- [PM32 architecture](https://github.com/DnCraptor/murm386/blob/main/docs/FDOS-PM32-architecture.md)

The architecture documents include historical experiments and proposed work. Their status sections distinguish implemented features from open tasks.

## Runtime memory control

See [JIT cache and memory control](JIT-Cache) for the JITMEM utility, cache lifecycle and the status of persistent SD caching. The [Memory architecture](Memory-Architecture) page explains SRAM regions and guest/native memory ownership.

See [Performance tuning](Performance-Tuning) for controlled comparisons, and [CMake reference](CMake-Reference) for build-time limits and dependencies.
