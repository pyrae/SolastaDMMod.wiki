# Developer: Overview

The Solasta DM Mod is a C# mod for *Solasta: Crown of the Magister*. It lets the host of a multiplayer game act as a live Dungeon Master, with tools that stay in sync on every player's PC.

## How it's built
- **Loaded by Unity Mod Manager** (the latest version). Entry point: `SolastaDMMod.Main.Load`.
- **Changes the game with Harmony patches**: small hooks that run before or after the game's own methods.
- **Runs with Finishing Business**, a large community mod that continues Unfinished Business. The DM Mod loads after it (`LoadAfter` in `Info.json`) and checks at startup that it's there, loaded and at least the tested version (`DmStartupCheck.cs`); if not, the DM Mod stays off and says why.
- **Uses the game's own multiplayer layer** (Photon) for its network messages.

## Code layout
Everything lives in the `SolastaDMMod` project, built from `SolastaDMMod.sln`. **Each feature has its own `.cs` file**, and each file starts with a plain-English comment explaining what the feature does and how. Read that comment before changing a file. The [[Source files|Dev-Source-Files]] page lists them all.

## Design principles

### The host is the DM
The PC that hosts the multiplayer room is the DM for that session (`DmSession`). Only the DM can save. If the DM leaves, everyone returns to the main menu; there's no hand-over to another player.

### Every DM action is synced
A DM action (spawning a monster, casting a spell, a roll) is sent to all PCs as a command scheduled for a specific game tick, so every PC runs it at the same moment. This mirrors how the game syncs its own actions (`DmNetwork`). Each command type has a numbered ID.

Dice rolls use the game's shared random number generator. That's why a roll must run on every PC in the same tick: if one PC rolled on its own, the PCs would drift apart.

### Screen-only features stay local
Features that only change what the DM sees (fog view, extra zoom, the second monitor) run on the DM's PC alone. They can't cause a desync.

### Players never see who did it
Spells and traps the DM triggers don't name the DM.

## Testing
- Testing the DM tools as players see them needs **two PCs**: one hosting as DM, one joining as a player. Practice mode (single player) lets you check the DM's side on one PC, except the parts that work only in multiplayer (Pause, the DM cue pause and the party-wipe hold; see [DM: Practice mode](DM-Practice-Mode)).
- Install the **same build on both PCs** and restart the game fully after each install.
- Logs to check:
  - `Mods\SolastaDMMod\Logs\DmMod.log`: the mod's own log, kept across game launches. (Unity Mod Manager's `Log.txt` and Unity's `Player.log` start fresh every launch.)
  - `Mods\SolastaDMMod\Logs\CombatLog_<campaign>_<playthrough>.txt`: the DM's combat log file (DM's PC only).

## Before you change game behavior
Check how the game itself does it first: the decompiled game code, Finishing Business's source, and the [[game behavior notes|Dev-Game-Notes]]. Solasta often has an existing method or pattern you can hook instead of rebuilding it.
