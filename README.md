# 随学播放器（MoodPlayer）官方发布仓库

本仓库专门用于托管 **随学播放器** 各平台的可执行下载包、官方发布页以及应用内自动升级检查清单（`latest.json`）。

- 官方发布页：https://ericll2024.github.io/moodplayer-releases/
- 最新版本 Release：https://github.com/ericll2024/moodplayer-releases/releases/latest
- 应用内升级检查清单：`https://github.com/ericll2024/moodplayer-releases/releases/latest/download/latest.json`

# 随学播放器 v1.0.0

随学播放器 v1.0.0 首发版本：包含独立公开升级检查发布页，以及 macOS、Android 可直接安装的执行包。

## 全平台安装包下载

| 平台 | 安装包 / 下载入口 | 大小 | SHA-256 |
| :--- | :--- | :---: | :--- |
| Windows (x64) | MoodPlayer-Windows-x64.zip（待上传，[查看发布页](https://github.com/ericll2024/moodplayer-releases/releases/tag/v1.0.0)） | - | - |
| macOS (Apple Silicon) | [MoodPlayer-macOS-arm64.zip](https://github.com/ericll2024/moodplayer-releases/releases/download/v1.0.0/MoodPlayer-macOS-arm64.zip) | 919.8 KB | `678ae9d699cce359...` |
| Android (APK) | [MoodPlayer-Android.apk](https://github.com/ericll2024/moodplayer-releases/releases/download/v1.0.0/MoodPlayer-Android.apk) | 10.60 MB | `1e06b7844c45877d...` |
| iOS | [查看发布说明](https://github.com/ericll2024/moodplayer-releases/releases/tag/v1.0.0) | - | - |
| HarmonyOS 手机端 | [查看发布说明](https://github.com/ericll2024/moodplayer-releases/releases/tag/v1.0.0) | - | - |
| HarmonyOS 电脑端 | [查看发布说明](https://github.com/ericll2024/moodplayer-releases/releases/tag/v1.0.0) | - | - |

## 升级检查与发布页地址

- 官方静态发布页：https://ericll2024.github.io/moodplayer-releases/
- GitHub Releases 发布页：https://github.com/ericll2024/moodplayer-releases/releases/latest
- 最新版本清单（应用内“检查更新”默认读取）：`https://github.com/ericll2024/moodplayer-releases/releases/latest/download/latest.json`
- 备用 API 端点：`https://api.github.com/repos/ericll2024/moodplayer-releases/releases/latest`
- 完整校验文件：`SHA256SUMS.txt`

> 说明：macOS 为 Apple Silicon `.app` 压缩包；Android 为可直接安装的 APK；Windows 为自包含便携版（需在 Windows 环境或开启 GitHub Actions 后构建并补传）；iOS 与 HarmonyOS 需通过 Xcode / DevEco Studio 签名构建。

