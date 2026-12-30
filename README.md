# eSIM-Matrix TG

这个私有仓库用于在 GitHub Actions 上编译 ARM64 共存版。工作流拉取 [hg552/eSIM-Matrix 的固定版本](https://github.com/hg552/eSIM-Matrix/tree/429bea2d34e6bb57d4db66534f3524d9eaef37e8)，应用补丁，测试 Wi-Fi 通话界面、告警和命令，再检查 APK 的签名、包名、版本号、网关服务和 Rust 原生库。

### 1.4.7-tg3（149）

可以覆盖更新 eSIM-Matrix TG（147、148）。请保留现有安装和数据。之前的低电量和高温提醒、远程开机及 Wi-Fi 通话提示修复都已保留。

网络状态页和 TG 的 `/status` 支持 Android 10 及以上版本。Android 10、11 使用 PhoneStateListener，Android 12 及以上使用 TelephonyCallback。打开网络状态页时，请允许读取电话状态。查询状态不需要 root 或通话记录权限。卡槽、运营商、注册、漫游和信号取自 Android 报告的活动订阅。Android 10 没有分域注册详情，仅数据联网时显示的注册结果可能有差异。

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
