# Savage Wind Recomp（塞尔达传说：旷野之息 PC 静态重编译版）

- 仓库地址：https://github.com/Revivedx/SavageWindRecomp
- 许可证：MIT
- 相关但**不同项目**的注意：[totk-pc-recomp](totk-recomp.md) 是**王国之泪**的重编译版，
  和本项目（旷野之息）不是一回事。

把《塞尔达传说：旷野之息》从 Switch 静态重编译成原生 Windows / Linux x86-64 程序，
配 Vulkan 渲染器。**release 里不含游戏数据，也不含任何从游戏派生的代码**：
安装器在玩家自己的机器上把游戏编译出来。

## 游戏版本

**只支持 1.9.0**（2026-02 之后的版本，含 Switch 2 上的泰语文本）。
1.8.2 在 Alpha 3 时还支持，**0.5.x 已经彻底放弃**：
上游的代码生成器和引擎都按补丁方式改游戏代码，只能保住一个版本。
用 `main` 模块 NSO 头的前 8 字节（build id）区分版本，1.9.0 是 `cd57b23fa4bbad65`。

上游 issue #633 里的报错就是这个意思：「你贴的是 1.8.2 的游戏文件」。

## Release 资产

| 资产 | 说明 |
| --- | --- |
| `Savage_Wind-<版本>-x86_64.AppImage` | Linux amd64，免安装 |
| `Savage_Wind-<版本>-aarch64.AppImage` | Linux arm64，**上游标注「高度实验性」** |
| `Savage_Wind-<版本>-windows.zip` | Windows，就地解压 |

AppImage 的启动画面是它自己的美术；玩家自己的图片放数据目录下的 `splash.jpg` / `splash.png` 会替换它。

上游还有 `nightly` 这个 tag（每天一个，`0.7.0-beta.1-nightly.<时间戳>`），
**不是正式版**，可能带新 bug；要正式版就用带版本号的 release。

## 安装（Linux）

AppImage 免安装（不需要 sudo）：

```bash
mkdir -p ~/.local/opt/savagewind
gh release download <tag> --repo Revivedx/SavageWindRecomp \
  --pattern 'Savage_Wind-<版本>-x86_64.AppImage' --dir tmp/savagewind --clobber
chmod +x tmp/savagewind/Savage_Wind-<版本>-x86_64.AppImage
```

跑起来是图形界面：

- 第一次启动会问**游戏文件**：选自己解出来的目录（里面要有 `exefs/` 和 `romfs/`），
  它会校验版本、复制文件、把 RomFS 打包成镜像，**在本机重新编译游戏代码**（12 核约 40 分钟）。
- 之后每次启动直接进游戏。
- `--config`（或 AppImage 的「Savage Wind Configuration」菜单项）打开配置界面：
  Play、Settings、Game Files、Quit。
- 存档、设置、shader 缓存都在 `~/.local/share/savagewind`。

## 更新

Linux 上就是**换 AppImage + 重新编一次游戏代码**（游戏文件、存档、设置都保留）：

```bash
# 1. 查最新版（nightly 是测试版，别选）
gh api repos/Revivedx/SavageWindRecomp/releases --jq '.[].tag_name'

# 2. 下新的 x86_64 AppImage
gh release download <tag> --repo Revivedx/SavageWindRecomp \
  --pattern 'Savage_Wind-<版本>-x86_64.AppImage' --dir tmp/savagewind --clobber
chmod +x tmp/savagewind/Savage_Wind-<版本>-x86_64.AppImage

# 3. 换掉旧 AppImage（旧的先改名留一份备份）
mv ~/.local/opt/savagewind/Savage_Wind-<旧版本>-x86_64.AppImage \
   ~/.local/opt/savagewind/Savage_Wind-<旧版本>-x86_64.AppImage.bak-<日期>
cp tmp/savagewind/Savage_Wind-<版本>-x86_64.AppImage ~/.local/opt/savagewind/

# 4. 用新的 AppImage 重新编一次游戏代码（不带目录 = 用已经拷好的那份游戏文件）
~/.local/opt/savagewind/Savage_Wind-<版本>-x86_64.AppImage setup

# 5. 确认
~/.local/opt/savagewind/Savage_Wind-<版本>-x86_64.AppImage status
```

`status` 里 **Ready: Game code built for another version** 就说明游戏代码是旧版本编的，
要重跑 `setup`；重编完是 **Ready: yes**。

Windows 上：0.5.1 及以后「Savage Wind Configuration → Update」一键更新；
0.5.0 及更早要手动把 zip 解到旧目录上。

