# 系统架构

## 1. 总览

系统由 ESP32-S3 固件、Navidrome 曲库、QQ 音乐契约层、服务器播放器和两类音频输出组成。

```text
ESP UI / 按键 / 网页
        │
        ├─ 本机模式 ──> ESP audio_engine ──> ES8388 ──> 耳机
        │                    ↑
        │              Navidrome / QQ HTTP stream
        │
        ├─ 服务器 DAC 模式 ──> qqmusic player ──> mpv ──> USB DAC
        │
        └─ 蓝牙音箱模式 ──> qqmusic player ──> mpv ──> PulseAudio/BT
```

ESP 在服务器和蓝牙模式下仍负责 UI，但音频由服务器播放。ESP 每秒从 `/v1/player/status` 镜像播放位置、状态、歌曲和错误。

## 2. 仓库边界

### `firmware/`

ESP-IDF v5.5 固件，当前分支 `breadboard`。

| 组件 | 职责 |
|---|---|
| `board` | GPIO、I2C、I2S、ES8388、ST7735、按键、板级自检 |
| `audio_engine` | HTTP 音频源、解码、环形缓冲、I2S 输出、24bit |
| `subsonic` | Navidrome/Subsonic 协议、播放 URL、封面、歌词 |
| `qqmusic` | QQ 契约层客户端、扫码登录、QQ 封面 URL |
| `player` | 队列、自动连播、来源/模式、本机与远程播放、蓝牙设备管理 |
| `app_core` | `player_status_t` 状态快照，供 UI/网页读取 |
| `ui` | LVGL 页面、封面任务、按键交互、启动页 |
| `web_console` | ESP 本地网页控制台和 OTA |
| `net_mgr` | WiFi STA/AP、配网、重连 |
| `settings` | NVS 设置 |
| `store` | 本地 cache 分区、最近播放、收藏、封面缓存 |
| `hid_remote` | 历史 BLE HID 遥控能力 |

### `server/_scratch/ref/qqservice/`

裸机 Python 服务，不使用仓库里的 Docker 模板。

| 文件 | 职责 |
|---|---|
| `app.py` | QQ 契约层 `/v1/*`、登录、列表、URL、歌词、收藏、每日缓存 |
| `player.py` | 服务器 mpv、队列、播放状态、DAC/BT 输出切换、缓存播放门槛 |
| `download.py` | QQ 下载、USB/eMMC 缓存、LRU、迁移、扫描状态、cache API |
| `bt.py` | 蓝牙扫描、连接、状态 |
| `webapp.py` / `subsonic_api.py` | 端口 3211 的 Navidrome 风格垫片和网页播放 |
| `nightly_maintenance.py` | 03:00 收藏补齐、每日缓存、扫描、收藏歌单 |
| `tools/sync_fav.py` | 收藏缺口下载与歌词回填 |
| `tools/sync_fav_playlist.py` | QQ 收藏顺序 → Navidrome「收藏」歌单 |

## 3. 播放模式

### 3.1 ESP 本机

- ESP 从 Navidrome 或 QQ 取流。
- `audio_engine` 解码后经 I2S 送到 ES8388。
- Navidrome 原始文件可直出；转码仅在需要 seek/兼容时使用。
- 服务器服务不可用时，Navidrome 仍可独立工作。

### 3.2 服务器 USB DAC

- ESP 只发 `/v1/player/*` 控制命令并显示服务器状态。
- mpv 输出到 `alsa/hw:CARD=ECHOA,DEV=0`。
- DAC 拔插由服务器看门狗记录位置并恢复。

### 3.3 服务器蓝牙音箱

- 音频仍在服务器解码，由 PulseAudio 输出到 A2DP sink。
- 暂停/停止时 suspend sink，恢复前再唤醒。
- 2.4GHz WiFi 和蓝牙共用射频，必须保留 `bt-latency` 缓冲偏移。

## 4. 蓝牙 QQ 缓存优先链路

只有服务器 `audio_target=bt` 且歌曲来源是 QQ 时进入该链路。

