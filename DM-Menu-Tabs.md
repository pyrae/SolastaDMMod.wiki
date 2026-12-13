# DM: DM menu tabs

The DM menu is your toolbox for running the game live. Open it with the **DM menu** button on the toolbar or **Ctrl+Shift+U**. Everything you do here happens on every player's screen at the same moment, and nothing tells the players that it was you.

Most lists have a search box and filters; **Reset** clears them. Drag the big corner at the bottom right to resize the menu.

The tabs, in order: **Spawn mobs, Edit Spawn, Party, Cast spell, Traps, Teleport, Control, Items, Rolls, Time, Notes/Marks, Travel, Settings**. On the campaign map only **Notes/Marks** and **Travel** work.

---

## Spawn mobs: bring in monsters
Pick any monster in the game (or any custom monster from your campaign, including the ones you saved in **Edit Spawn**), choose how many, and click where they appear. Hover over a monster in the list to see its stats; monsters with a changed look are tagged **look**, and monsters you made in Edit Spawn are tagged **saved in Edit Spawn**.
- **Place all on map** puts the group around one spot; **Place one at a time** lets you click a spot for each monster.
- **How the fight starts:** a normal start, **party surprised**, **monsters surprised**, or **no fight yet**. With no fight yet, the monsters just stand there until someone notices them, and you can also have them appear **hidden (sneaking)**.

**Finding a monster:** type part of its name in **Search**, or narrow the list with the filters:
- **Challenge:** its challenge rating.
- **Type:** beast, humanoid, undead and so on.
- **List:** **Monsters** and **NPCs** are the creatures the Dungeon Maker offers; **Story & summons** are the game's other creatures (story characters, summoned creatures).
- **Faction:** **Hostile monsters**, **Neutral monsters**, **Party**, or **Other (story factions)**.

The line under the filters shows how many monsters match. **Reset** puts every filter back to **All** and clears the search. The Travel tab's monster list uses the same search and filters.

**Use it to:** add reinforcements in the middle of a fight, stage an ambush, have guards arrive when the party makes too much noise, or plant a sneaking creature the heroes have to spot.

## Edit Spawn: change a monster's look and stats
**Adjust a monster on the map.** Click **Pick on the map...** and click a monster (or **Use the last placed**). Then change how it looks, and every player sees the change right away:
- **Size:** make the model bigger or smaller (0.2x to 3x). **1x** puts it back.
- **Color:** tint it with one of 15 colors, or **None**. **Strength** sets how strongly the color shows.
- **Effect:** keep **Its own**, take it away (**None**), or borrow one: frost, fire, air, earth, fey, ghost, spectral, light or plant.
- **Back to its normal look** undoes all of it.

These look changes are only for show: they don't change the rules, and the monster still takes up the same squares. The changed look is kept in the save.

**Save it as a new monster.** Below the look, type a **name** and change its **hit points, armor class, challenge rating, ability scores**, and each attack's **to-hit** and **damage** (for example `1d6+3`). You can also pick a **grid size** (Tiny, Small, Medium = 1 square; Large 2x2; Huge 3x3; Gargantuan 4x4). Click **Save look as "..."**: the new monster is added to your campaign on every PC, and the monster you adjusted is swapped for it in the same spot (during a fight it isn't swapped; place the new one from Spawn mobs). From then on you can place it from **Spawn mobs**.

**Fix a saved monster.** The tab lists the monsters you saved, each with an **Edit** button; this works even when none is on the map. Change its look or stats and click **Save changes**: it keeps the same name, and every copy on the current map is replaced with the fixed one in the same spot (hidden ones stay hidden, wary ones stay wary). Copies come back at full health. During a fight, copies already on the map keep the old version; new ones get the fix. A saved monster's grid size can't change; save it as a new monster for that.

