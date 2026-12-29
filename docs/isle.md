# Isle

GNOME 顶栏中的“刘海式”信息岛：音乐歌词、通知、日历、专注计时、任务、剪贴板货架、
屏幕使用时间和可选 AI 助手。

## 仓库

`zickrian/isle`

## 资产与版本清单

Linux 只支持 GNOME Shell 46 到 51 的 64 位 Intel / AMD PC；Fedora 40 到 45 可用。

| 版本 | Linux x64 资产 |
| --- | --- |
| 1.8.6 | `isle-1.8.6-1.x86_64.rpm`、`isle_1.8.6_amd64.deb`、`isle-1.8.6-x86_64-linux.tar.gz` |

## 安装方式清单

- **Fedora RPM**：官方 Release 提供 `.x86_64.rpm`，系统级安装，包含 GNOME Shell 扩展、
  D-Bus 服务、用户级 systemd 单元和命令。沿用更新命令：下载新 RPM 后
  `sudo dnf install ./isle-<版本>-1.x86_64.rpm`。
- **Debian / Ubuntu DEB**：适合 Debian 13、Ubuntu 24.04 及更新。
  沿用更新命令：`sudo apt install ./isle_<版本>_amd64.deb`。
- **用户级脚本**：从 `*-linux.tar.gz` 解包后执行 `./install.sh`，装到用户目录并优先于系统包。
  不适合作为 Fedora 上 RPM 更新通道；一旦混用，先判断哪个安装占用了 GNOME Shell 加载路径。

## 检测当前安装方式

```bash
command -v isled
readlink -f "$(command -v isled)"
rpm -qf "$(readlink -f "$(command -v isled)")"
gnome-extensions info isle@zickrian.github.io
```

- `rpm -qf` 返回 `isle-<版本>`：官方 RPM。
- 真实路径含 `~/.local`，且 RPM 未命中：用户级脚本安装。
- `command -v isled` 为空时，检查 `~/.local/bin/isled` 和
  `~/.local/share/gnome-shell/extensions/isle@zickrian.github.io`。

## 更新

沿用检测出的方式。RPM 方式：

```bash
version=1.8.6
mkdir -p tmp/isle
gh release download "v${version}" --repo zickrian/isle \
  --pattern "isle-${version}-1.x86_64.rpm" \
  --pattern "isle-${version}-1.x86_64.rpm.sha256" --dir tmp/isle --clobber
(cd tmp/isle && sha256sum -c "isle-${version}-1.x86_64.rpm.sha256")
sudo dnf install -y "tmp/isle/isle-${version}-1.x86_64.rpm"
```

升级后需要注销并重新登录，GNOME Shell 才会加载新扩展。

## 启用

```bash
gnome-extensions enable isle@zickrian.github.io
```

首次安装 RPM 后先重新登录；已登录会话不会自动发现新的系统级 GNOME Shell 扩展。

## zsh 支持

`isled` 是守护进程，不提供常规 shell 补全。辅助命令由 RPM 安装到系统 PATH。

## 注意

- 可选语音助手要先运行 `isle-setup-voice`；下载模型前确认磁盘空间和网络策略。
- RPM 无 GPG 签名；安装前必须校验 Release 附带的 SHA-256。
- 卸载系统级包前，若多个用户用过扩展，按上游要求先执行
  `isled --unhook-all`，再删除或升级包。

- **本机状态（2026-12-27 升级）**：RPM 方式 1.8.6 → **1.9.2**（下载
  `isle-1.9.2-1.x86_64.rpm` 和 `.sha256`，`sha256sum -c` 通过后 `sudo dnf install`）。
  Shell 扩展部分要注销重登才会加载新版。
- **本机状态（2026-12-29 升级，另一台 Fedora 45 机器）**：RPM 方式 1.8.6 → **1.9.2**，
  同样下 rpm + `.sha256` 校验后 `sudo dnf install`（这台机器没经历过 12-27 那次升级）。
  扩展新版同样要注销重登才加载。
