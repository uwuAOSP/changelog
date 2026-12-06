---
version: "17.0.157"
date: "2026-10-24"
---

<!--
SPDX-FileCopyrightText: 2026 uwuAOSP contributors
SPDX-License-Identifier: MIT
-->

### 17.0.145 → 17.0.157

- 为分离式快捷设置（QS）添加横向滑动手势。无论向左还是向右滑动，都会在通知中心和控制中心之间切换。
- 修复在锁屏下拉分离式通知栏时不显示时钟的问题。
- 使用 Compose 重写 MomentArc。
- 重新实现隐藏手势导航小白条的功能。
- 修复大屏设备上的 Hotseat 动画和 Taskbar 搜索栏问题。
- 优化应用抽屉搜索栏的外观。
- 避免频繁重连 Smartspacer 服务。
- 支持仅含 ECDSA 密钥的 Keybox，例如由 Google RKP 下发的密钥。
- 优化 OTA 打包流程，大幅加快非 A/B 设备完整 OTA 包的生成。后续也会应用到 A/B 设备。
- 修复 `fsgen` 解析 `radio` 镜像的问题。
- 大幅精简 AOSP 源码。对于被删除的源码，提供 `platform_vendor_uwu-stub` 以通过编译检查。
- 引入 arm32 和 arm64 的预编译 Cronet，预计可缩短约 30–120 分钟的编译时间。
- 修复系统无法识别充电状态的问题。
- 修复自动生成版本号的逻辑错误。
- 同步上游 Oplus 人脸识别相关的 Settings 修改。仍需手动将 Paranoid Sense 排除在编译之外。

发布时，稳定分支已指向 17.0.157。欢迎同步源码、编译并反馈问题。
