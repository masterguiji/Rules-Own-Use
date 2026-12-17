# GEMINI.md — Rules-Own-Use 仓库维护规范

本文件为 AI Agent（Antigravity / Gemini CLI / Jules 等）操作本仓库时的强制行为准则。执行任何修改、校验或提交前，必须先完整遵循以下约束。

---

## 1. 公开仓库与零敏感信息红线（最高优先级）

本仓库为客户端（Shadowrocket 等）直接拉取 Raw 订阅链接使用，**必须始终保持 Public（公开）状态**。

- **严禁建议将仓库设为 Private**，也不得引入需要鉴权才能读取的外部规则路径。
- **严禁向本仓库任何文件写入或提交敏感凭据**，包括但不限于：
  - 服务器公网 IP、个人代理域名、入站端口、节点订阅 URL
  - UUID、密码、Reality PublicKey / PrivateKey / ShortId、WireGuard 密钥、API Token
  - 个人隐私信息、路由器后台密码、完整未脱敏的路由器配置文件
- **路由器配置脱敏红线**：`config/` 目录下的 OpenWrt / Passwall 2 配置文件**仅允许保留 `config shunt_rules`（分流规则）区块**。如在待提交内容或历史文件中检测到 `config nodes`、`config subscribe_list`、`vless://`、`vmess://`、`ss://`、`trojan://` 等字样，**必须立即中止提交并向用户发出高危告警**。

---

## 2. 仓库目录结构

> 注：操作前请先扫描实际目录树；如仓库新增或重命名了文件，请在确认后同步更新本节。

| 路径 | 用途 | 格式要求 |
| :--- | :--- | :--- |
| `config-shadowrocket` | Shadowrocket 主配置文件 | 标准 INI 风格，单节点直出架构 |
| `USA-SS.list` | 自定义美国本土银行、券商、FICO 征信、报税及反欺诈/KYC 规则集 | 纯 `DOMAIN-SUFFIX,<domain>` |
| `Direct-Custom.list` | 自定义强制直连规则集（微软常规流量、美国移民局/签证/政府缴费及加拿大/VFS 签证中心） | 纯 `DOMAIN-SUFFIX,<domain>`（严禁在行尾附加 `,DIRECT`） |
| `config/passwall2` | OpenWrt Passwall 2 脱敏分流规则（可选维护） | 仅限 UCI `config shunt_rules` 区块 |
| `.github/workflows/health-check.yml` | GitHub Actions 每日定时巡检与提交校验工作流 | YAML（异常时通过 GitHub 原生邮件告警） |
| `GEMINI.md` | 本仓库维护与安全约束文档 | Markdown（严禁包含任何敏感信息） |

---

## 3. 网络架构与不可违背的约束

- **单节点架构**：仅面向单一美国出口节点（服务端已配置 WARP 出口分流），客户端统一使用 `PROXY` 策略，底部以 `FINAL,PROXY` 兜底。
  - **禁止**引入多节点机场 `[Proxy Group]`（如 `HongKong`、`Singapore`、`url-test` 等策略组）。
- **核心保障场景**：
  - **重度高频**：Google / Google Drive、Gemini / Gemini Notebook（原 NotebookLM）、Google Antigravity、Pixomi、美区 Apple ID / Apple TV+、Netflix、美国本土金融（银行、信用卡、券商、FICO 与三大征信局、税务及反欺诈/KYC 基础设施）
  - **偶用场景**：Claude、OpenAI、其余北美流媒体（Disney+、HBO / Max、Hulu、Peacock、Paramount+、Prime Video、Spotify US 等）与社交/开发工具（GitHub、Telegram、Twitter、Facebook）；偶用服务的非直连衍生域（自然落入 `FINAL,PROXY`）无需主动增补，遵循零无谓改动原则
- **明确排除项（禁止擅自添加）**：
  - **不启用去广告规则**：不要添加 `Reject.list` 或任何广告拦截列表。
  - **不代理微软常规流量**：不要添加 `Microsoft.list` 走 `PROXY`；在 `FINAL,PROXY` 架构下，通过纯域名 `OneDrive.list` 与 `Direct-Custom.list`（含微软核心 `DOMAIN-SUFFIX`）显式 `DIRECT`（置于 `AI.list`、`Github.list` 之后），保持 Office / OneDrive / 系统更新直连，同时保证 GitHub 与 Copilot/AI 仍走美区代理。
  - **不将苹果服务导向香港或国内 CDN**：不要把 `AppleServers.list` 指向香港组，不要在 `[Host]` 中写入金山 CDN（`ks-cdn.com`）劫持 App Store。
  - **不破坏 Apple Intelligence 分流**：不要把 `sequoia.apple.com`、`sequoia.siri.apple.com`、`seed-sequoia.siri.apple.com` 加入 `skip-proxy`。

