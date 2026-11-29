---
title: Switch to Adamite
description: Move an Anatase system to Adamite with bootc, and how to go back.
---

You can switch an Anatase system to Adamite without reinstalling. If you don't have Anatase yet, follow its [installation guide](https://docs.anatase.org/basics/install) first.

## Switch

```bash
sudo bootc switch ghcr.io/lutvzn/adamite
```

Then restart. Run the command in a terminal on the host, not inside a Space.

At your next login, Plasma changes to the Adamite theme unless you picked a theme yourself. Files in your home folder stay where they are.

Check which image you are running with:

```bash
sudo bootc status
```

## Go back

To return to the deployment you had before the switch, roll back and restart:

```bash
sudo bootc rollback
```

To follow stock Anatase again, switch to it and restart:

```bash
sudo bootc switch i.anatase.org/anatase:stable
```

If you picked an Adamite theme in Plasma yourself, choose another one after going back, since Anatase doesn't include Adamite's.

:::note
Plasma on Anatase and on Adamite both use KWallet, so your saved passwords carry over. Moving to an image with a different secret manager is another matter: see the [FAQ](/docs/reference/faq/#will-i-lose-my-saved-logins).
:::
