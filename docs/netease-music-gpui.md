# 网易云音乐 GPUI (netease-music-gpui)

- 仓库地址：https://github.com/bougieL/netease-music-gpui
- 作者：bougieL

用 Rust + [GPUI](https://gpui.rs/) 复刻的网易云音乐桌面客户端，支持扫码登录、推荐页、个人歌单、播放队列、心动模式、歌词与评论等。目前处于开发中，**只有 nightly 版本**（tag 形如 `nightly-<版本>-<日期>`，GitHub 上标记为 pre-release），主要在 macOS 上开发验证，其他平台未验证。

## 每日 nightly

- 每天 21:00 有定时任务把上游 `AMagicPear/NetEase-Music-GPUI` 的更新合并进这个 fork，
  触发 Actions 构建并发布一个 nightly（tag `nightly-<版本>-<日期>`；同一天多次发布会加 `-2`、`-3` 后缀）。
- 查最新的 nightly 用 `gh api repos/bougieL/netease-music-gpui/releases --jq '.[].tag_name'`，
  不要用 `releases/latest`。
- 上游当天没有新提交、且上一次 nightly 已经包含全部改动时，不会发新的 nightly，
  上一次 nightly 仍然是最新版本。

## 资产与安装（按平台）

### Linux

资产：`netease-music-gpui-linux-x64.tar.gz`（目前只有 x64）；从加入 RPM 构建之后的 nightly 起，另有 `netease-music-gpui-<版本>-<release>.x86_64.rpm`，见下方「RPM」一节。

解压出 `netease-music-gpui/` 目录，里面是可执行文件 `netease-music-gpui` 和 `assets/`（`icons/`、`images/`、`font/`）。**必须整个目录一起放**，只复制可执行文件会缺资源。

```bash
tar -xzf netease-music-gpui-linux-x64.tar.gz
mv netease-music-gpui ~/apps/
ln -sf ~/apps/netease-music-gpui/netease-music-gpui ~/.local/bin/netease-music-gpui
```

Linux 运行需要系统提供 ALSA 和 Vulkan 运行库。

桌面入口写到 `~/.local/share/applications/netease-music-gpui.desktop`，`Exec` / `TryExec` 用可执行文件的绝对路径，`Icon` 用图标名（`netease-music-gpui`）。写完跑 `update-desktop-database ~/.local/share/applications/`。

**图标**：Linux 产物里没有 PNG/ICO 图标，`assets/icons/logo/logo.svg` 的圆形是 `fill="none"`（在应用内由 GPUI 填色），直接拿来当桌面图标会是一个没有红底的空图标。要用真正的红底图标，从仓库的 `packaging/163Music.icns` 里取（icns 内嵌 PNG，按 `ic07`=128、`ic08`=256、`ic09`=512、`ic10`=1024 分块存放）：

```bash
curl -sL -o 163Music.icns https://raw.githubusercontent.com/bougieL/netease-music-gpui/main/packaging/163Music.icns
python3 - <<'PY'
import struct
d = open('163Music.icns', 'rb').read()
off = 8
while off < len(d):
    t, l = struct.unpack('>4sI', d[off:off+8])
    payload = d[off+8:off+l]
    if payload[:8] == b'\x89PNG\r\n\x1a\n':
        open(f'icns_{t.decode()}.png', 'wb').write(payload)
    off += l
PY
for pair in 128:ic07 256:ic08 512:ic09; do
  s=${pair%%:*}; chunk=${pair##*:}
  d=~/.local/share/icons/hicolor/${s}x${s}/apps
  mkdir -p "$d"
  cp "icns_${chunk}.png" "$d/netease-music-gpui.png"
done
gtk-update-icon-cache -f -t ~/.local/share/icons/hicolor
```

macOS 的 `.app` 自带 `163Music.icns`，不用管。

数据目录：`$XDG_DATA_HOME/netease-music-gpui/`（默认 `~/.local/share/netease-music-gpui/`），`session.cookie` 保存登录 Cookie（未加密，权限 `0600`，不要分享）。

#### RPM（Fedora / openSUSE 等用 dnf 的发行版）

上游仓库新增了 RPM 打包，nightly 资产里多出 `netease-music-gpui-<版本>-<release>.x86_64.rpm`（从加入 RPM 构建之后的 nightly 起）。直接用 dnf 装：

```bash
gh release download <tag> --repo bougieL/netease-music-gpui --pattern "*.rpm" -D ~/下载
sudo dnf install ~/下载/netease-music-gpui-*.rpm
```

装完的位置：

| 路径 | 说明 |
| --- | --- |
| `/usr/lib64/netease-music-gpui/netease-music-gpui` | 程序（`%{_libdir}` 随发行版而定，openSUSE 是 `/usr/lib`） |
| `/usr/lib64/netease-music-gpui/assets/` | 资源目录 |
| `/usr/bin/netease-music-gpui` | 指向程序的软链 |
| `/usr/share/applications/netease-music-gpui.desktop` | 桌面入口（`Icon` 用图标名，不用绝对路径） |
| `/usr/share/icons/hicolor/{128x128,256x256}/apps/netease-music-gpui.png` | 图标 |

依赖 `alsa-lib` 和 `vulkan-loader`，`dnf install` 会自动从仓库拉。桌面入口和图标缓存在安装/卸载时自动刷新。

卸载：`sudo dnf remove netease-music-gpui`（数据目录 `~/.local/share/netease-music-gpui/` 不动，登录 Cookie 还在）。

**手装和 RPM 别并存**：之前手动放到 `~/apps/netease-music-gpui/` 的那份不会自动消失，`~/.local/bin/netease-music-gpui` 软链也还指向旧副本，PATH 上会同时存在两个可执行文件。切到 RPM 时先清掉手装的那份：

```bash
rm -rf ~/apps/netease-music-gpui ~/.local/bin/netease-music-gpui
```

### macOS

资产：`netease-music-gpui-macos-arm64.zip`、`netease-music-gpui-macos-x64.zip`。解压出 `.app`，拖进 `/Applications`。命令行入口是 `.app/Contents/MacOS/` 下的可执行文件，需要时可软链到 `~/.local/bin/netease-music-gpui`。

数据目录：`~/Library/Application Support/NeteaseMusicGpui/`。

### Windows

资产：`netease-music-gpui-<版本>-x86_64-pc-windows-msvc.zip`（免安装），以及同名 `.zip.sha256` 校验文件。

ZIP 内是一个完整目录：

```text
netease-music-gpui/
  netease-music-gpui.exe
  assets/
  *.dll          # VC release 运行库
  README.txt
  build-info.json
```

完整解压后直接双击 EXE 即可，无需另装 VC 运行库。数据目录 `%APPDATA%/NeteaseMusicGpui/`，缓存在 `%LOCALAPPDATA%/NeteaseMusicGpui/Cache/`。升级时从托盘退出旧程序，再解压新版到新目录。

## 注意

- 没有正式版 release，只有 nightly 预发布；查版本用 `gh api repos/bougieL/netease-music-gpui/releases --jq '.[].tag_name'`，不要用 `releases/latest`（可能拿不到或拿到预发布）。`releases/latest` 在只有预发布时通常会返回预发布，但优先按 tag 列表取最新的那个。
- Linux 启动时日志会报 `Failed to load bundled font fonts/ibm-plex-sans/...` 和 `fonts/lilex/...`：Linux 产物只带了 `assets/font/dolphin*.ttf`，没打包 GPUI SVG 渲染器要的那两个字体，属于已知噪音，不影响使用（SVG 里的文字会回退到系统字体）。
- 各平台资产名里的版本号一致（如 `0.1.0`），但 tag 每天一个，不要用资产名里的版本当版本标识。

- Linux 产物里**没有** `build-info.json`（Windows 包才有），所以装的是哪个 nightly 光看文件看不出来。
  判断是否已是最新，只能拿新旧二进制比哈希：

  ```bash
  sha256sum ~/apps/netease-music-gpui/netease-music-gpui
  # 与新下载的 nightly 解包出来的二进制比对，一致就说明已经是最新版
  ```

- 图标那段里的 `163Music.icns` 从 `raw.githubusercontent.com` 下载，这个域名不一定可达（实测会超时）；
  拿不到时改走 API 取同一份文件：

  ```bash
  gh api repos/bougieL/netease-music-gpui/contents/packaging/163Music.icns --jq '.content' | base64 -d > 163Music.icns
  ```

- 可执行文件没有 `--version` 这类参数，命令行带任何参数运行都会直接拉起 GUI（把 `--version` 当版本查询
  会在终端挂住并弹出窗口）；判断装的是哪个 nightly 只能用上面的哈希比对。
- Linux 图标实测不来自 `assets/icons/logo/logo.svg`，icns 里的分块是 `ic07`=128、`ic08`=256、`ic09`=512、
  `ic10`=1024，另有 `ic11`–`ic14` 更大尺寸，按需取用。
- **本机状态（2026-12-05 迁到 RPM）**：已从手装 tar.gz 切到 **rpm**：
  `sudo dnf install ./netease-music-gpui-0.1.1-1.x86_64.rpm`（nightly `nightly-0.1.1-20261122`），
  `rpm -q netease-music-gpui` → `netease-music-gpui-0.1.1-1.x86_64`，程序在 `/usr/lib64/netease-music-gpui/`，
  入口 `/usr/bin/netease-music-gpui`，桌面项/图标由包自带。
  手装副本已按上文清掉：`~/apps/netease-music-gpui/`、`~/.local/bin/netease-music-gpui`、
  以及指向手装路径的 `~/.local/share/applications/netease-music-gpui.desktop`（包会提供自己的）。
  登录 Cookie 在 `~/.local/share/netease-music-gpui/`，迁移不影响。
- **本机状态（2026-11-10，已过时）**：当时装的是手装 tar.gz `nightly-0.1.0-20261103`，
  二进制 sha256 `642e2c73ee1b80215762c1400e726af54e47395d305cbb910cfab5c974350093`。
  下载最新 nightly 解包后二进制哈希一致、`assets/` 目录 `diff -rq` 也无差异，即已是最新，**无需更新**。
  比对 assets 目录用：

  ```bash
  diff -rq ~/apps/netease-music-gpui/assets <解包目录>/netease-music-gpui/assets
  ```

- **启动器里图标显示为空白（缺图标）**：多半是 `netease-music-gpui.desktop` 的 `Icon` 写成了指向不存在
  文件的绝对路径。例如写成 `Icon=~/apps/netease-music-gpui/assets/icons/netease-music-gpui.png`——
  产物里根本没有这个 PNG；或写成 `Icon=~/apps/.../assets/icons/logo.svg`——真实的 svg 在
  `assets/icons/logo/logo.svg`（多一层 `logo/` 子目录），少写一层同样指向空文件，GNOME 都解析不到图标。
  现象是启动器/dock 上一个默认空白方块，应用本身能正常打开。

  排查用 `cat ~/.local/share/applications/netease-music-gpui.desktop` 看 `Icon` 行，再 `ls` 那个路径确认
  文件是否真的存在；按图标主题规范装的 PNG 在 `~/.local/share/icons/hicolor/<尺寸>x<尺寸>/apps/` 下。

  解决：**不要写绝对路径**，按上面「图标」一节把 PNG 装进 hicolor 主题后，把 `Icon` 改成纯图标名
  `netease-music-gpui`（不带路径、不带扩展名），这是 GNOME/freedesktop 最可靠的解析方式。改完刷新缓存：

  ```bash
  gtk-update-icon-cache -f -t ~/.local/share/icons/hicolor
  update-desktop-database ~/.local/share/applications/
  ```

  若仍是旧空白，是 dock/启动器缓存了旧图标，注销重登（X11 下 `Alt+F2` 输入 `r`）或取消收藏再重新收藏即可。
  确认图标名是否已进缓存：`grep -a -c netease-music-gpui ~/.local/share/icons/hicolor/icon-theme.cache`。

- **RPM 没有签名**：仓库没有发布 GPG 密钥，RPM 是本地 `rpmbuild` 打出来的，不带签名。
  `dnf install ./xxx.rpm` 装本地文件默认不校验签名；如果报签名相关的错，加 `--nogpgcheck`。
- **RPM 与手动安装会并存**：RPM 装在 `/usr/lib64/netease-music-gpui/` 并提供 `/usr/bin/netease-music-gpui`，
  手动安装的那份还在 `~/apps/netease-music-gpui/`，桌面入口也会同时存在
  `~/.local/share/applications/netease-music-gpui.desktop` 和 `/usr/share/applications/netease-music-gpui.desktop`。
  换安装方式前先把旧的清掉，避免 PATH 和启动器里出现两个版本。
