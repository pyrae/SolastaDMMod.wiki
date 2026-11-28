# Developer: Building and installing

## What you need
- *Solasta: Crown of the Magister* with **all DLCs** (Primal Calling, Lost Valley, Palace of Ice, Inner Strength). The mod is only built and tested that way.
- **Unity Mod Manager 0.24.0 to 0.27.10** installed for Solasta. Newer versions aren't supported.
- **Unfinished Business** (tested with 1.5.97.127), from its [releases page](https://github.com/EnderWiggin/SolastaUnfinishedBusiness/releases).
- **Visual Studio 2022**, or the .NET SDK for command-line builds.

## Build
1. Open `SolastaDMMod.csproj` and check the game folder path points to your Solasta install. The project references the game's own DLLs from there.
2. Open `SolastaDMMod.sln` in Visual Studio 2022 and build, or run `dotnet build` in the solution folder. NuGet restores the packages it needs.
3. The build copies the mod into `<Solasta folder>\Mods\SolastaDMMod\`.

## Release a new version
1. Raise `Version` in `Info.json`.
2. Build.
3. Install the new `SolastaDMMod.dll` and `Info.json` on **every** PC that will play: the DM's and all players'. (DMs: see [[Sharing the mod with players|DM-Sharing-the-Mod]].)
4. Restart the game fully on each PC. Mismatched versions between PCs can desync the game.

## Commit messages
Start with the version number, then a short summary, for example:
`v0.23.4 time, DM cue auto-pause, combat log file`
