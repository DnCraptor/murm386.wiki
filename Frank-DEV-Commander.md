# Frank DEV Commander (FDC)

FDC is a native DOS dual-panel file manager and IDE adapted from Frank Dev v1.00. It runs under Murm386, not as a replacement firmware. The primary documentation is [apps/fc/README.md](https://github.com/DnCraptor/murm386/blob/main/apps/fc/README.md).

## Install and start

Copy `FDC.COM`, `FDLUA.COM` and `FDMEDIA.COM` together to a DOS directory and update them as a set. The latter two are separate EZ child processes using FRANK named imports. Install the matching firmware. For development, also install TCC.COM, GCC.COM, CC1.EXE, FKAS.COM and the FRANK `INCLUDE` directory as described in [Development tools](Development-Tools).

For example, with the tools installed in `C:\GCC` and FDC in `C:\TOOLS`:

```bat
SET PATH=C:\GCC;C:\TOOLS;%PATH%
SET GCC_INCLUDE=C:\GCC\INCLUDE
FDC
```

Both panels start in the current directory. F10 confirms exit and returns to DOS in the active panel's directory.

## File panels

| Key | Action |
| --- | --- |
| Tab | Switch panels |
| Arrows, PgUp/PgDn, Home/End | Move selection |
| Enter | Open directory, run program/project/script, otherwise view file |
| Ins, keypad + / - / * | Mark file, select/unselect by mask, invert marks |
| F1 | Help |
| F2 / F9 | Panel menu |
| F3 | View file or open media |
| F4 | IDE on selected file or new buffer on a directory |
| F5 / F6 | Copy / rename or move |
| F7 / F8 | Create directory / delete |
| Ctrl+Enter | Insert selected filename into command line |
| Ctrl+E / Ctrl+X / Ctrl+Y | Command history / clear line |
| Ctrl+O / Ctrl+R / Ctrl+H | User screen / refresh / toggle hidden and system files |
| Ctrl+F3..F6 | Sort by name, extension, date, size |
| Alt+F1 / Alt+F2 | Drive selection for left/right panel |
| Alt+letter | Jump to filename |

F3 viewer reads up to the first 4 MiB; F4 toggles hex mode, F7 searches UTF-8 bytes and F8 cycles encodings. The file panels use DOS 8.3 names; the editor uses UTF-8. The interface is 80 columns by 25–50 rows.

## IDE workflow

| Key | Action |
| --- | --- |
| F2 / F3 | Save / open another buffer |
| F6 | Cycle through up to nine windows |
| F9 | Build sibling `.ELF` |
| Alt+F9 | Compile one file to `.O` |
| Ctrl+F9 | Save changes and run using Run / Arguments |
| Alt+F8 / Alt+F7 | Navigate compiler diagnostics |
| F10 / Alt+X | IDE menus / return to panels |

Use Compile / Primary file to choose a `.RSP` for a multi-file project. F9 and Alt+F9 ask before replacing an output; Enter on a source/project and `run FILE [args]` build a temporary ELF without replacing the existing ELF. The source folder must be writable. The IDE's TinyCC project reader supports up to 16 KiB and 256 arguments, including comments and a subset of compiler options; it owns the output name and build mode. This is not a universal GCC response-file parser.

The internal command line supports `edit`, `view`, `play`, `lang`, `lua`, `python` and language registry commands. `tcc`, `gcc`, `fkas` invoke installed tools; other commands and shell redirections go through `COMMAND.COM /C`. Ctrl+O displays the last output. The command line accepts 122 CP866 bytes.

## Languages and script resources

Keep the Frank Dev `\FRANKDEV\LANG` tree for optional Pascal and Java resources. The language registry searches `FRANK_LANG`, then `\FRANKDEV\LANG`, `\DEV\LANG`, `\LANG` on the starting drive. It accepts `LANGUAGES.INI`, `LANGUA~1.INI` and `LANG.INI`; stock associations are used without an INI. `lang` lists resolved executables and stack requirements; Ctrl+R reloads the registry on the active drive. For MicroPython use its DOS short filename `MICROP~1.ELF` or a `MICROPY.ELF` copy.

FDLUA uses the absolute script path to set the FRANK working directory; its REPL retains the application directory. External ELF interpreters receive the `FRANK_SCRIPT_KB` stack hint; the current loader supports child-owned PSRAM stacks up to 512 KiB. Older firmware may ignore the hint and use the interpreter directory. Optional interpreters are not included merely by installing FDC.

## Media

F3 or Enter opens BMP, GIF (first frame), JPG, PNG, TGA, WAV, MP3, FLAC and MOD. Space toggles image fit/actual size or pauses audio. Arrows pan an image, Left/Right seek ten seconds for non-MOD audio, +/- adjust volume and Esc exits. Playback is foreground only; images and modules must fit available memory.

## Build and validate

```sh
cmake -S apps/fc -B apps/fc/build -DCMAKE_BUILD_TYPE=Release
cmake --build apps/fc/build --target fc
```

The build stages the three commands in `apps/compiled`. It needs Pico SDK, ARM GCC, host C compiler, Python and Git. Use `-DFC_FRANK_DEV_DIR=...` for a local pinned Frank Dev checkout; on Windows `ELF2EZ_HOST_GCC` can name the host compiler. `fdhelpers` builds only the two helper commands.

The source README's smoke test covers ZOPA.RSP and ZX.RSP builds, temporary runs that preserve the ELF, diagnostics from BAD.C, Lua arguments and scripts outside the interpreter directory. These examples require the corresponding external project files. They are test procedures, not a claim that all tests passed on every board.

Original board setup, UF2 flashing, PicoMite APP launching, network and USB unmount services are not implemented by FDC. For ABI limits see [FRANK ABI](FRANK-ABI).
