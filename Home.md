# Welcome to the Elite Holograms Wiki

Elite Holograms is a lightweight yet powerful Minecraft mod for creating, managing, and customizing floating text displays (holograms) right from in-game commands. Use it for server info, leaderboards, waypoints, shops, live stats, rules, and decorative text.

It works in **single-player worlds**, **modpacks**, and on **multiplayer servers**. The mod runs server-side, so on a server your players join with a vanilla client and still see everything. No client mod and no external placeholder API are required.

Inspired by Advanced Holograms, Elite Holograms targets Forge (1.19.2, 1.20.1), NeoForge (1.21.1, 26.1.2, 26.2) and Fabric (1.20.1).

## Key Features

* **Persistent Holograms:** Crash-safe saves with automatic backups, so holograms survive restarts, crashes and even a damaged file.
* **Rich Text Formatting:** MiniMessage gradients, hex colors, and rainbows on every line, plus legacy `&` color codes.
* **Built-in Placeholders:** Real-time server and player information with no external API.
* **Scoreboard Leaderboards:** Show the top players from any objective, with named themes for styling.
* **Item Holograms:** Display a floating item above your text, ideal for shops and showcases.
* **Animated Lines:** Cycle a line through multiple frames on a timer.
* **Backlights:** Light up a hologram at night without overwriting the surrounding build.
* **Fixed Holograms:** Anchor a hologram to a rotation so it reads like a wall sign instead of turning to follow each player.
* **Clickable Holograms:** Run a command when a player clicks a hologram, for warps, shops and quest turn-ins. Works on both display types.
* **Advanced Permissions:** LuckPerms and FTB Ranks support, with OP level 2 fallback.
* **Tab Completion Everywhere:** Brigadier suggestions for IDs, objectives, themes, and parameters.
* **Performance Optimized:** Runs on its own manager thread with graceful shutdown and minimal overhead.

## Supported Versions

| Edition | Minecraft | Loader | Mod Version |
| --- | --- | --- | --- |
| Forge 1.19.2 | 1.19.2 | Forge | `1.19.2-1.3.0` |
| Forge 1.20.1 | 1.20.1 | Forge | `1.20.1-1.3.0` |
| Fabric 1.20.1 | 1.20.1 | Fabric | `1.20.1-1.3.0` |
| NeoForge 1.21.1 | 1.21.1 | NeoForge | `1.21.1-1.3.0` |
| NeoForge 26.1 | 26.1.2 | NeoForge | `26.1.2-1.3.0` |
| NeoForge 26.2 | 26.2 | NeoForge | `26.2-1.3.0` |

All editions aim for feature parity, with one exception: [[FixedHolograms]] require `text_display`
entities, which Minecraft added in 1.19.4, so they are unavailable on the Forge 1.19.2 edition.

## Navigation

* **[[Installation]]**: How to install Elite Holograms in single-player, a modpack, or a server.
* **[[Commands]]**: Every command and its usage.
* **[[Placeholders]]**: Full guide to server and player-specific placeholders.
* **[[Permissions]]**: The permission system and all nodes.
* **[[Troubleshooting]]**: Solutions to common issues.

## Feature Guides

* **[[Formatting]]**: RGB gradients, hex colors, rainbows, and text styling.
* **[[Animations]]**: Animated, rotating text lines.
* **[[Items]]**: Floating item displays.
* **[[Scoreboards]]**: Holographic leaderboards from scoreboard objectives.
* **[[Themes]]**: Style your scoreboard leaderboards with named themes.
* **[[Backlights]]**: Light up holograms so they stay readable at night.
* **[[FixedHolograms]]**: Anchor a hologram to a rotation instead of facing the viewer.
* **[[Clickable]]**: Make a hologram run a command when a player clicks it.

If you have a question not covered here, or you hit a bug, please [open an issue on GitHub](https://github.com/EliteScouter/EliteHolograms/issues).
