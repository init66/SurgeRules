# SurgeRules

面向 [Surge](https://nssurge.com/) 的代理分流 `RULE-SET` 规则集，覆盖 **Apple（美区）**、**Discord**、**Google**、**GitHub**、**OpenAI**、**Telegram** 六个生态。项目只包含规则文件，不包含 Surge 主配置、策略组或订阅脚本。

> **核心原则：全覆盖，不泄漏。**
> 上述服务的访问链路（域名、直连 IP、自有 ASN）都必须有规则兜底；宁可适当扩大匹配范围，也不让流量绕过规则直连。共享基础设施造成的“过度匹配”是有意取舍，已在各 `.list` 文件头及本文件“已知取舍”中注明，可按需裁剪。

- 最近维护：2026-12-28
- 规则总数：4097（apple 1659 / discord 48 / github 283 / google 1115 / openai 934 / telegram 58）

## 目录

| 文件 | 覆盖服务 | 规则数 | 说明 |
| --- | --- | ---: | --- |
| [apple.list](apple.list) | Apple（美区 / US Apple ID） | 1659 | App Store、iCloud、Music、TV+、News、Pay、Find My、Siri、Maps 等全生态 |
| [discord.list](discord.list) | Discord | 48 | 主域、API、Gateway、CDN/媒体、Cloudflare/GCP 语音、活动/Quest、状态页、商店、支持与历史域名 |
| [github.list](github.list) | GitHub 及附属服务 | 283 | 主域、CDN、S3 资产、Copilot、Packages、Codespaces、Actions 产物 |
| [google.list](google.list) | Google 全生态 | 1115 | Google / YouTube / Gemini / Antigravity / AI Studio / NotebookLM / Firebase / Cloud / Android / Chrome / Workspace / Ads / Waymo 等 |
| [openai.list](openai.list) | OpenAI 全生态 | 934 | OpenAI / ChatGPT / Sora / Codex / API / 语音 / 登录 / 支付 / 遥测 |
| [telegram.list](telegram.list) | Telegram 及官方生态 | 58 | Telegram / Web / API / CDN / Telegraph / Fragment / TON 内置功能 / 语音与聊天 |
| [README.md](README.md) | — | — | 项目说明与维护约定（本文件） |

## 使用方式

在 Surge 主配置的 `[Rule]` 段引用：

```ini
[Rule]
# ... 其他规则
RULE-SET,apple.list,🍎 Apple
RULE-SET,discord.list,💬 Discord
RULE-SET,google.list,🌐 Google
RULE-SET,github.list,🐙 GitHub
RULE-SET,openai.list,🤖 OpenAI
RULE-SET,telegram.list,✈️ Telegram
# ... FINAL,DIRECT 等
```

- 本地引用：`RULE-SET,apple.list,策略名`（相对主配置的路径，或使用绝对路径）。
- 远程引用：`RULE-SET,https://raw.githubusercontent.com/init66/SurgeRules/main/github.list,策略名`。
- 规则集只负责“匹配”，最后一个字段的策略名由主配置决定，请替换为实际策略组或 `PROXY` / `DIRECT`。
- 建议将 `🍎 Apple` 指向美区或低延迟策略组（Apple Music、TV+、News 等对区域敏感）；Discord、Google、OpenAI、GitHub、Telegram 按实际出口需求选择策略组。
- Surge 按顺序匹配、命中即停。不同规则集之间存在交叉（尤其是 Google 的 `DOMAIN-KEYWORD,google`、Apple 的 Akamai 规则、GitHub Codespaces 共享域名、OpenAI 的第三方基础设施、Discord 的 Cloudflare/GCP 语音网段与关键词兜底、Telegram 的 Fragment/TON 与历史裸 IP），请结合主配置中的其他规则集调整先后顺序。

### Surge 规则类型限制

- `USER-AGENT`：仅对明文 HTTP 生效；HTTPS 需要开启 MITM 才能看到 UA。未开启 MITM 时这些规则不会命中。
- `PROCESS-NAME`：仅 Surge Mac 生效；Surge iOS 会忽略。
- `IP-CIDR` / `IP-CIDR6` / `IP-ASN`（均带 `no-resolve`）：只匹配直连 IP 的连接，不为域名请求触发本地 DNS 解析；域名流量由上方域名规则覆盖。
- 若浏览器启用 HTTP/3（QUIC）导致个别域名规则未命中，可在 Surge 中确认 QUIC/SNI 识别能力，或在浏览器侧关闭 HTTP/3；这属于客户端/Surge 匹配能力问题，不是规则缺失。

## 维护原则

1. **全覆盖优先**：每个服务的域名、直连 IP 以及自有 ASN（如有）都要有规则；新增服务或新增依赖时，先补规则，再评估误伤范围。
2. **官方数据优先**：以服务方官方清单为准（GitHub `meta`、Google `goog.json`、OpenAI `chatgpt-voice.json` 与 allowlist、Apple 上游规则、Discord 上游清单、Telegram 官方 CIDR 与客户端源码），ASN / 地址归属用 RIPEstat、ARIN / RIPE RDAP 等注册与路由数据核对；社区规则只作交叉参考。
3. **域名优先，IP/ASN 兜底**：域名规则覆盖常规访问；`IP-CIDR` / `IP-CIDR6` 覆盖官方公布的入口与自有地址段；`IP-ASN` 覆盖服务方自有 ASN，防止新增网段漏配；服务方无自有 ASN 时不强加 `IP-ASN`，避免误伤承载方其他客户。`DOMAIN-KEYWORD` 仅在能明确归属该服务时使用（如 `github`、`productionresultssa`、`openai`、`google`、`discord`）。
4. **一切 IP 类规则必须带 `no-resolve`**：避免 DNS 解析泄漏，也避免规则匹配触发额外解析。
5. **宽规则必须可见**：共享基础设施或大范围规则要单独分组、写明原因与范围；不得悄悄加入未注释的宽规则。
6. **文件头与本文档同步**：每次变更更新文件头的维护日期、数据来源和规则计数，并同步本文件的统计与变更记录。
7. **变更前备份、变更后校验**：先备份或使用版本控制；每次修改后按下方“校验清单”逐项检查，服务覆盖不得出现缺口。
8. **只改规则文件**：本项目不负责 Surge 主配置、策略组、MITM 配置或外部订阅转换；除非明确需要，不新增无关文件。

## 各文件覆盖策略与已知取舍

### apple.list

- **来源**：blackmatrix7/ios_rule_script 的 `Apple_All_No_Resolve`（上游 2026-10-28）+ 人工补充（`.apple` 顶级域、Akamai 别名、Apple 子公司域名、macOS 专属进程规则）。
- **组成**：DOMAIN-SUFFIX 1557、DOMAIN 9、DOMAIN-KEYWORD 7、IP-CIDR 10、IP-CIDR6 3、IP-ASN 5、USER-AGENT 23、PROCESS-NAME 45。
- **ASN**：714（Apple Engineering）、1036（Apple Retail）、1042（Apple CDN）、6185（Apple Austin）、63707（Apple CN），作为直连 IP 的兜底。
- **已知取舍**：
  - 含较宽的 `DOMAIN-SUFFIX,akadns.net` 及 `apple.com.edgekey.net` 等 Akamai 相关规则。若担心误伤其他 Akamai 客户，可删除 `akadns.net` 后缀规则（关键词规则仍可兜底）。
  - Apple 部分流量经由 Akamai 等第三方 CDN，只能靠域名/关键词规则识别，无法用 Apple ASN 覆盖。
  - 域名与区域无关；美区服务体验由所选策略出口决定。如希望中国区 Apple 直连，可将 `*.cn` / `apple.com.cn` 等单独拆分到其他策略。

### discord.list

- **来源**：blackmatrix7 `Discord.list`（上游 2025-06-06）+ v2fly `domain-list-community` 的 `data/discord` + Delitefully/DiscordLists `domains.md`；逐条 DNS / RDAP 与归属核实（2026-12-28）。IP 分配来自 RIPE RDAP/WHOIS；语音网段来自 2026 年 Discord 语音迁移至 Cloudflare 的公开观测、[Cloudflare Connect 2026 演讲](https://www.cloudflare.com/connect/2026/session/scaling-discords-voice-on-cloudflares-edge/)，以及 2026-12 对 Discord 语音域名的实测解析（584 个 IP）。
- **组成**：DOMAIN-SUFFIX 34、DOMAIN-KEYWORD 1、IP-CIDR 11、IP-CIDR6 2。
- **域名**：Discord 主域、旧版域名、API/Gateway、CDN/媒体代理、邀请/礼物/模板短链、语音信令、活动与 Quest、状态页、官方商店、支持页面、历史彩蛋域名；并补充社区清单中的 `discordsez.com`、`discordvibeapps.com`、`vibeyard.tools`、`daveprotocol.com` 及官方注册的 `discord.fr`。`discord.app`（第三方停放并跳转 `discord.com/app`）与 `discordquests.com`（2026-07 被第三方重新注册、现为 Afternic 停放）不列为官方后缀，仅会被 `DOMAIN-KEYWORD,discord` 兜底匹配。
- **自有地址段**：Discord Inc. 在 RIPE 的 `66.22.192.0/18`、`195.62.89.0/24`、`2a0e:5940::/29`；Discord Netherlands B.V. 的 `188.244.120.0/24`、`2a11:4cc0::/29`。后三个当前未宣告，为防未来启用后泄漏一并收录。`66.22.192.0/18` 的 IPv4 子段由 AS49544（i3D.net）/ Google AS 宣告，`2a0e:5940::/29` 当前由 AS49544 宣告 `/44` 子段；Discord 无自有 ASN，故不使用 `IP-ASN` 规则，以免误伤 i3D.net / Google 的其他客户。
- **语音/视频**：Cloudflare 演讲称约 80% 语音/视频已运行在 Cloudflare，纳入 `104.29.0.0/16`（2026-04-29 起观测）与 `162.159.128.0/19`；其余仍在 Google Cloud，2026-12 实测 584 个语音 IP 分布于 `34.0.0.0/16`、`34.4.0.0/16`、`35.213.0.0/16`、`35.215.0.0/16`、`35.216.0.0/16`、`35.217.0.0/16`，按此 6 个 `/16` 兜底。旧 i3D.net 语音网段（`138.128.136.0/21`、`5.200.14.128/25`）在 2026-12 实测中已不再出现（Discord 亦称 2025-12 已关闭最后一个 bare-metal POP），未收录。
- **已知取舍**：
  - `DOMAIN-KEYWORD,discord` 为兜底规则，会命中 `discord.me`、`discord.io`、`discord.app`、`discordquests.com` 等第三方域名；如不希望代理这些站点可删除该行。`discord.fr` 已由 Discord Netherlands B.V. 官方注册，因此单独以 `DOMAIN-SUFFIX` 收录。
  - `104.29.0.0/16` 与 `162.159.128.0/19` 是 Cloudflare 共享 anycast / Magic Transit 网段；6 个 GCP `/16` 为 Google Cloud 共享网段。它们都会连带匹配同网段的其他客户，已在文件中逐组注明，可按需裁剪。
  - 6 个 GCP `/16` 与 `google.list` 重叠：`google.list` 的 `IP-CIDR,35.208.0.0/12` 与 IP-ASN（15169 / 19527 / 43515 等）也会匹配这些语音 IP。若主配置把 `google.list` 放在 `discord.list` 之前，这部分语音会走 Google 策略而非 Discord 策略；若不想让 Discord 规则匹配 GCP，可删除这 6 行并依赖 `google.list`（但单独使用 `discord.list` 时会漏掉 GCP 语音）。
  - 未纳入 Cloudflare anycast `104.16.0.0/12`：默认只覆盖已观测的 `104.29.0.0/16`；若所在区域 Cloudflare 语音仍有漏匹配，可将该行放宽为 `104.16.0.0/12`（会匹配大量其他 Cloudflare 流量）。
  - IPv6 仅覆盖 Discord 自有分配 `2a0e:5940::/29`；Cloudflare/Google 的共享 IPv6 大段未纳入。

### google.list

- **来源**：blackmatrix7 的 Google / YouTube / Gemini 规则 + 人工补充；IP 段来自官方 `goog.json`（2026-12-27 获取，132 IPv4 + 16 IPv6，全部显式收录）；ASN 经 RIPEstat 核对。
- **组成**：DOMAIN-SUFFIX 908、DOMAIN 7、DOMAIN-KEYWORD 9、USER-AGENT 10、PROCESS-NAME 8、IP-CIDR 132、IP-CIDR6 16、IP-ASN 25。
- **ASN**：15169、36040、43515，以及 Google 自有/关联 ASN（16550、19425、19527、22577、22859、24424、26910、32381、33715、36039、36384、36385、36492、36987、41264、55023、139070、139190、394507、394639、395973、396982）。
- **已知取舍**：
  - 含 `.google` / `.goog` / `.gle` / `.youtube` 品牌顶级域和 `DOMAIN-KEYWORD,google`，覆盖面广但可能命中非 Google 的包含关键词域名。
  - IP-ASN 会连同第三方 GCP 托管地址一起匹配（尤其 396982 等 Google Cloud ASN）；如果不希望代理第三方 GCP 流量，可删除 IP-ASN 段（上方 `goog.json` IP 段和域名规则不受影响）。
  - 官方 `cloud.json`（Google Cloud 客户地址段）未直接逐条收录；如需覆盖 GCP 客户 IP，可另行加入或依赖 IP-ASN。

### github.list

- **来源**：GitHub 官方 `https://api.github.com/meta`（2026-12-27 获取）与官方域名清单。
- **组成**：DOMAIN-SUFFIX 35、DOMAIN 12、DOMAIN-KEYWORD 2、IP-CIDR 227、IP-CIDR6 6、IP-ASN 1（36459）。
- **域名**：核心主域、`ghcr.io`、`git.io`、旗下项目与品牌、CDN/Fastly、历史 S3 资产桶；并按官方 `meta.domains` 补齐：
  - Copilot：`default.exp-tas.com` 及 7 个 `production-copilot-host*.webpubsub.azure.com`；
  - Packages：4 个 `*registryv2prod.blob.core.windows.net`；
  - Codespaces：`azureedge.net`、`microsoft.com`、`msecnd.net`、`visualstudio.com`、`vscode-webview.net`、`windows.net`；
  - Actions 产物/日志：`DOMAIN-KEYWORD,productionresultssa`。
- **IP 段**：官方 `hooks`、`web`、`shared_ingress`、`api`、`git`、`github_enterprise_importer`、`packages`、`pages`、`importer`、`copilot`。
- **已知取舍**：
  - Codespaces 依赖的 6 个 Microsoft/Azure 域名为共享基础架构，范围较宽（尤其 `microsoft.com`、`windows.net`）；若主配置已有独立的 Microsoft/Azure 规则集，可删除这 6 行。
  - 未纳入 `actions`、`actions_macos`、`codespaces` 的 IP 段：它们是 GitHub 侧执行环境/出站使用的 Azure 大段网段，不是访问 GitHub 的入口，且会误伤其他 Azure 服务。GitHub 访问所需的域名与入口 IP 已全部覆盖。
  - `DOMAIN-KEYWORD,github` 为兜底规则，匹配任何包含 `github` 的域名（含 S3 资产桶）。

### openai.list

- **来源**：OpenAI 官方 allowlist 文档（域名清单）+ `https://openai.com/chatgpt-voice.json`（2026-12-11，859 条 `/32`）+ ARIN / BGP 核对的 OpenAI 自有地址段。
- **组成**：DOMAIN-SUFFIX 43、DOMAIN 8、DOMAIN-KEYWORD 2、USER-AGENT 2、IP-CIDR 874、IP-CIDR6 2、IP-ASN 3。
- **自有地址段**：AS232 / AS401518 宣告的 `48.100.128.0/19`、`48.100.255.0/24`、`48.101.196.0/24`–`48.101.205.0/24`、`199.47.142.0/23`，以及 ARIN 直接分配、当前未宣告的 IPv6 `2604:f20::/32`；另有 AS232 宣告的 `2604:f24:8001::/48`。AS401864 暂无宣告前缀，由 IP-ASN 兜底。
- **ASN**：232、401518、401864（均为 OpenAI OpCo）。
- **已知取舍**：
  - 含共享第三方基础设施（Statsig、Stripe、Sentry、WorkOS、Arkose、LiveKit、Intercom、Algolia、LaunchDarkly、Segment、Datadog、Auth0、IdenTrust、SendGrid、Cloudflare challenges、Apple App Attest 等），范围为组件级、可按需裁剪。
  - 官方语音 IP 段共 859 条，已全部覆盖；文件另保留 2 条历史遗留单 IP（`24.199.123.28/32`、`64.23.132.171/32`），当前官方语音清单已不再列出，但为避免旧端点泄漏暂予保留。确认不再需要时可删除。
  - `DOMAIN-KEYWORD,openai`、`DOMAIN-KEYWORD,chatgpt` 为兜底规则；`ai.com` 已非 OpenAI 所有，不收录。

### telegram.list

- **来源**：Telegram 官方 CIDR 清单 <https://core.telegram.org/resources/cidr.txt>（2026-12-28 核对，9 个 IPv4 + 5 个 IPv6 全部收录）；ASN 与自有/专用网段经 RIPE Stat、RIPE RDAP 核对；域名与客户端行为核对 Telegram 官方源码（iOS `OpenUrl.swift`、Android `MessagesController.java`、Desktop 钱包与 TON Explorer）及 blackmatrix7、AdGuard 讨论、证书透明度与 DNS/RDAP。
- **组成**：DOMAIN-SUFFIX 27、IP-CIDR 15、IP-CIDR6 5、IP-ASN 5、PROCESS-NAME 6。
- **ASN**：62041（Telegram Messenger Inc，欧洲）、59930（北美）、62014（亚太）、44907（Telegram CDN）、211157（Telegram-AS，芬兰）。
- **IP 段**：官方 9 条 IPv4（`91.105.192.0/23`、`91.108.4.0/22`、`91.108.8.0/22`、`91.108.12.0/22`、`91.108.16.0/22`、`91.108.20.0/22`、`91.108.56.0/22`、`149.154.160.0/20`、`185.76.151.0/24`）与 5 条 IPv6（`2001:67c:4e8::/48`、`2001:b28:f23c::/48`、`2001:b28:f23d::/48`、`2001:b28:f23f::/48`、`2a0a:f280::/32`）全部收录；另显式收录 Telegram 专用/历史网段 `95.161.64.0/20`（TM-SUBNETS，AS62041 宣告）、`5.28.192.0/21`（TELEGRAM-MESSENGER-INFRA-NET）、`109.239.140.0/24`（历史 TELEGRAM-NETWORK）及 3 条历史/辅助 `/32`（`139.59.210.98/32`、`194.221.250.50/32`、`196.55.216.167/32`）。
- **域名**：Telegram 主域、短链与备用域、CDN、桌面更新、Telegraph/内容托管、Telegram X、竞赛/问卷/评论、DC 回退域 `stel.com`（Android 源码实际使用 `apv3.stel.com`）、开发者平台 `tg.dev`、Mini App 内容域 `usercontent.dev`、官方邮件域 `telegram.supply` 等；`fragment.com`、`ton.org`、`toncenter.com`、`tonviewer.com`、`magic.org` 归入 TON/Fragment 生态分组。
- **已知取舍**：
  - 未使用 `DOMAIN-KEYWORD,telegram`：`telegram.com` 是 Gannett 旗下报纸，`telegram.net` 等也非 Telegram 所有，且含 `telegram` 的第三方/仿冒域名较多；只采用可确认归属的显式后缀，避免大范围误代理。新增官方子域由主域后缀兜底。
  - Fragment/TON 分组并非纯 Telegram Messenger 自有资产：`fragment.com` 是 Telegram 官方指定的 Fragment 市场，`toncenter.com` / `tonviewer.com` 是官方 Desktop 内置钱包与默认 TON Explorer 实际使用的第三方 TON 基础设施，`magic.org` 是 App 内置 `.ton` 网站代理（证书含 `*.t.me.magic.org`）；如不需要 Telegram 钱包/礼物/TON 功能可整组删除。第三方 TON 钱包、dApp 与其他 Explorer 未纳入。
  - 未纳入社区常见的过宽网段 `91.108.0.0/16`、`5.28.192.0/18`（其中 Telegram 实际子分配为 `5.28.192.0/21`）、`2001:b28:f23c::/47`（官方已拆为 `/48`）与 `2a0a:f280::/29`（官方发布更宽的 `/32`）。3 条历史/辅助 `/32` 来自社区规则与公开观测，未逐条证实仍由 Telegram 使用，保留仅为兜底旧端点，确认不再需要时可删除。
  - `telegramdownload.com` 当前解析到域名停放页且非 Telegram 自营 DNS，不收录；`telegram.com` 为非 Telegram 所有的报纸网站，不收录。
  - 不覆盖 Nicegram / Swiftgram / iMe / Nekogram / Nagram 等第三方客户端及其专用 API 域名；这些客户端的 Telegram 消息链路仍会被 Telegram IP/ASN 覆盖。
  - `PROCESS-NAME` 仅 Surge Mac 生效，macOS 官方客户端实际进程名为 `Telegram`；`Telegram.exe`、`telegram-desktop` 及 Android 包名保留用于跨平台参考，Surge iOS 会忽略。

## 数据来源

| 数据 | 来源 | 用途 |
| --- | --- | --- |
| GitHub IP 与域名 | <https://api.github.com/meta> | github.list |
| Google 官方 IP 段 | <https://www.gstatic.com/ipranges/goog.json> | google.list |
| OpenAI 网络建议与域名 allowlist | <https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps> | openai.list |
| OpenAI ChatGPT Voice IP 段 | <https://openai.com/chatgpt-voice.json> | openai.list |
| Apple 上游规则 | <https://github.com/blackmatrix7/ios_rule_script> | apple.list |
| Google / YouTube 上游参考 | <https://github.com/blackmatrix7/ios_rule_script> | google.list |
| Discord 上游规则与域名清单 | <https://github.com/blackmatrix7/ios_rule_script>、<https://github.com/v2fly/domain-list-community>、<https://github.com/Delitefully/DiscordLists> | discord.list |
| Discord IP 分配与 ASN 核对 | <https://rdap.db.ripe.net/>、<https://stat.ripe.net/> | discord.list |
| Discord 语音迁移与网段观测 | <https://www.cloudflare.com/connect/2026/session/scaling-discords-voice-on-cloudflares-edge/>、<https://github.com/vernette/rulesets/issues/5>、<https://github.com/legiz-ru/mihomo-rule-sets/issues/27>、<https://github.com/Dushnilin/tachyon-lists/issues/7>、<https://github.com/ordo-systems/keen-proxy/issues/87>、<https://github.com/123jjck/cdn-ip-ranges> | discord.list |
| Telegram 官方 CIDR 清单 | <https://core.telegram.org/resources/cidr.txt> | telegram.list |
| Telegram 官方客户端与内置钱包端点 | <https://github.com/TelegramMessenger/Telegram-iOS>、<https://github.com/DrKLO/Telegram>、<https://github.com/telegramdesktop/tdesktop> | telegram.list |
| Telegram 上游参考 | <https://github.com/blackmatrix7/ios_rule_script>、<https://github.com/AdguardTeam/AdGuardVPNCLI/issues/154> | telegram.list |
| ASN 与地址归属 | <https://stat.ripe.net/>、<https://rdap.arin.net/>、<https://rdap.db.ripe.net/> | apple / discord / google / github / openai / telegram |
| OpenAI 自有 IP 核对参考 | <https://github.com/27Aaron/ProxyRules/issues/15> | openai.list |

官方数据会持续变化，维护时以最新拉取结果为准。

## 更新维护流程

1. **拉取官方数据**：GitHub `meta`、Google `goog.json`、OpenAI `chatgpt-voice.json` 与 allowlist 文档、Apple 上游规则、Discord 上游规则与域名清单/语音网段观测、Telegram 官方 `cidr.txt` 与官方客户端源码；必要时用 RIPEstat / RIPE RDAP / ARIN 核对新增 ASN 与网段归属。
2. **对比差异**：找出官方新增/下线的域名与网段，确认服务归属；不要直接删除仍可能有旧连接使用的规则，先评估是否为历史遗留。
3. **更新规则文件**：新规则加入对应分组并注明来源；调整 IP 段时同步更新 `IP-CIDR` / `IP-CIDR6` / `IP-ASN` 计数；保持文件以换行结尾。
4. **校验**：按下方“校验清单”检查语法、重复、`no-resolve`、文件头计数以及官方数据覆盖率，确保整体零缺口。
5. **同步文档**：更新各文件头的维护日期、来源与规则数，并更新本文件“最近维护”、规则总数、文件清单和变更记录。
6. **提交/保存**：如使用 Git，提交前检查 diff；单次变更只动相关规则与文档，不顺手重构无关内容。

## 校验清单

- [ ] 非注释行均为合法 Surge 规则类型，字段完整。
- [ ] `IP-CIDR` / `IP-CIDR6` 网段合法且版本匹配；`IP-ASN` 为纯数字。
- [ ] 所有 `IP-CIDR` / `IP-CIDR6` / `IP-ASN` 都带 `no-resolve`。
- [ ] 文件内无重复规则；`DOMAIN-SUFFIX` 不以 `www.` 开头。
- [ ] 文件以换行结尾。
- [ ] 文件头声明的规则计数与实际一致；本 README 的统计与实际一致。
- [ ] GitHub：`meta.domains` 的全部域名、以及入口类 IP 分类（`hooks`、`web`、`shared_ingress`、`api`、`git`、`github_enterprise_importer`、`packages`、`pages`、`importer`、`copilot`）覆盖率为 100%（`actions`、`actions_macos`、`codespaces` 出站网段按约定排除）。
- [ ] Google：`goog.json` 的全部 148 个网段（132 IPv4 + 16 IPv6）均有对应规则。
- [ ] OpenAI：`chatgpt-voice.json` 当前全部 IP 均有对应规则；OpenAI 自有地址段（含未宣告的 `2604:f20::/32`）均显式收录。
- [ ] Apple：上游 `Apple_All_No_Resolve` 的域名规则无遗漏（`www.*` 后缀改为更宽的主后缀不算缺失）。
- [ ] Discord：blackmatrix7 / v2fly / Delitefully 清单中的官方域名无遗漏；Discord Inc. 与 Discord Netherlands B.V. 的全部 5 个 RIPE 分配（`66.22.192.0/18`、`195.62.89.0/24`、`188.244.120.0/24`、`2a0e:5940::/29`、`2a11:4cc0::/29`）及当前语音网段（Cloudflare `104.29.0.0/16`、`162.159.128.0/19`；GCP 6 个 `/16`）均收录；未将非官方的 `discord.app` / `discordquests.com` 作为官方域名后缀收录，`discord.fr` 已官方收录。
- [ ] Telegram：官方 `cidr.txt` 的 9 个 IPv4 + 5 个 IPv6 网段全部收录；5 个自有 ASN（62041、59930、62014、44907、211157）全部收录；官方域名、`stel.com`、`tdesktop.com`、Telegraph 与 Fragment/TON 端点均已覆盖；未使用会误伤 `telegram.com` 的 `DOMAIN-KEYWORD,telegram`。

快速检查命令：

```bash
# 各文件规则数（忽略注释/空行）
for f in *.list; do printf '%-14s %s\n' "$f" "$(grep -cvE '^[[:space:]]*(#|;|$)' "$f")"; done

# 所有 IP 类规则必须带 no-resolve
grep -nE '^IP-(CIDR6?|ASN),' *.list | grep -v 'no-resolve' || echo 'OK: all IP rules use no-resolve'

# 完全重复的规则行（忽略注释/空行）
for f in *.list; do grep -vE '^[[:space:]]*(#|;|$)' "$f" | sort | uniq -d; done
```

## 变更记录

| 日期 | 变更 |
| --- | --- |
| 2026-12-23 | 初始规则集生成：apple.list、github.list、google.list、openai.list。 |
| 2026-12-27 | 按官方数据维护：Apple 增加 5 个自有 ASN 并修正 `www.` 后缀；GitHub 按官方 `meta` 刷新 IP 段并补齐 Copilot / Packages / Codespaces / Actions 产物域名，修复文件尾换行；Google 用官方 `goog.json` 全量替换 IP 段、IP-ASN 扩展至 25 条并修正 `www.` 后缀；OpenAI 补入自有地址段与自有 ASN、核对语音 IP 并记录历史遗留 IP；新增本 README。 |
| 2026-12-28 | 新增 discord.list：收录 34 个官方/相关域名、1 条关键词兜底、Discord 自有 IPv4/IPv6 分配（5 个 RIPE 分配）与 Cloudflare/GCP 语音网段（共 48 条）；同步更新 README 统计、来源、已知取舍与校验清单。 |
| 2026-12-28 | 新增 telegram.list：收录 27 个官方及生态域名、Telegram 官方 `cidr.txt` 的 9 个 IPv4 + 5 个 IPv6 网段、3 个自有/专用 IPv4 网段、3 条历史/辅助 `/32` 与 5 个自有 ASN，共 58 条；同步更新 README 统计、来源、已知取舍与校验清单。 |

## 非目标

- 不包含 Surge 主配置、策略组、脚本或订阅转换。
- 不覆盖 Apple / Discord / Google / GitHub / OpenAI / Telegram 之外的服务（共享基础设施规则除外，且已注明）。
- 不主动开启 MITM，不修改 Surge 运行环境；规则只提供分流匹配条件。
