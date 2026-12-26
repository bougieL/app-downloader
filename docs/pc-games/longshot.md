# Longshot（Switch 2 时之笛 PC 静态重编译版）

- 仓库地址：https://git.magicbean.dev/MagicBeanDev/Longshot（**Forgejo 自建 git**，不是 GitHub）
- 文档站：https://longshot.magicbean.dev
- 许可证：GPL-3.0-or-later
- 上游前身是 [Hookshot](https://github.com/NotRexed/Hookshot)（2026-11 被 DMCA 下架），
  维护者转移到了这个项目。

把《塞尔达传说：时之笛》的 Switch 2 版从静态重编译成原生 Windows / Linux x86-64 程序，
配 Vulkan 渲染器。**release 里不含游戏数据、密钥或可执行文件**：
安装器在玩家自己的机器上从自己的游戏副本编译出来。

> **v4（2026-12-06 起）是大改版**：builder 用 Rust 重写，**不再是 AppImage**，命令行也全换了；
> 游戏运行时**直接读玩家的游戏副本**（`.nup` / `.nx` / dump 目录），构建产物从 26 GB 降到约 1 GB；
> 存档改挂在 **profile** 下。v3 的游戏目录**不能原地升级**，只能重新构建。
> 下面写的是 v4 的做法，v3 的旧做法见文末「v3（旧版，已弃用）」。

## 两个东西，别搞混

| 东西 | 仓库 | 是什么 |
| --- | --- | --- |
| **Longshot Launcher** | `MagicBeanDev/LongshotLauncher` | 图形启动器（2.x），负责下载 builder、构建、更新、管理 profile 和存档 |
| **Longshot Builder** | `MagicBeanDev/Longshot`（release 资产） | 单个可执行文件，**既能构建也能启动游戏**；Launcher 就是调它 |

Linux 上 **Launcher 只有 AppImage**，builder 是**普通 ELF 单文件**。
按项目约定不装 AppImage，所以本机走 **builder 命令行**这条路（构建、更新、启动都能做）。

## Release 资产（v4）

`MagicBeanDev/Longshot` 的 release（稳定版 `vX.Y.Z`，另有 `nightly-<编号>-<commit>` 预发布）：

| 资产 | 说明 |
| --- | --- |
| `longshot-builder-<版本>-linux-x64` | Linux builder，**普通可执行文件**（约 300 MB），下载后 `chmod +x` |
| `longshot-builder-<版本>-windows-x64.exe` | Windows 版 |
| `longshot-builder-<旧版本>-to-<版本>-linux-x64.zst-patch` | 增量补丁（只给 v4.1.0 / v4.2.0 / v4.3.0 之类的近版本用），更早的版本直接下完整文件 |
| `longshot-builder-<版本>-linux-x64-recomplauncher.zip` / `-symbols.tar.xz` / `.json` | 给 Launcher / 调试用的旁路文件，一般不用 |
| `longshot-version.json`、`tools.lock` | 版本清单、工具链锁定 |
| `SHA256SUMS`、`SHA256SUMS.sig` | **下载后必须校验** |

查最新版本（**Forgejo，不是 GitHub**，`gh api repos/...` 会 404）：

```bash
# 稳定版列表（新→旧）
curl -s "https://git.magicbean.dev/api/v1/repos/MagicBeanDev/Longshot/releases?limit=50" \
  | jq -r '.[] | select(.prerelease==false) | "\(.tag_name)\t\(.published_at)"'
# 最新稳定版的资产
curl -s "https://git.magicbean.dev/api/v1/repos/MagicBeanDev/Longshot/releases?limit=50" \
  | jq -r '[.[] | select(.prerelease==false)][0].assets[] | "\(.name)\t\(.browser_download_url)"'
```

**渠道**：正式版（`v4.3.1`）、候选版（`vX.Y.Z-rc.x`）、每晚构建（`nightly-xxx-xxxxxxx`）。
最新正式版和最新 nightly 差好几版，**玩就选正式版**；nightly 未测试，可能弄坏存档和设置。

## 安装（Linux，builder 命令行）

```bash
mkdir -p ~/.local/opt/longshot && cd ~/.local/opt/longshot
V=v4.3.1   # 换成上面查到的最新稳定版
curl -sLO "https://git.magicbean.dev/MagicBeanDev/Longshot/releases/download/$V/longshot-builder-$V-linux-x64"
curl -sLO "https://git.magicbean.dev/MagicBeanDev/Longshot/releases/download/$V/SHA256SUMS"
grep "longshot-builder-$V-linux-x64\$" SHA256SUMS | sha256sum -c -   # 必须显示 OK
chmod +x "longshot-builder-$V-linux-x64"
ln -sfn "longshot-builder-$V-linux-x64" longshot-builder           # 稳定路径，桌面项用它
```

游戏副本要求：`.nup` / `.nx`，或**一个同时含 `romfs/` 和 `exefs/` 的 dump 目录**
（`check --game <路径>` 会告诉你版本是否受支持）。构建只读它，**玩的时候游戏也直接读它，
所以这份游戏文件必须一直留在原处**。

```bash
# 先自检：Vulkan、驱动、磁盘空间、目录可写
./longshot-builder doctor --output text
# 只检查游戏副本版本
./longshot-builder check --game <游戏文件或 dump 目录> --output text
```

## 构建 / 启动 / 更新

v4 的命令行**没有 `--help`**（顶层 `--help` 只打印用法；`build --help`、`play --help` 这类
子命令带 `--help` 要么报错，要么**直接开始跑**），用法看 `./longshot-builder --help` 的输出或文档站
「Advanced setup」。

```bash
P=~/.local/share/longshot/profiles/default      # profile 目录（不存在会自动建）

# 构建（设置写进 profile.json，然后构建 + 准备 shader）
./longshot-builder build --profile "$P" --game <游戏文件或 dump 目录> \
  --language zh-Hans --output text --jobs 12

# 启动游戏（构建过期会先重建再启动）
./longshot-builder play --profile "$P"

# 校验游戏目录完整性（--repair 修复）
./longshot-builder verify --profile "$P" --output text

# 看当前 builder / profile / 构建状态
./longshot-builder info --profile "$P" --output text
```

常用参数：`--builds-dir <目录>`（游戏目录，默认在 builder 旁边）、`--upscaler dlss,fsr4,xess --accept-licenses nvidia,amd,intel`、
`--prepare-shaders on|off`、`--compile-shaders most|all`、`--jobs <n>`（或 `LONGSHOT_JOBS=<n>`）。
位置可用环境变量改：`LONGSHOT_CACHE`、`LONGSHOT_STORE`、`LONGSHOT_SHADER_STORE`、`LONGSHOT_ROOT`。
无桌面时加 `--output text`（有桌面时 `play` / `build` 会开自己的窗口）。

**更新**：下载新版 builder → 校验 → `ln -sfn` 指过去 → `play`（或 `build`）会自己重建。
更新保留存档、设置（`settings.ini`）、`longshot_env.txt`、profile 里的 mod；只换游戏本体。
v4 的增量补丁只覆盖近几个版本，**从 v3 升上来只能下完整 builder 重新构建**。

## 存档在哪、怎么迁移

- v4：`<profile>/saves/save/<用户 ID>/`，用户 ID 固定 `5a3c9e1f0b7d24680000000000000001`；
  里面是 `account.sav`、`option.sav`（游戏自身设置）、`slot_00/`…（每个存档槽一个目录）。
- v3 / Hookshot / 模拟器：同一套文件，**逐字节复制即可**（`~/.local/share/longshot/save/<用户 ID>/`）。

```bash
P=~/.local/share/longshot/profiles/default
cp -a ~/.local/share/longshot/save/5a3c9e1f0b7d24680000000000000001 "$P/saves/save/"
```

**升级前先备份存档**（`cp -a ~/.local/share/longshot/save ~/.local/share/longshot/save-v3-backup-<日期>`），
复制时游戏必须没在运行。

**v3 → v4 不会自动带过来的东西**：v3 游戏目录里的 `longshot_options.ini`（画面、按键绑定）
v4 不读，v4 用 `<profile>/settings/settings.ini`，要在游戏菜单里重设；
`option.sav`（游戏自身选项）随存档一起复制，会带过来。
v4.3 还改了陶笛键位：v3 的「Ocarina controls: N64 / GameCube」选项没了，
要在 Controls → Bindings 里把 *Ocarina note* 绑到右摇杆方向。

## 注意

- **要自己带游戏**：程序 ID `0400486024DEC000`，更新 `v131072`，build `e0f3ccfa`。
  要求 Vulkan 1.3、6GB 显存（推荐 8GB + mesh shader）、12GB 内存（推荐 16GB）。
- **游戏文件不能挪**：v4 玩的时候直接读 `.nup` / dump 目录，挪走或删掉游戏就起不来。
  dump 目录里的 `romfs` 如果是软链接，链接目标也要留着。
- **别手滑跑 `play`**：builder 不带子命令（`./longshot-builder`）就是「启动游戏」，
  写脚本 / 桌面项时一定写全 `play --profile <目录>`。
- **AMD 显卡**（RADV）：有 `/dev/udmabuf` 导入显存最快，缺了会警告并变慢。
  `ls -l /dev/udmabuf` 没有就 `sudo modprobe udmabuf`，再加 udev 规则给用户访问权（见文档站 Advanced setup）。
- **NVIDIA DLSS 在 Linux 只能从纯 ASCII 路径的目录加载**：游戏目录路径带中文就不行，
  得把 `libnvidia-ngx-dlss*.so.*` 复制到 `~/.local/share/longshot/ngx`。
- **AMD FSR 4 在 Linux 没有官方库**，得自己放 `amd_fidelityfx_upscaler_vk.so`；FSR 3.1 每个版本都自带。
- **桌面项别写死版本号**：builder 文件名带版本，更新后菜单项会指向旧文件。
  用稳定软链接（`~/.local/opt/longshot/longshot-builder`）写进 `Exec=`。
  v3 的 Launcher 桌面项（`longshot-launcher.desktop`）指向的是 1.x 的 AppImage，
  它**不认识 v4 的构建**，v4 走命令行后这个入口就没用了。
- 临时文件放当前工作目录的 `tmp/`；构建日志用 `--log <file>` 或重定向。

## 本机状态（2026-12-25 核实）

- Fedora 45 / amd64，12 核，AMD Radeon RX 9070 XT（RADV，Vulkan 1.4）。
- **游戏版本 v4.3.1**（builder `source fef48e0daa4bd763`），从 v3.2.0 重新构建而来。
  - builder：`~/.local/opt/longshot/longshot-builder-v4.3.1-linux-x64`（SHA256 校验过），
    软链接 `~/.local/opt/longshot/longshot-builder`。
  - profile：`~/.local/share/longshot/profiles/default`（`game` 指向 dump 目录，`language=zh-Hans`）。
  - 游戏目录：`~/.local/opt/longshot/builds/default`（约 1.1 GB；v3 时代约 29 GB）。
  - 缓存：`~/.cache/longshot/`（工具链、shader store）。
  - 存档：v3 的 6 个槽已复制进 profile；v3 存档另有备份 `~/.local/share/longshot/save-v3-backup-20261225`。
  - 桌面入口：`~/.local/share/applications/longshot.desktop`（`Exec=` 走软链接 + `play --profile`）。
- v4 首次构建实测（12 线程）：**约 4 分钟**（lift 23 秒、编译 3 分 12 秒、shader 准备 312 秒与编译并行），
  比 v3 的约 25 分钟快得多；`verify` 报 `intact: 67 files checked`。
- 旧的 v3 安装（v3.2.0 的 AppImage builder、Launcher 1.x 的三个 AppImage、
  独立挂载点下的 v3 游戏目录约 29 GB）**都还留着**当回滚用，确认 v4 能玩之后再清理。

## v3（旧版，已弃用）

v3（`Longshot-<版本>-x86_64.AppImage`）的 builder 是 AppImage，只接受 `--cli`：
`--cli --nup <游戏文件> --out <目录>` 构建、`--cli --update <目录>` 原地更新（保留存档和设置）、
`--cli --check` 只检查版本、`--play <目录>` 启动。更新会重做 shader 准备，第一次启动会慢。
v3 的游戏目录里 `longshot` 脚本是给双击用的：先找 `longshot_version.txt` 里的 `builder=` 行去跑 builder，
builder 没了才退回跑 `bin/longshot`，所以游戏目录必须和 builder AppImage 同盘可访问。
v3 存档在 `~/.local/share/longshot/save/<用户 ID>/`，v3 设置在游戏目录的 `longshot_options.ini`。
**v3 的游戏目录不是 v4 的「版本」，v4 只能重新构建**；v3 目录里的存档和 mod 需要手动复制。
