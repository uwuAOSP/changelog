---
version: "17.0.157"
date: "2026-10-24"
---

<!--
SPDX-FileCopyrightText: 2026 uwuAOSP contributors
SPDX-License-Identifier: MIT
-->

### 17.0.145 → 17.0.157

- Added horizontal swipe gestures to split Quick Settings (QS). Swiping in either direction toggles between the notification center and the control center.
- Fixed the missing clock when pulling down the split notification shade from the lock screen.
- Rewrote MomentArc in Compose.
- Reimplemented the option to hide the gesture navigation handle.
- Fixed Hotseat animations and Taskbar search bar issues on large screens.
- Updated the appearance of the app drawer search bar.
- Prevented frequent reconnections to the Smartspacer service.
- Added support for Keyboxes containing only ECDSA keys, such as those provisioned through Google RKP.
- Significantly sped up full OTA package generation for non-A/B devices. The same optimization is planned for A/B devices.
- Fixed `radio` image parsing in `fsgen`.
- Significantly trimmed the AOSP source tree. The `platform_vendor_uwu-stub` repository provides stubs for removed sources so build checks can still pass.
- Added prebuilt Cronet for arm32 and arm64, with estimated build time savings of 30–120 minutes.
- Fixed an issue that prevented the system from detecting charging status.
- Fixed an error in automatic version numbering.
- Synced upstream Oplus face recognition changes in Settings. Paranoid Sense must still be excluded from builds manually.

At the time of release, the stable branch pointed to 17.0.157. Feel free to sync, build, and report any issues.
