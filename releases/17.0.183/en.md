---
version: "17.0.183"
date: "2026-11-28"
---

<!--
SPDX-FileCopyrightText: 2026 uwuAOSP contributors
SPDX-License-Identifier: MIT
-->

### Infrastructure

- Added automatic glob support to the build system. When meow is the build executor, Soong passes glob arguments through to runa unchanged, so adding or removing files usually no longer triggers reanalysis of `Android.bp`.
- Retired uni in favor of the redesigned meow. It has a simpler, easier-to-maintain structure and runs builds in the background by default. Run `meow --help` for details.
- Prevented `uwu_kernel` from analyzing source files more than once.
- Rebuilt the website.

### Operating system

- Removed on-device LLM support, which had limited practical use.
- Rewrote Updater.
- Added an Easter egg to the About device page.

### Moment

- Moment compact (mini windows) now groups windows automatically and lets them snap to screen edges.
- Added a swipe-up gesture to switch to Moment compact.
- Double-tapping the navigation bar now switches the app to Moment compact instead of a regular Moment window.
- Moment windows now use a fixed 16:9 or 9:16 aspect ratio.
- Focused Moment windows automatically move out of the way of the on-screen keyboard.
- Moment now handles app orientation requests.
- While resizing a Moment window, its border takes on a frosted effect and its contents blur.
- Added spring animations.
- Removed the small white bar in the upper-left corner.
- Redid all Moment demonstration animations. You can view them in Settings.
- Moment windows no longer appear in Recents.
- Apps no longer detect Moment as multi-window mode.
- Blocked all input to app content in Moment compact.
- Adjusted the white handle's animation and press feedback.

### Important behavior changes

- meow no longer accepts the risky `--trust-output`, `--assume-existing`, and `--force-reuse` flags.
- meow does not currently support automatic APK installation.
- meow does not currently support key setup or signing. Follow the LineageOS guide instead.
- Build targets such as `uwu` and `uwu-f` are not currently supported. Run `meow otapackage` or `meow updatepackage` directly.
- meow runs builds in the background, so you can quit the frontend and reconnect at any time.
