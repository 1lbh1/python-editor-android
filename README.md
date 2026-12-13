# Python 编辑器 · 手机版

Android 版本，自带 Python 3.11 解释器，装完就能写代码、跑代码。

- 安装包（APK）：`https://aka.doubaocdn.com/s/RkdWzHhZRw`（v1.0.0，18MB）
- 源码：主仓库 [1lbh1/python-editor](https://github.com/1lbh1/python-editor) 的 `android/` 目录
- 桌面版：同一仓库根目录（C++ / Win32）

界面：底部三个页签（首页 / 编辑 / 设置），深色配色跟桌面版一致；编辑页写代码、保存、运行，运行时下方出输出面板，print 结果和报错行号都在里面。

APK 只打 arm64-v8a（现在手机基本都是这个架构）。构建需要 JDK 17 + Android SDK 33 + Gradle 8.4，命令见 `android/README.md`。
