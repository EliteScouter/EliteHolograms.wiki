# Fixed Holograms

Holograms come in two display types. **Facing** holograms are the classic behaviour: the text is
the nameplate of an invisible armor stand, and every client turns it to face the player looking at
it. **Fixed** holograms are `text_display` entities locked to a yaw and pitch, so the text stays
where you aimed it and looks the same to everyone, like a sign hung on a wall.

Facing is still the default, and every hologram made before this feature existed stays facing until
you convert it.

## When to use which

* **Facing** - free-standing holograms people approach from any direction: spawn greetings, warp
  markers, floating shop labels.
* **Fixed** - holograms mounted flat against a build: shop walls, portal frames, notice boards,
  anything where a spinning nameplate looks wrong from the side.

## Creating a fixed hologram

Put `fixed` (or `facing`) immediately after the create subcommand:

```text
/eh create fixed shop_sign &6Welcome to the Shop!
/eh createat fixed lobby_rules 100 65 -240 &bServer Rules
/eh createitem fixed forge_label diamond_pickaxe &7Blacksmith
/eh createscoreboard fixed top_kills Kills 10 30 ocean
```

The keyword is optional on every one of them. Leave it out and you get a player-facing hologram
exactly as before.

A new fixed hologram is automatically turned to face whoever created it, so it is readable the
moment it appears. Stand where you want players to read it from, look at the spot, and create it.

## Aiming a fixed hologram

```text
/eh setrotation <id> <yaw> [pitch]
```

Yaw follows the in-game convention, the same numbers the F3 debug screen shows:

| Yaw | Faces |
| --- | --- |
| `0` | South |
| `90` | West |
| `180` | North |
| `270` | East |

Pitch runs from `-90` (tilted to face upward) through `0` (level) to `90` (tilted to face
downward). Leave it out to keep the hologram level.

```text
/eh setrotation shop_sign 90
/eh setrotation shop_sign 90 -15
```

The rotation is saved even on a player-facing hologram, so you can set it first and it takes
effect the moment you convert. `/eh setrotation` tells you when that has happened.

## Converting existing holograms

```text
/eh convert <id> fixed
/eh convert <id> face
```

Converting rebuilds the hologram's line entities but keeps everything else: text, animated lines,
the floating item on an item hologram, the backlight, and the position. Anyone currently looking at
the hologram sees it swap over immediately.

Converting to fixed aims the hologram at whoever ran the command, unless you already set a rotation
with `/eh setrotation` - a deliberate rotation is never overwritten.

## The background panel

A fixed hologram draws its text on a panel. Vanilla makes that panel 25% opaque black, which is
the dark box you see behind the text. Unlike a player-facing hologram, that panel is
server-controlled, so you can restyle or remove it:

```text
/eh background <id> colour <name or #RRGGBB>
/eh background <id> opacity <0-100>
/eh background <id> none
/eh background <id> reset
```

* `colour` takes any of the sixteen Minecraft colour names (`red`, `dark_blue`, `light_purple`, …)
  or a hex value such as `#1E90FF`. Both tab-complete.
* `opacity` is how solid the panel is: `100` is fully solid, `0` is invisible. This is the same
  scale Minecraft's own **Chat Background Opacity** setting uses, and vanilla's default here is
  `25`.
* `none` hides the panel completely, leaving just floating text. Same as `opacity 0`.
* `reset` restores vanilla's 25% black.

Most people who dislike the dark box want it gone entirely:

```text
/eh background shop_sign none
```

Or a tinted panel to match a build:

```text
/eh background shop_sign colour #1E90FF
/eh background shop_sign opacity 60
```

> **Player-facing holograms:** this setting is stored but has no visible effect on them. Their text
> is an armor stand nameplate, and the client draws that background itself using the viewer's own
> **Chat Background Opacity** video setting. No server-side mod can change it - that is exactly why
> the setting only works once a hologram is `fixed`. Convert it first with
> `/eh convert <id> fixed`.

## Size, lighting and how it turns

Three more settings live under one command:

```text
/eh display <id> scale <0.1-10>
/eh display <id> brightness <0-15|auto>
/eh display <id> billboard <fixed|vertical|horizontal|center>
/eh display <id> reset
```

### Scale

Resizes the text. Line spacing grows with it, so a scaled hologram never overlaps its own lines,
and the top line stays anchored where you put the hologram.

