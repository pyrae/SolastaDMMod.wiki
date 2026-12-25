# Developer: Source files

Each feature lives in its own file in the `SolastaDMMod` folder. This page is a quick map; the comment at the top of each file has the details.

## Core
| File | What it does |
|---|---|
| `Main.cs` | Unity Mod Manager entry point (`Main.Load`), Harmony setup, logging to `DmMod.log`, quit hook, patch order check |
| `DmSession.cs` | Host = DM; DM leaving sends players to the main menu; only the DM saves |
| `DmNetwork.cs` | Synced timed commands over Photon (every PC runs a command on the same tick); practice mode in single player (Photon's offline room) |
| `DmSettings.cs` | DM settings (message look, fog strength, second monitor, cue banner text) |
| `Info.json` | Mod ID, version, Unity Mod Manager version, loads after Finishing Business |
| `DmStartupCheck.cs` | At startup: Finishing Business missing, not loaded, older than tested, or Unfinished Business instead: the DM Mod stays off and says why at the main menu |
| `DmGuard.cs` | Keeps an error in one DM tool from stopping the others: full details once in the mod's log, repeats only counted, one message per tool for the DM |

## Screen and input
| File | What it does |
|---|---|
| `DmToolbar.cs` | Host toolbar (DM menu, Control, Fog, Pause; End / Skip turn in combat; Random encounters / Fight now on the campaign map) |
| `DmSpawnMenu.cs` | The DM menu window and its tabs; shared list rows, buttons and filters |
| `DmMonitor.cs` | Second monitor (toolbar, DM menu, log copy); hover fix for the second monitor |
| `DmLog.cs` | Copy of the combat log on the second monitor (game colors, hover details) |
| `DmOverlay.cs` | Top-of-screen messages |
| `DmTooltip.cs` | Hover text in the DM menu |
| `DmKeys.cs` | Typing in DM boxes doesn't fire game keys (runs before Finishing Business) |
| `DmStuckKeys.cs` | Releases a Shift, Ctrl or Alt the game wrongly thinks is held (Steam overlay) |
| `DmInput.cs` | Hotkeys and input handling; map clicks and drags held back while a DM tool is waiting for the map |
| `DmZoom.cs` | Extra zoom past the game's limit |
| `DmCamera.cs` | Camera follows the party when the DM has no active heroes |
| `DmPlayerMenu.cs` | Players' PC Menu (Rolls, Notes/Marks, Settings, clock) |
| `DmGrip.cs` | The big resize corner shared by the DM menu, PC Menu, combat log copy and toolbar |

## DM tools
| File | What it does |
|---|---|
| `DmPause.cs` | Pause / resume for everyone (runs before Finishing Business, so a paused game doesn't open its approval vote) |
| `DmClientLock.cs` | Limits players' keys while paused |
| `DmFog.cs` | DM-only see-through fog and unseen / hidden tags |
| `DmSpawn.cs` | Synced monster spawning (avoids a desync in Finishing Business's own spawning) |
| `DmSideline.cs` | Sideline / bring back absent players' heroes |
| `DmSpellTool.cs` | Cast any spell from an invisible caster |
| `DmCastAs.cs` | A chosen creature really casts the spell |
| `DmTraps.cs` | Dungeon Maker trap effects at a spot |
| `DmTeleport.cs` | Move characters or the party in formation |
| `DmControl.cs` | Take over monsters |
| `DmHide.cs` | Hide / unhide monsters with the game's stealth |
| `DmItems.cs` | Give / take items |
| `DmRolls.cs` | Rolls tab: checks, saves, "Against", favorites, dice roller |
| `DmTime.cs` | Time tab, skip to dawn / night; DM cue auto-pause and banners (`DmCues`) |
| `DmCombatLog.cs` | Combat log file, one timeline per playthrough, session lines |
| `DmTravel.cs` | Travel tab: encounter roll, Fight now, fight maps, custom monsters |
| `DmVote.cs` | Player votes: encounter window, trips, rests; skips Finishing Business's own vote for rests |
| `DmSurprise.cs` | DM picks who is surprised, or "no fight - make them wary"; stops wary/neutral monsters attacking outside combat |
| `DmTurns.cs` | End turn / Skip turn; the turn order list in the Control tab (move up / down, Skip next turn) |
| `DmWipe.cs` | Party wipe pauses instead of the defeat screen |
| `DmExits.cs` | Widens exits to at least 6 x 6 |
| `DmSaveNames.cs` | Fills the campaign name into fight-map save headers (`campaign-names.txt`) |
| `DmExport.cs` | Export monsters, spells and items to CSV |
| `DmNotes.cs` | Map notes and marks (DM and players): areas, campaign map, kept in a save variable |
| `DmLooks.cs` | Monster look tags (`[look: ...]`): scale, tint, effect, grid size; live looks on placed monsters |
| `DmLooksPanel.cs` | The Edit Spawn tab: adjust a placed monster, Save look as a new monster, edit saved monsters; the DM's saved-monster file (`Looks\<campaign>.txt`) |

## Player downloads (`package` folder)
| File | What it does |
|---|---|
| `build-package.ps1` | Builds the download, `SolastaDMMod-<version>.zip` (see [Building and installing](Dev-Building-and-Installing)) |
| `START HERE.txt` | The install guide inside the download |
| `CREDITS.txt` | Credits, inside the download (the DM Mod's own license is copied in from the repository's `LICENSE`) |

## Tests (`Tests` folder)
| File | What it does |
|---|---|
| `run.sh` | Runs the DM Mod's test programs without starting the game (Git Bash). The top of the file says which folders to set |
