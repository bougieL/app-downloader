# Polaris

Linux 上的游戏串流**主机端**（host），说 Moonlight 协议，Moonlight / Artemis 客户端可直接配对串流。
定位是「不放弃你的桌面」：游戏可以跑在独立的隐形会话里（Private Stream），显示器、窗口、布局都不动，
甚至无显示器也能跑；需要看真实桌面时再选 Mirror Desktop。

- 只做 Linux 主机（Windows / macOS 主机不计划做）
- 自家客户端是 **Nova**（Android 稳定，Linux / Steam Deck / Steam Frame 在 beta），能读主机的扩展 API；
  Moonlight 只能用标准协议那部分（见「注意」第 8 条）
- 硬件编码：NVIDIA（NVENC，验证最充分）、AMD / Intel（VA-API）、Vulkan Video（实验）、软件兜底
- 有 Web 控制台（Mission Control）：实时质量评分、延迟、帧率、丢包、**实际选中的采集路径**；还有 Doctor 诊断和 Live Tuning 调码率
- 游戏库导入：Steam、Heroic（GOG / Epic）、Epic Linux Preview、Lutris、ROM 目录

## 仓库与文档

- 仓库：<https://github.com/papi-ux/polaris>
- 文档：<https://papi-ux.com/docs/>（Quick start、Compatibility、Fedora 指南、Play with Moonlight 等）
- 客户端 Nova：<https://github.com/papi-ux/nova>
- 包仓库签名公钥指纹：`58017EDFFA9F803E07ED26F835F13F14FAAD15CC`
  （公钥地址 `https://repo.papi-ux.com/polaris.gpg`，导入前用 `gpg --show-keys` 核对）

## 资产命名规则（GitHub Release）

| 平台 | 资产 |
| --- | --- |
| Fedora 45 | `Polaris-fedora45-x86_64.rpm` |
| Fedora 44 | `Polaris-fedora44-x86_64.rpm` |
| 可选 DRM/KMS 采集助手 | `Polaris-kms-fedora45-x86_64.rpm` / `Polaris-kms-fedora44-x86_64.rpm` |
| Arch / CachyOS | `Polaris-arch-x86_64.pkg.tar.zst` |
| SteamOS | `Polaris-steamos3.8-x86_64.pkg.tar.zst`、`Polaris-steamos3.9-x86_64.pkg.tar.zst` |
| Ubuntu 24.04 | `Polaris-ubuntu24.04-x86_64.deb`（实验） |

- 名字里带 `-debug-` 的是调试版（体积上百 MB），别装
- **release 不带 `SHA256SUMS` / `checksums.txt`**，完整性只能靠 RPM/包管理器签名保证
- `polaris-kms` 要求与 `polaris` **版本完全一致**，必须同一个事务升级/重装
- Fedora 要装对应大版本的包（`/etc/os-release` 的 `VERSION_ID`），跨版本不通用

## 安装方式清单（Fedora）

**方式 A：签名包仓库（推荐）**——之后 `sudo dnf upgrade` 就能更新

```bash
sudo curl --location --output /etc/yum.repos.d/polaris.repo https://repo.papi-ux.com/fedora/polaris.repo
sudo dnf install polaris
sudo -H polaris --setup-host
polaris                      # 或 systemctl --user enable --now polaris
```

- repo 文件用 `$releasever/$basearch`，会跟随 Fedora 大版本升级
- 仓库只提供**稳定版**，且发布有延迟：GitHub 上出了新版本后几小时内仓库可能还给上一个版本
  （2026-12-20 实测：GitHub 最新 `v1.5.0.1`，仓库给的是 `1.5.0-1`）。要立刻用最新版就下 RPM

**方式 B：直接下 RPM**（不走仓库，更新要重新下文件）

```bash
wget --output-document=./Polaris-fedora45-x86_64.rpm \
  https://github.com/papi-ux/polaris/releases/latest/download/Polaris-fedora45-x86_64.rpm
sudo dnf install ./Polaris-fedora45-x86_64.rpm
sudo -H polaris --setup-host
```

**方式 C：一键脚本**（校验签名密钥 → 加仓库 → 装包 → 跑主机设置）

```bash
curl -fsSL https://repo.papi-ux.com/install.sh | sh -s -- --dry-run   # 先看它要跑什么
curl -fsSL https://repo.papi-ux.com/install.sh | sh
```

