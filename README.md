# sparkbot-os 静态配置源

ESP-SparkBot 固件 sparkbot-os 的 OTA 配置源（自建静态配置源，PLAN.md D11 方案 A）。

## 当前内容

`ota.json` = `{}`（最小安全形态）：

- 无 `firmware` 段 → 永不触发固件刷机
- 无 `websocket` / `mqtt` 段 → 设备保留 NVS 中官方服务下发的 AI 配置
- 无 `server_time` 段 → 不从这里对时（设备启动日志有一条无害 warning，属预期）

设备侧默认 OTA URL（写在 sparkbot-os 仓库 `sdkconfig.defaults` 的 `CONFIG_OTA_URL`）：

```
https://zhy201810576.github.io/sparkbot-os-config/ota.json
```

配网 App 运行时可经 NVS `ota_url` 键临时切回官方源（`ota.cc` 原生支持）。

## 更新方式

直接编辑 `ota.json` 后提交，GitHub Pages 自动重新发布（约 1 分钟生效）。

## 可选：对时

设备解析逻辑（sparkbot-os `main/ota.cc`）：

```json
{
  "server_time": { "timestamp": 1733000000000, "timezone_offset": 480 }
}
```

- `timestamp`：Unix **毫秒**（UTC）
- `timezone_offset`：**分钟**（北京时间 +8 = 480），设备本地时间 = timestamp + offset

静态 JSON 的时间是写死的，要真实对时需配 GitHub Actions 定时刷新 `timestamp`（P3 天气 App 需要时再加）。