---

## 4. 分文件技术规范

### 4.1 `config-shadowrocket`
- **`[General]` 防泄漏基线（必须保留）**：
  - `ipv6 = false`、`prefer-ipv6 = false`
  - `hijack-dns = *:53`、`block-quic = all-proxy`、`udp-policy-not-supported-behaviour = REJECT`
  - `dns-fallback-system = false`、`dns-direct-system = false`、`dns-direct-fallback-proxy = false`
  - `dns-server` 与 `fallback-dns-server` 保持纯 IP 字面量国内双厂商 DoH（`https://223.5.5.5/dns-query, https://1.12.12.12/dns-query` 与 `https://223.6.6.6/dns-query, https://120.53.53.53/dns-query`），既避免域名型 DoH 引导延迟，也避免 `1.1.1.1` 在国内超时/无中国 ECS 导致的 CDN 误绕路，且不回退至 `system` DNS
  - `always-real-ip` 必须保留 Netflix（`*.prod.cloud.netflix.com`、`appboot.netflix.com`、`*-appboot.netflix.com`）与 `stun.l.google.com`
- **上游规则源规范**：
  - 细粒度海外业务规则优先使用 `Repcz/Tool` 的 `X` 分支，链接统一写为标准 Raw 直链格式：`https://raw.githubusercontent.com/Repcz/Tool/refs/heads/X/Shadowrocket/Rules/<Name>.list`（避免 `github.com/.../raw/...` 的 302 重定向）。
  - Google CN 端点防 `GEOIP,CN` 泄漏使用 `Loyalsoldier/surge-rules` 的 `release/google.txt`（`DOMAIN-SET`，每 12 小时从 `v2fly/domain-list-community` 自动构建），与 `Repcz` `Google.list` 互补。
  - 禁止回退到已停更的 `blackmatrix7/ios_rule_script`。
- **规则顺序与 Fake-IP 保护（严格遵守）**：
  1. 顶部核心兜底 `DOMAIN-SUFFIX`（仅收纳上游遗漏、防 `GEOIP,CN` 泄漏或压制直连冲突的少量核心域，保持内联不另拆独立 `RULE-SET`，已被前置 `RULE-SET`/`DOMAIN-SET` 覆盖的域不重复写入）：NotebookLM / Gemini Notebook（`notebooklm.google`、`notebooklm.google.com`、`notebook.google`、`notebook.google.com`、`labs.google`）；Google / Firebase 补齐（`app-analytics-services.com`、`app-analytics-services-att.com`、`goog`、`firebase.io`、`firebase.dev`、`firebase.com`、`firebaseapp.com`、`firebaseio.com`）；Copilot / AI（`copilot.microsoft.com`、`copilot.cloud.microsoft`、`copilot.com`、`copilot.ai`、`pixomi.ai`）；北美流媒体及 CDN（`hulu.com`、`hulustream.com`、`huluim.com`、`peacocktv.com`、`paramountplus.com`、`cbsivideo.com`、`cbsaavideo.com`、`pplusstatic.com`、`max.com`）
  2. 自定义美国金融规则（`USA-SS.list`）
  3. 核心海外 AI / Google（`Google.list` + `DOMAIN-SET` `Loyalsoldier/google.txt`）/ 苹果美区 / 流媒体 / 音乐 / Telegram / GitHub（全部 `PROXY`，不引入重型 `Proxy.list`，其余低频海外站点由底部 `FINAL,PROXY` 兜底）
  4. 微软常规流量与自定义纯域名直连（`OneDrive.list` + `Direct-Custom.list`；全部为纯域名规则、无任何 IP/GEOIP，不触发本地 DNS；必须位于 `AI.list`/`Github.list` 之后）
  5. IP / DNS 泄漏检测域名（`PROXY`）
  6. 国内直连与局域网规则（`Direct.list`、`DOMAIN-SUFFIX,cn,DIRECT`、`Lan.list`、`GEOIP,CN,DIRECT`）——**必须排在全部 `PROXY` 规则之后**，禁止提前触发本地 DNS 解析污染 Fake-IP；当前采用轻量化架构不挂载 `ChinaDomain.list`，**根据实际使用情况，若后续发现部分中国境内 App 出现绕路变慢或异常，可考虑在 `GEOIP,CN,DIRECT` 前加回 `ChinaDomain.list`（或按需增补单条直连规则）**
  7. `FINAL,PROXY`
