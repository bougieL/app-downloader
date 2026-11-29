# waydroid（Android 17 容器）

Waydroid 是 Linux 上的 Android 容器（LXC + binderfs），比传统虚拟机快，带 GPU 硬件加速，
安卓应用直接以 Wayland 窗口出现在 GNOME 桌面上。本机跑的是 **Android 17**
（社区构建 lineage-24.0），多窗口模式。

GNOME Boxes 本身没有安卓模板，跑安卓要么自己导入 Android-x86 镜像（无 GPU 加速，很卡），
要么 Android Studio 模拟器（要装整个 Studio）。日常跑安卓应用，waydroid 是体验最好的路线。

## 现状

| 部件 | 来源 | 说明 |
| --- | --- | --- |
| `waydroid` / `waydroid-selinux` 1.6.3 | Fedora 45 官方源（rpm） | 宿主程序 + 基础 SELinux 策略 |
| system / vendor 镜像 lineage-20.0-20261022 | 官方 OTA（`ota.waydro.id`） | Android 13 / SDK 33，VANILLA（无 GApps）。2026-11 从 ATV A17 换回，原因见坑 9 |
| SELinux 本地模块 `binder_spc` | 手工编译安装 | 补 A15+ 需要的 binder 规则；A13 不需要但留着无害 |
| `persist.waydroid.multi_windows=true` | waydroid prop | 每个安卓应用一个独立 Wayland 窗口 |
| `adb`（android-tools） | Fedora 官方源（rpm） | PATH 上是 `/usr/bin/adb`；A13 无坑 3，直接连 |
| ARM 转译层 `libndk_translation` | 社区预编译（supremegamers / Crossbreeder） | 装进 `/system` overlay，装 arm64-only 应用用，见「ARM 转译」一节 |

- 容器服务已开机自启：`systemctl is-enabled waydroid-container` → enabled。
- **会话不自启**：登录后要手动 `waydroid session start`，安卓窗口才会出来。
- GPU 硬件加速正常（AMD APU，OpenGL ES 3.2 / Mesa），waydroid 自动探测，无需配置。

## 官方镜像 vs 社区镜像

官方 OTA（`ota.waydro.id`，文件实际托管在 SourceForge）**最高只有 Android 13**
（lineage-20.0）。Android 14 及以上只有社区构建：

- 构建仓库：`https://github.com/WayDroid-ATV/waydroid-builds`（Release 直接下载，实测 ~2MB/s）
- OTA 通道（`waydroid init` / `waydroid upgrade` 用的 URL，GitHub Pages 托管）：
  - system：`https://waydroid-atv.github.io/ota/a17-qpr0/system/lineage/waydroid_x86_64/VANILLA.json`
  - vendor：`https://waydroid-atv.github.io/ota/a17-qpr0/vendor/waydroid_x86_64/MAINLINE.json`

VANILLA = 不带 Google Apps（无 Play 商店），装 APK 靠 `adb install` 或 FDroid。
社区构建不是 waydroid 官方出品，升级镜像前先看 Release notes 和 issue 区。

### 2026-11 换线记录：ATV A17 → 官方 A13

从 ATV A17 换回官方 A13 的原因：ATV A17 的多窗口有 hwcomposer 回归 bug
（坑 9，waydroid#2436）且无可用镜像组合。换线操作（会清空数据，先备份）：

```bash
waydroid session stop && sudo systemctl stop waydroid-container
# 备份 data 和 cfg（cfg 备份留着回 ATV 用）
sudo tar -C ~/.local/share/waydroid -cf waydroid-data-bak.tar data
sudo cp /var/lib/waydroid/waydroid.cfg ~/waydroid.cfg.atv-bak
# 清数据（坑 7 命令）
sudo rm -rf /var/lib/waydroid/rootfs /var/lib/waydroid/overlay \
            /var/lib/waydroid/overlay_rw /var/lib/waydroid/overlay_work \
            ~/.local/share/waydroid/data
# init 参数必须是 -c/-v 两个通道，-f 覆盖旧镜像
sudo waydroid init -c https://ota.waydro.id/system -v https://ota.waydro.id/vendor \
                   -r lineage -s VANILLA -f
sudo systemctl start waydroid-container
# 等 boot 后 session start，再 waydroid prop set persist.waydroid.multi_windows true
```

换线注意：

- 首次 boot 有 provision 阶段，结束后 launch 应用才有效；launch 报
  `E WayDroidService: <包名>` 就是包不存在。
