# 变更记录

## v2.4.0 — 2026-12-29

- **高效精简重构（规则数 `149 → 98`，净减 34%，策略组与 MRS 规则集零膨胀）**：
  - **规则极简合并**：用 1 条全局非内网 `UDP 443 (QUIC) → REJECT` 替代原来分散在 TikTok / Google / Meta / OpenAI 的 19 条零散 QUIC 规则；精简反重力与 Google 重复子域名、无用 IPv6 及过宽 `/16` 端口兜底规则（保留全部实测命中的反重力后端、OAuth、TURN/STUN UDP 拦截与 3 个 `/24` TURN 专用网段），零新增策略组、零新增 MRS 规则集。
  - **吸收高星 Mihomo 核心内功（DNS 与测速底层提质，不堆规则）**：新增 `hosts` 预解析 DoH、`dns.cache-algorithm: arc`、`profile` 持久化；`nameserver` 统一加密 DoH 并通过 `nameserver-policy` 仅将 `rule-set:cm-private` 与 `captive.apple.com` 走 `system` 防劫持；`fake-ip-filter` 补齐国内四大运营商本机号码一键登录域名，并清理误拼的 `msftnsci` 及重复项。
  - **全量测速防误判与节点正则升级**：全部 17 个 `url-test` 组补齐 `expected-status: 204`、`timeout: 5000`、`max-failed-times: 2`（`interval: 300` + `lazy: true`）；扩充全地区 RE2 兼容正则覆盖机场常见城市名/运营商/机场三字码，并排除公告与 `3x+` 高倍率（保留主力 `1.5x`/`2x`）；为 `🚀 代理选择`、`🤖 AI 服务` 增加 `include-all: true` 支持直接下滑锁单节点。
  - **校验加固**：`scripts/validate.py` 新增 `fallback` 健康检查校验及 `dns.nameserver-policy` 的 `rule-set:` 引用校验。

## v2.3.8 — 2026-12-28

- **强制反重力 WebRTC TURN 走高速 TCP/TLS 通道，消除机场 UDP 假通导致的 16s 循环卡死**：
  - 真机日志对比确认：IEPL 节点在 `UDP 74.125.247.130:3478` 上存在“小包 Allocate 通过（`↓ 3 KB`）、大包 DTLS 握手卡死（`↑ 12 KB`）、16.6s 超时反复重建”的假通陷阱，家宽节点 UDP 吞吐也被限制在 ~70 KB/s；而 iOS 端在发起 UDP 后 50–110ms 内已并行建好 `TCP 74.125.247.130:3478` 与 `TLS rt.turns.goog:443`。
  - 对 `*.turns.goog`、`stun*.l.google.com`、Google TURN 专用网段（`74.125.247.0/24`、`74.125.250.0/24`、`142.250.82.0/24`、`2001:4860:4864::/48`）及 `74.125.0.0/16` / `142.250.0.0/15` 的 `3478`/`5349`/`19302-19309` 拦截 UDP，使 WebRTC 直接选用 `TCP 3478` / `TLS 443` 传输。
  - 将 `oauth2.googleapis.com` 与 `oauthaccountmanager.googleapis.com` 归入 `🪐 反重力`（默认仍跟随 `🌐 Google 服务`），确保单独切换 `🪐 反重力` 节点时 OAuth 与反重力后端/TURN 出口 100% 统一不分裂。

## v2.3.7 — 2026-12-28

- **优化 Antigravity（反重力）iOS 端连接与退出重连速度**：
  - 修复 `🪐 反重力` 策略组无规则引用的“空挂组”问题：将全部反重力后端域名（补齐此前漏入 `cm-ai` 的 `antigravity.static.usercontent.goog`、`antigravity-unleash.goog`、`antigravity-pa.googleapis.com`、`antigravity.googleapis.com`、`aicode.clients*.google.com`、`daily-cloudcode-pa*.googleapis.com`、`cloudaicompanion.googleapis.com`）与 WebRTC STUN/TURN 规则（`*.turns.goog`、`stun*.l.google.com`）统一归入 `🪐 反重力`（默认跟随 `🌐 Google 服务`，保持与 OAuth/FCM 同出口）。
  - 修复原 `74.125.247.130/32:3478` 硬编码过窄导致 `rt.turns.goog`（当前解析 `.129`）、`stun.l.google.com`（`74.125.250.129`）及 TURN `300 Try Alternate` / 动态中继端口漏入 `MATCH`（香港）造成出口分裂的问题：改为覆盖 Google TURN/STUN 专用网段全端口（`74.125.247.0/24`、`74.125.250.0/24`、`142.250.82.0/24`、`2001:4860:4864::/48`）及 `74.125.0.0/16`、`142.250.0.0/15` 的 `3478`/`5349`/`19302-19309` 端口。
  - 拦截 Google / Antigravity HTTPS API 的 UDP 443（QUIC）回落 TCP HTTP/2/gRPC（刻意放过 `turns.goog` 保留 TURN 通道），避免 App 退出重连时因缓存 `Alt-Svc: h3` 撞上机场 UDP 443 黑洞。
  - 将 Google / FCM 推送注册与通道（`fcm.googleapis.com`、`mtalk.google.com`、`firebaseinstallations.googleapis.com`、`notifications-pa.googleapis.com`）及 `gstatic.com`、`gemini.google`、`.goog` 统一到 `🌐 Google 服务`。
  - 显式设置 `ipv6: false`、`dns.ipv6: false`、`unified-delay: true`、`tcp-concurrent: true`、`keep-alive-idle: 15`、`keep-alive-interval: 15`，并在 `sniffer` TLS 端口补齐 `5349`（TURNS TLS），减少 iOS 双栈 AAAA 超时与退出重连僵死连接等待。
  - 为 `🌐 Google 服务`（补齐 `🇹🇼 台湾自动`）与 `🪐 反重力` 增加 `include-all: true`，既保留自动地区组，也支持直接下滑固定单个低延迟/支持 UDP 的节点防止 `url-test` 切节点打断 WebRTC 会话。
