# Claude Code

- 命令：`claude`
- 仓库地址：https://github.com/anthropics/claude-code
- 官方文档：https://code.claude.com/docs

Anthropic 的终端 coding agent。npm 包 `@anthropic-ai/claude-code` 里的 `claude` 也只是 shim，
真正跑的是原生二进制。

## 安装方式清单

claude code 没有"标准安装方式"，下面每种都有人用。**装的时候选了哪种，以后更新就用哪种。**

| 安装方式 | 识别特征 | 沿用该方式的更新命令 |
| --- | --- | --- |
| 原生安装脚本 | 真实路径含 `claude/versions/` | `claude update` |
| npm | 全局列表里有 `@anthropic-ai/claude-code` | `npm install -g @anthropic-ai/claude-code@latest` |
| pnpm | 全局列表里有 `@anthropic-ai/claude-code` | `pnpm add -g @anthropic-ai/claude-code@latest`（pnpm 装要带 `--allow-build`，见下） |
| bun | 全局列表里有 `@anthropic-ai/claude-code` | `bun install -g @anthropic-ai/claude-code@latest` |
| brew | `brew list --cask` 里有 `claude-code` 或 `claude-code@latest` | `brew upgrade claude-code` / `brew upgrade claude-code@latest` |
| winget（Windows） | `winget list` 里有 `Anthropic.ClaudeCode` | `winget upgrade Anthropic.ClaudeCode` |
| apt/dnf/apk | 系统包管理器能列出 `claude-code` 的文件 | 用系统包管理器升级（需要 sudo） |

## 安装

原生安装脚本（不需要 node，装完自带运行时）：

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

装完是 `~/.local/bin/claude` 指向 `~/.local/share/claude/versions/<版本>` 的软链。
脚本会拒绝在 sudo 下运行（装到 root 家目录就没用了）。

npm 系（需要先有 node）：

```bash
pnpm add -g @anthropic-ai/claude-code@latest   # 优先 pnpm
npm install -g @anthropic-ai/claude-code@latest
```

### 原生安装脚本可能撞上区域限制（2026-11 实测）

在某些出口网络下，`https://claude.ai/install.sh` 会 **302 跳到区域不可用页**：

```
$ curl -sIL https://claude.ai/install.sh
location: https://claude.com/app-unavailable-in-region#_
```

脚本地址返回的是一整个 HTML 页面，直接 `| bash` 的结果是：

```
bash: 行 1: 未预期的记号 "<" 附近有语法错误
```

**这不是脚本坏了，是服务端按出口 IP 拒绝提供脚本。** 换节点/换网络才能用原生安装。
这种网络下改用 pnpm 装（见上面的「npm 系」），功能一样：

```bash
pnpm add -g --config.minimumReleaseAge=0 --allow-build=@anthropic-ai/claude-code \
  @anthropic-ai/claude-code@latest
```

### pnpm 装必须带 --allow-build

claude 的 npm 包里 `claude` 只是 shim，真正的原生二进制靠 **postinstall**（`install.cjs`）
放到正确位置。pnpm 12 默认**不跑依赖的 build 脚本**，装完直接跑会报：

```
Error: claude native binary not installed.

Either postinstall did not run (--ignore-scripts, some pnpm configs)
or the platform-native optional dependency was not downloaded
(--omit=optional).
```

所以 pnpm 安装时必须显式允许 build 脚本：`--allow-build=@anthropic-ai/claude-code`。
**别加 `--ignore-scripts`**，加了就会撞上上面这个错。

## 检测当前安装方式

更新前必须先检测出当前方式，然后沿用它。

第一步，看真实路径（启动器是软链，直接看 `which` 的结果会误判）：

```bash
readlink -f "$(command -v claude)"
```

**注意**：npm / pnpm 装出来的命令在 PATH 上可能是 shim *脚本*，`readlink -f` 拿到的还是 shim 自己，
这时从 shim 里挖真实路径，或者直接查包管理器的全局列表：

```bash
grep -o 'cmd-shim-target=.*' "$(readlink -f "$(command -v <命令>)")"
```

第二步，按**路径片段**对照上表（用片段而不是完整目录，默认位置可能被配置改掉）：

| 真实路径片段 | 安装方式 |
| --- | --- |
| `claude/versions/` | 原生安装脚本（默认 `~/.local/share/claude/versions/`） |
| `node_modules/@anthropic-ai/claude-code/` | npm 系，继续第三步 |
| macOS 上在 `/opt/homebrew` 或 `/usr/local/Caskroom/` 下 | brew |
| 其它 | winget / 系统包管理器 / 手动放二进制 |

