# Clash iOS Rules

适用于 [ProjectClash / Clash-Client (Mihomo)](https://github.com/ProjectClash/Clash-Client) 的无凭据 iOS 分流规则方案与 HTTPS 去广告模块。

- **规则方案文件**：[`rules/ClashRules.yaml`](rules/ClashRules.yaml)
- **固定 Raw 订阅地址**：`https://raw.githubusercontent.com/Anc9/ios-clash-rules/main/rules/ClashRules.yaml`

> 本仓库仅维护无凭据的规则方案与模块；请将机场节点订阅作为节点来源分开导入。

## 策略说明

- `🚀 代理选择`：香港 / 日本 / 新加坡 / 美国 / 台湾 / 其他地区 / 全球自动，支持直接下滑手动锁定单个节点
- `✈️ Telegram`：Telegram 专用手动选择，提供香港 / 日本 / 新加坡（DC5）/ 台湾自动组及通用代理
- `🔔 Apple 推送`：Apple APNs 推送（`push.apple.com`、`push-apple.com.akadns.net`、`17.0.0.0/8`）专用策略组，默认走 `🇭🇰 香港自动`（可随时切回 `DIRECT` 或日本/新加坡/美国）；走代理时需关闭 ProjectClash VPN 设置中的「排除 APNs 路由」
- `🍎 Apple`：默认选 `🍎 Apple 自动`，优先直连；Apple 测试地址连接失败时依次回退香港、日本、美国自动节点。也可手动选直连、美国、香港或通用代理。`captive.apple.com` 与国区 iCloud 固定直连，不受切区影响
- `🤖 AI 服务`：默认选 `🤖 AI 自动`（日本 / 新加坡 / 台湾 / 美国 / 英国回退），支持下滑锁定单节点
- `🌐 Google 服务`：Google / Google APIs / Gemini / FCM 推送统一出口，默认 `🇺🇸 美国自动`，支持切换日/新/台/英自动组或直接下滑锁定单个节点
- `🪐 反重力`：Gemini Antigravity 后端、OAuth 登录及 WebRTC TURN/STUN 通道（`*.turns.goog`、`stun.l.google.com` 与 Google TURN 专用 `/24` 网段）的独立策略组，默认跟随 `🌐 Google 服务`；已拦截 Google TURN/STUN 的 UDP 流量，强制走并行建立的 `TCP 3478` / `TLS 443` 高速 TCP 通道
- `♾️ Meta`：Meta Muse / Meta AI / Facebook 独立策略组，默认走 `🇺🇸 美国自动`（可选日本 / 新加坡 / 英国 / 加拿大 / 澳大利亚或跟随 AI / 通用代理），与 ChatGPT/Claude/Gemini 互不干扰
- `🎬 流媒体`：综合媒体（已完整包含 Netflix、Disney+、YouTube）及 Netflix IP 规则走香港 / 日本 / 新加坡 / 美国 / 台湾节点
- `🎵 TikTok`：TikTok 独立策略组（默认 `🇯🇵 日本自动`，可选台湾 / 美国 / 新加坡 / 英国 / 韩国，排除香港），覆盖 `tiktok.mrs` 及 `byteoversea.com` / `ibytedtos.com` / `ibyteimg.com` 等字节海外域名，不波及国内抖音 `snssdk.com`
- `🛡 广告拦截`：`REJECT` 开启，`DIRECT` 关闭；统一管理远程 `ads.mrs`（去广告模块不再重复加载）
- `hosts`、`dns`、`sniffer` 与连接保活：通过 `hosts` 预解析 DoH 域名避免重连冷启动延迟；关闭 `ipv6` / `dns.ipv6`、启用 `cache-algorithm: arc` 与 `profile` 持久化；开启 `unified-delay`、`tcp-concurrent` 与 `keep-alive-idle: 15` / `keep-alive-interval: 15`；`nameserver` 统一加密 DoH 并通过 `nameserver-policy` 将 `rule-set:cm-private` 与 `captive.apple.com` 定向走 `system`；`fake-ip-filter` 覆盖局域网、NTP/STUN 与国内四大运营商本机号码一键登录域名；非内网 QUIC（UDP 443）通过单条规则统一回落 TCP HTTPS；`sniffer` 覆盖 TLS `443/5349/8443` 并跳过 `+.push.apple.com`、`+.push-apple.com.akadns.net`
- 各地区自动组为 `url-test`，测速目标 `https://www.gstatic.com/generate_204`（`expected-status: 204`），每 300 秒按需（`lazy: true`）检查、超时 5000 ms、连续失败 2 次自动切换、容差 150 ms，并自动排除公告/免费/3x+ 高倍率节点
- `url-test` 衡量的是测速目标的响应延迟，**不是下载带宽、稳定性或 AI 地区解锁保证**
- Apple 组覆盖 `cm-apple-cn` 规则集及 `apple.com`、`apple.com.cn`、`icloud.com`、`itunes.com`、`mzstatic.com`、`cdn-apple.com`；自动组每 600 秒按需（`lazy: true`）检测 `https://apps.apple.com/` 的连通性，超时后按直连、香港、日本、美国的顺序回退。它无法判断某款美区 App 是否可下载；直连可用但需要美区出口时，手动选 `🇺🇸 美国自动`。切换后需重新发起 App Store 下载。应用可用地区仍受 Apple 账号的国家或地区限制。

## 修改与验证

修改 `rules/ClashRules.yaml` 后，运行：

```bash
python -m pip install pyyaml
python scripts/validate.py
```

GitHub Actions 会自动运行同样的结构检查。它无法替代 iOS 真机验证或检查远程 MRS 文件是否下载成功。

变更建议：优先一次只改一类（地区分组、AI 分流、广告、DNS），记录变更及回归结果到 [`CHANGELOG.md`](CHANGELOG.md)。

## 安全

**不要提交**机场订阅 URL、节点密码、UUID、访问密钥、完整导出的含凭据 YAML。请将节点订阅与本规则仓库分离；敏感内容应先撤销或更换。

此仓库的规则集文件通过 URL 引用第三方维护的 MRS 数据，实际内容及更新由第三方维护。

## HTTPS 去广告模块

模块清单和聚合关系见 [`docs/MODULES.md`](docs/MODULES.md) 与 [`modules/manifest.yaml`](modules/manifest.yaml)。

支持一个聚合链接一次性导入全部模块：

[`modules/All-HTTPS-AdBlock.stoverride`](modules/All-HTTPS-AdBlock.stoverride)

`https://raw.githubusercontent.com/Anc9/ios-clash-rules/main/modules/All-HTTPS-AdBlock.stoverride`

修改 HTTPS 模块后，除了结构校验，还应运行：

```bash
python scripts/check_aggregate.py
python scripts/test_module_matchers.py
```

聚合模块包含去广告和全部 App Rewrite，并试验性处理米家 `home.mi.com` 的两个开屏 `openingBanner` 接口，以及什么值得买的 `app-api.smzdm.com/util/loading` 开屏和 `homepage-api.smzdm.com/v3/home` 首页响应。开屏响应会把展示时间推迟到 2040 年并关闭 `is_show_ad`，首页响应会移除顶部 banner、红包组件和标记为广告的信息流项。使用聚合模块时不要再同时启用下面的独立模块；独立模块适合单独排查某个 App。

去广告规则合并为一个模块；单个 App 的 Rewrite 独立启用。

### 域名广告拦截

[`modules/Domestic-AdBlock.stoverride`](modules/Domestic-AdBlock.stoverride)

`https://raw.githubusercontent.com/Anc9/ios-clash-rules/main/modules/Domestic-AdBlock.stoverride`

负责国内常见 App 的精确广告域名拦截（远程 `ads.mrs` 统一由 `ClashRules.yaml` 的 `cm-ads` 管理，避免在 iOS 重复加载）。

### 单个 App Rewrite

| 模块 | 作用 |
| --- | --- |
| [`Bilibili-AppRewrite.stoverride`](modules/Bilibili-AppRewrite.stoverride) | 哔哩哔哩开屏响应和 CDN |
| [`Weibo-AppRewrite.stoverride`](modules/Weibo-AppRewrite.stoverride) | 微博开屏、信息流广告和仅保留热搜的发现页 |
| [`Goofish-AppRewrite.stoverride`](modules/Goofish-AppRewrite.stoverride) | 闲鱼开屏 JSON |
| [`Taobao-AppRewrite.stoverride`](modules/Taobao-AppRewrite.stoverride) | 淘宝开屏和广告 JSON |
| [`QQNews-AppRewrite.stoverride`](modules/QQNews-AppRewrite.stoverride) | 腾讯新闻开屏 JSON |
| [`JD-AppRewrite.stoverride`](modules/JD-AppRewrite.stoverride) | 京东开屏 JSON |
| [`Xiaohongshu-AppRewrite.stoverride`](modules/Xiaohongshu-AppRewrite.stoverride) | 小红书信息流广告响应 |

每个 App Rewrite 模块只处理自己的域名和响应。当前已扩展哔哩哔哩动态/直播、闲鱼页面推荐、京东开屏、微博信息流广告过滤和发现页热搜保留，以及小红书发现页信息流广告过滤。微博发现页会保留“微博热搜”，并移除榜单、同城、超话、常看的人、热门话题和热门视频模块。可以单独启用；需要 HTTPS 解密的条目要求证书状态为 Ready。遇到误杀时只关闭对应 App 模块，再根据 Activity 日志调整。

## 规则集来源

本仓库的路由结构和策略组由本仓库维护；远程 MRS 规则集来自 [DustinWin/ruleset_geodata](https://github.com/DustinWin/ruleset_geodata)，使用其 [mihomo-ruleset 发布文件](https://github.com/DustinWin/ruleset_geodata/releases/tag/mihomo-ruleset)。

当前引用的 13 个规则集：

| 文件 | 用途 |
| --- | --- |
| `private.mrs` / `privateip.mrs` | 私有网络域名与 IP |
| `apple-cn.mrs` / `microsoft-cn.mrs` | 苹果中国、微软中国 |
| `ai.mrs` / `ads.mrs` | AI 服务、广告域名 |
| `media.mrs` / `netflixip.mrs` | 综合流媒体域名与 Netflix IP |
| `tiktok.mrs` | TikTok 域名 |
| `proxy.mrs` / `cn.mrs` | 国外域名、国内域名 |
| `telegramip.mrs` / `cnip.mrs` | Telegram IP、国内 IP |

每个规则集设置为每 24 小时检查一次，具体内容和更新节奏由上游项目维护。

## License

MIT License，详见 [`LICENSE`](LICENSE)。
