# Nova（本地视频播放器）

- 仓库地址：https://github.com/nova-video-player/aos-AVP
- 许可证：GPL-3.0

Android TV 上的开源本地视频播放器（前身是 Archos Video），扫 NAS / SMB / USB 里的电影电视剧，
自动刮削海报和简介，遥控器操作。包名 `org.courville.nova`。

## 资产

release 资产按 ABI 分包，文件名带 versionCode 和构建时间：

| 资产 | 适用 |
| --- | --- |
| `org.courville.nova-<code>-<ver>-<buildtime>-armeabi-v7a-release.apk` | 32 位电视（本机选这个） |
| `...-arm64_v8a-release.apk` | 64 位设备 |
| `...-universal-release.apk` | 通用包 |
| `...-x86-release.apk` / `...-x86_64-release.apk` | x86 盒子 / 模拟器 |

versionName 形如 `6.6.13-20261212.1557`（版本 + 构建时间），versionCode 是 7 位数字
（如 `2677613`），**判断新旧看 versionCode**，别看文件名里的构建时间。

## 更新（adb）

```bash
gh release download <tag> --repo nova-video-player/aos-AVP \
  --pattern '*armeabi-v7a-release.apk' --dir tmp/nova-tv --clobber
adb install -r tmp/nova-tv/org.courville.nova-*-armeabi-v7a-release.apk
```

查当前版本：`adb shell dumpsys package org.courville.nova | grep versionName`。
tag 形如 `v6.6.13`，和 versionName 的数字部分对应。

## 注意

- release **没有校验文件**（没有 `SHA256SUMS` / `checksums.txt`），装前用
  `aapt2 dump badging` 核对包名、versionCode 和 ABI。
- 上游发版很频繁（基本一天一个），只在要升级时查最新 tag 即可。
- 纯播放器，不刮削的源也可以直接播；海报墙依赖 `.nomedia` 同级的 nfo / 图片。

## 本机状态（2026-12-18 更新）

- 电视：小米 MiTV-MFTR0，Android 14，armeabi-v7a。
- 2026-12-18 升级：**6.6.13-20261212.1557（versionCode 2677613）→ 6.6.15-20261216.1554
  （versionCode 2677959）**，`adb install -r` 成功，媒体库数据保留，全程未启动应用。
- 2026-12-13 升级：**6.4.12-20250928.2142（versionCode 2639615）→ 6.6.13-20261212.1557
  （versionCode 2677613）**，`adb install -r` 成功，媒体库数据保留，全程未启动应用。
