# DM: Building campaigns for the mod

Tips for building a campaign in Solasta's Dungeon Maker that works well with the DM Mod.

## Other campaigns and maps
The DM Mod works as a layer on top of the game rather than changing the campaign, so most campaigns should work with it, though we've only tested it with Solasta's main campaign, Crown of the Magister, and our own Dungeon Maker campaigns. As a rule, if a campaign can be played in multiplayer, the DM tools should work in it. That includes Solasta's other official campaigns and Dungeon Maker campaigns.

These tools work only in Dungeon Maker campaigns, not in Solasta's official campaigns:
- **Teleport** to another map
- **Edit Spawn**: saving a monster as a new monster
- **DM cues**, which you set up in the Dungeon Maker (see below)

## Setting up DM cues
A DM cue pauses the game when the party reaches a spot, so you can step in and describe what's going on.
1. Place a **Lore Area** (Activated Lore and Virtual Lore work too).
2. End its text with ` - **DM**`, for example `Rubble - **DM**`. That ending is what makes it a cue.
3. Set the lore format to **Top Header**.
4. **Put it where the party will actually walk.** A long strip they'll cross when the thing comes into view works well, or a square every character has to pass. For something that happens near an object, one square right in front of it is enough.

## Exits
- To leave an area, the whole party must stand in the exit zone. The DM Mod makes exit zones bigger automatically.
- Put an **Exit to Campaign Map** right where its road or path ends, with the path running up to it.

## Shopkeepers who talk
A shopkeeper can't have a conversation, and a conversation can't open a shop. If you want both, put a second character next to the shopkeeper to do the talking.

## Monster and NPC attacks
Leaving an attack slot empty doesn't mean "no attack": the game fills it in with that creature's default attacks when the campaign loads. Fill in every slot yourself.

## Custom monsters and spells
A custom monster keeps the spells of the creature you based it on. Check those before using a spellcaster against a low-level party.

## Changing how a custom monster looks
Add a **look tag** anywhere in a custom monster's description, and every copy of that monster looks different in the game:

`[look: scale 0.5, tint light blue 60%, effect frost]`

| Part | What it does |
|---|---|
| `scale N` | Model size times N, for example `scale 0.5` (half size) or `scale 2`. Only for show: the monster still takes up its normal squares. |
| `tint COLOR NN%` | Recolors the monster. Colors: red, orange, yellow, yellow green, green, cyan, light blue, blue, indigo, purple, magenta, pink, white, gray, black, brown. The percentage is how strongly the color shows (leave it out for 60%). |
| `effect NAME` | Gives it an effect borrowed from another creature: frost, fire, air, earth, fey, ghost, spectral, light or plant. `effect none` takes away the monster's own effect. |
| `grid SIZE` | Changes how many squares it takes up: Tiny, Small, Medium (1 square), Large (2x2), Huge (3x3), Gargantuan (4x4). Unlike the others, this one changes the rules. |

Separate the parts with commas; use only the ones you need. Players never see the tag: it's removed from the description in the game (the Dungeon Maker still shows it).

The easiest way to find a look you like is the DM menu's **Edit Spawn** tab: try it on a monster in a game, and the tab shows the matching tag (**Look tag:** ...) that you can copy into the Dungeon Maker. See [[DM menu tabs|DM-Menu-Tabs]].

## Making a change to the Campaign mid-adventure
Every save keeps its own copy of the campaign, and multiplayer games always use the copy inside the save. That covers everything in the campaign file: maps, custom monsters (and their look tags), items, characters, loot. So when you change your campaign after people have started playing, do this to bring the changes into their adventure:
1. In the Dungeon Maker, raise the campaign's **Version** number.
2. Load the save in **single player** and choose **From Disk** when asked. (The game only offers this in single player.)
3. Save straight away.
4. Load that new save in multiplayer.

Monsters you saved in the DM menu's **Edit Spawn** tab aren't in the campaign file, but your PC puts them back in automatically when the campaign loads. Map notes and marks are kept in the save, so they carry on too.

Updating the **DM Mod itself** is different and doesn't need any of this: see [[DM: Getting started|DM-Getting-Started]].