## 命令行

新版（0.7.0-beta.1 起）AppImage 自带 CLI，`savagewind --help`：

| 命令 | 作用 |
| --- | --- |
| `setup [目录]` | 摆好游戏文件并编译游戏代码；不带目录 = 用已拷好的那份重编 |
| `status` | 游戏文件是否就绪、版本、DLC |
| `verify` | 逐个校验游戏文件和 DLC |
| `update` | 检查有没有新版本 |
| `config` | 打开配置界面 |
| `paths` | 各个路径（数据目录、游戏文件、设置、存档、shader 缓存…） |
| `settings` | 读写设置 |
| `saves` | 存档与备份 |
| `shaders` / `precompile-shaders` | shader 预编译 |
| `launch-options` | 启动参数 |
| `run` | 直接进游戏 |

`setup` 支持 `--json`（逐行输出 JSON 进度：阶段 copy / build / shaders）。
**没有命令就是正常启动**（装好了进游戏，没装好出启动画面）。

## 从源码构建（Linux）

Debian 13 / Ubuntu 25.04+ 的包：

```bash
sudo apt install clang lld make pkg-config python3-venv libsdl3-dev libavformat-dev libavcodec-dev \
    libavutil-dev libswscale-dev libvulkan-dev libshaderc-dev zlib1g-dev glslc vulkan-tools
```

（clang 要 18 或更新：提升出来的 FP/SIMD 代码用了 `__builtin_elementwise_*`；
SDL3 要 3.2 或更新。）

然后：

```bash
python3 -m venv tools/venv && tools/venv/bin/pip install lz4 capstone unicorn
make -j         # 只出启动画面（还没有游戏代码）
make gen        # 从自己的游戏文件重新编译游戏代码
make -j         # -> build/savagewind 和游戏代码库 build/swgame.so
```

跑：`./build/savagewind`（仓库根目录）。**当前目录有 `extracted/` 时就用它**
（开发模式），否则用 `~/.local/share/savagewind`。

`extracted/` 放自己解出来的游戏文件：

```
extracted/
  exefs/   main, main.npdm, rtld, sdk, subsdk0
  romfs/   完整的 RomFS（本体 + 更新合并）
```

`make gen` 会按 `main` 模块的 build id 选对应版本的补丁，
所以**换游戏版本必须重新 `make gen`**，旧 C 代码会被清掉。

## 游戏文件怎么解

上游不提供游戏文件，也不解密。玩家从自己的主机上解出来即可。
只有 NSP / XCI 时，用 hactool 合并本体和更新（更新包是 BKTR 补丁）：

```bash
# 1. 本体和更新各自导出成独立 .nca（程序 NCA：本体带 RomFS，更新带 BKTR 段）
# 2. 合并（section 序号要用更新的 BKTR 那一段，写 0 会存成更新的 ExeFS）
hactool -x -y --basenca=base.nca --section1=merged/romfs.bin update.nca
```

`merged/romfs.bin` 是合并后的 RomFS 镜像；`extracted/romfs/` 的文件树可以从镜像里按索引导出。

## 注意

- **RomFS 的文件数要完整**：完整的 1.9.0（本体 + 更新合并）有 **41062 个文件**，
  总字节 15129626830。少一个文件（少 180 个也会）游戏会在第一帧前崩。
  上游的设置界面会校验这个数，issue #686 就是少了一个文件导致 setup 拒绝。
- **hactool 认不出改过名的容器**：对重打包的 NSP / XCI 会报
  `Invalid NCA header! Are keys correct?`。用 `-t pfs0` / `-t xci` 指定类型，
  或者把里面的 NCA 拆成独立文件再喂给它。
- **keys 文件里的 17 字节值**：Lockpick 写的 `master_kek_source_*` /
  `mariko_master_kek_source_*` 是 16 字节密钥后面跟一个 NUL，hactool 只接受 16 字节，
  报 `Key (...) must be 32 hex digits!` 或直接退出。把尾部 NUL 去掉再给 hactool。
- **1.9.0 更新包是 titlekey crypto，title.keys 里可能缺它的 rights id**：
  本体 XCI 是 standard crypto（prod.keys 就能解），但 1.9.0 更新 NSP 的 NCA 是
  `Encryption Type: Titlekey crypto`，`Rights ID: 01007EF00011E8000000000000000003`。
  title.keys 里没有这条时，hactool 报
  `[WARN]: Unable to match rights id to titlekey. Update title.keys?`，
  解出来的 section 全是随机字节（`section 0 is corrupted!`）。
  解决办法：把**旧的 title.keys 备份**里的条目合并进现在的 title.keys
  （本机在 `Firmwares/title.keys.old-backup` 里就有这条：
  `01007ef00011e8000000000000000003 = 2566d59be1cb9bfcc2c1b8c648b8ed0d`）。
  合并后 NCA 里的 `.tik` 也能正常解析了。
