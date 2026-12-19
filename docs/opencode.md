# OpenCode

- 命令：`opencode`
- 仓库地址：https://github.com/anomalyco/opencode
- 官网：https://opencode.ai

开源终端 AI coding agent。仓库原为 `sst/opencode`，现已迁到 `anomalyco/opencode`。

## 包名与版本线（容易踩坑）

| 版本线 | npm 包名 | 说明 |
| --- | --- | --- |
| OpenCode 1 | `opencode-ai` | 只发 1.x，最新 1.19.x |
| OpenCode 2 | `@opencode/cli` | 发 2.x，命令名仍是 `opencode` |

两者装出来的可执行文件都叫 `opencode`，在 PATH 上互相覆盖。跨版本线升级会换包名，
下面所有检测和更新都要先确认当前是哪条线。

## 安装方式清单

opencode 没有"标准安装方式"，下面每种都有人用。**装的时候选了哪种，以后更新就用哪种。**

| 安装方式 | 识别特征 | 沿用该方式的更新命令 |
| --- | --- | --- |
| 安装脚本 | 真实路径含 `/.opencode/bin/` | `curl -fsSL https://opencode.ai/v2/install \| bash` |
| npm | 全局列表里有 `opencode-ai` 或 `@opencode/cli` | `npm install -g <包名>@latest`（1.x 是 `opencode-ai`，2.x 是 `@opencode/cli`） |
| pnpm | 全局列表里有对应包 | `pnpm add -g <包名>@latest`；1.x 和 2.x 都带 postinstall 脚本，pnpm v12 默认拦截，需要补 `pnpm approve-builds --global <包名>`（或安装时加 `--allow-build=<包名>`），否则命令能找到但一跑就报 postinstall 没执行 |
| bun | 全局列表里有对应包 | `bun install -g --trust <包名>@latest` |
| brew | 真实路径含 `/Cellar/opencode` | `brew upgrade <当初装的那个 formula>` |
| mise | `mise ls` 里有 opencode | `mise upgrade opencode` |

## 检测当前安装方式

更新前必须先检测出当前方式，然后沿用它。

第一步，看真实路径（命令常常是软链或包管理器 shim，直接看 `which` 的结果会误判）：

```bash
readlink -f "$(command -v opencode)"
```

**注意**：npm / pnpm 装出来的命令在 PATH 上是 shim *脚本*，`readlink -f` 拿到的还是 shim 自己，
这时要从 shim 里挖出真实路径，或者直接查包管理器的全局列表：

```bash
grep -o 'cmd-shim-target=.*' "$(readlink -f "$(command -v opencode)")"
```

第二步，按**路径片段**对照上表（用片段而不是完整目录，因为默认位置可以被环境变量或配置改掉）：

| 真实路径片段 | 安装方式 |
| --- | --- |
| `/.opencode/bin/` | 安装脚本（默认装到 `$HOME/.opencode/bin/`） |
| `/Cellar/opencode` | brew |
| `node_modules/opencode-ai/` | npm 系（1.x），继续第三步 |
| `node_modules/@opencode/cli/` | npm 系（2.x），继续第三步 |
| 落在 `~/.local/bin/` 且不匹配上面任何一项 | 1.x 自身逻辑会把 `.local/bin` 判定成安装脚本，需要再确认 |

第三步，区分是哪个包管理器（**这一步最可靠，路径判据对 shim 不生效时以这里为准**）：

```bash
npm ls -g --depth=0 2>/dev/null | grep -E "opencode-ai|@opencode/cli"
pnpm ls -g --depth=0 2>/dev/null | grep -E "opencode-ai|@opencode/cli"
bun pm ls -g 2>/dev/null | grep -E "opencode-ai|@opencode/cli"
```

哪个列出了包名，就是哪个包管理器装的。多个都列出来，说明机器上装了多份，用 `which -a opencode`
看 PATH 上到底生效的是哪个。

`opencode upgrade` 内部也做同样的检测，会打印 `Using method: <method>`，可以拿它交叉验证。
它支持的 method 取值以 `opencode upgrade --help` 的 `choices` 为准（1.x 是 `curl/npm/pnpm/bun/brew/choco/scoop`）。

## 更新

**沿用检测出来的安装方式，不要换方式。** 换方式的结果是同一个命令名出现两份、PATH 上互相覆盖，
或者升级命令去改了另一个包管理器的目录。

自带的更新命令会沿用原方式更新，但它默认自动检测，检测不出来时需要手动指定：

```bash
opencode upgrade                          # 自动检测
opencode upgrade --method pnpm            # 检测结果和实际不符时，按检测结果显式指定
opencode upgrade 1.19.5                   # 指定目标版本
```

