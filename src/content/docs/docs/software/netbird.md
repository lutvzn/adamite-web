---
title: NetBird
description: Join a NetBird network from Adamite.
---

[NetBird](https://netbird.io/) is a mesh VPN built on WireGuard. `netbird.service` is already enabled, so you only need to join your network:

```bash
netbird up
```

Settings such as a self-hosted management URL go in `/etc/sysconfig/netbird`. That file is only readable by root.

The GTK tray app (`netbird-ui`) isn't included. NetBird updates with the image.

If you don't use it, turn the service off:

```bash
sudo systemctl disable --now netbird.service
```
