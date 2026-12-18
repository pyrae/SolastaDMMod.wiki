# Solasta DM Mod

A Unity Mod Manager mod for *Solasta: Crown of the Magister* that lets one person run a multiplayer game as a live Dungeon Master (DM). The DM can pause the game, spawn monsters and change how they look and fight, cast spells, give items, roll checks for the heroes, move time forward, run travel encounters, put notes and colored marks on the map, and more. Every DM action stays in sync on every player's PC. With a second monitor, the DM's tools move off the game screen entirely, leaving it clear for the map and the action.

> [!NOTE]
> I made the DM Mod, and this wiki, with a lot of help from AI. When editing the wiki, I left in more of the AI's explanations than I took out, since I'd rather a page say too much than too little. If anything seems off, in the mod or in these pages, please let me know: [open an issue](https://github.com/pyrae/SolastaDMMod/issues/new/choose) or post in [Discussions](https://github.com/pyrae/SolastaDMMod/discussions).

> [!NOTE]
> **Version 0.30 is ready but not released yet.** It needs a Finishing Business release with a fix we sent them ([pull request 226](https://github.com/SolastaFinishingBusiness/SolastaFinishingBusiness/pull/226)), so that Finishing Business loads with the latest Unity Mod Manager. If they accept it, we'll release 0.30 here.

## Pick your section

| I am... | Start here |
|---|---|
| **A player** joining a DM's game | [Player: Getting started](Player-Getting-Started) |
| **A DM** who wants to run games with the mod | [DM: Getting started](DM-Getting-Started) |
| **A developer** working on the mod's code | [Developer: Overview](Dev-Overview) |

## Summary of features

### DM
- **Practice mode:** in single player most DM tools work on your PC alone (a few work only in multiplayer; see [DM: Practice mode](DM-Practice-Mode)), so you can learn them, or get your players' heroes ready, without anyone joining.
- **Second monitor:** you can move the DM toolbar, the DM menu and a copy of the combat log onto the second one. Your game screen stays clear for the map and the action, and the game's own combat log is hidden on your PC since its copy is on the second screen.
- **Spawn mobs:** bring in any monster, mid-fight or as an ambush, in plain sight or sneaking.
- **Edit Spawn:** change a monster's size, color and effects, or save it as a new monster with your own stats.
- **Party:** sideline heroes whose players are away, and your own DM placeholder.
- **Cast spell:** cast any spell with no visible caster, or have any creature cast it.
- **Traps:** set off a trap effect anywhere.
- **Teleport:** move characters or the whole party, on the map or to another map.
- **Control:** play monsters yourself, and make them hostile, neutral, wary or party companions.
- **Items:** give and take items and coins.
- **Rolls:** roll checks and saves for the heroes, in secret or openly, or send them to players.
- **Time:** move the clock forward.
- **Notes/Marks:** put notes and colored marks on the map, for you or for the players.
- **Travel:** run road encounters on the campaign map, with the players voting.
- **Pause:** stop the game for everyone while you narrate what happens or the scene.
- **Fog view:** see through the fog of war on your screen only, or reset the fog so the whole map is unexplored again for everyone.
- **Surprise choice:** when monsters spot the party, decide who is surprised, let the game decide, or stop the fight before it starts.
- **DM cues:** hidden spots in your campaign that pause the game when the party reaches them.
- **Combat log file:** a running record of the adventure, saved as a text file on your PC.

### PC (players)
- **Rolls** (PC Menu): roll when the DM asks for a check or saving throw, plus a dice roller for any dice.
- **Notes/Marks** (PC Menu): put your own notes (just for you, or for all players) and colored marks on the map.
- **Game clock** (PC Menu): see the time in the game world.
- **Voting:** vote on where to travel, how to handle road encounters, and when to rest; the DM makes the final call.

## Some Special Rules...
- **The host is the DM.** Whoever hosts the multiplayer room is the DM for that session. Only the DM can save. If the DM leaves, everyone goes back to the main menu.
- **The DM sidelines a placeholder character.** The game makes the DM bring at least one character into the game. It's only a placeholder for the DM, so the DM sidelines it (takes it out of play) in the DM menu's **Party** tab. See [DM: Getting started](DM-Getting-Started).
- **Everyone needs the mod.** The DM and every player need the same versions of the DM Mod and the Finishing Business mod, plus Solasta (all DLCs recommended) and the latest Unity Mod Manager (see Requirements below). Finishing Business gives every player the DM's settings when they join. See [Player: Getting started](Player-Getting-Started).
- **Full DM tools in multiplayer; practice mode in single player.** In single player most DM tools work on your PC alone; a few work only in multiplayer. See [DM: Practice mode](DM-Practice-Mode).
- Has not been tested with other mods. Not compatible with mods that install their own winhttp.dll.

## Requirements

- *Solasta: Crown of the Magister*
- **Solasta's DLCs (recommended):** Primal Calling, Lost Valley, Palace of Ice and Inner Strength. The *Lightbringers Edition* on Steam bundles the game with all of them. The DM Mod has only been tested with every DLC installed. From the game's code, we think players don't need any DLC, because in multiplayer the game shares the host's (DM's) DLCs with everyone. We haven't been able to test this. If you play with some DLCs missing, please tell us how it went in Discussions or Issues.
- **Unity Mod Manager**, the latest version: [download](https://www.nexusmods.com/site/mods/21)
- **Finishing Business**, the latest release: [download](https://github.com/SolastaFinishingBusiness/SolastaFinishingBusiness/releases)

The DM Mod's download holds only the DM Mod. If Finishing Business is missing or too old, the DM Mod says so at the main menu and stays off.

## Problems or questions

Found a bug, or have an idea for a new feature? [Tell us on GitHub](https://github.com/pyrae/SolastaDMMod/issues/new/choose) and pick **Bug report** or **Feature request**. Each form asks for the details we need, and the bug report also asks for the log files that help fix it (you need a free GitHub account). Questions, and ideas you'd like to talk over first, go to [Discussions](https://github.com/pyrae/SolastaDMMod/discussions).

## Credits

The DM Mod runs with, but doesn't include:
- **Finishing Business** from [its GitHub](https://github.com/SolastaFinishingBusiness/SolastaFinishingBusiness) (MIT License), which continues Unfinished Business: a fork of [EnderWiggin's](https://github.com/EnderWiggin/SolastaUnfinishedBusiness), a fork of [jayleew's](https://github.com/jayleew/SolastaUnfinishedBusiness), which is a fork of [VenomousBanshee's original](https://github.com/VenomousBanshee/SolastaUnfinishedBusiness). All credit for Finishing Business and Unfinished Business goes to their authors and contributors.
- **Unity Mod Manager** by [newman55](https://www.nexusmods.com/site/mods/21) (MIT License).

The DM Mod is not affiliated with or endorsed by the authors of Finishing Business, Unfinished Business or Unity Mod Manager, or by Tactical Adventures.

## Support the mod

The DM Mod is free. If you'd like to support it, please leave a tip on [Ko-fi](https://ko-fi.com/pyrae).
