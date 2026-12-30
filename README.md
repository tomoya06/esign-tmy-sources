# tomoya06 创意软件工坊

自建全能签/轻松签软件源：GitHub Actions 定时从各 App 的原始来源抓取新版本，自动转存生成永久直链并输出静态 `app.json`。

## 添加源

在全能签/轻松签中添加源地址：

```
https://raw.githubusercontent.com/tomoya06/esign-tmy-sources/main/app.json
```

## 收录应用

| App          | 简介                                                    |
| ------------ | ------------------------------------------------------- |
| 看剧AI        | AI 影视聚合（电影天堂，4K/离线缓存，iOS 自签版）        |
| Andarium     | iOS 上的安卓虚拟机（Kernarium 内核 + LineageOS，免越狱） |
| YTKACE       | YouTube 增强版（开源，SponsorBlock/后台播放，周更跟基线） |
| RyukGram     | Instagram 增强版                                        |
| SoundCloud   | 增强版（NexaSC）：解锁 SoundCloud Go+                   |
| Spotify      | 增强版（EeveeSpotifyReincarnated）：解锁 Premium        |
| PiliPlus     | 第三方 Bilibili 客户端（Flutter），无广告、界面简洁     |
| RedditDeluxe | 官方 Reddit 客户端注入增强 tweak（RedditFilter）        |
| DjuuMusic    | DJ呦呦第三方原生客户端：舞曲/串烧播放                   |
| AirCard      | Apple Wallet 卡片皮肤与锁屏密码主题                     |
| PhotosBackup | 照片备份工具                                            |

## 最近更新

<!-- changelog:start -->
### 2026-12-30 15:40 · schedule

| App | 结果 | 版本 |
|---|---|---|
| DjuuMusic | ✅ 无更新 | 1.0.11 |
| PhotosBackup | ✅ 无更新 | 0.4.1 |
| RedditDeluxe | ✅ 无更新 | 2026.40.0 |
| YTKACE | ✅ 无更新 | 1.3.2 |
| RyukGram | ✅ 无更新 | 2.2.0 |
| SoundCloud | ✅ 无更新 | 8.85.0_NexaSCb5 |
| AirCard | ✅ 无更新 | 1.3.2 |
| PiliPlus | 🔄 已更新 | 2.2.2-pre2 → 2.2.2-pre3 |
| Spotify | 🔄 已更新 | 9.2.2 → 9.2.10 |
| Andarium | ✅ 无更新 | 1.4-27 |
| 看剧AI | ⚠️ 同步失败（回落旧版本）（403 Client Error: Forbidden for url: https://www.kanju.ai/v1/app-downloads） | 0.1.2.6 |

共 11 个 App：更新 2 · 无更新 8 · 失败 1 · 缺片段 0

**[完整更新日志 →](CHANGELOG.md)**
<!-- changelog:end -->

## 工作机制

- 北京时间 9/12/15/18/21/24 点各扫描一轮；版本未变时只检查不下载，幂等
- 来源类型：未加密 JSON 源（ESign/AltStore）、GitHub Release、Telegram 公开频道
- IPA 转存到本仓库 `ipa-store` Release 资产（TG 文件链接会过期必须转存；GitHub Release 直链永久有效则直接引用）
- 所有 `github.com` 下载链接在输出层自动加 gh-proxy 镜像前缀，提升国内可达性
- 每轮检查结果写入 [CHANGELOG.md](CHANGELOG.md)（保留最近 60 轮）并刷新上方"最近更新"区块

## 维护

- App 配置：`scripts/apps.config.json`——新增/停用 App、切换镜像（`downloadMirror`）、修改展示信息（图标/描述/主题色）都改这一个文件，下一轮扫描自动生效
- 手动触发：Actions → `update.yml` → Run workflow；本地调试 `python scripts/build.py`
- 密钥仅存仓库 Secrets（`TG_*` 为 Telegram 凭据，严禁泄露）
