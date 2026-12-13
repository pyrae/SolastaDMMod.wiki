# DM: Sharing the mod with your players

Every player needs **exactly the same versions** of the DM Mod and Unfinished Business as you, and the same Unfinished Business settings. The mod comes as two ready-made downloads, and each holds everything a player needs except the game itself:

| Download | What's in it |
|---|---|
| `SolastaDMMod-<version>-Setup.zip` | **Recommended.** A Windows Setup wizard that installs Unity Mod Manager, Unfinished Business, the DM Mod and its default Unfinished Business settings. |
| `SolastaDMMod-<version>-Manual-Install.zip` | The same parts as loose files, with a step-by-step guide (`MANUAL INSTALL.txt`) for players who'd rather use Manual Install. |

Each player needs only **one** of the two. `<version>` is the DM Mod's version number, for example `0.25.2`.

## Get the downloads

The downloads are on the DM Mod's [Releases page](https://github.com/pyrae/SolastaDMMod/releases):
1. Open the newest release. Its notes list the checksum of each download.
2. Under **Assets**, download the zip you want: **Setup** (recommended) or **Manual-Install**.

A release marked **Pre-release** is a test build.

## Point your players to the release

Send your players the link to the release you're using, and tell them:
1. Which download to use: the **Setup** zip, unless they'd rather use Manual Install.
2. To follow [[Player: Getting started|Player-Getting-Started]].

Everyone must use the **same release as you**, not just whichever is newest. If a newer release comes out partway through a campaign, update together (see below).

Windows will warn them about Setup ("Windows protected your PC") because it isn't digitally signed. That's expected: they click **More info**, then **Run anyway**. The player page explains it.

## Players who already use Unfinished Business

Players don't need to remove anything first:
- **With Setup:** if they have a different version of Unfinished Business, Setup offers to replace it and keeps the old one in a `Mods-backups` folder. If their Unfinished Business settings differ from the default settings that come with the mod, Setup asks whether to use the defaults. Their own settings are kept as a backup either way.
- **With Manual Install:** step 5 of `MANUAL INSTALL.txt` shows them how to load the default settings in the game.

## Changing the Unfinished Business settings

The DM Mod comes with default Unfinished Business settings that we've tested with it, and Setup gives every player those same settings. You can change them, but your changes may not have been tested with the DM Mod. If you run into a problem, say in your bug report that you changed them.

If you change them, every player needs your new settings:
1. **Change and export them:** start Solasta, press **Ctrl+F10** and open **Unfinished Business**. Make your changes. Then open its **Multiplayer** section, type a name in the box next to **Export** (it starts with your user name), and click **Export**.
2. **Send the file:** click **Open exported settings folder**. Your settings are the `.xml` file with the name you typed (the folder is `Mods\SolastaUnfinishedBusiness\Settings` in your game folder). Send it to each player.
3. **Players load it:** each player clicks **Open exported settings folder** on their own PC and puts your file there, clicks **Refresh**, clicks your file under **Load an exported setting**, and then restarts the game.
4. **When players run Setup again** (for example for an update), it asks "Use the DM's Unfinished Business settings?" That question means the default settings that come with the mod. Tell them to answer **No** to keep yours.

## Check everyone is ready

Before the first session, ask each player to start Solasta, press **Ctrl+F10** and share the versions next to **Unfinished Business** and **Solasta DM Mod**. Both must match yours exactly.

## When you update the mod

1. **Install the new version** on your own PC.
2. **Send your players the link** to the new release.
3. **Players install it:** the easiest way is to run the new Setup. Players who used Manual Install follow the new guide, or, if only the DM Mod changed, replace the two files in their game's `Mods\SolastaDMMod` folder (`SolastaDMMod.dll` and `Info.json`).
4. **Everyone restarts the game completely.** Reloading a save isn't enough.
5. **Check the versions** in Ctrl+F10 before you start. If they don't match, the game can go out of sync.

## If a player has trouble

Point them to [If something goes wrong](Player-Getting-Started#if-something-goes-wrong) on the Player: Getting started page. It lists the checks to try first (matching versions and settings, no other mods, a full restart) and, if those don't help, how to file a bug report.
