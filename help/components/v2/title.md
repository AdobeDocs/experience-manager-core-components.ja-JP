---
title: タイトルコンポーネント（v2）
description: コアコンポーネントのタイトルコンポーネントは、インプレース編集機能を備えたセクション見出しコンポーネントです。
role: Developer, Admin, User
exl-id: f853ec46-19fd-4569-a9d3-5c376d2a2101
index: false
TQID: https://experienceleague.adobe.com/DcglSBQ4f6RGtvjHGT92l6WpLP080yUeGsWXF20gTWI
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
source-wordcount: 529
ht-degree: 100%

---

# タイトルコンポーネント（v2） {#title-component}

コアコンポーネントのタイトルコンポーネントは、インプレース編集機能を備えたセクション見出しコンポーネントです。

## 使用方法 {#usage}

タイトルコンポーネントは、コンテンツのセクションのタイトルまたは見出しとして使用するためのものです。 使用可能な見出しレベルは、[デザインダイアログ](#design-dialog)でテンプレート作成者が定義できます。 コンテンツ編集者は、[編集ダイアログ](#edit-dialog)で、使用可能な見出しレベルから選択できます。 利便性の向上のため、見出しテキストの簡単なインプレース編集も可能です。

## バージョンと互換性 {#version-and-compatibility}

このドキュメントでは、2018年1月にコアコンポーネントのリリース 2.0.0 で導入されたタイトルコンポーネント v2 について説明します。

>[!CAUTION]
>
>このドキュメントでは、タイトルコンポーネント v2 について説明します。
>
>タイトルコンポーネントの現在のバージョンについて詳しくは、[タイトルコンポーネント](/help/components/title.md)のドキュメントを参照してください。

## コンポーネント出力のサンプル {#sample-component-output}

タイトルコンポーネントを体験し、その設定オプションや HTML および JSON 出力の例を確認するには、[コンポーネントライブラリ](https://adobe.com/go/aem_cmp_library_title_jp)を参照してください。

### 技術的詳細 {#technical-details}

タイトルコンポーネントに関する最新の技術ドキュメントについては、[GitHub](https://adobe.com/go/aem_cmp_tech_title_v2_jp) を参照してください。

コアコンポーネントの開発について詳しくは、[コアコンポーネント開発者向けドキュメント](/help/developing/overview.md)を参照してください。

## 編集ダイアログ {#edit-dialog}

編集ダイアログでは、コンテンツ作成者がタイトルテキストを定義したり、見出しレベルを選択したりできます。

* **タイトル** - 空白の場合、ページタイトルが使用されます
* **種類 / サイズ** - タイトルの見出しレベルを定義します
* **リンク** - タイトルのリンク先のコンテンツを定義します。 コンテンツページへのパス、外部 URL、ページアンカーのいずれかを指定できます。
* **ID** - このオプションを使用すると、HTML 内および[データレイヤー](/help/developing/data-layer/overview.md)内のコンポーネントの一意の識別子を制御できます。
   * 空白のままにした場合、一意の ID が自動的に生成されます。生成された ID は結果のページを調べることで確認できます。
   * ID を指定した場合、作者はその ID が一意であることを確認する必要があります。
   * ID を変更すると、CSS、JS、およびデータレイヤーのトラッキングに影響を与える可能性があります。

![タイトルコンポーネントの編集ダイアログ](/help/assets/title-edit.png)

>[!NOTE]
>
>タイトルのリンクを定義する機能は、コアコンポーネントのリリース 2.2.0 で導入されました。

インプレースエディターを使用して、タイトルコンポーネントのテキストを編集することもできます。

![タイトルコンポーネントのインプレース編集](/help/assets/title-edit-inline.png)

## デザインダイアログ {#design-dialog}

デザインダイアログでは、コンテンツ作成者が使用する際のタイトルコンポーネントのデフォルト見出しレベルをテンプレート作成者が定義できます。

### 「サイズ」タブ {#sizes-tab}

![タイトルコンポーネントのデザインダイアログ](/help/assets/title-design.png)

* **作成者に許可されたタイプ / サイズ** - コンテンツ作成者がタイトルコンポーネントを使用する際に選択できる見出しタイプを有効または無効にします。
* **デフォルトのタイプ / サイズ** - コンテンツ作成者がタイトルコンポーネントをページに追加したときに自動的に割り当てられる見出しタイプを定義します。
* **リンクを無効化** - タイトルコンポーネントでのリンクのサポートを無効にして、コンテンツ作成者がタイトルからリンクできないようにします。

>[!NOTE]
>
>タイトルのリンクを定義する機能は、コアコンポーネントのリリース 2.2.0 で導入されました。

### 「スタイル」タブ {#styles-tab}

タイトルコンポーネントは、AEM [スタイルシステム](/help/get-started/authoring.md#component-styling)をサポートしています。

## アドビクライアントデータレイヤー {#data-layer}

タイトルコンポーネントは、[アドビクライアントデータレイヤー](/help/developing/data-layer/overview.md)をサポートしています。
