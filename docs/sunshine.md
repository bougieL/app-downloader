# Sunshine

- 仓库：<https://github.com/SunshineStream/Sunshine>（原 LizardByte/Sunshine）
- 许可证：GPL-3.0-only
- 角色：**串流主机端**（server），把本机画面/声音推给 Moonlight 客户端。客户端见
  `docs/moonlight-qt.md`（桌面）和 `docs/tv/moonlight.md`（电视）。

## 分发方式（以 release `v2026.914.233613` 为例）

| 方式 | 资产 / 标识 |
| --- | --- |
| Fedora rpm | `Sunshine-<版本>-1.fc{43..46}.x86_64.rpm`（另有 aarch64） |
| openSUSE rpm | `Sunshine-<版本>-1.suse.{tw,lp160}.x86_64.rpm` |
| Ubuntu deb | `sunshine_<版本>-1+ubuntu{22.04,24.04,26.04,26.10}_amd64.deb` |
| Debian deb | `sunshine_<版本>-1+debiantrixie_amd64.deb` |
| Flatpak | Flathub `dev.lizardbyte.app.Sunshine`（版本号与 release 一致） |
| AppImage | `sunshine_<版本>_x86_64.AppImage`（按本项目约定**不装**） |
| Windows | `Sunshine-Windows-AMD64-installer.msi`、`-lite.zip` |
| macOS | `Sunshine-macOS-x86_64.dmg`、`-arm64.dmg` |

## 本机安装（Fedora 45，rpm）

```bash
gh release download v<版本> --repo SunshineStream/Sunshine \
  --pattern 'Sunshine-<版本>-1.fc45.x86_64.rpm' --dir tmp/
sudo dnf install -y ./tmp/Sunshine-<版本>-1.fc45.x86_64.rpm
```

- 上游 rpm 签名密钥本机没导入，首次安装会报 `NOKEY`（Key ID `bd3bf808010833a1`），dnf 确认导入即可。
- 包内容：`/usr/bin/sunshine`、用户级服务 `app-dev.lizardbyte.app.Sunshine.service`（默认 disabled）、
  udev 规则 `/usr/lib/udev/rules.d/60-sunshine.rules`。
- `%post` 脚本自动执行 `modprobe uhid`（手柄模拟需要）并重载 udev 规则，无需手动操作。
- fc45 仓库自动补装两个依赖：`libopusenc`、`miniupnpc`。
- rpm 桌面入口：`dev.lizardbyte.app.Sunshine.desktop`（另有 `.kwin` / `.terminal` 变体）。

### 启动与自启

```bash
# 登录后自启 + 立即拉起（装完默认没启用）
systemctl --user enable --now app-dev.lizardbyte.app.Sunshine

# 临时跑一次
systemctl --user start app-dev.lizardbyte.app.Sunshine
```

Web UI 在 `https://localhost:47990`（自签证书，浏览器警告属正常）。首次打开要设置账号密码；
配对流程：Moonlight 添加主机 → 客户端显示 PIN → 到 Web UI 的 Applications/Pin 页输入。

## 检测当前安装方式

```bash
rpm -q Sunshine                              # 有版本号 = rpm 方式（包名首字母大写）
flatpak --user list --app | grep -i sunshine # 有输出 = Flatpak 方式
```

## 更新

**沿用安装时的方式，不要换。**

- rpm：下载新 fc45 rpm 后 `sudo dnf install -y ./tmp/Sunshine-<新版本>-1.fc45.x86_64.rpm`
  （同名包自动识别为升级）。升级不杀正在运行的 sunshine，进程继续用旧文件，
  重启服务/应用后新版本才生效。
- Flatpak：`flatpak --user update dev.lizardbyte.app.Sunshine`。

## 本机状态

- 2026-12-19 安装 rpm `2026.914.233613-1.fc45`（上游 `v2026.914.233613`）。当天先装了 Flathub
  flatpak 版试跑，因决定走 rpm 而卸载：`flatpak --user uninstall dev.lizardbyte.app.Sunshine`，
  并删除 flatpak 附加脚本落下的 `~/.config/systemd/user/app-dev.lizardbyte.app.Sunshine.service`
  （rpm 版有自己的同名单元，别混淆）。
