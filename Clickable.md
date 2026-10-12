# Clickable Holograms

A hologram can run a command when a player right-clicks it. Use it for warp signs, shop buttons,
quest turn-ins, rule confirmations, or anything that used to need a sign and a pressure plate.

Clicking works on **both fixed and player-facing holograms**. Unlike the settings on
[[FixedHolograms]], it is not tied to a display type.

## Command

```text
/eh click <id> set <command...>
/eh click <id> console <command...>
/eh click <id> none
```

* `set` runs the command **as the clicking player**, with that player's own permissions.
* `console` runs the command **elevated**, with server permissions, but still positioned on the clicking player.
* `none` turns clicking off again.

The command is written without a leading slash. `%player%` anywhere in it is replaced with the
clicking player's name.

## Examples

Warp a player somewhere they could not normally teleport to:

```text
/eh click warp_sign console tp %player% 100 64 -200
```

Let a player trigger something they already have permission for:

```text
/eh click shop_sign set trigger openshop
```

Grant a starter kit on first click:

```text
/eh click kit_sign console give %player% minecraft:stone_pickaxe 1
```

Stop a hologram being clickable:

```text
/eh click warp_sign none
```

## `set` vs `console`

This is the important distinction on a public server.

| | Runs as | Permission needed to set it up | Use for |
| --- | --- | --- | --- |
| `set` | the clicking player | `eliteholograms.edit` | commands the player can already run |
| `console` | the server | `eliteholograms.admin` | warps, kits, anything players cannot run themselves |

> **`console` deliberately requires `eliteholograms.admin`.** It runs with server permissions, so
> if it used the `eliteholograms.edit` node instead, anyone trusted to write hologram text could
> attach `op <themselves>` to a hologram and click it. Keep `eliteholograms.admin` limited to
> administrators you trust with the console itself. See [[Permissions]].

## How It Works

Clicking is backed by an invisible `minecraft:interaction` entity placed over the hologram's text.
That is a real, inert vanilla entity (no AI, no ticking, no collision, nothing rendered), and it
makes the normal interaction events fire on their own. This is why clickable holograms need **no
client mod** and behave the same on Forge, NeoForge and Fabric.

A few consequences worth knowing:

* The hitbox is created when the hologram spawns for a player and removed when it despawns, so a
  hologram has to be **in range** for clicking to do anything.
* The hitbox is sized from the longest line and the number of lines, then clamped, so a very long
  line does not create a box players bump into from across the room. It is an approximation, because the
  font lives on the client, so the server cannot measure the text exactly.
* Hitboxes are **never saved to the world**. They are rebuilt on demand, so they cannot accumulate
  in your region files, and one left behind by an older build is cleaned up when it is next
  clicked.
* There is a short cooldown per player, so holding right-click does not fire the command repeatedly.

## Permission

Setting up a click with `set` or clearing it with `none` uses `eliteholograms.edit`. Setting up a
`console` click uses `eliteholograms.admin`. **Clicking** a hologram needs no permission at all -
any player can click it, which is the point.

## Version Support

Clickable holograms are available on every edition **except Forge 1.19.2**. The
`minecraft:interaction` entity was added in Minecraft 1.19.4 and there is no packet-only
substitute, so that edition has no `/eh click` command.

| Edition | Clickable |
| --- | --- |
| Forge 1.19.2 | No |
| Forge 1.20.1 | Yes |
| Fabric 1.20.1 | Yes |
| NeoForge 1.21.1 | Yes |
| NeoForge 26.1 | Yes |
| NeoForge 26.2 | Yes |

## Notes and Limitations

* The click command persists across restarts, for regular and scoreboard holograms alike.
* Deleting a hologram removes its click command and hitbox.
* The command runs from the **clicking player's** command source, so `@s` is that player and
  relative coordinates (`~ ~ ~`) resolve at them, not at the hologram. `console` mode keeps the
  same source and only raises its permission level, so `@s`, `~ ~ ~` and `%player%` all still
  refer to the player who clicked.
* If a click does nothing, check that you are in range and that the command works when you run it
  yourself from the console. See [[Troubleshooting]].