- **应用包名变了**：A17（ATV）→ A13（官方）后，音乐 `org.lineageos.twelve`
  → `org.lineageos.eleven`，图库 `org.lineageos.glimpse` →
  `com.android.gallery3d`，预装列表整体不同，`waydroid app list` 现查。
- 坑 3（adbd 自停）是 A17 特有，A13 不存在；坑 2 的 SELinux 模块留着无害。
- ATV 备份：A17 镜像在 `/var/lib/waydroid/images/*.bak-20261017`，
  ATV 版 cfg 备份在 `~/waydroid.cfg.atv-bak`。回 ATV A17：恢复镜像和 cfg
  后重新 init -f + 清 data（等坑 9 修复后回去才有意义）。

## 检测当前安装方式

```bash
rpm -q waydroid waydroid-selinux android-tools          # 宿主程序层
waydroid status                                          # 容器/会话状态和 IP
sudo grep -E "system_ota|vendor_ota" /var/lib/waydroid/waydroid.cfg   # 镜像 OTA 通道
sudo semodule -l | grep binder_spc                       # SELinux 补丁模块
waydroid prop get persist.waydroid.multi_windows         # 多窗口开关
sudo waydroid shell -- getprop ro.dalvik.vm.native.bridge # ARM 转译层（见下节）
sudo ls /var/lib/waydroid/overlay/system/lib64/          # 转译层文件
```

## 安装（全新装，当前为官方 A13）

### 1. 装宿主程序

```bash
sudo dnf install -y waydroid waydroid-selinux android-tools
sudo systemctl enable --now waydroid-container
```

### 2. 初始化镜像（OTA 通道方式）

用 OTA 通道 init，配置里的时间戳和通道会写对，以后能直接 `waydroid upgrade`：

```bash
sudo waydroid init -f \
  -c https://waydroid-atv.github.io/ota/a17-qpr0/system \
  -v https://waydroid-atv.github.io/ota/a17-qpr0/vendor \
  -r lineage -s VANILLA
```

init 会自己下载镜像。嫌慢就先手动下载再 init（见下面「镜像手动下载」）。

### 3. 装 SELinux 补丁模块（A15+ 镜像必需）

不装的话 Android 卡在启动动画（见坑 2），命令直接照抄坑 2 那节。

### 4. 启动会话

```bash
waydroid session start        # 前台跑着也行，丢后台也行
waydroid status               # Session: RUNNING 即可
waydroid show-full-ui         # 全屏窗口；多窗口模式下不需要，直接点应用
```

首次启动后的修复：开启多窗口、恢复 adb（见坑 3）：

```bash
waydroid prop set persist.waydroid.multi_windows true
sudo waydroid shell setprop persist.adb.tradeinmode 0
sudo waydroid shell setprop ctl.start adbd
```

### 镜像手动下载（OTA 太慢时）

GitHub Release 直链（快）：

```bash
B=https://github.com/WayDroid-ATV/waydroid-builds/releases/download/20261017
curl -L -O "$B/lineage-24.0-20261017-VANILLA-waydroid_x86_64-system.zip"
curl -L -O "$B/lineage-24.0-20261017-MAINLINE-waydroid_x86_64-vendor.zip"
```

sha256 和 OTA json 里的记录比对（json 里也有 `datetime`，init/upgrade 靠它判断版本）：

```bash
curl -s https://waydroid-atv.github.io/ota/a17-qpr0/system/lineage/waydroid_x86_64/VANILLA.json | python3 -m json.tool
sha256sum lineage-24.0-*.zip
```

解压到镜像目录后走一遍 init：

```bash
sudo mkdir -p /var/lib/waydroid/images
sudo unzip -o lineage-24.0-20261017-VANILLA-waydroid_x86_64-system.zip -d /var/lib/waydroid/images
sudo unzip -o lineage-24.0-20261017-MAINLINE-waydroid_x86_64-vendor.zip -d /var/lib/waydroid/images
sudo chown root:root /var/lib/waydroid/images/*.img && sudo chmod 644 /var/lib/waydroid/images/*.img
sudo waydroid init -f -c https://waydroid-atv.github.io/ota/a17-qpr0/system \
  -v https://waydroid-atv.github.io/ota/a17-qpr0/vendor -r lineage -s VANILLA
```

init 检测到本地已有同版本镜像就不会重新下载，只补配置。

