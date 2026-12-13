# B 站相关 TV 客户端（多个共存）

电视（小米 MiTV，Android 14，armeabi-v7a 纯 32 位）上装了 5 个 B 站相关的应用，
包名互不相同，可共存。升级时**先认包名再找上游**，别看应用名（重名很多）。

| 包名 | 应用名 | 电视上版本 | 上游 / 来源 | 升级方式 |
| --- | --- | --- | --- | --- |
| `dev.frost819.bv` | BV | 0.3.15.r892 | [frost819/BV](https://github.com/frost819/BV) 旧序列，止于 r909（0.3.17） | 见下「BV → newBV」 |
| `dev.frost819.newbv` | new BV | 1.2.3 | 同仓库 v1.x tag（资产名 `newBV_*`），实为 [Frost819/newBV](https://github.com/Frost819/newBV) 重写版 | 下新 release 直接装 |
| `com.guozhigq.pilipala.custom.tv` | pilipala TV | 1.0.55 | 私有构建（自编译 fork），上游 guozhigq/pilipala 的 release（1.0.27）反而更旧 | 自己构建后 `adb install -r` |
| `com.V2.blb5` | BBLL | 1.5.5 | [xiaye13579/BBLL](https://github.com/xiaye13579/BBLL)，上游 release 止于 v1.5.2（2025-02） | 装的 1.5.5 比上游新，来源渠道待确认，暂无更新 |
| `com.bili.tv.bili_tv_app` | BiliTV | 1.2.1 | [Hyper-Beast/BiliTV](https://github.com/Hyper-Beast/BiliTV) | 下 release 的 `v7a-*.apk`，`adb install -r` |
| `com.xiaodianshi.tv.yst` | 云视听小电视 | 1.8.9 | 官方（小米商店 / 电视应用商店） | 电视上的商店更新，无 GitHub |

**别搞混**：`com.cibn.tv` 是 **CIBN酷喵（优酷电视版）**，和 B 站无关。

## BV → newBV（重要）

上游 2026-09 起把 BV 整个重写，发布成**独立包名**：

- 旧：`dev.frost819.bv`，versionCode 序列 r829→r909（0.3.x），2026-06 后不再更新；
- 新：`dev.frost819.newbv`，versionCode 序列**重置**（123→…），应用名 "new BV"。

所以：

- 装新版**不是升级**，是装一个新应用，两者共存；旧版的登录、历史都留在旧包里；
- 新版首次要重新登录；
- 旧版资产名带 `_universal`（`BV_892_..._universal.apk`），新版叫 `newBV_<code>_<ver>_release.apk`；
- 新版 release 发布在 frost819/BV 的 v1.x tag 下，但仓库本体是 Frost819/newBV。

## 上游版本号坑

- **BiliTV v1.2.2 的 APK 忘了改版本号**：tag 是 v1.2.2（2026-02-11），
  但 `aapt2 dump badging` 读出来还是 `versionCode='1001' versionName='1.2.1'`。
  `adb install -r` 同版本码也允许替换，能装上，装完 `dumpsys` 显示的还是 1.2.1——
  以 tag 为准，别以为装错了。
- **BBLL 装的比上游 release 新**（1.5.5 > 1.5.2）：来源不是 GitHub release，
  别按上游 tag 判断新旧。

## 工具：读 APK 的包名 / 版本号 / 应用名 / ABI

```bash
mise install android-sdk@latest
SDK=$(mise where android-sdk)
yes | "$(ls -d "$SDK"/cmdline-tools/*/bin/sdkmanager)" --sdk_root="$SDK" "build-tools;35.0.0"
AAPT2=$(ls -d "$SDK"/build-tools/*/aapt2 | head -1)
"$AAPT2" dump badging <apk> | grep -E "^package:|application-label:'|native-code"
```

电视上已装应用的版本：

```bash
adb connect <电视IP>:5555   # IP 每次现查：avahi-browse -rpt _adb._tcp
adb shell dumpsys package <包名> | grep -E 'versionName=|versionCode=|lastUpdateTime'
```

不确定某个包是什么应用时：`adb pull $(adb shell pm path <包名> | head -1 | sed 's/package://')`
拉下来用 aapt2 读 `application-label`。

## 本机状态（2026-12-13 更新）

- 2026-12-13 检查：五个应用全部已是最新，无升级动作。
  上游 `frost819/BV` 的 `releases/latest` 现在指向 v1.x tag（newBV），老序列的 r909
  要用 `gh api repos/frost819/BV/releases/tags/r909` 取，asset 名 `BV_908_0.3.17.r908...universal.apk`
  （**tag 是 r909，asset 文件名却是 r908**）。旧 BV 装的是 r892，不在升级范围。
- 新装 `dev.frost819.newbv` 1.2.3（r244），与旧 BV 共存，旧版未动；
  旧版 r892 的 APK 留在 `tmp/blbl/` 作回滚。
- BiliTV 替换为上游 v1.2.2 tag 的包（版本号仍显示 1.2.1，见上），替换后启动验证正常。
- BBLL（1.5.5）、pilipala TV（1.0.55，私有构建）、云视听小电视（1.8.9，商店更新）无动作。
- 如果确定迁移到 newBV 并重新登录后，旧 `dev.frost819.bv` 可以卸载（先确认新版没有缺的功能）。
