# Surge 精细分流通用配置模板

开箱即用的 Surge 5.8+ / Surge 6（iOS / macOS）精细分流配置模板，支持**单入口粘贴机场订阅链接**即可自动完成地区分组与全套防泄露分流。

## 核心特性

1. **零本地 DNS 泄露 & 防 WebRTC 泄露**
   - 严格遵循「全部 Non-IP 规则置于 IP 规则之前 + 全部 IP 规则带 `no-resolve`」规范，未知海外域名 `0` 本地 DNS 查询；
   - 默认严格关闭 IPv6（`ipv6 = false`、`ipv6-vif = disabled`）并拦截海外 WebRTC STUN（`stun` 关键词、UDP `19302-19309`、非国内 `3478/3479/5349`）。
2. **AI 专属防风控分组（`Claude` / `OpenAI`）**
   - 自动排除香港、俄罗斯及机场流量/到期信息节点，手动固定单一干净节点（不自动跳 IP）；
   - 包含 Anthropic 完整域名、NTP 123 时区对齐、ChatGPT / Gemini / Grok / Cursor / Google AI（`jetski-webchannel` / `cloudcode-pa`）全系规则。
3. **Telegram 按官方 DC 精细分流**
   - 拆分 `TG DC5 APAC`（新加坡）、`TG DC1-3 US`（美洲）、`TG DC2-4 EU`（欧洲）与 `Telegram`（含 `iturrit.com`），搭配完整 `always-raw-tcp-hosts` 保障 MTProto 稳定高速。
4. **国内抖音双层分流（与 TikTok 彻底隔离）**
   - `Douyin Media`（仅对纯净媒体域启用 `extended-matching`，绝不触碰泛用 `direct.txt`）优先直连且保留原生 QUIC，刷视频秒开并回收海外裸 IP 媒体流；
   - `Douyin IP` 独立控制主页/评论/发布作品的 IP 属地显示，日常可设为 `DIRECT`，需要时一键切换地区。
5. **Apple 三层精细分流**
   - `Apple Push`（`push.apple.com` 独立代理保推送秒达）；
   - `Apple Proxy`（外区服务 + `sandbox.itunes.apple.com` TestFlight 沙箱）；
   - `Apple`（国内服务、CDN 大文件下载、`ls.apple.com` 定位与 `buy.itunes.apple.com` 正式账单直连）。
6. **原生 QUIC 治理 & 广告防重试刷屏（需 Surge 5.8+ / Surge 6）**
   - 通过 `[General] block-quic = all-proxy` 原生开关自动放行全部直连国内应用（含抖音纯净媒体与苹果国内/CDN）HTTP/3，同时对代理流量毫秒级降级 TCP；
   - 对激进重试广告 SDK 使用 `REJECT-DROP` 静默退避省电，默认关闭公共 Wi-Fi 共享代理（`allow-wifi-access = false`）保障外出安全。

## 快速上手（只需 1 步）

1. 在 Surge 中导入本仓库的 [`Surge.conf`](./Surge.conf)（或下载到本地后导入）；
2. 打开配置文件，找到 `[Proxy Group]` 第一行的 `Subscribe`：
   ```ini
   Subscribe = select, policy-path=https://example.com/replace-with-your-surge-subscription-url, update-interval=86400
   ```
3. 把 `policy-path=` 后面的示例链接替换为你自己的 **机场 Surge 订阅链接**，保存并重载配置即可！所有地区分组（`Hong Kong` / `Singapore` / `Japan` / `USA` / `Taiwan` / `Europe` / `Claude`）会自动从订阅中筛选节点。

## 推荐初始策略组选区

| 策略组 | 推荐选择 | 说明 |
|---|---|---|
| `Claude` / `OpenAI` | 单一干净 SG / JP / US 节点 | 固定同一干净落地，切勿切到香港 |
| `TG DC5 APAC` | `Singapore` | 亚太 DC5 就近加速 |
| `TG DC1-3 US` | `USA`（或 `Hong Kong`） | 美洲 DC1/3，若美线延迟高可改 HK/SG |
| `TG DC2-4 EU` | `Hong Kong`（或 `Europe`） | 欧洲 DC2/4 |
| `Douyin IP` | `DIRECT`（需切属地时选地区） | `Douyin Media` 始终保持 `DIRECT` |
| `Apple Push` | `Singapore` / `Hong Kong` | 极小流量保推送不延迟 |
| `Apple Proxy` | `Hong Kong` | 外区 App Store / TestFlight / 沙箱 |
| `Apple` | `DIRECT` | 下载 CDN / 定位 / 正式付费直连 |

## 鸣谢上游规则项目

- [SukkaW/Surge](https://github.com/SukkaW/Surge)
- [Loyalsoldier/surge-rules](https://github.com/Loyalsoldier/surge-rules)
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
- [cazi-cc/douyin-ip](https://github.com/cazi-cc/douyin-ip)
- [bunizao/TutuBetterRules](https://github.com/bunizao/TutuBetterRules)
