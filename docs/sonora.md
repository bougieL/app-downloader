# Sonora

- 仓库：<https://github.com/sonorahq/sonora>
- 简介：GPUI 原生音乐流媒体客户端（Rust），音乐源为 YouTube Music；明确不绕过平台的订阅限制
  （平台要求订阅才能播放的，Sonora 同样要求），不做下载/抓取受保护内容的功能。
- 上下游：基于 `ytmusic-rs`（部分实现参考 yt-dlp）；Linux 官方分发走自托管 flatpak 仓库。

## 平台资产命名规则

release 资产统一带版本号，`<V>` = 版本（如 `0.55.0`）：

| 平台 | 资产 |
| --- | --- |
| Linux x86_64 | `sonora-v<V>-x86_64.flatpak`（单文件 bundle）、`sonora-v<V>-x86_64.AppImage`、`sonora-v<V>-x86_64-unknown-linux-gnu`（裸二进制） |
| Linux aarch64 | 同上，`aarch64` 变体 |
| macOS | `sonora-v<V>-macos.dmg` |
| Windows x64 / arm64 | `Sonora-Setup.exe` / `Sonora-Setup-arm64.exe`，便携版 `sonora-v<V>-x86_64-pc-windows-msvc.exe` |

- 校验：`SHA256SUMS`。
- **Linux 没有 deb/rpm**。按本仓库约定不用 AppImage；官方推荐的 Linux 方式是 flatpak 仓库（见下），
  单文件 `.flatpak` bundle 只在需要离线装时用（`flatpak install --user <文件>`，但不走更新通道）。

## 安装（Linux，flatpak 官方仓库）

remote 名 `sonora`（user 级），app id `io.github.nolight132.sonora`，stable 分支，
仓库带 GPG 签名（key 内嵌在 flatpakref 里）；runtime 来自 flathub：

```bash
flatpak install --user https://sonorahq.github.io/sonora/sonora.flatpakref
```

flatpakref 地址若失效，从 README「Linux / Flatpak」一节取最新链接。

桌面入口 `io.github.nolight132.sonora.desktop` 由 flatpak 自动生成在
`~/.local/share/flatpak/exports/share/applications/`，无需手动配。

## 检测当前安装方式

```bash
flatpak list --user --app | grep -i sonora        # app id + 版本 + remote
flatpak info io.github.nolight132.sonora          # Origin 应为 sonora（自托管仓库）
flatpak remotes | grep sonora                     # remote 在不在
```

## 更新

remote 加过以后就是普通 flatpak 更新，不换方式：

```bash
flatpak update --user io.github.nolight132.sonora
```

flatpak stable 通道跟随上游 release（通常 release 后同步推送到自托管仓库）。
上游仓库地址 `sonorahq/sonora`，对版本时看 GitHub 最新 release tag（如 `v0.55.0`）。

- **本机状态（2026-12-29 升级）**：`flatpak update --user` 从 0.55.1 升到 **0.55.2**（sonora 远程正常通道）。
