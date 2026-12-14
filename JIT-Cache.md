# JIT cache and memory control

The current translator uses native ARM code regions prepared at DOS EXEC or discovered during guest execution. XRIP remains the fallback execution engine. RM16 and PM32 have distinct translation paths and share a native PSRAM budget; a limited SRAM code cache can hold selected translated code.

## Runtime control with JITMEM

Copy `JITMEM.COM` from `apps/compiled` into a DOS directory on PATH. The firmware must be built with XLAT support.

| Command | Effect |
| --- | --- |
| `JITMEM` | Show configured/allocated arenas and largest free native pool block |
| `JITMEM 256 128` | Set total arena to 256 KiB and PM32 cap to 128 KiB |
| `JITMEM OFF` | Release JIT memory and use the interpreter |
| `JITMEM DEFAULT` | Restore the build defaults |

The general form is `JITMEM <arena> [<pm32>]`. Arena accepts 0 or 64–8192 KiB; PM32 cap accepts 0–1024 KiB (0 disables PM32). Leaving out the second argument preserves its setting. PM32 borrows from the main arena, leaving at least 64 KiB for RM16. Allocation can shrink when the pool is fragmented or too small. The settings last until reset; they are not a persistent INI profile.

Example for a memory-intensive DOS program:

```bat
JITMEM 256 128
GAME.EXE
JITMEM DEFAULT
```

Replace `GAME.EXE` with the actual program. JITMEM returns 0 for success, 1 for bad arguments/range and 2 when JIT control is unavailable. Arena release may be deferred until the current translated execution returns. The next hot entry or EXEC can allocate the new arena.

The DOS utility uses `INT 2Fh` AH=E3h (query, size control and default restoration). See the [JITMEM README](https://github.com/DnCraptor/murm386/blob/main/tools/jitmem/README.md) for register-level documentation.

## Coherency and lifecycle

Translated code is derived from guest bytes, not a replacement of the guest executable. The translation runtime must reject stale code when guest or native writes change its source and fall back to XRIP where a region cannot execute correctly. EXEC-time preparation is separate from dynamic admission, linking and eviction.

The resident cache and its SRAM mirror are memory resources; their presence does not imply that a disk cache exists. `XLAT_LOG` writes diagnostic `xlat.log` under the CPU data directory; it is not a serialized executable cache.

## Persistent SD cache: design status

Section 7 of the [FDOS JIT architecture](https://github.com/DnCraptor/murm386/blob/main/docs/FDOS-JIT-architecture.md) describes a proposed persistent store: first save hot-entry metadata and source hashes, then consider serialized ARM code only when measurements justify it. The sample `TMP/JIT/.../SI.EXE.JIT` paths are design examples, not an established file format or required SD layout. The later status section explicitly distinguishes offline sidecar compilation and persistence from implemented EXEC preparation and HLE.

In the reviewed main-branch `xlat_cache.c` and DOS loader no implemented `.JIT` sidecar read/write interface was identified. Therefore this Wiki does not publish a binary file layout, offline compiler invocation or claim that warm boot reuses translated machine code from disk. Persistent cache interoperability, validation, relocation and recovery remain to be documented when the implementation is available.

Sources: [xlat_cache.c](https://github.com/DnCraptor/murm386/blob/main/src/fdos/xlat/xlat_cache.c), [PM32 cache](https://github.com/DnCraptor/murm386/blob/main/src/fdos/xlat/pm32_cache.c), [DOS loader](https://github.com/DnCraptor/murm386/blob/main/src/fdos/task.c). See [CPU and JIT](CPU-and-JIT), [Memory architecture](Memory-Architecture) and [Benchmarks](Benchmarks).
