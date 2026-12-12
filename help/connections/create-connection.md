---
title: 接続の作成または編集
description: Customer Journey AnalyticsでExperience Platform データセットへの接続を作成または編集する方法について説明します。
exl-id: b4ac37ca-213b-4118-85e1-8e8f98553c6c
solution: Customer Journey Analytics
feature: Connections
role: Admin
hold: true
TQID: 'https://experienceleague.adobe.com/90JULA8fFxPQSbVLHr3hJ8o5algJAfNz9SjjLFecyJc'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: cb6c7d24-631f-46e5-9e39-3a2705f73962
    internal-label: Calendar
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: ab6df3f1929a8a189878c3bdf394cf99b4b99230
workflow-type: tm+mt
source-wordcount: '11011'
ht-degree: 86%
---
# 接続の作成または編集 {#create-or-edit-a-connection}

>[!CONTEXTUALHELP]
>id="cja_connections_recordsadded"
>title="追加されたレコード"
>abstract="選択したデータセットに関して、選択した時間間隔で接続に追加されたレコード（行）の数。"

>[!CONTEXTUALHELP]
>id="cja_connections_recordsskipped"
>title="スキップされたレコード"
>abstract="選択したデータセットに関して、選択した時間間隔で接続のデータ転送中にスキップされたレコード（行）の数。"

>[!CONTEXTUALHELP]
>id="cja_connections_recordsdeleted"
>title="削除されたレコード"
>abstract="選択したデータセットに関して、選択した時間間隔で接続から削除されたレコード（行）数。"

>[!CONTEXTUALHELP]
>id="cja_connection_lastadded"
>title="前回追加した日時"
>abstract="接続に転送された任意のデータセットからの最新のバッチのタイムスタンプ。"

>[!CONTEXTUALHELP]
>id="cja_connection_enablerollingdatawindow"
>title="ローリングデータウィンドウを有効にする"
>abstract="接続レベルで、データ保持期間を月単位のローリングウィンドウとして定義します。"

>[!CONTEXTUALHELP]
>id="cja_connection_averagenumberofdailyuses"
>title="毎日の使用の平均数"
>abstract="接続全体で想定される毎日のイベント数の範囲を選択します。"

>[!CONTEXTUALHELP]
>id="connections_recordsadded"
>title="追加されたレコード"
>abstract="選択したデータセットに関して、選択した時間間隔で接続に追加されたレコード（行）の数。"

>[!CONTEXTUALHELP]
>id="connections_recordsskipped"
>title="スキップされたレコード"
>abstract="選択したデータセットに関して、選択した時間間隔で接続のデータ転送中にスキップされたレコード（行）の数。"

>[!CONTEXTUALHELP]
>id="connections_recordsdeleted"
>title="削除されたレコード"
>abstract="選択したデータセットに関して、選択した時間間隔で接続から削除されたレコード（行）の数。"

>[!CONTEXTUALHELP]
>id="connection_lastadded"
>title="前回追加した日時"
>abstract="接続に転送された任意のデータセットからの最新のバッチのタイムスタンプ。"

>[!CONTEXTUALHELP]
>id="connection_enablerollingdatawindow"
>title="ローリングデータウィンドウを有効にする"
>abstract="接続レベルで、データ保持期間を月単位のローリングウィンドウとして定義します。"

>[!CONTEXTUALHELP]
>id="connection_averagenumberofdailyuses"
>title="毎日の使用の平均数"
>abstract="接続全体で想定される毎日のイベント数の範囲を選択します。"

>[!CONTEXTUALHELP]
>id="connection_change_personid"
>title="ID 設定の変更 "
>abstract="ID 設定を変更すると、接続インターフェイスで変更を保存した後、このデータセットの接続データが削除されます。 新しい設定に基づいてデータセットのデータバックフィルを手動で開始する必要があります。<br/><br/>削除プロセスが完了するまでレポートの遅延が生じる可能性があります。"

>[!CONTEXTUALHELP]
>id="connection_change_accountid"
>title="アカウント ID の変更"
>abstract="アカウント ID を変更すると、接続内の既存のデータがすべて削除され、新しいアカウント ID に基づいてデータセットからすべてのデータが再取得されます。 このアクションは、コストに影響を与える場合があります。 <br/><br/>「**[!UICONTROL 続行]**」を選択した場合、プロセスが完了するまでレポートが遅延する可能性があります。"

>[!CONTEXTUALHELP]
>id="connection_change_globalaccountid"
>title="グローバルアカウント ID の変更"
>abstract="グローバルアカウント ID を変更すると、接続内の既存のデータがすべて削除され、新しいグローバルアカウント ID に基づいてデータセットからすべてのデータが再取得されます。 このアクションは、コストに影響を与える場合があります。 <br/><br/>「**[!UICONTROL 続行]**」を選択した場合、プロセスが完了するまでレポートが遅延する可能性があります。"

>[!CONTEXTUALHELP]
>id="connection_change_opportunityid"
>title="商談 ID の変更"
>abstract="商談 ID を変更すると、接続内の既存のデータがすべて削除され、新しい商談 ID に基づいてデータセットからすべてのデータが再取得されます。 このアクションは、コストに影響を与える場合があります。 <br/><br/>「**[!UICONTROL 続行]**」を選択した場合、プロセスが完了するまでレポートが遅延する可能性があります。"

>[!CONTEXTUALHELP]
>id="connection_change_buyinggroupid"
>title="購買グループ ID の変更"
>abstract="購買グループ ID を変更すると、接続内の既存のデータがすべて削除され、新しい購買グループ ID に基づいてデータセットからすべてのデータが再取得されます。 このアクションは、コストに影響を与える場合があります。 <br/><br/>「**[!UICONTROL 続行]**」を選択した場合、プロセスが完了するまでレポートが遅延する可能性があります。"

>[!CONTEXTUALHELP]
>id="connection_change_persistentid"
>title="永続的 ID の変更"
>abstract="永続的 ID を変更すると、接続内の既存のデータがすべて削除され、新しい永続的 ID に基づいてデータセットからすべてのデータが再取り込みされます。 このアクションは、コストに影響を与える場合があります。 <br/><br/>「**[!UICONTROL 続行]**」を選択した場合、プロセスが完了するまでレポートが遅延する可能性があります。"


>[!CONTEXTUALHELP]
>id="connection_use_primary_identity_namespace"
>title="プライマリ ID 名前空間を使用"
>abstract="各イベントレベルで、**[!UICONTROL プライマリ]**&#x200B;として定義された identityMap 名前空間を自動的に検出して使用します。"
>additional-url="https://experienceleague.adobe.com/ja/docs/experience-platform/identity/features/namespaces" text="ID 名前空間の概要"


<!-- Start of contextual help entries for CJA connection dialogs -->

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_ajo"
>title="Customer Journey Analytics でこの接続を使用"
>abstract="このオプションを使用すると、Journey Optimizer 接続で Customer Journey Analytics の高度なレポート機能を活用できます。 これらの機能により、次の処理を実行できます。<ul><li>Customer Journey Analytics 内で Journey Optimizer データの詳細な分析を実行する。</li><li>Journey Optimizer の接続と関連データビューを編集する。</li><li>ジャーニーイベント、会話パスおよびキャンペーンのパフォーマンスを分析する。</li></ul>**このオプションを有効にする際、接続内の各データ行が Customer Journey Analytics の毎月のライセンスデータ行数にカウントされ、 接続の使用状況 UI 内に表示されます。**<br><br/> Customer Journey Analytics で、行データを追加で使用することに問題がない場合にのみ、このオプションを探索します。 [詳細情報](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/integrations/ajo){target="_blank"}。"

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_ajo"
>title="Customer Journey Analytics からこの接続を削除"
>abstract="この Journey Optimizer 接続は現在、Customer Journey Analytics で使用されています。 接続では、次の操作を実行できます。<ul><li>Customer Journey Analytics 内で Journey Optimizer データの詳細な分析を実行する。</li><li>Journey Optimizer の接続と関連データビューを編集する。</li><li>ジャーニーイベント、会話パスおよびキャンペーンのパフォーマンスを分析する。</li></ul>**接続を削除した場合、Customer Journey Analytics での詳細な分析はできなくなります。 接続および関連するデータビューはデフォルトの状態にリセットされ、編集できなくなります。**<br/><br/>**Customer Journey Analytics でのこの接続の課金には、接続が削除された月の 1 か月分の料金が含まれます。**<br/><br/> Journey Optimizer では、接続は有効なままになります。 [詳細情報](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/integrations/ajo){target="_blank"}。"

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_brand_concierge"
>title="Customer Journey Analytics でこの接続を使用"
>abstract="このオプションを使用すると、Brand Concierge 接続で Customer Journey Analytics の高度なレポート機能を活用できます。 これらの機能により、次の処理を実行できます。<ul><li>Customer Journey Analytics 内で Brand Concierge データの詳細な分析を実行する。</li><li>Brand Concierge 接続と関連データビューを編集する。</li><li>会話のエンゲージメント、センチメントおよびコンバージョン指標を分析する。</li></ul>**このオプションを有効にする際、接続内の各データ行が Customer Journey Analytics の毎月のライセンスデータ行数にカウントされ、 接続の使用状況 UI 内に表示されます。**<br><br/> Customer Journey Analytics で、行データを追加で使用することに問題がない場合にのみ、このオプションを探索します。 [詳細情報](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates){target="_blank"}。"

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_brand_concierge"
>title="Customer Journey Analytics からこの接続を削除"
>abstract="この Brand Concierge 接続は現在、Customer Journey Analytics で使用されています。 接続では、次の操作を実行できます。<ul><li>Customer Journey Analytics 内で Brand Concierge データの詳細な分析を実行する。</li><li>Brand Concierge 接続と関連データビューを編集する。</li><li>会話のエンゲージメント、センチメントおよびコンバージョン指標を分析する。</li></ul>**接続を削除すると、Customer Journey Analytics での詳細な分析はできなくなります。 接続および関連するデータビューはデフォルトの状態にリセットされ、編集できなくなります。**<br/><br/>**Customer Journey Analytics でのこの接続の課金には、接続が削除された月の 1 か月分の料金が含まれます。**<br/><br/> Brand Concierge では、接続は有効なままになります。 [詳細情報](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates){target="_blank"}。"

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_product_usage"
>title="Customer Journey Analytics でこの接続を使用"
>abstract="このオプションを使用すると、製品の使用状況接続で Customer Journey Analytics の高度なレポート機能を活用できます。 これらの機能により、次の操作を実行できます。<ul><li>Customer Journey Analytics 内で製品の使用状況データの詳細な分析を実行する。</li><li>製品の使用状況の接続と関連データビューを編集する。</li></ul>**このオプションを有効にする際、接続内の各データ行が Customer Journey Analytics の毎月のライセンスデータ行数にカウントされ、 接続の使用状況 UI 内に表示されます。**<br><br/> Customer Journey Analytics で、行データを追加で使用することに問題がない場合にのみ、このオプションを探索します。 [詳細情報](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/tools/product-usage/usage-overview){target="_blank"}。"

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_product_usage"
>title="Customer Journey Analytics からこの接続を削除"
>abstract="この製品使用状況の接続は現在、Customer Journey Analytics で使用されています。 接続では、次の操作を実行できます。<ul><li>Customer Journey Analytics 内で製品の使用状況データの詳細な分析を実行する。</li><li>製品の使用状況接続と関連データビューを編集する。</li></ul>**接続を削除すると、Customer Journey Analytics での詳細な分析はできなくなります。 接続および関連するデータビューはデフォルトの状態にリセットされ、編集できなくなります。**<br/><br/>**Customer Journey Analytics でのこの接続の課金には、接続が削除された月の 1 か月分の料金が含まれます。**<br/><br/>&#x200B;製品の使用状況では、接続は有効なままになります。 [詳細情報](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/tools/product-usage/usage-overview){target="_blank"}。"

>[!CONTEXTUALHELP]
>id="connections_useincja_legal_section_section"
>title="法的影響"
>abstract="Customer Journey Analyticsの使用状況により、統合データの量に基づいて追加料金が発生する場合があります。 詳しくは、[Customer Journey Analytics の課金と使用状況](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-connections/manage-connections#connections-usage)を参照してください。"