- **hactool 不展开 `~`**：`--exefsdir=~/sw-work/exefs` 这种写法它不报错，
  但文件会**一个都存不下来**（日志里照样打 "Saving xxx to ~/..."）。
  一律写绝对路径。
- **更新 NCA 的 exefs 要分两步取**：更新包的 section 0 是个 PFS0，
  `--exefsdir` 对它不生效（一个文件都不存）。先存成文件再当 PFS0 解：

  ```bash
  hactool -t nca --section0=section0.bin update.nca
  hactool -t pfs0 --outdir=exefs/ section0.bin
  ```

  本体 NCA 可以一步到位：`hactool -t nca --exefsdir=exefs/ base.nca`。
- **合并 RomFS 可以一步做完**：`--basenca=` 加上 `--romfsdir=` 会直接解出
  合并后的文件树（41062 个文件），不用先落 `merged/romfs.bin` 再解一次：

  ```bash
  hactool -t nca -x -y --basenca=base.nca --romfsdir=extracted/romfs update.nca
  ```
- **Debian 13 的 Vulkan 头偏旧**（1.4.309，没有 `VK_KHR_unified_image_layouts`）：
  上游已经兼容，反馈回路会退回 `ATTACHMENT_FEEDBACK_LOOP_OPTIMAL` 布局，功能不受影响。
  （本机现在是 Fedora 45，Vulkan 头更新，这条只作参考。）
- **更新包的标题 ID = 本体 ID + 0x800**（王国之泪那边同理）。
- **游戏语言是区域语言**：`savagewind.ini` 里 `text_language = CNzh` / `TWzh` / `USen`……
  简体中文对应游戏自己的 `zh-Hans` / `zh-Hant` 两个代码，**不是** `zh-CN` / `zh-TW`——
  游戏自己的表里就是这两个，给错了游戏会退回日语。
- **全屏和分辨率**在 `savagewind.ini`（`fullscreen = 1` 等），
  也要能在游戏的 Options 里改（上游把设置页接进了游戏自己的菜单）。
- **Debian 13 的 Vulkan 头偏旧**（1.4.309，没有 `VK_KHR_unified_image_layouts`）：
  上游已经兼容，反馈回路会退回 `ATTACHMENT_FEEDBACK_LOOP_OPTIMAL` 布局，功能不受影响。
- **编译很慢**：游戏代码是一大堆 C，`make gen` 约 1 分钟，`make -j` 编译 12 核约 20 分钟。
- **需要 Vulkan 1.3 的驱动**（Mesa RADV / ANV / NVK 等）和 AVX2 的 CPU；
  没有 AVX2/FMA 时游戏代码会退成兼容模式（`-march=x86-64-v2`），慢一些。
- **上游的 issue 里 Linux 常见坑**：HDR 显示异常（#369）、
  菜单 UI 错位（#90）、Arch 上的杂七杂八（#7）；
  菜单卡顿（#688，0.5.0-alpha.5 的 RX 7600）、帧率上不去（#692）也有人在报。
- **官方不提供也不接受游戏文件的分享**，issue 里贴游戏文件、密钥、生成代码的评论会被删。

## 文字全是问号 / 标题画面直接闪退（字体问题）

**现象**：游戏里的中文全变成 `?`；菜单（配置界面）的中文也是 `?`；
严重时游戏在标题画面直接闪退，日志最后一行是
`FATAL: no usable system font substitute`。

**原因**：Switch 的系统字体不在游戏文件里，上游靠**硬编码路径**去系统上找（`runtime/hle/pl.c`）：

| 用途 | 上游找的路径 |
| --- | --- |
| 标准字体（拉丁/假名） | `/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf`、`/usr/share/fonts/TTF/DejaVuSans.ttf`、`/usr/share/fonts/dejavu-sans-fonts/DejaVuSans.ttf` |
| 中文 | `/usr/share/fonts/truetype/wqy/wqy-microhei.ttc`、`/usr/share/fonts/wqy-microhei/wqy-microhei.ttc`、`/usr/share/fonts/wqy-zenhei/wqy-zenhei.ttc`、Windows 的 `msyh.ttc`/`simsun.ttc`、macOS 的 `PingFang.ttc` |

