---
version: "17.0.184"
date: "2026-12-06"
---

<!--
SPDX-FileCopyrightText: 2026 uwuAOSP contributors
SPDX-License-Identifier: MIT
-->

### Moment

- 支持自动跨应用启动 Moment。
- 支持调整 MomentArc 的手势区域大小。
- 新增跨应用启动开关和来源应用管理。
- 重排 Moment 设置界面。
- 补充操作教程动画。

### uwuTWSSpace

- 新增 uwuTWSSpace，支持所有 Oplus 耳机的降噪等功能。

### 自定义字体

- 分别保存用户选择的自定义字体和字体提供程序提供的字体。
- 在旧设备上检测字体存储是否支持 `fs-verity`。
- 完善自定义字体安装失败或不可用时的错误说明。

### Updater

- 进一步更新品牌标识。
- 移除未使用的资源。
- 让状态动画跟随系统 Monet 配色。
- 优化卡片的界面和交互体验。
- 恢复 `updater_server_url` 资源，详见[官方 OTA JSON 配置教程](https://uwuaosp.uwuniverse.org/building/ota-json.html)。
- 恢复本地更新包的导入状态显示。
- 修复 OTA 软件包目录的创建问题。
- 存在本地更新包时不再进行在线更新检查。
- 恢复对旧版服务端更新类型配置的兼容。
- 移除切换下载时的确认弹窗。

### SystemUI

- 修复智能建议中的手电筒无法关闭的问题。
- 避免每次解锁屏幕都打开音乐建议。

### Keybox

- 修复 Keybox 证明的保护逻辑、单算法支持及证书编码问题。
- 同步 PlayIntegrityFork 对 `PropImitationHooks` 的修改。

### 杂项

- 将权限控制界面移至 PermissionController。现在可以从各应用的「应用信息」页面进入权限设置并进行调整。
- 「关于设备」页面现在会预加载壁纸，加快 Hero 卡片的加载。
- 多任务页面新增气泡窗口入口。

### 网站

- 加粗更新日志的章节标题。
- 调整 AppBar 操作项。
- 新增简体中文和英语支持。
- 优化窄屏设备上的语言切换按钮。
- 新增 OTA JSON 配置文档。
- 将文档入口调整为 Android 设置的 Preference 样式。
- 为文档页面添加搜索栏。
- 新增页面转场动画和点击涟漪效果。
- 修复 AppBar 首次加载时的布局不稳定问题。
- Activity 支持记录默认分支推送中的每个提交。
- Activity 支持展示 PR 审批及未合并关闭事件。
- 使浏览器界面颜色跟随网站主题。
- 支持内容滚动至 Android 手势导航栏后方。
- 高亮语言菜单中当前选中的语言。
- 在旧版网站添加新版网站访问引导。
