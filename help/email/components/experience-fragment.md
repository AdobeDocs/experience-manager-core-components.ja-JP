---
title: メールエクスペリエンスフラグメントコンポーネント
description: メールエクスペリエンスフラグメントコンポーネントを使用すると、コンテンツ作成者は、ローカライズされたコンテンツ構造をサポートしながら、エクスペリエンスフラグメントのバリエーションをコンテンツに配置できます。
role: Developer, Admin, User
exl-id: 861c1fd1-6d6d-426c-a338-a558326fe16e
index: false
TQID: https://experienceleague.adobe.com/4SS7f6mG-BumhdMeTGkJvu8zRTmGqPqksHt4Y5N1-3Q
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
topic_v2:
  - id: ce44533e-8ec8-4e11-a9e9-78b0fe561832
    internal-label: Content structure
source-git-commit: 73aa5234ac63fa3be99feebce448bb6722513838
workflow-type: tm+mt
source-wordcount: 894
ht-degree: 100%

---

# メールエクスペリエンスフラグメントコンポーネント {#email-experience-fragment-component}

メールエクスペリエンスフラグメントコンポーネントを使用すると、コンテンツ作成者は、ローカライズされたコンテンツ構造をサポートしながら、エクスペリエンスフラグメントのバリエーションをコンテンツに配置できます。

## 使用方法 {#usage}

メールエクスペリエンスフラグメントコンポーネントを使用すると、コンテンツ作成者は、既存のエクスペリエンスフラグメントのバリエーションから選択して、コンテンツ内に配置できます。 エクスペリエンスフラグメントは、コンテンツとレイアウトの両方を含んだコンテンツのグループであり、すべてのチャネルで再利用可能です。

