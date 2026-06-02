# Animated Text

Make hologram lines cycle through multiple messages with the animation feature.

## Basic Usage

```
/eh animateline <id> <line> <seconds> <frame1>|<frame2>|<frame3>...
```

- **id**: The hologram ID.
- **line**: The line number to animate (1-based).
- **seconds**: Time in seconds between frame changes (minimum 1s).
- **frames**: Text frames separated by `|`. Minimum 2 frames required.

## Examples

### Simple Welcome
```
/eh create welcome &6&lWelcome!
/eh animateline welcome 1 3 &aHello!|&bWelcome!|&cHi there!
```

### Rotating Tips
```
/eh create tips &e&lDaily Tips
/eh addline tips Placeholder text
/eh animateline tips 2 5 &7Tip: Use /help for commands|&7Tip: Vote daily for rewards|&7Tip: Join our Discord!
```

### Server Status
Combine with placeholders for dynamic displays:
```
/eh create status &b&lSERVER STATUS
/eh addline status Placeholder
/eh animateline status 2 2 &aOnline: %players%|&aTPS: %tps%|&aUptime: %uptime%
```

## Troubleshooting
- **Animation not working?** Ensure you have at least 2 frames separated by `|`.
- **Line number?** Remember line numbers start at 1.

See also: [[Formatting]], [[Placeholders]], and [[Items]].

