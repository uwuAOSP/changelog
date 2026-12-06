---
version: "17.0.130"
date: "2026-10-06"
---

<!--
SPDX-FileCopyrightText: 2026 uwuAOSP contributors
SPDX-License-Identifier: MIT
-->

17.0.130 is the stable release following 17.0.100. It focuses on stability improvements and bug fixes, with a few small new features. This release has been tagged as stable. Run `repo sync` in your stable source tree and `uwu-versions` will automatically pick up the tag.

### SystemUI and system behavior

- Improved clipboard permissions: Chrome and third-party apps prompt by default; read and write permissions are granted separately; trusted copy and paste operations are allowed; prompts use a themed bottom sheet; and the configured toolbar UID is verified before access is granted, fixing copy and paste crashes.
- Added a new boot animation that uses Monet wallpaper colors.
- Improved notification and Quick Settings panels: the combined panel is now the default; large screens can choose a panel mode; Dual Shade enables split panels and horizontal swipes between them; tablet spacing for the combined panel was restored; and floating notification stacks respect safe drawing insets.
- Quick Quick Settings (QQS) actions such as Edit and Settings are shown earlier, without waiting for the connectivity status area.
- Fixed flag synchronization after SystemUI Scene transitions to Idle, resolving navigation freezes.
- Fixed flashlight tile taps on devices without adjustable flashlight brightness.
- Fixed icons for per-app volume sliders.
- Allowed SystemUI to be updated.
- Enabled the NSSL touch dispatch fix in the Quick Settings media area so media cards respond to taps.
- Added the battery percentage toggle to the Battery settings page.
- Stopped overriding the ANGLE allowlist for all devices via the GMS overlay.

### Launcher and Settings

- Launcher can now find apps by Pinyin or Pinyin initials.
- Hid the Private Space settings entry until a private space is created.
- Extracted SearchBarUI to manage search bar styling in one place.
- Fixed live wallpaper rendering in the header of About phone.
- Updated navigation to Bluetooth settings.
- Defaulted the panel selector in Settings to combined mode.
- Aligned uwuSettingsExt clipboard defaults with the rules for preinstalled apps.
- Added multicolored icons to uwuSettingsExt.

### Prism, OCR, and AI

- Model downloads continue in the background and can be canceled from the progress notification.
- Prism can reconnect to downloads in progress. Leaving the page no longer cancels them. Download and verification progress are shown separately above the preference group, with transfer sizes and an option to cancel.
- Temporarily use Full background mode while downloading OCR models.
- Fixed the image markers in GLM-OCR prompts and full prompt length handling during multimodal tokenization.
- Added Vulkan 1.1 feature queries and basic shaders to llama, enabling GPU acceleration on more devices.

### Build performance, incremental builds, and executors

- Blueprint caches incremental analysis and writes sharded Ninja output. Soong reuses incremental analysis state for Uni and forwards action status.
- Removed missing paths from the finder and module path caches.
- Fixed resource slot release when opening a file fails and reduced memory allocations in provider hashing.
- Added conditional exit support to the action cache, skipped cache writes when no key is available, and regenerated actions for `Android.mk` callback modules.
- Fixed decoding of common architecture variants and preservation of generated sections across source files in gobtools.
- Ninja can adjust the maximum number of concurrent jobs at runtime without interrupting the build.
- Updated prebuilt executors to support live concurrency limits and API output reuse.
- Improved Runa's validation of API output without logs, task admission limits, validation/restat log reuse, reaping of exited subprocesses, process group termination on retries, and progress handling for canceled jobs.

### Soong-only, images, and kernel

- ODM: added support for converting `PRODUCT_COPY_FILES` entries into modules, using the configured ODM manifest, and flashing ODM within dynamic super.
- Images: completed mountpoint directory packaging, explicit `fs_config` inputs and root metadata, Make timestamp policy, valid dot-prefixed destination paths, and handling of the first copy destination when the source is missing.
- Boot/DTBO: retained the kernel base and DTBO AVB parameters, registered prebuilt DTBO modules, and read image configuration from partition variables.
- Recovery: only merge recovery when moving it into the vendor ramdisk, build signed standalone recovery images, and include recovery inputs and fastboot flashing information in target-files.
- Target-files/OTA: included standalone ramdisks, debug vendor ramdisks, A/B `liblz4`, extra OTA metadata, `super_empty` images, and prebuilt radio partitions.
- Module dependencies: resolve required modules across namespaces and expose install directories created by mkdir to `fsgen`.
- Kernel: support restricted nsjail environments and use a prebuilt `dtc` early in the build.
- Correctly track staging for vendor ramdisk modules. Soong-only selects the DLKM installer, and the choice of ramdisk module installer follows the kernel selection. These installers are not forced when Kati is enabled.
- Make exports DTBO AVB parameters, the kernel base, recovery ramdisk mode, fixed timestamp policy, extra `android-info` inputs, and recovery boot settings to Soong.
- Reverted the `add_img_to_target_files` change that stopped assuming `image.map` exists, restoring OTA packaging for retrofitted dynamic partitions.

### Recovery

- Restored the 16.2 recovery UI and adjusted the installation progress animation.
- Fixed a block map path validation issue affecting A-only devices.
- Relaxed recovery restrictions on user builds.
- On user builds, stopped checking `ro.build.tags`, disabled the security patch level (SPL) downgrade check, and skipped package verification.

### Versioning and compatibility

- Moved `version.mk` from `vendor/uwu` into the versions repository.

Please report any issues in the issue tracker.
