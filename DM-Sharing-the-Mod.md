# DM: Sharing the mod with your players

Every player needs the **same version** of the DM Mod as you. Send them two files in a zip, and do it again whenever you update.

## Make the zip (on your PC)

1. Find your game folder. In Steam, right-click Solasta → **Manage** → **Browse local files**.
2. Open `Mods\SolastaDMMod`.
3. Make a new, empty folder on your desktop and name it exactly **`SolastaDMMod`**.
4. Copy **only these two files** into it:
   - `SolastaDMMod.dll`
   - `Info.json`

   Leave out everything else. `Logs`, `Export`, `campaign-names.txt` and any `.cache` file are yours; players don't need them.
5. Right-click the desktop `SolastaDMMod` folder → **Compress to ZIP file** (Windows 11), or **Send to** → **Compressed (zipped) folder** (Windows 10).
6. Send the zip to your players (Discord, email, a shared drive, whatever you use).

## What your players do

Send them a link to [[Player: Getting started|Player-Getting-Started]]. In short:
1. Install Unity Mod Manager (0.24.0 to 0.27.10) and Unfinished Business. Tell them which Unfinished Business version you use.
2. Extract the zip into their game's `Mods` folder, so they end up with `Mods\SolastaDMMod\SolastaDMMod.dll` and `Mods\SolastaDMMod\Info.json`.
3. Restart the game.

## When you update the mod

1. Make a new zip the same way.
2. Players **replace** their two files with the new ones and restart the game.
3. Before a session, check that everyone has the same version. Unity Mod Manager shows it next to Solasta DM Mod.

A version mismatch can make the game go out of sync.
