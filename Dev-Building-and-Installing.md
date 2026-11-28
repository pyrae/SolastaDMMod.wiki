# Developer: Building and installing

## Build
- Open `SolastaDMMod.sln` in **Visual Studio 2022** and build, or run `dotnet build` on the solution.
- The game folder path is set in `SolastaDMMod.csproj`. The build installs into `<Solasta>\Mods\SolastaDMMod\`.
- The build needs the game's DLLs and NuGet packages (Harmony and others).

## Install on every PC
1. Raise `Version` in `Info.json` for every build.
2. Copy the `SolastaDMMod` mod folder (DLL + `Info.json`) to the `Mods` folder on the DM's PC **and** every player's PC.
3. Restart the game (a full restart, not a reload).
4. Check that the version matches everywhere. Mismatched builds can desync.

## Requirements
- **All Solasta DLCs** (Primal Calling, Lost Valley, Palace of Ice, Inner Strength). Built and tested only with every DLC installed.
- **Unity Mod Manager 0.24.0 to 0.27.10.** Don't move to a newer Unity Mod Manager; the mod is pinned at 0.27.10 or older.
- **Unfinished Business** (tested 1.5.97.127).

## Commits
- Author name **Pyrae** with the GitHub no-reply email, so no real name ends up in the history.
- Commit messages start with the version, for example `v0.23.4 time, DM cue auto-pause, combat log file`.
