# eSIM-Matrix TG 更新记录

当前可用版本为 **1.4.7-tg4（150）**。各版沿用上一版的功能。下表可查看各版生成 APK 的 GitHub Actions 记录，各节中的补丁链接可查看当前构建使用的代码改动。

| 版本 | 版本号 | 构建记录 |
| --- | --- | --- |
| TG4 | 1.4.7-tg4（150） | [第 8 次构建](https://github.com/RAdayone/esim-matrix-battery-build/actions/runs/52721277596) |
| TG3 | 1.4.7-tg3（149） | [第 7 次构建](https://github.com/RAdayone/esim-matrix-battery-build/actions/runs/52716506983) |
| TG2 | 1.4.7-tg2（148） | [第 6 次构建](https://github.com/RAdayone/esim-matrix-battery-build/actions/runs/52711365595) |
| 初版 | 1.4.7（147） | [第 2 次构建](https://github.com/RAdayone/esim-matrix-battery-build/actions/runs/52704467639) |

## TG4 · 订阅列表为空时也尝试读取基带

- 修复部分手机已识别 SIM、能收短信，但应用拿不到活动订阅列表时，网络状态页和 Telegram `/status` 缺少网络信息的问题。
- 优先按卡槽和可核实的订阅编号读取运营商、注册、漫游及信号。若只能读取默认网络，就标注「系统默认网络」，避免把它归到错误的 SIM 上。
- 补充读数只用于显示，不参与切卡成功判定、移动数据控制或 Wi-Fi 通话设置。读数取决于系统实际提供的信息。

[基带读取补丁](radio-readings.patch) 涉及 `NetworkStatusFallback.kt`、`NetworkStatusPlugin.kt`、网络状态页及 Telegram 回复。

第 8 次构建通过了 85 项 Flutter 测试、局域网唤醒数据包测试及 APK 校验。该次构建的 ARM64 APK 的 SHA-256 为 `8c466ac205e99d4e65ef06bbe6f9d1603e8e04faf098f1130be27daa359ed319`。

## TG3 · Android 10 和 11 网络状态

- Android 10 和 11 使用 `PhoneStateListener`，Android 12 及以上沿用 `TelephonyCallback`。读取普通基带状态需要电话状态权限，无需 Root。
- 修复应用返回前台后网络状态不再更新的问题。Android 10 缺少部分注册详情，仅数据联网时的结果可能与新版 Android 不同。

[Android 10 兼容补丁](android10-network.patch) 包含原生监听、前台刷新和页面测试。

## TG2 · 局域网远程开机与 Wi-Fi 通话提示

- [远程开机补丁](wake-on-lan.patch) 新增 `/wol`。已绑定的 Telegram 私聊可按设备名或 MAC 地址唤醒局域网电脑，支持保存和删除设备，最多保存 20 台。手机在本地子网向 UDP 9 端口发送魔术包，发包成功不保证电脑已启动。
- [Wi-Fi 通话界面补丁](wifi-calling-ui.patch) 区分无订阅、读取失败和实际写入失败。插件缺失或读取失败时，不再误报「订阅表拒绝了这次修改」。此修复不会提高系统写入权限。

## 初版 · Telegram 电量和高温提醒、独立安装

- [提醒补丁](telegram-battery.patch) 将 Telegram 低电量提醒改为未充电且电量严格低于设定值时触发。默认 30%，即 30% 不提醒、29% 提醒。取消单独的断电通知。用 `/battery` 查看，`/battery 25` 设置阈值，`/battery reset` 恢复默认。可设置 1 到 100 的整数。
- 电池温度达到 45°C 时仍可提醒，充电期间也有效。高温和低电量各自每 30 分钟最多提醒一次，互不抑制。Webhook 保留原有规则。
- [共存补丁](coexist.patch) 在构建时修改应用名称、包名和签名配置。TG 版可与原版并存，首次使用需单独配置网关。

## 未纳入当前版本

曾尝试增加独立的 IMS 和 VoWiFi 状态检测，随后取消构建并撤回改动。TG4 保留 Wi-Fi 通话开关的界面修复。「SIM 已就绪」和基带「已注册」均不能证明 VoWiFi 可用。