## 日常使用

```bash
waydroid status                        # 容器/会话状态、安卓 IP
waydroid session start / session stop  # 会话（渲染窗口的那个）
waydroid show-full-ui                  # 全屏安卓桌面
waydroid app list                      # 已装应用
waydroid app install foo.apk           # 装 APK
waydroid app launch <package>          # 启动应用（多窗口模式下开独立窗口）
                                        # 卡住不返回＝会话没在跑，见坑 8
waydroid prop get / prop set <key>     # 读写安卓属性（持久属性会落盘）

# 新开应用窗口的默认尺寸（竖屏比例示例；不设则跟随全屏比例）：
# waydroid prop set persist.waydroid.width 900
# waydroid prop set persist.waydroid.height 1600
# 对“新开”窗口生效；平时直接拖窗口边缘/角落缩放即可

# 把安卓应用归进 GNOME 启动器的一个文件夹（装新应用后重跑第二、三条同步）
gsettings set org.gnome.desktop.app-folders folder-children \
  "$(gsettings get org.gnome.desktop.app-folders folder-children | sed "s/]$/, 'Waydroid']/")"
gsettings set "org.gnome.desktop.app-folders.folder:/org/gnome/desktop.app-folders/folders/Waydroid/" name "安卓"
gsettings set "org.gnome.desktop.app-folders.folder:/org/gnome/desktop.app-folders/folders/Waydroid/" apps \
  "[$(cd ~/.local/share/applications && ls waydroid.*.desktop | sed "s/^/'/; s/$/'/" | paste -sd, -)]"
```

多窗口模式开着时，从安卓桌面点应用图标，每个应用一个独立 Wayland 窗口，和普通桌面应用混用。
不用 scrcpy：Fedora 45 仓库里没有 scrcpy 包，也不需要——Wayland 原生窗口已覆盖日常需求。

adb 连接（IP 从 `waydroid status` 的 `IP address` 行现取）：

```bash
adb connect <waydroid-ip>:5555
adb shell getprop ro.build.version.release    # 应输出 13（A13 镜像）
```

## ARM 转译（arm64 应用）

官方 x86_64 镜像只认 x86/x86_64 原生库（`ro.product.cpu.abilist=x86_64,x86`），
微信、KakaoTalk 这类**只发 arm64 原生库**的应用装不上（见坑 11）。
解决办法是给容器加 Google 的 `libndk_translation`（NDK translation）：ART 把 arm64
的 `.so` 通过 native bridge 转译成 x86_64 再加载。

组件取自社区预编译仓库（Crossbreeder 用的那份）：

- 仓库：<https://github.com/supremegamers/vendor_google_proprietary_ndk_translation-prebuilt>
- 分支 `chromeos_zork`（commit `68734c5255`）= **Android 13**（指纹 `zork:13`），
  和本机的 lineage-20 / A13 对应；仓库里另有 `11arm_12arm64`、`11arm_13arm64`
  两个分支对应更老的安卓版本。
- 下载：<https://github.com/supremegamers/vendor_google_proprietary_ndk_translation-prebuilt/archive/68734c52556d3d7a6db34c603dd9276915c29f2f.zip>
  （md5 `0b2207c490fcb400aa5c87fcf0d52d38`）

### 一、文件：装进 /system 的 overlay

waydroid 的 `mount_overlays = True` 时，`/var/lib/waydroid/overlay/system` 作为
`/system` 的 overlay 下层，容器里就能看到新增文件——**不用改镜像文件本身**。
解压后把 `prebuilts/` 整个目录拷进去（`prebuilts/bin` → `/system/bin`，
`prebuilts/lib` → `/system/lib`，`prebuilts/lib64` → `/system/lib64`，
`prebuilts/etc` → `/system/etc`）：

```bash
cd <解压目录>/vendor_google_proprietary_ndk_translation-prebuilt-*
sudo mkdir -p /var/lib/waydroid/overlay/system
sudo cp -a prebuilts/. /var/lib/waydroid/overlay/system/
sudo chown -R root:root /var/lib/waydroid/overlay/system
sudo find /var/lib/waydroid/overlay/system -type d -exec chmod 755 {} +
sudo find /var/lib/waydroid/overlay/system/bin -type f -exec chmod 755 {} +
sudo find /var/lib/waydroid/overlay/system/lib /var/lib/waydroid/overlay/system/lib64 \
     -type f -exec chmod 644 {} +
sudo find /var/lib/waydroid/overlay/system/etc -type f -exec chmod 644 {} +
```

