# Codex CLI

- 命令：`codex`
- 仓库地址：https://github.com/openai/codex
- 官方文档：https://developers.openai.com/codex

OpenAI 的终端 coding agent（Rust 写的，npm 包里的 `codex.js` 只是 shim，真正跑的是原生二进制）。

## 安装方式清单

codex 没有"标准安装方式"，下面每种都有人用。**装的时候选了哪种，以后更新就用哪种。**

| 安装方式 | 识别特征 | 沿用该方式的更新命令 |
| --- | --- | --- |
| standalone 安装脚本 | 真实路径含 `packages/standalone/` | `sh -c 's=$(curl -fsSL https://chatgpt.com/codex/install.sh) && CODEX_NON_INTERACTIVE=1 eval "$s"'` |
| npm | 全局列表里有 `@openai/codex` | `npm install -g @openai/codex@latest` |
| pnpm | 全局列表里有 `@openai/codex` | `pnpm add -g @openai/codex@latest`（pnpm 装要带 `--allow-build`，见下） |
| bun | 全局列表里有 `@openai/codex` | `bun install -g @openai/codex@latest` |
| brew | macOS 上真实路径在 `/opt/homebrew` 或 `/usr/local` 下 | `brew upgrade --cask codex` |
| 手动放二进制 | 真实路径不匹配上面任何一项 | 自己替换二进制文件 |

## 检测当前安装方式

更新前必须先检测出当前方式，然后沿用它。

第一步，看真实路径（命令通常是软链，直接看 `which` 的结果会误判）：

```bash
readlink -f "$(command -v codex)"
```

**注意**：npm / pnpm 装出来的命令在 PATH 上可能是 shim *脚本*，`readlink -f` 拿到的还是 shim 自己，
这时从 shim 里挖真实路径，或者直接查包管理器的全局列表：

```bash
grep -o 'cmd-shim-target=.*' "$(readlink -f "$(command -v <命令>)")"
```

第二步，按**路径片段**对照上表（用片段而不是完整目录，因为 codex 的家目录可以被 `CODEX_HOME` 改掉）：

| 真实路径片段 | 安装方式 |
| --- | --- |
| `packages/standalone/` | standalone 安装脚本（家目录默认 `~/.codex/`，设了 `CODEX_HOME` 就是那个值） |
| `node_modules/@openai/codex/` | npm 系，继续第三步 |
| macOS 且在 `/opt/homebrew` 或 `/usr/local` 下 | brew |
| 其它 | 手动放二进制 |

第三步，区分是哪个包管理器：

```bash
npm ls -g --depth=0 2>/dev/null | grep "@openai/codex"
pnpm ls -g --depth=0 2>/dev/null | grep "@openai/codex"
bun pm ls -g 2>/dev/null | grep "@openai/codex"
```

哪个列出了包名，就是哪个包管理器装的。多个都列出来说明装了多份，用 `which -a codex` 看生效的是哪个。

codex 自己的判定和上面一致：npm/pnpm/bun 装的 shim 会带 `CODEX_MANAGED_BY_NPM` / `CODEX_MANAGED_BY_PNPM` /
`CODEX_MANAGED_BY_BUN` 环境变量，standalone 靠路径里的 `packages/standalone` 识别。

standalone 装的话可以再确认一下版本软链：

```bash
ls -l "<codex 家目录>/packages/standalone/current"
```

`current` 是指向 `releases/<版本>-<目标平台>` 的软链。

## 更新

**沿用检测出来的安装方式，不要换方式。** 换方式的结果是同一个命令名出现两份、PATH 上互相覆盖，
或者升级命令去改了另一个包管理器的目录。

自带更新命令按检测结果沿用原方式更新：

```bash
codex update
```

它检测不出来时直接报错：

```
Could not detect the Codex installation method. Please update manually: https://developers.openai.com/codex/cli/
```

这时按上表的「沿用该方式的更新命令」手动执行对应那一条。

## zsh 支持

codex 自带 zsh 补全：

```bash
codex completion zsh > ~/.local/share/zsh/site-functions/_codex
```

oh-my-zsh 也内置了 `codex` 插件，在 `~/.zshrc` 的 `plugins=(...)` 里加 `codex` 即可，
它会自动生成并缓存补全（缓存放在 omz 的缓存目录），用不着手动生成。

详见 `docs/oh-my-zsh.md`。

## 注意

- standalone 安装按版本分目录存：`<codex 家目录>/packages/standalone/releases/<版本>-<目标平台>/`，
  `current` 软链指向当前版本。升级会新开一个版本目录并切换软链，旧版本目录会留下来，需要时自己清理。
- npm/pnpm/bun 装的 `@openai/codex` 里 `codex.js` 只是 shim，真正的二进制在同包的 `vendor/` 下。
- 升级前退出正在运行的 codex 会话。

