# Developer: Game behavior notes

How Solasta (and Finishing Business) behave in areas the DM Mod touches. These are worth knowing before you change anything nearby.

## Saves and campaigns
- **Every save holds a complete copy of the campaign** (compressed, and passed along from save to save). Multiplayer always loads the copy inside the save, not the campaign file on disk. Campaign edits only reach an existing playthrough this way: raise the campaign's Version, load the save in single player, choose From Disk, save, then load that save in multiplayer.
- **Save headers only store the campaign name for Dungeon Maker locations.** Saves made on the game's own battle maps have no campaign name, which normally stops them loading in multiplayer. `DmSaveNames` fills the name in from a list it keeps.
- **Save headers are read in two parts:** attributes first (campaign, map, campaign name), then elements (character snapshots, playthrough ID). The playthrough ID isn't available yet during the first part.

## Resting
- In a location, the rest button only offers a **short** rest.
- A **long** rest comes from a Long Rest Bed or Campfire gadget (`FunctorStartLongRest`). Its rest window opens only on the PC of the player who used the bed.
- If the party rested too recently, the game offers to wait for a new day (`StartDeferredLongRest`).

## Exits
An exit triggers only when the **whole party** stands inside its area. Finishing Business widens Exit and Exit (Multiple) for parties larger than 4; the DM Mod widens those and Exit to Campaign Map to at least 6 x 6 squares. Party teleporters aren't widened.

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
- **Monster models use the shader `Custom/CharacterArmor`**, which has no `_Color`: a tint works through `_BaseColor` plus an `_EmissionColor` glow.
- **Grid size is read from the monster's definition** every time its size is refreshed (for example when it gets a condition), so a placed monster can't change size; only a new definition (a new custom monster) can.
- **Every copy of a monster shares one definition.** Changing a definition's stats changes every copy. Some stats are read again each time (attacks, armor class, challenge rating), others are set once when the monster appears (ability scores, hit points), which is why Edit Spawn replaces the copies on the map.
- **A custom monster added while playing** goes into the running campaign (`Session.UserCampaign.UserMonsters`, then `LoadUserMonster`); the save carries it. The game keeps a packed copy of the campaign after the first save, so that copy must be cleared for the next save to include the new monster.

## Finishing Business patches to know about
These were found in Unfinished Business; Finishing Business continues its code.
- **A Harmony prefix that returns false skips every prefix that runs after it.** Finishing Business has several such prefixes, so DM Mod prefixes on the same methods need `[HarmonyPriority(Priority.First)]`. At startup the DM Mod lists in `DmMod.log` every method where another mod's prefix runs before ours.
- `GameLocationSelectionManager.OnCommandJustActivated`: Finishing Business always replaces it (hero selection keys), and `ViewLocation.OnCommandJustActivated` in some cases.
- `CharacterActionAttack.ExecuteImpl`: replaced by Finishing Business.
- `UserCharacter.CreateMonsterDefinition`: replaced by Finishing Business. For an attack slot **not** listed as changed (`OverridenAttributes` "Attack1" to "Attack4"), it uses the base game's attack as is, so a changed to-hit or damage needs that attack marked as changed.

## Mouse and camera
- `View.HandleInputs` reads the mouse every frame. A left-button drag goes to the camera first (`View.OnDragMainPointer` → camera mode), then to the cursor. On the campaign map the camera pans on a left-button drag. Holding back a drag in the cursor alone doesn't stop the campaign map panning.
- Camera keys (W, A, S, D, rotate, zoom) are read through `InputManager.IsCommandActive` every frame, on maps and the campaign map alike.

## Unity GUI on a second monitor
Unity tracks the mouse position in the pixels of whichever monitor the mouse is on. As a result, GUI drawn on monitor 2 showed hover highlights whenever the mouse was over the same spot on monitor 1. The DM Mod turns hover off on monitor 2 while the mouse isn't there.
