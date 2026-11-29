---
title: Differences from Anatase
description: What Adamite changes on top of Anatase and what stays the same.
---

Adamite is meant to stay compatible with Anatase, so you can switch between the two.

## Changed

| Area | Adamite |
| --- | --- |
| Name | System Settings and `fastfetch` show "Adamite". |
| Logo | A faceted bipyramid in the launcher, About System, the Plasma splash, Steam's update screen and `fastfetch`. |
| Plasma theme | Adamite (dark) is the default. Anatase's themes are still in System Settings. |
| Wallpaper | KDE's Scarlet Tree, also on the lock and login screens. |
| Sessions | Hyprland, niri, Sway and labwc are added next to Plasma. |
| Shell | Interactive sessions stay in Bash instead of switching to zsh. |
| Services | NetBird and the Homebrew setup and update units are enabled. |

## The same

- The kernel, drivers, Gamemode, Handheld Daemon and updater come from Anatase.
- Plasma is the default session and KWallet is the secret manager.
- `ID=anatase` in `/usr/lib/os-release`. Only `NAME` and `PRETTY_NAME` change, so anything that checks for Anatase, including Steam and the updater, still works.
- Anatase's own ffmpeg libraries. Adamite's `ffmpeg` uses a private copy.

## Where you can still see Anatase

Existing boot entries can still say Anatase. The early boot splash can still show its logo, since the initramfs isn't rebuilt.
