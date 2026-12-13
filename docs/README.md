# 文档索引

## 当前事实

以下四份文档描述当前代码与已部署服务，开发前应先看：

1. [架构](architecture.md)
2. [开发与部署](development.md)
3. [运行与运维](operations.md)
4. [接口](api.md)

文档更新原则：

- 先改代码，再同步“当前事实”文档。
- 历史排障过程写入 `docs/开发记录/`，不要覆盖原始证据。
- 涉及端口、服务名、存储路径、接口字段、默认阈值时，必须在代码和文档中保持一致。
- 新结论应带日期和实测条件，避免把推测写成事实。

## 历史资料

### 总览

- [项目交接说明](../交接说明.md)：硬件、早期里程碑、PCB、历史分支
- [方案与进度（正式）](开发记录/方案与进度（正式）.md)：最早的完整设计记录
- [全部代码快照](esp-music-全部代码.txt)：历史代码拼合，内容可能过期

### 固件专题

- [音频 24bit](开发记录/esp-music-24bit.md)
- [音频爆音来源](开发记录/esp-music-audio-click-sources.md)
- [开机时间](开发记录/esp-music-boot-time.md)
- [屏幕校准](开发记录/esp-music-display-calibration.md)
- [中文字库](开发记录/esp-music-fonts.md)
- [LCD 动画开销](开发记录/esp-music-lcd-anim-cost.md)
- [LCD 文本与状态](开发记录/esp-music-lcd-text-and-state.md)
- [按键与播放器](开发记录/esp-music-m4-keys-player.md)
- [网页控制台](开发记录/esp-music-m5-web-console.md)
- [本地持久化](开发记录/esp-music-m6-persistence.md)
- [BLE HID 历史方案](开发记录/esp-music-m7-ble-hid.md)
- [屏幕拼音搜索](开发记录/esp-music-m8-search.md)
- [离线 TF 卡历史方案](开发记录/esp-music-m9-offline-tf.md)
- [Navidrome 验证](开发记录/esp-music-navidrome-verified.md)
- [位置与断流](开发记录/esp-music-position-and-stream-breaks.md)
- [屏幕读回](开发记录/esp-music-screen-readback.md)
- [Sdkconfig 本地覆盖坑](开发记录/esp-music-sdkconfig-local-trap.md)
- [ESP-IDF STA 扫描坑](开发记录/esp-idf-sta-fast-scan-trap.md)
- [ESP32-S3 I2S 无 APLL](开发记录/esp32s3-i2s-no-apll.md)

### 服务器专题

- [QQ 收藏同步 Navidrome](开发记录/2026-11-15-QQ收藏同步Navidrome.md)
- [服务器部署](<../server/_scratch/ref/qqservice/deploy/README-deploy.md>)
- [开机与挂载](<../server/_scratch/ref/qqservice/deploy/README-boot-and-mounts.md>)
- [收藏同步与歌单](<../server/_scratch/ref/qqservice/deploy/README-sync-favorites.md>)
- [QQ Web 垫片说明](<../server/_scratch/ref/qqservice/README-web.md>)

## 文档维护

历史文档中的常见过期项：

- 旧服务器地址 `192.168.0.108` 已改为 `192.168.0.116`
- 旧部署路径 `F:\wsl\qqmusic` 已改为 `/opt/qqmusic`
- “取消 QQ 收藏不支持”已作废，2026-11-22 起实测可取消
- Navidrome 自动 Watcher/周期扫描已关闭，改为下载结束后显式扫描
- 当前没有“每日30首”Navidrome 歌单；只有本地缓存和“收藏”歌单同步
