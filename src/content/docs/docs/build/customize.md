---
title: Customize the image
description: Build your own version of Adamite with a Containerfile.
---

Adamite is built from one `Containerfile`. Anything you would install or change in a Fedora container works here too.

## Get the source

```bash
git clone https://github.com/lutvzn/adamite.git
cd adamite
```

To start from stock Anatase instead, use the [upstream template](https://github.com/anatase-org/template).

## Choose a base

| Base | Use it to |
| --- | --- |
| `i.anatase.org/anatase:stable` | Extend Anatase, with Plasma |
| `i.anatase.org/base:stable` | Bring a different desktop. It is Anatase without KDE. |

## Add a package

Put your steps before the final cleanup:

```dockerfile
RUN dnf -y install --setopt=install_weak_deps=False btop
```

Keep the cleanup as the last step, because bootc relies on it:

```dockerfile
RUN rm -rf /var && \
    mkdir -p /var/tmp
```

## Test a build

This builds the image without changing your system:

```bash
podman build --pull=always -f Containerfile -t localhost/adamite-test .
```

## Use it

On an Anatase system, this builds the image and switches to it. Run it again from time to time to get the latest versions.

```bash
./update.sh
```

:::caution
`update.sh` changes the running system and needs root. Run it in a host terminal, not in a Space. If your IDE is in a Space, open the folder in a host terminal and run it there.
:::
