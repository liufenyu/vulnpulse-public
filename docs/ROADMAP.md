# VulnPulse Public Roadmap

This roadmap outlines what is live today and what we are exploring next. Community feedback directly shapes our priorities — feel free to upvote or open a request in [Issues](https://github.com/liufenyu/vulnpulse-public/issues) or [Discussions](https://github.com/liufenyu/vulnpulse-public/discussions).

---

## Shipped (Live in Production)

- [x] **4 Authoritative Upstream Feeds**: NIST NVD API 2.0, OSV.dev / GitHub Advisory (GHSA), CISA KEV & FIRST EPSS, and JPCERT/CC & MyJVN
- [x] **95,000+ Indexed Advisories** with fast full-text search and multi-dimensional filtering
- [x] **84+ Canonical Product Registry Rules** using CPE 2.3 prefixes, PURL coordinates, and negative exclusion filters (~98.4% plugin noise reduction)
- [x] **11 Global & Regional Notification Channels** (Email, Slack, Teams, Discord, LINE, Chatwork, LINE WORKS, Feishu/Lark, DingTalk, WeCom, Generic HMAC Webhook)
- [x] **10-Minute Burst Coalescing** & **Material Escalation Re-Alerting** (KEV addition, JPCERT alert, Critical jump)
- [x] **Trilingual Interface** (`en` / `ja` / `zh`) with responsive mobile layouts and slide-over preview drawer

---

## Next Up (In Exploration / Planned)

- [ ] **Expanded Canonical Product Registry (150+ Stacks)**: More cloud-native, database, DevSecOps, and AI/LLM infrastructure rules driven by community requests
- [ ] **SBOM / Lockfile Import**: Upload `package.json`, `composer.json`, `requirements.txt`, `go.mod`, or `pom.xml` to auto-generate a Stack Profile in one click
- [ ] **Public RSS / Atom & JSON Feeds**: Subscribe to filtered stack advisories directly from feed readers and internal dashboards
- [ ] **Incident Management Integrations**: Native adapters for PagerDuty, Jira, Linear, and Telegram
- [ ] **Weekly Executive Digest Templates**: Summarized weekly vulnerability posture reports per Stack Profile

---

## Want to Influence the Roadmap?

- Missing a product or runtime? [Request a Product Tag](https://github.com/liufenyu/vulnpulse-public/issues/new?template=product-tag-request.yml)
- Need another alert destination? [Request a Notification Channel](https://github.com/liufenyu/vulnpulse-public/issues/new?template=channel-request.yml)
- Have a workflow idea? [Open a Feature Request](https://github.com/liufenyu/vulnpulse-public/issues/new?template=feature-request.yml)
