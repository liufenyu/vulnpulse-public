<div align="center">

# 🛡️ VulnPulse

**精准技术栈安全漏洞与威胁情报订阅平台**

[![在线访问](https://img.shields.io/badge/在线访问-vuln--pulse.assistant--box.com-0f766e?style=flat-square)](https://vuln-pulse.assistant-box.com/zh)
[![收录情报](https://img.shields.io/badge/已收录官方通告-95%2C000%2B-1d4ed8?style=flat-square)](https://vuln-pulse.assistant-box.com/zh/intel)
[![产品词典](https://img.shields.io/badge/标准产品规则-84%2B-7c3aed?style=flat-square)](https://vuln-pulse.assistant-box.com/zh/guide)
[![通知渠道](https://img.shields.io/badge/通知渠道-11%20大平台-d97706?style=flat-square)](https://vuln-pulse.assistant-box.com/zh/guide)
[![三语支持](https://img.shields.io/badge/界面语言-中文%20%7C%20日本語%20%7C%20EN-334155?style=flat-square)](https://vuln-pulse.assistant-box.com/zh)

[English](./README.md) · **简体中文** · [日本語](./README.ja.md)

[🌐 立即体验官网](https://vuln-pulse.assistant-box.com/zh) · [🔍 浏览 95,000+ 公开情报](https://vuln-pulse.assistant-box.com/zh/intel) · [📖 数据源与评分指南](https://vuln-pulse.assistant-box.com/zh/guide) · [🗺️ 公开路线图](./docs/ROADMAP.md) · [🏷️ 申请新增技术栈标签](https://github.com/liufenyu/vulnpulse-public/issues/new?template=product-tag-request.yml)

</div>

---

![VulnPulse 首页与实时 CPE/PURL 降噪情报流](./assets/screenshots/zh/01-home-zh.png)

## 为什么做 VulnPulse？

每年全球新增数万条 CVE，其中大量是第三方小众插件、无关生态或低价值噪音。**VulnPulse** 持续全量拉取四大官方权威安全情报源，通过高精度标准产品规则过滤出**与你生产环境技术栈真正相关**的漏洞，并准实时推送到团队日常使用的办公协作群中。

- **🎯 确定性 CPE / PURL 降噪匹配（过滤 ~98.4% 无关噪音）** — 内置 **84+ 标准产品词典规则**（覆盖后端/前端框架、数据库、云原生组件以及 `vLLM`、`Ollama`、`Dify`、`n8n`、`Langflow` 等 AI 基础设施），同时兼容历史 CPE 厂商别名（如 `f5:nginx` 与 `igor_sysoev:nginx`）、PURL 包坐标与负向排除词，精准屏蔽第三方插件误报。
- **📡 四大权威官方源全量原文入库** — 已索引 **95,000+ 条**官方安全通告，完整覆盖 **NIST NVD API 2.0**、**OSV.dev / GitHub Advisory (GHSA)**、**CISA KEV & FIRST EPSS** 以及 **JPCERT/CC & MyJVN**。正文坚持保留上游权威原文，杜绝 AI 翻译幻觉篡改受影响版本区间或触发条件。
- **🔔 11 大国内外与日本主流协作渠道** — 原生支持 **飞书 / Lark（HMAC 加签）、钉钉（SEC 加签）、企业微信、Email、Slack、Microsoft Teams、Discord、LINE、Chatwork、LINE WORKS** 以及 **通用 HMAC Webhook**，内置 **10 分钟突发窗口合并** 与 **重大升级二次告警**（入选 KEV、JPCERT 紧急预警或升至 Critical 时自动再通知）。
- **🌍 严格中 / 日 / 英三语原生界面** — 导航、筛选器、日期选择器、风险评分指南与工作台全面三语本地化，公开情报大厅无需登录即可直接浏览检索。

---

## 四大官方权威情报源

| 情报源 | 覆盖范围 | 在 VulnPulse 中的作用 |
| :--- | :--- | :--- |
| **NIST NVD API 2.0** | 全球 CVE 漏洞库与 CPE 2.3 资产配置 | 核心 CVE 基础数据、CVSS 向量、受影响版本范围 |
| **OSV.dev / GitHub Advisory (GHSA)** | 开源包生态（`npm`、`PyPI`、`Go`、`Cargo`、`Maven`、`Packagist` 等） | 精准 PURL 包坐标匹配与修复版本矩阵 |
| **CISA KEV & FIRST EPSS** | 已知在野利用清单与 30 天利用概率 | 高危在野利用强制直通开关与修复优先级排序 |
| **JPCERT/CC & MyJVN** | 日本官方安全预警与漏洞通告 | 面向对日交付与跨国团队的紧急告警直通 |

---

## 11 大原生通知渠道

| 区域 / 类别 | 支持平台 |
| :--- | :--- |
| **国内常用** | `飞书 / Lark`（HMAC 加签卡片）· `钉钉`（`SEC` 加签）· `企业微信` |
| **日本常用** | `LINE Messaging API` · `Chatwork` · `LINE WORKS` |
| **全球通用** | `Slack` · `Microsoft Teams` · `Discord` · `Email` |
| **自定义集成** | `通用 HMAC Webhook`（SHA-256 签名 JSON 推送） |

每个**技术栈订阅档案（Stack Profile）**均可独立配置关注的技术栈标签、最低严重等级阈值、`CISA KEV` / `JPCERT` 强制直通开关以及绑定的通知渠道。

---

## 产品画面一览

### 公开情报大厅与页内快览抽屉
无需登录即可毫秒级全文检索 **95,000+ 条**官方通告，支持按情报源、标准产品标签、严重等级、KEV 状态与日期范围组合筛选；点击条目直接呼出右侧快览抽屉，返回不丢分页与滚动位置。

| 公开情报大厅 | 页内快览抽屉 |
| :---: | :---: |
| ![公开情报大厅](./assets/screenshots/zh/02-intel-feed-zh.png) | ![页内快览抽屉](./assets/screenshots/zh/03-preview-drawer-zh.png) |

### 双栏漏洞详情页与风险评分卡
详情页顶部置顶官方原文直达链接，清晰呈现受影响/已修复版本矩阵，并在右侧汇总 **CVSS / EPSS / CISA KEV** 风险评分卡与同技术栈关联情报。

| 漏洞详情与风险评分卡 | 情报源、评分标准与套餐说明 |
| :---: | :---: |
| ![漏洞详情与风险评分卡](./assets/screenshots/zh/04-detail-scorecard-zh.png) | ![情报源与套餐指南](./assets/screenshots/zh/05-guide-plans-zh.png) |

### 订阅控制台与 11 渠道工作台
按项目或客户独立管理多个监控档案，按站点语言优先呈现高频协作平台，支持一键连通性测试与推送投递审计日志。

| 订阅监控控制台 | 11 平台通知渠道工作台 |
| :---: | :---: |
| ![订阅控制台](./assets/screenshots/zh/06-dashboard-zh.png) | ![通知渠道工作台](./assets/screenshots/zh/07-channels-zh.png) |

---

## 社区反馈与产品说明

> **仓库说明**：VulnPulse 是一款提供**免费入门套餐**的**托管 SaaS 产品**（公开情报库免登录开放浏览）。本仓库作为 VulnPulse 的公开产品主页、[路线图](./docs/ROADMAP.md)、[更新日志](./CHANGELOG.md) 与社区反馈中心使用，应用源码暂不开源。

欢迎通过以下入口参与共建与反馈：

- 🏷️ **[申请新增产品 / 技术栈标签](https://github.com/liufenyu/vulnpulse-public/issues/new?template=product-tag-request.yml)** — 缺少你常用的框架、数据库或 AI 组件？提交即排期。
- 🔔 **[建议新增通知渠道](https://github.com/liufenyu/vulnpulse-public/issues/new?template=channel-request.yml)** — 需要 PagerDuty、Telegram、Jira 或其他渠道？
- 🐛 **[反馈 Bug 或标签误报](https://github.com/liufenyu/vulnpulse-public/issues/new?template=bug-report.yml)** — 帮我们持续打磨匹配精度与体验。
- 💬 **[加入 Discussions 讨论](https://github.com/liufenyu/vulnpulse-public/discussions)** — 交流漏洞响应与告警实践。
- 🔐 **[安全漏洞披露策略](./SECURITY.md)** — 如何私密反馈平台安全问题。

---

*声明：VulnPulse 为独立开发项目，与 NIST、CISA 及 JPCERT/CC 无官方隶属关系。*
