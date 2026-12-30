# eSIM-Matrix TG

**当前版本为 TG4 · 1.4.7-tg4（150）· Android ARM64**。可覆盖更新 TG 共存版（147 至 149），保留现有 TG 设置。原版和 TG 版各自存储数据。

[中文更新记录与补丁索引](CHANGELOG.md) · [TG4 测试和构建结果](https://github.com/RAdayone/esim-matrix-battery-build/actions/runs/52721277596) · [手动构建](https://github.com/RAdayone/esim-matrix-battery-build/actions/workflows/build.yml)

这是独立的私有构建仓库。完整源码来自 [hg552/eSIM-Matrix 的固定提交 `429bea2d`](https://github.com/hg552/eSIM-Matrix/tree/429bea2d34e6bb57d4db66534f3524d9eaef37e8)。本仓库保存 6 份补丁和 [GitHub Actions 工作流](.github/workflows/build.yml)，构建时拉取源码并按顺序应用补丁。上游发布新版不会自动改变这里的构建内容。

| 版本 | 主要变化 | 使用入口 |
| --- | --- | --- |
| TG4 | 活动订阅列表为空时，尝试按卡槽读取基带状态 | 手机「网络状态」或 TG `/status` |
| TG3 | 网络状态适配 Android 10 和 11，修复返回前台后不刷新 | 手机「网络状态」 |
| TG2 | 新增局域网远程开机，修复 Wi-Fi 通话开关误报写入失败 | TG `/wol`、手机「网络状态」 |
| 初版 | 支持与原版共存，可调整低电量阈值，取消单独断电提醒，保留高温提醒 | TG `/battery` |

## 基带网络状态

网络状态页和 TG 的 `/status` 支持 Android 10 及以上版本。Android 10、11 使用 PhoneStateListener，Android 12 及以上使用 TelephonyCallback。打开网络状态页时，请允许读取电话状态。查询状态不需要 root 或通话记录权限。卡槽、运营商、注册、漫游和信号取自 Android 报告的活动订阅。Android 10 没有分域注册详情，仅数据联网时显示的注册结果可能有差异。

若手机可以收短信，但 Android 未向应用提供订阅列表，应用会按卡槽和活动订阅编号查询基带。无法确认卡槽时，界面会标明「系统默认网络」。这些读数只供查看，不用于确认切卡成功、开关移动数据或修改 Wi-Fi 通话。卡槽状态中的 `READY` 表示 SIM 已就绪，网络注册结果请看单独的注册状态行。

**「已注册」表示手机已接入运营商网络。** 关闭移动数据后仍可能显示「已注册」。TG4 没有独立的 VoWiFi 状态检测，不能用这一行判断 Wi-Fi 通话是否可用。

## 用 GitHub Actions 打包

进入 **Actions → Build eSIM-Matrix TG → Run workflow**，选择 `main`。默认只运行测试。需要安装包时，勾选「测试通过后生成 Android 安装包」。成功后从本次运行的 **Artifacts** 下载 `eSIM-Matrix-TG-arm64`，解压后安装 APK。产物保留 14 天，不发布 Release。编译不需要 Telegram 凭据。

## Telegram 远程开机

备用机要能收到 Telegram 指令，并通过 Wi-Fi 或网线接入电脑所在的 IPv4 子网。请在电脑的 BIOS/UEFI 和网卡设置中启用 Wake-on-LAN，并将示例地址换成支持唤醒的网卡的 MAC 地址。

| 私聊命令 | 用途 |
| --- | --- |
| `/wol add 书房 02:11:22:33:44:55` | 将设备保存在备用机上，最多 20 台 |
| `/wol` | 查看设备列表，点击设备按钮唤醒 |
| `/wol 书房` | 按已保存的名称唤醒 |
| `/wol 02:11:22:33:44:55` | 临时唤醒，不保存 |
| `/wol del 书房` | 删除设备，原按钮随之失效 |

MAC 地址支持 `02:11:22:33:44:55`、`02-11-22-33-44-55` 和 `021122334455` 三种写法。

只有已绑定的 Telegram 私聊可以使用。备用机按当前子网计算广播地址，向 UDP 9 端口发送一个魔术包。Bot 只确认发包结果，无法据此判断电脑是否开机。

## 安装前

- 请保留原版。共存版的包名是 `io.github.hg552.esimmatrix.battery`，使用项目公开的 Community 签名。请只安装自己构建并核验过的 APK。该签名不能证明发布者身份。
- 新版独立存储数据。先在原版记录当前读卡器，必要时从「设置 → 数据库」导出卡片资料。数据库不含 Bot Token、Chat ID、转发设置或定时保号规则。
- 测试时先停用原版网关并在系统设置中强行停止原版。先测试能否读取卡片列表，再决定是否配置 Telegram。依赖卡内签名授权的 OMAPI 读卡器可能不支持这一签名。
- 同一时间只运行一个网关，避免端口冲突、机器人抢收指令和重复推送。回退时先停用共存版，再打开原版。

## Telegram 提醒

默认在未充电且电量低于 30% 时提醒。单独断电不推送。电池温度达到 45°C 时仍提醒，低电量和高温各自每 30 分钟最多一次。Webhook 保留上游规则。

| 命令 | 用法 |
| --- | --- |
| `/battery` | 查看当前设置 |
| `/battery 25` | 设为低于 25% 时提醒，允许 1 至 100 的整数 |
| `/battery reset` | 恢复默认 30% |

若升级上游，请同时核对工作流中的固定提交和补丁。共存版不使用官方 APK 的更新频道。