自带的更新命令检测不出来（报 "Could not detect the installation method"）或者和第 2、3 步的检测结果
不一致时，按上表的「沿用该方式的更新命令」手动执行对应那一条。

从 1.x 升到 2.x 会换包名（`opencode-ai` → `@opencode/cli`），包管理器不变：

```bash
# pnpm 为例，顺序不能反：先卸 1.x 再装 2.x
pnpm remove -g opencode-ai
pnpm add -g --allow-build=@opencode/cli @opencode/cli
```

`opencode upgrade --major` 做的是同一件事（先卸载 1.x，装 2.x 失败会回滚）。

## zsh 支持

oh-my-zsh 自带 `opencode` 插件，在 `~/.zshrc` 的 `plugins=(...)` 里加 `opencode` 即可：

- 补全是**实时问 CLI** 的（内部调 `opencode --get-yargs-completions`），不落盘、不缓存，
  候选跟着已安装的版本走；
- 附带 alias：`opc`（开 TUI）、`opcc`（`--continue`）、`opcr`（`run`），
  这几个 alias 也有补全；
- 脚本安装的 opencode 在 `~/.opencode/bin/`，该目录要进 PATH。

详见 `docs/oh-my-zsh.md`。

## 注意

- 同一台机器上装过 1.x 和 2.x 会出现两个 `opencode`，用 `which -a opencode` 查重复安装。
- 升级前退出正在运行的 opencode 会话。
- **安装脚本方式的两个坑**（2026-12-05 实测）：
  - 自带的 `opencode upgrade` 在当前出口网络下会先挂在检测这一步：
    报 `ECONNRESET: The socket connection was closed unexpectedly`（有时也能过检测，
    但下载中途被掐断显示 `Canceled`）。重试几次都不稳就直接改跑安装脚本。
  - 安装脚本里那个 126 MB 的 npm tarball
    （`https://registry.npmjs.org/@opencode/cli-linux-x64/-/cli-linux-x64-<版本>.tgz`）
    单次 `curl -f` 下载容易在 80–90% 处断流挂死，脚本自己**没有断点续传**，重跑又是从头来。
    断了就手动续传再手动落位（和脚本 `download_and_install` 做的事一致）：

    ```bash
    curl -fL --retry 10 --retry-delay 5 --retry-all-errors -C - \
      -o /tmp/cli-linux-x64-<版本>.tgz \
      "https://registry.npmjs.org/@opencode/cli-linux-x64/-/cli-linux-x64-<版本>.tgz"
    tar -xzf /tmp/cli-linux-x64-<版本>.tgz -C /tmp
    mv /tmp/package/bin/opencode ~/.opencode/bin/opencode && chmod 755 ~/.opencode/bin/opencode
    ```

    （registry.npmjs.org 直连反而比 GitHub Release 快；curl 带 `--retry-all-errors -C -`
    断了会自己接着下。）
- **本机状态（2026-12-05 升级）**：**安装脚本装的**（`https://opencode.ai/v2/install`），
  版本 2.4.5，真实路径 `~/.opencode/bin/opencode`（不是软链，是独立二进制）。
  所以更新走「重新跑安装脚本」那一条，即：

  ```bash
  curl -fsSL https://opencode.ai/v2/install | bash
  ```

  这个脚本自己会认安装位置并原地替换，**不要**改用 `opencode upgrade`，
  也不要用 pnpm/npm 装（会跟脚本装的那份抢同一个命令名）。
  `~/.opencode/bin` 要在 PATH 里，本机由
  `~/.oh-my-zsh/custom/conf/project-cli.zsh` 统一管理。
- **本机状态（2026-12-11 核实）**：`~/.opencode/bin/opencode` 已经不存在，`command -v opencode` 也查不到，
  独立的 CLI 现在**没装**（只剩桌面端 rpm 自带的 `/opt/OpenCode/resources/opencode-cli`）。
  上面 2026-12-05 那条记录已过期。
- **本机状态（2026-12-12 重装）**：先装了 pnpm 的 1.x（`opencode-ai` 1.19.6），同日换到
  **pnpm 装的 2.x**（`@opencode/cli` 2.5.1），1.x 已卸载，`pnpm ls -g` 里只有 2.x。
  更新走 pnpm 那一条：`pnpm add -g --allow-build=@opencode/cli @opencode/cli@latest`。
  1.x 那次安装踩的坑：pnpm v12 拦 postinstall（`opencode --version` 报
  `Error: opencode-ai's postinstall script was not run.`），
  `pnpm approve` 在非交互终端跑不了，用 `pnpm approve-builds --global opencode-ai` 批准后正常；
  2.x 用 `pnpm add -g --allow-build=@opencode/cli @opencode/cli` 一步到位，不用再批准。