第三步，区分是哪个包管理器：

```bash
npm ls -g --depth=0 2>/dev/null | grep "@anthropic-ai/claude-code"
pnpm ls -g --depth=0 2>/dev/null | grep "@anthropic-ai/claude-code"
bun pm ls -g 2>/dev/null | grep "@anthropic-ai/claude-code"
brew list --cask 2>/dev/null | grep claude
```

哪个命中就是哪种方式。多个都命中说明装了多份，用 `which -a claude` 看生效的是哪个。

原生安装的话可以再确认一下启动器状态：

```bash
ls -l ~/.local/bin/claude
ls ~/.local/share/claude/versions/
```

`~/.local/bin/claude` 应该是指向 `~/.local/share/claude/versions/<版本>` 的软链。
`versions/` 下会同时留着多个版本，原生安装器只保留最近的两个。

## 更新

**沿用检测出来的安装方式，不要换方式。** 换方式的结果是同一个命令名出现两份、PATH 上互相覆盖，
或者升级命令去改了另一个包管理器的目录。

自带的更新命令会沿用原方式更新：

```bash
claude update
```

它检测不出来或和上面检测结果不一致时，按「安装方式清单」里的「沿用该方式的更新命令」手动执行。

注意各方式的自动更新行为不一样：

- 原生安装：启动时后台自动更新，`claude update` 是手动触发同一套流程。
- brew / winget / apt / dnf / apk：不自动更新，必须用各自的包管理器命令。
- npm 系：claude 自己会尝试自更新，前提是 npm 全局目录可写。

### 发布通道

原生安装、npm、apt/dnf/apk 走 `settings.json` 里的 `autoUpdatesChannel`：

```json
{
  "autoUpdatesChannel": "latest"
}
```

`latest` 是默认值，`stable` 落后一周左右。brew 不看这个设置，用 cask 名区分：
`claude-code` 是 stable，`claude-code@latest` 是 latest。

## zsh 支持

Claude Code **没有 shell 补全命令**（`claude --help` 里没有 `completion` 子命令，
上游仓库里也没有 zsh/bash 补全脚本），zsh 下只能靠 PATH 和 alias，没有按 Tab 补全。

原生安装的 `~/.local/bin/claude` 是软链（指向 `~/.local/share/claude/versions/<版本>`），
该目录要进 PATH；本机把它加在了 `~/.oh-my-zsh/custom/conf/project-cli.zsh` 里统一管理。
详见 `docs/oh-my-zsh.md`。

## 注意

- 把 `~/.local/bin/claude` 换成自己的脚本或软链后，原生安装器就不再管这个启动器了：
  新版本照样装到 `versions/` 下，但跑哪个版本由你的启动器决定，而且所有历史版本都会被保留。
  `claude doctor` 会报出这种情况。想交回给原生安装器管理，删掉启动器再跑 `claude update`。
- npm 方式升级要用 `npm install -g @anthropic-ai/claude-code@latest`，不要用 `npm update -g`——
  后者受原安装时的 semver 范围限制，可能升不到最新。
- npm 方式不要用 `sudo npm install -g`，会导致自动更新失败。
- 原生安装（以及 npm 安装）可以用 `settings.json` 的 `env.DISABLE_AUTOUPDATER = "1"` 关掉自动更新。
- 升级前退出正在运行的 claude 会话。
- 原生安装脚本在 Fedora 45 上实测正常（2026-11-18，装的是 2.1.327），
  装完 `~/.local/bin/claude` 是软链，指向 `~/.local/share/claude/versions/<版本>`。
- `claude update` 走的是同一套原生安装流程，更新时不需要 node。
- **pnpm 方式升级也要带 `--allow-build`**，否则 postinstall 不跑，
  升级完 `claude --version` 会报「claude native binary not installed」：

  ```bash
  pnpm add -g --config.minimumReleaseAge=0 --allow-build=@anthropic-ai/claude-code \
    @anthropic-ai/claude-code@latest
  ```

- **本机状态（2026-12-05 升级）**：**pnpm 装的**（`~/.local/share/pnpm/global/v11`），
  版本 2.1.337，可执行文件在 `~/.local/share/pnpm/bin/claude`。
  当初选 pnpm 而不是原生脚本，是因为这台机器的出口网络下
  `claude.ai/install.sh` 会 302 到区域不可用页。
  pnpm 装的 claude **没有 shell 补全**，路径靠
  `~/.oh-my-zsh/custom/conf/project-cli.zsh` 的 PATH 生效。

