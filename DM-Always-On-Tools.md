# DM: Always-on tools

These work by themselves or from the toolbar; you don't need the DM menu.

## Pause
Whatever is happening finishes, then nobody can act until you unpause. Players can still open their menu, inventory, map and journal, and move the camera.

Pause works in multiplayer only. In [[practice mode|DM-Practice-Mode]] (single player) the button shows a note instead.

## Fog view
The black fog of war becomes see-through **on your screen only**, so you can see where everything is. Monsters the party can't see are labeled **unseen** or **hidden**. Set how see-through it is in Settings.

## Extra zoom
Keep scrolling out past the game's normal limit to see more of the map. A small banner shows how far out you are.

## Camera follows the party
Since your placeholder character is sidelined, the camera follows the players' party. Press W, A, S or D to move it yourself.

## Surprise
When monsters spot the party and a fight is about to start, the game pauses and asks you:
- **Nobody surprised**, **Party surprised** or **Monsters surprised**: the fight starts right away.
- **Let the game decide**: the game's own stealth and perception rules choose (unpausing does the same).
- **No fight - make them wary**: no fight starts. The monsters become wary: they won't attack, but if the party attacks them, their group fights back. Use it when monsters you placed with "no fight yet" spot the party and you want a conversation instead of a battle.

## End or skip a turn
In combat, use **End turn** or **Skip turn** on the toolbar. The Control tab can also skip a character's next turn or change the turn order.

## Party wipe
If the whole party goes down, the game pauses instead of showing "game over", and you decide what happens. Multiplayer only; in practice mode the game's own "game over" rules apply.

## DM cues
A DM cue is a hidden spot you place in your campaign with the Dungeon Maker. When the party walks onto one, the game pauses for everyone so you can describe what happens.
- **You** see the cue's name, for example "PAUSED - Campfires - DM".
- **Players** see "Somethings Up... - DM" (you can change the first part in Settings).

In practice mode (single player), cues don't pause the game.

How to set them up: [[Building campaigns for the mod|DM-Building-Campaigns]].

## The combat log file
Your PC saves a running record of the adventure as a text file, so you can look back at what happened:
- **Where:** in the game folder, `Mods\SolastaDMMod\Logs\`, one file per adventure (playthrough).
- **What:** every combat log line and every lore text shown, each stamped with the game's date and time.
- **Session lines:** each time you start the game, the file notes the real-world date and time, so you can see how long a campaign took. It also notes when you quit (not after a crash).
- **Loading an older save** removes everything after that point, so the file always tells one story.

## Bigger exits
To leave an area, the whole party has to stand in the exit zone. The DM Mod makes the exits you place in the Dungeon Maker (Exit, Exit (Multiple) and Exit to Campaign Map) at least 6 x 6 squares so everyone fits.

## Troubleshooting log
If something goes wrong, the mod writes details to `Mods\SolastaDMMod\Logs\DmMod.log`. Before reporting a bug, try the checks in [If something goes wrong](Player-Getting-Started#if-something-goes-wrong); then send this file along with your bug report.