```text
/eh display spawn_title scale 3
```

### Brightness

`brightness 15` draws the text at full light no matter how dark it is around it - and unlike
[[Backlights]], it places nothing in the world at all. If all you want is a hologram that stays
readable at night, this is the cheaper option:

```text
/eh display spawn_title brightness 15
```

Use a backlight instead when you want the *area* lit, not just the text. `brightness auto`
restores normal world lighting.

### Billboard

How the hologram turns towards the player:

| Mode | Behaviour |
| --- | --- |
| `fixed` | Locked to its yaw and pitch. The default. |
| `vertical` | Turns to follow the player horizontally, but never tilts. |
| `horizontal` | Lies flat and turns in that plane. |
| `center` | Always faces the player, like a nameplate. |

**`vertical` is the one most people actually want** for signage. It reads correctly from any
direction, but never ends up lying on its back when a player flies above it - which is the
usual complaint about `fixed`. And unlike a player-facing hologram, it still gets the
background, scale and brightness controls.

## Clickable holograms

A hologram can run a command when a player right-clicks it:

```text
/eh click <id> set <command...>
/eh click <id> console <command...>
/eh click <id> none
```

* `set` runs the command **as the clicking player**, with their own permissions.
* `console` runs it **elevated** - use this for a warp or a kit the player cannot normally run.
* `%player%` is replaced with the clicking player's name.

```text
/eh click warp_sign console tp %player% 100 64 -200
/eh click shop_sign set trigger openshop
```

> **`console` needs the `eliteholograms.admin` permission**, not `eliteholograms.edit`. Running a
> click command elevated would otherwise let anyone who can edit a hologram give themselves
> operator commands through a sign.

Clicking is backed by an invisible `minecraft:interaction` entity placed over the text, so it
needs no client mod. The hitbox is created when the hologram spawns and removed when it
despawns, so a hologram has to be spawned for clicking to work.

## Checking a hologram

`/eh info <id>` reports the display type, and the rotation when the hologram is fixed:

```text
┌─Elite Holograms ──────┐
│ ID: shop_sign
│ Location: 128.50, 71.00, -412.50
│ Lines: 3
│ Display: fixed
│ Rotation: yaw 90.0, pitch 0.0
└─────────────────┘
```

## Permissions

`/eh convert` and `/eh setrotation` both use `eliteholograms.edit`. The `fixed`/`facing` keyword on
the create commands needs no extra permission beyond `eliteholograms.create`. See [[Permissions]].

## Version support

Fixed holograms are available on **NeoForge 1.21.1**, **NeoForge 26.1**, **Forge 1.20.1** and
**Fabric 1.20.1**.

They are **not available on Forge 1.19.2**. The feature is built on `text_display` entities, which
Minecraft did not add until 1.19.4, so there is no way to provide it on 1.19.2. Armor stand
nameplates are billboarded by the client and cannot be pinned to a yaw or pitch, so there is no
approximation either. That edition supports player-facing holograms only.

The commands still exist on 1.19.2 so the command set is identical across every edition:

| Command on Forge 1.19.2 | Behaviour |
| ----------------------- | --------- |
| `/eh setrotation <id> <yaw> [pitch]` | Validates the hologram and the angles, then explains that fixed holograms need 1.19.4+ |
| `/eh convert <id> fixed` | Explains the version requirement; the hologram is left untouched |
| `/eh convert <id> face` | Succeeds as a no-op, since every 1.19.2 hologram is already player-facing |
| `/eh create fixed <id> <text>` | Refuses and explains; nothing is created |
| `/eh create facing <id> <text>` | Creates a normal player-facing hologram, same as omitting the keyword |

Asking for `fixed` never quietly falls back to a player-facing hologram, so a command copied from a
1.20.1 or NeoForge server tells you why it did not work instead of producing something that looks
wrong. The `fixed` and `facing` keywords are also recognised as keywords rather than being absorbed
into the hologram text.

## Notes and limitations

* On an **item hologram**, only the text lines honour the display type. The floating item is
  rendered from an armor stand's head slot, so it looks the same either way.
* A fixed hologram is a different entity type from a facing one, so converting reassigns the
  underlying network entities. This is invisible in normal play but means a converted hologram
  briefly despawns and respawns for anyone watching.
* Fixed holograms do not wrap long lines, matching how nameplates behave.
