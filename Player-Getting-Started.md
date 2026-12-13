# Player: Getting started

What you need to know to join a game of *Solasta* run by a live Dungeon Master (DM). The DM hosts the game, and you join it like any other multiplayer game. This page gets you set up.

## What you'll need

| What | What it is |
|---|---|
| ***Solasta: Crown of the Magister*** **(all DLCs recommended)** | The game itself. Its four DLCs are Primal Calling, Lost Valley, Palace of Ice and Inner Strength; the *Lightbringers Edition* on Steam includes all of them. The DM Mod has only been tested with every DLC installed. We think players don't need them, because the game shares the DM's DLCs in multiplayer, but we haven't been able to test that. If you try it, please tell us how it went. |
| **The DM Mod download** | Everything else comes in one download: **Unity Mod Manager** (a small program that loads mods into Solasta), **Unfinished Business** (a popular Solasta mod that the DM Mod is built on), the **DM Mod** itself, and the **default Unfinished Business settings** that come with the mod, so everyone plays with the same options. |

The mod comes as two downloads. You only need **one** of them:

| Download | Use it if... |
|---|---|
| `SolastaDMMod-<version>-Setup.zip` | **Recommended.** A normal Windows Setup wizard does everything for you in a minute or two. |
| `SolastaDMMod-<version>-Manual-Install.zip` | You'd rather use Manual Install. It has a step-by-step guide (about 15 minutes). |

