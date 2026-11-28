# Developer: Overview

## What it is
A C# mod for *Solasta: Crown of the Magister*, loaded by **Unity Mod Manager** (0.24.0 to 0.27.10) and patching the game with **Harmony**. It needs **Unfinished Business** (UB) and loads after it (`Info.json`: `Requirements` and `LoadAfter` = `SolastaUnfinishedBusiness`). Entry point: `SolastaDMMod.Main.Load`.

Source: the `SolastaDMMod` folder in this repo, built from `SolastaDMMod.sln`. **One `.cs` file per feature**, and each file has a plain-English header. Read it before changing anything. See [[Source files|Dev-Source-Files]].

## Design rules
- **Host = DM.** The PC that hosted the room is the DM for the session (`DmSession`). If the DM leaves, players go back to the main menu; there's no hand-over. Only the DM can save.
- **Every DM command is synced** as a timed command, so every PC runs it on the same game tick. This is the game's own pattern (`DmNetwork`, Photon events). Commands have numbered IDs (for example Vote = 27, TimeSkip = 33, CueBanner = 34).
- **Shared randomness:** rolls use the game's shared random number generator, so a roll command has to run on every PC in the same tick.
- **Nothing names the DM** to players (spell "hit by X" lines, traps).
- **DM tools are multiplayer-only.** Test them hosted with a second PC joining, never in single player.
- **Visual-only changes** (for example the DM's fog view) happen on one PC only and can't desync.

## Working method
- **Check the game first.** Before guessing at game behavior, read the decompiled game code, UB, and the [[game behavior notes|Dev-Game-Notes]].
- A finding is "a cause I found" until a test confirms it. After two failed guesses, stop guessing: log the thing directly or compare with a version that worked.
- Group several items into one build and test round. Every test list says what changed and why.
- Each build bumps the version in `Info.json`. Copy it to **every** PC and restart the game.
- Comments, notes and commits name the author as **Pyrae** (or "the DM"), never a real name.

## Logs
- `Mods\SolastaDMMod\Logs\DmMod.log`: the mod's own log, kept across game sessions (UMM's `Log.txt` and Unity's `Player.log` start over at every game start).
- `Logs\CombatLog_<campaign>_<playthrough>.txt`: the DM's combat log file (DM's PC only).
