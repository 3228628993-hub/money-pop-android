# 不用电脑：用手机通过 GitHub 云端编译 APK

这个工程已附带 GitHub Actions 自动编译配置。编译在 GitHub 云端完成，不需要在手机安装 Android Studio、SDK 或 Gradle。

## 操作步骤（手机浏览器即可）

1. 打开 https://github.com/ 并登录/注册账号。
2. 点右上角 `+` → `New repository`，仓库名填 `money-pop-android`，选择 `Public`（GitHub 免费账户使用云端 Actions 最简单），点 `Create repository`。
3. 在新仓库页面选择 `Add file` → `Upload files`。
4. 解压本 ZIP，把里面 `money-pop-android` 文件夹中的**所有内容**上传到仓库根目录。注意：要能直接看到 `app`、`build.gradle`、`settings.gradle` 和 `.github`，不要再多套一层文件夹。
5. 点 `Commit changes` 保存。
6. 打开仓库的 `Actions` 标签页，进入 `Build MONEY POP APK` 工作流。如果没有自动开始，点 `Run workflow` → `Run workflow`。
7. 等待工作流显示绿色勾号，点进去，在页面底部 `Artifacts` 下载 `MONEY-POP-APK`。
8. 解压下载的文件，得到 `app-debug.apk`。在 Android 手机上打开它，按系统提示允许安装此来源的应用并完成安装。

## 提醒

- 这是个人安装用的 Debug APK，不是上架 Google Play 的正式签名版本。
- APK 首次安装后，应用内账目保存在本机；卸载或清除应用数据可能导致账目丢失。请定期使用应用的“备份”功能。
- 上传到 GitHub 的是应用源代码。若不希望仓库公开，请先确认 GitHub 账号的私有仓库 Actions 免费额度和可用性；公共仓库按以上步骤最直接。
