# Moonlight（手机端）

与 TV 端同一个仓库、同一个 APK：仓库 [moonlight-stream/moonlight-android](https://github.com/moonlight-stream/moonlight-android)，
包名 `com.limelight`。资产规则、安装与更新命令见 [docs/tv/moonlight.md](../tv/moonlight.md)，
本文只记手机端的差异。

## 手机端差异

- 安装走 **USB 线** `adb install -r`（无线调试未配对时 mDNS 连不上，插线最省事）。
- 2026-12-19 首装：v12.2（versionCode 315），配对数据按设备各自独立，与 TV 端互不影响。
- 查版本：`adb shell dumpsys package com.limelight | grep versionName`。
- 输入：手机端默认触屏虚拟手柄；外接手柄蓝牙直连后 Moonlight 原生识别。
- 虚拟手柄开关：Moonlight 菜单 → 设置 →「屏幕控制按钮设置」→「显示屏幕控制按钮」（串流中从屏幕左缘呼出菜单也能开）。同一分组可调「屏幕按钮透明度」、重置布局；A/B、X/Y 调转选项同样对虚拟手柄生效。
