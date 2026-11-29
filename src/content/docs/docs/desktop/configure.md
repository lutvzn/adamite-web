---
title: Configure a session
description: Copy Adamite's default compositor configs and make them your own.
---

Each session uses Adamite's default config until you create your own. From then on, image updates no longer change it.

| Session | Default | Your copy |
| --- | --- | --- |
| Hyprland | `/etc/xdg/hypr/hyprland.lua` | `~/.config/hypr/hyprland.lua` |
| niri | `/etc/niri/config.kdl` | `~/.config/niri/config.kdl` |
| Sway | `/etc/sway/config` | `~/.config/sway/config` |
| labwc | `/etc/xdg/labwc/rc.xml` and `autostart` | `~/.config/labwc/` |

## Copy a default

```bash
# Hyprland
mkdir -p ~/.config/hypr && cp /etc/xdg/hypr/hyprland.lua ~/.config/hypr/

# niri
mkdir -p ~/.config/niri && cp /etc/niri/config.kdl ~/.config/niri/

# Sway
mkdir -p ~/.config/sway && cp /etc/sway/config ~/.config/sway/

# labwc
mkdir -p ~/.config/labwc && cp /etc/xdg/labwc/rc.xml ~/.config/labwc/
```

`cp` replaces a file that is already there, so back up your own config first.

labwc looks up `rc.xml` and `autostart` separately. Copying only `rc.xml` keeps Adamite's autostart.

:::caution
Config formats change between releases. When a compositor is updated, compare your copy with the new default.
:::

## Noctalia

Noctalia has no system-wide config, so Adamite's is copied to `~/.config/noctalia` at login if that folder is missing or empty. If you already have one, switch to Adamite's with:

```bash
mv ~/.config/noctalia ~/.config/noctalia.bak
cp -r /usr/share/adamite/noctalia ~/.config/noctalia
```

Changes you make in Noctalia's settings are stored in `~/.local/state/noctalia/settings.toml` and win over this folder.

## foot

Your own `~/.config/foot/foot.ini` replaces `/etc/xdg/foot/foot.ini`.

## fastfetch

To change its label colour, copy `/etc/xdg/fastfetch/config.jsonc` to `~/.config/fastfetch/` and edit `display.color`.