容器里 SELinux 是关的（`getenforce` → `Disabled`），宿主上的文件标签不用管。

### 二、属性：写进 waydroid.cfg 的 [properties]

`ro.*` 属性必须在 zygote 起来之前设好。waydroid 启动容器时会把
`waydroid.cfg` 的 `[properties]` 合并进 `/var/lib/waydroid/waydroid_base.prop`，
容器 init 再导入 `/vendor/waydroid.prop`，时机早于 zygote，所以这样写有效：

```ini
[properties]
ro.product.cpu.abilist = x86_64,x86,arm64-v8a,armeabi-v7a,armeabi
ro.product.cpu.abilist32 = x86,armeabi-v7a,armeabi
ro.product.cpu.abilist64 = x86_64,arm64-v8a
ro.dalvik.vm.native.bridge = libndk_translation.so
ro.enable.native.bridge.exec = 1
ro.vendor.enable.native.bridge.exec = 1
ro.vendor.enable.native.bridge.exec64 = 1
ro.ndk_translation.version = 0.2.3
ro.dalvik.vm.isa.arm = x86
ro.dalvik.vm.isa.arm64 = x86_64
```

**改完 cfg 还要重新生成 `waydroid_base.prop`**——它平时不会重生成（只有
`waydroid init` / `waydroid upgrade` 会），不补这一步新属性不生效：

```bash
sudo python3 - <<'EOF'
props = {
 "ro.product.cpu.abilist": "x86_64,x86,arm64-v8a,armeabi-v7a,armeabi",
 "ro.product.cpu.abilist32": "x86,armeabi-v7a,armeabi",
 "ro.product.cpu.abilist64": "x86_64,arm64-v8a",
 "ro.dalvik.vm.native.bridge": "libndk_translation.so",
 "ro.enable.native.bridge.exec": "1",
 "ro.vendor.enable.native.bridge.exec": "1",
 "ro.vendor.enable.native.bridge.exec64": "1",
 "ro.ndk_translation.version": "0.2.3",
 "ro.dalvik.vm.isa.arm": "x86",
 "ro.dalvik.vm.isa.arm64": "x86_64",
}
path = "/var/lib/waydroid/waydroid_base.prop"
lines = [l.strip() for l in open(path) if l.strip()]
for k, v in props.items():
    lines = [l for l in lines if not l.startswith(k + "=")]
    lines.append(f"{k}={v}")
open(path, "w").write("\n".join(lines) + "\n")
EOF
```

`waydroid.cfg` 保持 644（坑 1）。

### 三、冷启动容器

属性和文件都只在上电时读，改完要冷启动：

```bash
waydroid session stop
sudo systemctl stop waydroid-container
sudo systemctl start waydroid-container
waydroid session start
```

### 四、验证

```bash
sudo waydroid shell -- getprop ro.dalvik.vm.native.bridge   # libndk_translation.so
sudo waydroid shell -- getprop ro.product.cpu.abilist       # 里有 arm64-v8a
sudo waydroid shell -- ls /proc/sys/fs/binfmt_misc/          # arm64_dyn arm64_exe arm_dyn arm_exe
```

`binfmt_misc` 那四个条目由 overlay 带进去的 `/system/etc/init/ndk_translation.rc`
在 `early-init` 注册，少了它们 arm 可执行文件不会被交给转译器。

#### 11. arm64-only 应用装不上：INSTALL_FAILED_NO_MATCHING_ABIS

- **现象**：`pm install` / `adb install` 微信这类 APK 报
  `Failure [INSTALL_FAILED_NO_MATCHING_ABIS]`；强行装上则一启动就
  `UnsatisfiedLinkError` 或闪退。
- **原因**：官方 APK 只带 `lib/arm64-v8a`（微信、企微这类还用了 Flutter），
  而 x86_64 镜像的 `ro.product.cpu.abilist` 只有 `x86_64,x86`，
  PackageManager 找不到能用的 ABI，直接拒装。
- **解决**：装 ARM 转译层（见上面「ARM 转译」一节）。装完
  `ro.product.cpu.abilist` 里含 `arm64-v8a`，PackageManager 就会选中 arm64 库，
  由 ART 的 native bridge 转译执行。验证：

```bash
sudo waydroid shell -- dumpsys package <包名> | grep primaryCpuAbi
# primaryCpuAbi=arm64-v8a
```

