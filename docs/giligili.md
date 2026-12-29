# GiliGili

- 仓库地址：https://github.com/mengdehong/GiliGili
- 官网：https://giligili.wenmou.top
- 许可证：MIT

用 Rust + GPUI 写的 B 站第三方桌面客户端（原生渲染，不走 WebView），
支持 Linux、macOS、Windows。

## Release 资产

Tag 带 `v` 前缀（如 `v0.1.21`）。Linux 同一版里给三种包：

| 资产名 | 说明 |
| --- | --- |
| `giligili-linux-x64.flatpak` | Flatpak 包（本机用的就是这个） |
| `giligili-linux-x64.AppImage` | AppImage（本项目不装，见 README 约定） |
| `giligili-arch-x64.pkg.tar.zst` | Arch Linux 包 |

其它平台：macOS `dmg`、Windows `exe`；arm64 Linux 只有 AppImage。

## 安装方式清单

装的时候选了哪种，以后就更新哪种。

| 安装方式 | 识别特征 | 沿用该方式的更新命令 |
| --- | --- | --- |
| Flatpak | `flatpak list --user --app` 有 `top.wenmou.giligili` | 下载新 `.flatpak` 后 `flatpak install --user -y <文件>` |
| AppImage（不建议） | 存在 `giligili-linux-*.AppImage` 文件 | 下载新 AppImage 覆盖 |

## 检测当前安装方式

```bash
flatpak list --user --app | grep giligili
```

判断不出来就问用户，不要猜。

## 更新

```bash
# 1. 看最新版本号和资产列表
gh api repos/mengdehong/GiliGili/releases/latest --jq '.tag_name, (.assets[].name)'

# 2. 下载新的 flatpak
gh release download <tag> --repo mengdehong/GiliGili \
  --pattern "giligili-linux-x64.flatpak" --dir tmp/ --clobber

# 3. 安装（覆盖旧版）
flatpak install --user -y tmp/giligili-linux-x64.flatpak
```

## 注意

- Flatpak 包内的版本字符串可能落后于 Release tag（如 v0.1.21 的包里显示 0.1.19），
  这是上游没更新内部版本号，不影响功能，以 Release tag 为准。

- **本机状态（2026-12-29 升级）**：user 层 bundle 0.1.19 → **0.1.25**（tag v0.1.25 的
  `giligili-linux-x64.flatpak`，`flatpak install --user --noninteractive` 覆盖装）。
  `giligili` 远程仓库本身拉不到更新（appstream 引用缺失），更新走 bundle。
