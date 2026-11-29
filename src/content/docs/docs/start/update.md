---
title: Update and roll back
description: How Adamite updates, and how to return to the previous version.
---

## Automatic updates

Anatase's updater works on Adamite too. It picks up new images and handles updates for you.

## Update by hand

```bash
sudo bootc update
```

Restart to use the new version.

`bootc update` follows the image you are on. It doesn't change the image reference, so to follow a different image use `bootc switch`.

## Roll back

If an update causes trouble, return to the previous version and restart:

```bash
sudo bootc rollback
```

## What updates with the image

Everything in the image updates together, including Brave Origin and NetBird. They don't update through `dnf`, because their repositories aren't kept in the image.

Homebrew packages are separate. `brew-update.timer` and `brew-upgrade.timer` keep them up to date.
