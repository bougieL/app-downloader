# Steam（Linux）

- 应用 ID：`com.valvesoftware.Steam`（Flathub，flatpak 版）
- 官网：https://store.steampowered.com
- 相关上游：[Wine](https://www.winehq.org)、[Proton](https://github.com/ValveSoftware/Proton)

本篇记录两种安装方式（Flatpak / 原生 RPM）、原生 RPM 的音频链路，以及 2026-11 排查的
「游戏内滋滋声（爆音）」问题、2026-12 排查的「游戏启动无窗口卡死（mountmgr 死循环）」问题。

## 安装方式

两种方式只选一种，同时装会出现两个同名命令、桌面项重复。

### Flatpak 版

```bash
flatpak install flathub com.valvesoftware.Steam
```

沙箱隔离，宿主升级不影响它；但所有踩坑记录（音频链路、爆音修复）都是在这版上排查出来的。

### 原生 RPM 版（Fedora）

Steam 不是自由软件，Fedora 官方源里没有，要用 RPM Fusion 的 **nonfree-steam** 仓库：

```bash
# 仓库定义：/usr/share/dnf5/repos.d/rpmfusion-nonfree-steam.repo
# 该文件归 rpmfusion-steam-release 包管，直接改会被系统更新覆盖，
# 用 dnf5 的 override 机制改源（见 docs/mirrors.md）
sudo dnf install steam
```

装的 rpm 只是个引导器，真正的客户端在**首次运行时从 Valve 下载**到 `~/.local/share/Steam`
（约 3 GB，含 steamrt3 运行时），下载完才弹登录窗口。国内网络下这一步可能要几分钟。

检测当前装的是哪种：

```bash
flatpak list | grep -i steam     # 有输出 = flatpak 版
rpm -q steam                     # 有输出 = 原生 rpm 版
```

## 游戏库放到其他磁盘

库列表存在 `~/.local/share/Steam/config/libraryfolders.vdf`（老版本还有一份在
`~/.local/share/Steam/steamapps/libraryfolders.vdf`），格式是「现代版」：

```
"libraryfolders"
{
	"0"
	{
		"path"		"/home/<user>/.local/share/Steam"
		"label"		""
		"contentid"		"4463664093771235504"
		"totalsize"		"0"
		"update_clean_bytes_tally"		"0"
		"time_last_update_verified"		"0"
		"apps"
		{
		}
	}
	"1"
	{
		"path"		"/mnt/kioxia/SteamLibrary"
		...
		"apps"
		{
			"1245620"		"72118286407"
		}
	}
}
```

- `0` 是 Steam 客户端自己所在的目录，不要动；额外库从 `1` 开始编号。
- `apps` 里是 appid → 字节数，写错 Steam 启动时会自己重扫 `steamapps/appmanifest_*.acf` 修正。
- `contentid` 用目标库里 `libraryfolder.vdf` 的值；没有就随便填，Steam 会重新生成。

改完重启 Steam，日志里出现这行说明认了：

```bash
grep ShareExistingSteamLibraries ~/.local/share/Steam/logs/console-linux.txt
# ShareExistingSteamLibraries: sharing Steam libraries: /mnt/kioxia/SteamLibrary
```

也可以走 Steam 界面：下载 → Steam 库 → 添加库文件夹 → 选目录。两种方式等价。

### 与 Windows 版共用同一个库目录

Windows 版的 Steam 装在 `D:\Program Files (x86)\Steam`，库目录在 `D:\SteamLibrary`，
Linux 下对应 `/mnt/kioxia/SteamLibrary`。同一个目录被两个系统共用时：

- **游戏本体文件可以共用**，两边下载的 depots 通用，不用重复下几十 G。
- **Proton 前缀（`steamapps/compatdata/<appid>`）也是共用的**，Windows 上建的 Wine 前缀会被
  Linux 直接拿去用。前缀里的 Wine 版本和 Windows 上不一致时可能出问题，最坏情况是
  删掉 `steamapps/compatdata/<appid>` 让 Linux 侧重建——但这样 Windows 那边也要重建。
- **两边不要同时开同一个游戏**，共用前缀会互相覆盖。
- **Linux 客户端会往 Windows 那边写东西**：实测它给 `appmanifest_*.acf` 补了 `SharedDepots`
  字段，还在 `steamapps/common/` 下建了指向 Linux 客户端的 `Steam.dll` 符号链接。
  共享目录不是只读的，改之前先备份。

### 坑：库目录在 NTFS 上

本机的 `/mnt/kioxia` 是 ntfs3 挂载（非 FAT/exFAT），实测：

- **符号链接能用**（Steam 自己就在里面建了 `Steam.dll -> ...` 的软链），ntfs3 支持。
- **可执行位能用**（`chmod +x` 生效），ntfs3 存了 POSIX mode。
- 挂载参数是 `uid=1000,gid=1000,dmask=0022,fmask=0022`，新建文件默认 644，
  依赖「目录里所有文件都默认可执行」的脚本类启动器要注意权限。
- NTFS 大小写不敏感，个别游戏遇到文件冲突时要留意。
- **游戏本体放 NTFS 没问题，但 Proton 前缀（compatdata）放 NTFS 有大坑**：ntfs3 对带
  冒号的名字按 ADS 解析，会造出删不掉的幽灵条目喂给新版 mountmgr 的死循环，
  症状是游戏启动无窗口卡死，见「已知问题」一节。

### 新装游戏默认装到哪个库

「默认安装位置」不是存在 `libraryfolders.vdf` 里，而是登录后的界面设置
（下载 → Steam 库 → 目标库 → 设为默认），未登录时客户端根本没有这个用户配置。
没设默认时，安装对话框里的「安装位置」下拉要手动选目标库。

## 音频链路

Flatpak 版 Steam 跑 Windows 游戏时，声音要经过 Wine → PipeWire → ALSA → HDMI 四层：

```
游戏 → winepulse.drv (Wine 的 PulseAudio 驱动) → pipewire-pulse 兼容层
     → PipeWire 核心 → ALSA (snd_hda_intel) → HDMI → 电视/显示器
```

**只有 Proton 游戏会经过 `winepulse.drv`。** 看视频、听歌走的是宿主原生 ALSA/PipeWire，不经过这一层。
这是判断「同一个硬件上，为什么只有游戏有声音问题」的关键分界线。

Wine 的音频驱动优先级写死在 `mmdevapi.dll` 里，字符串字面量是 `pulse,alsa,oss,coreaudio`——
即先试 `winepulse.drv`，加载失败才回退 `winealsa.drv`。

## 排查音频问题用到的命令

### 看当前 PipeWire 拓扑

```bash
wpctl status                      # 设备、sink、stream 列表
pw-dump | python3 -m json.tool    # 完整属性（含 node.latency、audio.channels）
```

`wpctl status` 的 `Streams:` 一段最直观，能直接看到流的名字和它连到了哪个设备：

```
 ├─ Streams:
      75. ALSA plug-in [wine64-preloader]
           86. output_FR       > Mi TV:playback_FR	[active]
           87. output_FL       > Mi TV:playback_FL	[active]
```

流名带 `ALSA plug-in` = 走 winealsa；带 PulseAudio 字样 = 走 winepulse。

### 看 xrun（欠载）计数

xrun 是数字音频里出现爆音的直接原因。`ERR` 列是进程启动以来的累计错误数：

```bash
pw-top -b -n 2 | grep -E '^R ' | grep hdmi
```

计数持续增长 = 正在爆音；不增长 = 链路健康。

### 看显卡时钟跳变

AMD 显卡在负载低时会反复切降频档，视频时钟跳变会牵动 HDMI 音频：

```bash
cat /sys/class/drm/card0/device/pp_dpm_sclk    # 带 * 的是当前档位
cat /sys/class/drm/card0/device/gpu_busy_percent
cat /sys/class/drm/card0/device/hwmon/hwmon*/power1_average
```

### 看 HDMI 设备报告的音频能力

电视通过 ELD（EDID Like Data）向主机报告它支持几声道、哪些采样率：

```bash
cat /proc/asound/card0/eld#0.3
```

输出里 `speakers [0x1] FL/FR` 表示电视只接受立体声；`sad0_rates` 列出支持的采样率。

### 录制数字音频做离线分析

确认「声音是数字信号里就有的，还是模拟环节引入的」，录一段出来看波形和频谱：

```bash
# 录游戏的输出（stream 名字见 wpctl status）
pw-record --target="<stream 名>" --rate 48000 --channels 12 --format s16 out.wav

# 录 sink 实际送到设备的信号，要带 .monitor 后缀
pw-record --target=alsa_output.pci-0000_03_00.1.hdmi-stereo-extra3.monitor \
          --rate 48000 --channels 2 --format s16 out.wav
```

**注意**：录 sink 不加 `.monitor` 会录到全零数据——那是 sink 的输入侧，不是输出侧。
判断数字音频是否干净，看三个指标：有无削波（`|x| >= 32760`）、有无相邻样本跳变（咔哒声）、
高频段能量占比是否异常抬升（嘶声）。

```bash
uv run --with numpy python - <<'EOF'
import numpy as np
raw = open('out.wav','rb').read()
off = raw.find(b'data') + 8
x = np.frombuffer(raw[off:], dtype='<i2').astype(np.float64)
print('削波样本:', (np.abs(x) >= 32760).sum())
dd = np.abs(np.diff(x))
idx = np.where(dd > np.percentile(dd, 99.99) * 4)[0]
print('咔哒声:', len(idx), '个, 时刻:', [round(i/48000, 3) for i in idx[:10]])
EOF
```

## 排查游戏启动问题用到的命令

游戏「点了开始但窗口不出来」时,先分清是**崩溃退出**还是**卡死**:

```bash
# 进程加了又立刻移除 = 崩溃;进程一直在 = 可能卡死
tail ~/.local/share/Steam/logs/gameprocess_log.txt
tail ~/.local/share/Steam/logs/compat_log.txt | grep <appid>

# 游戏主进程还在但 CPU≈0、wchan 停在管道读取上 = 卡死等别的进程
pgrep -af <游戏 exe 关键字>
cat /proc/<pid>/wchan        # anon_pipe_read = 在等管道数据

# 找出占 CPU 的 wine 服务线程(卡死的根子通常在这里)
ps -L -p <winedevice pid> -o tid,pcpu,comm --sort=-pcpu | head
# 看它在内核里干什么;在用户态死循环的线程 wchan 是空的、状态 R
sudo cat /proc/<winedevice pid>/task/<tid>/stack

# 用户态栈要靠 gdb:能看到卡在哪个 .so 的哪个函数
sudo gdb -p <winedevice pid> -batch -ex "thread <tid>" -ex "bt 6"
# 卡在 syscall 参数上时,参数还能从寄存器里捞出来(如 fstatat 的路径在 $rsi)
sudo gdb -p <winedevice pid> -batch -ex "thread <tid>" -ex "x/s \$rsi"
```

UE5 游戏有没有真正启动,看它写没写引擎日志:
`<游戏目录>/<游戏名>/Saved/Logs/<游戏名>.log`,没有 = 死在引擎初始化之前。

## 已知问题

### 游戏内滋滋声（爆音），Windows 下正常

**现象**：Proton 游戏内有「滋滋」电流声，看视频没有；同一个游戏在 Windows 下正常。
角色说话时最明显，放音乐时轻一些。电视是 HDMI 输出。

**为什么 Linux 才有**：Wine 的 `winepulse.drv` 有两个还没合入上游的 bug：

- [MR9840](https://gitlab.winehq.org/wine/wine/-/merge_requests/9840)
  `winepulse.drv: A potential solution to audio crackling`——排空 buffer 时不留余量，
  jitter 直接造成欠载。
- [MR10792](https://list.winehq.org/hyperkitty/list/wine-gitlab@list.winehq.org/message/6GQNR3VMBTLXYEP6CUKSODHCJRFI3QMS)
  `winepulse.drv: Don't advance read pointer past data not yet consumed by PA`——
  winepulse 用「假时钟」推进读指针，必然与 PulseAudio 实际消费进度错位，产生重叠失真。
- [MR337](https://www.winehq.org/pipermail/wine-devel/2022-July/222335.html)
  `winepulse: Return device-specific values for GetMixFormat`——针对「设备声道数少于
  应用请求声道数」的场景。UE5 游戏请求 12 声道（7.1.4）而 HDMI 设备只有 2 声道时命中这条。

Windows 走原生 DirectSound，没有 `winepulse.drv` 这一层，所以不会中招。

**解决办法**：让 Wine 跳过 `winepulse.drv`，回退到 `winealsa.drv`。

```bash
# 全局生效，所有 Proton 游戏都走 winealsa
flatpak override --user --env=WINEDLLOVERRIDES=winepulse.drv=d com.valvesoftware.Steam
```

改完**必须重启 Steam**（旧进程的环境变量不会变）。验证：

```bash
flatpak run --command=sh com.valvesoftware.Steam -c 'echo $WINEDLLOVERRIDES'
# 应输出：winepulse.drv=d
```

启动游戏后 `wpctl status` 里流的名称应变成 `ALSA plug-in [wine64-preloader]`，
而不是 PulseAudio 相关名字。

Proton 脚本用 `append_to_env_str(self.env, "WINEDLLOVERRIDES", s, ";")` 追加而非覆盖，
所以这个 override 不会被 Proton 冲掉。

**原生 RPM 版没有 flatpak override**，要设同样的环境变量有两条路：

```bash
# 1) 只对单个游戏生效：Steam → 右键游戏 → 属性 → 启动选项
#    WINEDLLOVERRIDES=winepulse.drv=d %command%
```

```bash
# 2) 对所有游戏生效：套一层启动脚本，再让桌面项指过去
mkdir -p ~/.local/bin
cat > ~/.local/bin/steam-nopulse <<'EOF'
#!/bin/sh
export WINEDLLOVERRIDES=winepulse.drv=d
exec /usr/bin/steam "$@"
EOF
chmod +x ~/.local/bin/steam-nopulse

# 桌面项复制一份改 Exec（注意原文件里有十几条 Exec 行，只改第一条主启动项）
sed '0,/^Exec=\/usr\/bin\/steam %U/s//Exec=\/home\/<user>\/.local\/bin\/steam-nopulse %U/' \
  /usr/share/applications/steam.desktop > ~/.local/share/applications/steam.desktop
```

**同时加大 PipeWire 兼容层缓冲**（缓解 jitter）：

```bash
mkdir -p ~/.config/pipewire/pipewire-pulse.conf.d
cat > ~/.config/pipewire/pipewire-pulse.conf.d/10-bigger-buffer.conf <<'EOF'
context.properties = {
    pulse.min.quantum  = 1024/48000
    pulse.min.req      = 1024/48000
    pulse.default.req  = 2048/48000
    pulse.default.frag = 4096/48000
    pulse.idle.timeout = 0
}
EOF
systemctl --user restart pipewire-pulse
```

确认生效（这些属性挂在 `pipewire-pulse` 这个 client 上，不在 core 上）：

```bash
pw-dump | python3 -c "
import json,sys
for o in json.load(sys.stdin):
    if o.get('type')=='PipeWire:Interface:Client':
        p=o['info']['props']
        if 'pulse.min.quantum' in p:
            print(p['pulse.min.quantum'], p['pulse.default.req'])
"
```

**回滚**：

```bash
flatpak override --user --unset-env=WINEDLLOVERRIDES com.valvesoftware.Steam
rm ~/.config/pipewire/pipewire-pulse.conf.d/10-bigger-buffer.conf
systemctl --user restart pipewire-pulse
```

### 备选方案：绕过 HDMI 走光纤

主板上有 S/PDIF 输出（PipeWire 里是 `Ryzen HD Audio Controller 数字立体声 (IEC958)`）。
光纤是电气隔离的，能一并解决共地环路问题：

```bash
wpctl set-default 34    # 34 = IEC958 sink 的 id，用 wpctl status 查
```

电视需有 S/PDIF 输入口且切到对应输入源。

### 备选方案：强制游戏输出立体声

游戏请求 12 声道而设备只有 2 声道是触发条件之一。UE5 游戏在「设置 → 音频」里把输出声道
数改为立体声，可省掉下混这一步。也可以装 GE-Proton 10-27+ 用 `WINEALSA_CHANNELS=2`。

### Proton 游戏启动无窗口卡死(mountmgr 死循环),Proton 更新后爆发

**现象**(2026-12-05):FINAL FANTASY RESONANCE 等多个 Proton 游戏点开始后永远不出窗口,
Steam 显示运行中,手动停止才能退。不崩溃、不弹错,UE 引擎日志也不写。这些游戏在
Proton Experimental 升级到 `experimental-11.0-20261203b`(2026-12-03 自动更新)之前都正常。

**根因**,三层叠加缺一不可:

1. **新 Proton 的 mountmgr 有 bug**:wine 的挂载管理服务(`winedevice.exe` 里的
   `mountmgr.so`)在 `add_drive()` 里扫描 prefix 的 `dosdevices/`,对 stat 返回
   ENOENT 的条目**死循环重试**,而这个线程正好是 unix 调用分发线程——它卡死,
   所有进程等服务响应的全部饿死。
2. **prefix 里有垃圾**:U 盘/移动硬盘热插拔时 mountmgr 会在 `dosdevices/` 留下
   空目标的符号链接(`d::` `e::` `f::`…,`readlink` 返回空串)。旧版 Proton 容忍它们,
   所以升级前没事。
3. **prefix 在 NTFS 上**:`::` 这种名字被 ntfs3 的 ADS(备用数据流)语法解析,
   这类条目 lookup 恒 ENOENT——正好喂给上面的死循环。同样的残留放 ext4 上无害
   (空目标链接 stat 解析到目录本身,能成功)。

**定位**:按上面「排查游戏启动问题」的命令链走,最终在 gdb 里看到
`add_drive () from mountmgr.so` + `fstatat64`,寄存器 `$rsi` 指向
`dosdevices/x::`。中途排查过 ntsync(新版 Proton 默认启用内核同步驱动,
`PROTON_NO_NTSYNC=1` 可关),关掉后空转依旧,排除。

**解决**:把 prefix 搬到 Linux 文件系统,NTFS 原位留符号链接,Steam 无感知:

```bash
appid=3259780    # 换成实际 appid
DEST=~/.local/share/Steam/compatdata-kioxia
mkdir -p "$DEST/$appid"
# 幽灵条目报 stat 错误是预期内的(它们本来就是要丢的垃圾),忽略
cp -a "/mnt/kioxia/SteamLibrary/steamapps/compatdata/$appid/." "$DEST/$appid/"
cd /mnt/kioxia/SteamLibrary/steamapps/compatdata
mv "$appid" "$appid.ntfs-broken" && ln -s "$DEST/$appid" "$appid"
```

- 同一个库里的其他游戏 prefix 要一起检查:`ls .../compatdata/*/pfx/dosdevices |
  grep ::` 有输出的都是同样中招,一并搬。
- 搬之前确认没有游戏在用这个 prefix;**不要动 `pfx/drive_c/users/steamuser`**,
  存档和配置在里面。
- 验证:启动后 `ps -L -p <winedevice pid>` 里不再有 ~100% CPU 的线程,
  游戏能写出 `Saved/Logs/`;`GameThread` 线程吃 CPU 说明引擎真的在跑。
- 遗留:NTFS 上的 `<appid>.ntfs-broken` 是完整备份,确认游戏正常后删掉腾空间。
- 附带收益:wine 前缀是小文件密集 I/O,ext4 上比 ntfs3 快。
- 可以去 [ValveSoftware/Proton](https://github.com/ValveSoftware/Proton/issues) 报:
  mountmgr `add_drive()` 扫描循环不处理 ENOENT。
- 幽灵条目在 ntfs3 下**删不掉**:`rm`、`find -delete` 都报 ENOENT,`test -L` 也返回
  false(内核对 ADS 解析失败的路径返回 ENOENT),识别只能靠 `find -type l`。
  所以「清理垃圾链接」这条路在 NTFS 上走不通,只能搬走。

## 注意

- `winealsa` 直接绑定 ALSA 设备，不走 PipeWire 的采样率转换。Flatpak 沙箱里有 `/dev/snd`，
  且 `/usr/share/alsa/alsa.conf.d/50-pipewire.conf` 提供了 ALSA→PipeWire 桥接，所以能正常出声。
- 排查「只有游戏有声音问题」时，先确认问题是否只出现在 Proton 游戏。视频/音乐正常，
  基本可以锁定在 `winepulse.drv` 这一层，不用再查 HDMI 线、接地、显卡啸叫。
- 数字音频干净（无削波、无跳变、无高频底噪）但仍有滋滋声，说明噪音在模拟环节或耳机/音箱侧，
  不在 PC 内部生成的数字信号里。
- `docs/` 里不要出现本机路径与私有地址；上文的路径都用 `~` 或占位符。