## 更新

转译层是「文件 + 属性」，跟镜像版本无关：

- `waydroid upgrade` 升级镜像后 overlay 里的文件还在，但 `waydroid_base.prop`
  会被重写 → 按上面第二步把属性重新补一遍。
- 换安卓大版本（A13 → A17）时，Android 13 那份预编译包**不能直接用**，
  要另找对应版本的 `ndk_translation` 预编译（Crossbreeder 仓库按安卓版本分支，
  本仓库目前只到 Android 13）。

## 坑记录

### 1. waydroid.cfg 权限 600，会话起不来

- **现象**：`waydroid session start` 后日志报 `KeyError: 'binder'`，会话反复退出。
- **原因**：手工写 `/var/lib/waydroid/waydroid.cfg` 时顺手 `chmod 600` 了。配置要被**用户态**
  的会话进程读取（不是只有 root 容器进程），600 导致它读不到，binder 协议等配置全空。
- **解决**：

```bash
sudo chmod 644 /var/lib/waydroid/waydroid.cfg
waydroid session stop && waydroid session start
```

### 2. SELinux 策略缺 A15+ 规则，Android 卡启动动画

- **现象**：A15/A16/A17 镜像 `session start` 后永远卡启动动画，`sys.boot_completed` 永远不出；
  宿主 audit 里有 `container_runtime_t` ↔ `spc_t` 的 binder `avc: denied`。
  （WayDroid-ATV issue #52 记录的正是这个。）A13 及以下不受影响。
- **原因**：Fedora 打包的 `waydroid-selinux` 1.6.3 策略里，waydroid 容器域 `spc_t` 没有
  A15+ 框架需要的 binder 互访规则，安卓 init/zygote 起不来，进入死循环。
- **解决**：编译一个本地策略模块装上（一次性操作，包升级不影响它）：

```bash
sudo dnf install -y setools-console policycoreutils-python-utils

cat > /tmp/binder_spc.te <<'EOF'
module binder_spc 1.0;

require {
    type spc_t;
    type container_runtime_t;
    class binder { call transfer };
}

allow spc_t container_runtime_t:binder { call transfer };
allow container_runtime_t spc_t:binder { call transfer };
EOF

checkmodule -M -m -o /tmp/binder_spc.mod /tmp/binder_spc.te
semodule_package -o /tmp/binder_spc.pp -m /tmp/binder_spc.mod
sudo semodule -i /tmp/binder_spc.pp

# 验证两条规则都在
sesearch -A -s spc_t -t container_runtime_t -c binder
sesearch -A -s container_runtime_t -t spc_t -c binder
```

装完 `waydroid session stop` 再 `session start` 重新引导。装好后镜像启动即正常，
`sudo ausearch -m avc -ts boot` 不应再有 binder denied（dmesg 里 Android 自己 sepolicy
上下文的 `left unmapped` 是正常现象，不是拒绝）。

### 3. A17 adbd 自停：adb 报 `error: closed`，重启后连不上

- **现象**：`adb connect` 成功，但任何请求（shell/push）立刻 `error: closed`；容器整个
  重启后 adb 直接连不上（connection refused，`init.svc.adbd` = stopped）。
- **原因**（都在容器内核实过）：
  - A17 的 adbd 在 `/apex/com.android.adbd/etc/init.rc` 里默认 `disabled`，且带 trade-in
    mode 参数（`--tim_seclabel=u:r:adbd_tradeinmode:s0`）——这是 A17 给以旧换新回收流程做的机制。
  - `/system/etc/init/tradeinmode.rc`：`on property:persist.adb.tradeinmode=-1 &&
    property:ro.debuggable=0 → stop adbd`。trade-in 激活失败时 adbd 会把属性置成 `-1`。
  - 而 waydroid 每次生成 `/var/lib/waydroid/waydroid_base.prop` 时都强制追加
    `ro.debuggable=0`、`ro.adb.secure=1`（上游代码注释 "Added for security reasons"），
    所以 userdebug 镜像也按 user 处理，adbd 一失败就被停死。
  - `/system/etc/init/hw/init.usb.configfs.rc` 里还有「adbd 已停 → 再 stop adbd」的规则，
    自锁，重启容器也不会自己恢复。
- **解决**（每次容器重启后 adb 连不上就跑一遍，已验证有效）：