上游没有 AppImage / Flatpak 资产，主机端也不适合 Flatpak（要系统级 udev 规则和用户服务）。

## 检测当前安装方式

```bash
rpm -q polaris                                   # 装没装、什么版本
command -v polaris                               # 一般是 /usr/bin/polaris
ls /etc/yum.repos.d/polaris.repo                 # 有 → 走方式 A，能 dnf upgrade
systemctl --user is-enabled polaris              # 用户服务是否自启
```

- `rpm -q polaris` 有结果就说明是 rpm 系安装；再看板子上有没有 `polaris.repo` 决定能否 `dnf upgrade`
- 仓库装的和手动 `dnf install ./xxx.rpm` 装的是同一个包名，dnf 层面看不出区别，
  **只有 repo 文件能决定后续能不能 `dnf upgrade polaris`**

## 主机集成与自启

```bash
sudo -H polaris --setup-host          # udev 规则 + modules-load（包自带时只做校验），不开防火墙端口
systemctl --user enable --now polaris # 后台自启（用户服务，能访问图形会话）
systemctl --user add-wants graphical-session.target polaris.service   # GNOME 必须额外加，见注意 4
```

- 不重启就想用虚拟输入/手柄：装完跑一次 `--setup-host`（它会 `modprobe uinput uhid`），或手动
  `sudo modprobe uinput uhid`
- 手柄和键鼠的 seat isolation（客户端设备隔离）需要用户进 `input` 组：
  `sudo usermod -aG input <用户名>` 后重新登录；不做隔离就不需要
- 无显示器/无桌面登录的专用串流机：`sudo -H polaris --setup-host --enable-headless-boot`

## 首次配置

- 全新安装打开 `https://localhost:47990/#/welcome` 建 Web 账号，向导会依次走：
  GPU and Encoder（显示每块 GPU、选中的编码器、还缺什么）→ Launch Mode（推荐 **Private Stream**）→
  Network（端口、一键信任家庭网段）→ Pair Client → First App
- 升级/重装后打开 `https://localhost:47990/#/login`；包操作会保留 `~/.config/polaris` 里的凭据、配对密钥、设置和游戏库
- 端口：基础端口 47984，Web 控制台 47990（改端口后 Web 在「端口 + 1」）
- Private Stream 对应配置项 `linux_stream_mode = headless_stream`；
  NVIDIA 上选 Private Stream (GPU-native) = `windowed_stream` + `linux_prefer_gpu_native_capture = enabled`

## 更新

沿用检测出来的方式。本机是方式 A（签名仓库）：

```bash
sudo dnf upgrade polaris          # 装了 polaris-kms 就写 sudo dnf upgrade polaris polaris-kms
sudo -H polaris --setup-host      # 刷新 udev 规则和模块配置
systemctl --user restart polaris  # 会断开正在串流的客户端，先确认没有活跃串流
```

方式 B 则是重新下新版本 RPM 再 `sudo dnf install ./Polaris-fedoraXX-x86_64.rpm`，同样跟一次
`--setup-host` 和服务重启。

## 卸载

```bash
systemctl --user disable --now polaris
sudo dnf remove polaris           # 装了 polaris-kms 先跑 sudo -H polaris --setup-host --disable-kms
```

包自带的 udev 规则和 modules-load 配置随包移除；`~/.config/polaris` 保留，想要干净就自己删。

## 平台差异：GNOME + Wayland + AMD

- **Host Virtual Display 在 GNOME Wayland 上用不了**。它需要「能创建虚拟输出 + 能按输出采集」两者都有：
  KDE Plasma（EVDI + kscreen-doctor + KWin capture）或 Hyprland（原生虚拟输出后端）。
  GNOME / Sway 这类没有这些路径的桌面，即使 EVDI 能建出连接器也无法串流这个模式
- Desktop Takeover 仅 Hyprland；Headless Dongle（假负载）仅 KDE Plasma
- **Mirror Desktop 在 GNOME 上走 XDG Portal 采集**，可用；X11 会话走 X11 采集，每帧过系统内存
- `capture = wlr` 需要 wlroots 合成器；KDE 和 GNOME 没有它的协议，只能服务两个 Private Stream 模式
- **AMD / VA-API：采集故意每帧过系统内存（SHM）**，Mission Control 会如实报告；DMA-BUF 路线在验证安全前保持关闭
- **Private Stream 永远是 SDR**（Polaris 自己的 labwc 会话不上报 HDR 元数据）。
  真 HDR 需要 Mirror Desktop + `capture = kms` + `sudo -H polaris --setup-host --enable-kms`，
  官方只在 KDE Plasma + NVIDIA 上验证过
