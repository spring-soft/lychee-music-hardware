# ESP-Music

ESP32-S3 音乐终端：ESP 可以本机解码出声，也可以作为服务器播放器或蓝牙音箱的遥控器与显示屏。音乐来源有两套：

- Navidrome：本地曲库，USB 盘 `/mnt/usb/music`
- QQ 音乐：服务器上的自建契约层，负责搜索、播放地址、登录、缓存和下载

```
                         ┌─────────────────────────────┐
QQ 音乐上游 ────────────>│ qqmusic :3210               │
                         │ FastAPI 契约层 + mpv 播放器  │
                         │ 下载/缓存/歌单/凌晨维护      │
                         └──────────────┬──────────────┘
                                        │ USB DAC / PulseAudio
Navidrome :4533 <──── USB 曲库           │
       │                                ├──> 蓝牙音箱
       │                                │
       └────────── WiFi ────────────────┴──> ESP32-S3
                                             ├─ 本机 ES8388 解码输出
                                             ├─ ST7735 160×128 UI
                                             ├─ 按键/屏幕搜索
                                             └─ 网页控制台 / OTA
```

## 当前状态

- 固件主线：`firmware/`，分支 `breadboard`
- 服务器主线：`server/_scratch/ref/qqservice/`，分支 `main`
- 硬件：面包板实机；PCB 与 V2/TF 卡资料保留在 `pcb/`，不代表当前固件状态
- 三种播放出口：ESP 本机、服务器 USB DAC、服务器蓝牙音箱
- 服务器蓝牙 QQ 歌曲采用“资源准备完成后播放”，播放期间不预取下一首
- 每天 03:00 执行收藏补齐、每日30首缓存、Navidrome 扫描、收藏歌单同步

## 先读哪些文档

| 目标 | 文档 |
|---|---|
| 当前系统架构与数据流 | [docs/architecture.md](docs/architecture.md) |
| 本地开发、构建、OTA、服务器部署 | [docs/development.md](docs/development.md) |
| 服务、定时器、存储、排障 | [docs/operations.md](docs/operations.md) |
| `/v1/*`、`/api/*` 接口 | [docs/api.md](docs/api.md) |
| 历史开发记录索引 | [docs/README.md](docs/README.md) |
| 旧硬件/PCB 交接材料 | [交接说明.md](交接说明.md) |

`交接说明.md` 和 `docs/开发记录/` 是历史资料，包含有价值的踩坑记录，但其中 PCB、TF 卡、分支和接口信息可能早于当前实现。新开发以 `docs/architecture.md`、`docs/development.md`、`docs/operations.md`、`docs/api.md` 为准。

## 快速开始

### 构建与 OTA

```powershell
cd E:\program\esp-music
$env:PROCESSOR_ARCHITECTURE='AMD64'
& "C:\Program Files\Git\bin\bash.exe" /e/program/esp-music/server/_scratch/_build.sh

cd server\_scratch
.\venv\Scripts\python.exe .\_ota.py
```

成功标志是构建日志出现 `Project build complete`。日志位于 `server/_scratch/_build.log`。

USB 刷机：

```bash
/e/Espressif/idf.sh -p COM4 flash
```

### 服务器状态检查

```bash
curl -s 127.0.0.1:3210/v1/health
curl -s 127.0.0.1:3210/v1/player/status
curl -s 127.0.0.1:3210/v1/cache/status
systemctl list-timers qqmusic-nightly.timer
```

## 项目边界

- 项目运行在可信局域网内，`3210` 和 `3211` 没有鉴权，不应直接暴露到公网。
- `data/credential.json`、`data/player.json`、`data/web.json`、`sdkconfig.local` 含凭据，禁止提交。
- 服务器内存只有约 376–461MB，避免新增常驻进程和大型缓存。
- ESP 内部 SRAM 长期只剩约 19KB；新页面/任务应放 PSRAM 或按需创建。
- 测试蓝牙音量必须低于 20%，当前文档中的实测均未高于 13%。

## 目录

```text
esp-music/
├── firmware/                 ESP-IDF 固件仓库
├── server/_scratch/
│   ├── ref/qqservice/        服务器源码仓库
│   ├── _build.sh             固件构建入口
│   └── _ota.py               OTA 工具
├── docs/                     当前文档 + 历史开发记录
├── pcb/                      PCB / BOM / EDA 资料
├── tools/                    项目辅助脚本
├── env/                      本机 IDF 环境包装
└── 归档/                     历史备份压缩包
```
