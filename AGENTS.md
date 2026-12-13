# ESP-Music 项目备忘（工作区 `E:\program\esp-music`）

> 给 AI 助手的项目记忆：新对话开场自动读这个文件，不用再问用户"项目是什么"。
> 环境级信息（SSH、本机、网络）在 `~/.dsh/agents-global/AGENTS.md`。

## 项目一句话

ESP32-S3 音乐播放器（面包板，无 PCB）：双音源 **Navidrome（本地曲库，USB 盘）+ QQ 音乐（自建契约层）**。
两个 git 仓库：`firmware/`（ESP-IDF，分支 `breadboard`）、`server/_scratch/ref/qqservice/`（服务器源码）。
远端：`spring-soft/lychee-music`、`spring-soft/lychee-music-qqservice`、`spring-soft/lychee-music-hardware`。

## 服务器（192.168.0.116，OpenStick「410 棒子」）

- 服务：`qqmusic`(3210, ESP 契约层) / `qqweb`(3211, Navidrome 风格垫片+网页播放) / `navidrome`(4533) /
  `pulseaudio-system`(蓝牙音频) / `bluetooth` / `bt-latency.timer` /
  `usb-watchdog.timer` / `wifi-watchdog.timer` / `qqmusic-nightly.timer`(每天 03:00)
- 曲库：`/mnt/usb/music`（exfat，~1000+ 首，QQ 下载落 `QQ下载/`）
- 代码/配置：`/opt/qqmusic/{app,player,webapp,download,subsonic_api,bt,nightly_maintenance}.py`、`data/player.json`、
  `data/credential.json`（QQ 登录凭据）、`data/web.json`（垫片账号密码）
- 播放器输出：`dac` = USB DAC（`alsa/hw:CARD=ECHOA,DEV=0`，无损直出）/
  `bt` = 蓝牙音箱（PulseAudio → `bluez_sink.C4_D7_DC_00_00_75.a2dp_sink`），
  `POST /v1/player/audio?target=bt|dac` 切换，音量按输出分别记忆
- 关键接口：`/v1/health` `/v1/list?mode=fav` `/v1/url` `/v1/lyric` `/v1/player/*` `/v1/bt/*`
  `/v1/download/*` `/v1/cache/*`

## ESP 固件（`firmware/`）

- 构建：`& "C:\Program Files\Git\bin\bash.exe" /e/program/esp-music/server/_scratch/_build.sh`
  （成功标志 `Project build complete`，日志 `server/_scratch/_build.log`）
- OTA：`cd server/_scratch && ./venv/Scripts/python.exe _ota.py`
  （ESP 在 192.168.0.105；不在线就扫 `192.168.0.x` 的 80 端口找）
- USB 刷机（ESP 插电脑出现 COM 口时）：`/e/Espressif/idf.sh -p COM4 flash`
- 主要组件：`player`（本机解码/队列/定时关闭）、`ui`（LVGL 页面+按键）、`web_console`（`/api/*`）、
  `audio_engine`、`qqmusic`、`subsonic`、`net_mgr`
- 设备菜单：本机 / 服务器 / 蓝牙音箱；设置里有 WiFi、QQ 登录、亮度、**定时关闭**（5/10/20/30+自定义）
- ⚠️ **内部 SRAM 只剩 ~19KB**：httpd 要 8KB 栈。新任务/新页面必须「按需创建」或放 PSRAM
  （踩过：启动时创建任务/页面 → httpd 起不来，网页和 OTA 全废）

## 关键坑（都踩过，别再犯）