- **校验与文档清理**：
  - `scripts/validate.py` 新增孤儿策略组与组内重复代理检查。
  - 整理规则注释序号，将 OpenAI/ChatGPT UDP 443 拦截归位到 AI 服务小节；修复 `README.md` 残缺头尾与旧分支 Raw 链接，整理 `CHANGELOG.md` 顺序。

## v2.3.6 — 2026-12-03

- 新增独立顶层 `🎵 TikTok` 策略组（默认 `🇯🇵 日本自动`，可选台湾 / 美国 / 新加坡 / 英国 / 韩国，排除被 TikTok 封锁的香港节点）。
- 引入 `cm-tiktok`（`tiktok.mrs`）并补齐 `byteoversea.com`、`ibytedtos.com`、`ibyteimg.com`、`bytegecko-i18n.com`、`byteintlapi.com`、`isnssdk.com`、`ipstatp.com`、`sgpstatp.com`、`ttwebview.com`、`mssdk-bu.bytedance.com` 等字节海外域名（保留 `snssdk.com` 直连避免影响国内抖音）。
- 将 `🎵 TikTok` 规则置于 `cm-ads` 与 `cm-media` 之前，防止 `cm-ads` 误拦 `mcs*.tiktokv.*`/`mssdk` 初始化接口，并拦截 TikTok 核心域名 UDP 443（QUIC）回落 TCP HTTPS。

## v2.3.5 — 2026-12-02

- 新增独立的顶层 `♾️ Meta` 策略组（默认 `🇺🇸 美国自动`，可选日本 / 新加坡 / 英国 / 加拿大 / 澳大利亚、AI 服务或通用代理），与 `🤖 AI 服务` 解耦。
- 将 `meta.ai`、`meta.com`、`metaaivm.com`、`metaaiusercontent.com`、`muse.ai`、`facebook.com`、`fbcdn.net`、`fbsbx.com` 统一归入 `♾️ Meta`（排在 `cm-ai` 前），并拦截对应域名的 UDP 443（QUIC）。

## v2.3.4 — 2026-12-02

- 补齐 `meta.com`（`ar.graph.meta.com`、`meta.graph.meta.com`）与 `www.facebook.com` 的 UDP 443（QUIC）拦截，消除日志中确认的 `↓ 0 KB ↑ 11 KB` QUIC 黑洞。
- 将 `www.facebook.com` 一并归入 `🤖 AI 服务`，彻底统一 Meta Muse 全部请求出口。

## v2.3.3 — 2026-12-02

- 针对 Meta Muse 频繁断连：拦截 `meta.ai`、`metaaivm.com`、`metaaiusercontent.com`、`muse.ai`、`graph.facebook.com` 的 UDP 443（QUIC）流量，强制回落 TCP HTTPS，避免 SS/IEPL 节点对 Meta QUIC 丢包黑洞（`↓ 0 KB`）。
- 将 `graph.facebook.com` 与 `meta.com` 统一归入 `🤖 AI 服务`，消除 Meta Muse 后端接口在香港与日本之间出口 IP 分裂的问题。
- 将各地区 `url-test` 容差从 80 ms 提升至 150 ms，减少长连接/AI 沙箱会话因轻微延迟波动被频繁切节点。

## v2.3.2 — 2026-12-02

- 新增顶层 `🔔 Apple 推送` 策略组（默认 `🇭🇰 香港自动`，可一键切换日本/新加坡/美国或 `DIRECT`），接管 `push.apple.com`、`push-apple.com.akadns.net`、`17.0.0.0/8:5223` 及苹果裸 IP 长连接。
- 将 `push.apple.com` 移出 `fake-ip-filter`，以便走代理时由海外节点远程解析苹果境外 APNs 服务器，解决国内直连 APNs 导致 Telegram / YouTube 等海外 App 无锁屏推送的问题。

