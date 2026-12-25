<h1 align="center">🛡️ Rikka IP Inspector · 凛花 IP 检测器</h1>

<p align="center">
  <strong>轻量化、完全独立运行的单文件 HTML 多源 IP 质量与风险检测工具</strong><br>
  <em>Lightweight, Zero-Dependency, Single-File HTML Multi-Source IP Quality & Reputation Inspector</em>
</p>

<p align="center">
  <strong>V1.5</strong> · Designed by Rikka ·
  <a href="https://poppypipopapolylrin-prog.github.io/rikka-ip/"><strong>🚀 在线直接使用 / Live Demo</strong></a>
  · 简体中文 / English / 日本語 / 한국어
</p>

> ⭐ **本工具完全开源免费、无广告、无后台、无需 API Key。如果觉得好用，欢迎点击右上角给个免费的 Star 支持一下！**  
> ⭐ **100% Free & Open Source, Zero Ads, Zero Backend, Zero API Keys. If you find it helpful, please give it a free Star!**

---

## ✨ 核心亮点 / Highlights

- **🚀 点开即用 / 零环境零费用**：单个独立 HTML 文件（仅 ~400 KB），无需安装 Python/Node.js、无需部署后端、无需注册账号或申请 API Key，支持浏览器直接在线打开或下载后双击 `file://` 本地运行。
- **⚡ V1.5 全新「凛花工业机能风 (Endfield HUD)」视觉升级**：零圆角工业切角按钮、信号黄 `#FFFA00` + 电光青 `#35CDF5` 语义色体系、硬边建筑错位阴影与细微胶片噪点，深色冷炭黑与浅色混凝土双主题全面统一。
- **🛡️ 内置「防风控环境 & 代理分流全链路体检 (Env Radar)」**：
  - **四路出口 & 分流漏流诊断**：并行实测海外代理 IPv4、国内直连 IP、IPv6 出口（自动抓出 IPv6 抢跑泄露）与 Cloudflare 边缘节点（PoP / HTTP / TLS / WARP）；
  - **WebRTC 真实 IP 泄露探测**：通过浏览器原生 STUN 检测是否绕过代理暴露局域网或真实公网 IP；
  - **浏览器环境 vs 出口 IP 一致度体检**：实时比对时区偏差、语言匹配度、WebGL GPU 渲染器（识别软件虚拟渲染）、本地 Canvas 指纹摘要与自动化标记；
  - **10 组海外与 AI 站点真实连通延迟雷达**，支持一键跳转深度检测当前出口 IP。
- **🌐 14 组实测免密钥公开数据源并行聚合**：
  - **IPQuery**（地理 / ASN / 风险分 / VPN / 代理 / Tor / 机房 / 移动）
  - **Layer3 Intel 开放 API**（IPv4 真假家宽 `residential` / `isp_proxy` / `datacenter_proxy`、同 `/24` C 段代理出口数 `exits_24`、共享特征与路由形态）
  - **RIPEstat**（BGP 广播、CIDR、ASN、RPKI 路由验证与滥用联系）
  - **RDAP（全球五大 RIR）**、**IP Guide**、**IPinfo**、**ipapi.is（免密钥基础字段）**、**ipwho.is**、**FreeIPAPI**
  - **DoH PTR 反向解析**（IPv4 `in-addr.arpa` & IPv6 `ip6.arpa`）
  - **StopForumSpam** + **7 组实时公开 DNSBL 黑名单**（SpamCop / DroneBL / PSBL / UCEPROTECT L1 / S5H / Blocklist.de / Barracuda）
  - **Shodan InternetDB**（被动历史端口/主机名快照，绝不主动扫描目标）
  - **PeeringDB**（官方 ASN 业务类型 `Cable/DSL/ISP` vs `Content` / `NSP`）
- **🐣 默认小白模式 + 专业模式一键切换**：
  - 顶部 **一句话体检结论卡** + 单独列出的 **AI 服务可用性参考**（基于真实网络特征客观评估，不虚构特定平台解锁）；
  - 五维验货画像（真假家宽研判 + 独立类型把握、C 段 `/24` 邻居环境、被动暴露部署、路由稳定与评价把握）。
- **🔢 透明评分 & 极简补充专业库**：
  - 严格透明的权重归一化公式，**失败绝不记 0 分，不足 2 个独立评分源绝不硬凑综合分**；
  - 支持一键跳转 Scamalytics / AbuseIPDB / IPdata / ProxyCheck / CleanTalk / IP2Location，提供小白友好的 **「看一眼填数字」** 与 **「Ctrl+A 整页粘贴自动识别」**（含 IP 一致性核对与模糊标签人工确认）。
- **🌍 4 国语言实时切换**：内置 **简体中文 / English / 日本語 / 한국어** 自由切换。
- **📊 批量对比 · 历史记录 · 竖版分享图**：
  - 支持一次批量检测多达 20 个 IP（可调）并自动去重、排序、筛选、横向对比；
  - 原生 Canvas 绘制 **2x 高清竖版分享图**（含 AI 参考与隐藏 IP 尾段选项，手机长按直接转发微信/QQ群），同时支持 JSON / CSV / Markdown / 纯文本导出与一键复制 **AI 深度追查指令**。

---

## 🚀 快速使用 / Quick Start

1. **在线打开**：直接访问 👉 https://poppypipopapolylrin-prog.github.io/rikka-ip/
2. **离线使用**：下载仓库中的 `index.html`，双击用任意现代浏览器打开即可在本地独立运行。
3. 点击 **「测我当前IP」** 或粘贴任意公网 IPv4 / IPv6（支持从杂乱文本自动提取），点击 **「一键检测」** 即可。

---

## 🔒 隐私声明 / Privacy

- 纯浏览器本地运行，无任何开发者私人服务器、无广告、无行为埋点统计；
- 私有内网地址（如 `192.168.x.x`、`10.x.x.x`、`fc00::/7`）与保留地址仅本地识别，**绝不发送至任何外部接口**；
- 历史记录、收藏与备注仅保存在您自己的浏览器本地，支持一键清除与 JSON 备份导出。

---

## 🙏 致谢 / Acknowledgements

- 本工具的「五维验货（真假家宽、同段 `/24` 环境、评价把握）」研判思路参考了开源项目 [IP-Checkup](https://github.com/johnnyliat/IP-Checkup)。
- 感谢上述各公开网络基础设施与威胁情报平台提供的免费公开查询接口。

> **免责声明**：本工具所有评分、真假家宽倾向、AI 友好度参考及分析文字均由本地规则基于公开网络特征生成，仅供参考，不代表任何特定流媒体、AI 平台或商业服务的实时可用性保证。
