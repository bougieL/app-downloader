# FINAL FANTASY RESONANCE（最终幻想 共鸣）

- Steam App ID: `3259780`，Unreal Engine 游戏（mucha 引擎层），经 Proton 运行
- 游戏本体：`<Steam 库>/steamapps/common/FINAL FANTASY RESONANCE/`

## 存档位置

存档在 Proton 前缀里，按 Steam 账号 ID 分目录：

```
<Steam 库>/steamapps/compatdata/3259780/pfx/drive_c/users/steamuser/AppData/Local/FFRS/Steam/<SteamID64>/
```

| 文件 | 说明 |
|---|---|
| `GameSaveData0~10.sav` | 11 个存档槽 |
| `OptionSaveData.sav` | 游戏设置 |
| `EnhancedInputUserSettings.sav` | 按键设置 |
| `steam_autocloud.vdf` | Steam 云存档标记（存档走 Steam 云同步） |

## 存档格式

- 自定义 `SVHD` 头（32 字节）+ AES-256-**ECB** 加密的 GVAS 载荷：
  - 偏移 0x04：版本号 u32（`0x10001` = 2026-12 更新前；`0x10002` = 之后）
  - 偏移 0x08：密文的 SHA-1（20 字节，改完必须重算）
  - 偏移 0x1C：固定 0
- AES-256 密钥（ASCII 32 字节）：`wwrqPkdwzPvgfchQ8kTYHVbn4umTf3d7`
- 明文是标准 UE GVAS（SaveGame：`/Script/mucha.CPP_MuchaGameSaveData`），尾部有 1~16 字节 AES 零填充

解密一行流（`<keyhex>` 为密钥的 hex）：

```bash
tail -c +33 GameSaveData0.sav > c.bin
openssl enc -d -aes-256-ecb -K <keyhex> -nopad -in c.bin -out plain.gvas
```

## 角色 MRP（共鸣/Synchro 等级）

- MRP = MR Point，存于每个幻视（Resonance）下：`visionList[i].synchroPoints`，
  是「角色 UnitId(1001~1008) → 点数」的 Map；共鸣等级由游戏按点数阈值推算
- **Rank 9 为上限**，每个幻视的 Rank 9 阈值（来自游戏 synchro mastery 表）：

  | 幻视 ID | 阈值 | 幻视 ID | 阈值 | 幻视 ID | 阈值 |
  |---|---|---|---|---|---|
  | 13017 | 4195 | 13062 | 4195 | 13116 | 4945 |
  | 13024 | 4695 | 13080 | 4195 | 13118 | 4195 |
  | 13027 | 4945 | 13100 | 4195 | 13120 | 5195 |
  | 13033 | 4195 | 13101 | 4975 | 13123 | 5075 |
  | 13045 | 4195 | 13102 | 4945 | 13124 | 4195 |
  | 13051 | 4945 | 13103 | 5195 | 13125 | 5195 |
  | 13060 | 4195 | 13105 | 5245 | 13127 | 4195 |
  | — | — | 13108 | 5095 | 13128 | 4785 |
  | — | — | 13110 | 4195 | 13130 | 5195 |
  | — | — | 13113 | 4785 | — | — |

- 把每个 `synchroPoints[j].Value` 改成对应幻视的阈值即满级；改完重算 SHA-1 重新加密
- 本仓库现成脚本：`tmp/ffrs_patch_mrp.py`（依赖 `tmp/ffrs_gvas.py`，解密/解析/改值/重加密一条龙）
- 其他可改字段：`unitParameterList[i].Experience`（经验）、`visionList[i].awakeningPoint`（觉醒星，0~3）、
  `Player.currentMoney`（金钱）等

## 参考

- 浏览器版存档编辑器（本地解密，不上传）：https://dylanelo.github.io/ffrs-save-editor/
- 格式逆向自其 `docs/save.js`（SVHD/AES/GVAS 解析逻辑的权威实现）

## 注意

- 替换存档前：**关掉游戏本体**，先备份整个 `<SteamID64>/` 目录；Steam 云同步开着的话，
  下次启动会把改动上传云端
- 存档是 ECB 加密，改值时保持明文长度不变（原地改 int）即可，无需动尾部填充
