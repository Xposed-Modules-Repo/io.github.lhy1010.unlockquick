# UnlockQuick / 指纹解锁扩展

扩展小米澎湃 OS / MIUI 屏下指纹解锁后继续长按的快捷按钮菜单，支持单弧最多 **7 个**快捷入口（保持原生 `45°` 间隔，超过 5 个时对称延伸至 `225°` / `270°`），优先支持读取各应用的 **桌面长按快捷方式（App Shortcuts）**，并兼容打开任意应用、保留/重排小米原生 8 项与自定义 URI Scheme / Activity。

Customize Xiaomi HyperOS / MIUI in-display fingerprint long-press quick shortcuts with up to **7 items** (native `45°` spacing extending past `180°`), **App Shortcuts** (dynamic + static + pinned via SystemUI), direct app launch, Xiaomi built-in items, and custom URI/Activity intents.

- **源码仓库 / Source Code**: [https://github.com/lhy1010/UnlockQuick](https://github.com/lhy1010/UnlockQuick)
- **包名 / Package Name**: `io.github.lhy1010.unlockquick`
- **默认作用域 / Scope**: `com.android.systemui`（系统界面）
- **最低系统 / Min SDK**: Android 12 (API 31)

## 实测环境 / Tested Environment

- Xiaomi HyperOS 4.0 (`OS4.0.5.0.XOBCNXM`) / Android 17
- LSPosed v2.2.3

## 使用步骤 / Usage

1. 下载并安装本页 Release 中的 APK。
2. 在 LSPosed 管理器中启用模块 **指纹解锁扩展 / UnlockQuick**，确认作用域勾选 **系统界面 (`com.android.systemui`)**。
3. 重启系统界面或重启手机。
4. 打开应用配置快捷按钮（支持拖动/箭头排序、点击改名、实时弧环预览），修改即时生效。

## 更新日志 / Changelog

### v1.0.0
- 首个正式发布版本
- 支持 1–7 个单弧快捷入口（5–7 项保持原生 45° 间距并对称超 180° 展开）
- 通过 SystemUI `LauncherApps` 桥接读取动态/静态/固定 App Shortcuts，并支持小米应用锁指纹透传
- 支持打开任意应用、小米原生 8 项与自定义 URI / Activity
- 统一圆形白底裁剪图标，应用内实时预览，配置热同步
- 完整 Edge-to-Edge 状态栏与小白条避让，R8 压缩包体积约 1.9 MB
