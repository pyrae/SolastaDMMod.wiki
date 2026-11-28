# Developer: Game behavior notes

Things we learned about Solasta (and Unfinished Business) while building the mod. Check here and in the decompiled game code before guessing.

## Saves and campaigns
- **Every save holds its own full copy of the campaign** (gzip, passed from save to save). Multiplayer always loads the save's copy. Campaign edits reach an existing playthrough only through: raise the campaign Version, load the save in single player, choose From Disk, save, then load in multiplayer.
- Save headers store the campaign name only when the location is a Dungeon Maker location. Saves on the game's own fight maps have no name, so they wouldn't load in multiplayer; `DmSaveNames` fills it in.
- The save header is read in two parts: attributes (campaign, map, name) and then elements (character snapshots, playthrough ID). Hook the elements part; the playthrough ID is still empty in the attributes part.

## Resting
- In a location, the rest button gives a **short** rest only. A **long** rest comes only from a Long Rest Bed or Campfire gadget (`FunctorStartLongRest`), and its window opens only on the PC of the player who used it.
- Too soon, and the game offers "wait for a new day" (`StartDeferredLongRest`).

## Exits
An exit fires only when the **whole party** stands in the trigger area. UB widens Exit and Exit (Multiple) for parties over 4; the DM Mod widens those and Exit to Campaign Map to at least 6 x 6. Party teleporters aren't widened.

## Lore and the combat log
- Every Lore Area / Activated Lore / Virtual Lore text goes through `FunctorDisplayLore.Execute`, which adds no game log line.
- Every combat log line goes through `GameRecordTable.AddEntry`.

## Time
- `GameTime.UpdateTime(seconds)` fires the second, round, hour and day ticks; the game's own skip-time step does the same.
- `GameTime` doesn't move while paused, and pausing is local to each PC.

## Monsters and NPCs
- A blank attack slot gets filled on load from the look's own attack list.
- A custom monster keeps the look's spell list and caster level.
- Each Dungeon Maker custom monster gets its **own copy** of the look data, built on every PC at campaign load, so changing a custom monster's look doesn't change the base monster.

## Mouse and the second monitor
Unity's absolute mouse position is always the real mouse in the pixels of whichever monitor it's on, so Unity GUI on monitor 2 drew "hovered" when the mouse was over the same spot on monitor 1. The fix turns hover off while the mouse isn't on monitor 2.
