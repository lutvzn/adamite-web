---
title: Build on GitHub
description: Build and publish your own Adamite image with GitHub Actions.
---

1. Fork [lutvzn/adamite](https://github.com/lutvzn/adamite).
2. In your fork, open **Actions > Build Custom Image > Run Workflow**. The image is uploaded to `ghcr.io/<your-username>/adamite`.
3. Switch to it and restart:

   ```bash
   sudo bootc switch ghcr.io/<your-username>/adamite
   ```

The automatic updater then follows your image.

## Change the workflow

Edit [`build.yml`](https://github.com/lutvzn/adamite/blob/main/.github/workflows/build.yml) to rename the image, build on pushes, or build on a schedule.

A build is skipped when neither the Anatase version nor your commit has changed.

If you rename the image, run `bootc switch` again on each system. `bootc update` doesn't change the image reference.

:::caution
Images on GHCR can be public. Don't put passwords, tokens, keys or personal data in the image. Anatase's logos may only be redistributed under its [logo license](https://github.com/anatase-org/anatase/blob/master/cards/base/identity/COPYING).
:::
