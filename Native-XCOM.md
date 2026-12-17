# Native X-COM: UFO Defense

[На русском](Native-XCOM-ru) · [Application catalog](Application-Catalog)

The Russian DOS release of X-COM: UFO Defense (UFO: Enemy Unknown) has native ARM replacements for the game's two main programs:

| Game file | What it is | Source |
| --- | --- | --- |
| `UFOEXE\GEOSCAPE.EXE` | The geoscape: bases, interception, research, manufacture, saving | [apps/geoscape](https://github.com/DnCraptor/murm386/tree/main/apps/geoscape) |
| `UFO2EXE\TACTICAL.EXE` | The ground battle | [apps/tactical](https://github.com/DnCraptor/murm386/tree/main/apps/tactical) |

Despite the `.EXE` extension these are native EZ applications, not x86 programs. They follow the original's logic and use its files: maps, graphics, sound, texts and saved games keep the original formats. `INTRO.EXE`, `GO.COM` and the rest of the game are the original x86 programs, run by the emulator.

## Ready-made package

On 17 December 2026 the archive `Xcom_Ufo_Defense_RUS_patched_murm386_02.zip` was published in the Murmulator chat, with the tactical module completed. This version is in user acceptance testing (UAT). Quote this archive version in reports.

## Manual installation

The Russian DOS version of the game is required.

1. In `UFOEXE`, rename the original `GEOSCAPE.EXE` to `GEOSCAPE.ORG`.
2. In `UFO2EXE`, rename the original `TACTICAL.EXE` to `TACTICAL.ORG`.
3. Put the native `GEOSCAPE.EXE` and `TACTICAL.EXE` from [apps/compiled](https://github.com/DnCraptor/murm386/tree/main/apps/compiled) in their place.

Keep the `.ORG` files: the native modules read the original's tables and font metrics from them at run time. No game data is in the repository.

## Starting

1. In Win+F12 select BIOS `[native]` and BOOT OS `Native` (see [what boots from where](Disk-Manager#what-boots-from-where)). Native applications run only under the integrated DOS.
2. Change to the game directory and run `UFO.BAT`, as with the original.

`UFO.BAT` shows the intro and starts `GO.COM`, which runs the geoscape and the battle in turn as the original does: `GEOSCAPE "0"`, then `TACTICAL "1"` / `GEOSCAPE "1"` while the geoscape exits with code 2; code 0 returns to DOS.

## Saved games

Games are kept in `GAME_1` … `GAME_10` in the original format. A battle can be saved from its options menu; loading such a game from the geoscape continues the battle where it was saved.

## Reporting problems

Give the archive version, the exact UF2 name and board, and if possible the `GAME_n` directory saved shortly before the problem, with the steps taken. Do not compare the native modules' speed with the original x86 programs as the same benchmark.
