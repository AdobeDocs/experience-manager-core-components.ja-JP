---
title: ダウンロードコンポーネント
description: コアコンポーネントのダウンロードコンポーネントを使用すると、ダウンロードオプションをページ上に作成できます。
role: Developer, Admin, User
exl-id: 48e7ade0-b849-4d1f-b836-51196e5ac507
TQID: https://experienceleague.adobe.com/76bcM5gBp5F-6Va3ChbowPwmDZ-icOkn0biazWgmCbs
product_v2:
  - id: c45915cf-e157-4af7-a80d-97b905bcb3a5
    internal-label: Experience Manager Sites
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: e2c1b6d3-bb7e-4fe8-8c72-f7b403298e91
    internal-label: Authoring
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73aa5234ac63fa3be99feebce448bb6722513838
workflow-type: tm+mt
source-wordcount: 770
ht-degree: 100%

---

# ダウンロードコンポーネント{#download-component}

コアコンポーネントのダウンロードコンポーネントを使用すると、ダウンロードオプションをページ上に作成できます。

{{traditional-aem}}

## 使用方法 {#usage}

コアコンポーネントのダウンロードコンポーネントを使用すると、ダウンロードオプションとその関連アセットをページに含めることができます。

* ダウンロードオプションのプロパティは、[設定ダイアログ](#configure-dialog)で選択できます。
* ダウンロードコンポーネントのデフォルト設定は、[デザインダイアログ](#design-dialog)で定義できます。

## バージョンと互換性 {#version-and-compatibility}

このドキュメントでは、ダウンロードコンポーネントの現在のバージョン（2022年2月にコアコンポーネントのリリース 2.18.0 で導入された v2）について説明します。

コンポーネントのすべてのサポート対象バージョン、コンポーネントの各バージョンと互換性のある AEM バージョン、以前のバージョンのドキュメントへのリンクを次の表に示します。

| コンポーネントのバージョン | AEM 6.4 | AEM 6.5 | AEM 6.5 LTS | AEM as a Cloud Service |
|--- |--- |---|---|---|
| v2 | - | 互換性あり | 互換性あり | 互換性あり |
| [v1](v1/download.md) | 互換性あり | 互換性あり | - | 互換性あり |

コアコンポーネントのバージョンとリリースについて詳しくは、[コアコンポーネントのバージョン](/help/versions.md)を参照してください。

## コンポーネント出力のサンプル {#sample-component-output}

ダウンロードコンポーネントを体験し、その設定オプションや HTML および JSON 出力の例を確認するには、[コンポーネントライブラリ](https://adobe.com/go/aem_cmp_library_download_jp)を参照してください。

## 技術的詳細 {#technical-details}

ダウンロードコンポーネントに関する最新の技術ドキュメントについては、[GitHub](https://adobe.com/go/aem_cmp_tech_download_v2_jp) を参照してください。

コアコンポーネントの開発について詳しくは、[コアコンポーネント開発者向けドキュメント](/help/developing/overview.md)を参照してください。

## 設定ダイアログ {#configure-dialog}

設定ダイアログでは、ダウンロードアイテムそのものと、ページの訪問者に対するダウンロードアイテムの動作および表示をコンテンツ作成者が定義できます。

![ダウンロードコンポーネントの編集ダイアログの「アセット」タブ](/help/assets/download-edit-asset.png)

### 「アセット」タブ {#asset-tab}

ダウンロードアセットの選択は、[画像コンポーネント](image.md)の機能とよく似ており、同じく AEM の DAM を利用しています。

* **アセットをダウンロード**
   * [アセットブラウザー](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/sites/authoring/fundamentals/environment-tools.html?lang=ja)からアセットをドロップするか、「**参照**」オプションをタップすると、ローカルファイルシステムからアップロードできます。
   * 現在選択されている画像を選択解除するには、「**クリア**」をタップまたはクリックします。
   * アセットエディターで&#x200B;**アセットのレンディションを管理**&#x200B;するには、「[編集](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/assets/manage/manage-digital-assets.html?lang=ja)」をタップまたはクリックします。

### 「プロパティ」タブ {#properties-tab}

![ダウンロードコンポーネントの編集ダイアログの「プロパティ」タブ](/help/assets/download-edit-properties.png)

* **タイトル** - ダウンロードアイテムのヘッドラインとして表示されます。
   * **DAM アセットからタイトルを取得** - タイトルに DAM アセットのタイトルが自動的に入力されます。
* **説明** - ダウンロードアイテムを説明するサブヘッドラインとして表示されます。
   * **DAM アセットから説明を取得** - 説明に DAM アセットの説明が自動的に入力されます。
* **アクションテキスト** - ダウンロードアイテムのアクションテキストとして表示されます。
   * このフィールドは、ファイルシステムからアセットをアップロードする場合には必須です。
   * **インライン表示** - 指定した&#x200B;**アクションテキスト**&#x200B;がインライン表示されます。
* **ID** - このオプションを使用すると、HTML 内および[データレイヤー](/help/developing/data-layer/overview.md)内のコンポーネントの一意の識別子を制御できます。
   * 空白のままにした場合、一意の ID が自動的に生成されます。生成された ID は結果のページを調べることで確認できます。
   * ID を指定した場合、作者はその ID が一意であることを確認する必要があります。
   * ID を変更すると、CSS、JS、およびデータレイヤーのトラッキングに影響を与える可能性があります。

### 「スタイル」タブ {#styles-tab-edit}

![ダウンロードコンポーネントの編集ダイアログの「スタイル」タブ](/help/assets/download-edit-styles.png)

ダウンロードコンポーネントでは、AEM [スタイルシステム](/help/get-started/authoring.md#component-styling)をサポートしています。

ドロップダウンを使用して、コンポーネントに適用するスタイルを選択します。 編集ダイアログでの選択項目は、コンポーネントツールバーから選択した項目と同じ効果があります。

ドロップダウンメニューを使用するには、[デザインダイアログ](#design-dialog)でこのコンポーネントのスタイルを設定する必要があります。

## デザインダイアログ {#design-dialog}

デザインダイアログでは、ダウンロードコンポーネントの使用時にコンテンツ作成者に提供されるオプションをテンプレート作成者が定義できます。

### 「プロパティ」タブ {#properties-tab-design}

![ダウンロードコンポーネントのデザインダイアログ](/help/assets/download-design.png)

* **ファイルシステムからのアップロードを許可** - コンテンツ作成者が自分のローカルファイルシステムからアセットをダウンロードアセットとしてアップロードできるようにします。
   * デフォルト値はオフです。
* **タイトルタイプ** - ダウンロードコンポーネントのタイトルに使用する HTML 要素。
   * 値が選択されていない場合、デフォルト値は H3 です。
* **ファイルサイズを表示** - アセットのファイルサイズがダウンロードコンポーネントに表示されます。
   * デフォルト値はオンです。
* **ファイル形式を表示** - アセットのファイル形式がダウンロードコンポーネントに表示されます。
   * デフォルト値はオンです。
* **ファイル名を表示** - アセットのファイル名がダウンロードコンポーネントに表示されます。
   * デフォルト値はオンです。

### 「スタイル」タブ {#styles-tab}

画像コンポーネントは、AEM [スタイルシステム](/help/get-started/authoring.md#component-styling)をサポートしています。