| 现象 | 根因/解法 |
|---|---|
| 蓝牙"假推流"：状态 RUNNING 但音箱没声、灯不闪 | **bluealsa 不可用** → 必须 PulseAudio（`--ao=pulse`） |
| 播放一卡一卡 | PA 蓝牙缓冲只 42ms + WiFi/BT 抢 2.4G → `pactl set-port-latency-offset ... 250000`（已由 bt-latency.timer 持久化） |
| 暂停后音箱灯还闪 | 暂停要 `pactl suspend-sink 1`（player.py 已做）+ module-suspend-on-idle |
| 暂停后恢复没声音 | 起播前要 `suspend-sink 0`（player.py 已做） |
| U 盘掉线 → Navidrome 空库/下载写进根分区 | `usb-watchdog.timer` 自动重挂；下载器拒绝在未挂载时写盘 |
| Navidrome 被反复重启（曾 24h 102 次） | 看门狗用 `findmnt -q`/`mountpoint -q` 误判 → 改 `grep /proc/mounts` + 按需挂载 |
| QQ 歌曲下载后没歌词 | 下载器装盘校验路径写错导致跳过歌词（已修） |
| 切设备时音量串台 | 三种输出各自记音量（ESP 侧 3 个槽 + 服务器 `volumes.dac/bt`） |
| 播放中切设备会换歌 | 改用 `player_remote_play_id` 按歌 id 切，不用队列下标 |
| 开机启动页卡最后一步 | 远程模式本机不出声 → 按模式判断（服务器/蓝牙 2.5s，本机 8s） |
| 开机播放页无标题无封面 | 先用本地 cache 的"最近播放"占位，服务器状态回来再更正 |
| 客户端某歌单显示为**空**（如「我喜欢的音乐」） | 多半是**接口字段名不对**：`getStarred` 必须回 `starred`、`getStarred2` 回 `starred2`（曾混用一个 handler） |
| createPlaylist/updatePlaylist 参数收不到（歌单名变默认名、playlistId 空） | Starlette 的 `request.form()` 依赖 `python-multipart`，没装且异常被吞 → **手动解析 body**（urlencoded+json） |
| 垫片改完没生效 | 垫片进程 `import app as core`，改 `app.py` 后 **qqweb 也要重启** |
| 取消收藏曾经"不支持" | ⚠️ 2026-11-22 复测：**上游已支持**（unlike_song 真删得掉，回读收藏数递减）。旧的"只能加不能删"结论已作废 |
| git push 报 connection reset / 连不上 GitHub | 本机**必须走 7890 代理**（git 全局已配）；**不要**加 `-c http.proxy=` 去禁用代理。凭证用 `-c credential.helper="!gh auth git-credential"` |
| 名字叫 `CON` 的文件 | Windows 保留设备名，`git add -A` 报 `unable to stat 'CON'`；`head`/读它会把命令挂死，只能 `rm -f` |
| 凌晨任务歌单缺新歌 | 顺序必须是：下载/缓存 → `startScan` → 等 `scanning=false` → 重建「收藏」歌单 |
| 补歌词 Permission denied | `/mnt/usb/music` 是 exfat，`qqmusic` 不能直写；必须先写 `data/dl_stage`，再走 `qqmusic-install-dl install ... qqdl` |
| 凌晨任务报告写不进去 | `data/*_report.json` 必须归 `qqmusic:qqmusic`；不要用 root 长期运行维护脚本 |
| 收藏歌单读 DB 失败 | 维护服务需 `SupplementaryGroups=navidrome`，`/var/lib/navidrome` 保持 `navidrome:navidrome 750` |
| 「每日30首」歌单不存在 | 这是按用户要求：每日30首只做本地缓存，不创建 Navidrome 歌单 |

## 常用脚本（`server/_scratch/`）

- `mssh.sh` 免密 SSH 包装；`sshq.py`/`sshsh.py` 老式带密码方式
- `_build.sh` 固件构建；`_ota.py` 网络 OTA
- `sync_fav.py`（服务器上 `sync-fav`）：QQ 收藏 → 曲库补下载
- `sync_fav_playlist.py`（`sync-fav-playlist`）：QQ 收藏按顺序做 Navidrome 歌单「收藏」
- `nightly_maintenance.py`：03:00 收藏补齐 → 每日30首缓存 → 扫描等待 → 收藏歌单
- `tools/gen_assets.py`：改网页后重新生成内嵌资源（`assets.bin` + `web_index_gz.c`），必须重跑再 build

## 当前权威文档

- `docs/architecture.md`：当前架构与播放/缓存链路
- `docs/development.md`：构建、OTA、服务器部署、开发约束
- `docs/operations.md`：服务、定时器、存储、排障
- `docs/api.md`：`/v1/*` 与 ESP `/api/*`

`交接说明.md` 和 `docs/开发记录/` 是历史资料，信息有价值但可能早于当前实现。

## 用户偏好

- 只要实测证据，不要"应该可以"
- 喜欢无损（FLAC 直出，不接受为了续播转码）
- **测试音量要小**（别炸耳朵）
- 中文沟通；操作前先说明原因和影响
