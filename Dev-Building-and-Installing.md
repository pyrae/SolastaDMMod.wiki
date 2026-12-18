# Developer: Building and installing

## What you need
- *Solasta: Crown of the Magister* with **all DLCs** (Primal Calling, Lost Valley, Palace of Ice, Inner Strength). The mod is only built and tested that way.
- **Unity Mod Manager**, the latest version, installed for Solasta.
- **Finishing Business**, the latest release, from its [Releases page](https://github.com/SolastaFinishingBusiness/SolastaFinishingBusiness/releases).
- **Visual Studio 2022**, or the .NET SDK for command-line builds.

## Build
1. Open `SolastaDMMod.csproj` and check the game folder path points to your Solasta install. The project references the game's own DLLs from there.
2. Open `SolastaDMMod.sln` in Visual Studio 2022 and build, or run `dotnet build` in the solution folder. NuGet restores the packages it needs.
3. The build copies the mod into `<Solasta folder>\Mods\SolastaDMMod\`.

## Release a new version
1. Raise the version in `Info.json` and in `SolastaDMMod.csproj` (`<Version>`).
2. Build.
3. Install the new `SolastaDMMod.dll` and `Info.json` on **every** PC that will play: the DM's and all players'. For your own test PCs you can copy the two files over. For players, build a new download (below). (DMs: see [[Sharing the mod with players|DM-Sharing-the-Mod]].)
4. Restart the game fully on each PC. Mismatched versions between PCs can desync the game.

## Build the player download
Players get one download, `SolastaDMMod-<version>.zip`, built by `package\build-package.ps1` (Windows PowerShell 5.1 or PowerShell 7). It holds only the DM Mod: `SolastaDMMod\` (`SolastaDMMod.dll` and `Info.json`), `START HERE.txt` (the install guide), `CREDITS.txt`, `LICENSE.txt` and `CHECKSUMS.txt`. Unity Mod Manager and Finishing Business come from their own pages, and Finishing Business gives players the DM's settings when they join, so nothing else is shipped.

- `-DmDir` (default `C:\Steam\steamapps\common\Slasta_COTM\Mods\SolastaDMMod`): where the built `SolastaDMMod.dll` and `Info.json` are. The script only reads it.
- `-OutDir` (default `C:\Dev\SolastaDMMod-package`). The build prints the zip's size and SHA-256.

### Before building a new version
- Set `$Version` in `build-package.ps1`. The build refuses to run if it doesn't match `Info.json`. The text files get the version filled in (`<version>` in `START HERE.txt`).
- Set `TestedVersion` in `DmStartupCheck.cs` to the Finishing Business version you tested with. An older Finishing Business gets the "needs the latest Finishing Business" message.

### Publish
Upload the zip to a GitHub release on the repository (`gh release create v<version> <zip> --prerelease` for a test build), with its SHA-256 in the release notes.

## Commit messages
Start with the version number, then a short summary, for example:
`DM mod 0.25.2: area and campaign-map notes, marks, Edit Spawn, 48 px resize corners`