- **`[URL Rewrite]`**：保持严格正则转义与边界（如 `^https?://(www\.)?g\.cn(?:/|$)`）；为保障银行 App 安全不开启 `[MITM]`。

### 4.2 `USA-SS.list` 与 `Direct-Custom.list`
- **格式统一**：仅使用两列 `DOMAIN-SUFFIX,<lowercase-domain>`（严禁在规则集文件内写第三列 `,PROXY` / `,DIRECT`），保持 LF（`\n`）换行，无尾随空格。
- **严禁冗余**：已有父域名 `DOMAIN-SUFFIX,example.com` 时，禁止再添加 `DOMAIN,www.example.com` 或 `DOMAIN-SUFFIX,login.example.com` 等子域名。
- **保留风控与资产域名**（`USA-SS.list`）：维护时不得误删大行静态资源 CDN 及反欺诈/KYC/征信域名（如 `chasecdn.com`、`bac-assets.com`、`wellsfargomedia.com`、`aexp-static.com`、`online-metrix.net`、`threatmetrix.com`、`iesnare.com`、`iovation.com`、`kount.net`、`cardinalcommerce.com`、`withpersona.com`、`socure.com`、`fico.com`、`myfico.com`、`chexsystems.com`、`lexisnexis.com` 等）。
- **保留微软常规与登录/缴费配套域名**（`Direct-Custom.list`）：统一维护微软常规直连域名（不含 `OneDrive.list`，因 Shadowrocket 不支持规则集嵌套）以及美国移民局/签证/政府直连域名；须同步保留 `atlasauth.b2clogin.com`（ATLAS 登录认证）与 `pay.gov`（官方缴费网关），避免主站直连而登录/支付走代理触发 WAF 拦截。
- **多端兼容**：保持干净格式，确保去掉 `DOMAIN-SUFFIX,` 前缀后即可直接粘贴至 OpenWrt Passwall 2 使用。

### 4.3 `config/passwall2`（如存在）
- **文件脱敏与格式**：仅包含标准 UCI `config shunt_rules` 区块，严禁写入非 UCI 文本头、`config global*` 或 `config nodes`。
- **双端同步约束**：`USBanks` 必须与 `USA-SS.list` 保持 100% 同步；`Direct` 必须完整包含 `Direct-Custom.list` 的全部域名（微软常规 + 移民/签证/政府直连）。
- **分流顺序与协议约束（严格遵守）**：
  1. 规则顺序固定为：`USAI` → `USTV` → `USBanks` → `AppleUpdate` → `USA` → `HongKong` → `Direct` → `QUIC`
  2. `AppleUpdate`（`geosite:apple-update`）**必须排在 `USA`（`geosite:apple`）之前**并绑定 `_direct`，防止苹果系统更新域名被 `geosite:apple` 截胡
  3. `QUIC`（`udp/443` → `_blackhole`）**必须排在 `Direct` 之后**，且前置代理规则（`USAI`/`USTV`/`USBanks`/`USA`/`HongKong`）设为 `network 'tcp'`，避免误杀国内直连 QUIC，同时阻断海外代理 QUIC 回退 TCP
  4. 所有 `geosite:` 标签必须严格兼容最新 `Loyalsoldier/v2ray-rules-dat` 与 `v2fly/domain-list-community`（例如使用 `geosite:anthropic`、`geosite:google-gemini`、`geosite:apple`、`geosite:apple-update`、`geosite:onedrive`，不使用失效标签）