- **standalone 的安装脚本在部分网络下拉不到**（2026-11 实测）：
  `https://chatgpt.com/codex/install.sh` 直连不通时，脚本第一步就失败：

  ```
  curl: (35) TLS connect error: error:0A000126:SSL routines::unexpected eof while reading
  ```

  反复重试无效（同一个出口 IP 被拒）。这时改用 pnpm 装，功能一样：

  ```bash
  pnpm add -g --config.minimumReleaseAge=0 --allow-build=@openai/codex \
    @openai/codex@latest
  ```

  **pnpm 装必须带 `--allow-build`**：codex 的原生二进制同样靠 postinstall 就位，
  pnpm 12 默认不跑依赖的 build 脚本，不带这个参数装完 `codex --version` 会报找不到二进制。
  另外 pnpm 12 的发布时间闸门会挡住刚发布的版本，
  `--config.minimumReleaseAge=0` 用来关掉它（**不要**写成 `--min-release-age=0`）。

- **standalone 更新的安装脚本要从 `https://chatgpt.com/codex/install.sh` 拉取，直连不通时要显式走代理**：

  ```bash
  HTTPS_PROXY=http://127.0.0.1:<代理端口> HTTP_PROXY=http://127.0.0.1:<代理端口> codex update
  ```

  没有代理环境变量时，`codex update` 会在 curl 上卡到超时并报
  `curl: (28) Failed to connect to chatgpt.com port 443`，版本不变。
  走代理后整个流程要几分钟（脚本重下 + 拉几十 MB 的 release 资产），
  中途别打断，否则会留下 `~/.codex/packages/standalone/install.lock` 和半截的版本目录。
  脚本本身下载的资产在 `openai/codex` 的 `rust-v<版本>` release 上（如 `rust-v0.167.0`），
  资产名 `codex-package-<目标平台>.tar.gz`。

- **下载超时会自动回退到 GitHub Releases，脚本仍以成功结束**：走 `releases.openai.com` 拉 200MB
  的 `codex-package-<目标平台>.tar.gz` 时可能 300 秒超时（报
  `curl: (28) Operation timed out after 300000 milliseconds with ... out of ... bytes received`），
  脚本会打印 `WARNING: Could not download or verify ...; retrying from GitHub Releases.`
  再从 `github.com/openai/codex/releases` 重下一次装好。看到这行不用当失败处理，
  等它跑完确认 `codex --version` 变了即可。

- **已经是最新版本时 `codex update` 会直接报 TLS 错误**（2026-11-10 实测）：
  `curl: (35) TLS connect error: error:0A000126:SSL routines::unexpected eof while reading`，
  脚本以 status 35 退出。**这不代表更新失败**，先比一下版本：
  `gh api repos/openai/codex/releases/latest --jq .tag_name` 拿到 `rust-v<版本>`，
  和 `codex --version` 对上就说明本来就已是最新，不用重试。本机当时是 0.167.0，
  上游最新也是 `rust-v0.167.0`，属于这种情况。

- **本机状态（2026-12-12 升级）**：**pnpm 装的**（`~/.local/share/pnpm/global/v11`），
  版本 0.177.3，可执行文件在 `~/.local/share/pnpm/bin/codex`。
  当初选 pnpm 而不是 standalone 脚本，是因为这台机器的网络下
  `chatgpt.com/codex/install.sh` 拉不下来。
  补全走 oh-my-zsh 内置的 `codex` 插件（自动生成，不用手动跑）。

- **`pnpm add -g @openai/codex@latest` 即使带闸门参数也可能停在旧版本**（2026-12-05 实测）：
  带 `--config.minimumReleaseAge=0` 重跑 `pnpm add -g --allow-build=@openai/codex @openai/codex@latest`，
  输出仍是 `+ @openai/codex 0.173.0`（npm 上 `latest` 已是 0.174.0），
  `downloaded 0` 说明连新 tarball 都没拉，像是元数据缓存/镜像同步滞后导致 `latest` 解析到旧版本。
  改用**显式版本号**一次成功：

  ```bash
  pnpm add -g --config.minimumReleaseAge=0 --allow-build=@openai/codex @openai/codex@0.174.0
  ```

  先 `npm view @openai/codex dist-tags.latest` 拿到确定版本，再钉死装。

- **本机状态（2026-12-19 升级）**：仍是 pnpm 装的，用显式版本号
  `pnpm add -g --config.minimumReleaseAge=0 --allow-build=@openai/codex @openai/codex@0.179.0`
  从 0.175.0 升到 **0.179.0**。
  升级时 pnpm 12.30.1 打印 `The build settings in .../pnpm-workspace.yaml are deprecated,
  move them under globalPackagesConfig`：只是弃用警告，不影响安装；要消除就按提示把 build 配置迁到
  `~/.config/pnpm/config.yaml` 的 `globalPackagesConfig`。

- **本机状态（2026-12-27 升级）**：仍是 pnpm 装的，钉版本号
  `pnpm add -g --config.minimumReleaseAge=0 --allow-build=@openai/codex @openai/codex@0.180.0`
  从 0.178.0 升到 **0.180.0**。

- **本机状态（2026-12-29 升级，另一台 Fedora 45 机器）**：仍是 pnpm 装的，钉版本号同上，
  从 0.179.0 升到 **0.180.0**（这台机器没经历过 12-27 那次升级）。