```bash
sudo waydroid shell setprop persist.adb.tradeinmode 0
sudo waydroid shell setprop ctl.start adbd
```

`persist.adb.tradeinmode=0` 已写入持久属性（宿主
`~/.local/share/waydroid/data/property/persistent_properties`），重启后仍是 0，
但 adbd 被 rc 规则停掉后不会自启，所以重启后要手动 `ctl.start` 一次。
这是 A17 trade-in 机制和 waydroid 安全属性的组合问题，尚未跟进上游是否有修复。

注意 `waydroid shell` 的传参坑：argparse 会吃掉 `-c` / `-A` 这类参数
（`waydroid shell sh -c '...'` 报 `unrecognized arguments`）。要么像上面那样拆成
不带 `-` 的单命令，要么加 `--`：

```bash
sudo waydroid shell -- sh -c 'setprop persist.adb.tradeinmode 0; setprop ctl.start adbd'
```

连上后如果显示 `unauthorized`，见坑 4。

### 4. adb 显示 unauthorized

- **现象**：`adb devices` 里设备状态是 `unauthorized`。
- **原因**：adbd 重启后 `/data/misc/adb/adb_keys` 里的授权公钥被清（或首次连接还没授权过）。
- **解决**：把宿主的 adb 公钥注入容器：

```bash
adb keygen ~/.android/adbkey        # 没有 ~/.android/adbkey.pub 时先执行
KEY=$(cat ~/.android/adbkey.pub)
sudo waydroid shell -- sh -c "mkdir -p /data/misc/adb; echo '$KEY' > /data/misc/adb/adb_keys; chown system:shell /data/misc/adb/adb_keys; chmod 600 /data/misc/adb/adb_keys"
adb kill-server && adb start-server
adb connect <waydroid-ip>:5555
```

公钥在宿主 data 分区上持久保存，之后 adbd 重启也不用再注入。

**注意**：adbd 只在启动时读一次 `/data/misc/adb/adb_keys`。注入公钥后必须让它
重启，否则它照样弹「允许 USB 调试吗」授权框，adb 一直 `unauthorized`：

```bash
sudo waydroid shell -- stop adbd
sudo waydroid shell -- start adbd
```

或者干脆重启容器（`waydroid session stop` + 重启 `waydroid-container` + `session start`）。
重启后 `adb devices` 应显示 `device` 而不是 `unauthorized`。

### 5. 镜像下载慢（SourceForge）

- **现象**：官方 OTA 的镜像直链背后是 SourceForge，国内单线程实测 ~500KB/s，
  1GB 的 system 镜像要等几十分钟。
- **原因**：SourceForge 自动分配的镜像节点到国内带宽差。
- **解决**：优先走 GitHub Release（WayDroid-ATV 构建，~2MB/s，见「镜像手动下载」）。
  确实要走 SourceForge 时，用分段多镜像下载：把文件按 `curl -r start-end` 切成若干片，
  每片落到不同 `*.dl.sourceforge.net` 镜像（jaist / nchc / netcologne / phoenixnap 等），
  并行下完 `cat` 合并，断点在分片文件级别（下过的分片跳过）。

### 6. Fedora 45 没有 waydroid 图形界面包

- **现象**：`dnf install waydroid` 装完找不到任何 GUI 入口；`dnf install scrcpy` 报
  `No match for argument: scrcpy`。
- **原因**：上游曾有个 Electron 的 waydroid-ui，仓库已 404，Fedora 没打包任何 UI 组件。
- **解决**：不需要额外装。GNOME Wayland 会话下，waydroid 会话本身把画面渲染成原生
  Wayland 窗口：`waydroid show-full-ui` 出全屏桌面；设了
  `persist.waydroid.multi_windows=true`（`waydroid prop set`，持久化到宿主 data 目录）
  后每个应用是独立窗口。X11 会话没有这套渲染，waydroid 只支持 Wayland 会话。

### 7. 换安卓大版本（如 A13 → A17）

- **现象**：直接 `init -f` 换大版本镜像后可能启动异常或应用数据错乱。
- **原因**：用户数据分区（宿主 `~/.local/share/waydroid/data`）是按旧版本格式化的，
  跨大版本不兼容。
- **解决**：换大版本时把用户数据一起清掉（**所有安卓应用和数据会丢**）：

