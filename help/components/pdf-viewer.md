---
title: PDF ビューアコンポーネント
description: PDF ビューアコンポーネントを使用すると、PDF ドキュメントを表示できます。
role: Developer, Admin, User
exl-id: deb635f5-2b73-4e7a-9838-3a941e39e898
TQID: https://experienceleague.adobe.com/dCn7o5IjD1PIHN1M6K1btrnLkXk5bKPr8w3DutA1Vbk
product_v2:
  - id: c45915cf-e157-4af7-a80d-97b905bcb3a5
    internal-label: Experience Manager Sites
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: a01bfd36-4ab8-4bf8-9dc0-5b45b890552e
    internal-label: APIs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73aa5234ac63fa3be99feebce448bb6722513838
workflow-type: tm+mt
source-wordcount: 716
ht-degree: 100%

---

# PDF ビューアコンポーネント {#pdf-viewer-component}

コアコンポーネントの PDF ビューアコンポーネントを使用すると、ページに PDF ドキュメントを含めることができます。

{{traditional-aem}}

## 使用方法 {#usage}

コアコンポーネント PDF ビューアコンポーネントは、アセットとして保存された PDF ファイルをページに表示するビューアを埋め込みます。

## バージョンと互換性 {#version-and-compatibility}

このドキュメントでは、PDF ビューアコンポーネントの現在のバージョン（2020年6月にコアコンポーネントのリリース 2.10.0 で導入された v1）について説明します。

コンポーネントのすべてのサポート対象バージョン、コンポーネントの各バージョンと互換性のある AEM バージョン、以前のバージョンのドキュメントへのリンクを次の表に示します。

| コンポーネントのバージョン | AEM 6.4 | AEM 6.5 | AEM 6.5 LTS | AEM as a Cloud Service |
|--- |--- |---|---|---|
| v1 | <br>[リリース 2.17.4](/help/versions.md) 以前と互換性あり | 互換性あり | 互換性あり | 互換性あり |

コアコンポーネントのバージョンとリリースについて詳しくは、[コアコンポーネントのバージョン](/help/versions.md)を参照してください。

## コンポーネント出力のサンプル {#sample-component-output}

PDF ビューアコンポーネントを体験し、その設定オプションや HTML および JSON 出力の例を確認するには、[コンポーネントライブラリ](https://adobe.com/go/aem_cmp_library_pdfviewer_jp)を参照してください。

## 技術的詳細 {#technical-details}

PDF ビューアコンポーネントに関する最新の技術ドキュメントについては、[GitHub](https://adobe.com/go/aem_cmp_tech_pdfviewer_v1_jp) を参照してください。

コアコンポーネントの開発について詳しくは、[コアコンポーネント開発者向けドキュメント](/help/developing/overview.md)を参照してください。

>[!NOTE]
>
>PDF ビューアコンポーネントは、[Adobe のドキュメントサービス API](https://www.adobe.io/apis/documentcloud/dcsdk.html) を利用します。これらのサービスを使用するには、管理者が[コンテキスト対応設定](/help/developing/context-aware-configs.md)をおこなう必要があります。 [この設定の詳細](https://github.com/adobe/aem-core-wcm-components/tree/master/content/src/content/jcr_root/apps/core/wcm/components/pdfviewer/v1/pdfviewer#context-aware-config)については、コンポーネントの技術ドキュメントを参照してください。

## 設定ダイアログ {#configure-dialog}

設定ダイアログでは、ビューアそのものと、ページの訪問者に対するビューアの動作および表示をコンテンツ作成者が定義できます。

### 「設定」タブ {#configuration-tab}

「設定」タブでは、作成者は表示する PDF を定義できます。 パスは、AEM 内のアセットとして定義することも、別のリソースへの絶対パスとして定義することもできます。

![PDF ビューアコンポーネントの編集ダイアログの「設定」タブ](/help/assets/pdf-viewer-edit-configuration.png)

### 「カスタマイズ」タブ {#customize-tab}

「カスタマイズ」タブでは、作成者はビューアで閲覧者が使用できるオプションと、ビューアの表示方法を定義できます。

![PDF ビューアコンポーネントの編集ダイアログの「カスタマイズ」タブ](/help/assets/pdf-viewer-edit-customize.png)

使用できるオプションの数は、選択した「**タイプ**」によって異なります。

* [全画面表示](#full-window) - 表示領域がブラウザー全体にレンダリングされます。 これは、ストレージおよび生産性アプリケーションに最適です。
* [サイズ調整されたコンテナ](#sized-container) - 表示領域がブラウザー全体に表示されます。 これは、ストレージおよび生産性アプリケーションに最適です。
* [インライン](#in-line) - すべての PDF ページが Web ページの行内にレンダリングされます。 これは、閲覧用アプリケーションに最適です。

#### 全画面表示 {#full-window}

表示領域がブラウザー全体にレンダリングされます。 これは、ストレージおよび生産性アプリケーションに最適です。

![PDF ビューアコンポーネントの編集ダイアログの「カスタマイズ」タブの「フルウィンドウ」オプション](/help/assets/pdf-viewer-edit-customize-full.png)

* **デフォルトの表示モード** - ページに合わせたビューアの表示方法
   * エリアに合わせる
   * 幅に合わせる
* **全画面表示** - 有効にすると、ビューアはビューポートの高さと幅を最大にします。
* **注釈ツール** - 有効にすると、注釈ツールを使用できます。
* **左側パネル** - 有効にすると、左側のパネルが表示されます。
* **PDF ダウンロードボタン** - 有効にすると、「ダウンロード」ボタンが表示されます。
* **PDF 印刷ボタン** - 有効にすると、「印刷」ボタンが表示されます。
* **ページコントロール** - ページコントロールの動作を切り替えます。
   * ドッキング
   * ドッキング解除

#### サイズ調整されたコンテナ {#sized-container}

表示領域がブラウザー全体にレンダリングされます。 これは、ストレージおよび生産性アプリケーションに最適です。

![PDF ビューアコンポーネントの編集ダイアログの「カスタマイズ」タブの「サイズコンテナ」オプション](/help/assets/pdf-viewer-edit-customize-sized-container.png)

* **全画面表示** - 有効にすると、ビューアはビューポートの高さと幅を最大にします。
* **PDF ダウンロードボタン** - 有効にすると、「ダウンロード」ボタンが表示されます。
* **PDF 印刷ボタン** - 有効にすると、「印刷」ボタンが表示されます。
* **ページコントロール** - ページコントロールの動作を切り替えます。
   * ドッキング
   * ドッキング解除

#### インライン {#in-line}

すべての PDF ページが Web ページの行内にレンダリングされます。 これは、閲覧用アプリケーションに最適です。

![PDF ビューアコンポーネントの編集ダイアログの「カスタマイズ」タブの「サイズコンテナ」オプション](/help/assets/pdf-viewer-edit-customize-inline.png)

* **PDF ダウンロードボタン** - 有効にすると、「ダウンロード」ボタンが表示されます。
* **PDF 印刷ボタン** - 有効にすると、「印刷」ボタンが表示されます。

## デザインダイアログ {#design-dialog}

PDF ビューアコンポーネントにはデザインダイアログはありません。
