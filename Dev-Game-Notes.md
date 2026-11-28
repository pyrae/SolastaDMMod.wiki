# Developer: Game behavior notes

How Solasta (and Unfinished Business) behave in areas the DM Mod touches. These are worth knowing before you change anything nearby.

## Saves and campaigns
- **Every save holds a complete copy of the campaign** (compressed, and passed along from save to save). Multiplayer always loads the copy inside the save, not the campaign file on disk. Campaign edits only reach an existing playthrough this way: raise the campaign's Version, load the save in single player, choose From Disk, save, then load that save in multiplayer.
- **Save headers only store the campaign name for Dungeon Maker locations.** Saves made on the game's own battle maps have no campaign name, which normally stops them loading in multiplayer. `DmSaveNames` fills the name in from a list it keeps.
- **Save headers are read in two parts:** attributes first (campaign, map, campaign name), then elements (character snapshots, playthrough ID). The playthrough ID isn't available yet during the first part.

## Resting
- In a location, the rest button only offers a **short** rest.
- A **long** rest comes from a Long Rest Bed or Campfire gadget (`FunctorStartLongRest`). Its rest window opens only on the PC of the player who used the bed.
- If the party rested too recently, the game offers to wait for a new day (`StartDeferredLongRest`).

## Exits
An exit triggers only when the **whole party** stands inside its area. Unfinished Business widens Exit and Exit (Multiple) for parties larger than 4; the DM Mod widens those and Exit to Campaign Map to at least 6 x 6 squares. Party teleporters aren't widened.

## Lore and the combat log
- All lore text (Lore Area, Activated Lore, Virtual Lore) passes through `FunctorDisplayLore.Execute`. Showing lore adds no combat log line on its own.
- Every combat log line passes through `GameRecordTable.AddEntry`.

## Time
- `GameTime.UpdateTime(seconds)` advances the clock and fires the second, round, hour and day ticks. The game's own skip-time step uses it too.
- The clock doesn't move while `GameTime` is paused, and pausing it only affects the local PC.

## Monsters and NPCs
- **Empty attack slots get filled** on load from the creature look's default attack list. Set every slot deliberately.
- **Custom monsters keep the base look's spells:** the spell list and caster level come from the creature they're based on.
- **Each Dungeon Maker custom monster gets its own copy of its look data**, built on every PC when the campaign loads. Changing one custom monster's look doesn't affect the base creature or other monsters.

## Unity GUI on a second monitor
Unity tracks the mouse position in the pixels of whichever monitor the mouse is on. As a result, GUI drawn on monitor 2 showed hover highlights whenever the mouse was over the same spot on monitor 1. The DM Mod turns hover off on monitor 2 while the mouse isn't there.
