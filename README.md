# my-clash-rules

## TailRemote 连接（2026-12-28）

完整更新 `Clash/rules-dns-fixed.ini` 转换的订阅后，检查生成配置中是否有
`DOMAIN-SUFFIX,ts.net,DIRECT`。所有 `ts.net` 域名使用 Tailscale DNS
`100.100.100.100`，并排除 Fake IP。使用此配置的设备需要连接 Tailscale
才能可靠解析这些域名。原有 IP 网段和其他策略组保持不变。
Clash Verge 的系统代理例外由客户端单独管理。

## 补齐 Antigravity 账号信息接口分流（2026-12-06）

新增精确规则 `DOMAIN,www.googleapis.com` → **AI**，放在远程清单、
进程兜底和通用 Google 规则之前。Antigravity 使用该域名请求
`/oauth2/v2/userinfo` 和 `/oauth2/v3/tokeninfo`；此前它会落到
**节点选择**，可能与已走 AI 的登录、OAuth 和模型接口使用不同节点。

这不是整个 `googleapis.com` 的后缀规则，但其他应用访问
`www.googleapis.com` 的所有路径也会共同改走 AI。
不修改代理组、节点选择、DNS、TUN 或 Claude / OpenAI 的原有规则。
该规则只统一这些接口的策略组，不保证节点可用，也不能保证解决服务端地区资格拒绝。

请更新使用 `Clash/rules-dns-fixed.ini` 的完整转换订阅，确认最终配置出现
`DOMAIN,www.googleapis.com,AI`，且位于通用 Google 规则之前；
在 AI 组选择所需节点后重启 Antigravity，再测试模型列表和实际对话。
若缺少新规则，检查订阅转换服务缓存与本地覆写。本次不刷新本地订阅。

## Google 登录与 Antigravity 统一到 AI（2026-11-24）

本节取代下方历史记录中 Google 登录走“谷歌账号”、OAuth 走“Claude 专属”的说明。
`accounts.google.com`、`ogs.google.com` 和 `oauth2.googleapis.com` 统一走
现有 **AI** 组，与已有 Cloud Code / AI Code、Antigravity 接口使用同一分组选择。
OAuth 仅由 `Antigravity-Auth.list` 定义一次，删除重复的内联规则。
这些是共享 Google 域名，其他应用访问它们也会改走 AI。

不新增或修改代理组；原“谷歌账号”组保留，但不再负责上述两个登录域名。
AI 仍为手动选择具体节点，不增加 DIRECT 或自动地区切换选项。
Claude / OpenAI、STUN、共享验证域名的原有优先级不变；
因此不是所有 Antigravity 进程请求都无条件走 AI，命中更早 Claude 专属规则的仍走该组。
DNS、TUN、国内网站和其他服务分流不变。

更新使用 `Clash/rules-dns-fixed.ini` 的完整转换订阅后，检查生成配置：
三个登录 / OAuth 域名应均指向 AI，OAuth 规则仅出现一次，并在 AI 中选择所需具体节点。
仅更新规则清单不足以改变 INI 的组归属；需留意订阅转换服务缓存及本地覆写。
本次不刷新本地订阅，不验证实际出口或断线阻断，不保证改变 Google 账号地区，
也不构成全机防直连保障。真实出口与客户端断线行为仍需另行验证。

## Google 账号改为节点选择菜单（2026-11-15）

删除此前为 `accounts.google.com` 添加的临时固定 IP 覆盖，不固定 Google
目标 IP，也不修改 DNS 字段或关闭 TLS 证书验证。
`accounts.google.com` 和头像菜单依赖的 `ogs.google.com` 改走新增的
**谷歌账号** 手动选择组，其他域名及原有代理组保持不变。

**谷歌账号** 从 fallback 改为 select，与现有 **节点选择** 的九个选项及
顺序完全一致：自动选择、香港节点、台湾节点、狮城节点、日本节点、
美国节点、韩国节点、手动切换、DIRECT。
不新增“账号手动”或“账号自动备用”，不再按 Google 登录检查结果强制换线路。
原有自动选择、地区组及全局手动切换的定义均不修改。

