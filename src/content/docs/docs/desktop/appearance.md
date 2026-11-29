---
title: Appearance
description: Adamite's colours, themes and logo.
---

The accent colour is the logo's turquoise, `#40e0d0`, with the darker `#0c6e66` on light backgrounds.

## Plasma

There are two global themes, Adamite and Adamite Light, with colour schemes based on Breeze's. Adamite (dark) is the default. Both use KDE's Scarlet Tree wallpaper unless you set your own, and so do the lock and login screens.

If you never picked a theme yourself, Plasma switches to Adamite at your next login, and back to Anatase's if you return to stock Anatase. Anatase's themes are still in System Settings.

The login screen uses the Adamite theme. Settings you applied to it yourself still win.

## Hyprland, niri, Sway and labwc

The default configs share one look:

- 10 px gaps
- 2 px turquoise border around the focused window, dark grey around the rest
- 12 px rounded corners and soft shadows, except in Sway, which can't draw them
- Title bars only in labwc

In Hyprland, Sway and labwc, Noctalia's colours apply instead once you enable that compositor's template in Noctalia's settings. Sway picks them up on reload (<kbd>Super+Shift+C</kbd>) and labwc after `labwc -r`.

## Noctalia and foot

Noctalia has a full-width bar, the Scarlet Tree wallpaper and an "Adamite" palette, dark and light. foot uses the same terminal colours.

## Logo

The bipyramid logo and the wordmark are in [`res/branding/`](https://github.com/lutvzn/adamite/tree/main/res/branding) as SVG and PNG. The wordmark's lettering is outlined from [Cantarell](https://gitlab.gnome.org/GNOME/cantarell-fonts) (OFL).
