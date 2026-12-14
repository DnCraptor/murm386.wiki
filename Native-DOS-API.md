# Native DOS API

Native ARM applications use firmware services through the FDOS ABI. The public headers live in [apps/api](https://github.com/DnCraptor/murm386/tree/main/apps/api). Use them instead of embedding system-table indices or internal emulator structures.

## API version and entry points

The current native API version is **26**. The read-only function table is at native address `0x10100000`; its existing slot numbers remain stable and new public services are appended.

| Slot(s) | Service |
| --- | --- |
| 0, 2 | Emulator context and BIOS call bridge |
| 3–8 | Guest physical reads and writes |
| 9 | PSRAM size |
| 11–12 | Process termination and cooperative service |
| 13–100 | Compiler/runtime math services |
| 101–110 | Diagnostic latch, runtime memory/I/O helpers, termination and EZ state |
| 111–115 | Process-owned allocator |
| 116 | Raw local video backing buffer |
| 117–118 | TSR0/TSR1 callback hooks |
| 119 | Host keyboard event queue |
| 120 | Notification of raw guest-memory writes for code invalidation |
| 121 | Shared guest memory access |
| 122 | Guest-to-VRAM copy callback |
| 123 | Physical VRAM access service |
| 124–125 | FRANK Dev and PicoMite compatibility blocks |

Full signatures and semantics: [API reference (English)](https://github.com/DnCraptor/murm386/blob/main/apps/api/DOS-API-REFERENCE.md) and [Russian](https://github.com/DnCraptor/murm386/blob/main/apps/api/DOS-API-REFERENCE-ru.md).

## Building a native application

Use `apps/test` or another existing native application as the build template. The common runtime module is attached after the application target exists:

```cmake
include(${CMAKE_CURRENT_SOURCE_DIR}/../api/native-dos-runtime.cmake)
native_dos_runtime_attach(my_target)
```

The path assumes a project directory directly under `apps`. This fragment is not a complete build definition: the target must also use the appropriate startup files, relocatable linker configuration and target toolchain. See [apps/test/CMakeLists.txt](https://github.com/DnCraptor/murm386/blob/main/apps/test/CMakeLists.txt).

A native DOS program can yield during a long foreground computation:

```c
#include "dos_yield.h"

int main(void)
{
    dos_yield();
    return 0;
}
```

`dos_yield()` services the platform and returns emulator time in microseconds. It does not create a thread or a timer scheduler.

## Memory, video and IRQ rules

- Use `dos_phys_*` for guest physical accesses. On paging builds, arbitrary guest addresses do not have stable ARM pointers. The shared-buffer mapping API provides stable aliases for suitable allocated low-memory buffers; the simple non-XIP header path assumes direct QSPI RAM.
- Allocate DOS-compatible buffers using `dos_alloc_low()` and release them with `dos_free_low()`. The native `malloc()` allocator is separate.
- A raw VRAM pointer bypasses VGA aperture/plane/latch semantics and may not be usable for remote video. API v25 physical VRAM services permit access without a local pointer; call these in foreground context, not from IRQ callbacks.
- Direct stores to guest code must respect the JIT invalidation contract (`dos_phys.h`). Do not use ordinary native copying to bypass it.
- TSR0 runs from the core0 periodic timer path; TSR1 runs from the core1 video scanline DMA path. Keep callbacks short, resident, and free from DOS/stdio/file calls and allocation. Save the previous hook, chain it when its work is still needed, and restore it when finished.
- A native ARM handler address cannot be installed directly in the x86 IVT. Use the native vector ownership helpers in `dos_vect.h`.

## FRANK and PicoMite service blocks (v26)

Existing native applications may opt into both blocks without changing executable format or adopting a foreign CRT. The native process must request API v26 or later and at least 64 KiB native stack. Example process requirements and accessors:

```c
#include "dos-api.h"
#include "ez.h"

const native_ez_process_requirements __native_ez_process_requirements = {
    DOS_COMPAT_STACK_SIZE, 0, DOS_COMPAT_API_VERSION
};

int main(void)
{
    const dos_frank_api *f = dos_frank();
    const struct pmapp_services *p = dos_picomite();
    return (!f || !p) ? 1 : 0;
}
```

The blocks are RP2350 ARM, core0 thread-mode and process-scoped. Test for NULL. Do not retain them after process exit or call the services from interrupt context. FRANK and PicoMite share graphics and PCM ownership; do not drive both audio interfaces simultaneously or retain framebuffer pointers across layout changes.

Do not mix foreign `FILE`, `stat`, time or errno objects with native DOS libc. The FRANK thread API is main-thread compatibility, not a general native scheduler. PicoMite unimplemented services may be NULL. See [DOS-COMPAT-API.md](https://github.com/DnCraptor/murm386/blob/main/apps/api/DOS-COMPAT-API.md) for the canonical contract.

See [Native applications](Native-Applications), [FRANK ABI](FRANK-ABI) and [Memory architecture](Memory-Architecture).
