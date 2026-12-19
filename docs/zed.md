# Zed

- 仓库地址：https://github.com/zed-industries/zed
- 官网：https://zed.dev

高性能多人协作代码编辑器（Rust 编写），支持 Linux、macOS、Windows。Release 里提供 `.tar.gz`（Linux）、`.dmg`（macOS）、`.exe`（Windows），以及单独分发的 `zed-remote-server-*` 远程服务端。

用户配置在 `~/.config/zed/`，升级时不动。

## 资产与安装（按平台）

### Linux

**方式：官方 tar.gz（本机用的就是这种）**

资产：`zed-linux-x86_64.tar.gz`、`zed-linux-aarch64.tar.gz`。解压出 `zed.app/` 目录：

```bash
tar -xzf zed-linux-x86_64.tar.gz
mv zed.app ~/.local/
ln -sf ~/.local/zed.app/bin/zed ~/.local/bin/zed
```

图标：`cp -r ~/.local/zed.app/share/icons/hicolor/* ~/.local/share/icons/hicolor/`

桌面入口：复制 `~/.local/zed.app/share/applications/dev.zed.Zed.desktop` 到 `~/.local/share/applications/`，然后跑 `update-desktop-database ~/.local/share/applications/`。

**坑**：release 里自带的 `.desktop` 用的是 `Exec=zed` / `Icon=zed`。`Exec` 依赖桌面环境的 PATH 里有 `~/.local/bin`（通常要重新登录才有），`Icon=zed` 依赖图标主题缓存里有 `zed.png`。直接用自带的那份会出现菜单图标空白、点了打不开。装的时候把 `Exec`、`TryExec` 改成 `~/.local/zed.app/bin/zed` 绝对路径，`Icon` 改成 `~/.local/zed.app/share/icons/hicolor/512x512/apps/zed.png` 绝对路径，再 `gtk-update-icon-cache -f -t ~/.local/share/icons/hicolor`。

远程服务端：资产 `zed-remote-server-linux-x86_64.gz`，解压后放 `~/.local/bin/zed-remote-server`。

### macOS

资产：`Zed-x86_64.dmg`、`Zed-aarch64.dmg`。挂载 dmg，把 `Zed.app` 拖进 `/Applications`。

命令行入口是 app 内的 `Zed.app/Contents/MacOS/zed`，需要单独软链到 `~/.local/bin/zed` 才能在终端用。

### Windows

资产：`Zed-x86_64.exe`、`Zed-aarch64.exe`（安装器）。安装后 `Zed.exe` 所在目录加入 PATH 才能在终端用 `zed`。

## 更新

Linux 上是「整目录替换」：下载新的 `zed-linux-x86_64.tar.gz`，解压出 `zed.app/`，把旧的
`~/.local/zed.app` 挪走，再把新目录放回原位（`~/.local/bin/zed` 是指向
`~/.local/zed.app/bin/zed` 的软链，路径不变就不用重连）。换完再补两件事：

```bash
cp -r ~/.local/zed.app/share/icons/hicolor/* ~/.local/share/icons/hicolor/
gtk-update-icon-cache -f -t ~/.local/share/icons/hicolor
update-desktop-database ~/.local/share/applications/
```

桌面入口 `dev.zed.Zed.desktop` 是之前手动改过 `Exec`/`Icon` 绝对路径的那份，**不会被新版本覆盖**
（它拷在 `~/.local/share/applications/` 下），但新版本的 `.app` 里那份 `.desktop` 可能又改回相对路径，
要同步就重新按上面「坑」那段改一遍。

仓库同时发 `vX.Y.Z-pre` 预发布，稳定版用 `releases/latest` 取（`releases` 列表里 pre 排在前面，
别直接拿列表第一个）。远程服务端 `zed-remote-server` 是独立资产、单独更新，和编辑器版本不必一致。

- **本机状态（2026-12-05 升级）**：Fedora 45 (Workstation) / amd64，装在 `~/.local/zed.app`，
  `~/.local/bin/zed` 是指向 `~/.local/zed.app/bin/zed` 的软链（`~/.local/bin` 已在 PATH 里）。
  2026-12-05 从 `v1.31.0` 的 `zed-linux-x86_64.tar.gz` 升级（1.29.3 → 1.31.0），
  `zed-remote-server-linux-x86_64.gz` 同步更新到 `~/.local/bin/zed-remote-server`。
  图标装在 `~/.local/share/icons/hicolor/`，桌面入口 `~/.local/share/applications/dev.zed.Zed.desktop`
  是把 `TryExec`/`Exec`/`Icon` 改成绝对路径的那份。
- **本机状态（2026-12-11 升级）**：同 tar.gz 方式，从 `v1.32.0` 的 `zed-linux-x86_64.tar.gz` 升级
  （1.31.0 → 1.32.0），旧目录挪到 `~/.local/zed.app.bak-v1.31.0`（更早还有一份
  `~/.local/zed.app.bak-v1.29.2`，确认新版没问题后可以删）。
  `~/.local/bin/zed-remote-server` 现在不存在，所以这次没动远程服务端。
- 上一台机器（Debian 13 / amd64）上装的是 `v1.28.1`，同样是 tar.gz 方式、同样在 `~/.local/zed.app`。
- **本机状态（2026-12-19 升级）**：tar.gz 整目录替换，1.31.0 → **1.33.0**，旧目录挪到
  `~/.local/zed.app.bak-v1.31.0`（确认新版没问题后可删）。`~/.local/bin/zed` 软链路径不变不用重连；
  `~/.local/share/applications/dev.zed.Zed.desktop` 里手工改成绝对路径的 `TryExec`/`Exec`/`Icon` 没被新版覆盖，
  升级后重新核对仍是绝对路径即可。图标和 desktop 库已刷新，升级时没有运行中的 zed 进程。

## 配置

用户配置在 `~/.config/zed/settings.json`（JSONC，可写注释）。

### 字体

本机统一用 Maple Mono Normal CN（自带中文字形，中英 2:1）：

```json
{
  "ui_font_family": "Maple Mono Normal CN",
  "buffer_font_family": "Maple Mono Normal CN",
  "terminal": {
    "font_family": "Maple Mono Normal CN"
  }
}
```

- `terminal.font_family` 不设时默认继承 `buffer_font_family`。
- **Zed 用 cosmic-text 渲染，自己管字体回退，不读系统 fontconfig 的中文规则**，
  所以系统级 fontconfig 配好了也没用，三个设置项都要逐个写明。
- 字体方案和系统级 fontconfig 配置见 [docs/fonts.md](fonts.md)。

## 注意

- **不要用 Flatpak 版**。Flathub 上的 `dev.zed.Zed` 依赖 `org.freedesktop.Sdk/x86_64/26.08`，
  这个 SDK 不在机器已有的 runtime 里，要现下 1~2GB（实测下到 1.7G 还没完就超时了），慢网基本没法用；
  官方 tar.gz 只有 ~90MB。而且新版 `flatpak install` 已没有 `--command=` 选项，装完不会生成
  `~/.local/bin/zed`，命令行入口还得自己写 wrapper（`exec flatpak run dev.zed.Zed "$@"`）。
  一律用上面的官方 tar.gz 方式。
- 试过一半放弃 flatpak 安装时，`~/.local/share/flatpak/repo/tmp/` 会留下 `staging-*` 目录，
  用 `flatpak repair --user` 修剪对象，再手工删掉残留的 `staging-*` 目录。
