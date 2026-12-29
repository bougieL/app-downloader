# Winc

Rust + CPUI（自研 UI 工具包）构建的桌面编辑器，启动约 0.1 秒，大文件下保持轻量，键盘与滚动响应流畅。

- 仓库：https://github.com/DEEIX-AI/Winc
- License：见 release 内 NOTICE

## 发行方式

走 GitHub Release，资产命名 `Winc-<版本>-<平台>-<架构>.<格式>`：

- Linux：`.rpm` / `.deb` / `.AppImage`（还有 Arch 的 `.pkg.tar.zst`）——本机 Fedora 用 `.rpm`
- macOS：`.dmg`
- Windows：`.msi` / `.exe` / portable `.zip`
- 附加：`winc-server-<版本>-<平台>`（各平台 server 二进制）、`SHA256SUMS`（校验用）、`appcast-*.xml`（自动更新用）

## 安装（Linux rpm）

```bash
gh release download <tag> --repo DEEIX-AI/Winc --pattern 'Winc-<版本>-linux-x64.rpm' --pattern 'SHA256SUMS' --dir tmp/winc --clobber
sha256sum -c <(grep 'linux-x64.rpm' tmp/winc/SHA256SUMS)
sudo dnf install ./tmp/winc/Winc-<版本>-linux-x64.rpm
```

装到 `/usr/bin/winc`，桌面入口与图标由 rpm 自带。

## 更新

下载新版本 rpm 后同样 `sudo dnf install ./...` 覆盖升级；编辑器正在运行时可直接覆盖，装完拉起新版。
