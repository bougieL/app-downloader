# Moonlight 桌面版（moonlight-qt）

Moonlight 的 PC 端游戏串流客户端：从另一台运行 Sunshine（或 NVIDIA GameStream）的电脑接收画面和声音，把本机的键鼠/手柄输入发回去。

- 仓库：<https://github.com/moonlight-stream/moonlight-qt>
- 许可证：GPL-3.0+
- 角色：**只能当客户端**（接收端）。Linux 上要当主机端用 Sunshine，见文末。

与 `docs/tv/moonlight.md` 的区别：那份是电视上装的 Android 客户端（moonlight-android），这份是桌面客户端 moonlight-qt。

## 分发方式

GitHub Release（当前 v6.2.0）的资产：

| 平台 | 资产 |
| --- | --- |
| Linux | `Moonlight-<版本>-x86_64.AppImage`（只有这一种） |
| macOS | `Moonlight-<版本>.dmg` |
| Windows | `MoonlightSetup-<版本>.exe`、`MoonlightPortable-{x64,arm64}-<版本>.zip` |
| Steam Link | `Moonlight-SteamLink-<版本>.zip` |
| 源码 | `MoonlightSrc-<版本>.tar.gz` |

**Linux 没有 deb / rpm**。按本项目约定不装 AppImage（不进包管理器、依赖和更新都不受管、可能需要 FUSE），所以 Linux 走 Flatpak：Flathub 的 `com.moonlight_stream.Moonlight`，版本与 release 同步。Fedora 官方源（dnf）里没有这个包。

## 安装（Linux，Flatpak）

```bash
flatpak install -y --user flathub com.moonlight_stream.Moonlight
```

- 本机 `flathub` 在 system 和 user 各有一个（都指向 USTC 镜像），命令行里写明 `--user flathub` 避免歧义；另有 `flathub-1`（官方源）可选。
- 依赖运行时 `org.freedesktop.Platform`（当前 freedesktop-sdk-26.08.6）。
- 启动：`flatpak run com.moonlight_stream.Moonlight`，或在 GNOME 应用网格里搜 Moonlight。

## 检测当前安装方式

```bash
flatpak --user list --app --columns=application,version,origin | grep -i moonlight
```

origin 为 `flathub`、版本与 release 对得上即为 Flatpak 安装。

## 更新

**沿用 Flatpak，不要换方式。**

```bash
flatpak --user update com.moonlight_stream.Moonlight
```

## 其他平台

- macOS：下载 `.dmg`，把 Moonlight.app 拖进 `/Applications`。
- Windows：跑 `MoonlightSetup-*.exe`；免安装用 `MoonlightPortable-*.zip`。

## 注意

- 仓库：<https://github.com/SunshineStream/Sunshine>，本机安装记录见 `docs/sunshine.md`。配对流程：客户端里添加主机 IP → 客户端显示一串 PIN → 在 Sunshine 的 Web UI（`https://localhost:47990`）里输入。
- 本机已装 Sunshine（rpm 方式，见 `docs/sunshine.md`），本机 Moonlight 桌面版也可用来连本机 Sunshine 自测。
- Moonlight 走的是 Sunshine / GameStream 协议，只在局域网或组网（VPN、Tailscale）内直连，不是自带中继的公网方案。
