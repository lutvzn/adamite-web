---
title: Extra apps
description: The apps Adamite adds to Anatase.
---

## foot

[foot](https://codeberg.org/dnkl/foot) is a lightweight Wayland terminal, from the Fedora repos. It is the default terminal in Hyprland, niri, Sway and labwc.

## Brave Origin

[Brave Origin](https://brave.com/origin/linux/) comes from Brave's RPM repo and updates with the image.

It always uses KWallet, so saved passwords and logins carry over between Plasma and the other sessions. Chromium-based browsers only choose KWallet on their own under Plasma. Passing `--password-store` yourself still wins.

## ffmpeg

`ffmpeg` and `ffprobe` include H.264 and H.265 encoding (x264, x265), AV1, VP9 and Opus, with VA-API, NVENC and Vulkan hardware acceleration.

Fedora's build leaves out H.264 and H.265, so this one comes from [adamite-pkgs](https://github.com/lutvzn/adamite-pkgs). Its libraries are a private copy in `/usr/lib64/ffmpeg-full` that only those two programs use, so Anatase's own ffmpeg libraries are unchanged.

## More

- [Homebrew](/docs/software/homebrew/)
- [NetBird](/docs/software/netbird/)
- [Wayland tools](/docs/desktop/wayland-tools/)