>[!CONTEXTUALHELP]
>id="connections_useincja_exl_ajo_learn_more"
>title="詳細情報"
>abstract="[詳細情報](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-connections/manage-connections#connections-usage)。"

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_brand_concierge_learn_more"
>title="詳細情報"
>abstract="[詳細情報](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates)。"

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_product_usage_learn_more"
>title="詳細情報"
>abstract="[詳細情報](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/tools/product-usage/usage-overview)。"

<!-- End of contextual help entries for CJA connection dialogs -->


接続の作成および編集用のワークフローでは、補助的なワークフローにより、すべてのデータセットと接続の設定が画面中央に表示されます。 このワークフローでは、詳細なデータセット選択、設定、レビューエクスペリエンスが提供されます。 ワークフローでは、[&#x200B; データセットの種類](#dataset-types)、サイズ、スキーマ、ID、ステータス、IDなどの重要な情報を指定して、設定エラーを減らすことができます。 機能の概要を以下に示します。

* 接続を作成する際に、ローリングデータ保持ウィンドウを有効にすることができます。
* 接続にデータセットを追加したり削除したりできます。 （データセットを削除すると、接続からデータセットが削除され、関連付けられたすべてのデータビューおよび基になる Analysis Workspace プロジェクトに影響します）。
* データセットごとにバックフィルデータを有効にしたり、リクエストしたりできます。
* 別のバックフィルをリクエストするには、データセットを編集します。
* データセットごとに既存のデータを読み込むことができます。


>[!BEGINSHADEBOX]

デモ動画については、![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [&#x200B; データソースへの接続](https://experienceleague.adobe.com/ja/docs/customer-journey-analytics-learn/tutorials/connections/connecting-customer-journey-analytics-to-data-sources-in-platform){target="_blank"}を参照してください。

>[!ENDSHADEBOX]


## 前提条件

接続に追加できるデータセットの最大数は 100 です。 組み合わせは、会社が購入した Customer Journey Analytics パッケージに応じて異なります。

使用している Customer Journey Analytics パッケージが不明な場合は、管理者にお問い合わせください。

| **選択**&#x200B;パッケージ | **基盤**&#x200B;パッケージ |
| --- | --- |
| イベント、プロファイル、ルックアップ、概要データセットの任意の組み合わせ（合計で最大 100 個まで） | 接続あたり 1 個のイベントデータセット |
|  | 接続あたり最大 99 個のプロファイル、ルックアップまたは概要データセット |

{style="table-layout:auto"}

## 接続の作成 {#create-connection}

接続を作成するには：

1. Customer Journey Analytics で、上部のメニューにある&#x200B;**[!UICONTROL データ管理]**&#x200B;から、オプションで「**[!UICONTROL 接続]**」を選択します。
1. 「**[!UICONTROL 新しい接続を作成]**」を選択します。

[接続の詳細を編集](#edit-a-connection)できるようになりました。

## 接続の編集 {#edit-connection}

接続の編集方法は、ライセンスされている Customer Journey Analytics パッケージによって異なります。

* [Customer Journey Analytics](#customer-journey-analytics)
* [Customer Journey Analytics B2B Edition](#customer-journey-analytics-b2b-edition)

### Customer Journey Analytics

**[!UICONTROL 接続]**／**[!UICONTROL *接続の名前&#x200B;*]**&#x200B;画面で、次の手順を実行します。

![名称未設定の接続設定](assets/create-conn1.png)

1. 接続設定を行います。

   | 設定 | 説明 |
   | --- | --- |
   | **[!UICONTROL 接続名]** | 接続の一意の名前を入力します。 |
   | **[!UICONTROL 接続の説明]** | この接続の目的を記述します。 |
   | **[!UICONTROL タグ]** | タグを指定して接続にタグを追加すると、後でこれらのタグを使用して接続を検索できるようになります。 |
   | **[!UICONTROL 周期的なデータ時間枠を有効にする]** | このチェックボックスをオンにすると、Customer Journey Analytics データ保持を接続レベルでの月単位（1 か月、3 か月、6 か月など）の周期的な時間枠として定義できます。<p>データ保持は、イベントデータセットのタイムスタンプに基づいており、イベントデータセットにのみ適用されます。 適用可能なタイムスタンプがないので、プロファイルまたはルックアップデータセットには、周期的なデータ時間枠設定は存在しません。 ただし、接続に（1 つ以上のイベントデータセットに加えて）プロファイルまたはルックアップデータセットが含まれる場合、そのデータは、同じ期間だけ保持されます。<p> 主な利点は、該当する有用なデータのみを保存またはレポートして、有用でなくなった古いデータを削除できるという点です。 契約上の上限を超えないようにし、超過コストのリスクを軽減します。<p><ul><li>デフォルト（オフ）のままにすると、Adobe Experience Platform のデータ保持設定によって保持期間が置き換えられます。 Experience Platform に 25 か月分のデータがある場合、Customer Journey Analytics はバックフィルを通じて 25 か月分のデータを取得します。 Experience Platform でこのうち 10 か月を削除すると、Customer Journey Analytics は残りの 15 か月を保持します。</li><li>周期的なデータ期間を有効にする場合は、「**[!UICONTROL 月数を選択]**」で周期的なデータ期間を有効にする月数を指定します。 |
   | **[!UICONTROL サンドボックス]** | 接続を作成するデータセットを含む Experience Platform のサンドボックスを選択します。<p>Adobe Experience Platform は、単一の Platform インスタンスを別々の仮想環境に分割して、デジタルエクスペリエンスアプリケーションの開発と発展を支援する仮想[サンドボックス](https://experienceleague.adobe.com/ja/docs/experience-platform/sandbox/home)を提供します。 サンドボックスは、データセットを含む「データサイロ」と考えることができます。 サンドボックスは、データセットへのアクセスを制御するために使用します。<p>サンドボックスを選択すると、左側のパネルに、そのサンドボックス内で取り込むことができるすべてのデータセットが表示されます。 |
   | **[!UICONTROL データセットを追加]** | データセットを追加するには、![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL データセットを追加]** を選択します。 接続にまだデータセットがない場合は、データセットテーブルで「**[!UICONTROL データセットを追加]**」を選択することもできます。 |


   設定したデータセットの場合は、データセットテーブルに次の列が表示されます。

   | 列 | 説明 |
   |---|---|
   | **[!UICONTROL データセット名]** | Customer Journey Analytics に取り込むデータセットを 1 つ以上選択して、「**[!UICONTROL 追加]**」を選択します。<p>（選択できるデータセットが多数ある場合は、データセットのリスト上部にある「データセットを検索」検索バーを使用して、適切なデータセットを検索できます）。 |
   | ![詳細情報](/help/assets/icons/More.svg) | ![その他](/help/assets/icons/More.svg) を選択すると、選択したデータセットのコンテキストメニューが開きます。 データセット（のタイプ）に基づいて、次の項目を選択できます。<ul><li>![CrossSize75](/help/assets/icons/CrossSize400.svg)  **[!UICONTROL データセットを削除]** を選択すると、[データセットを削除](#delete-a-dataset)できます。</li><li>![編集](/help/assets/icons/Edit.svg) **[!UICONTROL データセットを編集]** を選択すると、[データセットを編集](#edit-a-dataset)できます。</li><li>![履歴](/help/assets/icons/History.svg) **[!UICONTROL 過去のバックフィル]** を選択すると、[データセットの過去のバックフィル](#past-backfills)を表示できます。 |
   | **[!UICONTROL 最終更新日]** | イベントデータセットの場合のみ、この設定は、Experience Platform のイベントベースのスキーマからデフォルトのタイムスタンプフィールドに自動的に設定されます。 &quot;N/A&quot; は、このデータセットにデータが含まれていないことを意味します。 |
   | **[!UICONTROL レコード数]** | Adobe Experience Platform のデータセットにおける先月のレコード総数。 |
   | **[!UICONTROL スキーマ]** | Adobe Experience Platform で作成されたデータセット基づく[スキーマ](https://experienceleague.adobe.com/ja/docs/experience-platform/xdm/schema/composition)。 |
   | **[!UICONTROL データセットタイプ]** | Customer Journey Analytics は、この接続に追加した各データセットに対して、受信するデータに基づいて[データセットタイプ](#dataset-types)を自動的に設定します。 データセットには、イベントデータ、プロファイルデータおよびルックアップデータの 3 種類があります。 データセットのタイプについて詳しくは、次の表を参照してください。 |
   | **[!UICONTROL ステッチ]** | 接続UI[&#128279;](/help/stitching/use-stitching-ui.md)でデータセットのステッチが[有効になっている場合、値は&#x200B;**[!UICONTROL true]**&#x200B;です。 それ以外の場合、値は&#x200B;**[!UICONTROL false]**&#x200B;です。 ステッチ プロシージャ &#x200B;](/help/stitching//use-stitching.md)に対する リクエストの結果であるステッチされたデータセットは、このテーブルでステッチされたものとして識別されず、デフォルトでは&#x200B;**[!UICONTROL false]**&#x200B;の値を持ちます。 |
   | **[!UICONTROL 精度]** | データセット内のデータの精度。概要データセットにのみ適用できます。 |
   | **[!UICONTROL データソースタイプ]** | データセットのデータソースタイプ。 概要データセットには適用できません。 |
   | **[!UICONTROL ユーザー ID]** | データセットの人物ベースのレポートをサポートするために使用されるユーザー ID。 |
   | **[!UICONTROL キー]** | ルックアップデータセットに使用されるキー。 |
   | **[!UICONTROL 一致するキー]** | ルックアップデータセットに使用される一致するキー。 |
   | **[!UICONTROL 新しいデータをインポート]** | データセットの新しいデータの読み込みのステータス： <p>![ステータス（緑色）](assets/status-green.svg) **[!UICONTROL _x _オン]**：データセットが新しいデータを読み込むように設定されている場合。<p>![ステータス（グレー）](assets/status-gray.svg) **[!UICONTROL _x オフ_]**：データセットが新しいデータを読み込むように設定されていない場合。 |
   | **[!UICONTROL データをバックフィル]** | データセットのバックフィルデータのステータス。<p>![ステータス（赤色）](assets/status-red.svg) **[!UICONTROL _x _バックフィル失敗]**：失敗したバックフィルの数の場合。<p>![ステータス（赤色）](assets/status-orange.svg) **[!UICONTROL _x _バックフィル処理中]**：処理中のバックフィルの数の場合。<p>![ステータス（緑色）](assets/status-green.svg) **[!UICONTROL _x _バックフィル完了]**：完了したバックフィルの数の場合。<p>![ステータス（グレー）](assets/status-gray.svg) **[!UICONTROL _オフ_]**：バックフィルが定義されていない場合。 |

   「![検索](/help/assets/icons/Search.svg)」フィールドを使用して、特定のデータセットを検索できます。

### Customer Journey Analytics B2B Edition

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

**[!UICONTROL 接続]**／**[!UICONTROL *接続の名前&#x200B;*]**&#x200B;画面で、次の手順を実行します。

![名称未設定の接続設定](assets/create-conn1-b2b.png)

1. 接続設定を行います。

   | 設定 | 説明 |
   | --- | --- |
   | **[!UICONTROL 接続名]** | 接続の一意の名前を入力します。 |
   | **[!UICONTROL 接続の説明]** | この接続の目的を記述します。 |
   | **[!UICONTROL タグ]** | タグを指定して接続にタグを追加すると、後でこれらのタグを使用して接続を検索できるようになります。 |
   | **[!UICONTROL プライマリ ID]** | 接続に適切なプライマリ ID を選択します。 <ul><li>B2C シナリオで通常使用されるユーザーベースの接続の ![ユーザー](/help/assets/icons/User.svg) **[!UICONTROL ユーザー]**。</li><li> B2B シナリオで通常使用されるアカウントベースの接続の ![作成](/help/assets/icons/Building.svg) **[!UICONTROL アカウント]**。</li></ul>接続に 1 つ以上のデータセットを追加するとすぐに、プライマリ ID を変更できなくなります。 <br/>プライマリ ID の選択により、接続がユーザーベースかアカウントベースかが定義されます。 接続ベースにより、特定のタイプのデータセットに使用可能な[設定](#dataset-settings)が決定されます。 |
   | **[!UICONTROL オプションのコンテナ]** | **[!UICONTROL プライマリ ID]** として ![作成](/help/assets/icons/Building.svg) **[!UICONTROL アカウント]**&#x200B;を選択した場合は、追加のコンテナを選択します。<ul><li>**[!UICONTROL グローバルアカウント]**：接続内のグローバルアカウントの設定を有効にします。</li><li>**[!UICONTROL 商談]**：接続内の商談の設定を有効にします。</li><li>**[!UICONTROL 購買グループ]**：接続内の購買グループの設定を有効にします。</li><ul> |
   | **[!UICONTROL サンドボックス]** | 接続を作成するデータセットを含む Experience Platform のサンドボックスを選択します。<p>Adobe Experience Platform は、単一の Platform インスタンスを別々の仮想環境に分割して、デジタルエクスペリエンスアプリケーションの開発と発展を支援する仮想[サンドボックス](https://experienceleague.adobe.com/ja/docs/experience-platform/sandbox/home)を提供します。 サンドボックスは、データセットを含む「データサイロ」と考えることができます。 サンドボックスは、データセットへのアクセスを制御するために使用します。<p>サンドボックスを選択すると、左側のパネルに、そのサンドボックス内で取り込むことができるすべてのデータセットが表示されます。 |
   | **[!UICONTROL 周期的なデータ時間枠を有効にする]** | このチェックボックスをオンにすると、Customer Journey Analytics データ保持を接続レベルでの月単位（1 か月、3 か月、6 か月など）の周期的な時間枠として定義できます。<p>データ保持は、イベントデータセットのタイムスタンプに基づいており、イベントデータセットにのみ適用されます。 適用可能なタイムスタンプがないので、プロファイルまたはルックアップデータセットには、周期的なデータ時間枠設定は存在しません。 ただし、接続に（1 つ以上のイベントデータセットに加えて）プロファイルまたはルックアップデータセットが含まれる場合、そのデータは、同じ期間だけ保持されます。<p> 主な利点は、該当する有用なデータのみを保存またはレポートして、有用でなくなった古いデータを削除できるという点です。 契約上の上限を超えないようにし、超過コストのリスクを軽減します。<p><ul><li>デフォルト（オフ）のままにすると、Adobe Experience Platform のデータ保持設定によって保持期間が置き換えられます。 Experience Platform に 25 か月分のデータがある場合、Customer Journey Analytics はバックフィルを通じて 25 か月分のデータを取得します。 Platform でこのうち 10 か月を削除すると、Customer Journey Analytics は残りの 15 か月を保持します。</li><li>周期的なデータ期間を有効にする場合は、「**[!UICONTROL 月数を選択]**」で周期的なデータ期間を有効にする月数を指定します。 |
   | **[!UICONTROL データセットを追加]** | [データセットを追加](#add-datasets)するには、![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL データセットを追加]** を選択します。 接続にまだデータセットがない場合は、データセットテーブルで「**[!UICONTROL データセットを追加]**」を選択することもできます。 |


   設定したデータセットの場合は、データセットテーブルに次の列が表示されます。

   | 列 | 説明 |
   |---|---|
   | **[!UICONTROL データセット名]** | Customer Journey Analytics に取り込むデータセットを 1 つ以上選択して、「**[!UICONTROL 追加]**」を選択します。<p>（選択できるデータセットが多数ある場合は、データセットのリスト上部にある「データセットを検索」検索バーを使用して、適切なデータセットを検索できます）。 |
   | ![詳細情報](/help/assets/icons/More.svg) | ![その他](/help/assets/icons/More.svg) を選択すると、選択したデータセットのコンテキストメニューが開きます。 データセット（のタイプ）に基づいて、次の項目を選択できます。<ul><li>![CrossSize75](/help/assets/icons/CrossSize400.svg)  **[!UICONTROL データセットを削除]** を選択すると、[データセットを削除](#delete-a-dataset)できます。</li><li>![編集](/help/assets/icons/Edit.svg) **[!UICONTROL データセットを編集]** を選択すると、[データセットを編集](#edit-a-dataset)できます。</li><li>![履歴](/help/assets/icons/History.svg) **[!UICONTROL 過去のバックフィル]** を選択すると、[データセットの過去のバックフィル](#past-backfills)を表示できます。 |
   | **[!UICONTROL 最終更新日]** | イベントデータセットの場合のみ、この設定は、Experience Platform のイベントベースのスキーマからデフォルトのタイムスタンプフィールドに自動的に設定されます。 &quot;N/A&quot; は、このデータセットにデータが含まれていないことを意味します。 |
   | **[!UICONTROL レコード数]** | Adobe Experience Platform のデータセットにおける先月のレコード総数。 |
   | **[!UICONTROL スキーマ]** | Adobe Experience Platform で作成されたデータセット基づく[スキーマ](https://experienceleague.adobe.com/ja/docs/experience-platform/xdm/schema/composition)。 |
   | **[!UICONTROL データセットタイプ]** | Customer Journey Analytics は、この接続に追加した各データセットに対して、受信するデータに基づいて[データセットタイプ](#dataset-types)を自動的に設定します。 |
   | **[!UICONTROL 精度]** | データセット内のデータの精度。概要データセットにのみ適用できます。 |
   | **[!UICONTROL データソースタイプ]** | データセットのデータソースタイプ。 概要データセットには適用できません。 |
   | **[!UICONTROL アカウント ID]** | （アカウントベースの接続の場合でのみ表示）データセットのアカウントベースのレポートをサポートするために使用されるアカウント ID。 |
   | **[!UICONTROL グローバルアカウント ID]** | （アカウントベースの接続の場合でのみ表示）データセットのアカウントベースのレポートをサポートするために使用されるグローバルアカウント ID。 |
   | **[!UICONTROL 購買グループ ID]** | （アカウントベースの接続の場合でのみ表示）購買グループデータをルックアップするために使用される購買グループ ID。 |
   | **[!UICONTROL 商談 ID]** | （アカウントベースの接続の場合でのみ表示）商談データを参照するために使用される商談 ID。 |
   | **[!UICONTROL ユーザー ID]** | データセットの人物ベースのレポートをサポートするために使用されるユーザー ID。 |
   | **[!UICONTROL キー]** | ルックアップデータセットに使用されるキー。 |
   | **[!UICONTROL 一致するキー]** | ルックアップデータセットに使用される一致するキー。 |
   | **[!UICONTROL 新しいデータをインポート]** | データセットの新しいデータの読み込みのステータス： <p>![ステータス（緑色）](assets/status-green.svg) **[!UICONTROL _x _オン]**：データセットが新しいデータを読み込むように設定されている場合。<p>![ステータス（グレー）](assets/status-gray.svg) **[!UICONTROL _x オフ_]**：データセットが新しいデータを読み込むように設定されていない場合。 |
   | **[!UICONTROL データをバックフィル]** | データセットのバックフィルデータのステータス。<p>![ステータス（赤色）](assets/status-red.svg) **[!UICONTROL _x _バックフィル失敗]**：失敗したバックフィルの数の場合。<p>![ステータス（赤色）](assets/status-orange.svg) **[!UICONTROL _x _バックフィル処理中]**：処理中のバックフィルの数の場合。<p>![ステータス（緑色）](assets/status-green.svg) **[!UICONTROL _x _バックフィル完了]**：完了したバックフィルの数の場合。<p>![ステータス（グレー）](assets/status-gray.svg) **[!UICONTROL _オフ_]**：バックフィルが定義されていない場合。 |

   「![検索](/help/assets/icons/Search.svg)」フィールドを使用して、特定のデータセットを検索できます。

## データセット {#datasets}

接続ワークフローの一部として、[1 つ以上のデータセットの追加](#add-datasets)または[既存のデータセットの編集](#edit-a-dataset)を行います。

>[!NOTE]
>
>日付フィールドと日時フィールドの1900より前の値は、取り込み前に`null`に置き換えられます。<br/>1900より前のタイムスタンプを持つイベントまたはサマリーデータセットの行がドロップされます。


{{relational-model-based}}


>[!CONTEXTUALHELP]
>id="cja_connection_primaryid"
>title="プライマリ ID"
>abstract="接続に適したプライマリ ID を選択します。B2C シナリオの場合は「ユーザー」を選択します。 B2B シナリオのアカウント。"

>[!CONTEXTUALHELP]
>id="cja_connection_optionalcontainers"
>title="オプションコンテナ"
>abstract="追加のコンテナを選択します。<br/><br/>**[!UICONTROL グローバルアカウント&#x200B;]**：接続内のグローバルアカウントの設定を有効にします。<br/>**[!UICONTROL オポチュニティ]**：接続内のオポチュニティに設定を有効にします。<br/>**[!UICONTROL 購買グループ&#x200B;]**：接続内の購買グループの設定を有効にします。"

>[!CONTEXTUALHELP]
>id="cja_connection_accountid"
>title="アカウント ID"
>abstract="Experience Platform のデータセットスキーマで定義されている使用可能な ID 以外のフィールドやユーザー ID 以外のフィールドからアカウント ID を選択します。 ユーザーとアカウントのデータセットで関連するアカウント ID 情報が常に使用できない場合、含まれる値が行レベルでの一意のアカウント識別子として使用されます。"

>[!CONTEXTUALHELP]
>id="cja_connection_accountfield"
>title="アカウントフィールド"
>abstract="アカウント ID（アカウントの一意の ID）を表すフィールドを選択します。"

>[!CONTEXTUALHELP]
>id="cja_connection_globalaccountid"
>title="グローバルアカウント ID"
>abstract="Adobe Experience Platform のデータセットのスキーマで定義されている使用可能な ID からグローバルアカウント ID（グローバルアカウントの一意の ID）を選択します。"

>[!CONTEXTUALHELP]
>id="cja_connection_opportunityid"
>title="商談 ID"
>abstract="Adobe Experience Platform のデータセットのスキーマで定義されている使用可能な ID からオポチュニティ ID（オポチュニティの一意の ID）を選択します。"

>[!CONTEXTUALHELP]
>id="cja_connection_buyinggroupid"
>title="購買グループ ID"
>abstract="Experience Platform のデータセットのスキーマで定義されている使用可能な ID から購買グループ ID（購買グループの一意の ID）を選択します。"

>[!CONTEXTUALHELP]
>id="cja_connection_personid"
>title="ユーザー ID"
>abstract="Experience Platform のデータセットのスキーマで定義されている使用可能な ID からユーザー ID（ユーザーの一意の ID）を選択します。"

>[!CONTEXTUALHELP]
>id="cja_connection_matchingkey"
>title="一致するキー"
>abstract="いずれかのイベントデータセットで結合するフィールドを選択します。 このリストが空の場合は、イベントデータセットを追加または設定していない可能性があります。"

>[!CONTEXTUALHELP]
>id="cja_connection_importnewdata"
>title="新しいデータを読み込み"
>abstract="Experience Platform のデータセットに追加された新しいバッチは、自動的にこの接続に追加され、分析に使用できるようになります。"

>[!CONTEXTUALHELP]
>id="cja_connection_datasetbackfill"
>title="データセットのバックフィル"
>abstract="このオプションを選択すると、接続内のこのデータセットに対して、Experience Platform からの既存の（履歴）データがバックフィルされます。"

>[!CONTEXTUALHELP]
>id="cja_connection_transformdataset"
>title="データセットを変換"
>abstract="このオプションは、B2B シナリオでのユーザーベースの検索に使用できるようにデータセットを変換します。 オンにすると、データセットの変換は元に戻すことはできません。"

>[!CONTEXTUALHELP]
>id="cja_connection_connectionmap"
>title="接続マップ"
>abstract="接続マップは、イベント、ユーザー、アカウントおよび関連するルックアップデータセット（商談、キャンペーンメンバーなど）間の関係を視覚化します。"

>[!CONTEXTUALHELP]
>id="connection_primaryid"
>title="プライマリ ID"
>abstract="接続に適したプライマリ ID を選択します。B2C シナリオの場合は「ユーザー」を選択します。 B2B シナリオのアカウント。"

>[!CONTEXTUALHELP]
>id="connection_optionalcontainers"
>title="オプションコンテナ"
>abstract="追加のコンテナを選択します。<br/><br/>**[!UICONTROL グローバルアカウント&#x200B;]**：接続内のグローバルアカウントの設定を有効にします。<br/>**[!UICONTROL オポチュニティ]**：接続内のオポチュニティに設定を有効にします。<br/>**[!UICONTROL 購買グループ&#x200B;]**：接続内の購買グループの設定を有効にします。"

>[!CONTEXTUALHELP]
>id="connection_personid"
>title="ユーザー ID"
>abstract="Adobe Experience Platform のデータセットのスキーマで定義されている使用可能な ID からユーザー ID を選択します。"

>[!CONTEXTUALHELP]
>id="connection_accountid"
>title="アカウント ID"
>abstract="Experience Platform のデータセットのスキーマで定義されている使用可能な ID からアカウント ID（アカウントの一意の ID）を選択します。"

>[!CONTEXTUALHELP]
>id="connection_b2bstitching_personid"
>title="永続的ユーザー ID"
>abstract="ECID を含むフィールドなど、すべてのイベントで使用可能な ID または IDMap タイプフィールドを選択します。 これらの識別子は、以前に設定したユーザー識別子名前空間のユーザー ID に昇格されます。"

>[!CONTEXTUALHELP]
>id="connection_b2bstitching_accountid"
>title="アカウント ID"
>abstract="オプションで、XDM スキーマで定義されている使用可能な ID 以外のフィールドやユーザー ID 以外のフィールドからアカウント ID を選択します。 ユーザーとアカウントのデータセットで関連するアカウント ID 情報が常に使用できない場合、含まれる値が行レベルでの一意のアカウント識別子として使用されます。"

>[!CONTEXTUALHELP]
>id="connection_accountfield"
>title="アカウントフィールド"
>abstract="アカウント ID（アカウントの一意の ID）を表すフィールドを選択します。"

>[!CONTEXTUALHELP]
>id="connection_globalaccountid"
>title="グローバルアカウント ID"
>abstract="Adobe Experience Platform のデータセットのスキーマで定義されている使用可能な ID からグローバルアカウント ID（グローバルアカウントの一意の ID）を選択します。"

>[!CONTEXTUALHELP]
>id="connection_opportunityid"
>title="商談 ID"
>abstract="Adobe Experience Platform のデータセットのスキーマで定義されている使用可能な ID からオポチュニティ ID（オポチュニティの一意の ID）を選択します。"

>[!CONTEXTUALHELP]
>id="connection_buyinggroupid"
>title="購買グループ ID"
>abstract="Experience Platform のデータセットスキーマで定義されている使用可能な ID から購買グループ ID（購買グループの一意の ID）を選択します。"

>[!CONTEXTUALHELP]
>id="connection_matchingkey"
>title="一致するキー"
>abstract="いずれかのイベントデータセットで結合するフィールドを選択します。 このリストが空の場合は、イベントデータセットを追加または設定していない可能性があります。"

>[!CONTEXTUALHELP]
>id="connection_matchingkeytype"
>title="一致するキータイプ"
>abstract="一致するフィールドまたは一致するコンテナに基づいて、結合方法を選択します。<br/><br/>**[!UICONTROL フィールドによる一致&#x200B;]**：イベントデータセットの 1 つと結合するフィールドを選択します。 このリストが空の場合は、イベントデータセットを追加または設定していない可能性があります。<br/>**[!UICONTROL 一致するコンテナ]**：イベントデータセットの 1 つと結合するために使用するコンテナを選択します。"

>[!CONTEXTUALHELP]
>id="connection_importnewdata"
>title="新しいデータを読み込み"
>abstract="Experience Platform データセットに追加された新しいバッチは、自動的にこの接続に追加され、分析に使用できるようになります。"

>[!CONTEXTUALHELP]
>id="connection_datasetbackfill"
>title="データセットのバックフィル"
>abstract="このオプションを選択すると、接続内のこのデータセットに対して、Experience Platform からの既存の（履歴）データがバックフィルされます。"

>[!CONTEXTUALHELP]
>id="connection_transformdataset"
>title="データセットを変換"
>abstract="このオプションは、B2B シナリオでのユーザーベースの検索に使用できるようにデータセットを変換します。 オンにすると、データセットの変換は元に戻すことはできません。"

>[!CONTEXTUALHELP]
>id="connection_connectionmap"
>title="接続マップ"
>abstract="接続マップは、イベント、ユーザー、アカウントおよび関連するルックアップデータセット（商談、キャンペーンメンバーなど）間の関係を視覚化します。"

>[!CONTEXTUALHELP]
>id="connection_stitching_enable"
>title="ID ステッチを有効にする"
>abstract="ID ステッチを有効にして、クロスチャネル分析用にこのイベントデータセットを強化します。"
>additional-url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/stitching/overview" text="ステッチの概要"

>[!CONTEXTUALHELP]
>id="connection_stitching_dialog"
>title="IDステッチ"
>abstract="ID ステッチを使用すると、データセットまたは ID グラフからユーザー ID 情報が生成されます。 このプロセスには、認証済みセッションと未認証セッションからのユーザーデータの結合が含まれる場合があります。<br/><br/>適用される法律および規制を遵守する責任は、お客様にあります。 このコンプライアンスには、データセットでステッチをアクティブ化する前に、必要なエンドユーザー権限を取得することが含まれます。"
>additional-url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/stitching/overview" text="ステッチの概要"

>[!CONTEXTUALHELP]
>id="connection_persistentid"
>title="永続的 ID"
>abstract="使用可能な ID から永続的 ID を選択します。 永続的 ID は、イベントデータセット内のすべてのイベントで使用できる識別子です。"
>additional-url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/stitching/overview" text="ステッチの概要"

>[!CONTEXTUALHELP]
>id="connection_lookbackwindow"
>title="再生ウィンドウ"
>abstract="ステッチで使用する再生ウィンドウに適切な期間を選択します。"
>additional-url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/stitching/overview" text="ステッチの概要"

>[!CONTEXTUALHELP]
>id="connection_namespace_map"
>title="名前空間 ID マップ"
>abstract="ID マップから識別子の選択に使用する名前空間を選択します。"
>additional-url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/stitching/overview" text="ステッチの概要"

>[!CONTEXTUALHELP]
>id="connection_namespace_graph"
>title="名前空間 ID グラフ"
>abstract="ID グラフから識別子の選択に使用する名前空間を選択します。"
>additional-url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/stitching/overview" text="ステッチの概要"


### データセットタイプ {#dataset-types}

[!UICONTROL Customer Journey Analytics] は、この接続に追加した各データセットに対して、受信するデータに基づいてデータセットタイプを自動的に設定します。

>[!IMPORTANT]
>
>接続には、1 つ以上のイベントまたは概要データセット（標準、アドホック、リレーショナル）を追加します。

データセットには、[!UICONTROL イベント]データ、[!UICONTROL プロファイル]データ、[!UICONTROL ルックアップ]データおよび[!UICONTROL 概要]データなど、様々なタイプがあり、それぞれ対応する XDM ベースのスキーマに基づいています。

| データセットタイプ | 説明 | タイムスタンプ | スキーマ | ユーザー ID <br/> アカウント ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} |
|---|---|---|---|---|
| **[!UICONTROL イベント]** | イベントの時間を表すデータ。 例えば、web 訪問数、インタラクション、トランザクション、POS データ、サーベイデータ、広告インプレッション データなどがあります。 このデータは、顧客 ID または Cookie ID とタイムスタンプを含む一般的なクリックストリームデータである可能性があります。 イベントデータでは、個人IDとしてどのIDを使用するかを柔軟に設定できます。 | [!UICONTROL Experience Platform] のイベントベースのスキーマからデフォルトのタイムスタンプフィールドへと設定されます。 | *時系列*&#x200B;動作を持つ XDM クラスに基づいたビルトインスキーマまたはカスタムスキーマ。 例には、*XDM エクスペリエンスイベント*&#x200B;や *XDM 決定イベント*&#x200B;が含まれます。 | 含めるユーザー ID またはアカウント ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} を選択できます。 Experience Platformで定義された各データセットスキーマには、1つ以上のIDを独自に定義し、ID名前空間に関連付けることができます。 これらの ID はいずれも、ユーザー ID またはアカウント ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} として使用できます。 例えば、cookie ID、ステッチ ID、ユーザー ID、トラッキングコード、アカウント ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} などがあります。 |
| **[!UICONTROL ルックアップ]** | すべてのデータセットタイプ（プロファイルデータセット、ルックアップデータセット、イベントデータセット）内のフィールドのルックアップとしてデータセットを追加できます（後者は常にサポートされていました）。 この追加機能により、B2B を含む複雑なデータモデルをサポートする Customer Journey Analytics の機能が拡張されます。 このデータは、イベント、プロファイルまたはルックアップデータにある値やキーを検索するために使用します。 最大 3 レベルのルックアップを追加できます 例えば、イベントデータ内の数値 ID を製品名にマッピングするルックアップデータをアップロードできます。 詳しくは、[B2B の例](/help/use-cases/b2b/example.md)を参照してください。 <br/><br/>**メモ**: <ul><li>[派生フィールド &#x200B;](/help/data-views/derived-fields/derived-fields.md)は、接続内のルックアップに一致するキーとして使用できません。</li><li>[顧客管理キー](/help/privacy/cmk.md)および[&#x200B; アドホックデータセット &#x200B;](#ad-hoc-dataset)では、大規模なルックアップはサポートされていません。</li></ul> | 該当なし | *XDM 個別プロファイル*&#x200B;クラスを除いて、*レコード*&#x200B;動作を持つ XDM クラスに基づいたビルトインスキーマまたはカスタムスキーマ。 | 該当なし |
| **[!UICONTROL プロファイル]** | [!UICONTROL イベント]データ内のアカウント、ユーザーまたは顧客に適用されるデータ。 例えば、顧客に関する CRM データをアップロードできます。 | 該当なし | *XDM 個別プロファイル*&#x200B;クラスに基づいたビルトインスキーマまたはカスタムスキーマ。 | 含めるユーザー ID／アカウント ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} を選択できます。 [!DNL Experience Platform] で定義された各データセット（概要データセットを除く）には、1 つ以上のユーザー ID またはアカウント ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} セットが定義されています。 例えば、Cookie ID、ステッチ ID、ユーザー ID、トラッキングコード、アカウント ID などがあります。<br>![ユーザー ID &#x200B;](assets/person-id.png)**メモ**：異なる ID のデータセットを含む接続を作成すると、レポートに反映されます。 データセットを結合するには、データセットをまたいで同じユーザー ID またはアカウント ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} を使用する必要があります。 |
| **概要** | 個人の人物 ID に関連付けられていない時系列データ。 概要データは、キャンペーンなど、様々な集計レベルでの集計データを表します。 このデータを Customer Journey Analytics で使用して、様々なユースケースをサポートできます。 詳しくは、[概要データ](/help/data-views/summary-data.md)を参照してください。 | Experience Platform のイベントベースの概要指標スキーマのデフォルトのタイムスタンプフィールドに自動的に設定されます。 時間単位または日単位の精度のみがサポートされます。 | *XDM 概要指標*&#x200B;クラスに基づいたビルトインスキーマまたはカスタムスキーマ。 | 該当なし |

または、上記のデータセットタイプは、汎用の XDM ベースのスキーマではなく、アドホックスキーマまたはリレーショナルスキーマに基づく場合があります。

| データセットタイプ | 説明 | タイムスタンプ | スキーマ | ユーザー ID |
|---|---|---|---|---|
| **[!UICONTROL アドホック]** | 単一のデータセットでのみ使用するために名前空間が設定されたフィールドを持つ[アドホックスキーマ](https://experienceleague.adobe.com/ja/docs/experience-platform/xdm/api/ad-hoc)に基づくアドホックデータ。 | アドホックデータセットに対して選択するデータセットタイプによって異なります。 | *アドホック*&#x200B;動作に基づくクラスに基づいたアドホックスキーマ | アドホックデータセットに対して選択するデータセットタイプによって異なります。 |
| **[!UICONTROL リレーショナル]** | リレーショナルスキーマに基づいたリレーショナルデータ。 | リレーショナルデータセットに対して選択するデータセットタイプによって異なります。 | 任意のリレーショナルスキーマ。 | リレーショナルデータセットに対して選択するデータセットタイプによって異なります。 |

{{relational-dataset-important}}

### データセットを追加

接続を作成または編集する際に、1 つ以上の Experience Platform データセットを追加できます。

#### 統合プロファイルを作成できます

1. **[!UICONTROL 接続]**／**[!UICONTROL _接続の名前_]**&#x200B;インターフェイスで、![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL データセットを追加]** を選択します。

1. ➊ **[!UICONTROL データセットを選択]** 手順では、Experience Platform データセットのリストが表示されます。

   ![データセットの選択](assets/select-datasets.png)

   各データセットに対して、リストには次が表示されます。

   | 列 | 説明 |
   |---|---|
   | **[!UICONTROL データセット]** | データセットの名前。 名前を選択すると、Adobe Experience Platform 上のデータセットに移動します。 Select ![InfoOutline](/help/assets/icons/InfoOutline.svg)を使用して、データセットの詳細が記載されたポップアップを表示します。 「**[!UICONTROL Platform で編集]**」を選択すると、Experience Platform でデータセットを直接編集できます。 |
   | **[!UICONTROL データセットタイプ]** | データセットのタイプ：[イベント](#event-dataset)、[プロファイル](#profile-dataset)、[ルックアップ](#lookup-dataset)、[概要](#summary-dataset)、[アドホック](#ad-hoc-dataset)、[リレーショナル](#relational-dataset)。 |
   | **[!UICONTROL レコード数]** | Adobe Experience Platform のデータセットにおける先月のレコード総数。 |
   | **[!UICONTROL スキーマ]** | データセットのスキーマ。 名前を選択すると、Adobe Experience Platform のスキーマが表示されます。 |
   | **[!UICONTROL 前回のバッチ]** | Adobe Experience Platform に最後に取り込まれたバッチの状態。 詳しくは、[バッチの状態](https://experienceleague.adobe.com/ja/docs/experience-platform/ingestion/batch/troubleshooting#batch-states)を参照してください。 |
   | **[!UICONTROL データセット ID]** | データセットの ID。 |
   | **[!UICONTROL 最終更新日]** | データセットの最終更新日タイムスタンプ。 |

   * データセットのリストに表示される列を変更するには、![ColumnSetting](/help/assets/icons/ColumnSetting.svg)を選択し、[!UICONTROL &#x200B; テーブルをカスタマイズ &#x200B;] ダイアログに表示する列を選択します。
   * 特定のデータセットを検索するには、「![検索](/help/assets/icons/Search.svg)」検索フィールドを使用します。
   * 選択したデータセットの表示と非表示を切り替えるには、![SelectBoxAll](/help/assets/icons/SelectBoxAll.svg) **[!UICONTROL 選択したデータセットを非表示]**&#x200B;または&#x200B;**[!UICONTROL 選択したデータセットを表示]**&#x200B;を選択します。
   * 選択したデータセットのリストからデータセットを削除するには、「![閉じる](/help/assets/icons2/Close.svg)」を使用します。 選択したすべてのデータセットを削除するには、「**[!UICONTROL すべてクリア]**」を選択します。
   * データセットの詳細を表示するには、![InfoOutline](/help/assets/icons/InfoOutline.svg) を選択します。


1. 1 つ以上のデータセットを選択して、「**[!UICONTROL 次へ]**」を選択します。 少なくとも 1 つのイベントデータセットまたは概要データセットを接続に含める必要があります。

1. **[!UICONTROL データセットを追加]**&#x200B;ダイアログの ➋ **[!UICONTROL データセット設定]**&#x200B;手順で、[選択したデータセットごとに設定](#dataset-settings)を 1 つずつ設定します。

   ![データセットを追加](assets/add-dataset.png)

   * 接続からデータセットを削除するには、![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**&#x200B;を選択します。
   * 一歩引くには、**[!UICONTROL 戻る]**&#x200B;を選択します。
   * 接続へのデータセットの追加をキャンセルするには、**[!UICONTROL キャンセル]**&#x200B;を選択します。

1. 選択したデータセットに必要なすべての設定を指定してから続行する必要があります。 必要な入力がない場合は、特定のタイプのデータセットが必要な入力に欠落していることを示す赤い数値が表示されます。 ![AlertRed](/help/assets/icons/AlertRed.svg)と赤の説明は、入力または選択した値を持たない必須フィールドを識別します。 すべてのデータセットに必要な設定をすべて設定したら、**[!UICONTROL 次へ]**&#x200B;を選択します。
1. ❸ **[!UICONTROL データセットのプレビュー]**&#x200B;には、最近取り込んだデータの簡単なデータセットに基づく各データセットのプレビューが表示されます。

   ![接続の一部としてデータセットを追加する際のデータセットのプレビュー](/help/connections/assets/add-dataset-preview.png)

   * テーブル内の各列の名前空間を表示するには、**[!UICONTROL 列名前空間を表示]**&#x200B;を有効にします。
   * サンプルデータを検索するには、![検索](/help/assets/icons/Search.svg)を使用します。
   * 表示する列を設定するには、![ColumnSetting](/help/assets/icons/ColumnSetting.svg)を選択します。 <br/> 「**[!UICONTROL テーブルをカスタマイズ]**」ダイアログ：
     1. 表に表示する列をSelectします。
     1. Select **[!UICONTROL 選択範囲を適用するには]**&#x200B;を適用し、選択範囲をキャンセルするには&#x200B;**[!UICONTROL キャンセル]**&#x200B;を適用します。
   * 配列またはオブジェクトデータを含む列のデータを表示するには、**[!UICONTROL 値]**&#x200B;を選択します。

   **[!UICONTROL データセット情報]** ペインには、データセットに関する詳細が表示されます。 **[!UICONTROL Schema]**&#x200B;または&#x200B;**[!UICONTROL Dataset]**&#x200B;の値をSelectして、Experience Platformで関連するインターフェイスを新しいブラウザータブで開きます。

   * 接続からデータセットを削除するには、![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**&#x200B;を選択します。
   * 一歩引くには、**[!UICONTROL 戻る]**&#x200B;を選択します。
   * 接続へのデータセットの追加をキャンセルするには、**[!UICONTROL キャンセル]**&#x200B;を選択します。


1. 「**[!UICONTROL データセットを追加]**」を選択して、設定したデータセットを接続に追加します。



#### 統合プロファイルを作成できます

接続を作成または編集する際に、1 つ以上の Experience Platform データセットを追加できます。


1. **[!UICONTROL 接続]**／**[!UICONTROL _接続の名前_]**&#x200B;インターフェイスで、![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL データセットを追加]** を選択します。

1. ➊ **[!UICONTROL データセットを選択]** 手順では、Experience Platform データセットのリストが表示されます。

   ![データセットの選択](assets/select-datasets.png)

   各データセットに対して、リストには次が表示されます。

   | 列 | 説明 |
   |---|---|
   | **[!UICONTROL データセット]** | データセットの名前。 名前を選択すると、Adobe Experience Platform 上のデータセットに移動します。 ![情報](/help/assets/icons/InfoOutline.svg)を選択すると、データセットの詳細を含むポップアップが表示されます。 「**[!UICONTROL Platform で編集]**」を選択すると、Experience Platform でデータセットを直接編集できます。 |
   | **[!UICONTROL データセットタイプ]** | データセットのタイプ：[イベント](#event-dataset)、[プロファイル](#profile-dataset)、[ルックアップ](#lookup-dataset)、[概要](#summary-dataset)、[アドホック](#ad-hoc-dataset)、[リレーショナル](#relational-dataset)。 |
   | **[!UICONTROL レコード数]** | Adobe Experience Platform のデータセットにおける先月のレコード総数。 |
   | **[!UICONTROL スキーマ]** | データセットのスキーマ。 名前を選択すると、Adobe Experience Platform のスキーマが表示されます。 |
   | **[!UICONTROL 前回のバッチ]** | Adobe Experience Platform に最後に取り込まれたバッチの状態。 詳しくは、[バッチの状態](https://experienceleague.adobe.com/ja/docs/experience-platform/ingestion/batch/troubleshooting#batch-states)を参照してください。 |
   | **[!UICONTROL データセット ID]** | データセットの ID。 |
   | **[!UICONTROL 最終更新日]** | データセットの最終更新日タイムスタンプ。 |

   * データセットのリストに表示される列を変更するには、「![列設定](/help/assets/icons/ColumnSetting.svg)」をクリックし、[!UICONTROL テーブルをカスタマイズ]ダイアログで表示する列を選択します。
   * 特定のデータセットを検索するには、「![検索](/help/assets/icons/Search.svg)」検索フィールドを使用します。
   * 選択したデータセットの表示や非表示を切り替えるには、「![選択](/help/assets/icons/SelectBoxAll.svg)」、「**[!UICONTROL 選択した項目を非表示]**」または「**[!UICONTROL 選択した項目を表示]**」の順に選択します。
   * 選択したデータセットのリストからデータセットを削除するには、「![閉じる](/help/assets/icons/Close.svg)」を使用します。 選択したすべてのデータセットを削除するには、「**[!UICONTROL すべてクリア]**」を選択します。
   * データセットの詳細を表示するには、![InfoOutline](/help/assets/icons/InfoOutline.svg) を選択します。


1. 1 つ以上のデータセットを選択して、「**[!UICONTROL 次へ]**」を選択します。 少なくとも 1 つのイベントデータセットまたは概要データセットを接続に含める必要があります。

1. **[!UICONTROL データセットを追加]**&#x200B;ダイアログの ➋ **[!UICONTROL データセット設定]**&#x200B;手順で、[選択したデータセットごとに設定](#dataset-settings)を 1 つずつ設定します。

   ![データセットを追加](assets/add-dataset-b2b.png)

1. 「**[!UICONTROL データセットを追加]**」を選択して、設定したデータセットを接続に追加します。 追加するデータセットごとに必要な設定がすべて指定されていない場合は、通知が表示されます。

   または、「**[!UICONTROL キャンセル]**」を選択して、接続へのデータセットの追加をキャンセルすることもできます。 または、「**[!UICONTROL 戻る]**」を選択して、➊ **[!UICONTROL データセットを選択]**&#x200B;手順に戻ります。


### データセットを編集

接続用に既に設定されているデータセットを編集するには、**[!UICONTROL 接続]**／**[!UICONTROL _接続の名前_]**&#x200B;インターフェイスで、次の手順に従います。


#### 統合プロファイルを作成できます

1. Select ![Edit](/help/assets/icons/Edit.svg) **[!UICONTROL Edit connection]**。
1. 編集するデータセットテーブルにリストされているデータセットのSelect ![詳細](/help/assets/icons/More.svg)。
1. ![編集](/help/assets/icons/Edit.svg) **[!UICONTROL データセットを編集]** を選択します。

1. ❶ **[!UICONTROL データセット設定]**&#x200B;で、**[!UICONTROL データセットを編集：_データセット名_]**&#x200B;ダイアログで[&#x200B; データセット設定](#dataset-settings)を設定します。

   ![データセットを編集](assets/edit-dataset-b2c.png)

   変更を行う場合は、続行する前に、データセットに必要なすべての設定を指定してください。 必要な入力がない場合は、続行できません。 ![AlertRed](/help/assets/icons/AlertRed.svg)と赤の説明は、入力または選択した値を持たない必須フィールドを識別します。

   >[!NOTE]
   >
   >保存した接続の一部である[アドホック](#ad-hoc-dataset)データセットまたは[リレーショナル](#relational-dataset)データセットの&#x200B;**[!UICONTROL データセットタイプ]**、**[!UICONTROL ユーザー ID]**、**[!UICONTROL ID 名前空間]**、**[!UICONTROL タイムスタンプ]**&#x200B;は編集できません。 これらの設定を変更するには：
   >
   >1. 接続から既存のアドホックデータセットまたはリレーショナルデータセットを削除します。
   >1. 更新した設定を含む同じデータセットを接続に追加します。
   >

   接続からデータセットを削除するには、![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**&#x200B;を選択します。

   データセットに必要なすべての設定を行ったら、**[!UICONTROL 次へ]**&#x200B;を選択します。

1. ❷ **[!UICONTROL データセットのプレビュー]**&#x200B;には、最近取り込んだデータの簡単なデータセットに基づく各データセットのプレビューが表示されます。

   ![接続の一部としてデータセットを追加する際のデータセットのプレビュー](/help/connections/assets/add-dataset-preview.png)

   * テーブル内の各列の名前空間を表示するには、**[!UICONTROL 列名前空間を表示]**&#x200B;を有効にします。
   * サンプルデータを検索するには、![検索](/help/assets/icons/Search.svg)を使用します。
   * 表示する列を設定するには、![ColumnSetting](/help/assets/icons/ColumnSetting.svg)を選択します。 <br/> 「**[!UICONTROL テーブルをカスタマイズ]**」ダイアログ：
     1. 表に表示する列をSelectします。
     1. Select **[!UICONTROL 選択範囲を適用するには]**&#x200B;を適用し、選択範囲をキャンセルするには&#x200B;**[!UICONTROL キャンセル]**&#x200B;を適用します。
   * 配列またはオブジェクトデータを含む列のデータを表示するには、**[!UICONTROL 値]**&#x200B;を選択します。

   **[!UICONTROL データセット情報]** ペインには、データセットに関する詳細が表示されます。 **[!UICONTROL Schema]**&#x200B;または&#x200B;**[!UICONTROL Dataset]**&#x200B;の値をSelectして、Experience Platformのインターフェイスを新しいタブで開きます。

   * 接続からデータセットを削除するには、![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**&#x200B;を選択します。
   * 一歩引くには、**[!UICONTROL 戻る]**&#x200B;を選択します。
   * 接続へのデータセットの追加をキャンセルするには、**[!UICONTROL キャンセル]**&#x200B;を選択します。

1. データセット設定を適用するには、「**[!UICONTROL 適用]**」を選択します。 「**[!UICONTROL キャンセル]**」を選択すると、キャンセルします。


#### 統合プロファイルを作成できます

1. Select ![Edit](/help/assets/icons/Edit.svg) **[!UICONTROL Edit connection]**。
1. 編集するデータセットテーブルにリストされているデータセットのSelect ![詳細](/help/assets/icons/More.svg)。
1. ![編集](/help/assets/icons/Edit.svg) **[!UICONTROL データセットを編集]** を選択します。

1. **[!UICONTROL データセットを編集：_データセット名_]**&#x200B;ダイアログで[データセット設定](#dataset-settings)を指定します。

   ![データセットを編集](assets/edit-dataset-b2b.png)

   >[!NOTE]
   >
   >保存した接続の一部である[アドホック](#ad-hoc-dataset)データセットまたは[リレーショナル](#relational-dataset)データセットの&#x200B;**[!UICONTROL データセットタイプ]**、**[!UICONTROL ユーザー ID]**、**[!UICONTROL ID 名前空間]**、**[!UICONTROL タイムスタンプ]**&#x200B;は編集できません。 これらの設定を変更するには：
   >
   >1. 接続から既存のアドホックデータセットまたはリレーショナルデータセットを削除します。
   >1. 更新した設定を含む同じデータセットを接続に追加します。
   >

1. データセット設定を適用するには、「**[!UICONTROL 適用]**」を選択します。 「**[!UICONTROL キャンセル]**」を選択すると、キャンセルします。

### データセット設定

データセットの追加や既存のデータセットの編集を行う場合は、データセットごとにデータセット設定を指定します。 利用できる設定は、[&#x200B; データセットの種類](#dataset-types)と接続の種類（個人ベースまたは[!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} アカウントベース）によって異なります。

すべてのデータセットとデータセットタイプには、新しいデータを読み込むかどうかや、バックフィルをリクエストするかどうかなどの[一般的な設定と詳細](#general-dataset-settings-and-details)があります。



#### イベントデータセット {#event-dataset-settings}

<!-- RIdM: Lengthy contextual help due to not yey allowed public facing docs. Modify when public facing docs are allowed. -->

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter"
>title="行フィルタリングを有効にする"
>abstract="行フィルターは、Customer Journey Analytics に取り込むイベントを決定します。 包含ルールに一致するイベントのみが取り込まれます。 その他のイベントはすべて永続的に除外され、Customer Journey Analyticsでのレポート、セグメント化、分析には使用できません。<ul><li>最大 10 個のフィルターを作成できます。</li><li> フィルターの変更は、変更後に取り込まれた新しいデータにのみ適用され、以前に取り込まれたデータに遡って影響を与えたり、過去のバックフィルをトリガーしたりすることはありません。</li></ul>"

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_field"
>title="フィールド"
>abstract="条件に使用するデータセットのフィールドをSelectします。 任意のタイプの任意のフィールドを使用できます。"

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_operator"
>title="条件"
>abstract="演算子を選択します。 演算子は、選択したフィールドを値に対して検証するために使用されます。"

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_values"
>title="値"
>abstract="1 つ以上の値を入力します。 正確な文字列値が使用されます。 値を区切るにはコンマを使用します。 各コンマ区切り値は一意と見なされ、条件に含まれます。"

イベントデータセットの特定の設定は、接続のタイプによって異なります。

##### ユーザーベースの接続

![イベントデータセット設定：B2C](assets/event-dataset-settings-b2c.png)

人物ベースの接続におけるイベントデータセットの場合は、次を指定できます。

| 設定 | 説明 |
| --- | --- |
| **[!UICONTROL ユーザー ID]** | 使用可能な ID のドロップダウンメニューからユーザー ID を選択します。 これらの ID は、Experience Platform のデータセットのスキーマで定義されています。 ユーザー ID として ID マップを使用する方法について詳しくは、[ユーザー ID としての ID マップの使用](#use-identity-map-as-a-person-id)を参照してください。<p>選択できるユーザー ID がない場合は、スキーマでユーザー ID が定義されていないことを意味します。 詳しくは、[UI で ID フィールドを定義](https://experienceleague.adobe.com/ja/docs/experience-platform/xdm/ui/fields/identity)を参照してください。 <p>選択したユーザー ID の値は、大文字と小文字を区別すると見なされます。 例えば、`abc123` と `ABC123` は 2 つの異なる値です。<p>イベントデータセットのユーザー ID として選択した ID の値がレコードに含まれていない場合、そのレコードはスキップされます。 |
| **[!UICONTROL ID ステッチを有効にする]** | このイベントデータセットのID ステッチ [&#128279;](/help/stitching/overview.md)を有効にするには、Selectを使用します。 |
| **[!UICONTROL タイムスタンプ]** | この設定は、Experience Platform のイベントベースのスキーマにおけるデフォルトのタイムスタンプフィールドに自動的に設定されます。 |
| **[!UICONTROL 行のフィルタリングを有効にする]** | Selectで[行のフィルタリングを有効にする](#enable-row-filtering)。 |
| **[!UICONTROL データソースタイプ]** | データソースのタイプを選択します。 データソースのタイプを以下に示します。 <ul><li>[!UICONTROL Web データ]</li><li>[!UICONTROL モバイルアプリデータ]</li><li>[!UICONTROL POS データ]</li><li>[!UICONTROL CRM データ]</li><li>[!UICONTROL サーベイデータ]</li><li>[!UICONTROL コールセンターデータ]</li><li>[!UICONTROL 製品データ]</li><li> [!UICONTROL アカウントデータ]</li><li> [!UICONTROL トランザクションデータ]</li><li>[!UICONTROL 顧客フィードバックデータ]</li><li> [!UICONTROL その他]</li></ul>このフィールドは、使用中のデータソースのタイプを調査するために使用します。 |
| **[!UICONTROL データソースの説明]** | データソースのタイプとして「その他」を選択した場合のデータソースの説明。 |


##### アカウントベースの接続

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

アカウントベースの接続のイベントデータセットの場合は、次を指定できます。

![イベントデータセット設定：B2C](assets/event-dataset-settings-b2b.png)

| 設定 | 説明 |
| --- | --- |
| **[!UICONTROL グローバルアカウント ID]** | 接続にコンテナとしてグローバルアカウントを追加した際に適用されます。<br/>Select Experience Platformのデータセットスキーマで定義された利用可能な非IDまたは非ID ID フィールドからグローバルアカウント ID （アカウントの一意のID）を取得します。 ユーザーとアカウントのデータセットで関連するアカウント ID 情報が常に使用できない場合、含まれる値が行レベルでの一意のアカウント識別子として使用されます。  <p>イベントデータセットのアカウント ID として選択した ID の値がレコードに含まれていない場合、そのレコードはスキップされます。 |
| **[!UICONTROL アカウント ID]** | Experience Platform のデータセットのスキーマで定義されている使用可能な ID からアカウント ID（アカウントの一意の ID）を選択します。 接続にコンテナとしてグローバルアカウントを追加していない際に適用されます。 |
| **[!UICONTROL 商談 ID]** | Experience Platform のデータセットのスキーマで定義されている使用可能な ID からオポチュニティ ID（オポチュニティの一意の ID）を選択します。 |
| **[!UICONTROL 購買グループ ID]** | Experience Platform のデータセットのスキーマで定義されている使用可能な ID から購買グループ ID（購買グループの一意の ID）を選択します。 |
| **[!UICONTROL ユーザー ID]** | 使用可能な ID のドロップダウンメニューからユーザー ID を選択します。 これらの ID は、Experience Platform 内のデータセットのスキーマで定義されています。 ユーザー ID として ID マップを使用する方法について詳しくは、[ユーザー ID としての ID マップの使用](#id-map)を参照してください。<p>選択するユーザー ID がない場合は、1 つ以上のユーザー ID がスキーマで定義されていないことを意味します。 詳しくは、[UI で ID フィールドを定義](https://experienceleague.adobe.com/ja/docs/experience-platform/xdm/ui/fields/identity)を参照してください。 <p>選択したユーザー ID の値は、大文字と小文字を区別すると見なされます。 例えば、`abc123` と `ABC123` は 2 つの異なる値です。 |
| **[!UICONTROL タイムスタンプ]** | この設定は、Experience Platform のイベントベースのスキーマからデフォルトのタイムスタンプフィールドへと自動的に設定されます。 |
| **[!UICONTROL データソースタイプ]** | データソースのタイプを選択します。 データソースのタイプを以下に示します。 <ul><li>[!UICONTROL Web データ]</li><li>[!UICONTROL モバイルアプリデータ]</li><li>[!UICONTROL POS データ]</li><li>[!UICONTROL CRM データ]</li><li>[!UICONTROL サーベイデータ]</li><li>[!UICONTROL コールセンターデータ]</li><li>[!UICONTROL 製品データ]</li><li> [!UICONTROL アカウントデータ]</li><li> [!UICONTROL トランザクションデータ]</li><li>[!UICONTROL 顧客フィードバックデータ]</li><li> [!UICONTROL その他]</li></ul>このフィールドは、使用中のデータソースのタイプを調査するために使用します。 |
| **[!UICONTROL データソースの説明]** | データソースのタイプとして「その他」を選択した場合のデータソースの説明。 |
| **[!UICONTROL 行のフィルタリングを有効にする]** | Selectで[行のフィルタリングを有効にする](#enable-row-filtering)。 |


##### 行フィルタリングを有効にする

Customer Journey Analyticsに取り込むイベントを判断するには、行のフィルタリングを有効にします。 条件に一致するイベントのみが取り込まれます。 その他のイベントはすべて永続的に除外され、Customer Journey Analyticsでのレポート、セグメント化、分析には使用できません。

* 最大10件の条件を作成できます。
* 行フィルタリングの条件の変更は、変更後に取り込まれた新しいデータにのみ適用され、以前に取り込まれたデータに過去にさかのぼって影響したり、過去のバックフィルをトリガーしたりすることはありません。

>[!CAUTION]
>
>行のフィルタリングを慎重に使用します。 取り込み中に除外された行は、フィルターを削除して復元できません。 除外された履歴データを回復するには、完全なバックフィルが必要です。
>

接続を保存すると、任意のイベントデータセットに対して有効になっている行フィルタリングが、その時点から取り込まれた新しい行に適用されます。 Customer Journey Analyticsに既に取り込まれている現在の取り込み行は更新されません。

既存の取り込まれた履歴データは、自動的には再処理されません。 行のフィルタリング条件を履歴データに適用する必要がある場合は、データセットのバックフィルが必要です。 現時点では、過去のバックフィルにはエンジニアリングの支援が必要であり、お客様は過去のバックフィルを直接開始することはできません。


![行のフィルタリングを有効にする](./assets/enable-row-filtering.png)
条件を追加するには：

1. ![AddCircle](/help/assets/icons/AddCircle.svg) **[!UICONTROL 条件を追加]**&#x200B;を選択します。
1. 条件の詳細を指定します。
   1. イベントデータからフィールドを選択するには、**[!UICONTROL フィールド]** ドロップダウンメニューを使用します。 イベントデータセットに関連付けられたスキーマで定義されているすべてのフィールドを選択できます。
   1. オペレーターを選択するには、**[!UICONTROL オペレーター]** ドロップダウンメニューを使用します。 次のいずれかを選択できます。
      * **[!UICONTROL が]**&#x200B;に等しい。 選択したフィールドが指定した値に等しい行を含めます。
      * **[!UICONTROL が]**&#x200B;のいずれかに等しい。 選択したフィールドが指定した値のいずれかに等しい行を含めます。
      * **[!UICONTROL は]**&#x200B;と等しくありません。 選択したフィールドが指定した値と等しくない行を含めます。
      * **[!UICONTROL はいずれも]**&#x200B;と等しくありません。 選択したフィールドが指定した値と等しくない行を含めます。
   1. 1 つ以上の値を入力します。 正確な文字列値が使用されます。 値を区切るには、コンマ （`,`）を使用します。 各コンマ区切り値は一意と見なされ、条件に含まれます。 緑の![&#x200B; チェックマーク &#x200B;](/help/assets/icons/Checkmark.svg)は、有効な入力を示します。

条件を削除するには：

* 条件内のSelect ![CrossSize300](/help/assets/icons/CrossSize300.svg)。

条件を組み合わせるには：

* 各追加条件は、演算子&#x200B;**[!UICONTROL <span style="color: white; background-color: #1473e6;">および</span>]**&#x200B;または&#x200B;**[!UICONTROL <span style="color: white; background-color: #d83790;">または</span>]**&#x200B;を使用して、前の条件に結合されます。 値を切り替えるには、演算子をSelectします。

#### Profile データセット

プロファイルデータセットの特定の設定は、接続のタイプによって異なります。


##### ユーザーベースの接続

![プロファイルデータセット設定 B2C](assets/profile-dataset-settings-b2c.png)

人物ベースの接続におけるプロファイルデータセットの場合は、次を指定します。

| 設定 | 説明 |
| --- | --- |
| **[!UICONTROL ユーザー ID]** | 使用可能な ID のドロップダウンメニューからユーザー ID を選択します。 これらの ID は、Experience Platform のデータセットのスキーマで定義されています。 ユーザー ID として ID マップを使用する方法について詳しくは、[ユーザー ID としての ID マップの使用](#id-map)を参照してください。<p>選択できるユーザー ID がない場合は、スキーマにユーザー ID が定義されていません。 詳しくは、[UI で ID フィールドを定義](https://experienceleague.adobe.com/ja/docs/experience-platform/xdm/ui/fields/identity)を参照してください。 <p>選択したユーザー ID の値は、大文字と小文字を区別するものと見なされます。 例えば、`abc123` と `ABC123` は 2 つの異なる値です。 <p>プロファイルデータセットのユーザー ID として選択した ID の値がレコードに含まれていない場合、そのレコードはスキップされます。 |
| **[!UICONTROL データソースタイプ]** | データソースのタイプを選択します。 データソースのタイプを以下に示します。 <ul><li>[!UICONTROL Web データ]</li><li>[!UICONTROL モバイルアプリデータ]</li><li>[!UICONTROL POS データ]</li><li>[!UICONTROL CRM データ]</li><li>[!UICONTROL サーベイデータ]</li><li>[!UICONTROL コールセンターデータ]</li><li>[!UICONTROL 製品データ]</li><li> [!UICONTROL アカウントデータ]</li><li> [!UICONTROL トランザクションデータ]</li><li>[!UICONTROL 顧客フィードバックデータ]</li><li> [!UICONTROL その他]</li></ul>このフィールドは、使用中のデータソースのタイプを調査するために使用します。 |
| **[!UICONTROL データソースの説明]** | データソースのタイプとして「その他」を選択した場合のデータソースの説明。 |

#### アカウントベースの接続

![プロファイルデータセット設定 B2C](assets/profile-dataset-settings-b2b.png)

アカウントベースの接続のプロファイルデータセットの場合は、次を指定します。

| 設定 | 説明 |
| --- | --- |
| **[!UICONTROL ユーザー ID]** | 使用可能な ID のドロップダウンメニューからユーザー ID を選択します。 これらの ID は、Experience Platform のデータセットのスキーマで定義されています。 ユーザー ID として ID マップを使用する方法について詳しくは、[ユーザー ID としての ID マップの使用](#id-map)を参照してください。<p>選択できるユーザー ID がない場合は、スキーマにユーザー ID が定義されていません。 詳しくは、[UI で ID フィールドを定義](https://experienceleague.adobe.com/ja/docs/experience-platform/xdm/ui/fields/identity)を参照してください。 <p>選択したユーザー ID の値は、大文字と小文字を区別するものと見なされます。 例えば、`abc123` と `ABC123` は 2 つの異なる値です。 <p>プロファイルデータセットのユーザー ID として選択した ID の値がレコードに含まれていない場合、そのレコードはスキップされます。 |
| **[!UICONTROL グローバルアカウントフィールド]** | 使用可能な ID のドロップダウンメニューから、データセットのアカウントベースのレポートをサポートするグローバルアカウントフィールドを選択します。 接続にコンテナとしてグローバルアカウントを追加した際に適用されます。 |
| **[!UICONTROL アカウントフィールド]** | 使用可能な ID のドロップダウンメニューから、データセットのアカウントベースのレポートをサポートするアカウントフィールドを選択します。 接続にコンテナとしてグローバルアカウントを追加していない際に適用されます。 |
| **[!UICONTROL データソースタイプ]** | データソースのタイプを選択します。 データソースのタイプを以下に示します。 <ul><li>[!UICONTROL Web データ]</li><li>[!UICONTROL モバイルアプリデータ]</li><li>[!UICONTROL POS データ]</li><li>[!UICONTROL CRM データ]</li><li>[!UICONTROL サーベイデータ]</li><li>[!UICONTROL コールセンターデータ]</li><li>[!UICONTROL 製品データ]</li><li> [!UICONTROL アカウントデータ]</li><li> [!UICONTROL トランザクションデータ]</li><li>[!UICONTROL 顧客フィードバックデータ]</li><li> [!UICONTROL その他]</li></ul>このフィールドは、使用中のデータソースのタイプを調査するために使用します。 |
| **[!UICONTROL データソースの説明]** | データソースのタイプとして「その他」を選択した場合のデータソースの説明。 |

#### ルックアップデータセット

ルックアップデータセットの特定の設定は、接続のタイプによって異なります。

##### ユーザーベースの接続

![ルックアップイベントデータセット設定：ユーザーベース](assets/lookup-dataset-settings-b2c.png)

人物ベース接続のルックアップデータセットの場合は、次を指定します。

| 設定 | 説明 |
|---|---|
| **[!UICONTROL キー]** | ルックアップデータセットに使用するキーです。 <p>ルックアップデータセット用に選択したキーの値がレコードに含まれていない場合、そのレコードはスキップされます。 |
| **[!UICONTROL 一致するキー]** | いずれかのイベントデータセットで結合するための一致するキーです。 このリストが空の場合は、イベントデータセットを追加または設定していない可能性があります。 |
| **[!UICONTROL データソースタイプ]** | データソースのタイプを選択します。 データソースのタイプを以下に示します。 <ul><li>[!UICONTROL Web データ]</li><li>[!UICONTROL モバイルアプリデータ]</li><li>[!UICONTROL POS データ]</li><li>[!UICONTROL CRM データ]</li><li>[!UICONTROL サーベイデータ]</li><li>[!UICONTROL コールセンターデータ]</li><li>[!UICONTROL 製品データ]</li><li> [!UICONTROL アカウントデータ]</li><li> [!UICONTROL トランザクションデータ]</li><li>[!UICONTROL 顧客フィードバックデータ]</li><li> [!UICONTROL その他]</li></ul>このフィールドは、使用中のデータソースのタイプを調査するために使用します。 |
| **[!UICONTROL データソースの説明]** | データソースのタイプとして「その他」を選択した場合のデータソースの説明。 |
| **[!UICONTROL データセットを変換]** | 特定の B2B ルックアップデータセットでは、適切な B2B 人ベースのレポート作成シナリオに対応するようにデータセットの変換を有効にすることができます。 詳しくは、[B2B ルックアップ用にデータセットを変換](transform-datasets-b2b-lookups.md)を参照してください。 |



##### アカウントベースの接続

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

![ルックアップイベントデータセット設定：アカウントベース](assets/lookup-dataset-settings-b2b.png)

アカウントベースの接続のルックアップデータセットの場合は、次を指定できます。

| 設定 | 説明 |
|---|---|
| **[!UICONTROL キー]** | ルックアップデータセットに使用するキーです。 <p>ルックアップデータセット用に選択したキーの値がレコードに含まれていない場合、そのレコードはスキップされます。 |
| **[!UICONTROL 一致するキータイプ]** | データセットを結合する方法として、「**[!UICONTROL フィールドによる一致]**」または「**[!UICONTROL コンテナによる一致]**」を選択します。 詳しくは、[フィールドのコンテナによる一致](/help/getting-started/cja-b2b-concepts-features.md#match-by-container-or-field)を参照してください。 |
| **[!UICONTROL 一致するキー]** | いずれかのイベントデータセットで結合するための一致するキーです。 このリストが空の場合は、イベントデータセットを追加または設定していない可能性があります。 <br/><br/>選択した&#x200B;**[!UICONTROL 一致するキータイプ]**&#x200B;に基づいて、適切な値を選択します。<ul><li>**[!UICONTROL フィールドによる一致]**：![フィールドによる一致](assets/match-by-field.png)<br/>**[!UICONTROL 一致するキー]**&#x200B;ドロップダウンメニューから、イベントデータセットの 1 つと結合するフィールドを選択します。 このリストが空の場合は、イベントデータセットを追加または設定していない可能性があります。</li><li>**[!UICONTROL コンテナによる一致]**：![コンテナによる一致](assets/match-by-container.png)<br/>**[!UICONTROL 一致するキー]**&#x200B;ドロップダウンメニューから、イベントデータセットの 1 つとの結合に使用するコンテナを選択します。 接続の設定の一部として含めたコンテナによって、選択できるコンテナが決まります。</li></ul> |
| **[!UICONTROL グローバルアカウントフィールド]** | アカウントベースのレポートに使用するグローバルアカウント ID。 |



#### 概要データセット

概要データセットには次の特定の設定があります。

| 設定 | 説明 |
|---|---|
| **[!UICONTROL タイムスタンプ]** | この設定は、Experience Platform のイベントベースのスキーマにおけるデフォルトのタイムスタンプフィールドに自動的に設定されます。 |
| **[!UICONTROL タイムゾーン]** | 時系列の概要データに適したタイムゾーンを選択します。 |
| **[!UICONTROL 精度]** | 概要データを集計するために使用される時間枠を表します（現在は時間または日）。 データセット内のデータから派生します。 |


#### アドホックデータセット

>[!NOTE]
>
>設定および選択は可能ですが、パフォーマンス上の理由から、時系列（イベント、概要）データにアドホックデータセットを使用することは避けてください。 リレーショナルデータセットまたは汎用 XDM ベースのデータセットは、アドホックデータセットよりも時系列データにはるかに適しています。

アドホックデータセットには次の特定の設定があります。

| 設定 | 選択したデータセットタイプ | 説明 |
|---|---|---|
| **[!UICONTROL データセットタイプ]** | 該当なし | アドホックデータセット内のデータのタイプ。 使用可能な値は、**[!UICONTROL Event]**、**[!UICONTROL Profile]** （[!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}では使用できません）、**[!UICONTROL Lookup]**&#x200B;および&#x200B;**[!UICONTROL Summary]**&#x200B;です。 アカウントベースの接続にアドホックプロファイルデータを使用する場合は、**[!UICONTROL データセットの種類]**&#x200B;として&#x200B;**[!UICONTROL 参照]**&#x200B;を選択し、**[!UICONTROL キー]**&#x200B;と&#x200B;**[!UICONTROL 一致するキー]**&#x200B;を使用してアカウントデータを取り込みます。 |
| **[!UICONTROL ユーザー ID]** | イベント、プロファイル | アドホックまたはリレーショナルのスキーマから、ユーザー ID を表すフィールドを選択します。 このフィールドには、データセット内の任意のフィールドを指定できます。 **[!UICONTROL ID 名前空間フィールド]**&#x200B;または&#x200B;**[!UICONTROL 非 ID フィールド]**&#x200B;から選択します。 <br/>アドホックスキーマ内の 1 つ以上のフィールドに ID としてラベル付けされ、ID 名前空間がある場合にのみ、**[!UICONTROL ID 名前空間]**&#x200B;から識別子を選択できます。 |
| **[!UICONTROL ID 名前空間]** | イベント | **[!UICONTROL 非 ID]** フィールドからユーザー ID を選択した場合は、ID 名前空間を選択します。 |
| **[!UICONTROL タイムスタンプ]** | イベント、概要 | タイムスタンプフィールドを表すアドホックスキーマからフィールドを選択します。 このフィールドには、`DateTime` タイプの使用可能な任意のフィールドを指定できます。 |
| **[!UICONTROL キー]** | ルックアップ | ルックアップデータセットに使用するキーです。<br/>ルックアップデータセット用に選択したキーの値がレコードに含まれていない場合、そのレコードはスキップされます。 |
| **[!UICONTROL 一致するキー]** | ルックアップ | いずれかのイベントデータセットやルックアップデータセットで結合するための一致するキーです。 このリストが空の場合は、イベントデータセットやルックアップデータセットを追加または設定していない可能性があります。 |


#### リレーショナルデータセット

>[!NOTE]
>
>リレーショナルデータセットは主に、今後の Customer Journey Analytics 用の Adobe Experience Platform Data Mirror 機能をサポートするために使用されます。
>

{{relational-dataset-important}}

リレーショナルデータセットの特定の設定は次のとおりです。

| 設定 | 選択したデータセットタイプ | 説明 |
|---|---|---|
| **[!UICONTROL データセットタイプ]** | 該当なし | リレーショナルデータセット内のデータのタイプ。<br/> データセットに時系列データが含まれる場合、使用可能な値は&#x200B;**[!UICONTROL イベント]**&#x200B;と&#x200B;**[!UICONTROL 概要]**&#x200B;です。 <br/> データセットにレコードデータが含まれる場合、使用可能な値は&#x200B;**[!UICONTROL プロファイル]** （[!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}では使用できません）と&#x200B;**[!UICONTROL ルックアップ]**&#x200B;です。 アカウントベースの接続にリレーショナルプロファイルデータを使用する場合は、**[!UICONTROL データセットの種類]**&#x200B;として&#x200B;**[!UICONTROL 参照]**&#x200B;を選択し、**[!UICONTROL キー]**&#x200B;と&#x200B;**[!UICONTROL 一致するキー]**&#x200B;を使用してアカウントデータを取り込みます。 |
| **[!UICONTROL ユーザー ID]** | イベント、プロファイル | リレーショナルスキーマから、ユーザー ID を表すフィールドを選択します。 選択は、リレーショナルスキーマ内の、ID としてマークされ、ID 名前空間を持つフィールドのリストに制限されます。 |
| **[!UICONTROL タイムスタンプ]** | イベント、概要 | スキーマのタイムスタンプ記述子として定義されるフィールド。 このフィールドは自動的に入力されます。 |
| **[!UICONTROL キー]** | ルックアップ | ルックアップデータセットに使用するキーです。<br/>ルックアップデータセット用に選択したキーの値がレコードに含まれていない場合、そのレコードはスキップされます。 |
| **[!UICONTROL 一致するキー]** | ルックアップ | いずれかのイベントデータセットで結合するための一致するキーです。 このリストが空の場合は、イベントデータセットやルックアップデータセットを追加または設定していない可能性があります。 |


#### 一般的なデータセット設定と詳細

各（タイプの）データセットには、次の共通の設定があります。

{{common-dataset-settings}}


### 再取り込みデータ

場合によっては、1 つ以上のデータセットから接続にデータを再取り込みする必要があります。 アドホックデータセットまたはリレーショナルデータセットの場合は、[データセットを削除してから再度追加](#edit-a-dataset)する必要があります。 他のデータセットの場合は、設定を更新できます。 それには、次の手順を実行します。

1. データを再取り込みするデータセットの場合：

   1. 次のいずれかを変更します。

      * 既に取り込まれたイベントデータセットの識別子（ユーザー ID、アカウント ID、その他の ID）。
      * 既に取り込まれたプロファイルまたはルックアップデータセットのキー、一致するキー、一致するキータイプ（フィールドまたはコンテナ）。

      または、データセットで&#x200B;**[!UICONTROL 既存のすべてのデータをバックフィル]**&#x200B;を切り替えることもできます。

   1. データセットに変更を&#x200B;**[!UICONTROL 適用]**&#x200B;します。



1. 接続を&#x200B;**[!UICONTROL 保存]**&#x200B;します。 特定のデータセットのデータが再度取り込まれます。


### データセットの削除

データセットを削除すると、削除の影響について通知されます。 データセットを削除すると、関連するすべての接続、データビュー、プロジェクトに影響を与える場合があります。 また、接続内の 1 つのみのイベントまたは概要データセットを削除する場合は、別のイベントや概要データセットを追加するよう求めるプロンプトが表示されます。 少なくとも 1 つのイベントまたは概要データセットを含む接続のみを保存できます。


### 過去のバックフィル

インターフェイスで ![履歴](/help/assets/icons/History.svg) **[!UICONTROL 過去のバックフィル]** を選択すると、**[!UICONTROL 過去のバックフィル：_データセットの名前_]**&#x200B;ダイアログにデータセットからの最新のバックフィルが表示されます。


## 接続プレビュー {#preview}

作成した接続をプレビューするには、接続設定ダイアログの ![ページ検索](/help/assets/icons/PageSearch.svg) **[!UICONTROL 接続プレビュー]** を選択します。

![接続プレビュー](assets/create-conn4.png)

このプレビューには、接続設定の一覧を示す列がいくつか含まれています。 表示される列タイプは、個々のデータセットによって異なります。


## 接続マップ

接続の一部であるデータセット間の関係のマップを表示するには、接続設定ダイアログの ![グラフパス](/help/assets/icons/GraphPathing.svg) **[!UICONTROL 接続マップ]** を選択します。

![接続マップ](assets/connectionmap.png)

このマップは、接続をどのように定義したかをより深く理解するのに役立ちます。 また、コンテナと識別子を使用して、イベント、プロファイル、ルックアップ、概要データセット間の関係を設定する方法も必要です。


## ルックアップキーおよびルックアップ値としての数値フィールドの使用 {#numeric}

このルックアップ機能は、文字列ベースのキーフィールドに、コストやマージンなどの数値フィールドを追加する場合に便利です。 この機能を使用すると、キーまたは値として、数値をルックアップの一部にすることができます。 ルックアップスキーマでは、商品名、COG、マーケティングコスト、マージンに数値が関連付けられている場合があります。 次の例は、Adobe Experience Platform のルックアップスキーマです。

![ルックアップスキーマ](assets/schema.png)

これらの値を指標またはディメンションとして Customer Journey Analytics レポートに取り込むことができるようになりました。 接続を設定してルックアップデータセットを取り込む際に、データセットを編集して[!UICONTROL キー]と[!UICONTROL 一致するキー]を選択できます。

![データセットを編集](assets/lookup-dataset.png)

この接続に基づいてデータビューを設定すると、数値がコンポーネントとしてデータビューに追加されます。 このデータビューに基づくプロジェクトでは、これらの数値についてレポートできます。

## ID マップをユーザー ID として使用 {#id-map}

Customer Journey Analytics では、ユーザー ID に ID マップを使用できます。 ID マップは、キーと値のペアをアップロードできるマップデータ構造です。 キーは ID 名前空間で、値は ID 値を保持する構造体です。 アップロードされた各行／イベントに ID マップが存在し、それに応じて各行に対して値が設定されます。

ID マップは、[ExperienceEvent XDM](https://experienceleague.adobe.com/ja/docs/experience-platform/xdm/home) クラスに基づくスキーマを使用するデータセットで使用できます。 Customer Journey Analytics の接続に含めるデータセットを選択する場合、プライマリ ID としてフィールドを選択するか、ID マップを選択するかを指定できます。

![](assets/idmap1.png)

「ID マップ」を選択すると、次の 2 つの追加の設定オプションが表示されます。

| オプション | 説明 |
|---|---|
| **[!UICONTROL プライマリ ID名前空間を使用]** | このオプションでは、Customer Journey Analytics に対し、`primary=true` 属性でマークされた ID マップ内の ID を検索し、その行のユーザー ID として使用します。 この ID は、Experience Platform でパーティション分割に使用するプライマリキーです。 また、この ID は、Customer Journey Analytics のユーザー ID として使用する最有力候補でもあります（Customer Journey Analytics 接続でのデータセットの設定方法に応じて異なります）。 |
| **[!UICONTROL 名前空間]** | （このオプションは、プライマリ ID名前空間を使用しない場合にのみ使用できます）。 ID 名前空間は、[Experience Platform ID サービス](https://experienceleague.adobe.com/ja/docs/experience-platform/identity/features/namespaces)のコンポーネントです。 名前空間は、ID が関連付けられているコンテキストを示します。 名前空間を指定すると、Customer Journey Analytics は各行の ID マップでこの名前空間キーを検索し、その名前空間の ID をその行のユーザー ID として使用します。 Customer Journey Analytics は、すべての行の完全なデータセットスキャンを実行して、存在する名前空間を判断することはできません。そのため、使用可能なすべての名前空間がドロップダウンメニューに表示されます。 データ内で指定されている名前空間を把握します。これらの名前空間は自動検出されません。 |

{style="table-layout:auto"}

### ID マップのエッジケース {#id-map-edge}

次の表に、エッジケースが存在する場合の 2 つの設定オプションと、その処理方法を示します。

| オプション | ID マップに ID が存在しない | 複数の ID、プライマリに指定されているものはない | 複数の ID がプライマリとして指定されている | 単一の ID、プライマリか非プライマリか指定されている | ID がプライマリとして指定されている無効な名前空間 |
|---|---|---|---|---|---|
| **[!UICONTROL プライマリ ID名前空間を使用] オン**<br/>![&#x200B; プライマリ ID名前空間を使用](assets/use-primary-identity-namespace.png) | Customer Journey Analytics によって行が削除されます。 | プライマリ ID が指定されていないので、Customer Journey Analytics によって行が削除されます。 | すべての名前空間の下で、プライマリと指定されたすべての ID がリストに抽出されます。 その後、アルファベット順に並べ替えられます。この新しい並べ替えでは、最初の ID を持つ最初の名前空間がユーザー ID として使用されます。 | 単一の ID がユーザー ID として使用されます。 | 名前空間が無効である（Adobe Experience Platform に存在しない）場合でも、Customer Journey Analytics は、その名前空間のプライマリ ID をユーザー ID として使用します。 |
| **[!UICONTROL 特定のID マップ名前空間]が選択されました**<br/>![&#x200B; プライマリ ID名前空間を使用していません](assets/not-use-primary-identity-namespace.png) | Customer Journey Analytics によって行が削除されます。 | 選択した名前空間に属するすべての ID がリストに抽出され、最初の ID がユーザー ID として使用されます。 | 選択した名前空間に属するすべての ID がリストに抽出され、最初の ID がユーザー ID として使用されます。 | 選択した名前空間に属するすべての ID がリストに抽出され、最初の ID がユーザー ID として使用されます。 | 選択した名前空間に属するすべての ID がリストに抽出され、最初の ID がユーザー ID として使用されます。 （接続の作成時には有効な名前空間のみを選択できるので、無効な名前空間／ID をユーザー ID として使用することはできません）。 |

{style="table-layout:auto"}

## 毎日のイベントの平均数を計算する {#average-number}

この計算は、接続内のすべてのデータセットに対して実行されます。

1. [Adobe Experience Platform クエリサービス](https://experienceleague.adobe.com/ja/docs/experience-platform/query/home)に移動して、クエリを作成します。

   クエリは次のようになります。

   ```
   Select AVG(A.total_events) from (Select DISTINCT COUNT (*) as total_events, date(TIMESTAMP) from analytics_demo_data GROUP BY 2 Having total_events>0) A;
   ```

   この例では、「analytics_demo_data」がデータセットの名前です。

2. Adobe Experience Platform に存在するすべてのデータセットを表示するために、`Show Tables` クエリを実行します。


>[!MORELIKETHIS]
>
>* [データ取り込みの概要](/help/data-ingestion/data-ingestion.md)
>* ブログ：[Adobe Customer Journey Analytics でイベント、ルックアップ、プロファイルのデータセットを活用する方法](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/how-to-leverage-event-lookup-and-profile-datasets-in-adobe-customer-journey-analytics-12699?lang=ja)

