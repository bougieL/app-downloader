# magpie

- 命令：`magpie`
- 源码仓库：https://github.com/yetone/magpie
- 发布仓库（带构建证明）：https://github.com/yetone/magpie-releases
- 官网：https://usemagpie.ai
- 文档：https://usemagpie.ai/docs/start
- Release：https://github.com/yetone/magpie-releases/releases/latest

把多个付费 plan（Claude / ChatGPT / Copilot / GLM / Kimi 等）汇成一个本地网关，
让任意 agent 用任意模型；附带菜单栏/窗口 GUI、TUI、Web UI 和 CLI。
Linux 的 GUI 是裸二进制，依赖 GTK 3 + WebKitGTK 4.1；TUI/CLI 是静态二进制，不依赖它们。

## 资产与版本清单

release 在 `yetone/magpie-releases`，资产按 `<产品>-<平台>-<架构>` 命名，是**没有扩展名的裸二进制**：

| 平台 / 架构 | 桌面端（GUI） | 终端版（TUI / Web UI / CLI） |
| --- | --- | --- |
| Linux x86_64 | `magpie-linux-amd64` | `magpie-cli-linux-amd64` |
| Linux arm64 | `magpie-linux-arm64` | `magpie-cli-linux-arm64` |
| macOS x86_64 / arm64 | `magpie-darwin-<架构>.zip` / `.dmg` | `magpie-cli-darwin-<架构>` |
| Windows x86_64 / arm64 | `magpie-windows-<架构>.exe` | `magpie-cli-windows-<架构>.exe` |
| Android / Termux | — | `magpie-cli-android-<架构>` |

另有 `SHA256SUMS` / `SHA256SUMS.sig`，以及增量包（`*.from-<旧版本>.zst`）和 `DELTAS.json`。

**Linux 上游没有 deb / rpm，也没有 AppImage 或 flatpak**，只有裸二进制；
官方安装脚本把它放进 `~/.local/bin/magpie`，并用 `usemagpie.ai/api/latest` 里的 SHA-256 校验每个下载。
这里禁的是 AppImage，不是裸二进制；CLI/单文件工具按项目约定放 `~/.local/bin`。

## 安装方式清单

**装的时候选了哪种，以后更新就用哪种。**

| 安装方式 | 识别特征 | 沿用该方式的更新命令 |
| --- | --- | --- |
| 官方安装脚本 | 真实路径是 `~/.local/bin/magpie` 的普通文件（不是软链），不在包管理器目录里 | `magpie update` |
| 手动下载 Release 二进制 | 同上（脚本本质也是下载 release 资产装到这个位置） | `magpie update` |
| go install | 真实路径在 `GOBIN` / `~/go/bin/` 下 | `go install github.com/yetone/magpie@latest` |
| nix | 真实路径含 `/nix/store/` | `nix profile upgrade github:yetone/magpie-releases` |
| Docker | 容器镜像 | 重新拉镜像 |

官方安装脚本（Linux / macOS）：

```bash
curl -fsSL https://usemagpie.ai/install.sh | sh
```

选项：

```bash
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --gui     # 强制桌面端
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --tui     # 强制终端版（MAGPIE_CLI=1 同效）
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --proxy http://<host>:<port>
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --mirror https://<mirror-prefix>/
```

默认选择：**有图形会话且 GTK 3 + WebKitGTK 4.1 就绪 → 桌面端**；无桌面 → 终端版。
桌面端会装到 `~/.local/bin/magpie`，并写菜单项 `~/.local/share/applications/magpie.desktop`、
图标 `~/.local/share/icons/hicolor/256x256/apps/magpie.png`，并注册 `magpie://` 处理器。

Fedora 上 WebKitGTK 4.1 的包名是 `webkit2gtk4.1`（提供 `libwebkit2gtk-4.1.so.0`）；
脚本检测到缺库时会用 `sudo dnf install -y webkit2gtk4.1` 自动装（需 sudo 时先说明用途）。
其他系的包名见脚本里 `gui_packages()`。想完全避开 sudo 就先自己装好库，或选 `--tui`。

卸载（会先断开所有 agent 并恢复各自原来的配置）：

```bash
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --uninstall          # 保留 ~/.config/magpie
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --uninstall --purge   # 连设置一起删
```

## 检测当前安装方式

更新前必须检测出当前方式，然后沿用它（脚本装的才用 `magpie update`；go / nix 装的不要混）。

```bash
command -v magpie
readlink -f "$(command -v magpie)"
which -a magpie          # 装了多份时看 PATH 上生效的是哪个
```

按**路径片段**对照：

| 真实路径片段 | 安装方式 |
| --- | --- |
| `~/.local/bin/magpie`，普通文件，不在下面这些目录里 | 官方脚本 / 手动下载 |
| 在 `GOBIN` / `~/go/bin/` 下 | go install |
| 含 `/nix/store/` | nix |

脚本装的二进制不是软链，`readlink -f` 拿到的还是它自己，所以以路径和上面的判据为准。

## 更新

**沿用检测出来的安装方式，不要换方式。**

```bash
magpie update check      # 只看有没有新版
magpie update            # 脚本 / 手动下载的那份自更新（原地替换二进制）
magpie update channel stable|daily|every
magpie update auto on    # 自动更新
```