- **Fedora 一个都没有**：Fedora 45 已经不装 DejaVu，也**没有** wqy 包。
- **Noto Sans CJK 用不了**：上游故意不列它——游戏自己的字体引擎只读 TrueType（`glyf`）轮廓，
  Noto Sans CJK 是 CFF/CFF2（Fedora 45 只有 `NotoSansCJK-VF.ttc`，`CFF2`），喂给它会崩。
  中文只能用 **TrueType(glyf)** 的中文字体。
- 找不到中文字体时，游戏不会崩，而是拿标准字体（拉丁）去画汉字 → 画不出 → 显示 `?`。

**解法**（上游支持的环境变量，两个都管用）：

| 变量 | 作用 |
| --- | --- |
| `SAVAGEWIND_FONT` | 标准字体（拉丁/假名），`.ttf` / `.otf` / `.ttc` 第一个 face / `.bfttf` |
| `SAVAGEWIND_CJK_FONT` | 中日韩字体（汉字/假名/谚文），同一个变量同时管游戏内文字和菜单文字 |

本机的做法（2026-11-29）：

```bash
sudo dnf install -y dejavu-sans-fonts   # 提供 /usr/share/fonts/dejavu-sans-fonts/DejaVuSans.ttf（正好是上游找的路径）
```

`~/.local/bin/savagewind` 原来是指向 AppImage 的软链，**改成脚本**，
导出这两个变量再 exec AppImage（`~/.local/share/applications/savagewind.desktop`
的 `Exec` 也要一起改成这个脚本，否则从图标启动就丢环境变量）：

```bash
export SAVAGEWIND_FONT=/usr/share/fonts/dejavu-sans-fonts/DejaVuSans.ttf
export SAVAGEWIND_CJK_FONT=/home/bougie/.local/share/fonts/maple-mono-cn/MapleMonoNormal-CN-Regular.ttf
exec /home/bougie/.local/opt/savagewind/Savage_Wind-<版本>-x86_64.AppImage "$@"
```

中文字体用本机已有的 **Maple Mono Normal CN**（`glyf` 轮廓，汉字 + 假名都有）。
`Droid Sans Fallback`（`/usr/share/fonts/google-droid-sans-fonts/DroidSansFallbackFull.ttf`）
也是 TrueType，带汉字和谚文但**没有假名**；Noto Sans CJK 只有菜单能用（ImGui 读得了 CFF），
给游戏用会崩。

验证（跑一次看日志）：

```
[pl] system font /usr/share/fonts/dejavu-sans-fonts/DejaVuSans.ttf (759720 bytes)
[pl] system font /home/bougie/.local/share/fonts/maple-mono-cn/MapleMonoNormal-CN-Regular.ttf (18508500 bytes)
```

有这两行就说明字体找到了，没有 `FATAL: no usable system font substitute`。

**注意**：`SAVAGEWIND_FONT` 用 DejaVu 只带拉丁，**没有假名**；
如果把 `text_language` 改成日语，标准字体里的假名会变问号——
那时候把 `SAVAGEWIND_FONT` 也指到 Maple Mono Normal CN（它有假名），或者另找一个带假名的 TrueType。

## 0.7.0-beta.1（第一个 beta）新东西

- **更快**：runtime 的 PGO 构建重新训练过，游戏代码改用 `-O2` 编译，
  上游测试路线普涨 20-40%。
- **Mods**：`Settings > Mods` 里管理 `mods/` 下的 mod，开关、加载顺序、冲突提示；
  SWMM+ 部署的 mod 也会加载，配置界面能装 SWMM+。
- **成就**：85 个成就从存档里读，F1 > Achievements 里看，部分成就给 amiibo 图样的奖励。
- **新界面**：配置界面和 F1 菜单换成 SWMM+ 风格，游戏的 Options 直接接 F1 菜单。
- **Intel XeSS** 上采样器（Native 模式也有），另有 DLSS DLAA，渲染倍率上限到 100%。
- **无障碍/辅助**（F1 > Gameplay > Accessibility）：无敌、回血、无坠落伤害、
  生命值显示、无限耐力、冲刺 125-400%、一击必杀、耐久 0.125 倍、无限箭、速度 50-200%、
  对话文字 85-150%。
- **控制**：每个动作可绑第二个键；ZL/ZR 改成切换；「Xbox 布局」开关；
  蹲下/瞄准可以和防御同时按；游戏内的 Options 打开 F1 菜单。
