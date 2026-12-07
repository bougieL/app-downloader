# Flameshot

- 仓库地址：https://github.com/flameshot-org/flameshot
- 最新版本：v15.0.0（2026-11-07）
- 功能强大的跨平台截图工具，支持区域截图、标注、上传到图床等。

## 资产与安装（按平台）

### Linux

Release 的每个资产是 **zip 包**，里面才是对应发行版的 rpm / deb（外加同名的 `.sha256sum`）：

```
flameshot-v<版本>+git<commit>-artifact-<发行版>-<架构>.zip
flameshot-v<版本>+git<commit>-artifact-<发行版>-<架构>.zip.sha256sum
```

发行版与架构变体：

| 发行版 | 资产关键词 |
| --- | --- |
| Fedora | `fedora-43-x86_64` / `fedora-44-x86_64` |
| Debian | `debian-13-amd64` / `arm64` / `armhf` |
| Ubuntu | `ubuntu-24.04-amd64` / `arm64`、`ubuntu-26.04-amd64` / `arm64` |

**只装里面的 rpm / deb，不装 AppImage / flatpak / snap。**

下载、校验、解压：

```bash
mkdir -p tmp/flameshot
gh release download <版本> --repo flameshot-org/flameshot \
  --pattern 'flameshot-v<版本>+git<commit>-artifact-fedora-44-x86_64.zip*' \
  --dir tmp/flameshot --clobber
cd tmp/flameshot
sha256sum -c ./*.zip.sha256sum
unzip -o -q ./*.zip
sha256sum -c ./*.rpm.sha256sum   # 再验 zip 内的 rpm
```

安装（Fedora 用 dnf）：

```bash
sudo dnf install ./flameshot-<版本>-1.fc44.x86_64.rpm
```

验证：`rpm -q flameshot`、`flameshot --version`。

### macOS

资产：`Flameshot-<版本>-macos-arm64.dmg` / `Flameshot-<版本>-macos-intel.dmg`，均带 `.sha256sum`。
挂载后拖进 `/Applications`。

### Windows

资产：`Flameshot-<版本>-win64.msi`（安装器）、`flameshot-<版本>-win64.zip`（免安装），均带 `.sha256sum`。

## 注意

- **没有 Fedora 45 的官方包**：Release 最高只到 `fedora-44-x86_64`。实测 fc44 的 rpm 在 Fedora 45 上
  依赖全部满足（本机 Qt6 6.11.2、glibc 2.44 均兼容），dnf 会从官方仓库自动补 `kf6-kguiaddons`。
  先用 `dnf install --assumeno ./<包>.rpm` 模拟安装确认依赖可解析，再真正装。
  Fedora 数字版本往前兼容的情况下可以照此处理；跨大版本（Qt6 / glibc 主版本落后）要先查依赖。
- **安装路径是 `/usr/sbin/flameshot`，不是 `/usr/bin`**（Fedora 45 usr-merge 的结果）。
  `command -v flameshot` 返回 `/usr/sbin/flameshot`；普通用户的 PATH 通常含 `/usr/sbin`，可直接调用。
  文档里不要写死 `/usr/bin/flameshot`。
- **dnf 装本地 rpm 的提示属正常**：`skipped OpenPGP checks for 1 package from repository: @commandline`
  —— 本地文件没有仓库签名；`Warning: Pending offline transaction has been invalidated. To reschedule,
  run: dnf5daemon-server` —— 本次事务把之前排队等重启的离线事务作废了，与本次安装无关。
- **用 `flameshot --version` 验证，不要指望无显示环境启动 GUI**：纯终端会话里没有图形会话，
  跑 `flameshot` 图形界面会失败，这是环境问题不是安装问题。
- **本机状态（2026-12-06 安装）**：Fedora 45 (Workstation) / x86_64，
  `sudo dnf install ./flameshot-15.0.0-1.fc44.x86_64.rpm`，`rpm -q flameshot` 显示
  `flameshot-15.0.0-1.fc44.x86_64`，`flameshot --version` 输出 `Flameshot v15.0.0 (f4f2e4e) / Compiled with Qt 6.11.2`。
