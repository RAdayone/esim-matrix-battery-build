# eSIM-Matrix TG

这个私有仓库用于在 GitHub Actions 上编译 ARM64 共存版。工作流拉取 [hg552/eSIM-Matrix 的固定版本](https://github.com/hg552/eSIM-Matrix/tree/429bea2d34e6bb57d4db66534f3524d9eaef37e8)，应用补丁，测试 Wi-Fi 通话界面、告警和命令，再检查 APK 的签名、包名、版本号、网关服务和 Rust 原生库。

### 1.4.7-tg2（148）

可以直接更新上一版 eSIM-Matrix TG（147）。请保留现有安装和数据。此版本在没有系统 Wi-Fi 通话插件的网关引擎中省略该控制卡片，避免把页面加载误报成订阅表写入失败。无需为此授予 root 权限，不改变手机的 Wi-Fi 通话设置。

进入 **Actions → Build eSIM-Matrix TG → Run workflow**，选择 `main`。成功后从本次运行的 **Artifacts** 下载 `eSIM-Matrix-TG-arm64`，解压后安装 APK。产物保留 14 天，不发布 Release。编译不需要 Telegram 凭据。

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
