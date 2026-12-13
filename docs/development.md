# 开发与部署

## 1. 环境

### 本机

- Windows + PowerShell
- Git for Windows
- ESP-IDF v5.5.x，本机入口 `E:\Espressif\idf.sh`
- Python 3.x 用于服务器脚本和 OTA 工具
- 项目虚拟环境：`server/_scratch/venv/`
- 免密 SSH：`server/_scratch/mssh.sh`，主机别名 `music`

默认 PowerShell 里的 `bash` 可能指向损坏的 WSL。调用 ESP-IDF 构建时显式使用 Git Bash：

```powershell
$env:PROCESSOR_ARCHITECTURE='AMD64'
& "C:\Program Files\Git\bin\bash.exe" /e/program/esp-music/server/_scratch/_build.sh
```

### 服务器

- OpenStick，局域网 `192.168.0.116`
- Python venv：`/opt/qqmusic/venv`
- 实际部署是裸机 systemd，不使用 Docker
- 曲库：`/mnt/usb/music`
- 数据：`/opt/qqmusic/data`

## 2. 仓库和分支

```text
E:\program\esp-music\                   根目录文档/硬件/工具
E:\program\esp-music\firmware\          固件 git 仓库，当前 breadboard
E:\program\esp-music\server\_scratch\
    ref\qqservice\                      服务器 git 仓库，当前 main
```

根目录和两个子仓库可能同时有未提交改动。修改前先执行：

```powershell
git status --short
git diff
```

不要重置、覆盖或整理不属于当前任务的改动。

## 3. 固件构建

### 日常构建

```powershell
cd E:\program\esp-music
$env:PROCESSOR_ARCHITECTURE='AMD64'
& "C:\Program Files\Git\bin\bash.exe" /e/program/esp-music/server/_scratch/_build.sh
```

成功标志：

```text
Project build complete
```

日志：`server/_scratch/_build.log`

固件输出：`firmware/build/esp-music.bin`

### OTA

```powershell
cd E:\program\esp-music\server\_scratch
.\venv\Scripts\python.exe .\_ota.py
```

默认 OTA 目标在 `_ota.py` 中配置。脚本会：

1. 读取当前 uptime
2. 上传固件
3. 等待设备重启
4. 验证 OTA 槽位切换

设备不在预期 IP 时，先扫描局域网 80 端口确认地址。

### USB 刷机

```bash
/e/Espressif/idf.sh -p COM4 flash
```

更换板型、切分支或 configure 异常时先执行 `fullclean`，不要随意删除含凭据的 `sdkconfig.local`。

## 4. 固件开发现则

### 内存

- 内部 SRAM 常态只剩约 19KB。
- `httpd` 需要约 8KB 栈。
- 新任务、新页面必须在启动后按需创建或放 PSRAM。
- 大数组、队列、封面缓冲优先 `MALLOC_CAP_SPIRAM`。
- 新增常驻任务前先评估内部 SRAM、PSRAM 和刷新带宽。

### 线程和状态

- 所有播放控制通过 `player_*()` 投递命令。
- 只有 player 任务操作队列和音频引擎。
- UI 不直接调用阻塞网络接口。
- UI/网页只读 `player_status_get()` 快照。
- 异步封面用 `gen` 对账，防止旧封面覆盖新歌。

### 音频

- 维持 Navidrome 原始文件优先直出。
- 24bit 输出使用 32bit I2S 槽和 MSB 对齐。
- 不要为了“续播方便”默认转码。
- 蓝牙模式禁止下一首媒体预取。

### 网页资源

ESP 网页内嵌在固件中。修改以下文件后必须重新生成资源：

- `assets_src/web/index.html`
- UI 图标/底图/字体配置

```bash
cd firmware
python tools/gen_assets.py
```

生成结果包括：

- `components/assets/assets.bin`
- `components/web_console/src/web_index_gz.c`

然后重新构建固件。

## 5. 服务器开发

### Python 语法检查

```powershell
cd server\_scratch\ref\qqservice
python -m py_compile app.py player.py download.py bt.py webapp.py subsonic_api.py
python -m py_compile nightly_maintenance.py tools/sync_fav.py tools/sync_fav_playlist.py
git diff --check
```

服务器使用 Python 3.13 venv，部署前也应在服务器上执行一次 `py_compile`。

### 部署文件

服务器资源紧张，不创建额外备份文件。使用 `/tmp` 中转，再 `install` 到目标位置：

