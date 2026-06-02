# Item Displays

Show floating items as holograms! This feature creates a floating item with optional text lines below it.

## Creating an Item Hologram

```
/eh createitem <id> <item> [text1|text2|text3...]
```

- **id**: Unique hologram ID.
- **item**: Minecraft item ID (e.g., `diamond_sword`, `minecraft:golden_apple`).
- **text**: Optional text lines separated by `|`.

## Examples

### Basic Shop Item
```
/eh createitem shop_sword diamond_sword &6&lLegendary Sword|&7Price: &a$500
```

### Reward Showcase
```
/eh createitem reward nether_star &d&lDaily Reward|&7Login to claim!
```

### Modded Items
You can use items from other mods:
```
/eh createitem reactor mekanism:fission_reactor_casing &bFission Reactor
```

## Editing Item Holograms

Item holograms function like regular holograms for text manipulation. You can add, set, or animate lines below the item.

```
/eh addline shop_sword &7Limited time offer!
/eh animateline shop_sword 2 2 &c&lSALE!|&e&lBUY NOW!
```

## Notes
- The item is displayed in the head slot of an invisible armor stand.
- The item stays floating slightly above the text lines.

See also: [[Animations]], [[Formatting]], and [[Placeholders]].

