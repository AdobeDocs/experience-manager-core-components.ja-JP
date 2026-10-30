---
title: コアコンポーネントを利用したプロジェクトの成功への道筋
description: コアコンポーネントを利用したプロジェクトの実装を成功させる方法
role: Developer, Admin, User
exl-id: 1ea8cd1c-8435-4ded-82dc-5a7896c53e0c
TQID: https://experienceleague.adobe.com/hV-KF86ktxXulypPRnkb6RwOrVXnXP2W1utXzgpG0CI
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73aa5234ac63fa3be99feebce448bb6722513838
workflow-type: tm+mt
source-wordcount: 592
ht-degree: 100%

---

# コアコンポーネントを利用したプロジェクトの成功への道筋 {#paths-to-success}

コアコンポーネントは、強力で柔軟性が高く、使いやすく、カスタマイズも簡単です。 このドキュメントで大まかに説明しているいくつかの主要なガイドラインに従えば、コアコンポーネントを利用したプロジェクトを確実に成功させることができます。

## 成功への 2 つの道筋 {#two-paths}

コアコンポーネントをプロジェクトに実装するには 2 つの基本的なアプローチがあります。それぞれ、成功につながりますが、プロジェクトごとに考慮する必要がある固有のトレードオフがあります。

1. デザインをコアコンポーネントにマッピングし、コアコンポーネントで提供される HTML を取り込みます。 または
1. 定義済みの HTML 標準に準拠する必要がある場合は、より多くの手間がかかり、コアコンポーネントの利点を最大限活用することができません。

## コンポーネントの実装時に陥りやすい落とし穴 {#common-pitfalls}

コアコンポーネントを利用したプロジェクトが成功しない原因としてよくあるのは、次の 2 つの問題です。

* **確定した設計** - 経営幹部レベルの承認が得られている場合もあります。開発チームに引き渡され、基盤となる技術を気にすることなくピクセルパーフェクトな実装が行われます。
* **全社的な HTML スタイルガイド** - 多くの場合、コンポーネントでこのようなガイドに杓子定規に従わざるを得ず、トップダウンの観点からスタイルが適用されます。

いずれの場合も、コンポーネントに対する要件は非常に厳しく詳細なので、コアコンポーネントや標準搭載のコンポーネントでそれらの要件に従うのは困難であり、カスタムコンポーネントを大量に開発することにつながります。

## 早期の導入 {#start-early}

プロジェクトの実装段階に入ってコアコンポーネントを検討するのでなく、ワイヤフレーム作成や設計段階からコアコンポーネントの検討を開始します。

### コンポーネントライブラリの使用 {#component-library}

既に設計段階で[コンポーネントライブラリ](https://adobe.com/go/aem_cmp_library_jp)を参照します。 コアコンポーネントは強力で柔軟性が高く、出発点として非常に役に立ちます。 合理的に考えてコアコンポーネントでは実現できないような実際のビジネスニーズがある場合にのみ、カスタムコンポーネントを追加します。

### Adobe XD 用 UI キットの使用 {#ui-kit}

カスタムコンポーネントの必要性が明らかになった時点で、[こちらからダウンロードできる](https://experienceleague.adobe.com/docs/experience-manager-learn/assets/AEM-CoreComponents-UI-Kit.xd?lang=ja) Adobe XD 用 UI キットを活用して、設計者がコアコンポーネントを構成要素として使用してワイヤフレームや設計の作成を開始できるようにします。

## 強力な機能を見落とさない {#powerful-features}

AEM とコアコンポーネントの機能は非常に強力ですが、同時に非常にとらえにくく、特定の機能がデザイナーにすぐにはわからない可能性もあります。

### コンテンツフラグメント {#content-fragments}

[コンテンツフラグメントを使用すると](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/sites/authoring/fundamentals/content-fragments.html?lang=ja)、チャネルに特化しないコンテンツをチャネル固有のバリエーションと共に作成できます。 その後、コンテンツページをオーサリングする際に、これらのフラグメントとそれらのバリエーションを使用できます。

更新された JSON エクスポーターと共に構造化コンテンツフラグメントを使用して、AEM コンテンツをコンテンツサービス経由で AEM ページ以外のチャネルに配信することもできます。

### エクスペリエンスフラグメントテンプレート {#experience-fragment-templates}

作成者がページの一部（エクスペリエンスのフラグメント）を再利用する場合。 [エクスペリエンスフラグメント](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/sites/authoring/fundamentals/experience-fragments.html?lang=ja)を使用しなければ、作成者はそのフラグメントをコピーして貼り付ける必要があります。 これらのエクスペリエンスのコピー／貼り付けの作成と管理には時間がかかり、ユーザーエラーが発生しがちです。 エクスペリエンスフラグメントは、コピー／貼り付けを不要にします。

### 埋め込みコンポーネント {#embed-component}

[埋め込みコンポーネント](/help/components/embed.md)を利用すると、YouTube ビデオコンテンツなどの外部リソースを簡単に組み込めるだけでなく、コンポーネントを拡張してプロジェクトのニーズに合ったコンテンツを作成できます。