```text
点歌
  ├─ 命中本地缓存 ──> mpv 直接播放
  └─ 未命中
       ├─ 停止旧歌
       ├─ suspend BT sink
       ├─ 下载 FLAC
       ├─ 并行获取封面和歌词
       ├─ ffmpeg remux：内嵌封面 + 标签
       ├─ 安装到 USB/eMMC
       └─ resume sink ──> mpv 播放本地绝对路径
```

门槛：

- 音频必须完整下载并通过文件大小校验。
- 上游有封面时必须完成封面获取、嵌入和标签重写。
- 上游有歌词时必须写 UTF-8 LRC；无歌词是合法结果。
- 封面或 remux 失败重试两次，仍失败则本次播放失败，不回退直链。

播放期间禁止预取下一首，避免下载流量与 A2DP 争抢 2.4GHz。

ESP 在准备阶段收到：

```json
{
  "state": "preparing",
  "cache_prepare": {
    "active": true,
    "pct": 42,
    "state": "下载中"
  }
}
```

ESP 播放页此时显示灰色进度条、真实下载百分比和阶段文字。

## 5. 缓存存储

| 层 | 路径 | 上限 | 规则 |
|---|---|---:|---|
| 永久收藏 | `/mnt/usb/music/QQ下载` | 无 3GiB 限制 | 收藏和手动永久下载，不参与 LRU |
| USB 普通缓存 | `/mnt/usb/music/QQ播放缓存` | 3GiB | LRU，当前/待播文件受保护 |
| eMMC 临时缓存 | `/opt/qqmusic/data/emmc_cache` | 128MiB | USB 离线时使用，收藏与普通歌统一限额 |

解析顺序：

1. `QQ下载` 中已有文件
2. Navidrome 曲库已有本地副本
3. `QQ播放缓存` 有效条目
4. eMMC 临时缓存
5. 完整下载

eMMC 恢复后，后台在播放器空闲时迁移：

- 收藏目标：`QQ下载`
- 普通目标：`QQ播放缓存`
- 目标写入并校验成功后才删除 eMMC 源文件

## 6. 收藏判定

- `app.py` 维护 QQ 收藏 mid 快照：`data/qq_favorite_mids.json`
- 启动先使用旧快照，后台每 10 分钟刷新
- `/v1/favorite` 增删成功后立即更新快照
- 从 QQ“收藏”模式点播时直接传 `favorite_hint=true`
- 取消收藏不会删除 `QQ下载` 中已有的永久文件

## 7. Navidrome 扫描

自动 Watcher 和周期扫描已关闭，避免 U 盘 I/O 与蓝牙播放冲突。

- 普通缓存变化设置 `scan_pending`
- 空闲 60 秒且无下载/安装/迁移时触发 `startScan`
- 失败后 5 分钟重试
- 凌晨任务在所有下载和缓存完成后显式 `startScan`，并等待 `scanStatus.scanning=false`
- 扫描成功后才同步“收藏”歌单

## 8. 凌晨维护

`qqmusic-nightly.timer` 每天 03:00 运行：

1. 等待曲库盘；若离线超过等待时间则跳过
2. 若正在播放或准备缓存则跳过
3. 补齐 QQ 收藏歌曲和歌词
4. 完整缓存当天每日30首
5. 触发 Navidrome 扫描并等待完成
6. 扫描完成后重建 Navidrome「收藏」歌单

不创建“每日30首”Navidrome 歌单。每日30首只做本地缓存。

## 9. 状态共享与并发约束

- ESP 所有播放控制进入 `player` 命令队列，由单个 player 任务串行执行。
- UI、网页只读 `app_core` 快照，不直接操作音频引擎。
- 服务器 mpv 由单个 `Player` 对象管理。
- 下载、缓存安装、迁移和扫描由一个 asyncio 事件循环串行协调。
- 凌晨任务使用文件锁，避免重叠运行。

## 10. 安全边界

- `qqmusic:3210` 和 `qqweb:3211` 没有鉴权，仅限可信局域网。
- QQ 凭据、Navidrome 账号、WiFi 密码不进入 Git。
- `qqmusic` 用户不能直接写 exfat 曲库；所有安装通过受限 sudo helper。
- 凌晨任务以 `qqmusic + navidrome` 组运行，只读 Navidrome SQLite。