## v2.3.1 & HTTPS module 1.0.15 — 2026-12-02

- 内置 `dns`（含 `fake-ip-filter`）与 `sniffer`（跳过 `push.apple.com`），并将 `push.apple.com`、`push-apple.com.akadns.net`、`captive.apple.com`、国区 iCloud 及 `17.0.0.0/8` 固定直连，修复 iOS 锁屏/切网后 APNs 及 Telegram/YouTube 推送断连问题。
- 显式放行 Google/YouTube 推送注册域名（`fcm.googleapis.com`、`mtalk.google.com`、`firebaseinstallations.googleapis.com`、`notifications-pa.googleapis.com`），并将 `cm-ads` 提前至业务规则前。
- 移除上游 404 的 `cm-mediaip` 及与 `cm-media` 100% 重叠的 `cm-netflix`/`cm-disney`/`cm-youtube`，同时移除去广告模块中重复加载的 `domestic-ads`，降低 iOS Network Extension 内存占用并恢复 `🛡 广告拦截` 开关。
- 修复 `msmp.abchina.com.cn,REJECT` 被 `abchina.com.cn,DIRECT` 遮蔽的死规则；将 OpenAI/ChatGPT UDP 拦截精确限定到 443 端口（QUIC）。
- 优化策略组与倍率：`🤖 AI 自动` 改为 1x 日本优先、补回美国并改为 `expected-status: 204` + `lazy: true`；`✈️ Telegram` 补齐新加坡（DC5）与完整域名；`🎬 流媒体` 补齐台湾；地区正则支持 3 字母国家代码与常见公告节点过滤。
- 去广告模块移除高误杀核心业务域名（`m.client.10010.com`、`api.ys7.com`、`wmapi.meituan.com`）与小红书冗余的 `referee.xiaohongshu.com` MITM/重写。

## HTTPS module 1.0.14 — 2026-11-19

- 淘宝智能柜相关日志确认 `mamasearchad.cloudvideocdn.taobao.com` 曾被直接放行，淘宝独立模块和聚合模块新增精确 `REJECT`。
- 保留 `acs.m.taobao.com` 的现有 HTTPS MITM 和接口改写，避免影响扫码和支付宝支付链路。
- 聚合版本、manifest 和变更记录已同步更新，待真机复现后继续确认广告是否来自 `acs.m.taobao.com` 响应内容。

## HTTPS module 1.0.13 — 2026-11-18

- 什么值得买开屏改为响应字段改写，将 `data` 数组的展示时间推迟到 2040 年并关闭 `is_show_ad`。
- 新增 `homepage-api.smzdm.com/v3/home` 首页响应处理，移除顶部 banner、红包组件和广告信息流项。
- 聚合清单、匹配测试和 README 已同步更新，待真机验证后再决定是否拆分独立模块。

## HTTPS module 1.0.12 — 2026-11-18

- 什么值得买：新增 `app-api.smzdm.com` MITM，并精确拒绝 `/util/loading` 开屏响应。
- 聚合清单、匹配测试和 README 已同步更新，待真机验证后再决定是否拆分独立模块。

## HTTPS module 1.0.11 — 2026-11-17

- 米家开屏：在聚合模块中针对 `home.mi.com` 的两个 `openingBanner` 接口返回空字典；现有 `sdkconfig.ad.xiaomi.com` 拦截保持不变。
- 路径参考 [fmz200 米家模块](https://github.com/fmz200/wool_scripts/blob/main/Surge/module/split/partM/Mijia.sgmodule)，待 ProjectClash 真机验证。

## v2.2.10 — 2026-11-17

- Apple 自动组改为直连优先，失败时依次回退香港、日本、美国自动节点。
- 手动美区出口仍可在 Apple 组选择美国自动节点。

## v2.2.9 — 2026-11-17

- Apple 组默认使用隐藏的自动回退组：直连优先，连通性检测失败后使用美国自动节点。
- 保留 Apple 组手动选择美国、香港和通用代理；测速不判断 App Store 区域许可。

## v2.2.8 — 2026-11-17

- 新增 `🍎 Apple` 手动选择组，默认直连，可切换美国、香港自动节点或通用代理。
- Apple 相关域名与 `cm-apple-cn` 规则集统一进入该组，便于按需下载美区 App。


## HTTPS module 0.9 — 2026-11-17

- 新增小红书独立 Rewrite 模块，过滤发现页信息流中的推广项。
- 同步加入 HTTPS 聚合模块；小红书模块标记为 experimental，便于实机验证。


## v2.2.7 — 2026-11-16

- 增加 `msmp.abchina.com.cn` 子域名的 `REJECT` 拦截规则。

## v2.2.4 — 2026-11-16

- 将普通分流与 AI 自动兜底合并为单一 ClashRules.yaml
- AI 自动兜底移除美国节点
- 修复校验脚本对 AND 规则的解析
- 保留 HTTPS 模块与聚合模块