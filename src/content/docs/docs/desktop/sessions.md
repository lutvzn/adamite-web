---
title: Sessions
description: Plasma, Hyprland, niri, Sway and labwc on Adamite.
---

Choose a session on the login screen. Plasma is the default.

| Session | How windows are arranged |
| --- | --- |
| Plasma | KDE's full desktop, with floating windows |
| Hyprland | Dynamic tiling: each new window splits the space of another |
| niri | Scrollable tiling: windows sit in columns on an endless strip |
| Sway | Manual tiling, compatible with i3 |
| labwc | Stacking: floating windows with title bars |

## Noctalia

Hyprland, niri, Sway and labwc all run the [Noctalia](https://noctalia.dev) shell. It provides the bar, launcher, notifications, wallpaper, clipboard history, night light, idle handling and lock screen.

- With Hyprland and niri, `noctalia.service` starts it. It also works with those compositors' own default configs. If your config starts `noctalia` too, the service skips itself.
- Sway and labwc don't start a systemd session, so Adamite's default configs start Noctalia. Keep that line if you write your own.
- Noctalia never starts in Plasma.

## Shared behaviour

- KWallet unlocks with your login password, so Brave and other apps find their saved passwords.
- KDE apps such as Dolphin use Adamite Dark. A KDE colour scheme you saved, or your own `QT_QPA_PLATFORMTHEME`, still wins.
- Screen sharing works in all of them. Hyprland uses its own portal, while Sway and labwc use xdg-desktop-portal-wlr.
- Xwayland Video Bridge only starts in Plasma. Elsewhere its hidden window would be tiled and take up half the screen.

## Where they come from

Noctalia, niri, Sway and labwc come from Fedora. Hyprland isn't in Fedora, so it is built from pinned upstream sources in [adamite-pkgs](https://github.com/lutvzn/adamite-pkgs). That build leaves out hyprpm (plugins) and Hyprland's 48 MB of default wallpapers.
