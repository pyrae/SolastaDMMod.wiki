# DM: Always-on tools

These work without opening the DM menu.

## Pause
The current action finishes, then nobody acts until you unpause. Players' clicks are dropped, and their keys are limited to Esc, I, M, J and the camera keys.

## Fog view (your screen only)
Black fog becomes see-through (strength in Settings, 0 = clear), and monsters the party can't see get **unseen** / **hidden** tags. Players' screens don't change.

## Zoom
Past the game's highest zoom, the mouse wheel keeps lifting the camera (x1.15 per notch). A banner shows the factor and height.

## Camera fix
If you have no active heroes on the map, the camera follows the party until you press WASD.

## Surprise
When monsters start a fight, everything pauses and you choose who is surprised, or let the game decide.

## Turns (combat)
**End turn** and **Skip turn** on the toolbar's second row.

## Party wipe
Instead of the defeat screen, the game pauses on the map and you decide what happens.

## DM cues pause the game
A Lore Area whose text ends in ` - **DM**` is a DM cue. When the party walks onto one, every PC pauses. **Your** banner names the cue (for example `Campfires - **DM**`); players see `Somethings Up... - **DM**` (editable in Settings). See [[Building campaigns for the mod|DM-Building-Campaigns]].

## Combat log file
Only the DM's PC writes it: `Mods\SolastaDMMod\Logs\CombatLog_<campaign>_<playthrough>.txt`.
- One file per playthrough, kept across game sessions.
- Every line is stamped with the game time. Lore shown (including DM cues) is logged; save and load lines aren't.
- **One timeline:** if you load an earlier save, every line after that point is removed.
- A `===== Session started ... =====` line, with the real date, starts each game launch, and a `Session ended` line is written when Solasta quits (no line after a crash).

## Bigger exits
Exit, Exit (Multiple) and Exit to Campaign Map areas are widened to at least 6 x 6 squares, since an exit only fires when the whole party stands in it.

## Debug log
`Mods\SolastaDMMod\Logs\DmMod.log` keeps the mod's own log across game sessions. It moves to `DmMod.old.log` past 2 MB.
