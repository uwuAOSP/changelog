---
version: "17.0.100"
date: "2026-09-26"
---

<!--
SPDX-FileCopyrightText: 2026 uwuAOSP contributors
SPDX-License-Identifier: MIT
-->

The first uwuAOSP 17.0 milestone retains all features from 16.2. Version 16.2 reached end of life, but fixes and backports from 17.0 are still welcome.

### System and interface

- Status bar lyrics now support word-by-word timing, custom lyrics sources, and a uwuAOSP-hosted lyrics API.
- Added a desktop mode for external displays.
- Added clipboard access controls. You can enable access prompts in Settings.
- Added the option to switch the system icon pack to PUI.
- Added split Quick Settings. To restore the traditional layout, go to Settings → Notifications → Notifications and Quick Settings and select the combined layout.
- Refined the About device screen.
- Added custom font support.

### Launcher

- Launcher3 added grid, icon, and search settings, including the option to choose a home screen icon pack.
- Some launcher features were inspired by or ported from Lawnchair.

### Build and bringup

- Introduced Uni to improve build scheduling and incremental builds. Release testing found about a 30% reduction in clean build time, and Uni was also optimized for build hosts with 16 or 32 GB of RAM.
- Introduced Runa, a Ninja-based build executor that adjusts job concurrency to reduce memory pressure.
- Rewrote the kernel build workflow in Go, enabling Soong-only builds.
- Added uwuCLI, which guides you through adapting a LineageOS device tree with interactive prompts. See the [bringup guide](https://uwuaosp.uwuniverse.org/en/building/bringup.html).
- When building this historical release, follow the manifest repository's instructions: use `uni` instead of `m` and `uni otapackage` to build OTA packages. Do not use `mka` or `mka bacon`. Development branches may be unstable.
