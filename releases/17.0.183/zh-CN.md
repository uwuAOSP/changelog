---
version: "17.0.183"
date: "2026-11-28"
---

<!--
SPDX-FileCopyrightText: 2026 uwuAOSP contributors
SPDX-License-Identifier: MIT
-->

### 基础设施

- 为构建系统添加自动 glob 支持。现在 Soong 会在使用 meow 作为执行器时将 glob 参数原样传给 runa，使得一般的增删文件不再会导致 `Android.bp` 重新分析。
- 弃用 uni，并以重新设计的 meow 取代。它具有更简单、更易维护的结构，也默认使用后台编译。请使用 `meow --help` 获取详细信息。
- 避免 `uwu_kernel` 重复分析源码。
- 重写网站。

### 操作系统

- 移除用处不大的端侧 LLM 支持。
- 重写 Updater。
- 关于设备页面新增彩蛋。

### Moment

- Moment compact（即 mini 窗口）现在能自动分组，并支持贴边。
- 添加上滑切换为 Moment compact 的逻辑。
- 双击导航栏会将 App 切换为 Moment compact，而非普通 Moment 窗口。
- Moment 窗口的宽高比固定为 16:9 或 9:16。
- 拥有输入焦点的 Moment 窗口会自动避让输入法。
- 适配应用方向请求。
- 调整窗口大小时，小窗会添加磨砂边框和内容模糊效果。
- 引入弹簧动画。
- 移除左上角小白条。
- 重绘 Moment 相关的所有演示动画，请到设置页面查看。
- Moment 不再出现在多任务界面中。
- Moment 不再被应用检测为多窗口模式。
- 彻底屏蔽对 compact 状态下应用内容的所有输入。
- 调整小白条的动画和按压反馈。

### 重要的行为变更

- meow 不再支持传入有风险的 `--trust-output`、`--assume-existing`、`--force-reuse` 参数。
- meow 暂时不支持直接自动安装 APK。
- meow 暂时不支持密钥初始化和签名。请使用 LineageOS 提供的教程。
- `uwu`、`uwu-f` 等构建目标暂不支持，请直接执行 `meow otapackage` 或 `meow updatepackage`。
- meow 会将您的构建进程挂到后台，前端可以随时退出和重连。