```powershell
$ssh = @(
  '-F', "$env:USERPROFILE\.ssh\config",
  '-i', "$env:USERPROFILE\.ssh\id_ed25519",
  '-o', 'IdentityAgent=none',
  '-o', "UserKnownHostsFile=$env:USERPROFILE\.ssh\known_hosts"
)

scp @ssh .\app.py .\player.py .\download.py music:/tmp/
ssh @ssh music @'
install -o qqmusic -g qqmusic -m 644 /tmp/app.py /opt/qqmusic/app.py
install -o qqmusic -g qqmusic -m 644 /tmp/player.py /opt/qqmusic/player.py
install -o qqmusic -g qqmusic -m 644 /tmp/download.py /opt/qqmusic/download.py
rm -f /tmp/app.py /tmp/player.py /tmp/download.py
systemctl restart qqmusic
'@
```

服务器启动约 8–12 秒，不能 `sleep 3` 就判断失败。

### 修改后的重启范围

| 修改文件 | 需要重启 |
|---|---|
| `app.py`, `player.py`, `download.py`, `bt.py`, `credrefresh.py` | `qqmusic` |
| `webapp.py`, `subsonic_api.py` | `qqweb`；若同时改 `app.py`，两者都重启 |
| `www/index.html` | 浏览器刷新，无需重启 |
| `wwwweb/*` | `qqweb` 或浏览器刷新 |
| `nightly_maintenance.py` | 下次任务自动加载，无需重启 |
| `tools/sync_fav.py`, `tools/sync_fav_playlist.py` | 下次执行自动加载 |
| systemd `.service/.timer` | `systemctl daemon-reload` |
| Navidrome 配置 | `navidrome` |

## 6. 服务器代码地图

### QQ 契约层

- `app.py`
  - QQ 登录和凭据
  - `/v1/list` 六种模式
  - `/v1/url`
  - `/v1/lyric`
  - `/v1/favorites`
  - 收藏 mid 快照
  - 每日30首预缓存

### 服务器播放器

- `player.py`
  - mpv 进程和 IPC socket
  - 队列与自动下一首
  - DAC/BT 输出切换
  - 暂停时 suspend/resume PulseAudio sink
  - 蓝牙 QQ 缓存门槛

### 下载和缓存

- `download.py`
  - 下载任务队列
  - 封面/标签/歌词准备
  - USB 3GiB LRU
  - eMMC 128MiB 限额
  - eMMC → USB 迁移
  - `scan_pending`
  - 显式扫描并等待完成

### 凌晨任务

`nightly_maintenance.py` 的固定顺序不能随意交换：

```text
收藏歌曲/歌词
  → 每日30首缓存
  → Navidrome startScan
  → 等待 scanning=false
  → 收藏歌单同步
```

新下载文件在扫描完成前对 Navidrome 不可见，歌单同步必须放在扫描后。

## 7. 存储和权限

- exfat 曲库对 `qqmusic` 用户不可直接写。
- 下载暂存：`/opt/qqmusic/data/dl_stage`
- 安装 helper：`/usr/local/bin/qqmusic-install-dl`
- 歌词回填也必须通过 helper，不能直接写 `/mnt/usb/music`
- Navidrome DB：`/var/lib/navidrome/navidrome.db`
- Navidrome 数据目录：`navidrome:navidrome 750`
- 凌晨服务附加组：`SupplementaryGroups=navidrome`

不要把 `/var/lib/navidrome` 改回 `700`，否则收藏同步无法读取数据库。

## 8. 建议测试

### 固件

```powershell
$env:PROCESSOR_ARCHITECTURE='AMD64'
& "C:\Program Files\Git\bin\bash.exe" /e/program/esp-music/server/_scratch/_build.sh
```

检查日志中必须出现 `Project build complete`，并确认没有新增内部 SRAM 分配失败。

### 服务器

```bash
curl -fsS 127.0.0.1:3210/v1/health
curl -fsS 127.0.0.1:3210/v1/player/status
curl -fsS 127.0.0.1:3210/v1/cache/status
systemctl is-active qqmusic qqweb navidrome
```

### 每日缓存 dry-run

```bash
curl -fsS -X POST \
  '127.0.0.1:3210/v1/cache/prewarm_daily?limit=3&dry_run=1'
```

### 凌晨任务 dry-run

```bash
sudo -u qqmusic env QQ_DATA_DIR=/opt/qqmusic/data \
  /opt/qqmusic/venv/bin/python \
  /opt/qqmusic/nightly_maintenance.py --dry-run --daily-limit 3
```

实际缓存测试前必须确认播放器空闲。蓝牙监听测试音量必须低于 20%。

## 9. 禁止事项

- 不提交凭据、WiFi 密码、Navidrome 密码。
- 不在内存紧张的服务器创建备份文件；使用 `/tmp` 并清理。
- 不在播放中断言“应该没问题”；使用 `/v1/player/status` 和日志验证。
- 不绕过 `qqmusic-install-dl` 直接写 exfat 曲库。
- 不在下载未完成时启动歌单同步。
- 不恢复 Navidrome 自动 Watcher/周期扫描，除非重新评估蓝牙射频和 I/O 冲突。
