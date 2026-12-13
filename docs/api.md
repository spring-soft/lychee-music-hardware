# 接口文档

## 1. 契约原则

- 固件只依赖自建 `/v1/*`，不直接依赖 QQ 上游字段。
- 歌曲 `id` 使用 QQ mid，稳定且不含音质档位。
- `/v1/url` 只在播放前调用，URL 约 2 小时过期。
- 新增字段保持向后兼容；删除/改名需要同时升级固件。
- `3210`、`3211` 和 ESP 网页均无鉴权，仅限可信局域网。

## 2. QQ 契约层

基础地址：`http://192.168.0.116:3210`

### 健康与登录

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/v1/health` | 凭据、音质链、VIP、CDN |
| POST | `/v1/login/qr` | 创建扫码登录 |
| GET | `/v1/login/status` | 登录状态 |
| POST | `/v1/login/import` | 导入凭据 |

### 搜索与列表

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/v1/search?q=&limit=` | 搜索 QQ 音乐 |
| GET | `/v1/modes` | 可用模式 |
| GET | `/v1/list?mode=&limit=&page=` | 收藏、每日30首等列表 |
| GET | `/v1/url?id=&q=` | 获取播放直链 |
| GET | `/v1/lyric?id=` | LRC 或归一化歌词 |
| GET | `/v1/favorites` | 收藏兼容接口 |
| POST | `/v1/favorite?id=&on=1` | 加入/取消 QQ 收藏 |

歌曲项常用字段：

```json
{
  "id": "002...",
  "title": "歌名",
  "artist": "歌手",
  "album": "专辑",
  "duration": 240,
  "dur_ms": 240000,
  "suffix": "flac",
  "size": 30000000,
  "quality": "flac",
  "cover": "001...",
  "back": 1
}
```

### 每日缓存

#### `POST /v1/cache/prewarm_daily`

参数：

- `limit`: 默认 30
- `dry_run=1`: 只列计划，不下载

行为：

- 播放器忙或 USB 离线时默认跳过
- 顺序调用完整播放缓存流程
- 收藏歌曲安装到 `QQ下载`
- 非收藏歌曲安装到 `QQ播放缓存`

返回核心字段：

```json
{
  "ok": true,
  "count": 30,
  "cached": 30,
  "failed": 0,
  "items": [
    {
      "id": "002...",
      "title": "歌名",
      "favorite": false,
      "ok": true,
      "file": "/mnt/usb/music/QQ播放缓存/..."
    }
  ]
}
```

## 3. 服务器播放器

基础路径：`/v1/player`

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/status` | 播放状态、歌曲、队列、缓存准备 |
| GET | `/play` | 按 source/id/mode 播放 |
| GET | `/pause` | 暂停 |
| GET | `/resume` | 恢复 |
| GET | `/toggle` | 播放/暂停 |
| GET | `/next` / `/prev` | 下一首/上一首 |
| GET | `/stop` | 停止 |
| GET | `/seek?pos_ms=` | 跳转 |
| GET | `/volume?level=` | 设置输出音量 |
| GET | `/repeat?mode=sequence\|list\|single\|shuffle` | 设置自动续播顺序 |
| GET | `/queue` | 队列明细 |
| GET | `/more` | 加载更多 |
| GET | `/modes` | 后端模式 |
| GET | `/search?source=&q=` | 服务器侧搜索 |
| GET | `/cover` | 封面代理 |
| POST | `/audio?target=dac\|bt` | 切换输出 |
| GET | `/output` | 当前实际播放设备（DAC / ESP / 蓝牙音箱） |
| POST | `/output?target=dac\|esp\|bt` | 通过 ESP 编排三档播放设备 |
| GET | `/sleep` | 查询 ESP 定时关闭剩余时间 |
| POST | `/sleep?min=5` | 设置定时关闭；`min=0` 取消 |
| GET | `/favorite` | 当前歌曲收藏状态 |
| POST | `/favorite?on=1\|0` | 收藏或取消当前歌曲（QQ / Navidrome） |
| GET | `/devices` | 声卡列表 |

`/output` 是网页控制台使用的三档代理：`dac` 让 ESP 处于服务器模式并把服务器输出切到 USB DAC，
`bt` 让 ESP 处于服务器模式并把服务器输出切到蓝牙音箱，`esp` 让 ESP 停止远程播放并切回板载输出。
ESP 离线时仍可直接切换 DAC/蓝牙；ESP 选项不可用。

定时关闭由 ESP 执行，`/sleep` 是网页控制台使用的代理；到点后暂停当前实际播放输出。

### `/v1/player/status` 关键契约

```json
{
  "ok": true,
  "state": "playing",
  "pos_ms": 12345,
  "dur_ms": 240000,
  "volume": 8,
  "audio_target": "bt",
  "mpv_ok": true,
  "song": {
    "id": "002...",
    "title": "歌名",
    "artist": "歌手",
    "back": 1
  },
  "queue": {
    "index": 0,
    "count": 30,
    "mode": "每日30首",
    "mode_key": "daily"
  },
  "cache_prepare": {
    "active": false
  },
  "error": null
}
```

准备本地缓存时：

```json
{
  "state": "preparing",
  "cache_prepare": {
    "active": true,
    "mid": "002...",
    "state": "下载中",
    "pct": 42,
    "download_pct": 42,
    "bytes": 10485760,
    "total": 25000000
  }
}
```

ESP 将 `state=preparing` 映射为 `BUFFERING`，并显示灰色进度条。

## 4. 下载与缓存

基础路径：

- `/v1/download`
- `/v1/cache`

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/v1/download/add?id=&force=` | 加入永久下载 |
| GET | `/v1/download/list` | 任务列表 |
| GET | `/v1/download/summary` | 一行摘要 |
| GET | `/v1/download/check?id=` | 检查是否下载 |
| GET | `/v1/cache/status` | 缓存容量、命中、淘汰、扫描 |
| POST | `/v1/cache/scan?wait=1&timeout=600` | 扫描并等待完成 |

