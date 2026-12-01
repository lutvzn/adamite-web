---
title: Package sources
description: Where each package in Adamite comes from and which key it is checked against.
---

Most packages come from Anatase or Fedora. The few from elsewhere are checked against a key stored in the repo's [`keys/`](https://github.com/lutvzn/adamite/tree/main/keys) folder. For each of these sources:

- Signature checks are on.
- The repo is limited to the package names Adamite needs.
- The repo is only used during the build and isn't kept in the image.

| Packages | Source | Key |
| --- | --- | --- |
| `homebrew`, `brew-proxy` | secureblue's COPR | `secureblue-copr.gpg` |
| `brave-origin` | Brave's RPM repo | `brave.gpg` |
| `netbird` | NetBird's RPM repo | `netbird.gpg` |
| Hyprland and its libraries, `ffmpeg-full` | [adamite-pkgs](https://github.com/lutvzn/adamite-pkgs) | `lutvzn-packages.gpg` |

For NetBird and adamite-pkgs, the repo metadata is checked as well as the packages.

## Fingerprints

```text
secureblue-copr.gpg   FEE4 CA50 D940 42B7 D9C4  2B8D 33CC 2522 E091 26A6
brave.gpg             DBF1 A116 C220 B8C7 164F  9823 0686 B784 2003 8257
                      47D3 2A74 E9A9 E013 A4B4  926C 68D5 13D3 6A73 CD96
                      B2A3 DCA3 50E6 7256 740D  F904 DE4E C67B E4B0 DCA0
netbird.gpg           AA9C 09AA 9DEA 2F58 112B  40DF DFFE AB2F D267 A61F
lutvzn-packages.gpg   A7CC 0893 6B30 B427 873E  2B2D 15DF 8D57 EA7D 3A64
```

Check them yourself in a clone of the repo:

```bash
gpg --show-keys --with-fingerprint keys/*.gpg
```

## The image itself

The image is built on GitHub Actions and published to `ghcr.io/lutvzn/adamite`, which is also served as `i.adamite.org/adamite`. It carries the commit it was built from in the `org.opencontainers.image.revision` label:

```bash
skopeo inspect --no-tags docker://i.adamite.org/adamite \
  | jq -r '.Labels["org.opencontainers.image.revision"]'
```

The build workflow doesn't sign the published image.
