# Running native Doom

[На русском языке](Native-Doom-ru)

The repository stages an ARM/EZ Doom executable in [apps/compiled](https://github.com/DnCraptor/murm386/tree/main/apps/compiled). Despite its `.EXE` extension, it is not the original DOS x86 executable. It needs the native DOS loader and working QSPI PSRAM. Game data must be supplied separately from a lawful copy.

## Installation

1. Boot integrated BIOS and Native DOS using a suitable firmware build.
2. Create a writable DOS directory for Doom, for example `C:\DOOM`.
3. Copy the project's `doom.exe` and a compatible IWAD to that directory. Preserve any original x86 executable under another name or in a separate directory.
4. Change to that directory and run:

```bat
C:
CD \DOOM
DOOM
```

The source checks relative IWAD filenames in its working directory. For the normal Doom/Doom II case, `doom2.wad` takes priority over `doom.wad`; `doom1.wad` is also recognized. Additional IWAD names depend on the compiled game revision. Keep only the intended IWAD in the test directory when comparing versions. `C:\DOOM` is an example directory, not a hard-coded firmware requirement.

The engine is common to the Doom and Doom II data sets supported by the port. Community reports on 16 August confirmed both titles with their respective WADs; those observations predate current firmware.

## When the game does not start

- Distinguish the native executable from the original guest executable and report the exact filename/source and IWAD version.
- Record any loader error, `Out of memory` message or last visible startup line. Available native memory is not just the nominal PSRAM capacity.
- A November support exchange suggested starting with PC speaker when investigating sound setup and startup hangs. Use the matching game configuration, and test effects/music separately. This is a troubleshooting baseline, not a guarantee of a fix.
- Do not reuse performance figures for the native port as results for x86 Doom under PM32 JIT, or the reverse.

Source: [Doom port](https://github.com/DnCraptor/murm386/tree/main/apps/doom), [IWAD discovery](https://github.com/DnCraptor/murm386/blob/main/apps/doom/d_main.c#L1279-L1415). Community reports: [Doom II](https://t.me/ZX_MURMULATOR/285125/285141), [sound/memory troubleshooting](https://t.me/ZX_MURMULATOR/285125/302198).

See [Native applications](Native-Applications), [Audio](Audio) and [Performance tuning](Performance-Tuning).
