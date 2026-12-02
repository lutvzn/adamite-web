---
title: Overview
description: Adamite is a bootable Linux image built on Anatase.
---

Adamite is a bootable Fedora image based on [Anatase](https://anatase.org). You update or roll back the operating system as a whole with `bootc`.

Adamite keeps Plasma as the default and adds:

- [Hyprland, niri, Sway and labwc](/docs/desktop/sessions/) with the [Noctalia](https://noctalia.dev) shell.
- [Homebrew through brew-proxy](/docs/software/homebrew/), which runs brew commands under a dedicated user.
- [foot, Brave Origin and ffmpeg](/docs/software/apps/) with H.264 and H.265 encoding, plus [NetBird](/docs/software/netbird/).
- [Light and dark Plasma themes](/docs/desktop/appearance/), with the same palette in Noctalia.

SELinux remains enforcing and the firewall stays on. The build checks third-party RPMs against [pinned signing keys](/docs/reference/package-sources/).

## Install or build

- [Switch an existing Anatase system to Adamite](/docs/start/install/).
- [Build a custom image](/docs/build/customize/).
- [Compare Adamite with Anatase](/docs/start/differences/).
