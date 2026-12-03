# Basileous for btop

Dark and light [Basileous](https://basileous.com) colour themes for [btop](https://github.com/aristocratos/btop).

## Install

```sh
git clone https://github.com/afterdamage/basileous-btop /tmp/basileous-btop
mkdir -p ~/.config/btop/themes
cp /tmp/basileous-btop/themes/*.theme ~/.config/btop/themes/
```

Then pick the theme in btop: press `Esc`, open **Options**, and change **Color theme** to `basileous-dark` or `basileous-light`.

Or set it in `~/.config/btop/btop.conf`:

```
color_theme = "basileous-dark"
```

To let your terminal's background show through instead, set `theme_background = False` in the same file.

## Palette

| Name      | Dark      | Light     |
|-----------|-----------|-----------|
| Stain (background) | `#150c0d` | `#f8f3f3` |
| Foreground | `#eee6e8` | `#1c1415` |
| Oxblood (selection) | `#3f1820` | `#f2d0d6` |
| Blood     | `#ff4d6d` | `#d6234a` |
| Ember     | `#ff8a4c` | `#b84a0a` |
| Absinthe  | `#a6f26b` | `#3f7d08` |
| Gold      | `#ffd166` | `#946500` |
| Sapphire  | `#6cb6ff` | `#1c66cc` |
| Rose      | `#ff6ac1` | `#c2288a` |
| Glacier   | `#4de8e0` | `#087a75` |
| Amethyst  | `#b48cff` | `#7c4ddb` |

## License

[MIT](LICENSE)
