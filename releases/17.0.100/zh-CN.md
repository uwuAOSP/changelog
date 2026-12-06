---
version: "17.0.100"
date: "2026-09-26"
---

<!--
SPDX-FileCopyrightText: 2026 uwuAOSP contributors
SPDX-License-Identifier: MIT
-->

uwuAOSP 17.0 的首个里程碑版本，保留了 16.2 的全部功能。16.2 已结束维护，仍接受修复和从 17.0 回移的补丁。

### 系统与界面

- 状态栏歌词支持逐字歌词、自定义歌词源及 uwuAOSP 自建歌词 API。
- 新增外接屏桌面模式。
- 新增剪贴板访问控制，可在设置中手动开启访问询问。
- 支持将系统图标包切换为 PUI。
- 支持分离式快捷设置。要切回传统布局，请在「设置 → 通知 → 通知与快捷设置」中选择「合并（传统）」。
- 优化「关于设备」界面。
- 支持自定义字体。

### Launcher

- Launcher3 新增网格、图标和搜索设置，支持选择桌面图标包。
- 部分桌面功能参考或移植自 Lawnchair。

### 构建与移植

- 引入 Uni，优化构建任务调度和增量构建。发布时的全量构建测试中，耗时缩短约 30%；也针对配备 16 GB 或 32 GB 内存的构建机做了优化。
- 引入基于 Ninja 的 Runa，可动态调整并发任务数以缓解内存压力。
- 使用 Go 重写内核构建流程，使 Soong-only 构建成为可能。
- 新增 uwuCLI，可通过交互问答协助改造 LineageOS 设备树。参阅 [Bringup 指南](https://uwuaosp.uwuniverse.org/building/bringup.html)。
- 构建此历史版本时，请参阅 manifest 仓库的说明：使用 `uni` 替代 `m`，使用 `uni otapackage` 生成 OTA 包，不再使用 `mka` 或 `mka bacon`。开发分支可能不稳定。
