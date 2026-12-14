# Memory architecture

Murm386 has several distinct address spaces: RP2350 native memory, guest x86 physical/linear memory, guest VGA backing memory and (with EXT) remote video memory. Their capacities and pointers are not interchangeable.

## RP2350 firmware linker layout

The standalone linker template reserves the following regions. Addresses below are native ARM addresses, not DOS segment addresses. Sizes are linker-region capacities, not free heap measurements.

| Region | Start | Capacity |
| --- | --- | --- |
| FLASH | `0x10000000` | 1 MiB |
| DOS_API | `0x10100000` | 4 KiB |
| HIGH_FLASH_AREA | `0x10101000` | 3 MiB minus 4 KiB |
| RAM | `0x20000000` | 204 KiB |
| RAM_4_EXT | `0x20033000` | 40 KiB |
| CORE0_STACK_EXT | `0x2003D000` | 8 KiB |
| CORE0_STACK | `0x2003F000` | 4 KiB |
| GFX_BUFFER | `0x20040000` | 256 KiB standalone |
| SCRATCH_X | `0x20080000` | 4 KiB |
| SCRATCH_Y | `0x20081000` | 4 KiB |

The template also contains configurable EXT HOST regions. HOST reduces its local graphics buffer to 96 KiB and allocates the remaining upper SRAM between transport/service memory and the HOST JIT SRAM arena (default 112 KiB in CMake). The SLAVE uses a different linker layout. Do not use the standalone map for a SLAVE build.

Some memory regions are reused by different owners or startup phases; for example, the extended RAM region can hold a paging cache or JIT/cache/stack-related data according to the build. Inspect the actual ELF map rather than adding each possible use together.

## Guest memory and paging

Direct QSPI guest RAM uses PSRAM mapped at `0x11000000`. Guest access still passes through memory/device semantics where necessary; e.g. VGA aperture access is not ordinary PSRAM access. Guest conventional memory, XMS, native allocations and translator arenas compete for backing resources.

The paging model uses RAM for cached guest pages and can use a swap file on SD or a supported PSRAM backing path. Video profile selection affects the cache budget:

| Adapter | Guest VRAM | Paging cache | 2 KiB pages |
| --- | ---: | ---: | ---: |
| MCGA | 64 KiB | 192 KiB | 96 |
| EGA128 / VGA128 | 128 KiB | 128 KiB | 64 |
| EGA256 / VGA256 | 256 KiB | 40 KiB | 20 |

These cache sizes describe the paging model, not the direct-QSPI build. Direct `NO_PAGING` uses the VGA256 guest profile; EXT HOST reports its own remote SVGA capacity.

## Dynamic JIT and application memory

In the direct model the main JIT arena uses the native PSRAM pool shared with XMS; PM32 borrows part of the main arena. SRAM can hold a limited cache of translated code. Native executable loading and the XIP arena introduce additional memory constraints. Do not equate total detected PSRAM with the largest contiguous free block available to a program.

`JITMEM` can return JIT memory to the pool. See [JIT cache and memory control](JIT-Cache).

## Inspecting a build

Retain the ELF and MAP from the exact UF2 under test. The linker report shows static section occupancy, not peak native heap, XMS availability or stack high-water marks. Compare section sizes and runtime diagnostics separately. The linker assertions are deliberate constraints, not errors to work around by silently reducing a required graphics or stack reservation.

Sources: [memmap.ld.in](https://github.com/DnCraptor/murm386/blob/main/memmap.ld.in), [CMakeLists.txt](https://github.com/DnCraptor/murm386/blob/main/CMakeLists.txt), [video_profile.c](https://github.com/DnCraptor/murm386/blob/main/src/video_profile.c), [DOS memory manager](https://github.com/DnCraptor/murm386/blob/main/src/fdos/memmgr.cpp). See also [Coprocessor](Coprocessor) and [Native DOS API](Native-DOS-API).