- AMD 上 Vulkan Video（实验）：Auto 会先试它，VA-API 兜底；这个构建不带 AV1，Gamescope Stream 上没有 HDR
- 双 GPU 主机：向导的 GPU and Encoder 会列出每块 GPU 和它将用的编码器；Intel Arc 上要手动设 `adapter_name`

## 注意（踩坑记录）

1. **dnf 首次会问是否导入仓库密钥，非交互环境下默认答 N** → `repo_gpgcheck=1` 校验失败，报
   `repomd.xml GPG signature verification error: Signing key not found`，`dnf info polaris` 显示
   `No matches found`。解决办法：先核对指纹再导入，或用 `-y` 接受导入
   ```bash
   curl -fsSL https://repo.papi-ux.com/polaris.gpg -o /tmp/polaris.gpg
   gpg --show-keys --with-fingerprint /tmp/polaris.gpg     # 应为 5801 7EDF FA9F 803E 07ED 26F8 35F1 3F14 FAAD 15CC
   sudo rpm --import /tmp/polaris.gpg
   ```

2. **Fedora 主仓库没有 `mesa-va-drivers`**，AMD 硬件编码要装 RPM Fusion 的 freeworld 版
   （`mesa-va-drivers-freeworld`），否则向导的 GPU and Encoder 会报缺硬件编码。
   验证某块 GPU 能不能编：
   ```bash
   vainfo --display drm --device /dev/dri/renderD128 | grep -E "VAProfile(H264|HEVC|AV1)"
   ```
   看到 `VAEntrypointEncSlice` 才是能编码；只有 `VAEntrypointVLD` 说明只能解码
   （注意输出可能很长，别截断：RX 9070 XT 实测 AV1 同时有 VLD 解码和 EncSlice 编码两个入口，
   截断后误判成「只有解码」；Polaris 文档说的「不带 AV1」指的是 Vulkan Video 那条路线，VA-API 路线会探测 GPU 实际能力）

3. **装完不重启的话虚拟输入要先加载模块**：包脚本会提示 `sudo modprobe uinput uhid`，
   或者跑一次 `sudo -H polaris --setup-host`（它会 reload udev 规则并加载模块）

4. **GNOME 上 `systemctl --user enable polaris` 不会真的自启**：它把服务挂到
   `xdg-desktop-autostart.target`，而 GNOME 不启动这个 target。必须再跑一次
   ```bash
   systemctl --user add-wants graphical-session.target polaris.service
   ```

5. **Polaris 不改防火墙**（包和 `--setup-host` 都不开端口）。firewalld / ufw 拦着时，局域网客户端会
   发现不到、配对不上或串流起不来；主机日志会出现 `Initial Ping Timeout: no video ping arrived on UDP`。
   保持防火墙开着、只对本地网段放行即可（文档给的是 rich rule 示例，网段和网卡名要换成自己的）：
   `sudo firewall-cmd --get-active-zones` 看网卡在哪个 zone，再按
   <https://papi-ux.com/docs/moonlight/#allow-the-ports-through-a-linux-firewall> 加规则。
   Fedora Workstation 默认 zone 本身就放行 `1025-65535/tcp` 和 `1025-65535/udp`，
   基础端口 47984 起的端口都在范围内，通常不用改

6. **客户端自动发现依赖 avahi-daemon 且要开着 publishing**，否则客户端找不到主机，只能按地址手动添加

7. **dnf 事务会作废 dnf5daemon-server 排队的离线更新事务**（GNOME Software 里排队的更新会丢，
   提示 `Pending offline transaction has been invalidated`），需要的话重新排一次

8. **Moonlight 只能 PIN 配对**：在 Moonlight 里加主机并留着它显示的 4 位 PIN，然后在 Web 控制台
   `Devices → Manual PIN` 填 PIN、选访问级别（默认 Game Control）、Send。
   Moonlight 不能用 Nova 的 Trusted Pair / 二维码，也不能按次选 launch mode（用主机全局模式或应用里的
   Launch as），没有 Play Setup / Spaces / PyroWave；HDR、Wake-on-LAN 可用

9. 仓库发布有延迟：GitHub release 出了新版本后，仓库可能还在提供上一个版本（见「安装方式清单」方式 A）
