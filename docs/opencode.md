# OpenCode

- 命令：`opencode`
- 仓库地址：https://github.com/sst/opencode
- 官网：https://opencode.ai

AI coding agent。本机装的是 release 里的 **desktop rpm**（包名 `opencode`，`rpm -qi` 的
Summary 是 OpenCode desktop client），不是 npm 包，也不走安装脚本。

## 资产与安装（Linux）

| 资产 | 说明 |
| --- | --- |
| `opencode-desktop-linux-x86_64.rpm` | Fedora / RHEL，装成包 `opencode` |
| `opencode-desktop-linux-aarch64.rpm` | ARM64 |
| `opencode-desktop-linux-amd64.deb` | Debian / Ubuntu，装成包 `opencode` |
| `opencode-desktop-linux-x86_64.AppImage` | 按仓库规矩不用 |

安装 / 升级（同包名，dnf 自动识别为升级）：

```bash
gh release download <tag> --repo sst/opencode \
  --pattern 'opencode-desktop-linux-x86_64.rpm' --dir tmp/opencode --clobber
sudo dnf install ./tmp/opencode/opencode-desktop-linux-x86_64.rpm
```

查最新版本：

```bash
gh api repos/sst/opencode/releases/latest --jq .tag_name
```

## 注意

- release 里同时有 CLI zip 和 desktop 包，本机装的是 desktop rpm，别下混。
- rpm 无签名，`dnf install` 本地包会提示 skipped OpenPGP checks，正常，忽略即可。
- **本机状态（2026-12-27 升级）**：rpm 2.6.4 → **2.6.7**，装在 `/usr/bin/opencode`。
- **本机状态（2026-12-29 升级，另一台 Fedora 45 机器）**：rpm 2.6.4 → **2.6.7**
  （`sudo dnf install ./opencode-desktop-linux-x86_64.rpm`）。这台机器之前停在 2.6.4，
  12-27 那条记录当时没落在它身上，本次才是实际升级。
