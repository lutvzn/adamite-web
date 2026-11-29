---
title: Homebrew
description: How Homebrew works behind brew-proxy on Adamite.
---

Adamite ships [Homebrew](https://brew.sh/) with [brew-proxy](https://codeberg.org/HastD/brew-proxy), set up the same way as [secureblue](https://secureblue.dev). It is set up on first boot.

## Why a proxy

`/home/linuxbrew` belongs to a dedicated `linuxbrew` user. When you run `brew`, the command is passed to a sandboxed daemon that runs as that user. Your own processes can't change brew's binaries.

## Which commands ask for a password

| Command | Admin authentication |
| --- | --- |
| `brew list`, `brew info`, `brew search` | Never |
| `brew update`, `brew upgrade`, `brew cleanup` | Yes, unless you are in the `brewadmin` group |
| `brew install`, `brew uninstall` | Always |

To join the `brewadmin` group:

```bash
sudo usermod -aG brewadmin $USER
```

Log out and back in afterwards.

For several changes in a row, open a shell as the `linuxbrew` user:

```bash
run0 -u linuxbrew
```

## Updates

`brew-update.timer` and `brew-upgrade.timer` keep Homebrew and its packages updated.
