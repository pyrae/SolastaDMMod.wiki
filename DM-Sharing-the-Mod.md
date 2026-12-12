# DM: Sharing the mod with your players

Every player needs **exactly the same version** of the DM Mod as you. The mod comes as two ready-made downloads, and each holds everything a player needs except the game itself:

| Download | What's in it |
|---|---|
| `SolastaDMMod-<version>-Setup.zip` | **Recommended.** A Windows Setup wizard that installs Unity Mod Manager, Unfinished Business, the DM Mod and the DM's Unfinished Business settings. |
| `SolastaDMMod-<version>-Manual-Install.zip` | The same parts as loose files, with a step-by-step guide (`MANUAL INSTALL.txt`) for players who'd rather install by hand. |

Each player needs only **one** of the two. `<version>` is the DM Mod's version number, for example `0.25.2`.

## Get the downloads

The downloads are on the DM Mod's [Releases page](https://github.com/pyrae/SolastaDMMod/releases):
1. Open the newest release. Its notes list the checksum of each download.
2. Under **Assets**, download the zip you want: **Setup** (recommended) or **Manual-Install**.

A release marked **Pre-release** is a test build.

## Point your players to the release

Send your players the link to the release you're using, and tell them:
1. Which download to use: the **Setup** zip, unless they'd rather install by hand.
2. To follow [[Player: Getting started|Player-Getting-Started]].

Everyone must use the **same release as you**, not just whichever is newest. If a newer release comes out partway through a campaign, update together (see below).

Windows will warn them about Setup ("Windows protected your PC") because it isn't digitally signed. That's expected: they click **More info**, then **Run anyway**. The player page explains it.

## Players who already use Unfinished Business

Players don't need to remove anything first:
- **With Setup:** if they have a different version of Unfinished Business, Setup offers to replace it and keeps the old one in a `Mods-backups` folder. If their Unfinished Business settings differ from yours, Setup asks whether to use yours. Their own settings are kept as a backup either way.
- **By hand:** step 5 of `MANUAL INSTALL.txt` shows them how to load your settings in the game.

## Check everyone is ready

Before the first session, ask each player to start Solasta, press **Ctrl+F10** and read out the versions next to **Unfinished Business** and **Solasta DM Mod**. Both must match yours exactly.

## When you update the mod

1. **Install the new version** on your own PC.
2. **Send your players the link** to the new release.
3. **Players install it:** the easiest way is to run the new Setup. Players who installed by hand follow the new guide, or, if only the DM Mod changed, replace the two files in their game's `Mods\SolastaDMMod` folder (`SolastaDMMod.dll` and `Info.json`).
4. **Everyone restarts the game completely.** Reloading a save isn't enough.
5. **Check the versions** in Ctrl+F10 before you start. If they don't match, the game can go out of sync.

## If a player has trouble

Ask them to [file a bug report on GitHub](https://github.com/pyrae/SolastaDMMod/issues/new?template=bug_report.yml) (they need a free GitHub account), as [[Player: Getting started|Player-Getting-Started]] explains. The form asks for the details and lists the log files to attach.
