# guaji-releases

福袋挂机（`com.guaji.fudai`）安装包发布仓库。

本仓库**只放 APK 二进制**，不含源码，用于给手机提供稳定、免费的下载源。

## 下载

| 文件 | 大小 | 适用设备 |
|---|---|---|
| `app-arm64.apk` | 约 21.7 MB | 现代手机（arm64-v8a），**推荐** |
| `app-release.apk` | 约 52.7 MB | 通用包，含 x86 / x86_64 / armeabi-v7a，老手机与模拟器用 |

直接下载：<https://github.com/tomato010316/guaji-releases/releases/latest>

## 说明

- 每个 Release 对应一个 `versionCode`，文件名固定为上面两个，方便安装页直接引用。
- 校验值（SHA-256）写在对应 Release 的说明里。
- 安装时需要允许「未知来源 / 安装未知应用」。
