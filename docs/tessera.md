# Tessera

- 仓库地址：https://github.com/bougieL/terminal-manager-releases

Electron 桌面终端管理器，通过 GitHub Release 对外发布安装包。

## 资产与安装（按平台）

### Linux

| 架构 | deb | rpm | AppImage |
| --- | --- | --- | --- |
| x86_64 | `tessera_<版本>_amd64.deb` | `tessera-<版本>.x86_64.rpm`（2026-12-05 起有） | `tessera-<版本>.AppImage` |

系统级安装（需要 sudo）：

```bash
sudo apt install ./tessera_<版本>_amd64.deb
# Fedora / RHEL：
sudo dnf install ./tessera-<版本>.x86_64.rpm
```

不想用 sudo 就用 AppImage：`chmod +x` 后直接运行，或放 `~/apps/tessera/` 再软链到 `~/.local/bin/tessera`。
（项目约定优先 deb / rpm，AppImage 只在上游没提供时作备选。）

目前只发布 x86_64 资产，arm64 机器需要自己用源码构建或等待发布。

### macOS

资产：`tessera-<版本>.dmg`（挂载后拖 `Tessera.app` 进 `/Applications`）、`Tessera-<版本>-arm64-mac.zip`（免安装 `.app`，只有 arm64 版）。

macOS 端暂时只有 Apple Silicon（arm64）构建。

### Windows

资产：`tessera-<版本>-setup.exe`（安装器）。

## 忽略的文件

同一个 release 里还有 electron-updater 的元数据，别当安装包下载：

- `latest.yml` / `latest-linux.yml` / `latest-mac.yml`：自动更新索引
- `*.blockmap`：差分更新用
- `builder-debug.yml`：构建调试信息

## 注意

- 升级前先退出正在运行的 Tessera，否则安装器覆盖不了正在占用的文件。
- Electron 应用用 AppImage 运行时，文件本身要可执行（`chmod +x`）。
- `latest-linux.yml` 里的 sha512 只对 AppImage 有效，对 `.deb` 无效（记录的大小和哈希都对不上实际发布
  的 deb，估计是打包后重传过的）。校验 deb 别拿 yml 比，直接用 `dpkg-deb -I <包>` 看 Version 对不对。
- `tessera --version` 不会打印版本号，会直接拉起 GUI 主进程并挂住，要看版本用 `dpkg -l tessera`。
- **脚本/非交互终端里 `sudo apt install ./xxx.deb` 会刷一串 debconf front-end 警告**
  （`debconf: 无法初始化前端界面：Readline / Teletype ... 这个界面要求可控制的 tty`），
  最后回落到 `Noninteractive` 并正常装完。属正常现象，不影响结果，不必因此重跑。
- **`gh release download` 会直接报网络错误，重跑即可**（2026-11-10 实测）：
  `Get "https://api.github.com/repos/bougieL/terminal-manager-releases/releases/tags/v1.27.2": EOF`，
  同一个命令重跑一次就下好了。
- **本机状态（2026-12-05 迁到 rpm）**：Fedora 45 (Workstation) / x86_64，
  `sudo dnf install ./tessera-1.31.2.x86_64.rpm` 装的（1.28.0 AppImage → 1.31.2 rpm），
  `rpm -q tessera` → `tessera-1.31.2-1.x86_64`，装在 `/opt/Tessera`，
  桌面项 `/usr/share/applications/tessera.desktop`、图标 `/usr/share/icons/hicolor/512x512/apps/tessera.png` 都由包提供。
  原 AppImage 装法已清掉：`~/apps/tessera/`、`~/.local/bin/tessera` 软链、
  `~/.local/share/applications/tessera.desktop`（旧的那份指向手装路径）都已删除。
- **本机状态（2026-12-09 升级）**：Fedora 45 / x86_64，rpm 1.31.4 → **1.31.5**
  （`sudo dnf install ./tessera-1.31.5.x86_64.rpm`），升级时实例未运行。
- **本机状态（2026-11-10 核实）**：Debian 13 (trixie) / amd64，
  `dpkg -l tessera` 显示 1.27.2（从 1.27.0 升级），deb 装在 `/opt/Tessera`，
  桌面项 `/usr/share/applications/tessera.desktop`。
- **本机状态（2026-12-19 升级）**：rpm 原地升级 1.31.5 → **1.32.3**
  （`sudo dnf install ./tmp/tessera/tessera-1.32.3.x86_64.rpm`）。
  本地 `@commandline` 包安装会打印 `skipped OpenPGP checks`，是正常提示不是失败。
  升级时不启动应用；要让运行中的实例用上新版本，需由用户自己重启 Tessera。
- **本机状态（2026-12-29 升级）**：rpm 原地升级 1.32.3 → **1.33.1**
  （`sudo dnf install ./tmp/rpms/tessera-1.33.1.x86_64.rpm`），实例未运行。