- **本机状态（2026-12-17 升级）**：`pnpm up -g --latest` 和 `pnpm add -g @opencode/cli@latest`
  两次都还是装回 **2.5.1**（`pnpm view @opencode/cli version` 已经是 2.6.1，`@latest` 没解析到新版），
  显式写版本号 `pnpm add -g @opencode/cli@2.6.1` 才升上去。**`@latest` 不生效时先 `pnpm view` 看真实
  最新版，再显式指定版本号**，别以为已经升过了。

- **本机状态（2026-12-19 升级）**：桌面端 rpm 从 2.5.1 升到 **2.6.4**（CLI 仍是 pnpm 装的 2.6.1，
  两者独立，升级桌面端不影响 CLI）。做法和 12-11 那次一样：从 GitHub Release v2.6.4
  下载 `opencode-desktop-linux-x86_64.rpm`（163 MB）到 `tmp/`，`sha256sum -c --ignore-missing SHA256SUMS`
  通过后 `sudo dnf install -y ./opencode-desktop-linux-x86_64.rpm` 原地升级。桌面端当时没在运行，
  没有中断任何进程。
- **本机状态（2026-12-19 升级 CLI）**：pnpm 的 `@opencode/cli` 从 2.6.1 升到 **2.6.4**，
  这次 `pnpm view @opencode/cli version` 就是 2.6.4，直接
  `pnpm add -g --allow-build=@opencode/cli @opencode/cli@2.6.4` 一次到位（postinstall 正常执行）。
  桌面端和 CLI 现在同为 2.6.4，但仍是两份独立安装物。

**2.6.4 不是纯 Rust 实现（2026-12-19 实测）**：npm 上的 `@opencode/cli` 仍是 TypeScript + Bun，
装下来的 `bin/opencode.exe` 是 Bun 单文件可执行文件（strings 里能看到 `Bun v1.4.4`），
同时链了 Rust 组件（`.comment` 里有 `rustc version 1.100.0-nightly`，二进制里有 tokio）。
仓库里已有 Rust 移植 `packages/cli-rs`（Cargo workspace，版本 0.1.0），但还没作为 npm 包发布。
桌面端主程序 `/usr/bin/opencode` 才是 Rust 编的（`rustc version 1.99.1`，自称 `opencode-rune`），
内部仍带 Chromium/Electron 资源。

## 桌面客户端（与 CLI 是两套东西）

OpenCode 另有官方桌面客户端（Electron 应用），和 CLI **是彼此独立的安装物**：

| | 安装方式 | 位置 |
| --- | --- | --- |
| 桌面客户端 | 官方提供的 `.rpm` / `.deb` / `.AppImage` 三选一 | `/opt/OpenCode/`（2.6.4 起主程序在 `/usr/bin/opencode`），包名 `opencode` |
| CLI | 见上面的安装方式清单 | `~/.opencode/bin/` 等 |

桌面端官方下载地址（自动更新器用的也是这三个 URL）：

```
https://opencode.ai/files/bin/<版本>/opencode-desktop-linux-x86_64.rpm
https://opencode.ai/files/bin/<版本>/opencode-desktop-linux-amd64.deb
https://opencode.ai/files/bin/<版本>/opencode-desktop-linux-x86_64.AppImage
```

按发行版选：Fedora/RHEL 系用 `.rpm`（`sudo dnf install -y <包>`），
Debian/Ubuntu 系用 `.deb`（`sudo dpkg -i <包>`），想免安装就用 `.AppImage`。
本机是 Fedora 45，装的是 rpm 包 `opencode`。

**本机状态（2026-12-08 重装）**：rpm 包 `opencode` 版本 2.4.6，装在 `/opt/OpenCode/`，
主程序 `/opt/OpenCode/ai.opencode`，自带 CLI 在 `/opt/OpenCode/resources/opencode-cli`
（`opencode-cli --version` 输出 `opencode v2.4.6`）。
2026-12-08 前桌面端被卸载过（rpm -q 报未安装），本次从 GitHub Release v2.4.6
下载 `opencode-desktop-linux-x86_64.rpm`，SHA256SUMS 校验通过后
`sudo dnf install -y` 装上。
**本机状态（2026-12-09 升级）**：rpm `opencode` 2.3.2 → **2.5.0**
（`curl -fsSL -o opencode-desktop-2.5.0.rpm https://opencode.ai/files/bin/2.5.0/opencode-desktop-linux-x86_64.rpm`
后 `sudo dnf install`）。CLI 那套同时由 `opencode upgrade` 升到 2.5.0，两套独立。
桌面端自带自动更新（1.x 时代是 Electron 独立进程，会从 1.19.6 直升 2.3.2，
用 `pkexec` 调 `dnf install` 完成），更新完要**完全退出再重开**，
否则还在跑旧版本的代码。