在谷歌账号中手动选所需地区，或选择手动切换后到原有手动切换组选择具体节点。
地区组和自动选择组内部仍会自动测速换节点；通用测速成功不保证 Google
登录可用。韩国组在当前订阅没有实际节点，会显示 DIRECT，不能视为韩国出口。
DIRECT 是显式直连。复用的地区组及手动切换组与其他服务共享，
修改这些子组的节点会影响其他引用它们的服务。
谷歌账号与节点选择是两个独立的外层选择，选项相同但不会自动同步。

这两个域名由多个 Google 产品共用，因此会影响其他产品的 Google 登录和
账号组件；账号出口可能与 Google 首页不同，地区组或自动组切换时出口也可能变化。
Google 首页、Google OAuth / Cloud Code、Claude、OpenAI、YouTube 等分流不改。
手动节点失效时需要自行更换；即使固定具体节点，服务商也可能改变公网出口 IP。

排查中部分日本 / 新加坡节点访问 Google 首页正常，但 Google 登录测试失败；
洛杉矶、台湾和英国的抽测节点在登录与账号组件入口的连通性测试中成功。
结果随线路状态和测试时间变化，不能归结为“只有美国可以使用 Google 账号”。
这说明通用测速的可用性不能代表账号服务可用；没有代理服务端日志，
不能进一步断言是其 DNS 解析、域名拦截还是服务端路由规则。

本次修改解决选择界面与自动切换行为，不声称修复节点服务端故障，
也不能绕过账号权限或地区限制。已登录头像菜单仍需用户更新订阅后复测。
用户更新使用 `Clash/rules-dns-fixed.ini` 的完整转换订阅后生效。
仅更新规则集不够；更新后应显示 Selector 和九个选项，而不是 Fallback 和全部节点。
如有本地覆写，需确认最终配置没有旧的 Google hosts 条目。

## 最小范围 Claude DNS 试用

`Clash/GeneralClashConfig-DNS.yml` 仅新增五个 `nameserver-policy` 后缀：
`anthropic.com`、`claude.ai`、`claude.com`、`claudeusercontent.com` 和
检测域名 `d.ip.net.coffee`。本轮不调整路由规则或其他 DNS 字段。
命中时，Mihomo 本地解析使用 Cloudflare / Google DoH，
通过 URL 的 `#Claude 专属` 指定该代理组连接。
共享认证、遥测及其他 AI 域名不在本轮保护范围内。

用户在 Mac / Windows 更新使用本仓库基础配置的转换订阅后复测；
如果客户端启用了自定义 DNS 覆写，需先检查实际生成的配置是否保留这些条目。
Claude 专属节点不可用时，这些查询可能失败，影响仅限命中域名。
其他应用查询相同域名也受影响；本轮不保证全机 DNS 不泄露。
`fake-ip` 下部分代理连接会由代理服务器解析域名，此策略不控制服务器端 DNS；
浏览器自行发起的安全 DNS 也不由这些域名策略直接控制。

检测域名的策略用于单独测试，不应把检测页变绿当成所有 Claude 查询均受保护；
也不要求公共 DNS 的递归解析服务器 IP 与代理出口 IP 完全相同。
同步后检查真实 Claude 查询和测试域名的解析链路，再决定是否扩大范围。
原有节点域名解析、直连 DNS、国内 / 局域网 DNS 和 YouTube / 游戏分流保留。

## Claude 优先级与出口检测

整个规则列表的第一、第二条分别精确匹配 `api.anthropic.com` 和
`claude.ai`，均指向 Claude 专属，先于 STUN、进程、通配及通用规则。
这两条即使后面的上游规则集更新或缺失，也不依赖其内容匹配核心目标。

Claude 核心规则、`AI-Dedicated-Supplement.list`、验证域名现在位于
`Antigravity.list` 的 AI 进程兜底之前。即使请求来自 `Antigravity.exe` 或
`language_server.exe`，命中这些目标时也优先走 Claude 专属；
未命中的 Antigravity / Gemini / Copilot 请求仍按原有 AI 规则处理。
Clash 分组在界面上的显示顺序和检测网站的 “AI” 标签不代表匹配优先级。
OpenAI 上游规则的原有位置保持不变，不把其中的 IP / ASN 规则整体前移。

为统一 Claude 检测页面左侧与 Claude 的出口，新增：