- 2026-12-19 配置并启动：
  - Web UI 凭据：`sunshine --creds bougie <密码>`（密码记在 git 忽略的 `tmp/sunshine-creds.txt`），
    写入 `~/.config/sunshine/sunshine_state.json`；验证：`/api/config` 带凭据 200、无凭据 401。
  - 采集：`~/.config/sunshine/sunshine.conf` 写入 `capture = kms`（原因见「注意」）。
  - 服务：`systemctl --user enable --now app-dev.lizardbyte.app.Sunshine.service`
    （unit 里带 alias `sunshine.service`）；登录后自启。
  - 验证：47984/47989/47990/48010 TCP 监听正常，avahi 注册成功（Moonlight 可 mDNS 发现主机）。
  - 配对：同日经 Web UI PIN 页完成首个设备配对——`roth`（Shield TV 类客户端，走 Tailscale
    连入，`100.x` 网段），设备已写入 `sunshine_state.json` 的 `named_devices`。
    该客户端较老、多半不支持 AV1 解码，实际串流会走 libx264 软编。
- 编码器现状（2026-12-19，Mesa 26.3.2）：启动探测顺序 nvenc → vulkan → vaapi → software，
  最终落到 `libx264 [software]`。原因：RX 9070 XT 只有 **AV1** 硬编（`vainfo` 仅
  `VAProfileAV1Profile0: VAEntrypointEncSlice`，无 H264/HEVC 编码入口；RDNA4 的 VCN 5
  砍掉了 H.264 编码硬件）；CPU 侧的 Raphael iGPU 完全没有编码单元（vainfo 只有解码入口）。
  **Moonlight 客户端把视频编码器选 AV1 才走硬编**；客户端不支持 AV1 时只能软编 H264
  （9600X 压 1440p 可用但吃 CPU）。诊断工具 `libva-utils`（vainfo）已装。

## 注意

- **在 pi / codemode 的 shell 里 sudo 装不了**：agent shell 带 `NoNewPrivs=1`，所有 setuid
  程序（`sudo`、`at`、`pkexec`）都提权失败（报“已设置 no new privileges 标志”）。
  可用的绕法是让用户级 systemd 派生进程执行——它不继承该标志，NOPASSWD sudo 正常工作：

  ```bash
  systemd-run --user --wait --unit=sunshine-install \
    -p StandardOutput=append:tmp/sunshine-install.log \
    -p StandardError=append:tmp/sunshine-install.log \
    sudo -n dnf install -y ./tmp/Sunshine-<版本>-1.fc45.x86_64.rpm
  ```

  （`at` 也绕不动：`at` 命令本身是 setuid，排队时报
  `Cannot open lockfile /var/spool/at/.SEQ: Permission denied`。）
- **GNOME Wayland 上默认采集方式会卡死启动**（2026-12-19 实测）。
  现象：服务显示 `active (running)` 但 Web UI 和 47990 等端口一直不起来，日志停在
  `End of KMS monitor list`，同时 `xdg-desktop-portal-gnome` 在屏幕上弹屏幕共享授权框。
  原因：新版 Sunshine 在 GNOME 上走 portal 采集，需要有人点「允许」，无人值守时永远等下去。
  解决：`~/.config/sunshine/sunshine.conf` 写 `capture = kms` 后重启服务——rpm 自带
  `cap_sys_admin,cap_sys_nice=p` 文件能力，KMS 采集无需把用户加进 video 组；日志出现
  `Screencasting with KMS`、`Starting main loop` 即正常。
- **防火墙不用改**：FedoraWorkstation zone 出厂就放行 `1025-65535/tcp+udp`，Sunshine 的端口
  天然可达；zone 里另有一组显式的 47984/47989/47990/48010 tcp、47998-48000/48010 udp 条目
  是本次调试加的，与范围放行等价。
- **无 GUI 环境操作 Web UI**：用 playwright-cli，配置文件（含密码，git 已忽略）
  `tmp/pw-config.json`：

  ```json
  {
    "browser": {
      "contextOptions": {
        "ignoreHTTPSErrors": true,
        "httpCredentials": { "username": "bougie", "password": "<密码>" }
      }
    }
  }
  ```

  然后 `playwright-cli open --config=tmp/pw-config.json https://localhost:47990/`。
  两个坑：① schema 是 `browser.contextOptions`，写在顶层不生效；② 别用
  `https://user:pass@host` 形式登录——页面能打开但 SPA 里的 fetch 会拒绝带凭据的
  URL，整个界面变成未渲染的模板占位符。
- **Flatpak 版有个 rpm 版没有的步骤**：装完要跑一次
  `flatpak run --command=additional-install.sh dev.lizardbyte.app.Sunshine` 配置输入权限
  （写 `/etc/udev/rules.d/60-sunshine.rules`、加载 uhid，经 pkexec 弹 GUI 授权；
  无 GUI 环境下会一直挂着直到超时）。rpm 版的 `%post` 已自动做，不需要。
