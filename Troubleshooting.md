# Troubleshooting Guide

This page lists common issues encountered with Elite Holograms and their potential solutions.

## General Issues

**Issue: Commands are not working / "Unknown command" error.**

*   **Solution 0: (Fabric) Fabric API is missing.**
    *   The Fabric edition will not load without [Fabric API](https://modrinth.com/mod/fabric-api).
        If it is absent the mod never starts, so every `/eh` command reads as unknown. The Forge
        and NeoForge editions need nothing extra.
*   **Solution 1: Mod Not Loaded Correctly.**
    *   Ensure the Elite Holograms JAR file is in your `mods` folder (single-player instance, modpack, or server).
    *   Verify you have the correct build for your Minecraft version and loader (Forge 1.19.2 / 1.20.1, Fabric 1.20.1, NeoForge 1.21.1 / 26.1.2 / 26.2).
    *   Check your log for any error messages related to Elite Holograms during startup.
*   **Solution 2: Incorrect Command Syntax.**
    *   Double-check the command you are typing against the [[Commands]] guide. Pay attention to spacing and argument order.
    *   Use the in-game tab completion to help fill out commands and arguments.
*   **Solution 3: Permission Issues.**
    *   If not using LuckPerms or FTB Ranks, ensure you are an OP with at least permission level 2 (check `server.properties`).
    *   If using a permissions mod, ensure you or the relevant group has been granted the necessary [[Permissions]] nodes.
    *   Use the diagnostic tools provided by your permissions mod (e.g., `/lp verbose on` or `/lp user <user> permission check <permission.node>`) to verify permissions.

**Issue: Holograms are not appearing after creation or server restart.**

*   **Solution 1: Incorrect World or Coordinates.**
    *   When creating a hologram, it spawns at your feet. Ensure you are in the intended location and world.
    *   Use `/eh info <id>` to check the saved world and coordinates of the hologram.
*   **Solution 2: Hologram Despawned or Deleted.**
    *   It might have been accidentally deleted. Try `/eh list` to see if it still exists.
*   **Solution 3: Client-Side Rendering Issues.**
    *   Try disconnecting from the server and rejoining.
    *   Rarely, other client-side mods might interfere with rendering. Try testing with a minimal mod setup if the issue persists.
*   **Solution 4: (NeoForge) Player Visibility.**
    *   If other players cannot see a hologram that you can, ensure you are on the latest Elite Holograms build for your edition, which includes improvements for multiplayer hologram visibility and entity synchronization.

**Issue: Placeholders are not working or showing as raw text (e.g., `%player%`).**

*   **Solution 1: Incorrect Placeholder Name.**
    *   Verify the placeholder name exactly matches the list on the [[Placeholders]] page (e.g., it's `%players%`, not `%playersonline%`).
*   **Solution 2: Placeholders Disabled (Unlikely).**
    *   The built-in placeholder system is always enabled. This is usually not the cause.
*   **Solution 3: Player-Specific Placeholders in Server-Only Context.**
    *   Player-specific placeholders like `%player%` will only resolve correctly when a specific player is viewing the hologram. In some contexts (like console output or if a hologram line is somehow processed without a player target), they might show the raw tag or a default value.

**Issue: Holograms are hard to read at night.**

*   **Solution: Add a backlight.**
    *   Run `/eh backlight <id> on [height]` to place an invisible light column behind the hologram. See [[Backlights]].
    *   If a light block does not appear in a cell, that cell already contains a solid block; the column skips occupied cells by design and only fills air or water.

**Issue: Clicking a hologram does nothing.**

*   **Solution 1: The edition does not support it.**
    *   Clickable holograms need `minecraft:interaction`, added in Minecraft 1.19.4. **Forge
        1.19.2 has no `/eh click` command at all.** Every other edition supports it. See [[Clickable]].
*   **Solution 2: No click command is set.**
    *   Run `/eh info <id>` to check. If you set one before updating to 1.3.0 on a *scoreboard*
        hologram, set it again, because older `scoreboard_holograms.json` files have no field to restore
        it from.
*   **Solution 3: You are out of range.**
    *   The hitbox only exists while the hologram is spawned for you. Walk closer and try again.
*   **Solution 4: The command itself is failing.**
    *   Test it from the console. Remember it is written **without a leading slash**, and that
        `set` runs it as the clicking player, so if the player lacks permission for it, nothing
        happens. Use `console` for commands players cannot run themselves, which needs
        `eliteholograms.admin` to set up.
*   **Solution 5: Your arm swings but nothing runs.**
    *   That was a bug in builds before 1.3.0, where a stale hitbox saved into the chunk
        outlived its hologram. Update to 1.3.0, and the leftover is cleaned up the next time it is
        clicked.

**Issue: `/eh display` or `/eh background` seems to do nothing.**

*   **Solution: The hologram is player-facing.**
    *   Scale, brightness, billboard and background apply to **fixed** holograms only. A
        player-facing hologram's text is an armor stand nameplate, which the client sizes, turns
        and lights itself. Convert it with `/eh convert <id> fixed` and the settings you already
        set take effect immediately. See [[FixedHolograms]].

**Issue: A scoreboard theme is not applying or is "unknown".**

*   **Solution 1: Theme name not recognized.**
    *   Theme names must match an entry in `scoreboard_themes.json`. Use tab completion on `/eh settheme <id>` to see valid names.
*   **Solution 2: The file has a typo.**
    *   If `scoreboard_themes.json` cannot be read, the built-in themes are used instead and the startup
        log says `scoreboard_themes.json could not be read`. Your file is left untouched. Fix the JSON
        (a missing comma or bracket is the usual cause) and run `/eh reload`.
*   **Solution 3: Edited the file but nothing changed.**
    *   Run `/eh reload` to re-read themes from disk without a restart. The board re-renders using its saved theme. See [[Themes]].

**Issue: Server is lagging or crashing.**

*   **Solution 1: Mod Conflict.**
    *   While Elite Holograms is designed for performance, conflicts with other mods can occur. Try to identify if the issue started after adding Elite Holograms or another mod. Test with a minimal modpack if necessary.
*   **Solution 2: Too Many Complex Holograms (Rare).**
    *   Having an extremely large number of holograms with frequently updating placeholders *could* contribute to load, but this is rare for typical usage.
*   **Solution 3: Report the Issue.**
    *   If you suspect a bug within Elite Holograms, please gather relevant logs (latest.log, debug.log, crash reports if any) and [report it on our GitHub Issues page](https://github.com/EliteScouter/EliteHolograms/issues) with as much detail as possible, including your mod list and steps to reproduce the problem.

## Storage and Recovery

The files live in the folder listed on [Installation](Installation#storage-and-config-paths).

**Issue: Holograms are missing after a crash or power cut.**

*   **Solution 1: Check the log for a restore.**
    *   On 1.3.0 and later, a damaged `holograms.json` or `scoreboard_holograms.json` is restored from its
        `.bak` automatically. Look for `Restored holograms from the backup` in the startup log.
*   **Solution 2: Recover from the kept copy.**
    *   A file that could not be read is never overwritten. It is kept as `<name>.corrupt-<timestamp>`.
        If the backup was also unusable, that copy still holds everything that was in the file. Repair
        the JSON (usually a truncated end), put it back under the original name, and restart.

**Issue: A hologram disappeared after removing a mod.**

*   **Solution:** It is not deleted. A hologram or board in a dimension that is no longer loaded stays in
    the file untouched, and the startup log names it (look for `Keeping hologram` or `Keeping
    scoreboard hologram`). Reinstall the mod and it comes back, or move it by editing its world in the
    file and running `/eh reload`.

**Issue: I edited `holograms.json` by hand and my change was lost.**

*   **Solution:** Apply hand edits with `/eh reload` (or a restart). Before 1.3.0, `/eh reload` saved what
    was in memory before reading the file, which overwrote the edit; it now notices the file changed
    and loads it instead. Avoid editing while players are actively changing holograms in game, since
    their changes are saved as they happen.

**Issue: A scoreboard I deleted comes back after a restart.**

*   **Solution:** Update to 1.3.0. Earlier builds never wrote an empty board list, so deleting the last
    board did not reach the disk.

## Permissions Issues

**Issue: Players without OP cannot use any `/eh` commands, even with a permissions mod installed.**

*   **Solution 1: Permissions Not Set Up Correctly.**
    *   Ensure you have actually assigned the Elite Holograms permission nodes to the relevant groups/players in LuckPerms or FTB Ranks. Simply installing the permissions mod is not enough.
    *   Double-check the spelling and hierarchy of the permission nodes (e.g., `eliteholograms.create`).
*   **Solution 2: Permissions Mod Not Detected.**
    *   Check your server startup log for messages from Elite Holograms indicating whether it detected LuckPerms or FTB Ranks. If it didn't, it will fall back to OP-only mode.
    *   Ensure your permissions mod is up-to-date and correctly installed.

**Issue: Granted `eliteholograms.admin` but still can't use all commands.**

*   **Solution:** The `eliteholograms.admin` node typically covers administrative commands like `/eh reload`. For full access to all hologram manipulation commands, the wildcard `eliteholograms.*` is generally used for admin roles, or individual sub-nodes (`.create`, `.edit`, etc.) must be granted.

## Reporting Bugs

If you encounter an issue not listed here, or if the provided solutions do not help, please help us by reporting it!

1.  **Gather Information:**
    *   Elite Holograms version, Minecraft version, and your Forge, NeoForge or Fabric version.
    *   A list of other mods installed.
    *   Relevant server logs (`logs/latest.log`, `logs/debug.log`).
    *   Crash report if the game crashed.
    *   Clear steps to reproduce the issue.
2.  **Report on GitHub Issues:**
    *   Go to the [Elite Holograms GitHub Issues page](https://github.com/EliteScouter/EliteHolograms/issues).
    *   Create a new issue, providing all the information you gathered.

Thank you for helping improve Elite Holograms! 