- `DOMAIN,2026.ip138.com`：左侧 IP 检测的首选请求。
- `DOMAIN,my.ip.cn`：左侧 IP 检测的备用请求。

两者均走 Claude 专属，其他应用访问这两个域名也会受影响。
按用户要求暂不调整 DNS：没有添加 `1.1.1.1` 整地址规则，
因为它也可能改变 DNS 流量；中间 Cloudflare 检测仍沿用原有分流，
本次不保证其与 Claude 出口一致。DNS 配置文件保持原样。
原有节点选择 / 地区测速、YouTube、游戏等规则和代理组定义保持不变。
其他网站仍可能使用不同出口，不把整个出口检测表的所有服务都归入 Claude。
同一节点的服务端也可能有多出口，以用户同步后的实测为准；
网页请求超时或浏览器拦截不会因为此分流调整就必然消失。

用户自行在 Mac / Windows 更新转换订阅，并保持 Claude 专属选择同一具体节点。
本次修改不刷新本地 Clash，也不添加本地脚本。

## Claude 专属域名补充（2026-10-01）

对照 https://ip.net.coffee/claude/site.html 和 Claude Code 官方网络文档，
仅向 `Clash/AI-Dedicated-Supplement.list` 添加 9 条规则：

- 后缀：`clau.de`、`claudemcpclient.com`、`claudemcpcontent.com`、`statsigapi.net`。
- 精确域名：`anthropic.com.cdn.cloudflare.net`、
  `servd-anthropic-website.b-cdn.net`、`anthropic-com.ghost.io`、
  `browser-intake-us5-datadoghq.com`、`http-intake.logs.us5.datadoghq.com`。

已有 Anthropic / Claude 核心域名及引用规则覆盖的认证、Sentry、Intercom、
Fathom 等不重复添加。未添加全局 NTP、遥测关键词、IP 网段或 ASN 兜底。
INI 引用顺序、代理组、DNS、节点 UDP 选项和本地脚本均不因此改变。

影响与边界：

- 原先命中国外媒体的 Claude MCP 域名及上述三个 CDN / 官网域名，
  在没有更早进程规则命中时改走 Claude 专属；其余新增目标也优先走该组。
- `statsigapi.net` 包含所有子域；两个 Datadog 精确地址也可能被其他应用使用。
  访问相同目标的其他应用会一起改道，不保证仅影响 Claude 进程。
  `events.statsigapi.net` 原本已走 Claude 专属，出口策略保持一致。
- 后续按用户要求调整了优先级：这些补充域名现在先于
  `Antigravity.exe` / `language_server.exe` 进程规则匹配，见上节。
- 新增规则位于 AdsPower 进程规则之前，因此 AdsPower 访问这些特定目标时
  也走 Claude 专属，其他目标继续按原有规则。

验证时成功读取了 INI 引用的全部 29 个规则清单；新增 9 个目标均在
不带进程条件的域名匹配测试中进入 Claude 专属。对旧清单域名、代表性子域
及五种进程场景进行了 78,775 组非新增目标的前后匹配比较，结果一致。
这是静态域名 / 进程检查，不包含实时 IP 解析、GEOIP / ASN 查询、节点性能
或 Mac / Windows 实际运行验证。远程上游规则今后仍可能变化。

由用户在各设备更新使用此 INI 的转换订阅后生效；本次仓库更新不会替用户
刷新本地配置，也不需要添加本地脚本。

## WebRTC / STUN 分流

`Clash/rules-dns-fixed.ini` 将 `stun.cloudflare.com`、`stun.voipstunt.com`、
`stun.l.google.com`、`stun1.l.google.com` 至 `stun4.l.google.com`，
以及检测中出现的 `77.72.169.212/32`、`162.159.207.0/32` 优先分配给
**Claude 专属**，与现有 OpenAI / Claude 规则共用代理组。
IP 规则仅匹配这两个公网地址，不按整个 UDP 协议或通用端口分流。
这些共享 STUN 目标被其他应用使用时也会走该组。

使用方式：

1. 更新使用此 INI 的转换订阅，保持 TUN 开启、规则模式。
2. 在 **Claude 专属** 中选择已验证支持 UDP 的具体节点。
   如需 AI 服务也使用同一出口，在 **AI** 中手动选择同一节点；
   两个分组仍独立选择，不会自动同步。
