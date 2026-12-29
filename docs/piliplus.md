# PiliPlus

- 仓库地址：https://github.com/bggRGjQaUbCoE/PiliPlus
- 许可证：GPL-3.0

用 Flutter 写的 B 站第三方客户端，支持 Android / iOS / Windows / macOS / Linux。
Linux 桌面版是**原生渲染**（Flutter 自绘，不走 WebView），播放器用 media_kit + mpv（libmpv）。

选它的理由：Linux 上没有 WebView 的 B 站客户端里，它 star 数最高（20k+）、更新最勤，
并且提供 deb / rpm 包（不用 AppImage）。

## Release 资产

Tag 是**纯版本号，没有 `v` 前缀**（如 `2.2.1`）。资产名规则：

```
PiliPlus_<平台>_<版本>[+<commit>]_<架构>.<扩展>
```

Linux amd64 同一版里给 4 种包：

| 资产名 | 说明 |
| --- | --- |
| `PiliPlus_linux_<版本>+<commit>_amd64.rpm` | Fedora / RHEL 系，**本机用的就是这个** |
| `PiliPlus_linux_<版本>+<commit>_amd64.deb` | Debian / Ubuntu 系 |
| `PiliPlus_linux_<版本>+<commit>_amd64.tar.gz` | 免安装，整目录解压即用 |
| `PiliPlus_linux_<版本>+<commit>_amd64.AppImage` | AppImage（本项目不装，见 README 约定） |

其它平台：Android `apk`、iOS `ipa`、macOS `dmg`、Windows `x64_portable.zip` / `x64_setup.exe`。
Release 里**没有校验和文件**（无 `checksums.txt` / `SHA256SUMS`），只能靠 dnf 的包签名校验。

## 安装方式清单

装的时候选了哪种，以后就更新哪种。

| 安装方式 | 识别特征 | 沿用该方式的更新命令 |
| --- | --- | --- |
| rpm（dnf） | `rpm -q piliplus` 有输出；`/usr/bin/piliplus` 存在 | 下载新 rpm 后 `sudo dnf install ./PiliPlus_linux_<版本>+<commit>_amd64.rpm` |
| deb（apt / dpkg） | `dpkg -l piliplus` 有输出；`/usr/bin/piliplus` 存在 | `sudo apt install ./PiliPlus_linux_<版本>+<commit>_amd64.deb` |
| tar.gz 免安装 | 存在解压出来的 `PiliPlus/` 目录（内有 `piliplus` 和 `data/`） | 下载新 tar.gz 整目录替换 |
| AppImage（不建议） | 存在 `PiliPlus_linux_*.AppImage` 文件 | 下载新 AppImage 覆盖 |

Flathub 上**没有** PiliPlus 官方包，不要指望 `flatpak install` 能装。

## 检测当前安装方式

```bash
rpm -q piliplus              # rpm
dpkg -l piliplus             # deb
ls /opt/PiliPlus/piliplus    # rpm / deb 都装在 /opt
command -v piliplus         # 有输出 → 已装（软链到 /opt/PiliPlus/piliplus）
```

判断不出来就问用户，不要猜。

## 更新

```bash
# 1. 看最新版本号（tag 无 v 前缀）
gh api repos/bggRGjQaUbCoE/PiliPlus/releases/latest --jq '.tag_name, (.assets[].name)'

# 2. 下载对应 rpm
gh release download <tag> --repo bggRGjQaUbCoE/PiliPlus \
  --pattern 'PiliPlus_linux_*_amd64.rpm' --dir tmp/piliplus --clobber

# 3. 沿用 rpm 安装
sudo dnf install ./tmp/piliplus/PiliPlus_linux_<版本>+<commit>_amd64.rpm
```

**先退出正在运行的 PiliPlus 再升级**：程序文件在 `/opt/PiliPlus/`，运行中占用会让替换失败。

rpm 方式装的包在 dnf 里记为 `@commandline`（本地安装），**`dnf upgrade` 不会自动更新它**，
每次更新都要手动下载新 rpm 再装，和其他手动下载本地包安装的应用一样。

## 注意

- **依赖比看上去多**。rpm 声明的依赖包含 `webkit2gtk4.1`、`javascriptcoregtk4.1`、
  JRE（`libjvm.so`）、`mpv-libs`。其中 `mpv-libs` 会再带进 `compat-lua-libs`、
  `vapoursynth-libs`、`mujs`，并顺带装上 `yt-dlp`（mpv-libs 的 weak dependency）。
  这些都由 dnf 自动解决，不用手动装。
- webkit2gtk 只是 Flutter 那个 `webview` 插件的依赖被 rpm 声明进去了，
  **界面本身是原生渲染的**，不是套网页壳。
- 桌面入口在 `/usr/share/applications/com.example.piliplus.desktop`，
  `Exec=piliplus %u`，图标名 `piliplus`；rpm 的 postinstall 脚本会刷新
  desktop 数据库和图标缓存，卸载时也会执行对应的 postuninstall。
- 数据目录：`~/.local/share/com.example.piliplus/hive`（Hive 本地库，登录状态、缓存等）。
  日志写在 `~/文档/.pili_logs.json`——注意它写进「文档」目录而不是 `~/.cache`，
  升级不会动它。
- 在 GNOME Wayland 下启动时 journal 里会出现
  `Unable to load  from the cursor theme` 和 `package:media_kit_libs_linux registered.`，
  都是无害的提示，不是报错。
- 从终端启动时如果立刻退出且退出码为 0，先确认是不是已经有一个实例在跑
  （菜单里再点一次图标即可复用已有实例）。

**本机状态（2026-11-29 核实）**：Fedora 45 (Workstation) / x86_64，
从 `bggRGjQaUbCoE/PiliPlus` 的 `2.2.1` 下载 `PiliPlus_linux_2.2.1+5655_amd64.rpm`，
用 `sudo dnf install ./...rpm` 安装成功，版本 `piliplus-2.2.1+5655-1.x86_64`，
程序在 `/opt/PiliPlus/piliplus`，`/usr/bin/piliplus` 是指向它的软链。

- **本机状态（2026-12-29 升级）**：rpm 2.2.1+5655 → **2.2.2+5717**（tag `2.2.2-pre`）。
  `releases/latest` 指向 tag `2.2.2-pre2`，但它的 rpm 资产只有 11 KB——上游传坏的包
  （`rpm -qip` 能正常读出 Version，`curl` 也下得动，别当成下坏了重试），改下
  `2.2.2-pre` 的 15.5 MB 正常包。升级时实例未运行，`gh release download`
  偶发下出截断包，换 `curl -fL -C -` 重下即可。