- **HUD**：动态 HUD（不需要时才隐藏）、HUD 尺寸、HUD 贴边（16:9 以外的比例都支持）。
- **工具**：自由相机关键帧（`K` 打点、`P` 播放）；`savagewind` CLI；
  给地图/追踪器用的只读 socket；`take` 卸下装备。
- 修复：cucco 围住林克时卡死、回忆/amiibo 相关崩溃、Linux 上 AppImage 误报
  「需要 SSE4.2 的 CPU」（现在自己读 CPUID）等。

## 本机状态（2026-12-04 更新后）

- Fedora 45 / amd64，12 核（AVX2+FMA，走 v3 构建），AMD Radeon RX 9070（RADV）。
- **用官方 AppImage 装**（`~/.local/opt/savagewind/Savage_Wind-0.7.0-beta.1-x86_64.AppImage`，
  上游 v0.7.0-beta.1）——AppImage 自带 zig cc 和 swgen，**不用装编译工具链**，
  也不需要 .NET / Python 依赖（本机就没装 gcc / clang / make）。
  首次 setup 用命令行做：

  ```bash
  ~/.local/opt/savagewind/Savage_Wind-<版本>-x86_64.AppImage setup <含 exefs/ 和 romfs/ 的目录>
  ```

  它自己拷贝游戏文件到 `~/.local/share/savagewind/extracted/` 并在本机编译游戏代码
  （本机 12 核 **195 秒**，产出 `swgame.so` 226M），最后打印「游戏文件已就绪」。
  首次运行日志里 `romfs: version "1.9.0", 41062 files, 15129626830 bytes` 就是校验通过。
- **2026-12-04 更新：0.6.0-alpha.6 → 0.7.0-beta.1**。
  换 AppImage（旧的那份改名留成 `Savage_Wind-0.6.0-alpha.6-x86_64.AppImage.bak-2026-12-04`），
  再跑一次 `setup`（不带目录 = 用已经拷好的游戏文件重编），约 5 分钟，
  日志里 `[update] version 0.7.0-beta.1 is set up`，
  `status` 变成 `Ready: yes`。游戏文件、存档、设置都没动。
  预编译 shader 里有 24 个 AGL compute shader 翻译失败（`unknown instruction eb18...`），
  上游说这些 shader 本来就不画，不影响。
- 游戏文件是本机自己解的 1.9.0（本体 XCI + 1.9.0 更新 NSP，hactool 合并 BKTR），
  加上卡带里的两个 DLC（aoc1 7094 文件、aoc2 1 文件，都是 3.0）。
  解出来的临时目录（`exefs/` `romfs/` `aoc1/` `aoc2/`，约 30G）setup 拷完就可以删了；
  留着的一份在 `~/.local/share/savagewind/extracted/`（17G）。
- 之前是从源码构建的（`~/Projects/SavageWindRecomp`，基于上游 v0.5.1-alpha.5），
  那份源码目录和 `~/.local/share/savagewind` 已经不在了，等于从零重装。
  上游自带的 Linux 测试脚本：`tools/linux/test_run.sh`，
  `SAVAGEWIND_TEST_WARP=plateau` 可以跳到初始台地、`SAVAGEWIND_INPUT` 模拟按键。
- 桌面入口：`~/.local/share/applications/savagewind.desktop`（右键还有
  「Savage Wind Configuration」），图标在 `~/.local/share/icons/hicolor/`；
  命令行入口 `~/.local/bin/savagewind`（2026-11-29 起是脚本，不再是软链：
  导出 `SAVAGEWIND_FONT` / `SAVAGEWIND_CJK_FONT` 再 exec AppImage，见上面「文字全是问号」一节）。
  **换版本后要改这个脚本里的 `APPIMAGE=` 那一行**，指向新的 AppImage。
- 2026-11-29 修掉了中文全是问号：装 `dejavu-sans-fonts` 补标准字体，
  `SAVAGEWIND_CJK_FONT` 指到 Maple Mono Normal CN 补汉字。
  另外 `/usr/share/fonts/truetype/wqy/wqy-microhei.ttc` 是指向 Maple Mono 的**软链**
  （上游硬编码找的就是这个路径），所以即使不设环境变量也能找到中文字体。

- **2026-12-27 更新：0.7.0-beta.1 → 0.7.2-beta.1**。下载新 AppImage 到
  `~/.local/opt/savagewind/`（113 MB）并 `chmod +x`，旧版改名留作 `.bak-2026-12-27`，
  启动器 `~/.local/bin/savagewind` 的 `APPIMAGE=` 改指新文件。设置与存档不受影响。
