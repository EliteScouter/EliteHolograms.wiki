# Permissions Guide

Elite Holograms features an advanced permission system that lets server administrators control who can use its commands. It integrates with popular permission management mods and provides a fallback for servers without them.

In single-player or a local modpack world you are the operator, so all commands are available to you by default. The permission nodes below matter most on multiplayer servers where you want non-OP staff to manage holograms.

## Supported Permission Systems

Elite Holograms will automatically detect and integrate with the following permission mods if they are present on your server:

*   **LuckPerms**
*   **FTB Ranks**

If neither of these mods is detected, Elite Holograms will default to requiring **Operator (OP) status (level 2)** for all its commands.

## Permission Nodes

All permission nodes for Elite Holograms start with the base `eliteholograms.` followed by a specific command or category.

Here is a list of all available permission nodes:

*   **`eliteholograms.create`**
    *   Allows creating new holograms.
    *   Covers commands: `/eh create`, `/eh createat`, `/eh createitem`, `/eh createscoreboard`, `/eh settheme`, `/eh copy`.

*   **`eliteholograms.delete`**
    *   Allows deleting existing holograms.
    *   Covers command: `/eh delete`.

*   **`eliteholograms.edit`**
    *   Allows modifying existing holograms - their text, position, orientation and appearance.
    *   Covers commands: `/eh addline`, `/eh setline`, `/eh insertline`, `/eh removeline`, `/eh animateline`, `/eh movehere`, `/eh moveto`, `/eh movevertical`, `/eh convert`, `/eh setrotation`, `/eh background`, `/eh display`, `/eh click set`, `/eh click none`.

*   **`eliteholograms.backlight`**
    *   Allows toggling hologram backlights.
    *   Covers command: `/eh backlight`. See [[Backlights]].

*   **`eliteholograms.list`**
    *   Allows listing all holograms on the server.
    *   Covers command: `/eh list`.
    *   **Also gates the base `/eh` command itself**, so every player who uses Elite Holograms
        at all needs this node in addition to whichever node their subcommand uses. Granting
        `eliteholograms.create` on its own does nothing.

*   **`eliteholograms.info`**
    *   Allows viewing detailed information about a specific hologram.
    *   Covers command: `/eh info`.

*   **`eliteholograms.near`**
    *   Allows listing holograms near the player's current location.
    *   Covers command: `/eh near`.

*   **`eliteholograms.teleport`**
    *   Allows teleporting to a hologram's location.
    *   Covers command: `/eh teleport`.

*   **`eliteholograms.admin`**
    *   Grants access to administrative commands for the mod.
    *   Covers commands: `/eh reload`, and `/eh click <id> console <command>`. See [[Clickable]].
    *   *Note: It is generally recommended to give this node only to trusted server administrators.*

> **Why `console` clicks are gated separately.** `/eh click <id> console <command>` runs its
> command with server permissions. If it used `eliteholograms.edit` like the rest of the command,
> anyone trusted to write hologram text could attach `op <themselves>` to a hologram and click it.
> `/eh click <id> set` runs as the clicking player with only that player's own permissions, and
> stays on the edit node.

*   **`eliteholograms.*`** (Wildcard)
    *   Grants all Elite Holograms permissions. Use with caution, typically only for admin roles.

## Special Cases

*   **Console:** The server console always has full permission to execute all Elite Holograms commands.
*   **Command Blocks:** Command blocks also have full permission to execute all Elite Holograms commands.

## Setting Up Permissions (Examples)

The exact commands for assigning permissions will vary depending on the permission mod you are using (LuckPerms or FTB Ranks).

### LuckPerms Example

To allow a group named `moderator` to create, edit, and delete holograms:

```
/lp group moderator permission set eliteholograms.create true
/lp group moderator permission set eliteholograms.edit true
/lp group moderator permission set eliteholograms.delete true
/lp group moderator permission set eliteholograms.backlight true
```

To allow a group named `player` to only list and teleport to holograms:

```
/lp group player permission set eliteholograms.list true
/lp group player permission set eliteholograms.teleport true
/lp group player permission set eliteholograms.near true
```

### FTB Ranks Example

(Refer to FTB Ranks documentation for the exact command syntax, as it can vary. The concept involves adding the permission nodes listed above to the desired ranks.)

A conceptual example for FTB Ranks might look like this if editing its config files or using in-game commands:

*   Grant `eliteholograms.create` to a rank.
*   Grant `eliteholograms.edit` to a rank.

## OP Fallback

If you are not using LuckPerms or FTB Ranks, Elite Holograms commands will only be usable by players who are OPs and have an operator permission level of 2 or higher (as defined in Minecraft's `server.properties` `op-permission-level`).

By default, most common server setups give OPs level 4, which is sufficient. 