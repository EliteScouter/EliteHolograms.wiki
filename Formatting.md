# Text Formatting & Colors

EliteHolograms supports **MiniMessage** formatting tags for gradients, hex colors, and more! This allows for beautiful, colorful displays.

## Gradient Text
Create color gradients on your holograms!

```
/eh create gradient1 <gradient:#FF6B35:#F7931E>VIP SHOP</gradient>
/eh create rainbow <rainbow>✦ PREMIUM SERVER ✦</rainbow>
```

### Common Gradient Combinations

**Fire Effect (Orange → Red)**
```
<gradient:#FF6B35:#FF0000>Fire Zone</gradient>
```

**Ocean Effect (Blue → Cyan)**
```
<gradient:#0066CC:#00FFFF>Ocean Area</gradient>
```

**Sunset Effect (Pink → Orange → Yellow)**
```
<gradient:#FF1493:#FF6B35:#FFD700>Sunset View</gradient>
```

## Colors

### Hex Colors
```
/eh create hex <color:#FF5555>Custom Hex Color</color>
```

### Named Colors
```
<red>Red text</red>
<blue>Blue text</blue>
<green>Green text</green>
```

### Rainbow
```
/eh create rainbow <rainbow>✦ RAINBOW TEXT ✦</rainbow>
```

## Mixing Legacy & Modern Formatting
Both legacy `&` codes and MiniMessage tags work on the same line:

```
/eh create welcome &bWelcome <gradient:gold:yellow>%player%</gradient> &bto the server!
```

## Tips
1. **Gradients look best on longer text** - short text won't show smooth transitions.
2. **Use hex colors** for precise control: `<gradient:#FF6B35:#F7931E>`
3. **Mix syntaxes freely** - one line can have `&` codes and `<gradient>` tags.

## Full Documentation
For advanced MiniMessage features, see the [Adventure MiniMessage Documentation](https://docs.adventure.kyori.net/minimessage/format.html).

