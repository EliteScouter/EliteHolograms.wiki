# Scoreboard Holograms

Create a live leaderboard hologram from any scoreboard objective. Works with online and offline player data, and can be styled with [[Themes]].

## Command

```text
/eh createscoreboard <id> <objective> [topCount] [interval] [theme]
```

* `id`: a unique hologram ID.
* `objective`: a scoreboard objective name. Tab-completes from objectives currently registered on the server.
* `topCount` (optional): number of rows to show, `1`-`10`. Default `5`.
* `interval` (optional): refresh interval in seconds, `5`-`300`. Default `30`.
* `theme` (optional): a theme name from `scoreboard_themes.json`. Defaults to the configured `defaultTheme` when omitted. See [[Themes]].

## Examples

Top 10 playtime board, refreshing every 30 seconds, default theme:

```text
/eh createscoreboard top_time TimePlayed 10 30
```

Top 5 kills board styled with the `blood` theme:

```text
/eh createscoreboard top_kills kills 5 30 blood
```

## Restyling an Existing Board

Use `/eh settheme` to change the look without recreating the board. Both arguments tab-complete (`<id>` suggests scoreboard holograms, `<theme>` suggests theme names):

```text
/eh settheme top_kills ocean
```

The board re-renders immediately. See [[Themes]] for the full list of built-in themes and how to add your own.

## Behavior

* Includes both online and offline player entries.
* Time and number objectives are auto-formatted to human-friendly values.
* The board refreshes automatically on its `interval`.
* Display updates do not spam the disk; the scoreboard config is saved separately and only written when something meaningful changes.
* Backlights work on scoreboard holograms and persist across reload and restart. See [[Backlights]].
* A board is a hologram like any other, so it also takes the appearance and interaction
  settings: [[FixedHolograms]] for `fixed` mode, background, scale, brightness and billboard,
  and [[Clickable]] for `/eh click`. All of them persist across restarts.
* A tall fixed board is a good case for `/eh display <id> brightness 15`, which keeps every row
  readable at night without a light column behind it.

## Storage

* File: `scoreboard_holograms.json`, in the Elite Holograms config folder (see [Installation](Installation#storage-and-config-paths)).
* Each entry stores the id, world, position, range, objective, top count, update interval, theme,
  and backlight state, plus the display type, rotation, background colour and opacity, scale,
  brightness, billboard, and click command.
* Boards are stored **here rather than in `holograms.json`**, which is worth knowing if you are
  editing config by hand or moving a setup between servers, because copying only `holograms.json`
  leaves your leaderboards behind.
* `/eh reload` re-reads this file and the theme file from disk without a server restart, including any
  edits you made to them by hand.
* Deleting a board removes it from this file straight away, including the last one.
