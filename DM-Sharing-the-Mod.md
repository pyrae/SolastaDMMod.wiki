# DM: Sharing the mod with your players

Every player needs **exactly the same version** of the DM Mod as you. The mod comes as two ready-made downloads, and each holds everything a player needs except the game itself:

| Download | What's in it |
|---|---|
| `SolastaDMMod-<version>-Setup.zip` | **Recommended.** A Windows Setup wizard that installs Unity Mod Manager, Unfinished Business, the DM Mod and the DM's Unfinished Business settings. |
| `SolastaDMMod-<version>-Manual-Install.zip` | The same parts as loose files, with a step-by-step guide (`MANUAL INSTALL.txt`) for players who'd rather install by hand. |

Each player needs only **one** of the two. `<version>` is the DM Mod's version number, for example `0.23.4`.

## Get the downloads

The downloads are on the **Releases** page of the DM Mod's GitHub repository:
1. Open the repository on GitHub and click **Releases** (on the right side of the main page).
2. Open the newest release. Its notes list the checksum of each download.
3. Under **Assets**, download the two zips.

A release marked **Pre-release** is a test build. While the repository is private, only people invited to it can see the Releases page. Everyone else gets the downloads from you.

## Send them to your players

The downloads are about 100 MB each, too big for most email. Put them in a shared cloud folder (Google Drive, OneDrive, Dropbox or similar) and send your players the link.

Tell your players:
1. Which download to use: the **Setup** zip, unless they'd rather install by hand.
2. The **checksum** of that zip, from the release notes, so they can check the file is genuine.
3. To follow [[Player: Getting started|Player-Getting-Started]].

Windows will warn them about Setup ("Windows protected your PC") because it isn't digitally signed. That's expected: they click **More info**, then **Run anyway**. The player page explains it.

## Players who already use Unfinished Business

Players don't need to remove anything first:
- **With Setup:** if they have a different version of Unfinished Business, Setup offers to replace it and keeps the old one in a `Mods-backups` folder. If their Unfinished Business settings differ from yours, Setup asks whether to use yours. Their own settings are kept as a backup either way.
- **By hand:** step 5 of `MANUAL INSTALL.txt` shows them how to load your settings in the game.

## Check everyone is ready

Before the first session, ask each player to start Solasta, press **Ctrl+F10** and read out the versions next to **Unfinished Business** and **Solasta DM Mod**. Both must match yours exactly.

## When you update the mod

1. **Install the new version** on your own PC.
2. **Send the new download** the same way, with its checksum.
3. **Players install it:** players who used Setup run the new Setup. Players who installed by hand follow the new guide, or, if only the DM Mod changed, replace the two files in their game's `Mods\SolastaDMMod` folder (`SolastaDMMod.dll` and `Info.json`).
4. **Everyone restarts the game completely.** Reloading a save isn't enough.
5. **Check the versions** in Ctrl+F10 before you start. If they don't match, the game can go out of sync.

## If a player has trouble

Ask them to send you:
- a screenshot of any message Setup showed;
- `Mods\SolastaDMMod\install-log.txt` from their game folder, which lists everything Setup did;
- for problems during play, `Mods\SolastaDMMod\Logs\DmMod.log`, with what they were doing and roughly when.
