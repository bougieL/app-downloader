# 红果短剧 TV 版（多个第三方客户端）

字节官方没有出过红果短剧 TV 版，GitHub 上有多个第三方实现。**电视上已装 3 个**
（小米 MiTV-MFTR0，Android 14，2026-11 实测）：

| 包名 | 仓库 | 版本 | 说明 |
| --- | --- | --- | --- |
| `rocks.aston.hongguotv` | [aston314/hongguo-tv-releases](https://github.com/aston314/hongguo-tv-releases) | 0.2.191 | 1654★，最活跃，多端（TV/webOS/Mac/Win/Linux） |
| `com.hongguotv.nativeapp` | [jycao2/hongguoTV](https://github.com/jycao2/hongguoTV) | 0.37.7+76 | 189★，Kotlin 原生约 2.9MB，支持 WebDAV/NAS 本地库与类 TVBox 自加源；release 发在 [hongguoTV-updates](https://github.com/jycao2/hongguoTV-updates) |
| `dev.miniact.nativeapp` | [xy6176/miniact-tv](https://github.com/xy6176/miniact-tv) | 1.2.0（versionCode 70） | 无广告，遥控追剧/选集/续播；正式版已改成 v1.1 / v1.2 这种版本号 |

三个包名互不相同，可共存。版本号截至 2026-12-19 更新。

## 准备 adb

用 mise 装（mise 没有单独的 adb 包，走 Android SDK）：

```bash
mise install android-sdk@latest          # 只装 cmdline-tools，不含 adb
SDK=$(mise where android-sdk)
SDKMANAGER=$(ls -d "$SDK"/cmdline-tools/*/bin/sdkmanager)
yes | "$SDKMANAGER" --sdk_root="$SDK" "platform-tools"
mise use -g android-sdk                   # 之后 adb / fastboot 走 mise shim
```

- `platform-tools` 装完才有 `adb`；装在 `<sdk>/platform-tools/`。
- `apkanalyzer` 想读 APK 的 versionCode 还要再装 `build-tools`（见下）。
- Fedora 也有 `android-tools` 包，但会和 mise 的 adb 在 PATH 上重名，别混装。

找电视地址（小米电视开了无线调试就会广播）：

```bash
adb mdns services        # 输出形如 <id>  _adb._tcp  <电视IP>:5555
adb connect <电视IP>:5555
```

- 首次连接电视上会弹授权框，要手动点「允许」，`adb devices` 显示 `unauthorized` 就是还没点。
- 点过之后 `adb devices` 才是 `device`。

## 一次升级三个

```bash
cd tmp/hongguo-tv
mkdir -p sums/aston sums/jycao2 sums/miniact
gh release download v0.2.187 --repo aston314/hongguo-tv-releases \
  --pattern 'hongguo-tv-0.2.187.apk' --clobber
gh release download kotlin-v0.37.1-build.68 --repo jycao2/hongguoTV-updates \
  --pattern '*.apk' --clobber
gh release download v1.2 --repo xy6176/miniact-tv \
  --pattern 'MiniAct-1.2.0-70.apk' --clobber
# 校验文件分家放各自的子目录
gh release download v0.2.187 --repo aston314/hongguo-tv-releases \
  --pattern 'SHA256SUMS.txt' --dir sums/aston --clobber
gh release download kotlin-v0.37.1-build.68 --repo jycao2/hongguoTV-updates \
  --pattern 'SHA256SUMS' --dir sums/jycao2 --clobber
gh release download v1.2 --repo xy6176/miniact-tv \
  --pattern 'SHA256SUMS.txt' --dir sums/miniact --clobber
# 在 APK 所在目录校验（清单里的文件名是相对当前目录解析的）
sha256sum -c sums/aston/SHA256SUMS.txt
sha256sum -c sums/jycao2/SHA256SUMS
sha256sum -c sums/miniact/SHA256SUMS.txt
adb install -r hongguo-tv-0.2.187.apk
adb install -r 'hongguotv-kotlin-0.37.1-android8.apk'
adb install -r MiniAct-1.2.0-70.apk
```

- **三个仓库的校验文件都叫 `SHA256SUMS.txt`（jycao2 那家叫 `SHA256SUMS`）**，下到同一目录会互相覆盖，
  导致校验的是别家的清单。分家目录下载，或下载后立刻改名。
- `sha256sum -c` 会因为清单里列了没下载的源文件而报错，成功的行照样打印，看「成功」那几行即可；
  或加 `--ignore-missing`。
- 装完 `adb shell dumpsys package <包名> | grep -E 'versionName=|versionCode='` 核对。

## 升级前先看 versionCode

MiniAct 的版本号有坑：**预发布版的 versionCode 比正式版低**，直接装会被当成降级。

| 资产 | versionName | versionCode |
| --- | --- | --- |
| `MiniAct-1.2.0-70.apk`（v1.2，正式） | 1.2.0 | 70 |
| `MiniAct-1.2.9.2-68.apk`（v1.2.9.2，预发布） | 1.2.9.2 | 68 |

versionName 数字大 ≠ 更新。要看 versionCode：

```bash
SDK=$(mise where android-sdk)
SDKMANAGER=$(ls -d "$SDK"/cmdline-tools/*/bin/sdkmanager)
yes | "$SDKMANAGER" --sdk_root="$SDK" "build-tools;35.0.0"
"$(ls -d "$SDK"/build-tools/*/aapt2)" dump badging <apk> | grep "^package:"
```

正式版 v1.2（code 70）比预发布 1.2.9.2（code 68）新，装正式版。

## aston314 版（首选，常规更新走这个）

## 资产与变体

| 资产 | 适用 |
| --- | --- |
| `hongguo-tv-<ver>.apk` | 常规版，首选 |
| `hongguo-tv-android5-<ver>.apk` | Android 5.x 老设备 |
| `hongguo-tv-mpv-<ver>.apk` | 内置 mpv 播放器版（体积约 2 倍） |

APK 是多 ABI 通用包（lib 下含 armeabi-v7a / arm64-v8a / x86_64），32 位电视不用挑。
versionName 与 release tag 对应（v0.2.187 → 0.2.187）。SHA256 校验文件为 `SHA256SUMS.txt`。

## 安装与更新（adb）

```bash
gh release download v0.2.187 --repo aston314/hongguo-tv-releases --pattern 'hongguo-tv-0.2.187.apk' --dir tmp/hongguo-tv --clobber
sha256sum -c tmp/hongguo-tv/SHA256SUMS.txt   # 只校验下载的那行
adb connect <电视IP>:5555
adb install -r tmp/hongguo-tv/hongguo-tv-0.2.187.apk
```

查当前版本：`adb shell dumpsys package rocks.aston.hongguotv | grep versionName`。

- 包名：`rocks.aston.hongguotv`（versionName 与 tag 对应，v0.2.187 → 0.2.187）
- 实测小米 MiTV-MFTR0（Android 14，armeabi-v7a）安装并启动正常（2026-11）。

## jycao2 / MiniAct 版（安装与更新）

```bash
gh release download kotlin-v0.37.1-build.68 --repo jycao2/hongguoTV-updates --pattern '*.apk' --dir tmp/hongguo-tv --clobber
sha256sum -c tmp/hongguo-tv/SHA256SUMS
gh release download v1.2 --repo xy6176/miniact-tv --pattern 'MiniAct-1.2.0-70.apk' --dir tmp/hongguo-tv --clobber
adb install -r tmp/hongguo-tv/hongguotv-kotlin-<ver>-android8.apk
adb install -r tmp/hongguo-tv/MiniAct-1.2.0-70.apk
```

- jycao2 版包名 `com.hongguotv.nativeapp`，apk 文件名带 `-android8`（minSdk 26），
  **文件名里可能没有 build 号**（`hongguotv-kotlin-0.37.1-android8.apk` 就是 0.37.1+68），
  别用文件名拼版本号，装完查 `versionName` / `versionCode`；
  纯 Kotlin 无 native 库，任意 ABI 通用；release 附 `SHA256SUMS`。
- MiniAct 包名 `dev.miniact.nativeapp`，minSdk 19。
- 2026-11-08 首装 jycao2 版时报 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`（签名不匹配）：
  电视上有 2026-10-10 的残留记录但包已不在已装列表，`adb uninstall com.hongguotv.nativeapp`
  清掉脏数据后重装即可。
- 2026-11-28 三家一起升到上表版本，全部 `adb install -r` 成功、启动正常（见文末「本机状态」）。

## 备选仓库

- [fyworld/hongguoTV](https://github.com/fyworld/hongguoTV)（27★）：也是
  `com.hongguotv.nativeapp`（versionCode 10030），装上会**降级覆盖** jycao2 版，没装
- [flywingjie/hongguoTV](https://github.com/flywingjie/hongguoTV)（25★）：同包名 debug
  构建（versionCode 16，minSdk 21 更低），同上没装；只有老设备（Android 5–7）才需要
- [N3urda/hongguoTV](https://github.com/N3urda/hongguoTV)（1476★，2026-11 活跃）：**同包名**
  `com.hongguotv.nativeapp`，但 versionCode 只有 32（jycao2 是同一批 fork 里的 10662）。
  装它会**降级覆盖** jycao2 版，别装
- [inspirai-store/HongguoTV-NoAd](https://github.com/inspirai-store/HongguoTV-NoAd)：无 release 资产，未实测
- 同包名的几家用 versionCode 分高下：jycao2 10662 > fyworld 10030 > N3urda 32 > flywingjie 16

## 其它红果客户端（包名不同，可共存，未装）

| 应用 | 仓库 | Star | 包名 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| 果映 TV | [tsukiyo-zero/hongguoTV](https://github.com/tsukiyo-zero/hongguoTV) | 287 | `io.github.tsukiyo_zero.guoyingtv` | 0.1.35 | 可登录；纯 Kotlin 无 native 库，任意 ABI |
| 红果原生 TV | [skydeadpeng/hongguo-android-cast](https://github.com/skydeadpeng/hongguo-android-cast) | 127 | `io.github.jackotom.hongguo.android.tvnative` | 0.1.37 | 带投屏；asset 有 armeabi-v7a，约 47MB |
| 糖葫芦 | [never88gone/THLRedGuo](https://github.com/never88gone/THLRedGuo) | 149 | `com.never88gone.redlook` | 1.0.0 | asset 有 armeabi-v7a，约 42MB |
| 果子乐（无广） | [qq294716498/HongguoTV-Phone-TV-NoAds](https://github.com/qq294716498/HongguoTV-Phone-TV-NoAds) | 89 | `com.hongguo.tv` | 0.1.56 | release tag 是 `app-v<ver>-<code>`，asset 有 armeabi-v7a，约 43MB |

- 这四家的包名和已装的三个都不冲突，可以一起装。
- 真果鉴 / 红果鉴（[kuoluoss/zhenguojian](https://github.com/kuoluoss/zhenguojian)、
  [youniube/zhenguo-app](https://github.com/youniube/zhenguo-app)）**只有 arm64-v8a 包**，
  这台电视 `ro.product.cpu.abilist=armeabi-v7a,armeabi`（纯 32 位，zygote32），装不上。

## 注意

- **`unauthorized` / `failed to authenticate` 不一定是要去电视上点允许**：2026-12-17 首次
  `adb connect` 报 `failed to authenticate to <电视IP>:5555`、`adb devices` 显示
  `unauthorized`，但之前这台电脑已授权过、电视上也没弹框。`adb kill-server` 后重新
  `adb connect` 重试两次就变成 `device`，期间没动电视。先重试一到两次再考虑去电视上找授权框。
- **电视睡着时 adb 连不上，别误判成「没开无线调试」**：电视休眠后 adbd 不监听，
  但 mDNS 里 `_adb._tcp` 记录还在（还带着旧 IP 和端口），
  此时 `ip neigh` 显示 INCOMPLETE、`adb connect` 报 `failed to connect` 或
  `No route to host`。**先唤醒电视再连**，连上之后就会正常。
- **电视的 IP 会变，别写死**：DHCP 续租/重连就换（本机实测一个月内换过三次）。
  每次先查再连。
- **用 mDNS 找电视的 IP**（不用问人）：Android 无线调试广播的服务名就叫 `Android.local`：

  ```bash
  avahi-browse -rpt _adb._tcp        # = ...;Android.local;192.0.2.10;5555
  avahi-resolve -4 -n Android.local  # 设备名也能查
  ```

  端口是 5555（之前用 `adb tcpip 5555` 固化的）；无线调试的随机端口则只广播 `_adb-tls-*`。
- **adb 要自己装**：Fedora 上是 `sudo dnf install android-tools`（给 `adb` / `fastboot`），
  装完第一次 `adb connect` 会生成 `~/.android/adbkey`。
  电视上没授权过这台电脑时，电视会弹「允许 USB 调试吗？」，要在电视上点允许。
- **MiniAct 的版本号跳变，别按 versionName 判新旧**：v1.2.9.2（versionCode 68，pre-release，
  2026-11-07）之后上游把正式版改成 **v1.2（versionCode 70，2026-11-17）** 和 v1.1（69）。
  按版本号大小看会以为 1.2.9.2 更新，装上去报
  `INSTALL_FAILED_VERSION_DOWNGRADE: Downgrade detected: Update version code 68 is older than current 70`。
  **看 versionCode**：`adb shell dumpsys package dev.miniact.nativeapp | grep versionCode`。
- 内容源走红果官方接口，账号/播放数据与手机版红果不互通，遇版权下架属正常。
- 第三方客户端，GitHub 不校验 APK，安装风险自担。

## 本机状态（2026-12-27 更新）

- 2026-12-27 升级：**只有 aston314 版需要装**，0.2.205 → **0.2.206**（release `v0.2.206`，
  2026-12-26 发布），`adb install -r` 成功，全程未启动应用，SHA256 校验通过。
  jycao2 版电视上已是 **0.37.8+77**（= 上游最新 `kotlin-v0.37.8-build.77`）、
  MiniAct 仍是 v1.2（versionName 1.2.0），都没动。
- **两个客户端会自己更新**：文档上次记录是 12-19 的 0.2.191 / 0.37.7+76，这次连上电视
  dumpsys 一查已经是 0.2.205 / 0.37.8+77，中间没人手动装过——它们内置了自更新。
  **所以升级前必须先 dumpsys 查电视上的实际版本再决定装不装**，别按文档记录判断。
- `adb connect` 报 `failed to authenticate` / `unauthorized`，`adb kill-server` 后重连
  一次就变成 `device`，电视上没弹授权框（和 12-17 那次一样，见「注意」）。
- 电视 IP 这次是现查 mDNS 得到的，与文档占位不同（IP 会变，每次现查）。
- 2026-12-19 升级：aston314 版 **0.2.189 → 0.2.191**（release `v0.2.191`，2026-12-19 发布，
  versionCode 188 → 190），jycao2 版 **0.37.6+75 → 0.37.7+76**（release
  `kotlin-v0.37.7-build.76`，2026-12-18 发布，versionCode 10675 → 10676），
  两家 `adb install -r` 都成功、数据保留，全程未启动应用，SHA256 校验通过。
  MiniAct 仍是 v1.2（versionCode 70），没动。
- 这次 `adb kill-server` 后一次 `adb connect` 就连上、没弹授权；电视 IP 仍是每次现查（占位示例 192.0.2.10，以现场查到的为准）。
- 电视：小米 MiTV-MFTR0，Android 14，无线调试开着（端口 5555）。
- 2026-12-18 升级：只有 aston314 版有新版本，**0.2.188 → 0.2.189**（release `v0.2.189`，
  2026-12-18 发布），`adb install -r` 成功、数据保留，全程未启动应用。
  release 附的 `SHA256SUMS.txt` 校验通过。jycao2 版仍是 0.37.6+75（昨天已升），
  MiniAct 仍是 v1.2（versionCode 70），都没动。
- 这次 `adb connect` 一次连上、没再弹授权，电视的 IP 又换了（每次现查）。
- 2026-12-17 升级：只有 jycao2 版有新版本，**0.37.5+73 → 0.37.6+75**（release
  `kotlin-v0.37.6-build.75`，2026-12-16 发布，versionCode 10673 → 10675），
  `adb install -r` 成功、数据保留，全程未启动应用。release 附的 `SHA256SUMS` 校验通过。
  aston314 版最新仍是 0.2.188，MiniAct 最新仍是 v1.2（versionCode 70），都没动。
- 这次首次 `adb connect` 报 `failed to authenticate` / `unauthorized`，
  `adb kill-server` 后重连两次才变成 `device`（见「注意」）。
- 2026-12-13 升级：只有 jycao2 版有新版本，**0.37.4+72 → 0.37.5+73**（release
  `kotlin-v0.37.5-build.73`，2026-12-13 发布），`adb install -r` 成功、数据保留，
  全程未启动应用。release 附的 `SHA256SUMS` 校验通过。
  aston314 版最新仍是 0.2.188，MiniAct 最新仍是 v1.2（versionCode 70），都没动。
- 2026-12-10 升级：只有 jycao2 版有新版本，**0.37.3+71 → 0.37.4+72**（release `kotlin-v0.37.4-build.72`，
  2026-12-09 发布），`adb install -r` 成功、数据保留，装完已启动验证
  （进程活着、`topResumedActivity` 是它的 `MainActivity`）。
  aston314 版最新仍是 0.2.188（12-05），MiniAct 最新仍是 v1.2（versionCode 70），都没动。
- 这次 `adb connect` 直接连上、没再弹授权（和 12-07 那次不同）。
- 电视的 IP 经常变（DHCP 续租就换），每次现查。
- 下载的 APK 放在 `tmp/hongguo-tv/`（12-13 那次放 `tmp/jycao2/`），SHA256 用 release 里的 `SHA256SUMS` 校验过。
- 查版本：`adb shell dumpsys package <包名> | grep -E 'versionName|versionCode'`。
