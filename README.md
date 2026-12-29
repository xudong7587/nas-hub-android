# NAS-HUB Android

NAS-HUB 的 Android 测试版安装与更新渠道。支持 Android 8.0 及以上，应用 ID 为 `dev.dunn.nashub`。这个仓库只提供安装说明、APK 和校验信息。

## 安装

1. 打开 [Releases](https://github.com/xudong7587/nas-hub-android/releases)，选择最新的 Android 测试版，在 Assets 中下载文件名以 `.apk` 结尾的安装包。
2. 在 Android 上打开安装包，按系统提示安装。使用同签名旧版时选择更新，保留原来的设置和小组件。
3. 首次使用时输入自己的 NAS-HUB 平台 HTTPS 根地址，使用平台账号登录。

## 应用内更新

从 0.4.10-test 开始，打开应用时会定期检查这个仓库的公开 Releases。自动更新打开后，新版本将在非计费网络下自动下载。安装需本人确认。可以在「设置 → 设备与应用 → 应用更新」中手动检查、下载，或关闭自动更新。在未连接平台时也能通过连接窗口进入「应用更新」。

首次从应用内安装更新时，Android 可能要求允许 NAS-HUB 安装未知应用。可以拒绝或稍后再操作。检查更新无需 GitHub 账号，不会把 NAS 地址、平台登录信息或监控数据发送给 GitHub。

## 校验

每次发布附带 `SHA256SUMS.txt`。应用会校验安装包大小、SHA-256、包名、版本和签名，拒绝降级与不同签名的安装包。此测试渠道的签名证书 SHA-256 为

```text
cd765a7cec30915d4a47c15ee977160a6c8abb2dc2d14b9cfc35255f8b27c682
```

如遇签名冲突，请保留已安装的应用和数据，先核对来源和证书。
