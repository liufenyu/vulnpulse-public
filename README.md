<div align="center">

# 🛡️ VulnPulse

**Precision Security Vulnerability & Tech-Stack Threat Intelligence Platform**

[![Live Portal](https://img.shields.io/badge/Live%20Portal-vuln--pulse.assistant--box.com-0f766e?style=flat-square)](https://vuln-pulse.assistant-box.com/en)
[![Advisories](https://img.shields.io/badge/Indexed%20Advisories-95%2C000%2B-1d4ed8?style=flat-square)](https://vuln-pulse.assistant-box.com/en/intel)
[![Product Rules](https://img.shields.io/badge/Canonical%20Stacks-84%2B-7c3aed?style=flat-square)](https://vuln-pulse.assistant-box.com/en/guide)
[![Channels](https://img.shields.io/badge/Alert%20Channels-11%20Platforms-d97706?style=flat-square)](https://vuln-pulse.assistant-box.com/en/guide)
[![Languages](https://img.shields.io/badge/UI%20Languages-EN%20%7C%20JA%20%7C%20ZH-334155?style=flat-square)](https://vuln-pulse.assistant-box.com/en)

**English** · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md)

[🌐 Open Live Portal](https://vuln-pulse.assistant-box.com/en) · [🔍 Browse 95,000+ Advisories](https://vuln-pulse.assistant-box.com/en/intel) · [📖 Sources & Risk Rubric](https://vuln-pulse.assistant-box.com/en/guide) · [🗺️ Public Roadmap](./docs/ROADMAP.md) · [🏷️ Request a Stack Tag](https://github.com/liufenyu/vulnpulse-public/issues/new?template=product-tag-request.yml)

</div>

---

![VulnPulse Homepage & Live CPE/PURL Filter Stream](./assets/screenshots/en/01-home-en.png)

## Why VulnPulse?

Security and engineering teams are flooded with tens of thousands of new CVEs every year — most of them third-party plugins, unrelated ecosystems, or low-signal noise. **VulnPulse** continuously ingests official advisories from four authoritative global and Japanese feeds, matches them deterministically against the exact runtimes and infrastructure you run in production, and delivers consolidated alerts to the chat tools your team already uses.

- **🎯 Precision Anti-Noise Matching (~98.4% Noise Reduction)** — Powered by **84+ curated canonical product rules** combining `CPE 2.3` vendor/product prefixes (including historical aliases like `f5:nginx` and `igor_sysoev:nginx`), `PURL` package coordinates, and negative exclusion filters that strip out third-party CMS/plugin noise.
- **📡 4 Authoritative Upstream Feeds, Unfiltered & Verbatim** — Continuously indexes **95,000+ advisories** from **NIST NVD API 2.0**, **OSV.dev / GitHub Advisory (GHSA)**, **CISA KEV & FIRST EPSS**, and **JPCERT/CC & MyJVN**. Official upstream descriptions are preserved verbatim so AI hallucinations never distort version ranges or exploit conditions.
- **🔔 11 Global, Japanese & Chinese Notification Channels** — Native alert delivery to **Email, Slack, Microsoft Teams, Discord, LINE, Chatwork, LINE WORKS, Feishu / Lark, DingTalk, WeCom**, and **Generic HMAC Webhook**, backed by **10-minute burst coalescing** and **Material Escalation Re-Alerting** (KEV addition, JPCERT alert, or Critical jump).
- **🌍 Native Trilingual UX (`en` / `ja` / `zh`)** — Full interface, filters, date pickers, risk rubrics, and workspace localized in English, Japanese, and Simplified Chinese, with zero sign-in required to browse the public advisory database.

---

## Authoritative Data Sources

| Source | Coverage | Role in VulnPulse |
| :--- | :--- | :--- |
| **NIST NVD API 2.0** | Global CVE catalog & CPE 2.3 configurations | Core CVE records, CVSS vectors, affected version ranges |
| **OSV.dev / GitHub Advisory (GHSA)** | Open-source ecosystems (`npm`, `PyPI`, `Go`, `Cargo`, `Maven`, `Packagist`, etc.) | Package-level PURL matching & patched version matrices |
| **CISA KEV & FIRST EPSS** | Known Exploited Vulnerabilities & exploitation probability | Active-exploitation override switches & risk prioritization |
| **JPCERT/CC & MyJVN** | Japan-focused emergency alerts & vulnerability notes | Regional emergency overrides for Japan & cross-border teams |

---

## 11 Supported Notification Channels

| Region / Type | Supported Platforms |
| :--- | :--- |
| **Global** | `Slack` · `Microsoft Teams` · `Discord` · `Email` |
| **Japan** | `LINE Messaging API` · `Chatwork` · `LINE WORKS` |
| **China** | `Feishu / Lark` (HMAC signed) · `DingTalk` (`SEC` signed) · `WeCom` |
| **Universal** | `Generic HMAC Webhook` (SHA-256 signed JSON payload) |

Each **Stack Profile** lets you configure an independent technology stack, a unified minimum severity threshold, optional mandatory overrides for **CISA KEV** and **JPCERT/CC**, and your preferred delivery channels.

---

## Product Tour

### Public Advisory Database & Slide-Over Preview
Browse and full-text search **95,000+ advisories** with multi-dimensional filtering (source, canonical stack, severity, KEV status, date range), then inspect any CVE in a context-preserving slide-over drawer without losing your page or scroll position.

| Public Advisory Feed | Slide-Over Quick Preview |
| :---: | :---: |
| ![Public Advisory Feed](./assets/screenshots/en/02-intel-feed-en.png) | ![Slide-Over Preview Drawer](./assets/screenshots/en/03-preview-drawer-en.png) |

### Two-Column Detail Page & Risk Scorecard
Every advisory detail page pins official upstream reference links at the top, pairs them with affected/patched version matrices, and summarizes **CVSS**, **EPSS**, and **CISA KEV** signals in a dedicated Risk Scorecard alongside related advisories.

| Advisory Detail & Risk Scorecard | Data Sources, Rubric & Plans |
| :---: | :---: |
| ![Advisory Detail & Risk Scorecard](./assets/screenshots/en/04-detail-scorecard-en.png) | ![Data Sources & Plans](./assets/screenshots/en/05-guide-plans-en.png) |

### Stack Profiles & 11-Channel Alert Workbench
Organize subscriptions by project, environment, or client team, and bind locale-prioritized notification channels with one-click connectivity tests and delivery audit logs.

| Stack Profiles Dashboard | 11-Channel Notification Workbench |
| :---: | :---: |
| ![Stack Profiles Dashboard](./assets/screenshots/en/06-dashboard-en.png) | ![Notification Channels Workbench](./assets/screenshots/en/07-channels-en.png) |

---

## Community & Feedback

> **About This Repository**: VulnPulse is a **hosted SaaS platform** with a **Free Starter tier** (and no login required to browse the public advisory database). This repository serves as the public product hub, [Roadmap](./docs/ROADMAP.md), [Changelog](./CHANGELOG.md), and community feedback tracker. Application source code is private.

We welcome community requests and bug reports:

- 🏷️ **[Request a Product / Stack Tag](https://github.com/liufenyu/vulnpulse-public/issues/new?template=product-tag-request.yml)** — Missing a runtime, database, framework, or AI stack? Let us know.
- 🔔 **[Request a Notification Channel](https://github.com/liufenyu/vulnpulse-public/issues/new?template=channel-request.yml)** — Need PagerDuty, Telegram, Linear, or another destination?
- 🐛 **[Report a Bug or Tag False Positive](https://github.com/liufenyu/vulnpulse-public/issues/new?template=bug-report.yml)** — Help us keep matching precision sharp.
- 💬 **[Join Discussions](https://github.com/liufenyu/vulnpulse-public/discussions)** — Share your alerting setup or ask questions.
- 🔐 **[Security Policy](./SECURITY.md)** — How to report security issues privately.

---

*Disclosure: VulnPulse is an independent project with no official affiliation with NIST, CISA, or JPCERT/CC.*
