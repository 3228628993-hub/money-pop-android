# MONEY POP Android 封装工程

此工程将原始 PWA 页面打包进 Android WebView，应用不依赖线上网站，断网也能启动。账目保存在此 APK 的 WebView 本机存储中。已将“备份”接入 Android 下载目录；恢复时可从文件选择器选择 JSON 备份。

## 生成 APK

当前执行环境没有安装 Android SDK / Gradle，因此无法在这里直接编译出可安装 APK。可用 Android Studio 编译：

1. 电脑安装 Android Studio（含 Android SDK 35）和 JDK 17 或更新版本。
2. Android Studio 选择 **Open**，打开本文件夹 `money-pop-android`。
3. 等待 Gradle Sync 完成；如提示安装 Android SDK Platform 35，按提示安装。
4. 菜单 **Build → Build Bundle(s) / APK(s) → Build APK(s)**。
5. APK 输出位置：`app/build/outputs/apk/debug/app-debug.apk`。
6. 将 APK 传到 Android 手机上安装。若系统提示，允许该来源安装应用。

## 注意

- 这是独立 WebView APK，不需要先部署 HTTPS 网站。
- 原始网页和图标已放入 `app/src/main/assets/`。
- 数据保存在应用私有存储中；卸载应用或清除应用数据会删除账目。请定期使用应用内“备份”。
- Debug APK 适合个人测试和侧载；正式发布可在 Android Studio 中配置签名密钥后构建 Release APK。
