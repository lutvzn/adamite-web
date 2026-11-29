---
title: What is Adamite?
description: Adamite is a bootable Linux image built on Anatase.
---

Adamite is a custom Linux image built on [Anatase](https://anatase.org), which is based on Fedora. It is a bootable container image: the whole operating system is delivered as one image, updated as one image, and can be rolled back as one image.

It starts from `i.anatase.org/anatase:stable` and adds:

- [Four Wayland sessions](/docs/desktop/sessions/) next to Plasma: Hyprland, niri, Sway and labwc, all running the [Noctalia](https://noctalia.dev) shell.
- [Homebrew behind brew-proxy](/docs/software/homebrew/), so your own processes can't change brew's binaries.
- [Extra apps](/docs/software/apps/): foot, Brave Origin, NetBird, and an `ffmpeg` that encodes H.264 and H.265.
- [Its own look](/docs/desktop/appearance/): turquoise Plasma themes, dark and light, shared with the other sessions.

Plasma stays the default session. To see what is changed and what is left alone, read [Differences from Anatase](/docs/start/differences/).

## What the project aims for

1. **Security.** SELinux stays enforcing, the firewall stays on, and signature checks stay on. Every package from outside Fedora is checked against a [pinned key](/docs/reference/package-sources/).
2. **Performance.** Few layers, no unneeded background services, and no packages that repeat what Anatase already ships.
3. **Simplicity.** One readable `Containerfile`, with a comment explaining each step.

## Where to go next

- On Anatase already? [Switch to Adamite](/docs/start/install/).
- Want your own version? [Customize the image](/docs/build/customize/).
