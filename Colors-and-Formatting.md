# Colors and Formatting

Super Insane Shop supports legacy Minecraft color codes, six-digit HEX colors, and gradients.

Colors can be used in:

- Messages and the message prefix
- GUI titles and GUI item text
- Shop hologram title, buy-price, sell-price, and stock lines
- Custom hologram styles entered through the management GUI

## Legacy colors

| Code | Color | Code | Color |
|---|---|---|---|
| `&0` | Black | `&8` | Dark Gray |
| `&1` | Dark Blue | `&9` | Blue |
| `&2` | Dark Green | `&a` | Green |
| `&3` | Dark Aqua | `&b` | Aqua |
| `&4` | Dark Red | `&c` | Red |
| `&5` | Dark Purple | `&d` | Light Purple |
| `&6` | Gold | `&e` | Yellow |
| `&7` | Gray | `&f` | White |

Example:

```text
&6Super Insane Shop &8> &fWelcome!
```

## Formatting codes

| Code | Effect |
|---|---|
| `&k` | Obfuscated text |
| `&l` | Bold |
| `&m` | Strikethrough |
| `&n` | Underline |
| `&o` | Italic |
| `&r` | Reset color and formatting |

Example:

```text
&e&lImportant:&r &fRestocked now!
```

## HEX colors

HEX colors must contain exactly six hexadecimal characters. The following formats are accepted:

```text
&#55ff55Green text
<#55ff55>Green text
#55ff55
```

For configuration messages, place the color immediately before the text:

```yaml
messages:
  shop-created: '&#55ff55Shop created.'
  shop-removed: '<#ff5555>Shop removed.'
```

The bare `#55ff55` form is especially useful when the in-game custom hologram editor asks for a color style.

## Gradients

A full gradient in `config.yml` uses this form:

```text
<gradient:#55ff55:#ffffff>Your Text</gradient>
```

Example:

```yaml
messages:
  prefix: '<gradient:#55ff55:#ffffff>Super Insane Shop</gradient> &8> &f'
```

Gradients can contain more than two stops:

```text
<gradient:#ff5555:#ffff55:#55ff55>Rainbow Market</gradient>
```

The plugin blends the supplied colors across the visible characters.

## Change hologram colors in game

1. Look at the shop and run `/sis manage`.
2. Select a listing.
3. Choose the color control for **Title**, **Buy Price**, **Sell Price**, or **Stock Level**.
4. Select a preset color or click **Custom HEX / Gradient**.
5. Type a supported style in chat.

Accepted custom-style examples include:

```text
&a
green
#55ff55
&#55ff55
<#55ff55>
<gradient:#55ff55:#ffffff>
gradient:#55ff55:#ffffff
```

When entering a custom hologram style, the plugin applies the style to the entire selected line. You do not need to type the line's actual text.

Special responses:

- Type `reset` to restore that line's default preset.
- Type `cancel` to leave the current style unchanged.

Default hologram line colors are:

| Line | Default |
|---|---|
| Title | Gold |
| Buy Price | Green |
| Sell Price | Yellow |
| Stock Level | Aqua |

## YAML tips

Keep colored values inside single quotes. This prevents YAML from treating `#` as the start of a comment and protects strings containing colons.

Correct:

```yaml
shop-created: '<gradient:#55ff55:#ffffff>Shop created!</gradient>'
```

Avoid:

```yaml
shop-created: #55ff55Shop created!
```

## Common mistakes

- HEX values must have exactly six digits: `#fff` is not accepted; use `#ffffff`.
- A gradient needs at least two valid HEX colors.
- Close gradients in configuration text with `</gradient>`.
- Super Insane Shop supports the documented color syntax; unrelated MiniMessage tags are not guaranteed to work.
- Restart the server after editing `config.yml` so the new values are loaded.
