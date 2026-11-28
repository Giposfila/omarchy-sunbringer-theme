# Sunbringer

A black-and-blue Omarchy theme made for the two included wallpapers. Near-black
surfaces, cobalt borders, icy white text, and a deep blue selection color.
Terminal errors, warnings, and successes retain distinct colors.

![Sunbringer desktop preview](sunbringer.webp)

The screenshot shows Sunbringer in a real desktop session with Neovim, btop,
a terminal, and the file manager. Window arrangement and transparency settings
are personal desktop customizations and are not installed by this theme.

## Install

```bash
omarchy theme install https://github.com/Giposfila/omarchy-sunbringer-theme.git
```

Omarchy installs and applies the theme as `sunbringer`.

## Install locally

From this repository directory, register the checkout as a user theme:

```bash
mkdir -p "$HOME/.config/omarchy/themes"
ln -s "$PWD" "$HOME/.config/omarchy/themes/sunbringer"
omarchy theme set sunbringer
```

The symlink command expects `sunbringer` to be unused. After editing the palette,
apply `omarchy theme set sunbringer` again. Cycle the included wallpapers with:

```bash
omarchy theme bg next
```

## Theme format

Built against the installed Omarchy 4.5.0 theme format. `colors.toml` is the
palette; Omarchy's built-in templates generate terminal, editor, shell, browser,
and other application configs. `icons.theme` selects Yaru-blue. The gradient in
`hyprland_active_border` also carries through to the generated shell borders.
No application scripts or template overrides are needed.

| Role | Color |
| --- | --- |
| Background | `#080b12` |
| Raised surface | `#111b2e` |
| Accent | `#4584ff` |
| Border gradient end | `#244bd6` |
| Text | `#dce6f5` |
| Selection | `#173564` |

The layout follows the installed Omarchy theming guide and stock themes in
`/usr/share/omarchy/themes/`. The palette was checked using Omarchy's actual
template generator in a temporary home directory, without applying the theme
to the running desktop during validation.

## Wallpapers

![Blue banner wallpaper](backgrounds/01-blue-banner.jpg)

![Blue portrait wallpaper](backgrounds/02-blue-portrait.jpg)

## Wallpaper credits

The supplied JPEGs are preserved without modification, under descriptive names:

- `01-blue-banner.jpg`: originally `wallpaperflare.com_wallpaper.jpg`.
  The artwork visibly credits **Iriza_katou**.
- `02-blue-portrait.jpg`: originally `wallpaperflare.com_wallpaper(1).jpg`.
  Artist information was not supplied.

Wallpaper rights remain with their respective owners; no redistribution license
was supplied with the images. The MIT license below applies to the original
theme configuration and documentation only, and excludes `backgrounds/`.