`/v1/cache/status` 返回：

```json
{
  "usb": {
    "mounted": true,
    "limit_bytes": 3221225472,
    "used_bytes": 0,
    "entries": 0
  },
  "emmc": {
    "limit_bytes": 134217728,
    "used_bytes": 0,
    "entries": 0
  },
  "hits": 0,
  "evictions": 0,
  "pending_migrations": 0,
  "scan_pending": false,
  "last_error": ""
}
```

扫描完成返回：

```json
{
  "ok": true,
  "started": true,
  "completed": true,
  "count": 1087,
  "last_scan": "2026-12-13T21:27:20+08:00",
  "scan_pending": false
}
```

## 5. 蓝牙管理

基础路径：`/v1/bt`

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/status` | 当前蓝牙状态 |
| POST | `/scan?seconds=` | 扫描 |
| GET | `/devices` | 设备列表 |
| POST | `/connect?addr=` | 连接 |
| POST | `/disconnect` | 断开 |

## 6. ESP 本地 API

基础地址：`http://192.168.0.105`

### 状态与调试

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/api/status` | ESP 播放状态 |
| GET | `/api/log?since=` | PSRAM 网络日志 |
| GET | `/api/debug` | 内存、网络、运行信息 |
| GET | `/api/crash` | RTC 黑匣子 |
| POST | `/api/cache` | 展示缓存相关操作 |

### 曲库和播放

- `/api/queue`
- `/api/queue/more`
- `/api/recent`
- `/api/starred`
- `/api/search`
- `/api/sources`
- `/api/cover`
- `/api/lyrics`
- `/api/play`
- `/api/toggle`
- `/api/next`
- `/api/prev`
- `/api/seek`
- `/api/volume`
- `/api/mute`
- `/api/sleep`

### 配置与网络

- `/api/config`
- `/api/config/test`
- `/api/wifi`
- `/api/wifi/scan`
- `/api/wifi/scan/result`
- `/api/ap`
- `/api/out`
- `/api/source`
- `/api/back`
- `/api/quality`
- `/api/star`

### 固件和遥控

- `/api/update`
- `/api/hid`
- `/api/hid/send`
- `/api/dl`
- `/api/dl/stat`

## 7. 3211 垫片

- 浏览器页面：`http://192.168.0.116:3211/`
- Navidrome 风格路径：`/rest/*`
- 登录：`/login` / `/logout`
- 当前账号：`/api/me`
- 健康：`/healthz`

该服务复用 `app.py` 的 QQ 取数逻辑。修改 `app.py` 后要同时重启 `qqmusic` 和 `qqweb`。
