---
title: ブランドの可視性インバウンド統合設定
description: Customer Journey Analyticsとブランドの可視性の統合を設定する方法について説明します
feature: Experience Platform Integration
role: Admin
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
subfeature_v2:
  - id: d3fb138f-79e4-4a81-aedb-76dd93560085
    internal-label: Experience Platform integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d4e5167bfcb453e16eb83e523f8fe8f704df5ce9
workflow-type: tm+mt
source-wordcount: '2154'
ht-degree: 0%
---
# インバウンド統合の設定と設定

この記事では、Customer Journey Analyticsとのブランドの可視性インバウンド統合を設定および設定するための[前提条件](#prerequisites)、[責任](#responsibilities)、[確認する手順](#verification)、[&#x200B; トラブルシューティング手順](#troubleshoot)および[完了条件](#completion-criteria)について詳しく説明します。

## 前提条件

インバウンド統合を有効にする前に、次の前提条件を考慮してください。 以下の[検証手順](#verification)を使用して、各前提条件を確認します。

### BYOCDN ログ転送

CDN アクセスログは、ブランドの可視性ソースコネクタを実行する前に、各ブランドの可視性サイトに対してAdobe Brand Visibilityによって転送および受信される必要があります。

この要件は、各ブランドの可視性サイトに適用されます。 単一のサイト、ドメイン、サブドメインのCDN設定またはログフィードは、そのサイトのみをカバーします。

ハンドオフの両方の部分を確認します。

1. 必要なアクセスログをAdobeが提供するAmazon S3の宛先に転送するように、関連するCDNまたはログパイプラインを設定しました。
1. ブランドの可視性は、関連するサイトのログを受信して検出しています。 その後、Experience PlatformのAdobe Brand Visibility ソースでサイトを選択できます。

BYOCDN Log Forwardingは、自動エージェントトラフィック分析に使用されるサーバーサイド CDN リクエストデータを提供します。 このデータは、ブラウザーで実行されているJavaScript タグには依存しません。 必須
CDN ログフィードは、ダウンストリームのサマリーデータセットに、意図されたブランドの可視性エージェント型トラフィックデータが含まれていることを確認します。 詳しくは、[BYOCDN ログ転送リファレンス &#x200B;](https://experienceleague.adobe.com/ja/docs/brand-visibility/using/log-forwarding/log-forwarding-overview)を参照してください。

### 必要な情報

各ブランドの可視性サイトについて、次の表に示す必要なすべての詳細の値が存在することを確認します。

| 必要な値 | 確認またはメモ |
|---|---|
| ブランドの可視性サイトまたはドメイン | CDN ログ転送の対象となるサイトを確認します。 |
| CDN プロバイダー | サイトを提供するCDNを特定する。 |
| CDN ログ転送ステータス | サイトのログが転送され、ブランドの可視性によって検出されることを証明します。 |
| ブランドの可視性ソースで使用可能なサイト | ブランドの可視性ソースでサイトを選択できることを確認します。 サイトは、ブランドの可視性内の解析されたCDN ログの可用性に基づいて利用できます。 |
| IMS組織 | ブランドの可視性のExperience Platformに関連付けられている正確なIMS組織を使用します。 |
| サンドボックス | インバウンド統合用に指定されているサンドボックス名を正確に使用します。 |
| 接続 | データセットを含める必要があるお客様ジャーニー接続を特定します。 |
| データビュー | コンポーネントを含める必要がある、新規または既存のCustomer Journey Analytics データビューを特定します。 |
| 管理者または所有者 | 設定担当者である名前またはチームを指定します。 |

続行する前に、Adobe Brand Visibility ソースで各サイトを選択できることを確認してください。

### サンドボックス

データセットがサンドボックス内の&#x200B;**[!UICONTROL データセット]**&#x200B;に表示された後、データセットをCJA接続に追加できます。

以下を確認します。

* IMS 組織
* Target Experience Platform サンドボックス

ターゲット AEP サンドボックスは、対応するCustomer Journey Analytics接続またはデータセットを含む接続で使用される名前付きサンドボックスと同じです。

お客様が適切なCJA Connectionにデータセットを追加できるのは、管理対象データセットが作成されたことをAdobeが確認した後だけです。

### 概要データセット

インバウンドインテグレーションは、LLM、bot、automated-agentに関連付けられたサーバーサイド CDN リクエスト情報を含むExperience Platformの集約サマリーデータセットを提供します
トラフィック：

ブランドの可視性は、CDN アクセスログを使用して、ボットや自動エージェントからのリクエストを識別します。 このトラフィックはブラウザーのJavaScript タグを適用しないため、従来のweb分析実装ではキャプチャされません。

インバウンド統合、データセット構造、および使用可能なフィールドの詳細については、[&#x200B; データセットについて](#about-the-dataset)を参照してください。

ブランドの可視性ソースは、次を使用してExperience Platformでサマリーデータセットを作成します。

* **[!UICONTROL XDM概要指標]** クラス
* **[!UICONTROL CDN リクエストの概要]** フィールドグループ
* **[!UICONTROL cdn]** オブジェクトの下に整理されたフィールド

コネクタは、ブランドの可視性サイトごとにデータセットを作成します。名前付けパターンは次のとおりです。<code>Adobe Brand Visibility （ABV） Dataset - _baseUrl without scheme_</code>. <br/>例：サイト <https://example.com>の`Adobe Brand Visibility (ABV) Dataset - example.com`。

この命名規則が採用される前に作成されたデータセットには、以前のパターン <code>LLM Optimization （LLMO） データセット - _スキームなしのbaseUrl_&#x200B;が表示されます</code>.

データフローを作成したサンドボックス内の&#x200B;**[!UICONTROL データセット]**&#x200B;でデータセットを検索します。

データセットは集約されたサマリーデータです。 Customer Journey Analyticsでリクエストボリュームを分析する場合は、データセット行をカウントするのではなく、指定された&#x200B;**[!UICONTROL CDN リクエスト数]**&#x200B;指標を使用します。

特定のブランドの可視性サイト用に作成されたデータセットスキーマで、使用可能なフィールドを確認します。 データビューの設定を計画するには、フィールドを確認します。

## 責任

ブランドの可視性ソースを有効にした後、次のブランドの可視性を行います。

* 選択したサイトのサマリーデータセットを配信します。
* データフローを作成したサンドボックスにデータセットをランディングします。

顧客としての責任は次のとおりです。

* CDN ログが各ブランドの可視性サイトのブランドの可視性に転送され、受信されるようにします。
* 適切なサンドボックスでブランドの可視性ソースを有効にするには、サイトが選択可能であることを確認して選択します。
* データセットを含めるCustomer Journey Analytics接続を選択します。
* データセットをその接続に追加します。
* 関連するCustomer Journey Analytics データビューでコンポーネントとして表示するフィールドを選択します。
* 結果のディメンションと指標が意図した分析をサポートしていることを検証します。

>[!IMPORTANT]
>
>マネージドコネクタは、Experience Platform データセットを作成して入力した後、意図的に停止します。 Adobeでは、Customer Journey Analyticsの接続やデータビューは変更されません。

データセットを接続に追加するまで、Customer Journey Analytics分析ではデータセットを使用できません。 データ
関連フィールドがそのデータビューに追加されるまで、データビューを通じてユーザーは利用できません。

ソースを有効にするには：

1. Experience Platformで、データセットを作成するサンドボックスを選択します。 サイトは1回だけ割り当てることができるので、このサンドボックスが必要なものであることを確認してください。
1. **[!UICONTROL ソース]**、次に&#x200B;**[!UICONTROL カタログ]**、次にAdobe アプリケーションに移動します。 **[!UICONTROL Adobe Brand Visibility]** カードで、「**[!UICONTROL 初めて設定]**」を選択します。 その後、カードに「**[!UICONTROL データを追加]**」と表示されます。

   ![&#x200B; ソースからのSelect ブランドの可視性](assets/aep-sources-select-bv.png)

1. Select **[!UICONTROL データを追加]**。

   ![ブランドの可視性ソースにデータを追加](assets/aep-sources-bv-add-data.png)

1. ➊ **[!UICONTROL Select data]** ステップで：

   1. **[!UICONTROL サイト名]** テーブルからサイトをSelectします。 サイトをデータフローに割り当てると、そのサイトやその他のサンドボックスでサイトを再度選択することはできません。

      ![ブランドの可視性ソース設定の手順1](assets/bv-source-step-1.png)

   1. 「**[!UICONTROL 次へ]**」を選択します。

1. ➋ **[!UICONTROL データフローの詳細]** ステップで：

   1. **[!UICONTROL データフロー名]**&#x200B;と、オプションの&#x200B;**[!UICONTROL 説明]**&#x200B;を入力します。 アラート **[!UICONTROL ソース データフロー実行開始]**、**[!UICONTROL ソース データフロー実行成功]**、および&#x200B;**[!UICONTROL ソース データフロー実行失敗]**&#x200B;を購読することもできます。

      ![Brand Visibulity ソース設定の手順2](assets/bv-source-step-2.png)

   1. 「**[!UICONTROL 次へ]**」を選択します。

1. ➌ **[!UICONTROL レビュー]** ステップで：

   1. 接続とデータセットの割り当てを確認します。

      ![ブランドの可視性ソース設定の手順3](assets/bv-source-step-3.png)

   1. 「**[!UICONTROL 完了]**」を選択します。

データセットは自動的に割り当てられ、フィールドマッピングは必要ありません。

>[!IMPORTANT]
>
>サイトは1回だけ割り当てることができます。 別のサンドボックスでサイトを使用するには、サイトが割り当てられているデータフローを削除します。 データフローを削除すると、このソースのデータに依存するCustomer Journey Analytics接続またはデータビューに影響します。
>


## 検証

インバウンド統合を確認するには、次の手順を使用します。

1. ABV サイトとCDN-logの準備状況を確認します。

   ABV サイトごとに：

   * CDN ログ転送の対象となるサイトまたはドメインを確認します。
   * サイトがExperience Platform内のブランドの可視性ソースで選択可能であることを確認します。 サイトは、ブランドの可視性内の解析されたCDN ログの可用性に基づいて利用できます。
   * 「CDN ログが有効になっている」という一般的なステートメントを続行しないでください。 特定のABV サイトを選択できる場合に続行します。
   * ブランドの可視性がそのサイトのログを受信または検出していることを確認します。
   * Adobeから、サイトのブランドの可視性準備状況の確認を取得します。

1. Experience Platformでデータセットを確認します。

   データフローを作成した後：
   1. **[!UICONTROL Experience Platform]**&#x200B;にログインします。
   1. Select データフローを作成したサンドボックス。
   1. ブランドの可視性サイトのデータセットを&#x200B;**[!UICONTROL データセット]**&#x200B;で探します。
   1. データセットが予想されるブランドの可視性サイトに関連付けられていることを確認します。
   1. **[!UICONTROL データセット ID]**&#x200B;とリンクされた&#x200B;**[!UICONTROL スキーマ]**&#x200B;を記録します。
   1. データセットレコード数、最新の取り込み情報、許可されている場合は利用可能なサンプルデータを確認します。
   1. リンクされたスキーマを開き、期待されるXDM構造を確認します。
      * クラス：**[!UICONTROL XDM概要指標]**
      * フィールドグループ：**[!UICONTROL CDN要求の概要]**
      * オブジェクト：**[!UICONTROL cdn]**
      * **[!UICONTROL botType]**、**[!UICONTROL cdnProvider]**、**[!UICONTROL url]**、**[!UICONTROL host]**、**[!UICONTROL status]**、**[!UICONTROL リクエスト]**、**[!UICONTROL timeToFirstByte]**&#x200B;など、期待されるディメンションと指標。

1. 接続へのデータセットの追加

   Customer Journey Analytics管理者は、目的のConnectionにデータセットを追加する必要があります。

   1. Customer Journey Analyticsにログインします。
   1. [新しい接続を作成するか、目的の既存の接続を編集します](/help/connections/create-connection.md)。 データセットが作成されたのと同じExperience Platform サンドボックスが接続で使用されていることを確認します。
   1. 名前またはデータセット IDでデータセットを検索します。
   1. データセットを接続に追加します。
   1. お客様のCustomer Journey Analytics デザインに従ってデータセットの設定を行います。
   1. 接続を保存します。
   1. データセットが含まれ、取り込みが進行していることを確認するには、接続の詳細を確認します。

1. データビューの設定または更新

   データセットが接続の一部になった後：
   1. Customer Journey Analyticsにログインします。
   1. [新しいデータビューを作成するか、目的のレポートのユースケースに関連付けられているデータビュー](/help/data-views/create-dataview.md)を編集します。
   1. 管理対象ブランドの可視性データセットを含む接続をSelectします。
   1. 必須スキーマフィールドをディメンションまたは指標として追加します。
   1. 次のような、計画分析に必要なフィールドを含めます。
      * **[!UICONTROL CDN ボットの種類]**
      * **[!UICONTROL CDN プロバイダー]**
      * **[!UICONTROL CDN URL]**
      * **[!UICONTROL CDN ホスト]**
      * **[!UICONTROL CDN HTTP ステータス]**
      * **[!UICONTROL CDN要求数]**
      * **[!UICONTROL CDNの最初のバイトまでの平均時間]**
   1. データビューを保存します。
   1. Analysis Workspaceまたは顧客が選択したレポートワークフローのフィールドを検証します。

1. エンドツーエンドの結果を検証

   最近のレポート期間を使用し、次のことを確認します。

   * 予想されるブランドの可視性サイトが表されます。
   * 期待されるCDN プロバイダーとホスト値が存在します。
   * ボットまたは自動エージェントトラフィックが表されます。
   * URLおよびHTTP-status ディメンションには、期待値が含まれています。
   * CDN リクエスト数とパフォーマンス指標を使用できます。
   * データセットは目的の接続に含まれています。
   * 必須フィールドは、目的のデータビューで公開されます。

データが使用可能になるまでに必要な正確な時間は、取り込みとCustomer Journey Analyticsの処理ワークフローによって異なります。

## トラブルシューティング

問題が発生した場合は、次の手順を確認します。

* データセットはAEPに表示されません。

  次のことを確認します。

  * IMSの組織は正しいです。
  * 選択したExperience Platform サンドボックスは正しいです。
  * CDN ログ転送が機能した後、ソースが有効になりました。
  * Adobeから提供されたデータセット名またはIDが使用されました。
  * データセットは正しいブランドの可視性サイト用に作成されました。

* データセットは存在しますが、想定されるデータが含まれていません。

  次のことを確認します。
  * CDN ログは、正確なブランドの可視性サイト用に転送されています。
  * ブランドの可視性は、サイトのログを受信または検出しています。
  * CDN設定内のサイトまたはドメインは、ブランドの可視性サイトと一致します。
  * CDN ログの準備が確認された後、マネージドコネクタが有効になりました。
  * 選択した日付範囲には、ログの取り込みが開始された後の期間が含まれます。


* データセットはExperience Platformに存在しますが、Customer Journey Analyticsでは使用できません。

  次のことを確認します。
  * Customer Journey Analytics接続では、同じ名前のExperience Platform サンドボックスが使用されます。
  * データセットが接続に明示的に追加されました。
  * Customer Journey Analytics管理者に必要な権限があります。
  * データセットが追加された後、接続が保存されました。

* データセットは接続中ですが、フィールドはレポートに使用できません。

  次のことを確認します。
  * データビューで正しいCustomer Journey Analytics接続が選択されます。
  * 期待されるスキーマフィールドがデータビューコンポーネントとして追加されました。
  * フィールドは、意図した&#x200B;**[!UICONTROL ディメンション]**&#x200B;または&#x200B;**[!UICONTROL 指標]** セクションに配置されました。
  * コンポーネントの追加後にデータビューが保存されました。
  * データセットスキーマが、想定される&#x200B;**[!UICONTROL CDN リクエストの概要]** フィールドグループ構造と一致しています。

* サイトはリストに含まれていません。

  次のことを確認します。

  * ブランドの可視性内の解析されたCDN ログの可用性に基づいて、サイトを選択できます。
  * CDN ログ転送が設定され、サイトで動作しています。

* サイトを選択できません。

  サイトをデータフローに割り当てると、そのサイトやその他のサンドボックスでは再度選択できないことに注意してください。 別のサンドボックスでサイトを使用するには、サイトが割り当てられているデータフローを削除します。 その後、サイトを再度選択できます。 データフローを削除すると、このソースのデータに依存するCustomer Journey Analytics接続またはデータビューに影響します。

* データフローに失敗ステータスが表示されます。

  **[!UICONTROL 監視]** ダッシュボードを使用します。 **[!UICONTROL ソース]**&#x200B;の概要では、30日間連続で失敗したソースデータフローが自動的に無効になっていることが記録されます。


## 完了基準


次のすべてが確認されると、インバウンドインテグレーションはお客様側のCustomer Journey Analytics設定の準備が整います。

* CDN ログは、リクエストされたABV サイトごとにブランドの可視性に転送および受信されます。
* 各ブランドの可視性サイトは、Adobe Brand Visibility ソースで選択できます。
* 目的のサンドボックスでAdobe Brand Visibility ソースを有効にしました。
* サイトごとのサマリーデータセットがサンドボックスに表示されます。
* データセットとそのXDM スキーマを検証しました。
* 目的のCJA Connectionにデータセットを追加しました。
* 関連するCJA データビューコンポーネントを設定しました。

>[!MORELIKETHIS]
>
>* [Adobe Brand Visibility ソースコネクタ &#x200B;](https://experienceleague.adobe.com/ja/docs/experience-platform/sources/connectors/adobe-applications/bv)
>* [Adobe Brand VisibilityをExperience Platformに接続](https://experienceleague.adobe.com/ja/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/bv)
>

