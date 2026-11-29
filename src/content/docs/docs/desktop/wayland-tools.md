---
title: Wayland tools
description: The small Wayland tools included for the non-Plasma sessions.
---

These come from Fedora and take about 4 MB together. None of them starts by itself.

## For any session

| Tool | Use |
| --- | --- |
| `wl-copy`, `wl-paste` | Clipboard from the terminal |
| `wlr-randr`, `wdisplays` | Set up displays from the command line or a window |
| `kanshi` | Switch display profiles when you dock (start it from your config) |
| `wl-mirror` | Mirror a display |
| `wtype` | Type text from scripts |
| `wev` | Show key names for shortcuts |

Plasma's display settings only work in Plasma, so use `wlr-randr` or `wdisplays` in the others.

## For configs without Noctalia

| Purpose | Tools |
| --- | --- |
| Launcher | `fuzzel`, `wofi` |
| Notifications | `mako`, `dunst` |
| Logout menu | `wlogout` |
| Wallpaper | `swaybg` |
| Locking and idle | `swaylock`, `swayidle` |
| Night light | `wlsunset`, `gammastep` |
| Brightness and media keys | `brightnessctl`, `playerctl` |
| Screenshot editing | `swappy` |
| Qt theming | `qt6ct` (used once you set `QT_QPA_PLATFORMTHEME=qt6ct`) |

mako and dunst don't start on the first notification, so they can't take over from Plasma or Noctalia. Start the one you want from your compositor config, for example `exec mako` in Sway.