3. 关闭旧检测标签页及旧 STUN 连接后复测，确认新连接链路为 Claude 专属，
   且检测不到本地公网 IPv4 / IPv6。

这不是完整的 WebRTC 防泄露保证：其他 STUN 服务器、自定义端口和对等连接
不在这些精确规则的覆盖范围内。相同节点也可能对 TCP / UDP 使用不同出口，
最终应以实际检测为准。若新连接仍显示 DIRECT，检查客户端实际生成的规则、
本地覆写和节点 UDP 支持；仅更新本仓库不会自动刷新客户端的运行配置。

排查时还应检查内核 `/proxies` 接口返回的节点及分组 `udp` 标记。
2026-10-01 实测发现所选 VLESS 节点标记为 `udp: false`，尽管 STUN 域名规则
已经加载，规则模式下请求仍直连。在当前订阅扩展脚本中为该具体节点设置
`udp: true` 并重载后，Cloudflare 和 Voipstunt 的 STUN 请求均经 Claude 专属
返回同一代理出口。该节点开关属于客户端/订阅节点配置，本 INI 的域名规则
不会自动开启它；不能将一次测试结果推广为所有节点均支持 UDP。

## Antigravity 分流

`Clash/rules-dns-fixed.ini` 使用以下分流顺序：

1. 出口检测、STUN → **Claude 专属**；
   `accounts.google.com` / `ogs.google.com` → **谷歌账号**；
   Cloud Code / AI Code API 精确域名 → **AI**；
   `Antigravity-Auth.list` 中的共享 Google OAuth → **Claude 专属**。
2. Claude 核心规则、专属补充及验证域名 → **Claude 专属**，优先于进程兜底。
3. `Antigravity.list` → **AI**：其余 Antigravity 域名、生成式 API、更新服务，以及 Windows 进程兜底。
4. 原有 Google 通用规则及其他规则。

`cloudcode-pa.googleapis.com`、`daily-cloudcode-pa.googleapis.com`、
`businessaicode.googleapis.com` 和 `aicode.googleapis.com` 的所有请求均走 AI，
包括登录后的 API 请求；按域名分流无法只区分其中的登录请求。
2026-11-16 补充 `aicode.googleapis.com`，避免 agy 的 AI Code 请求落入通用 Google 分流。
仅修复域名规则遗漏，不保证解决 Google 地区资格拒绝，也不覆盖未识别域名的 IPv6 连接。
`accounts.google.com` 是共享账号登录域名，和头像菜单的 `ogs.google.com`
一起走谷歌账号组，按与节点选择相同的菜单手动选择地区或已有手动切换组；
这也会影响 Claude / Antigravity 等应用打开的 Google 登录页面。
`oauth2.googleapis.com` 仍走 Claude 专属，其他应用访问它也会受影响。
本次不改变 Claude 核心域名、Google OAuth、STUN 或 DNS 配置。
更新转换订阅后，确认生成的首条 `accounts.google.com` 规则指向谷歌账号，
再复测 Google 登录和账号菜单；分流调整不保证节点本身始终可用。
进程兜底使用 `Antigravity.exe` 和 `language_server.exe`；
其他软件使用同名 `language_server.exe` 时也会匹配 AI。

更新使用上述远程配置的转换订阅后，在 Clash 中分别选择两个组的节点。
此仓库不固定具体出口，也不能保证改变账号的地区资格。

## AdsPower 分流

`Clash/rules-dns-fixed.ini` 将 `AdsPower Global.exe` 和 `AdsPowerTool.exe` 的连接
交给 **节点选择**，优先于普通直连规则和中国 IP 直连规则。
前面的专属域名规则及局域网直连规则仍优先匹配；其他进程的分流及代理组不变。

在 AdsPower 中开启“使用系统代理连接代理”，填写本机 Clash 的代理地址和端口。
浏览器环境中保留原有日本代理；Clash 保持规则模式，并为节点选择组选用可用的海外节点。
此规则只处理已经进入 Clash、且能识别所属进程的连接，不会自动接管未进入 Clash 的流量。