`<version>` is the DM Mod's version number, for example `0.25.2`. Download it from the DM Mod's [Releases page](https://github.com/pyrae/SolastaDMMod/releases). Use the release your DM is using: your DM Mod and Unfinished Business versions, and your Unfinished Business settings, must always match the DM's.

## Install with Setup (recommended)

1. **Close Solasta** if it's running.
2. **Unblock the zip (optional, but it saves you some warnings).** Right-click the zip → **Properties** → tick **Unblock** at the bottom of the General tab → **OK**. If there's no Unblock box, skip this step.
3. **Unzip it.** Right-click the zip → **Extract All** → **Extract**.
4. **Start Setup.** In the unzipped folder, double-click `SolastaDMMod-<version>-Setup.exe`.
   - Windows will probably show **"Windows protected your PC"**. Click **More info**, then **Run anyway**. This is expected: Setup isn't digitally signed, because signing costs money. If you want to be sure the file is genuine, see [Checking the download](#checking-the-download-optional) below.
5. **Welcome page:** click **Next**.
6. **Game folder page:** Setup looks for your Solasta folder on its own (Steam or GOG) and fills it in. Check it's right. The folder is the one with `Solasta.exe` in it.
   - Not sure where your game is? In Steam: right-click *Solasta* → **Manage** → **Browse local files**. The folder that opens is the one you want.
   - Use **Browse** to pick a different folder. Setup won't go on until the folder has `Solasta.exe` in it.
7. **Click Install.** On a PC that has never had Solasta mods, Setup asks nothing and installs everything. If you already have mods, it may ask a question or two first. See [If you already use mods](#if-you-already-use-mods) below.
8. **Finished.** Setup tells you what to check next.
9. **Check it worked.** Start Solasta and press **Ctrl+F10**. That opens Unity Mod Manager's window inside the game. You should see **Unfinished Business** and **Solasta DM Mod**, both turned on. The version numbers of both must match your DM's exactly.

**If Setup says Windows won't let it write to your game folder:** this happens when the game is installed somewhere protected, such as `C:\Program Files (x86)`. Close Setup, right-click `SolastaDMMod-<version>-Setup.exe`, choose **Run as administrator**, and do the steps again. Setup hasn't changed anything when it stops like this.

Setup never deletes your files. Anything it replaces is kept as a backup next to the original, or in a `Mods-backups` folder in your game folder.

## Install with Manual Install

1. Download the **Manual-Install** zip and unzip it (right-click → **Extract All**).
2. Open **MANUAL INSTALL.txt** in the unzipped folder and follow its steps in order.

Everything you need is in its `files` folder, so there's nothing else to download.

## If you already use mods

Setup checks what's already in your game folder before it changes anything. It may ask:

| Setup asks | What it means | What to answer |
|---|---|---|
| Replace Unity Mod Manager? | You have a version of Unity Mod Manager that doesn't work with Unfinished Business. | **Yes.** Your old files are kept as backups. If you answer No, Setup stops and changes nothing. |
| Replace Unfinished Business? | You have a different version of Unfinished Business from the DM's. | **Yes.** Your old Unfinished Business folder is moved to `Mods-backups`, and your settings are carried over. |
| Use the DM's Unfinished Business settings? | Your Unfinished Business settings are different from the default settings that come with the mod. | **Yes**, unless your DM has sent you their own settings. Your own settings are kept as a backup. |

If you already have the same version of Unity Mod Manager or Unfinished Business, Setup leaves it alone.

> [!IMPORTANT]
> If you answer **No** to Setup's question **"Use the DM's Unfinished Business settings?"**, you can switch to the default settings later in the game:
> 1. Start Solasta and press **Ctrl+F10**.
> 2. Open **Unfinished Business**, then its **Multiplayer** section.
> 3. Load the exported setting named **Pyrae** (the default settings). If your DM sent you their own settings file, put it in the folder that **Open exported settings folder** opens, click **Refresh**, and load theirs instead.
> 4. Restart the game.

## Checking the download (optional)

Each download has a long code called a **checksum** (SHA-256). If even one byte of the file changes, the checksum changes. The release notes on the Releases page list the checksum of each zip. Inside each zip, `CHECKSUMS.txt` lists the checksum of every file in it.

1. Open the folder with the file in it. Hold **Shift**, right-click an empty spot and choose **Open PowerShell window here**. (Or click File Explorer's address bar, type `powershell.exe` and press Enter.)
2. Type this, using the file's real name, and press Enter:
   `Get-FileHash ".\SolastaDMMod-<version>-Setup.zip"`
3. Compare the long **Hash** with the one in the release notes. They must be exactly the same.

## When your DM updates the mod

Your DM Mod and Unfinished Business versions must always match the DM's. When they change, download the matching release, then:
- **Easiest:** run the new download's Setup the same way. It replaces the DM Mod and leaves everything that's already right alone.
- **With Manual Install:** follow the new download's guide. Or, if your DM says only the DM Mod changed, just replace the two files in your game's `Mods\SolastaDMMod` folder (`SolastaDMMod.dll` and `Info.json`) with the new ones from its `files\SolastaDMMod` folder.

Then **restart Solasta completely**, and check the version in **Ctrl+F10**. Different versions can make the game go out of sync, so always update before a session.

## Removing the mod

Open Windows **Settings** → **Apps** → **Installed apps** → **Solasta DM Mod** → **Uninstall**.

It always removes the DM Mod. It also offers two boxes, both unticked:
- **Also remove Unfinished Business (including its settings)**
- **Also remove Unity Mod Manager**

Tick both if you want Solasta back the way it was before. The DM Mod's Logs folder is kept, in case you need it for a bug report (Setup's install-log.txt is removed).

## If something goes wrong

- **The mods aren't listed in Ctrl+F10, or Ctrl+F10 does nothing:** run Setup again and check the game folder on the Game folder page.
- **Before you report a problem, check these:**
  - **Versions match:** in **Ctrl+F10**, the versions next to **Unfinished Business** and **Solasta DM Mod** must be exactly the same as your DM's. If they aren't, download the release your DM is using and run Setup again.
  - **Settings match:** use the same Unfinished Business settings as your DM: the default ones that come with the mod, unless your DM sent you their own. If you answered No to Setup's question "Use the DM's Unfinished Business settings?", see [If you already use mods](#if-you-already-use-mods) above.
  - **No other mods:** only **Unfinished Business** and **Solasta DM Mod** should be turned on in Ctrl+F10. The DM Mod hasn't been tested with other mods, and mods that install their own `winhttp.dll` don't work with it.
  - **Restart fully:** after any update, quit Solasta completely and start it again. Reloading a save isn't enough.
- **Anything else:** [file a bug report on GitHub](https://github.com/pyrae/SolastaDMMod/issues/new?template=bug_report.yml) (you need a free GitHub account). Attach what fits your problem:
  - **Setup stopped with a message:** a screenshot of the message.
  - **Setup finished but something isn't right:** the file `Mods\SolastaDMMod\install-log.txt` from your game folder. Setup writes everything it did there.
  - **A problem during a game:** the log files the form lists. Collect them right after the problem, because some start over every time the game starts. Say what you were doing and roughly what time it happened.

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