Saved monsters live in your campaign inside every save, so players get them automatically. Your PC also keeps a copy in `Mods\SolastaDMMod\Looks\`, so they come back even after you update the campaign from the Dungeon Maker.

**Use it to:** make a giant rat king, a blue-tinted ice kobold, a ghostly wolf, or quickly fix a monster whose attack hits too hard. (You can also set looks in the Dungeon Maker itself: see [[Building campaigns for the mod|DM-Building-Campaigns]].)

## Party: sideline heroes
"Sidelining" takes a hero out of play without deleting them. They disappear from the map, skip fights, can't be hurt and earn no experience, until you bring them back: **Return where they were** puts them back where they left, and **Return and place...** lets you click where they reappear. Sidelining works outside combat only.

**Use it to:** park your own DM placeholder hero at the start of every session, or set aside the hero of a player who couldn't make it tonight.

## Cast spell: magic from nowhere, or from anyone
- **Cast any spell** on anyone, with no visible caster. You choose the spell level, the save DC, and whether attack spells hit automatically or roll against each target's armor. Multi-dart spells like Magic Missile let you click each dart.
- **Cast as:** pick any creature on the map, and it really casts the spell, with its animation, spell clouds and concentration, at no cost to the creature.

**Finding a spell:** type part of its name in **Search**, or narrow the list with the filters:
- **Class:** spells on that class's list.
- **Level:** cantrip or level 1 to 9.
- **School:** evocation, necromancy and so on.
- **Save:** the ability the target saves with, or **None**.
- **Target:** **Area** or **Single**.
- **Caster:** **Works without a caster**, or **Needs a caster** (these only work with **Cast as**).

Some spells have copies with the same name (versions from Unfinished Business, invocations or items). They're hidden unless you click **Show variants**. **Reset** puts every filter back to **All**, hides the variants again and clears the search.

**Use it to:** heal a dying hero, raise the dead, curse someone who reads the wrong scroll, let a villain cast a spell it doesn't normally have, or have a stone statue breathe fire.

## Traps: spring a trap anywhere
Set off one of the Dungeon Maker's trap effects at a spot you click: Fire Burst, Lightning, Spikes, Collapsing Roof, Poison Cloud, Death Glyph or Disturbing Runes. You can adjust the save DC and the damage dice, then pick who gets hit (or nobody, for just the effect).

**Use it to:** make that suspicious chest or rune on the floor actually do something, without building the trap in the Dungeon Maker first.

## Teleport: move characters
- **Within this map:** pick characters (heroes or monsters) or the whole party, then click where they land, in formation. Works in combat too, with a Misty Step effect.
- **To another map:** send the whole party to any map in your campaign, at any entrance, just like walking through an exit.

**Use it to:** drop the party through a trapdoor, rescue someone from a dead end, move a monster into position, or skip ahead to where the story continues.

## Control: play the monsters yourself, and change whose side they're on
Click monsters to take control of them. Their computer brain stops, and you play them: in combat you get their action bar on their turn; outside combat you move them with **Move ticked monsters**. Players see nothing different.

When you **release** a monster, you decide what it becomes:
- **Hostile:** it fights the party.
- **Neutral:** it won't start a fight, and the party can't attack it.
- **Wary:** it won't start a fight, but if the party attacks, its group turns hostile and fights back.
- **Join party:** it becomes a **companion** played by a player you choose: a pet, a charmed beast, a hired guard, a tamed wolf, a friendly goblin guide. You can remove it from the party later (and take it back yourself if you like).

Hostile, Neutral and Wary apply to the monster's whole group; Join party applies only to that one monster.

The tab also lists the **monsters in the party** (and who plays each), the **neutral groups** on the map (with buttons to make them hostile or wary), and in combat the **turn order**: the arrows move a character up or down in the order for the rest of the fight, and **Skip next turn** skips that character's next turn. **Hide / unhide monsters** switches monsters in or out of sneaking.

**Use it to:** run a villain's tactics yourself, have a monster surrender or bargain, turn a peaceful village hostile when the party steals, or give the ranger an animal companion.

## Items: hand out and take away
- **Give:** any item, identified or not, into a hero's pack or onto the ground.
- **Take:** remove an item from a hero: destroy it, drop it at their feet or anywhere you click, or move it to another hero.
- **Coins:** add or remove coins from the party's purse.

Silent for the players: you narrate what happened.

**Finding an item:** type part of its name in **Search**, or narrow the list with the filters:
- **Category:** **Weapon**, **Armor**, **Ammunition**, **Magic device / potion / scroll**, **Tool** and so on.
- **Rarity:** **Mundane**, **Common**, **Uncommon**, **Rare**, **Very rare** or **Legendary**.
- **Magic:** **Magical** or **Not magical**.
- **List:** starts on **Dungeon Maker + campaign** (the items the Dungeon Maker offers, plus your campaign's own items). **Campaign items only** shows just your campaign's items; **Everything** shows every item in the game.

**Reset** puts the filters back (**List** back to **Dungeon Maker + campaign**) and clears the search.

**Use it to:** reward clever play, let a thief steal something, have a cursed item vanish, or pay the party for a job.

## Rolls: ask for checks and saves
Roll ability checks, skill checks, tool checks and saving throws for the heroes, with the game's own rules, bonuses and dice. Roll them yourself or send them to the players, in secret or openly; keep up to 5 favorites with each save; and roll any dice. Step by step: [[Rolls|DM-Rolls]].

**Use it to:** call for a secret Perception check, have everyone save against a sudden gas, or ask the rogue to roll Thieves' Tools.

## Time: move the clock
Advance time by days, hours and minutes, or **Skip to dawn** / **Skip to night**. Spells and conditions run out, lighting changes and players see the new time in their PC Menu. (Not during a fight.)

**Use it to:** let the party rest, wait for nightfall before the break-in, or skip a long journey.

## Notes/Marks: notes and marks on the map
**Notes** are numbered boxes on the map that open to show text.
- Type the note, choose **DM only** or **Players**, click **Place note**, then click a square, or click and drag to cover an area.
- Click a note's number box to show or hide its text; the area it covers is shaded while the text is open. Yellow boxes are DM only, blue ones are shared with the players, green ones belong to players.
- The list shows the notes in the current place, with **Show text**, **Edit** and **Delete**. You see every note, including the players' own.

**Marks** are colored rectangles that everyone sees, to point something out to the party.
- Pick a color (red, orange, yellow, green, blue or purple), click **Draw mark** and drag a rectangle (a click marks one square).
- Click the **X** in a mark's top-right corner to delete it, or use **Delete** in the list. You can delete any mark; players can only delete their own.

Both work on maps, on the open map view (M) and on the campaign map, and are kept in the save. **Notes on screen** and **Marks on screen** hide them on your screen only. Players have the same tab in their [[PC Menu|Player-PC-Menu]].

**Use it to:** keep the rules for a trap where it matters, mark where the secret door is, show the party which way the tracks lead, or circle the area a spell will hit.

## Travel: road encounters
On the campaign map: turn random encounters on or off, start a fight whenever you like, choose the monsters and the battle map, and decide who's surprised. See [[Travel and voting|DM-Travel-and-Voting]].

**Use it to:** decide when the road gets dangerous, and make each encounter fit the story.

## Settings
- How messages look on your screen (size and transparency).
- How see-through the fog is in Fog view (0 = fully clear).
- **Reset fog...:** makes the whole current map unexplored again for everyone (click twice to confirm). Handy when the party comes back to a place that has changed.
- **Second monitor:** tick it, pick which monitor to use, then click **Turn on**. Do this once per game session; it stays on until you quit the game. The DM toolbar, the DM menu and a copy of the combat log then show on that monitor.
- The banner text players see when a DM cue goes off (default "Somethings Up...").
- **Export lists:** save lists of every monster, spell and item to spreadsheet (CSV) files in the mod's `Export` folder, handy for planning.
