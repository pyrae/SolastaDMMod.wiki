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
1. Raise the version in `Info.json` and in `SolastaDMMod.csproj` (`<Version>`).
2. Build.
3. Install the new `SolastaDMMod.dll` and `Info.json` on **every** PC that will play: the DM's and all players'. For your own test PCs you can copy the two files over. For players, build new downloads (below). (DMs: see [[Sharing the mod with players|DM-Sharing-the-Mod]].)
4. Restart the game fully on each PC. Mismatched versions between PCs can desync the game.

## Build the player downloads
Players install from two downloads, built by `package\build-package.ps1` (Windows PowerShell 5.1 or PowerShell 7):
- `SolastaDMMod-<version>-Setup.zip`: a Setup wizard (`SolastaDMMod-<version>-Setup.exe`) plus `START HERE.txt`, `CHECKSUMS.txt`, `CREDITS.txt` and `LICENSES\`.
- `SolastaDMMod-<version>-Manual-Install.zip`: `MANUAL INSTALL.txt` and a `files\` folder with the same parts as loose files, plus `CHECKSUMS.txt`, `CREDITS.txt` and `LICENSES\`.

### What the build needs
- **Inno Setup 7** (its compiler, `ISCC.exe`). The script looks in the usual install folders, or pass `-Iscc <path>`.
- **A testers folder** (`-Testers`, default `C:\Dev\SolastaDMMod-testers`) with the official `SolastaUnfinishedBusiness-<version>.zip` release and the Unity Mod Manager 0.27.10 installer zip from Nexus. The script checks the Unfinished Business zip's SHA-256.
- **A working game install** (`-Game`, default `C:\Steam\steamapps\common\Slasta_COTM`). The script only reads it. It takes:
  - the built DM Mod from `Mods\SolastaDMMod`;
  - the Unfinished Business settings to ship, from `Mods\SolastaUnfinishedBusiness\Settings.xml` (the default hero names are blanked);
  - Unity Mod Manager's `Config.xml`.
- The output goes to `-OutDir` (default `C:\Dev\SolastaDMMod-package`). The build prints each zip's size and SHA-256, plus Setup.exe's SHA-256.

### Before building a new version
The version number is written in several places. Update all of them. The build only checks the first one, so the others are easy to miss:
- `$Version` in `build-package.ps1`. The build refuses to run if it doesn't match `Info.json`.
- `#define AppVer` in `package\setup\SolastaDMMod.iss`.
- The version in the text files: `START HERE.txt`, `MANUAL INSTALL.txt` and `CREDITS.txt`.
- For a new Unfinished Business version, also update `$UbVersion` and `$UbSha256` in the script, `UbVer` in the Setup script, and the Unfinished Business version in the text files.

### What Setup does
- Runs without administrator rights. A protected game folder gets a clear message to use "Run as administrator", and nothing is changed.
- Finds the game folder through Steam's library list or GOG's registry entries.
- Checks everything first and asks all its questions before changing anything: replace an unsupported Unity Mod Manager, replace a different Unfinished Business version, use the shipped settings.
- Never deletes a player's file. Changed files are kept as `<name>.backup-<date-time>`, and a replaced Unfinished Business folder is moved to `<game>\Mods-backups\`.
- Writes `Mods\SolastaDMMod\install-log.txt`.
- Registers an uninstaller ("Solasta DM Mod" in Installed apps). It removes the DM Mod and, if ticked, Unfinished Business and Unity Mod Manager. It keeps the DM Mod's Logs folder, exports and campaign-names.txt, and removes install-log.txt.
- For tests: `/VERYSILENT /SUPPRESSMSGBOXES /DIR="<game folder>" /LOG=<file>` answers every question with its default. The uninstaller takes `/REMOVEUB` and `/REMOVEUMM`. Test against a fake game folder (an empty `Solasta.exe` plus `Solasta_Data\Managed\`), never a real install.

### Publish
Upload both zips to a GitHub release on the repository (`gh release create v<version> <zips> --prerelease` for a test build), with each zip's SHA-256 in the release notes. The zips are too big to commit: Setup.exe alone is over GitHub's 100 MB file limit.

## Commit messages
Start with the version number, then a short summary, for example:
`DM mod 0.25.2: area and campaign-map notes, marks, Edit Spawn, 48 px resize corners`