- **pnpm 装 claude 时，平台包下载失败会被静默忽略**（2026-12-02 实测）：
  原生二进制在 optional dependency `@anthropic-ai/claude-code-linux-x64` 里。
  那个包下载失败时，因为是 optional 依赖，pnpm **不报错**，只是跳过，
  结果 `claude` 报 `Error: claude native binary not installed.`。
  排查：平台包在 store 里应该有完整内容（几百 MB 的 `claude` 二进制）：

  ```bash
  ls ~/.local/share/pnpm/store/v11/links/@anthropic-ai/claude-code-linux-x64/<版本>/*/node_modules/@anthropic-ai/claude-code-linux-x64/
  ```

  目录空着或缺文件就是下载没成功。修复是删掉半成品再重装（`--force` 会重新下载）：

  ```bash
  rm -rf ~/.local/share/pnpm/store/v11/links/@anthropic-ai/claude-code-linux-x64/<版本>
  pnpm add -g --force --config.minimumReleaseAge=0 --allow-build=@anthropic-ai/claude-code \
    @anthropic-ai/claude-code@latest
  ```

  想看 pnpm 为什么跳过某个 optional 依赖，用 `--reporter=ndjson`，
  日志里 `pnpm:skipped-optional-dependency` 会写明 `reason`。

- **npm 全局里的 claude 副本会排在 PATH 前面，遮蔽 pnpm 那份**（2026-12-02 实测）：
  mise 管的 node 目录下装过 npm 版 claude 的话，
  `~/.local/share/mise/installs/node/<版本>/bin/claude` 在 PATH 里排在
  `~/.local/share/pnpm/bin/claude` **前面**（mise 的 node bin 目录插在最前）。
  更新前先确认哪份生效：

  ```bash
  which -a claude
  ```

  多出来的 npm 副本要清掉，每个 node 版本目录一份都得清：

  ```bash
  mise exec node@<版本> -- npm rm -g @anthropic-ai/claude-code
  ```

  装坏了的 npm 副本还会留下 `bin/.claude-XXXX` 这种临时文件（安装中断留下的）。

- **删掉 npm 副本后必须 `mise reshim`，否则 mise 的 claude shim 变成死链**（2026-12-05 实测）：
  npm 装进 mise 的 node 目录后，mise 会在 `~/.local/share/mise/shims/claude` 建一个 shim
  （软链到 `mise` 本体），而这个 shim 目录在 PATH 里排在 `~/.local/share/pnpm/bin` **前面**。
  只删 npm 包不重建 shim 的话，`claude` 命中的还是那个 shim，mise 又解析不到
  `claude`（它不是 mise 管的工具），直接报
  `mise ERROR claude is not a mise bin. Perhaps you need to install it first.`，
  根本轮不到 pnpm 那份。删完跑一次：

  ```bash
  mise reshim
  ```

  然后用 `which -a claude` 确认只剩 `~/.local/share/pnpm/bin/claude` 一个。

- **本机状态（2026-12-19 升级）**：仍是 pnpm 装的，用
  `pnpm add -g --force --config.minimumReleaseAge=0 --allow-build=@anthropic-ai/claude-code @anthropic-ai/claude-code@2.1.353`
  从 2.1.337 升到 **2.1.353**；带 `--force` 是因为本地 manifest 锁着旧版本，不带时 pnpm 会判定无需重装。

- **本机状态（2026-12-27 核实）**：已改回**原生安装**（`~/.local/bin/claude` 软链到
  `~/.local/share/claude/versions/<版本>`，pnpm 全局列表里已没有 claude），版本 2.1.358，
  `claude update` 确认已是最新。原生装的更新用 `claude update`，不用再走 pnpm。

- **本机状态（2026-12-29 升级，另一台 Fedora 45 机器）**：这台机器当时实际是 **pnpm 装的 2.1.353**——
  上面 12-27「改回原生安装」的记录不属于它（`~/.local/bin/claude` 和
  `~/.local/share/claude/versions/` 都不存在）。pnpm 旧副本是唯一的 claude，
  重装最新版覆盖即可：`pnpm add -g --config.minimumReleaseAge=0 --allow-build=@anthropic-ai/claude-code
  @anthropic-ai/claude-code@latest` → **2.1.358**。这台机器的网络下原生安装脚本仍会 302，继续用 pnpm。