`magpie update` 内部按官方清单下载新二进制并校验 SHA-256。GUI 版和终端版是同一个
`magpie` 命令（脚本按当前构建替换），不用分别更新。
go / nix 装的按上表用自己的命令更新，别跑 `magpie update` 去替换别人管的文件。

更新完核对版本：

```bash
magpie --version
```

## zsh 支持

`magpie` 没有 shell 补全子命令（`magpie completion ...` 会被当成 agent 名报错），
没有现成的 `_magpie` 可生成。命令在 `~/.local/bin`，由
`~/.oh-my-zsh/custom/conf/project-cli.zsh` 加进 PATH，可直接在 zsh 里跑。
详见 `docs/oh-my-zsh.md`。

## 注意

- **本机状态（2026-12-12 安装）**：Fedora 45 (Workstation) / x86_64，
  `curl -fsSL https://usemagpie.ai/install.sh | sh` 装的 **GUI 桌面端**，版本 `0.1.6332`，
  脚本自动校验 SHA-256，装在 `~/.local/bin/magpie`（普通文件）。
  本机 GTK 3 + `webkit2gtk4.1` 已就绪，全程没有用 sudo。
- **本机状态（2027-01-01 升级）**：同一种装法，`magpie update` 从 0.1.8138 升到 **0.1.8170**（stable 通道）。
- **`update check` 报的版本可能落后于 GitHub `releases/latest`**（2027-01 实测）：
  `magpie update check` 说 `0.1.8170 is out`，而 `yetone/magpie-releases` 的 latest 已经是 v0.1.8197。
  这不是失败：`magpie update` 只跟自己所在的发布通道走，更新完会打印
  `0.1.8170 is up to date on the stable channel`。要更新的版本以 `magpie update check` 为准，
  别为了追 GitHub 上的版本号去手动下载覆盖二进制。
- **`magpie update` 在慢节点上要下 40 分钟以上，别套短超时**（2027-01 实测）：
  它下的 `magpie-linux-amd64` 是约 147 MB 的单连接下载，按连接限速时只有 50–60 KB/s
  （见 `docs/mirrors.md` 的「大文件用 aria2c 多连接」）。外面套 `timeout 600` 的那次被杀后
  `magpie --version` 还是旧版，命令又是 `| tail` 接的，退出码是 0，看上去像成功了。
  放到后台、不套超时重跑才下完（20:43 开始，21:27 结束）。下完以 `magpie --version` 为准。
- **更新器自己会拉起新版的常驻进程**（2027-01 实测）：`magpie update` 最后会打印
  `magpie 0.1.8138 restarts into 0.1.8170 now, handing its gateway over: nothing in flight is cut`，
  然后自己启动一个新的 `magpie tray` 进程（跑的是新版二进制）。正在开着的 GUI 窗口进程不会被杀，
  但它跑的还是已被替换的旧文件（`ls -l /proc/<pid>/exe` 末尾带 `(deleted)`），
  要完全用上新版得用户自己重开一次 GUI。
- 别直接跑裸 `magpie` 来「试探」有没有装——它是 GUI，会开窗口；用 `magpie --version`、
  `magpie ls`、`magpie --help`。
- GUI 是链接 glibc 的二进制，在 musl 系统（Alpine）上起不来，那里用 `--tui`。
- magpie 通过改写各 agent 自己的配置来切换模型（Claude Code、Codex、Pi 等），
  `magpie <agent> disconnect` 和卸载脚本会恢复原来的设置；升级不会改配置，但装完确认一下
  没有非预期的模型变更。
- 本地网关默认监听 `127.0.0.1:3425`；订阅账号发现会读取各 agent 的登录信息，
  不想让它读就 `magpie accounts discovery off`。
- 设置、provider 和用量在 `~/.config/magpie`，`--uninstall` 不会删，`--purge` 才删。
- **Linux/GNOME 菜单里没图标**：现象是应用菜单里 magpie 显示通用图标或无图标，`Gtk.IconTheme`
  按名字查 `magpie` 返回 `None`。原因是安装脚本写的 `~/.local/share/applications/magpie.desktop`
  用了 `Icon=magpie`，依赖图标主题按名字查找；而用户级 `~/.local/share/icons/hicolor/` 下的
  `icon-theme.cache` 可能比图标文件旧，且该目录没有 `index.theme`，`gtk-update-icon-cache`
  会报 `No theme index file`，刷新不了缓存，名字就解析不到。解决：把该 `.desktop` 的 `Icon`
  改成图标文件的绝对路径 `Icon=<家目录>/.local/share/icons/hicolor/256x256/apps/magpie.png`
  （不展开 `~`，必须写绝对路径），再执行 `update-desktop-database ~/.local/share/applications`；
  仍不显示就注销重登让 GNOME Shell 重读。脚本重装会重写 `.desktop`，届时需再改一次。
- **本机状态（2026-12-19 升级）**：`magpie update` 自更新，0.1.6766 → **0.1.6767**。
  脚本提示旧实例会在窗口闲置后或最多 10 分钟内自动切到新版（`magpie update --force` 可立即切换），
  升级过程不打断在途请求；升级不打开 GUI，也不用手动重启。
- **本机状态（2026-12-29 升级）**：`magpie update` 自更新，0.1.6767 → **0.1.7953**，
  输出确认旧实例热交接（handing its gateway over，不打断在途请求），无需重启。