```bash
waydroid session stop
sudo systemctl stop waydroid-container
sudo waydroid init -f -c <新 system_ota URL> -v <新 vendor_ota URL> -r lineage -s VANILLA
rm -rf ~/.local/share/waydroid
sudo rm -rf /var/lib/waydroid/rootfs /var/lib/waydroid/overlay \
            /var/lib/waydroid/overlay_rw /var/lib/waydroid/overlay_work
sudo systemctl start waydroid-container
waydroid session start
```

小版本升级（同大版本）不用清数据，直接走「更新」。

### 8. 会话进程没了：多窗口开着应用也不弹窗，app launch 卡住不返回

- **现象**：`persist.waydroid.multi_windows=true` 已生效（`waydroid prop get` 可确认），
  但启动应用后不开独立窗口；`waydroid status` 仍显示 `Session: RUNNING`；
  `waydroid app launch <pkg>` 卡住几十分钟不返回，kill 后重试依旧。
- **原因**：宿主侧的会话进程（`waydroid session start` 起的那个）实际已经不在了——
  窗口由会话进程桥接创建，没有它应用就落不了窗口。`waydroid status` 读的是残留
  状态文件，会误报 RUNNING；`app launch` 则因会话不通而挂死。容器重启后只起了
  `container start`、会话进程没跟上（或异常退出）都会触发。
- **解决**：先确认会话进程是否存在，再重启会话：

```bash
pgrep -af "waydroid session"    # 只应有 session start 一条进程，没有就是挂了
waydroid session stop
waydroid session start
```

重启会话后 `app launch` 秒回、窗口正常弹。注意别拿 `waydroid status` 判断会话
死活，以 `pgrep` 结果为准。

### 9. 开多窗口后不生效：属性要容器启动前就绪，光重启会话没用

（A17/A13 官方镜像通用：`multi_windows` 这类属性只在容器启动时读取，
运行中 `prop set` 后必须冷启动容器，见下方解决。）

- **现象**：`persist.waydroid.multi_windows=true`（`waydroid prop get` 可确认），
  但点宿主桌面图标应用不开独立窗口；`session start/stop` 来回重启无效。
- **原因**：这个属性触发挂载 `/system/etc/hidden_xml/pc.xml`（声明
  `android.hardware.type.pc` 和 freeform feature），但 A17 镜像还有**第二个开关**
  `persist.waydroid.task_streams`：框架把每个 task 的画面流导出给 hwcomposer、
  hwcomposer 才为每个应用建独立宿主窗口（`waydroid.task_streams_active` 计数）。
  它默认不开，光开 `multi_windows` 流永远是 0，窗口就建不出来。这类属性
  （含 pc.xml 的 PackageManager 解析）都只在容器启动时读取。
  **只重启宿主 session 没用**——拆窗在容器里，不在会话进程。
- **解决**：两个属性都设置后冷启动容器：

```bash
waydroid prop set persist.waydroid.multi_windows true
waydroid prop set persist.waydroid.task_streams true
waydroid session stop
sudo systemctl stop waydroid-container
sudo systemctl start waydroid-container
# 等待 boot 完成（约 1 分钟）
sudo waydroid shell -- getprop sys.boot_completed   # 输出 1 即完成
waydroid session start
```

- **验证**：

```bash
waydroid prop get persist.waydroid.task_streams       # true
sudo waydroid shell -- getprop waydroid.task_streams_active   # 有应用窗口时应 ≥ 1，
                                                              # 0 就是流没建立
sudo waydroid shell -- cat /system/etc/permissions/pc.xml     # 有内容即挂上
sudo waydroid shell -- pm list features | grep freeform       # 有 freeform feature
```

注意：Android 侧 `dumpsys window` 里窗口仍是 `fullscreen` 模式属正常现象，
Waydroid 的多窗口是 hwcomposer 按应用任务流拆宿主 Wayland 窗口，不改 Android
的 windowingMode。

**vendor 镜像 bug（waydroid#2436）**：20260926/0927/1017 的 vendor hwcomposer
在多窗口下窗口闪现即被拆（logcat 反复 `create_android_wl_buffer called without
android_wlegl`，GNOME 侧 `Buggy client ... working around`，应用秒退），issue
验证vendor 回退到 20260428 可解决；该版本已不在 ATV 下载区，现存最早是
**20260825**（SourceForge，早于回归），实测有效。回退操作（system 保持不动）：

