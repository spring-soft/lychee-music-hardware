# 运行与运维

## 1. 服务

服务器：`192.168.0.116`

| 服务 | 端口 | 作用 |
|---|---:|---|
| `qqmusic` | 3210 | QQ 契约层、mpv 播放器、下载和缓存 |
| `qqweb` | 3211 | Navidrome 风格垫片、网页播放 |
| `navidrome` | 4533 | 本地曲库 |
| `pulseaudio-system` | - | 蓝牙音频输出 |
| `bluetooth` | - | BlueZ |

常用命令：

```bash
systemctl status qqmusic qqweb navidrome
journalctl -u qqmusic -n 100 --no-pager
journalctl -u qqweb -n 100 --no-pager
journalctl -u navidrome -n 100 --no-pager
```

## 2. 定时器

```bash
systemctl list-timers --all
```

| Timer | 频率 | 作用 |
|---|---|---|
| `qqmusic-nightly.timer` | 每天 03:00 | 收藏、每日30首、扫描、收藏歌单 |
| `bt-latency.timer` | 30 秒 | 持久化 PulseAudio 蓝牙缓冲 |
| `usb-watchdog.timer` | 30 秒 | 曲库盘挂载和 Navidrome 守护 |
| `wifi-watchdog.timer` | 30 秒 | WiFi 重连 |
| `credrefresh.timer` | 30 分钟 | QQ 凭据续期检查 |
| `timesync.timer` | 10 分钟 | 时间校准 |

### 凌晨任务

```bash
systemctl start qqmusic-nightly.service
systemctl status qqmusic-nightly.service
journalctl -u qqmusic-nightly.service -n 100 --no-pager
cat /opt/qqmusic/data/nightly_report.json
```

顺序：

1. 播放器忙则跳过
2. 补齐收藏歌曲和歌词
3. 缓存当天每日30首
4. 触发 Navidrome 扫描并等待完成
5. 重建“收藏”歌单

不创建“每日30首”歌单。

报告：

- `/opt/qqmusic/data/nightly_report.json`
- `/opt/qqmusic/data/sync_report.json`
- `/opt/qqmusic/data/sync_noauth.json`
- `/opt/qqmusic/data/fav_playlist_report.json`

## 3. 存储

```text
/mnt/usb/music/
├── QQ下载/             收藏和永久下载
├── QQ播放缓存/         3GiB LRU
└── 其他曲库文件

/opt/qqmusic/data/
├── credential.json     QQ 登录态
├── player.json         播放器与 Navidrome 配置
├── web.json            3211 账号
├── downloads.json      永久下载清单
├── playback_cache.json 播放缓存清单
├── cache_state.json    扫描状态
├── qq_favorite_mids.json
├── emmc_cache/         USB 离线临时缓存
├── dl_stage/           exfat 写入前的暂存
└── *_report.json
```

检查：

```bash
findmnt -n -o SOURCE,FSTYPE,TARGET /mnt/usb
df -h /mnt/usb
curl -s 127.0.0.1:3210/v1/cache/status
```

## 4. 播放状态

```bash
curl -s 127.0.0.1:3210/v1/player/status
```

重点字段：

- `state`: `stopped`, `paused`, `playing`, `preparing`
- `pos_ms`, `dur_ms`
- `audio_target`: `dac` 或 `bt`
- `mpv_ok`
- `song`
- `cache_prepare`
- `error`

ESP 端：

```bash
curl -s http://192.168.0.105/api/status
```

ESP 远程模式应将服务器状态镜像为 `PLAYING/PAUSED/BUFFERING/IDLE`。

## 5. 音频输出

### USB DAC

- mpv device：`alsa/hw:CARD=ECHOA,DEV=0`
- DAC 拔出时服务器记录位置并暂停
- 插回后自动恢复

### 蓝牙音箱

- mpv device：`pulse/bluez_sink.C4_D7_DC_00_00_75.a2dp_sink`
- 暂停时 suspend sink，恢复前 resume
- 蓝牙缓冲偏移由 `bt-latency.timer` 持续保持

查看：

```bash
systemctl status pulseaudio-system
systemctl status bluetooth
pactl list short sinks
```

## 6. Navidrome 扫描

自动 Watcher 和周期扫描已关闭。

手动触发并等待完成：

```bash
curl -X POST \
  '127.0.0.1:3210/v1/cache/scan?wait=1&timeout=600'
```

返回 `ok=true` 且 `completed=true` 后，新文件才能稳定用于歌单同步。

检查状态：

```bash
curl -s 127.0.0.1:3210/v1/cache/status | jq '{scan_pending,last_error}'
```

## 7. 收藏维护

完整执行：

```bash
sudo -u qqmusic env QQ_DATA_DIR=/opt/qqmusic/data \
  QQ_MUSIC_DIR=/mnt/usb/music \
  setpriv --reuid=qqmusic --regid=qqmusic --groups=navidrome \
  /opt/qqmusic/venv/bin/python \
  /opt/qqmusic/nightly_maintenance.py --skip-daily
```

只检查：

```bash
/opt/qqmusic/venv/bin/python /opt/qqmusic/sync_fav.py --dry-run
```

常见结果：

- `完成`: 下载成功
- `已存在`: 曲库已有
- `104003`: 付费单曲或会员权限不足

无权限歌曲写入 `sync_noauth.json`，不是程序故障。

## 8. 收藏歌单

只有在扫描完成后才运行：

```bash
setpriv --reuid=qqmusic --regid=qqmusic --groups=navidrome \
  /opt/qqmusic/venv/bin/python \
  /opt/qqmusic/sync_fav_playlist.py --name 收藏
```

校验：

```bash
cat /opt/qqmusic/data/fav_playlist_report.json
```

成功条件：

- `name=收藏`
- `actual` 与 `mapped` 一致
- `order_ok=true`

## 9. 常见故障

| 现象 | 检查/处理 |
|---|---|
| 蓝牙状态 RUNNING 但无声 | 必须走 PulseAudio，不用 bluealsa |
| 蓝牙频繁卡顿 | 检查 `bt-latency.timer`，避免播放期间 WiFi 预取 |
| 暂停后音箱灯继续闪 | 检查 player 是否 suspend A2DP sink |
| 恢复无声音 | 起播前必须 resume sink |
| U 盘掉线 | `usb-watchdog.timer`；不要允许写根分区 |
| 下载装盘失败 | 检查 `/mnt/usb` 与 `qqmusic-install-dl` |
| 补歌词 Permission denied | 必须 staged 后通过 helper 安装 |
| 扫描接口 500 | 检查服务日志和 `download.py` 导入 |
| 歌单缺新歌 | 先确认扫描已完成，再重建歌单 |
| 收藏歌单为空 | 检查 `getStarred` 字段名和 Navidrome DB 读取权限 |
| QQ 全部失败 | 查 `/v1/health`、凭据过期、服务器代理配置 |
| ESP 网页/OTA 全挂 | 检查内部 SRAM，是否在 httpd 前创建任务 |
| ESP 无封面 | 检查 JPEG 大小上限、QQ 封面黑名单和日志 |

## 10. 健康检查清单

```bash
systemctl is-active qqmusic qqweb navidrome
systemctl is-active qqmusic-nightly.timer usb-watchdog.timer bt-latency.timer
curl -fsS 127.0.0.1:3210/v1/health
curl -fsS 127.0.0.1:3210/v1/player/status
curl -fsS 127.0.0.1:3210/v1/cache/status
findmnt /mnt/usb
df -h /mnt/usb
```

蓝牙测试音量必须低于 20%。
