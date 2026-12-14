# FCOM command reference

FCOM is the native command interpreter of integrated FreeDOS. This page covers internal commands present in the current dispatcher, not every external FreeDOS utility or every feature of upstream FreeCOM.

Type `?` for the built-in command list and, for commands with a help resource, `COMMAND /?` (for example `DIR /?`). The help texts are inherited in part from FreeCOM; their presence alone does not prove that every upstream switch works identically.

## Files and directories

| Command | Purpose | Example |
| --- | --- | --- |
| `CD`, `CHDIR` | Show/change directory | `CD \GAMES` |
| `CDD` | Change drive and directory | `CDD D:\GAMES` |
| `DIR` | List files | `DIR /P`, `DIR /W` |
| `TYPE` | Display a text file | `TYPE README.TXT` |
| `COPY` | Copy files | `COPY A:\DATA.TXT C:\DATA.TXT` |
| `DEL`, `ERASE` | Delete files | `DEL OLD.TXT` |
| `REN`, `RENAME` | Rename files | `REN OLD.TXT NEW.TXT` |
| `MD`, `MKDIR` | Create directory | `MD WORK` |
| `RD`, `RMDIR` | Remove empty directory | `RD WORK` |
| `PUSHD`, `POPD`, `DIRS` | Directory stack | `PUSHD C:\GAMES` |
| `TRUENAME` | Resolve a full path | `TRUENAME DEMO.EXE` |
| `VOL` | Volume label/serial | `VOL C:` |

`C:` or `D:` selects a DOS drive. This is not the same as selecting a physical ATA slot in the firmware menu.

## Environment and command line

| Command | Purpose |
| --- | --- |
| `SET` | Display, set or remove environment variables (`SET NAME=value`, `SET NAME=`) |
| `PATH` | Set/display executable search path; `PATH ;` clears it |
| `WHICH` | Locate a command file in the search path |
| `PROMPT` | Change the prompt (for example `PROMPT $P$G`) |
| `ALIAS` | Manage command aliases |
| `HISTORY`, `DOSKEY` | Command history and editing |
| `LFNFOR` | Long-filename options for FOR/completion |
| `CLS` | Clear the console |
| `CTTY` | Change console device |
| `CHCP` | Display/change code page |
| `DATE`, `TIME` | Date/time |
| `VER` | Version information |
| `BEEP` | Beep |
| `BREAK`, `VERIFY` | DOS break checking and write verification settings |
| `MEMORY` | Shell memory information (not the external `MEM` utility) |
| `FDDEBUG` | Debug settings; availability depends on the build |

## Execution and batch files

| Command | Purpose |
| --- | --- |
| `COMMAND` | Start a child command interpreter |
| `EXIT` | Return from a non-permanent command interpreter |
| `ECHO`, `PAUSE`, `REM` | Batch output, pause and comments |
| `IF` | Conditional execution, including `ERRORLEVEL` and `EXIST` |
| `FOR` | Iterate over a set; use `%%` in a batch file |
| `GOTO`, `SHIFT`, `CALL` | Batch control flow and parameters |
| `LH`, `LOADHIGH` | Run a program using upper memory |
| `LOADFIX` | Run a program above the lowest 64 KiB |

Example `BUILD.BAT` using the native development tools:

```bat
@ECHO OFF
GCC -O2 DEMO.C -o DEMO.ELF
IF ERRORLEVEL 1 GOTO FAILED
DEMO.ELF
GOTO END
:FAILED
ECHO Compilation failed
:END
```

FCOM's bare-name binary execution tries `.COM` then `.EXE`. For a native file named `.ELF` or `.EZ`, specify that extension explicitly. An executable's contents, not its suffix, determine the loader. `WHICH` also searches batch suffixes; its lookup is not a guarantee that a file can execute.

Use a full filename when diagnosing path or format problems, and preserve the exact DOS error. Commands such as `FORMAT`, `FDISK`, and `MEM` are not listed as internal commands in this dispatcher; external utilities must be supplied separately.

Implementation: [FCOM dispatcher](https://github.com/DnCraptor/murm386/blob/main/src/fdos/fcom/fcom.c), [embedded help](https://github.com/DnCraptor/murm386/blob/main/src/fdos/fcom/fcom_help.inc). See [DOS compatibility](DOS-Compatibility) and [Development tools](Development-Tools).