- **路由器端配套运行基线（仅在路由器本地 UCI / LuCI 维护，严禁写入本仓库）**：
  - **嗅探覆盖目标**：开启 `passwall2.@global_xray[0].sniffing_override_dest='1'`（及 sing-box 的 `sniff_override_destination='1'`），避免 `routeOnly: true` 导致远端服务端基于域名的 WARP 出口分流失效或直连污染 IP
  - **DNS 与 IPv6 防泄漏**：在无公网 IPv6 环境下（`ip -6 addr show scope global` 输出为空）固定 `passwall2.@global[0].direct_dns_query_strategy='UseIPv4'`；若宽带下发了公网 IPv6，需在 LAN 关闭 RA/DHCPv6 下发或启用 `ipv6_tproxy='1'`
  - **分流绑定与节点参数**：在分流总节点中绑定 `AppleUpdate='_direct'`、`QUIC='_blackhole'`；`raw + xtls-rprx-vision` 节点关闭冲突的 `xmux` 并开启 `utls='1'`（`fingerprint='chrome'`）；仅在服务端部署正规 CA 证书且域名与 SNI 一致时才关闭 `tls_allowInsecure`（自签证书严禁关闭）
  - **多台同构路由器同步策略**：系统、节点及设备 ACL 完全一致时，直接导出/恢复 Passwall 2 备份即可（完整包含 `global`、DNS 策略、嗅探参数与全部分流规则）；若备用路由器存在独立节点或设备 ACL，则在终端用兼容 BusyBox `ash` 的 UCI 脚本仅替换 `shunt_rules`（先自动备份原配置，替换后跑 `uci show passwall2` 语法校验，失败自动回滚），恢复后统一检查 `geosite.dat` 版本与 `ip -6 addr show scope global` 状态。

---

## 5. Agent 标准校验流程（每次修改前/后必跑）

在沙盒终端修改文件后，提交 Commit 或创建 PR 前必须依次执行以下检查：

1. **敏感信息扫描（必须通过）**：
   ```bash
   grep -rnE '(config[[:space:]]+nodes|config[[:space:]]+subscribe_list|vless://|vmess://|trojan://|ss://|PrivateKey|PublicKey|ShortId|[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12})' . --exclude-dir=.git --exclude-dir=.github --exclude=GEMINI.md
   ```
   *要求*：必须无任何匹配输出（退出码为 1）。

2. **远程 `RULE-SET` / `DOMAIN-SET` 链接连通性校验**：
   ```bash
   grep -E '^(RULE-SET|DOMAIN-SET),' config-shadowrocket | grep -oE 'https://[^, ]+' | sort -u | while read -r url; do
     code=$(curl -sSL -o /dev/null -w '%{http_code}' --max-time 15 "$url")
     echo "$code $url"
   done
   ```
   *要求*：所有链接均返回 `200`；如出现 `404` 或超时，先核实上游分支是否更名或停更，再提出替代方案。

3. **自定义规则集（`USA-SS.list` / `Direct-Custom.list`）语法、重复与换行校验**：
   ```bash
   for f in USA-SS.list Direct-Custom.list; do
     grep -n $'\r' "$f" || true
     grep -vnE '^(#|$|DOMAIN-SUFFIX,[a-z0-9.-]+$)' "$f" || true
     grep -E '^DOMAIN-SUFFIX,' "$f" | sort | uniq -d
   done
   ```
   *要求*：全部检查均无异常输出。

4. **规则顺序与防 `GEOIP,CN` 泄漏校验**：
   确认 `config-shadowrocket` 中 `OneDrive.list` 与 `Direct-Custom.list` 位于 `AI.list` / `Github.list` 之后，且 `Direct.list`、`DOMAIN-SUFFIX,cn,DIRECT`、`Lan.list` 与 `GEOIP,CN,DIRECT` 的行号全部大于最后一条 `PROXY` 规则的行号（`FINAL,PROXY` 除外）；如变更上游规则源或核心列表，须结合 `v2fly/domain-list-community` 核心分类差集与阿里 DoH 中国大陆 ECS（`223.5.5.0/24`）实测，确认无新增 `GEOIP,CN` 直连泄漏。

5. **`config/passwall2` 脱敏、顺序与双端同步校验**：
   确认 `config/passwall2` 仅包含 `config shunt_rules` 区块、`AppleUpdate` 位于 `USA` 之前、`QUIC` 位于 `Direct` 之后，`USBanks` 与 `USA-SS.list` 100% 一致，且 `Direct` 完整包含 `Direct-Custom.list` 的全部域名。

---

## 6. 提交与交付规范

- **默认采用 PR 或先展示 Diff 供人工确认**，未经明确授权不要直接向 `main` 分支强制推送（Force Push）。
- 汇报改动时保持简洁：先给结论，再按“高优先级修复 / 域名增补 / 清理优化”列出变更摘要及上述 5 项校验结果。
