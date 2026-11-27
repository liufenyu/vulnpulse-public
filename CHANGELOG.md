# Changelog

All notable public product milestones for **VulnPulse** (`https://vuln-pulse.assistant-box.com`).

---

## 2026-11 — Precision Ingestion, Scale & 11-Channel Alerting

### Intelligence Database & Precision Tagging
- **Full Raw Upstream Ingestion**: Expanded to **95,000+ indexed advisories** across **NIST NVD API 2.0**, **OSV.dev / GitHub Advisory (GHSA)**, **CISA KEV & FIRST EPSS**, and **JPCERT/CC & MyJVN**, preserving official upstream text verbatim to avoid AI translation distortion of version ranges or exploit conditions.
- **Dual-Dimension Tagging**: Deterministic tagging with both `source` tags (4 official feeds) and `product` tags (**84+ canonical product rules** mapped via CPE 2.3 prefixes, PURL package coordinates, and negative exclusion filters).
- **AI Infrastructure Coverage**: Added curated rules for modern AI runtimes and orchestration stacks including `vLLM`, `Ollama`, `Dify`, `n8n`, `Langflow`, and `OpenClaw`.
- **Sub-Second Full-Text Search**: Fast full-text search with multi-dimensional source, stack, severity, and date filtering.

### Triage Experience & Trilingual UX (`en` / `ja` / `zh`)
- **Context-Preserving Preview Drawer**: Slide-over quick-preview drawer on the advisory feed that preserves pagination, filters, and exact scroll position.
- **Two-Column Advisory Detail & Risk Scorecard**: Top-pinned official upstream reference links, affected/patched version matrices, CVSS / EPSS / CISA KEV risk scorecard, and related advisories by stack and CWE.
- **Strict Trilingual UI**: Native English, Japanese, and Simplified Chinese interface, localized date pickers, risk rubrics, and responsive mobile layouts down to `390px`.

### Subscriptions & 11 Notification Channels
- **Simplified Severity Thresholds**: Unified minimum severity selector per Stack Profile with optional mandatory overrides for **CISA KEV** active exploitation and **JPCERT/CC** emergency alerts.
- **10-Minute Burst Coalescing**: Automatically groups high-volume disclosure bursts (such as Patch Tuesday) to prevent chat alert fatigue.
- **Material Escalation Detection**: Re-notifies subscribed teams when a tracked CVE is added to CISA KEV, receives a JPCERT alert, or escalates to Critical.
- **11 Delivery Platforms**: Email, Slack, Microsoft Teams, Discord, LINE Messaging API, Chatwork, LINE WORKS, Feishu / Lark (HMAC), DingTalk (`SEC` signed), WeCom, and Generic HMAC Webhook.
