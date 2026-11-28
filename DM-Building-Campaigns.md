# DM: Building campaigns for the mod

Tips for building a campaign in Solasta's Dungeon Maker that works well with the DM Mod.

## Setting up DM cues
A DM cue pauses the game when the party reaches a spot, so you can step in and describe what's going on.
1. Place a **Lore Area** (Activated Lore and Virtual Lore work too).
2. End its text with ` - **DM**`, for example `Rubble - **DM**`. That ending is what makes it a cue.
3. Set the lore format to **Top Header**.
4. **Put it where the party will actually walk.** A long strip they'll cross when the thing comes into view works well, or a square every character has to pass. For something that happens near an object, one square right in front of it is enough.

## Resting
- The rest button only gives a **short** rest.
- For a **long** rest the party needs a **Long Rest Bed** or a **Campfire**. Place one wherever the party should be able to long-rest. (As DM you can also start a long rest from the Rest votes panel at any time.)

## Exits
- To leave an area, the whole party must stand in the exit zone. The DM Mod makes exit zones bigger automatically.
- Put an **Exit to Campaign Map** right where its road or path ends, with the path running up to it.

## Shopkeepers who talk
A shopkeeper can't have a conversation, and a conversation can't open a shop. If you want both, put a second character next to the shopkeeper to do the talking.

## Monster and NPC attacks
Leaving an attack slot empty doesn't mean "no attack": the game fills it in with that creature's default attacks when the campaign loads. Fill in every slot yourself.

## Custom monsters and spells
A custom monster keeps the spells of the creature you based it on. Check those before using a spellcaster against a low-level party.

## Changing a campaign mid-adventure
Every save keeps its own copy of the campaign, and multiplayer games always use the copy inside the save. So when you change your campaign after people have started playing, do this to bring the changes into their adventure:
1. In the Dungeon Maker, raise the campaign's **Version** number.
2. Load the save in **single player** and choose **From Disk** when asked.
3. Save straight away.
4. Load that new save in multiplayer.
