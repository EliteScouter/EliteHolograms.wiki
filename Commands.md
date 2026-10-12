# Commands Guide

Elite Holograms uses the main command `/eh` (alias `/eliteholograms`) followed by a subcommand. Every command supports tab completion for hologram IDs and relevant parameters.

**Console and command blocks** can run every command except those that act at your own position -
`create`, `createitem`, `createscoreboard`, `copy`, `movehere`, `near` and `teleport`. From the console,
use `createat` and `moveto` instead; a scoreboard hologram has to be created in game.

**Permissions:** Access is controlled by the [[Permissions]] system. Players need the matching permission node (e.g. `eliteholograms.create`) or Operator (OP level 2) status when no permissions mod (LuckPerms or FTB Ranks) is present.

## Creating and Editing

| Command | Description | Permission Suffix |
| --- | --- | --- |
| `/eh create [fixed\|facing] <id> <text...>` | Create a hologram at your location | `.create` |
| `/eh createat [fixed\|facing] <id> <x> <y> <z> [text...]` | Create a hologram at explicit coordinates | `.create` |
| `/eh createitem [fixed\|facing] <id> <item> [text1\|text2\|...]` | Create a hologram with a floating item on top | `.create` |
| `/eh createscoreboard [fixed\|facing] <id> <objective> [topCount] [interval] [theme]` | Create a leaderboard from a scoreboard objective | `.create` |
| `/eh copy <source_id> <new_id>` | Copy an existing hologram to a new ID | `.create` |
| `/eh addline <id> <text...>` | Add a line to the end of a hologram | `.edit` |
| `/eh setline <id> <line#> <text...>` | Replace the text on a specific line | `.edit` |
| `/eh insertline <id> <line#> <text...>` | Insert a line at a specific position | `.edit` |
| `/eh removeline <id> <line#>` | Remove a line | `.edit` |
| `/eh animateline <id> <line#> <seconds> <frame1\|frame2\|...>` | Animate a line through frames on a timer | `.edit` |
| `/eh settheme <id> <theme>` | Restyle an existing scoreboard hologram | `.create` |

## Positioning

| Command | Description | Permission Suffix |
| --- | --- | --- |
| `/eh movehere <id>` | Move a hologram to your current location | `.edit` |
| `/eh movevertical <id> <up\|down> <amount>` | Nudge a hologram up or down (e.g. `up 1.5`) | `.edit` |
| `/eh teleport <id>` | Teleport to a hologram | `.teleport` |
| `/eh setrotation <id> <yaw> [pitch]` | Aim a fixed hologram. See [[FixedHolograms]] | `.edit` |

## Appearance and Interaction

| Command | Description | Permission Suffix |
| --- | --- | --- |
| `/eh convert <id> fixed\|face` | Switch a hologram between fixed and player-facing | `.edit` |
| `/eh background <id> colour <name\|#RRGGBB>` | Recolour the panel behind a fixed hologram's text | `.edit` |
| `/eh background <id> opacity <0-100>` | Set how solid that panel is | `.edit` |
| `/eh background <id> none` | Remove the panel entirely | `.edit` |
| `/eh background <id> reset` | Restore the vanilla panel | `.edit` |
| `/eh display <id> scale <0.1-10>` | Resize a fixed hologram's text | `.edit` |
| `/eh display <id> brightness <0-15\|auto>` | Light the text without placing blocks | `.edit` |
| `/eh display <id> billboard <fixed\|vertical\|horizontal\|center>` | Control how it turns towards the viewer | `.edit` |
| `/eh display <id> reset` | Restore scale, brightness and billboard | `.edit` |
| `/eh click <id> set <command...>` | Run a command as the clicking player | `.edit` |
| `/eh click <id> console <command...>` | Run a command elevated. See [[Clickable]] | **`.admin`** |
| `/eh click <id> none` | Stop the hologram being clickable | `.edit` |

`background` and `display` affect **fixed holograms only** (see [[FixedHolograms]]). `click`
works on both display types (see [[Clickable]]).

## Lighting

| Command | Description | Permission Suffix |
| --- | --- | --- |
| `/eh backlight <id> <on\|off\|toggle> [height 1-10]` | Toggle a light column behind a hologram | `.backlight` |

## Browsing and Management

| Command | Description | Permission Suffix |
| --- | --- | --- |
| `/eh list [page]` | List all holograms | `.list` |
| `/eh near [page]` | List holograms near you | `.near` |
| `/eh info <id>` | Show details about a hologram | `.info` |
| `/eh delete <id>` | Delete a hologram | `.delete` |
| `/eh reload` | Reload holograms and themes from storage, including hand edits to the files | `.admin` |

## Arguments

* `<id>`: The unique identifier for a hologram (case-insensitive).
* `<text...>`: Line text. Supports legacy `&` color codes, MiniMessage tags, and [[Placeholders]]. See [[Formatting]].
* `<line#>`: The line number to modify, starting at 1.
* `[page]`: Optional page number for `/eh list` and `/eh near`.
* `<item>`: A Minecraft or modded item ID, e.g. `diamond_sword` or `minecraft:golden_apple`.
* `<objective>`: A scoreboard objective name. Tab-completes from objectives registered on the server.
* `[fixed\|facing]`: Optional display type for the new hologram. Omit it for the default,
  player-facing behaviour. See [[FixedHolograms]].
* `<yaw>` / `[pitch]`: Orientation in degrees for a fixed hologram. Yaw `0` faces south, `90`
  west, `180` north, `270` east. Pitch runs `-90` (up) to `90` (down).
* `<theme>`: A scoreboard theme name. Tab-completes from themes in `scoreboard_themes.json`. See [[Themes]].
* `<command...>`: For `/eh click`, the command to run, written **without a leading slash**.
  `%player%` is replaced with the clicking player's name.
* `<colour>`: A colour name (tab-completes) or a `#RRGGBB` hex value, e.g. `#1E90FF`.
* `<scale>`: A multiplier from `0.1` to `10`. Line spacing grows with it.
* `<brightness>`: `0`-`15`, or `auto` to go back to world lighting.

## Examples

Create a welcome hologram:

```text
/eh create server_welcome &bWelcome to Our Server!
```

Add a line with a placeholder:

```text
/eh addline server_welcome &eEnjoy your stay, %player%!
```

Replace the first line:

```text
/eh setline rules_info 1 &cServer Rules: Read Carefully!
```

Nudge a hologram up by 1.5 blocks:

```text
/eh movevertical server_welcome up 1.5
```

Light up a hologram with a 5-block column:

```text
/eh backlight server_welcome on 5
```

Make a fixed hologram readable at night without placing any blocks:

```text
/eh display shop_sign brightness 15
```

Make a hologram warp whoever clicks it:

```text
/eh click warp_sign console tp %player% 100 64 -200
```

For dynamic data, see [[Placeholders]]. For controlling who can use commands, see [[Permissions]].
