---
version: "17.0.130"
date: "2026-10-06"
---

<!--
SPDX-FileCopyrightText: 2026 uwuAOSP contributors
SPDX-License-Identifier: MIT
-->

17.0.130 是继 17.0.100 之后的稳定版本，主要改进稳定性、修复问题，并加入了一些小功能。此版本已标记为稳定版 tag。在稳定版源码树中运行 `repo sync`，`uwu-versions` 会自动引用此 tag。

### SystemUI 与系统行为

- 完善剪贴板权限策略：Chrome 和第三方应用默认询问；读写分别授权；允许可信的复制粘贴操作；权限提示改为跟随主题的底部面板；授权前验证配置的工具栏 UID，修复复制粘贴崩溃。
- 更换开机动画，支持 Monet 壁纸取色。
- 完善通知与快捷设置面板：默认合并面板；大屏可选择面板模式；开启 Dual Shade 后支持分离式面板及横向滑动切换；恢复平板合并面板的间距；浮动通知堆栈适配安全绘制边距。
- QQS 的编辑、设置等操作提前显示，不再等待连接状态区域。
- 修复 SystemUI Scene 在 Idle 状态切换后的标志同步问题，解决设备导航卡死的问题。
- 修复不支持亮度调节的设备上的手电筒磁贴点击行为。
- 修复应用独立音量滑块的图标显示。
- 允许更新 SystemUI。
- 启用 QS 媒体区域的 NSSL 触摸分发修复，解决媒体播放卡片无法点击的问题。
- 在设置的电池页面显示电池百分比开关。
- 不再通过 GMS overlay 向所有设备覆盖 ANGLE 允许列表。

### Launcher 与设置

- Launcher 支持按拼音及首字母搜索应用。
- 创建隐私空间前隐藏其设置入口。
- 提取 SearchBarUI，集中管理搜索栏样式。
- 修复「关于手机」顶部区域的动态壁纸显示。
- 调整蓝牙设置跳转。
- 设置中的面板选择默认使用合并模式。
- 将 uwuSettingsExt 的剪贴板默认值与预装应用规则对齐。
- 为 uwuSettingsExt 引入多彩图标。

### Prism、OCR 与 AI

- 模型下载可在后台持续运行，并提供可取消下载的进度通知。
- Prism 可重新连接进行中的下载，退出页面不会取消下载。下载和校验进度分别显示在偏好组上方，并支持显示传输大小和取消下载。
- OCR 下载期间临时使用 Full 后台模式。
- 修复 GLM-OCR 提示词中的图像标记，以及多模态分词时完整提示词的长度处理。
- llama 支持 Vulkan 1.1 特性查询和基础着色器，使更多设备可以使用 GPU 加速。

### 构建性能、增量构建与执行器

- Blueprint 缓存增量分析结果并分片输出 Ninja 文件；Soong 为 Uni 复用增量分析状态并转发执行动作的状态。
- 清理 finder 和模块路径缓存中的缺失路径。
- 修复文件打开失败时的资源槽位释放问题，减少 provider 哈希计算的内存分配。
- action cache 支持按条件退出，无 key 时不写缓存；重新生成 `Android.mk` callback 模块的执行动作。
- 修复常见架构变体的解码，以及 gobtools 在多个源文件间保留生成段的问题。
- Ninja 支持运行时调整并发任务上限，无需中断命令。
- 更新预编译执行器，支持实时调整并发上限并复用 API 输出。
- Runa 完善无日志的 API 输出验证、任务准入限制、validation/restat 日志复用、退出子进程的回收、重试时终止进程组，以及取消任务的进度处理。

### Soong-only、镜像与内核

- ODM：支持转换 `PRODUCT_COPY_FILES` 并生成模块、使用配置的 ODM manifest，以及刷写动态 super 中的 ODM 分区。
- 镜像：补齐 mountpoint 目录打包、显式 `fs_config` 输入与根元数据、Make 时间戳策略、以点开头的有效目标路径，以及源文件缺失时对首个复制目标的处理。
- boot/DTBO：保留 kernel base 和 DTBO AVB 参数；注册预编译 DTBO 模块；从分区变量读取镜像配置。
- recovery：仅在移入 vendor ramdisk 时执行合并；构建经过签名的独立 recovery 镜像；补齐 target-files 的 recovery 输入和 fastboot 刷写信息。
- target-files/OTA：补齐独立 ramdisk、debug vendor ramdisk、A/B `liblz4`、额外 OTA 信息及 `super_empty` 镜像；将预编译 radio 分区纳入打包。
- 模块依赖：跨命名空间解析必需模块，并向 `fsgen` 暴露通过 mkdir 创建的安装目录。
- 内核：支持受限 nsjail 环境；在早期构建阶段使用预编译 `dtc`。
- 正确跟踪 vendor ramdisk 模块的暂存；Soong-only 选择 DLKM 安装器，ramdisk 模块安装器随内核选择；启用 Kati 时不强制使用这些安装器。
- Make 向 Soong 导出 DTBO AVB 参数、kernel base、recovery ramdisk 模式、固定时间戳策略、`android-info` 附加输入和 recovery boot 设置。
- 回退 `add_img_to_target_files` 中不再假定 `image.map` 存在的修改，恢复改造动态分区的 OTA 打包支持。

### Recovery

- 恢复 16.2 的 recovery 界面并调整安装进度动画。
- 修复 block map 路径校验对 A-only 设备的影响。
- 放宽 user build 下的 recovery 限制。
- 对于 user build，不再检查 `ro.build.tags`，禁用 SPL 降级检查并跳过更新包验证。

### 版本与兼容性

- 将 `vendor/uwu` 中的 `version.mk` 集中到 versions 仓库。

如遇到问题，请在 issue tracker 中报告。
