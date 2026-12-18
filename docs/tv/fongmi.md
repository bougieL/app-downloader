# FongMi 影视（TV 版）

- 仓库地址：https://github.com/FongMi/Release（只放 release 资产，源码在 [FongMi/TV](https://github.com/FongMi/TV)）
- 许可证：GPL-3.0

Android TV 上的影视聚合壳（TVBox 系），自带直播和点播，配置源由用户自己填。
包名 `com.fongmi.android.tv`，**和「OK影视」同包名**（见 [tvapp.md](tvapp.md)），互相覆盖。

## 资产

release 资产按端和 ABI 分四个：

| 资产 | 适用 |
| --- | --- |
| `leanback-armeabi_v7a.apk` | TV 端 32 位（本机选这个） |
| `leanback-arm64_v8a.apk` | TV 端 64 位 |
| `mobile-armeabi_v7a.apk` | 手机端 32 位 |
| `mobile-arm64_v8a.apk` | 手机端 64 位 |

tag 就是版本号（`5.9.3`），versionName 相同，versionCode 是去掉点的数字（`593`）。

## 更新（adb）

```bash
gh release download <tag> --repo FongMi/Release --pattern 'leanback-armeabi_v7a.apk' --dir tmp/fongmi --clobber
adb install -r tmp/fongmi/leanback-armeabi_v7a.apk
```

查当前版本：`adb shell dumpsys package com.fongmi.android.tv | grep versionName`。

## 注意

- **`FongMi/TV` 仓库本身没有 release**，`releases/latest` 会 404，资产都在 `FongMi/Release`。
- release **没有校验文件**，装前用 `aapt2 dump badging` 核对包名和 versionCode。
- 配置（接口地址、解析设置）存在应用数据里，`install -r` 保留；换包名才会丢。
- 装 `mobile-*.apk` 会用手机端替换电视端（同包名），TV 上别选错。

## 本机状态（2026-12-18 更新）

- 电视：小米 MiTV-MFTR0，Android 14，armeabi-v7a。
- 2026-12-18 升级：**5.9.3（versionCode 593）→ 5.9.6（versionCode 596）**，
  `adb install -r` 成功，配置保留，全程未启动应用。
- 2026-12-13 升级：**5.6.3（versionCode 563）→ 5.9.3（versionCode 593）**，
  `adb install -r` 成功，配置保留，全程未启动应用。
