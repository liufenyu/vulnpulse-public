<div align="center">

# 🛡️ VulnPulse

**技術スタック特化型の脆弱性・脅威インテリジェンス配信プラットフォーム**

[![ライブポータル](https://img.shields.io/badge/Live%20Portal-vuln--pulse.assistant--box.com-0f766e?style=flat-square)](https://vuln-pulse.assistant-box.com/ja)
[![収録アドバイザリ](https://img.shields.io/badge/収録済み通告-95%2C000%2B-1d4ed8?style=flat-square)](https://vuln-pulse.assistant-box.com/ja/intel)
[![標準製品ルール](https://img.shields.io/badge/標準スタックルール-84%2B-7c3aed?style=flat-square)](https://vuln-pulse.assistant-box.com/ja/guide)
[![通知チャネル](https://img.shields.io/badge/通知チャネル-11%20プラットフォーム-d97706?style=flat-square)](https://vuln-pulse.assistant-box.com/ja/guide)
[![対応言語](https://img.shields.io/badge/UI%20言語-日本語%20%7C%20EN%20%7C%20中文-334155?style=flat-square)](https://vuln-pulse.assistant-box.com/ja)

[English](./README.md) · [简体中文](./README.zh-CN.md) · **日本語**

[🌐 ポータルを開く](https://vuln-pulse.assistant-box.com/ja) · [🔍 95,000+ 件の脆弱性を検索](https://vuln-pulse.assistant-box.com/ja/intel) · [📖 データソース・評価基準](https://vuln-pulse.assistant-box.com/ja/guide) · [🗺️ ロードマップ](./docs/ROADMAP.md) · [🏷️ 製品タグをリクエスト](https://github.com/liufenyu/vulnpulse-public/issues/new?template=product-tag-request.yml)

</div>

---

![VulnPulse トップページとリアルタイム CPE/PURL フィルターストリーム](./assets/screenshots/ja/01-home-ja.png)

## VulnPulse とは？

毎年数万件もの新規 CVE が公開される中、その多くはサードパーティ製プラグインや無関係なエコシステムのノイズです。**VulnPulse** は世界および日本の 4 大公式セキュリティソースから原文通告を継続収集し、本番環境で利用しているランタイム・インフラに該当する脆弱性だけを精密に抽出して、普段使っているチャットツールへタイムリーに通知します。

- **🎯 CPE 2.3 / PURL による高精度ノイズ削減（約 98.4% の誤検知を排除）** — **84 以上の標準製品レジストリルール**により、過去の CPE ベンダー別名（例：`f5:nginx` と `igor_sysoev:nginx`）、PURL パッケージ座標、除外キーワードを組み合わせてサードパーティプラグイン由来のノイズを徹底排除します。
- **📡 4 大公式ソースを原文のまま全量インデックス** — **NIST NVD API 2.0**、**OSV.dev / GitHub Advisory (GHSA)**、**CISA KEV & FIRST EPSS**、**JPCERT/CC & MyJVN** から **95,000 件以上**を収集。AI 翻訳のハルシネーションによる影響バージョンや攻撃条件の誤認を防ぐため、通告本文は公式原文を忠実に保持します。
- **🔔 日本・グローバル・中華圏の 11 通知チャネルに対応** — **LINE Messaging API、Chatwork、LINE WORKS、Slack、Microsoft Teams、Discord、Email、Feishu / Lark、DingTalk、WeCom、汎用 HMAC Webhook** に対応。**10 分間のバースト統合配信**と**重要エスカレーション再通知**（CISA KEV 追加・JPCERT 緊急注意喚起・Critical への昇格時）によりアラート疲れを防止します。
- **🌍 日本語・英語・中国語の完全 3 言語 UI** — フィルター、日付ピッカー、リスクスコア基準、管理画面まですべてネイティブ対応。公開インテリジェンス一覧はログイン不要で閲覧できます。

---

## 4 大公式データソース

| データソース | カバー範囲 | VulnPulse での役割 |
| :--- | :--- | :--- |
| **NIST NVD API 2.0** | グローバル CVE データベース・CPE 2.3 | 基本 CVE 情報、CVSS ベクター、影響バージョン範囲 |
| **OSV.dev / GitHub Advisory (GHSA)** | OSS エコシステム（`npm`, `PyPI`, `Go`, `Cargo`, `Maven`, `Packagist` 等） | PURL パッケージ照合・修正済みバージョンマトリクス |
| **CISA KEV & FIRST EPSS** | 悪用が確認された脆弱性一覧・悪用確率スコア | 悪用中脆弱性の強制通知オーバーライドと優先度判定 |
| **JPCERT/CC & MyJVN** | 日本国内向け緊急注意喚起・脆弱性対策情報 | 国内運用チーム向けの緊急アラート即時配信 |

---

## 対応する 11 の通知チャネル

| 地域 / カテゴリ | 対応プラットフォーム |
| :--- | :--- |
| **日本向け** | `LINE Messaging API` · `Chatwork` · `LINE WORKS` |
| **グローバル** | `Slack` · `Microsoft Teams` · `Discord` · `Email` |
| **中華圏向け** | `Feishu / Lark`（HMAC 署名）· `DingTalk`（`SEC` 署名）· `WeCom` |
| **汎用連携** | `汎用 HMAC Webhook`（SHA-256 署名付き JSON） |

プロジェクトや案件ごとに **Stack Profile（監視プロファイル）** を作成し、対象スタック、最低深刻度しきい値、**CISA KEV / JPCERT 強制通知**、通知先チャネルを柔軟に設定できます。

---

## 画面ツアー

### 公開インテリジェンス一覧とスライドオーバー・プレビュー
**95,000 件以上**の公式通告を全文検索・多軸フィルターで絞り込み、ページやスクロール位置を保ったまま右側のプレビューパネルで素早く一次トリアージできます。

| 公開インテリジェンス一覧 | クイックプレビュー・ドロワー |
| :---: | :---: |
| ![公開インテリジェンス一覧](./assets/screenshots/ja/02-intel-feed-ja.png) | ![プレビュードロワー](./assets/screenshots/ja/03-preview-drawer-ja.png) |

### 2 カラム脆弱性詳細ページとリスクスコアカード
詳細ページ最上部に公式ソースへの直リンクを固定配置し、影響・修正バージョン一覧とともに **CVSS / EPSS / CISA KEV** のリスクスコアカードと関連脆弱性を一覧できます。

| 脆弱性詳細・リスクスコアカード | データソース・評価基準・プラン |
| :---: | :---: |
| ![脆弱性詳細ページ](./assets/screenshots/ja/04-detail-scorecard-ja.png) | ![データソースとプランガイド](./assets/screenshots/ja/05-guide-plans-ja.png) |

### 監視プロファイル管理と 11 チャネル通知ワークベンチ
案件・環境別に監視スタックを管理し、利用言語に合わせたおすすめチャネルからワンクリックで疎通テスト・配信ログ確認まで完結します。

| 監視プロファイル・ダッシュボード | 11 チャネル通知ワークベンチ |
| :---: | :---: |
| ![ダッシュボード](./assets/screenshots/ja/06-dashboard-ja.png) | ![通知チャネルワークベンチ](./assets/screenshots/ja/07-channels-ja.png) |

---

## コミュニティ・フィードバック

> **本リポジトリについて**: VulnPulse は**無料スタータープラン**を備えた**ホスト型 SaaS サービス**です（公開脆弱性一覧はログイン不要で閲覧可能）。本リポジトリは製品紹介、[ロードマップ](./docs/ROADMAP.md)、[変更履歴](./CHANGELOG.md)、およびフィードバック窓口として公開しており、アプリケーションのソースコードは非公開です。

- 🏷️ **[製品・技術スタックタグをリクエスト](https://github.com/liufenyu/vulnpulse-public/issues/new?template=product-tag-request.yml)** — 追加してほしいミドルウェアや AI スタックがあればお知らせください。
- 🔔 **[通知チャネルをリクエスト](https://github.com/liufenyu/vulnpulse-public/issues/new?template=channel-request.yml)** — PagerDuty や Telegram などの連携要望をお待ちしています。
- 🐛 **[不具合・誤検知を報告](https://github.com/liufenyu/vulnpulse-public/issues/new?template=bug-report.yml)** — タグ判定精度や UI の改善にご協力ください。
- 💬 **[Discussions に参加](https://github.com/liufenyu/vulnpulse-public/discussions)** — 質問や運用ノウハウの共有はこちらから。
- 🔐 **[セキュリティポリシー](./SECURITY.md)** — プラットフォーム自体の脆弱性報告手順。

---

*免責事項：VulnPulse は個人開発による独立プロジェクトであり、NIST、CISA、JPCERT/CC とは公式な提携関係にありません。*