**本机状态（2026-12-11 升级）**：桌面端 rpm 从 2.4.6 升到 **2.5.1**，从 GitHub Release v2.5.1
下载 `opencode-desktop-linux-x86_64.rpm`（231 MB），`sha256sum -c --ignore-missing SHA256SUMS`
通过后 `sudo dnf install -y` 装上。升级时桌面端在运行（`opencode-cli serve` 进程还跑着 2.4.6），
要完全退出再重开才用上新版本。

**包结构变了（2.6.4 起，2026-12-19 实测）**：2.5.1 及更早把主程序放 `/opt/OpenCode/ai.opencode`、
自带 CLI 放 `/opt/OpenCode/resources/opencode-cli`；**2.6.4 起**改成：

| 路径 | 内容 |
| --- | --- |
| `/usr/bin/opencode` | 桌面端主程序（`opencode-rune <版本>`），`/opt/OpenCode/ai.opencode` 只是指向它的软链 |
| `/usr/share/opencode/opencode-cli` | 桌面端自带的 CLI（`opencode v<版本>`） |
| `/usr/share/opencode/opencode-cli.version` | 上面那个 CLI 的版本号 |

两个坑：

- **桌面端现在也占 `opencode` 这个命令名**（`/usr/bin/opencode`）。它跑起来是 GUI，不是终端 CLI，
  `which -a opencode` 会同时看到包管理器装的那份。PATH 里谁靠前谁生效，本机 `~/.local/share/pnpm/bin`
  在 `/usr/bin` 前面，所以 pnpm 的 CLI 仍然生效；哪天 PATH 顺序变了，敲 `opencode` 会直接弹桌面窗口。
  判断当前生效的是哪份用 `opencode --version`：CLI 输出 `opencode v<版本>`，桌面端输出
  `opencode-rune <版本>`。
- **旧文档里的 `/opt/OpenCode/resources/opencode-cli` 已不存在**，脚本或笔记里引用它会报
  `no such file or directory`，改用 `/usr/share/opencode/opencode-cli`。

两者会共用同一批数据目录，卸载时别连 CLI 一起删了：

| 目录 | 归属 | 卸载桌面端时 |
| --- | --- | --- |
| `~/.config/opencode/` | CLI（`opencode.json`、`opencode.jsonc`、`skills/`） | **保留** |
| `~/.local/share/opencode/` | CLI（会话数据库 `opencode.db` 等） | **保留** |
| `~/.local/state/opencode/` | CLI | **保留** |
| `~/.cache/opencode/` | CLI | **保留** |
| `~/.config/ai.opencode.desktop/` | 桌面端（Electron userData） | 删除 |
| `~/.cache/@opencode-aidesktop-updater*/` | 桌面端（自动更新缓存） | 删除 |

彻底卸载桌面端（`sudo` 只用于第一条）：

```bash
sudo dnf remove opencode          # Fedora：移除 /opt/OpenCode、桌面项、图标
rm -rf ~/.config/ai.opencode.desktop
rm -rf ~/.cache/@opencode-aidesktop-updater*
```

Debian/Ubuntu 上把第一条换成 `sudo dpkg --purge opencode`，效果相同。

包管理器会顺带清掉 `/usr/share/applications/` 下的 `ai.opencode.desktop.desktop`
和 `opencode-desktop.desktop` 两个桌面项，以及 hicolor 图标主题里的图标，
所以卸载后不需要手动清理菜单图标。

GNOME 软件中心还会残留桌面端的图标缓存与评分缓存，一并清理（只删 opencode 相关文件，
不要删整个目录，以免误伤其它应用）：

```bash
find ~/.cache/gnome-software/odrs -maxdepth 1 -iname '*opencode*' -delete
find ~/.cache/gnome-software/icons -maxdepth 1 -iname '*ai.opencode*' -delete
```

当初下载的安装包常留在 `~/下载/`，卸载后确认不再需要可手动删除
（属于用户文件，脚本不要自动删）。

卸载完验证桌面端已清干净、CLI 仍可用：

