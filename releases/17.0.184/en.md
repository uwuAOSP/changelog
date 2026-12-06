---
version: "17.0.184"
date: "2026-12-06"
---

<!--
SPDX-FileCopyrightText: 2026 uwuAOSP contributors
SPDX-License-Identifier: MIT
-->

### Moment

- Added support for automatically launching Moment across apps.
- Made the MomentArc gesture area adjustable.
- Added a toggle for cross-app launches and controls for managing which apps can initiate them.
- Reorganized Moment settings.
- Added more animated tutorials.

### uwuTWSSpace

- Added uwuTWSSpace, which supports features such as noise cancellation across all Oplus earbuds.

### Custom fonts

- Persist user-selected custom fonts separately from fonts supplied by font providers.
- Check whether font storage supports `fs-verity` on older devices.
- Improved error messages when a custom font cannot be installed or is unavailable.

### Updater

- Updated more branding throughout the app.
- Removed unused resources.
- Made status animations follow the system Monet palette.
- Refined card layouts and interactions.
- Restored the `updater_server_url` resource. See the [official OTA JSON configuration guide](https://uwuaosp.uwuniverse.org/en/building/ota-json.html).
- Restored the import status display for local update packages.
- Fixed an issue with creating the OTA package directory.
- Skip online update checks when a local update package is present.
- Restored compatibility with legacy server-side update type configurations.
- Removed the confirmation dialog when switching downloads.

### SystemUI

- Fixed an issue that prevented the flashlight from being turned off through smart suggestions.
- Prevented music suggestions from opening every time the screen is unlocked.

### Keybox

- Fixed Keybox attestation safeguards, single-algorithm support, and certificate encoding.
- Synced `PropImitationHooks` changes from PlayIntegrityFork.

### Miscellaneous

- Moved the permission controls into PermissionController. You can now open and adjust permissions from each app’s App info page.
- The About device page now preloads the wallpaper so the hero card loads faster.
- Added an entry point for bubble windows in Recents.

### Website

- Made changelog section headings bolder.
- Updated the app bar actions.
- Added Simplified Chinese and English localization.
- Improved the language switcher on narrow screens.
- Added an OTA JSON configuration guide.
- Redesigned the documentation entry points to match Android Settings preference rows.
- Added search to documentation pages.
- Added page transitions and tap ripples.
- Fixed the app bar layout shifting on first load.
- The Activity feed now records every commit in pushes to the default branch.
- The Activity feed now shows pull request approvals and closures without a merge.
- Made browser interface colors follow the site theme.
- Let content scroll behind the Android gesture navigation bar.
- Highlighted the currently selected language in the language menu.
- Added a notice on the legacy site directing visitors to the new site.