```bash
# 下载并解压（https://sourceforge.net/projects/waydroid-atv/files/images/vendor/waydroid_x86_64/）
waydroid session stop && sudo systemctl stop waydroid-container
sudo cp /var/lib/waydroid/images/vendor.img /var/lib/waydroid/images/vendor.img.bak-20261017
sudo cp <解压出的>/vendor.img /var/lib/waydroid/images/vendor.img
sudo systemctl start waydroid-container
# 等 boot 后 waydroid session start
```

回滚：用备份的 `.bak-20261017` 覆盖回去即可。task_streams 属性在老 hwcomposer
下无效果也无副作用，留着；等 #2436 修复的新 vendor 发布后覆盖回去继续用流机制。

**ATV A17 线版本兼容结论（实测）**：ATV 的 vendor 存档里 0926 与 0927 是同一
构建（datetime 相同），都带回归；20260825 及更早的老 hwcomposer 是老架构
（注册 `IWaydroidWindow@1.0`、无 task_streams），但现存所有 system（最早
20260926）的 framework 只找 `window@1.1/1.2/1.3`，老 vendor 拿不到 HAL，
多窗口同样死——logcat 特征：`Cannot find entry vendor.waydroid.window@1.x`
刷屏。即 ATV A17 现存所有 system+vendor 组合多窗口都不可用，只能等 #2436
修复后 OTA 升 vendor（配置按上文设好即可，届时 task_streams_active 应 >0）。
官方 OTA（ota.waydro.id）只有 A13（lineage-20），issue 里的 20260428 是官方
A13 vendor，与 ATV A17 无关，别混搭。回退镜像时 `waydroid_base.prop` 会被
重写，坑 3 的 adbd 问题照旧，容器重启后按坑 3 恢复。

### 10. A13 预装应用不在 GNOME 启动器显示（NoDisplay=true）

- **现象**：换官方 A13 后，`waydroid app list` 里的应用都在，但 GNOME 应用
  网格里一个 waydroid 图标都没有。
- **原因**：waydroid 的设计——`tools/services/user_manager.py` 里硬编码了
  一份 `system_apps` 名单，预装应用命中就写入 `NoDisplay=true` 隐藏，
  只让用户自装 APK 的图标显示出来。ATV A17 的预装（twelve/glimpse/audiofx）
  不在那份名单里所以能看到，官方 A13 预装恰好全部命中。
- **解决**：把 NoDisplay 改为 false 即可，且**持久**——代码只在字段无值时
  写入 true，已有 false 不会被改回：

```bash
sed -i 's/^NoDisplay=true/NoDisplay=false/' ~/.local/share/applications/waydroid.*.desktop
```

以后自装的应用（`waydroid app install` / adb install）天生不在名单里，
图标自动显示，不需要处理。

## 更新

**沿用检测出来的方式，不要换。**

宿主程序（dnf）：

```bash
sudo dnf upgrade waydroid waydroid-selinux
```

镜像（OTA 通道，cfg 里的 `system_ota` / `vendor_ota` 指向 WayDroid-ATV）：

```bash
waydroid session stop
sudo waydroid upgrade
waydroid session start
```

upgrade 只在同大版本内推进（A17 的 QPR 之类）。注意两点：

- upgrade 会重写 `waydroid_base.prop`（`ro.debuggable=0` 等安全属性回来），
  坑 3 的 adbd 问题照旧，重启后按坑 3 恢复。
- `binder_spc` SELinux 模块不受包/镜像升级影响，装一次管所有版本；
  若升级后 `ausearch -m avc -ts boot` 冒出新规则缺失，按坑 2 的格式补 `.te` 重装。
- upgrade 会重写 `waydroid_base.prop`，ARM 转译层的属性也会被抹掉，
  按「ARM 转译」一节第二步重新补一遍并冷启动容器。

## 注意

- VANILLA 镜像无 Google Play / GApps，装应用走 `adb install`、FDroid 或直接拷 APK。
- 只发 arm64 原生库的应用（微信、KakaoTalk 等）必须先装 ARM 转译层，
  否则装不上或装上就崩（坑 11）。
- WayDroid-ATV 是社区构建，非 waydroid 官方；对镜像来源有顾虑就用官方 A13 通道
  （`https://ota.waydro.id` 的 lineage VANILLA），装法相同，且不踩坑 2 / 坑 3。
- `/var/lib/waydroid/waydroid.cfg` 保持 644（坑 1）。
- 文档和提交里不要写死 waydroid 的内网 IP——它每次启动可能变，统一用
  `waydroid status` 现取。
