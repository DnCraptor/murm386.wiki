# FRANK ABI compatibility

Murm386 implements a compatibility layer for native FRANK applications. This is distinct from the ordinary native FDOS SDK and from guest x86 DOS APIs. The Frank headers staged with the development tools describe the Frank interface; they are not interchangeable with FDOS SDK headers.

## Service groups

The compatibility resolver includes services for standard I/O, input, text, graphics, PCM sound, time/RTC, strings, math, process-related functions and compiler runtime helpers. Representative names include `fk_yield`, `fk_sleep_ms`, `fk_time_us`, `fk_sym`, `time`, `gettimeofday`, `getenv`, `system`, and ARM EABI memory helpers.

The authoritative implementation is the export resolver and its associated service modules. An upstream declaration or a successful relocation does not by itself prove full behavioral compatibility.

## Import resolution and capability discovery

The ELF resolver first searches implemented services and then optional import handling. `fk_sym` is intended to expose supported capabilities rather than every optional loader import. The native FDOS adapter also deliberately excludes FRANK process-unwind functions from its symbol lookup because they are not native CRT aliases.

The DOS API table exposes the native FRANK adapter at slot 124 (`dos_api_frank`). The bound adapter currently reports version 1 and its structure size. Native clients should use the corresponding API definition rather than hard-code undocumented signatures.

## Porting applications

- Compile for compatible ARM Thumb and use the Frank headers for FRANK applications.
- Keep imported function signatures consistent with the source ABI.
- Treat missing imports and unimplemented behavior separately. Report the exact symbol or failing operation, application version and firmware build.
- Do not infer support for all upstream services or GCC helpers from successful compilation of one application.

References: [FRANK compatibility sources](https://github.com/DnCraptor/murm386/tree/main/src/compat/frank), [exports.c](https://github.com/DnCraptor/murm386/blob/main/src/compat/frank/exports.c), [DOS API table](https://github.com/DnCraptor/murm386/blob/main/src/dos_api.c), [FRANK Dev upstream](https://github.com/rh1tech/frank-dev).

The native compatibility blocks were added in DOS API v26. Native clients requesting v26 and the minimum compatibility stack can use both `dos_frank()` and `dos_picomite()`; see [Native DOS API](Native-DOS-API) for lifetime and memory constraints.
