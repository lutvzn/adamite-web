---
title: Other desktops
description: Example Containerfiles for GNOME, Cosmic, Cinnamon, XFCE and niri.
---

The [`examples/`](https://github.com/lutvzn/adamite/tree/main/examples) folder has Containerfiles for other desktops. They start from `i.anatase.org/base:stable`.

| Desktop | Known limits |
| --- | --- |
| [GNOME](https://github.com/lutvzn/adamite/blob/main/examples/gnome.Containerfile) | You can only choose a session if your account has a password. |
| [Cosmic](https://github.com/lutvzn/adamite/blob/main/examples/cosmic.Containerfile) | The first boot dialog doesn't scale on handhelds, so you need an external display. |
| [Cinnamon](https://github.com/lutvzn/adamite/blob/main/examples/cinnamon.Containerfile) | See LightDM below. |
| [XFCE](https://github.com/lutvzn/adamite/blob/main/examples/xfce.Containerfile) | See LightDM below. |
| [niri](https://github.com/lutvzn/adamite/tree/main/examples/niri) | |

## LightDM

Cinnamon and XFCE use LightDM as their login screen. On handhelds it has several problems:

- It ignores the panel rotation, so the Steam Deck's login screen is turned 90 degrees, as it is on other portrait panels.
- Rotating the screen breaks the touchscreen.
- Leaving Gamemode gives a black screen.
- There is no virtual keyboard, so you can't log in without a physical one.

## Build an example

```bash
podman build --pull=always -f examples/gnome.Containerfile -t localhost/adamite-gnome .
```
