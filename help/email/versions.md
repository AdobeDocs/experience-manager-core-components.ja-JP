---
title: コアメールコンポーネントのバージョン
description: コアメールコンポーネントはリリースとして公開されています。
role: Developer, Admin, User
exl-id: 9733659a-641c-4a98-8d10-84e93e0e0a5d
index: false
TQID: https://experienceleague.adobe.com/JREORfJdjLBOw3mP3HKgCXrGNGOW9oUTTRyZr2O2ME8
product_v2:
  - id: c45915cf-e157-4af7-a80d-97b905bcb3a5
    internal-label: Experience Manager Sites
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: e2c1b6d3-bb7e-4fe8-8c72-f7b403298e91
    internal-label: Authoring
  - id: eb3ad9f8-54a2-45f3-abb1-d3976415a718
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73aa5234ac63fa3be99feebce448bb6722513838
workflow-type: tm+mt
source-wordcount: 604
ht-degree: 100%

---

# コアメールコンポーネントのバージョン {#core-components-versions}

メールコアコンポーネントの現在のリリースは 1.3.0 で、オンプレミスと AMS の両方で AEM 6.5 と互換性があります。

要件とインストールについて詳しくは、メールコアコンポーネントの概要ドキュメントの[要件セクション](/help/email/introduction.md#requirements)ならびにメールコアコンポーネントのユーザーガイドドキュメントの[インストールセクション](/help/email/using.md#installing-the-email-core-components)を参照してください。

## リリース履歴と互換性 {#release-history-and-compatibility}

メールコアコンポーネントは、柔軟性を備え、サポートされるすべての AEM バージョンと互換性があるように設計されています。 メールコアコンポーネントのバージョン履歴の完全な詳細[に関しては GitHub を参照してください。](https://github.com/adobe/aem-core-email-components/releases) ただし、メールコアコンポーネントのリリースと、AEM リリースおよび Java バージョンとの互換性の概要を次の表に示します。

| リリース | 説明 | AEM 6.5 | AEM 6.5 LTS | コアコンポーネント | Java | リリース日 |
|---|---|---|---|---|---|---|
| [1.3.0](https://github.com/adobe/aem-core-email-components/releases/tag/core.email.components.reactor-1.3.0) | このリリースでは、埋め込みの jsoup ライブラリがアップデートされています。 | 6.5.14.0+ | - | [2.21.2+](/help/versions.md) | 8、11 | 2024年6月28日（PT） |
| [1.2.2](https://github.com/adobe/aem-core-email-components/releases/tag/core.email.components.reactor-1.2.2) | このメンテナンスリリースでは、セレクターフィルタリングが修正され、`SelectorParseException` が解決され、その他のエラーが修正されました。 | 6.5.14.0+ | - | [2.21.2+](/help/versions.md) | 8、11 | 2023年5月24日（PT） |
| [1.2.0](https://github.com/adobe/aem-core-email-components/releases/tag/core.email.components.reactor-1.2.0) | このリリースでは、Selenium e2e テストが導入され、多くのバグ修正が含まれています。 | 6.5.14.0+ | - | [2.21.2+](/help/versions.md) | 8、11 | 2022年11月29日（PT） |
| [1.0.0](https://github.com/adobe/aem-core-email-components/releases/tag/core.email.components.reactor-1.0.0) | 初めての公開リリースについては、リリースノートを参照してください | 6.5.14.0+ | - | [2.21.2+](/help/versions.md) | 8、11 | 2022年11月29日（PT） |
| [0.18.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.18.0) | 修正 | 6.5.13.0+ |  |  | 8、11 | 2022年9月30日（PT） |
| [0.17.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.17.0) | 修正 | 6.5.13.0+ |  |  | 8、11 | 2022年9月27日（PT） |
| [0.16.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.16.0) | 修正 | 6.5.13.0+ |  |  | 8、11 | 2022年9月14日（PT） |
| [0.14.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.14.0) | iOS の Outlook 用メディアクエリを修正 | 6.5.13.0+ |  |  | 8、11 | 2022年8月8日（PT） |
| [0.13.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.13.0) | ラッパー DIV のパフォーマンス修正、リッチテキスト内のリンクの処理を修正しました。 | 6.5.13.0+ |  |  | 8、11 | 2022年7月27日（PT） |
| [0.11.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.11.0) | セグメント化コンポーネント、HTML インライナー、修正のカスタムセグメントサポート | 6.5.13.0+ |  |  | 8、11 | 2022年7月6日（PT） |
| [0.10.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.10.0) | ページコンポーネント列設定のページポリシー、セグメント化コンポーネントの更新、コードカバレッジの改善を有効にしました。 | 6.5.13.0+ |  |  | 8、11 | 2022年6月15日（PT） |
| [0.9.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.9.0) | タイトルおよびコンテナコンポーネントを修正と更新 | 6.5.13.0+ |  |  | 8、11 | 2022年6月1日（PT） |
| [0.8.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.8.0) | ティーザーコンポーネント、修正およびコードカバレッジの改善を追加しました | 6.5.13.0+ |  |  | 8、11 | 2022年5月19日（PT） |
| [0.7.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.7.0) | 修正 | 6.5.13.0+ |  |  | 8、11 | 2022年5月4日（PT） |
| [0.6.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.6.0) | タイトル、ボタン、エクスペリエンスフラグメントコンポーネントを追加し、ContextHub サポートを追加しました | 6.5.13.0+ |  |  | 8、11 | 2022年4月20日（PT） |
| [0.5.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.5.0) | スタイルインライナーとコンテンツフラグメントコンポーネントを追加しました | 6.5.13.0+ |  |  | 8、11 | 2022年4月7日（PT） |
| [0.4.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.4.0) | URL Externalizer、パーソナライズ機能、セグメント化コンポーネントを追加しました | 6.5.13.0+ |  |  | 8、11 | 2022年3月23日（PT） |
| [0.3.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.3.0) | テキストおよびコンテナコンポーネントを追加し、オーサリング UI を追加し、修正を加えました | 6.5.13.0+ |  |  | 8、11 | 2022年3月9日（PT） |
| [0.2.0](https://github.com/adobe/aem-core-email-components/releases/tag/v0.2.0) | ページコンポーネントと様々な POC による初期プレリリース | 6.5.13.0+ |  |  | 8、11 | 2022年2月24日（PT） |
