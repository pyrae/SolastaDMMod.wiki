# Player: Getting started

What you need to know to join a game of *Solasta* run by a live Dungeon Master (DM). The DM hosts the game, and you join it like any other multiplayer game. This page gets you set up.

> [!NOTE]
> **Version 0.30 is ready but not released yet.** It needs a Finishing Business release with a fix we sent them ([pull request 226](https://github.com/SolastaFinishingBusiness/SolastaFinishingBusiness/pull/226)), so that Finishing Business loads with the latest Unity Mod Manager. If they accept it, we'll release 0.30 here.

## What you'll need

| What | What it is |
|---|---|
| ***Solasta: Crown of the Magister*** **(all DLCs recommended)** | The game itself. Its four DLCs are Primal Calling, Lost Valley, Palace of Ice and Inner Strength; the *Lightbringers Edition* on Steam includes all of them. The DM Mod has only been tested with every DLC installed. We think players don't need them, because the game shares the DM's DLCs in multiplayer, but we haven't been able to test that. If you try it, please tell us how it went. |
| **Unity Mod Manager**, the latest version | A small program that loads mods into Solasta. From [Nexus Mods](https://www.nexusmods.com/site/mods/21). |
| **Finishing Business**, the latest release | A popular Solasta mod that the DM Mod runs with. From its [Releases page](https://github.com/SolastaFinishingBusiness/SolastaFinishingBusiness/releases). |
| **The DM Mod**, the latest release | `SolastaDMMod-<version>.zip` from the DM Mod's [Releases page](https://github.com/pyrae/SolastaDMMod/releases/latest). `<version>` is its version number, for example `0.30.0`. |

Your DM Mod and Finishing Business versions must always match the DM's.

## Install

1. **Close Solasta** if it's running.
2. **Install Unity Mod Manager and Finishing Business** by Finishing Business's own [install guide](https://github.com/SolastaFinishingBusiness/SolastaFinishingBusiness/blob/develop/Documentation/Install.md).
3. **Unzip the DM Mod download.** Right-click the zip → **Extract All** → **Extract**.
4. **Find your game folder.** In Steam: right-click *Solasta* → **Manage** → **Browse local files**. In GOG Galaxy: open *Solasta* → the settings icon next to **Play** → **Manage installation** → **Show folder**.
5. **Copy the DM Mod in.** Drag the `SolastaDMMod` folder from the unzipped download into the game's `Mods` folder. You should now have `Mods\SolastaDMMod\SolastaDMMod.dll` and `Mods\SolastaDMMod\Info.json`.
6. **Check it worked.** Start Solasta and press **Ctrl+F10**. That opens Unity Mod Manager's window inside the game. You should see **Finishing Business** and **Solasta DM Mod**, both turned on. The version numbers of both must match your DM's exactly.

If the DM Mod finds a problem, for example Finishing Business is missing or too old, it shows a message at the main menu saying what to do, and stays off until it's fixed.

The download also has a **START HERE.txt** with the same steps.

## Settings

You don't need to set anything up. When you join the DM's game, Finishing Business gives you the DM's settings by itself. If it asks to restart the game with the DM's settings, say yes.

## Checking the download (optional)

Each download has a long code called a **checksum** (SHA-256). If even one byte of the file changes, the checksum changes. The release notes on the Releases page list the checksum of the zip. Inside it, `CHECKSUMS.txt` lists the checksum of every file.

1. Open the folder with the file in it. Hold **Shift**, right-click an empty spot and choose **Open PowerShell window here**. (Or click File Explorer's address bar, type `powershell.exe` and press Enter.)
2. Type this, using the file's real name, and press Enter:
   `Get-FileHash ".\SolastaDMMod-<version>.zip"`
3. Compare the long **Hash** with the one in the release notes. They must be exactly the same.

## When your DM updates the mod

Your DM Mod and Finishing Business versions must always match the DM's. When they change:
- **The DM Mod:** download the new release and replace the two files in your game's `Mods\SolastaDMMod` folder (`SolastaDMMod.dll` and `Info.json`) with the new ones.
- **Finishing Business:** update it by its own [install guide](https://github.com/SolastaFinishingBusiness/SolastaFinishingBusiness/blob/develop/Documentation/Install.md).

Then **restart Solasta completely**, and check the versions in **Ctrl+F10**. Different versions can make the game go out of sync, so always update before a session.

## Removing the mod

Delete the `Mods\SolastaDMMod` folder in your game folder. To remove Finishing Business and Unity Mod Manager too, see their own pages.

## If something goes wrong

- **The DM Mod isn't listed in Ctrl+F10:** check the folder path in step 5. The files must be directly inside `Mods\SolastaDMMod`, not in a folder within it.
- **Ctrl+F10 does nothing, or Finishing Business won't load:** check you have the latest Unity Mod Manager and Finishing Business, and see Finishing Business's [install guide](https://github.com/SolastaFinishingBusiness/SolastaFinishingBusiness/blob/develop/Documentation/Install.md).
- **Before you report a problem, check these:**
  - **Versions match:** in **Ctrl+F10**, the versions next to **Finishing Business** and **Solasta DM Mod** must be exactly the same as your DM's.
  - **No other mods:** only **Finishing Business** and **Solasta DM Mod** should be turned on in Ctrl+F10. The DM Mod hasn't been tested with other mods, and mods that install their own `winhttp.dll` don't work with it.
  - **Restart fully:** after any update, quit Solasta completely and start it again. Reloading a save isn't enough.
- **Anything else:** [file a bug report on GitHub](https://github.com/pyrae/SolastaDMMod/issues/new?template=bug_report.yml) (you need a free GitHub account). Attach the log files the form lists. Collect them right after the problem, because some start over every time the game starts. Say what you were doing and roughly what time it happened.

## Join the game

1. Your DM starts a multiplayer game.
2. You join it from the game's multiplayer menu.
3. Once you're in, look for the small **PC Menu** box on your screen. See [[The PC Menu|Player-PC-Menu]].

## Next

- [[Sharing your character|Player-Sharing-Your-Character]]: how to send your hero to the DM before the first session
- [[What to expect|Player-What-To-Expect]]: what's different about playing with a live DM
- [[Voting|Player-Voting]]: how the group decides where to go, how to handle encounters and when to rest

## Problems?

Before reporting a bug, try the checks in [If something goes wrong](#if-something-goes-wrong) above. Found a bug, or have an idea for a new feature? [Tell us on GitHub](https://github.com/pyrae/SolastaDMMod/issues/new/choose) and pick **Bug report** or **Feature request**. Questions, and ideas you'd like to talk over first, go to [Discussions](https://github.com/pyrae/SolastaDMMod/discussions).
