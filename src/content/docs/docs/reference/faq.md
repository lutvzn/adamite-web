---
title: Frequently asked questions
description: Common questions about Adamite.
---

## Can I switch desktops without reinstalling?

Yes. You can rebase between desktop environments, and apart from secrets you should have few problems. If you run into one when rebasing back to KDE, [open an issue](https://github.com/lutvzn/adamite/issues).

## Will I lose my saved logins?

Not between Anatase and Adamite with Plasma, or between Adamite's own sessions, since all of them use KWallet.

You do lose them when you move to an image with a different secret manager. The [example desktops](/docs/build/desktops/) use oo7, which isn't ready for KDE yet. That affects browser logins and IDE credentials, such as the GitHub login in VS Code. Between the examples, your secrets are kept.

## Is there a "Return to Gamemode" shortcut on the base image?

No. That shortcut and the autologin settings in Handheld Daemon are specific to KDE. You can set your desktop environment to log in to Gamemode automatically.

## Why can't I choose a session in GNOME?

GNOME only offers the session menu, the gear at the bottom right, if your account has a password. Otherwise it logs in automatically. This is a GNOME issue.

## Why does my boot menu still say Anatase?

Existing boot entries can keep the old name. The early boot splash can also show Anatase's logo, since the initramfs isn't rebuilt.

## Does `bootc update` move me to a renamed image?

No. It follows the reference you are on. Use `bootc switch` to change it.

## Is Adamite an official Anatase image?

No. It is a separate project built on Anatase. Report Adamite problems in [its own issue tracker](https://github.com/lutvzn/adamite/issues).
