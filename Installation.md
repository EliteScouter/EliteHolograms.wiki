# Installation Guide

Elite Holograms works in single-player worlds, modpacks, and on multiplayer servers. The install steps are the same in every case: drop the JAR in your `mods` folder.

## Requirements

* One of the supported platforms:
  * **Forge** for Minecraft 1.19.2
  * **Forge** for Minecraft 1.20.1
  * **NeoForge** for Minecraft 1.21.1
  * **NeoForge** for Minecraft 26.1.2
* Access to the `mods` folder of your instance, modpack, or server.
* (Optional, servers only) A permissions mod for granular control:
  * **LuckPerms**
  * **FTB Ranks**

## Installation Steps

1. **Download the correct build.**
   * Go to the [Elite Holograms CurseForge page](https://www.curseforge.com/minecraft/mc-mods/elite-holograms) and open the Files section.
   * Pick the JAR that matches your Minecraft version and loader:
     * Forge 1.19.2: `EliteHolograms-1.19.2-1.1.0.jar`
     * Forge 1.20.1: `EliteHolograms-1.20.1-1.1.0.jar`
     * NeoForge 1.21.1: `EliteHolograms-1.21.1-1.1.0.jar`
     * NeoForge 26.1.2: `EliteHolograms-26.1.2-1.1.0.jar`
   * Version numbers may differ for future releases.

2. **Add it to your `mods` folder.**
   * **Single-player / client:** drop the JAR into `.minecraft/mods` (or the `mods` folder of your launcher profile).
   * **Modpack:** drop the JAR into the pack's `mods` folder, the same way you add any other mod.
   * **Server:** upload the JAR into the server's `mods` folder.

3. **(Servers, optional) Install a permissions mod.**
   * If you want granular permissions, add LuckPerms or FTB Ranks to the `mods` folder too. Elite Holograms auto-detects them.
   * With no permissions mod, the commands fall back to requiring Operator (OP level 2).

4. **Launch.**
   * Start the game (single-player/modpack) or restart the server.

5. **Verify.**
   * Run `/eh list`. If the command is recognized (even with no holograms yet), the mod loaded successfully.
   * You can also check the log for `EliteHolograms` startup messages.

## First Steps

* Create your first hologram: `/eh create welcome &bWelcome to the server!`
* See the [[Commands]] page for the full command list.
* On a server, grant the appropriate [[Permissions]] to your groups so non-OP staff can build holograms.

## Storage and Config Paths

Everything lives in one folder under your server or instance `config` directory. The folder name
differs by edition:

| Edition | Folder |
| --- | --- |
| Forge 1.19.2 | `config/eliteholograms/` |
| Forge 1.20.1, Fabric 1.20.1 | `config/elite-holograms/` |
| NeoForge 1.21.1, 26.1, 26.2 | `config/eliteholograms/` |

Inside it:

* `holograms.json`: every regular and item hologram.
* `scoreboard_holograms.json`: every scoreboard hologram. Boards are kept here, **not** in
  `holograms.json`, so copy both when moving a setup between servers.
* `scoreboard_themes.json`: the scoreboard themes. Created on first run and never overwritten once it
  exists. See [[Themes]].
* `holograms.json.bak`, `scoreboard_holograms.json.bak`: the previous version of each file, refreshed
  on every save.

The Forge 1.20.1 and Fabric editions also read a `storage_location` setting from `config.json` in that
folder, if you want to keep the holograms somewhere else.

### How your holograms are protected

* **Saves are crash-safe.** Each save writes a complete temporary file, flushes it to disk and swaps it
  in with one atomic move, so a crash or power cut leaves either the old version or the new one.
* **A damaged file is recovered automatically** from its `.bak` on the next start, and the damaged
  copy is kept as `<name>.corrupt-<timestamp>` rather than overwritten.
* **Holograms in a missing world are kept.** A hologram or board whose dimension isn't loaded (a
  modded dimension whose mod was removed, say) stays in the file untouched and comes back when the
  dimension does.
* **Hand edits are safe.** Edit either JSON file while the server runs and apply it with `/eh reload`.

See [Troubleshooting](Troubleshooting#storage-and-recovery) if something has gone missing.
