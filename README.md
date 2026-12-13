# Python 编辑器 · 手机版

Android 版本，自带 Python 3.11 解释器，装完就能写代码、跑代码。

- 安装包（APK）：`https://aka.doubaocdn.com/s/OzILwnfyO2`（v1.0.1，18MB）
- 源码：主仓库 [1lbh1/python-editor](https://github.com/1lbh1/python-editor) 的 `android/` 目录
- 桌面版：同一仓库根目录（C++ / Win32）

界面：底部三个页签（首页 / 编辑 / 设置），深色配色跟桌面版一致；编辑页写代码、保存、运行，运行时下方出输出面板，print 结果和报错行号都在里面。

## 自动更新

从 v1.0.1 起支持应用内更新：启动时自动查一次（24 小时最多一次），设置页「检查更新」也能手动查。发现新版本后弹窗，点「立即更新」会显示下载进度条，下完直接拉起系统安装器。

- 更新清单：`https://raw.githubusercontent.com/1lbh1/python-editor/main/update-android.json`（字段 `code` / `ver` / `apk` / `md5` / `note`）
- 首次更新需要允许「安装未知应用」，系统会自己跳设置页引导
- 签名固定（工程内 `keystore/pyedit-debug.jks`），新版本能覆盖安装，项目文件不会丢
- v1.0.0 没有更新逻辑，需要手动装一次 v1.0.1，之后就能自动更新

APK 只打 arm64-v8a（现在手机基本都是这个架构）。构建需要 JDK 17 + Android SDK 33 + Gradle 8.4，命令见 `android/README.md`。