```bash
rpm -q opencode                     # 应报「未安装」（Debian 上用 dpkg -l opencode）
[ -e /opt/OpenCode ]                # 应不存在
opencode --version                  # CLI 应仍能输出版本
```

**`dnf remove` 之后 `/opt/OpenCode` 还会留着**（2026-12-04 实测）：rpm 只删自己记录的文件，
目录里剩下的空目录（`locales/`、`resources/`）没人管，`[ -e /opt/OpenCode ]` 仍然为真。
确认里面没有文件（`sudo du -sh /opt/OpenCode` 显示 0）再手动清掉：

```bash
sudo rm -rf /opt/OpenCode
```

另外 `opencode` 这个 rpm 只装桌面端，它自带的 CLI 在 `/opt/OpenCode/resources/opencode-cli`，
**随包一起被删掉**。如果机器上没另外装过 CLI（`command -v opencode` 无输出），
卸载后就没有 `opencode` 命令了，但上面那张表里的 CLI 数据目录（`~/.config/opencode`、
`~/.local/share/opencode`、`~/.cache/opencode`）还在，要连数据一起清就单独删。

2.6.4 起自带 CLI 在 `/usr/share/opencode/opencode-cli`，同样随包被删；另外桌面端主程序
`/usr/bin/opencode` 也会被删掉，卸载后 PATH 上的 `opencode` 就只剩包管理器装的那份。

## 桌面端打不开：后台服务端口被占

**现象**：点桌面图标没反应，或者窗口开了但是一片空白/报错，日志里 renderer 报致命错误。

**定位**：桌面端不是自己算活，它会拉起一个后台 CLI 服务（`opencode-cli serve --service`），
再让渲染进程连这个服务。服务起不来，窗口就是死的。看日志：

```bash
ls -t ~/.config/ai.opencode.desktop/logs/ | head -1     # 最近一次会话的目录
cat ~/.config/ai.opencode.desktop/logs/<那次目录>/renderer.log
cat ~/.config/ai.opencode.desktop/logs/<那次目录>/main.log
```

renderer.log 里出现下面这段就是端口冲突：

```
fatal renderer error ... Desktop IPC handler failed
Server process exited with code 1
Error: Managed service port 49374 on 127.0.0.1 is already in use by PID <pid> (...)
```

main.log 里正常应该是 `v2 CLI background service ready { url: 'http://127.0.0.1:<port>' }`；
只看到 `starting { reason: 'missing' }` 却没有 `ready`，就是服务没起来。

**原因**：托管服务的注册信息记在 `~/.local/state/opencode/service.json`（里面写了 url 和 pid），
桌面端启动时按这份记录去连。如果记录里的那个进程还活着、但占着端口的其实是别的
（比如上次调试时用 `XDG_CONFIG_HOME` 指向临时目录起的后台服务，进程被漏掉了），
桌面端自己再拉一个服务就会撞端口，直接退出。

**解决**：先确认端口被谁占着，再决定杀谁：

```bash
ss -tlnp | grep 49374            # 看占用进程；端口号以日志里的为准
ps -fp <pid>                     # 确认这个进程是不是该留的
```

如果是不该留的残留进程，杀掉它并删掉过期的注册信息，再重开桌面端：

```bash
kill <pid>
rm -f ~/.local/state/opencode/service.json
```

重开后验证（应当有 `ready` 且端口由新进程监听）：

```bash
opencode service status           # 应输出 http://127.0.0.1:<port>
ss -tlnp | grep opencode-cli      # 监听进程应是当前这次启动的
```

**注意**：

- 端口号不是固定的，是每次启动随机挑的，报错信息里的端口才是要处理的那个。
- 调试时用 `XDG_CONFIG_HOME` 指向临时目录启动桌面端，会在真实目录留下
  `~/.config/ai.opencode.desktop/opencode/service.json`（`XDG_STATE_HOME` 被指向真实目录时），
  这份记录同样会造成「记录里的 pid 已死、端口还被占」的假象，排查完要一并清掉。
- 排查用的临时目录（`/tmp/opencode/xdgtest` 之类）用完要删，
  里面跑起来的后台服务容易变成没人管的孤儿进程。
- **本机状态（2026-12-19 升级）**：CLI 实际是**安装脚本装的**（`~/.opencode/bin/opencode`），
  不是 pnpm——上面 2026-12-12 / 12-17 那两条 pnpm 记录已过期，升级前按「真实路径」重新检测才没走错方式。
  2.5.0 → **2.6.4**，走 `curl -fsSL https://opencode.ai/v2/install | bash`，这次没遇到 126 MB tarball 断流。
  桌面端 rpm 同期 2.5.0 → 2.6.4，两套独立。