* このコンポーネントのプロパティは、[設定ダイアログ](#configure-dialog)で定義できます。
* コンポーネントをコンテンツに追加するときのコンポーネントのデフォルトは、[デザインダイアログ](#design-dialog)で定義できます。

メールエクスペリエンスフラグメントコンポーネントでは、ローカライズされたサイト構造をサポートしています。

## バージョンと互換性 {#version-and-compatibility}

このドキュメントでは、メールエクスペリエンスフラグメントコンポーネントの現在のバージョン（2022年10月にメールコアコンポーネントのリリース X で導入された v1）について説明します。

コンポーネントのすべてのサポート対象バージョン、コンポーネントの各バージョンと互換性のある AEM バージョン、以前のバージョンのドキュメントへのリンクを次の表に示します。

| コンポーネントのバージョン | AEM 6.5 | AEM 6.5 LTS | AEM as a Cloud Service |
|---|---|---|---|
| v1 | 互換性あり | - | - |

メールコアコンポーネントのバージョンとリリースについて詳しくは、[メールコアコンポーネントのバージョン](/help/email/versions.md)を参照してください。

## ローカライズされたサイト構造のサポート {#localized-site-structure}

メールエクスペリエンスフラグメントコンポーネントは、ローカライズされたコンテンツ構造に適応でき、コンテンツのローカライゼーションに基づいて適切なエクスペリエンスフラグメントをレンダリングします。 それには、エクスペリエンスフラグメントが次の条件を満たす必要があります。

* メールエクスペリエンスフラグメントコンポーネントが[ページテンプレート](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/features/templates.html?lang=ja)に追加される。
* このテンプレートが、`/content/<site>` 配下のローカライズされた構造の一部となる新しいコンテンツページの作成に使用される。
* コンテンツページで参照されるエクスペリエンスフラグメントが、同じコンポーネント名を使用するなど、`/content/<site>` 配下のサイトと同じパターンに従っており、`/content/experience-fragments` 配下のローカライズされたエクスペリエンスフラグメント構造の一部となる。

この場合、現在のページと同じローカライゼーション（[言語、ブループリント、ライブコピーのいずれか](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/reusing-content/msm-and-translation.html?lang=ja)）を持つフラグメントがテンプレートの一部としてレンダリングされます。

この動作は、テンプレートに追加されたメールエクスペリエンスフラグメントコンポーネントに限られます。 個々のコンテンツページに追加されたエクスペリエンスフラグメントコンポーネントは、コンポーネント内で設定されたとおりのエクスペリエンスフラグメントレンディションをレンダリングします。

* エクスペリエンスフラグメントコンポーネントのローカライゼーション機能の仕組みの例については、[以下の節](#example)を参照してください。
* コアコンポーネントのローカライゼーション機能の連携の例については、[コアコンポーネントのローカライゼーション機能](/help/get-started/localization.md)を参照してください。

### 例 {#example}

コンテンツが次のような構造になっているとします。

```
/content
+-- experience-fragments
   \-- wknd
      +-- language-masters
      +-- us
         +-- en
            +-- footerTextXf
            \-- headerTextXf
         \-- es
            +-- footerTextXf
            \-- headerTextXf
      \-- ch
         +-- de
            +-- footerTextXf
            \-- headerTextXf
         +-- fr
            +-- footerTextXf
            \-- headerTextXf
         \-- it
            +-- footerTextXf
            \-- headerTextXf
+-- wknd
   +-- language-masters
   +-- us
      +-- en
      \-- es
   +-- ch
      +-- de
      +-- fr
      \-- it
+-- wknd-events
\-- wknd-shop
```

`/content/experience-fragments/wknd` 配下の構造が `/content/wknd` の構造を反映していることに注意してください。

このとき、メールエクスペリエンスフラグメントコンポーネント `/content/experience-fragments/wknd/us/en/footerTextXf` がテンプレートに配置される場合、ローカライズされたページをそのテンプレートに基づいて作成すると、ローカライズされたコンテンツページに対応するローカライズされたエクスペリエンスフラグメントが自動的にレンダリングされます。

したがって、同じテンプレートを使用する `/content/wknd/ch/de` 配下のコンテンツページに移動すると、`/content/experience-fragments/wknd/us/en/footerTextXf` ではなく `/content/experience-fragments/wknd/ch/de/footerTextXf` がレンダリングされます。

### フォールバック {#fallback}

メールエクスペリエンスフラグメントコンポーネントでは、対応するローカライズされたコンポーネントを次の順序で探します。

1. まず、言語ルートを探します。
1. 言語ルートが見つからない場合は、ブループリントを探します。
1. ブループリントが見つからない場合は、ライブコピーを探します。
1. 見つからない場合は、コンポーネントで設定されているエクスペリエンスフラグメントがデフォルトで選択されます。

## 技術的詳細 {#technical-details}

最新の[エクスペリエンスフラグメントコンポーネントに関する技術ドキュメント](https://www.adobe.com/go/aem_cmp_xf_v1_jp)を参照してください。

コアコンポーネントの開発について詳しくは、[コアコンポーネント開発者向けドキュメント](/help/developing/overview.md)を参照してください。

## 設定ダイアログ {#configure-dialog}

設定ダイアログでは、コンテンツでレンダリングするエクスペリエンスフラグメントバリエーションをコンテンツ作成者が選択できます。

![メールエクスペリエンスフラグメントコンポーネントの編集ダイアログ](/help/email/assets/email-experience-fragment-edit.png)

「**選択ダイアログを開く**」ボタンを使用して、コンポーネントセレクターを開き、コンテンツページに追加するエクスペリエンスフラグメントコンポーネントバリエーションを選択します。

メールエクスペリエンスフラグメントコンポーネントをテンプレートに追加する場合、エクスペリエンスフラグメントがローカライズされていれば、このコンポーネントは自動的にローカライズされます。したがって、ページ上でレンダリングされるものは、明示的に選択したコンポーネントと異なる場合があります。 詳しくは、[上記の例](#example)を参照してください。

また、**ID** を定義することもできます。 このオプションを使用すると、HTM 内のコンポーネントの一意の ID を制御できます。

* これを空白のままにした場合、一意の ID が自動的に生成されます。生成された ID は結果のページを調べることで確認できます。
* ID を指定した場合、作者はその ID が一意であることを確認する必要があります。
* ID を変更すると、CSS に影響を与える可能性があります。

### 「スタイル」タブ {#styles-tab-edit}

メールエクスペリエンスフラグメントコンポーネントでは、AEM [スタイルシステム](/help/get-started/authoring.md#component-styling)をサポートしています。

ドロップダウンを使用して、コンポーネントに適用するスタイルを選択します。 編集ダイアログでの選択項目は、コンポーネントツールバーから選択した項目と同じ効果があります。

このタブを使用するには、[デザインダイアログ](#design-dialog)でこのコンポーネントのスタイルを設定する必要があります。

## デザインダイアログ {#design-dialog}

デザインダイアログでは、メールエクスペリエンスフラグメントコンポーネントの使用時にコンテンツ作成者に提供されるオプションと、メールエクスペリエンスフラグメントコンポーネントの配置時のデフォルト設定をテンプレート作成者が定義できます。

### 「スタイル」タブ {#styles-tab}

メールエクスペリエンスフラグメントコンポーネントでは、AEM [スタイルシステム](/help/get-started/authoring.md#component-styling)をサポートしています。
