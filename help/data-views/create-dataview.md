---
title: データビューの作成または編集
description: データビューを作成または編集するときに設定できるすべての設定について説明します。
exl-id: 02494ef6-cc32-43e8-84a4-6149e50b9d78
solution: Customer Journey Analytics
feature: Data Views
role: Admin
TQID: 'https://experienceleague.adobe.com/EXiKrWVfmMRgZ4GF0OR410Mr2-P5IEjPy3Hf0FmRDJ8'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: b3197353-f189-4932-8378-3f3bc40e6071
    internal-label: Data management
subfeature_v2:
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: cb6c7d24-631f-46e5-9e39-3a2705f73962
    internal-label: Calendar
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: e44e560d-5e5c-4a5f-9a87-eb8adbb817af
    internal-label: Calculated metrics
  - id: e1471301-a189-438e-8d48-264a8db508a6
    internal-label: Data views
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: bee7d50a93c222e945f8a5f9a30e50a410d3f1f2
workflow-type: tm+mt
source-wordcount: '3274'
ht-degree: 74%
---
# データビューの作成または編集

データビューを作成するには、スキーマ要素から指標やディメンションを作成するか、標準コンポーネントを使用する必要があります。 ほとんどのスキーマ要素は、ビジネスの要件に応じて、ディメンションまたは指標のいずれかになります。 スキーマ要素をデータビューにドラッグすると、右側にオプションが表示され、Customer Journey Analytics でのディメンションや指標の動作を調整できます。


>[!BEGINSHADEBOX]

デモビデオについて詳しくは、![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [データビューの作成または編集](https://experienceleague.adobe.com/ja/docs/customer-journey-analytics-learn/tutorials/data-views/overview-of-configuring-data-views-for-cja){target="_blank"}を参照してください。

>[!ENDSHADEBOX]


データビューを作成または編集するには：

1. [Customer Journey Analytics](https://analytics.adobe.com) にログインし、上部のメニューにある&#x200B;**[!UICONTROL データ管理]**&#x200B;から、オプションで「**[!UICONTROL データビュー]**」を選択します。
1. データビューを作成するには、「**[!UICONTROL 新しいデータビューを作成]**」を選択します。 または、データビューのリストから既存のデータビューを選択して編集することもできます。


## 設定 {#configure}

新規または既存のデータビューを設定するには：

![個別のコンテナータブを使用したデータビューの設定](assets/data-view-configure-containers.png)



1. 「**[!UICONTROL 設定]**」タブを選択します（まだアクティブでない場合）。
1. **[!UICONTROL 設定]**、**[!UICONTROL 互換性]**、**[!UICONTROL AI設定]**、および&#x200B;**[!UICONTROL カレンダー]**&#x200B;の詳細を指定します（以下を参照）。
1. 「**[!UICONTROL 保存して続行]**」を選択して、新規または既存のデータ ビューの設定を続行します。 「**[!UICONTROL 保存]**」を選択して、既存のデータビューの設定を保存します。


### 設定 {#configure-settings}

>[!CONTEXTUALHELP]
>id="dataview_externalid"
>title="外部 ID"
>abstract="外部 ID を変更すると、ビジネスインテリジェンスツールなどの外部ソースでのデータビュー名の表示方法に影響を与えます。"


データビューの包括的な設定を提供します。

| 設定 | 説明 |
| --- | --- |
| **[!UICONTROL 接続]** | このフィールドは、データビューを、1 つ以上の Adobe Experience Platform データセットを含む、以前確立した接続にリンクします。 |
| **[!UICONTROL 名前]** | 必須。 データビューの名前。 この値は、Analysis Workspace の右上のドロップダウンメニューに表示されます。 |
| **[!UICONTROL 外部 ID]** | 必須。 ビジネスインテリジェンスツールなどの外部ソースで使用できる、データビューの名前。 デフォルトは `unspecified` です。 外部 ID を指定しない場合、名前はデータビューの名前から生成され、スペースはアンダースコアに置き換えられます。 |
| **[!UICONTROL 説明]** | （オプション。 アドビは、データビューの存在理由や対象者をユーザーが理解できるよう、詳細な説明を使用することを推奨します。 |

{style="table-layout:auto"}

### 互換性 {#compatibility}


>[!CONTEXTUALHELP]
>id="dataview_dataviewsinadobejourneyoptimizer"
>title="Journey Optimizer のデータビュー"
>abstract="Customer Journey Analytics には、Adobe Journey Optimizer と互換性のある接続とデータビューが必要です。 デフォルトでは、接続とデータビューが作成されます。 または、このオプションを有効にして、Adobe Journey Optimizer レポートのデフォルトのデータビューとして設定することもできます。これにより、必要なコンポーネントがデータビューに追加され、データセットが接続に追加されます。"
>additional-url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/integrations/ajo#connection" text="追加されるコンポーネントとデータセット。"


Customer Journey Analytics だけでなく、Adobe Journey Optimizer を使用する際に適用できる設定を提供します。

このセクションは、Journey Optimizer がプロビジョニングされている管理者にのみ表示されます。

| 設定 | 説明 |
| --- | --- |
| [!UICONTROL **Adobe Journey Optimizer のデフォルトのデータビューとして設定**] | この設定オプションは、Journey Optimizer と Customer Journey Analytics 間のレポートを標準化します。 また、Customer Journey Analytics で Adobe Journey Optimizer データのアドバンス分析を実行することもできます（Journey Optimizer で![開く](/help/assets/icons/OpenInLight.svg) [!UICONTROL **CJA で分析**]&#x200B;を選択）。<p>このタイプの分析を実行するには、Journey Optimizer で Customer Journey Analytics データビューにアクセスする必要があります。<p>このオプションを有効にすると、サンドボックスの Journey Optimizer レポートで使用されるデフォルトのデータビューになります。</p><p>この設定オプションでは、自動的に次の操作を行います。</p><ul><li>Journey Optimizer で使用するために、Customer Journey Analytics の関連接続で必要なすべての Journey Optimizer データセットを設定する。</li><li>データビューに Journey Optimizer の指標とディメンションのセットを作成する（派生フィールドと計算指標を含む）。 これらすべての指標とディメンションにコンテキストラベルが自動的に設定されます。</li><li>このデータビューに関連付けられている接続で、「**[!UICONTROL CJA で使用]**」オプションが自動的に有効になります （このオプションについて詳しくは、[Customer Journey Analytics での Journey Optimizer 接続の使用](/help/connections/manage-connections.md)を参照してください）。<p>この設定を有効にした後に手動で無効にすると、接続および関連するデータビューはデフォルトの状態にリセットされます。 これにより、レポートのデータが変更される場合があります。</p></li></ul><p><p>このオプションを有効にする際は、次の点を考慮してください。 <ul><li>デフォルトのデータビューは後で変更できますが、変更すると Journey Optimizer レポートデータが変更される可能性があります。 このオプションを有効にした後に無効にすることを選択した場合は、新しいデフォルトのデータビューを選択するように求められます。</li><li>Customer Journey Analytics データビューでデータセット、ディメンションまたは指標を既に手動でカスタマイズしている場合は、この設定オプションを有効にしても、手動カスタマイズはそのまま保持されます。 このオプションでは、Journey Optimizer と Customer Journey Analytics 全体のレポートをさらに標準化する追加のカスタマイズを行います。 また、このオプションを有効にした後に、手動でカスタマイズすることもできます。</li><li>このオプションを選択した際、データビューに関連付けられた接続は削除できません。</li></ul>詳しくは、[Adobe Journey Optimizer と Adobe Customer Journey Analytics の統合](/help/integrations/ajo.md)を参照してください。 |

{style="table-layout:auto"}


### AI 設定 {#ai-settings}

<!-- FOLLOW-UP: The Enable for Data Insights Agent setting is still in the UI, but Data Insights Agent has been replaced by Coworker. Confirm with the SME what this setting does now and whether it will be renamed or removed. This contextual help block was moved here from the retired data-analysis-ai.md page; confirm that the in-product help still resolves. -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-enable-data-insights-data-view"
>title="Data Insights Agent を有効にする"
>abstract="このオプションを選択すると、Data Insights Agent で使用するためにこのデータビューが有効になります。 Data Insights Agent は、テキストプロンプトを使用してデータをすばやく分析できる生成 AI 対話型エージェントです。 データビューのコンポーネントと実際のデータを使用して、Analysis Workspace で関連するビジュアライゼーションを作成します。"

<!-- markdownlint-enable MD034 -->

Select **[!UICONTROL Data Insights Agentに対して有効にする]** Data Insights Agentのデータビューを有効にします。 Data Insights Agentは、テキストプロンプトを使用してデータを迅速に分析できる生成AI会話型エージェントです。 担当者は、データビューのコンポーネントと実際のデータを使用して、Analysis Workspaceで関連するビジュアライゼーションを作成します。


### カレンダー

データビューで使用するカレンダーの形式を示します。 同じ [接続](/help/connections/create-connection.md) に基づいて複数のデータビューを作成し、異なるカレンダータイプやタイムゾーンを設定できます。 これらのデータビューを使用すると、異なるカレンダータイプを使用するチームが、同じ基データを使用して、それぞれのニーズに対応できます。

| 設定 | 説明 |
| --- | --- |
| [!UICONTROL **タイムゾーン**] | データを表示するタイムゾーンを選択します。 夏時間を実施中のタイムゾーンを選択すると、それに合わせてデータが自動的に調整されます。 春に時計が 1 時間進められるときには、1 時間分の空白が生じます。 時計を 1 時間遅く調整する秋には、DST シフト中に 1 時間が繰り返されます。 |
| [!UICONTROL **カレンダータイプ**] | 月の週をグループ化する方法を指定します。<br>**グレゴリオ暦：**&#x200B;標準カレンダー形式。 四半期は月別にグループ化されます。<br>**4-5-4小売：**&#x200B;標準化された4-5-4小売カレンダー。 四半期の最初の月と最後の月は 4 週間、四半期の 2 番目の月は 5 週間になります。<br>**カスタム (4-5-4)：** 4-5-4 カレンダーと同様に、年の最初の日と、「追加」週を含む年を選択できる点が異なります。<br>**カスタム (4-4-5)：**&#x200B;各四半期の最初の月と 2 番目の月は 4 週間、各四半期の最後の週は 5 週間になります。<br>**カスタム (5-4-4)：** 各四半期の最初の月は 5 週で、2 番目と 3 番目の月は 4 週で構成されます。 |
| [!UICONTROL **年の最初の月**] と [!UICONTROL **週の最初の曜日**] | 西暦カレンダータイプに対して表示されます。 暦年の開始月と、各週の開始日を指定します。 |
| [!UICONTROL **現在の年の最初の日**] | カスタムのカレンダータイプに対して表示されます。 現在の年の開始日を指定します。 カレンダーでは、この値に基づいて各週の最初の曜日が自動的に書式設定されます。 |
| [!UICONTROL **「余分な」週が発生する年**] | ほとんどの 364 日間カレンダー（各 7 日からなる 52 週）では、毎年、余分な 1 週間が加算されるまで残りの日数が蓄積されます。 この追加の週は、その年の最後の月に追加されます。 余分な週を追加する年を指定します。<br><br/>**余分な週とうるう年**<br/>&#x200B;カスタム&#x200B;**[!UICONTROL カレンダータイプ]**（**[!UICONTROL カスタム（4-5-4）]**、**[!UICONTROL カスタム（4-4-5）]**&#x200B;または&#x200B;**[!UICONTROL カスタム（5-4-4）]**）を選択した場合、毎年、余分な 1 週間（7 日間）が加算されるまで残りの日数が蓄積されます。 この余分な週は、**[!UICONTROL 「余分な」週が発生する年]**&#x200B;で選択した年に追加されます。<br/><br/>うるう年は、**[!UICONTROL 「余分な」週が発生する年]**&#x200B;には意図的に表示されません。 ただし、うるう年でも 53 週間が含まれる場合があります。 うるう年に 53 週間が含まれるように適用するには、**[!UICONTROL 「余分な」週が発生する年]**&#x200B;からうるう年以外の年を選択し、目標のうるう年に対して累積日付ドリフトが最大 7 日加算されるようにします。 例：2024年に 53 週間ある場合は、「**[!UICONTROL 2019]**」を選択します。 2019年から2024年の間、日付ドリフトの合計は7日間（2020年（+2）、2021年（+1）、2022年（+1）、2023年（+1）、2024年（+2））となり、2024年の第53週となります。<br/><br/>現在の年の最初の日&#x200B;**の選択が影響を受します。**&#x200B;カレンダーのプレビューを使用して設定を確認します。 |

{style="table-layout:auto"}

## コンテナ

{{release-limited-testing-section}}


>[!BEGINTABS]

>[!TAB 標準]

![データビューの設定](assets/data-view-containers-b2c.png)

>[!TAB B2B Edition]

![データビュー B2B の設定](assets/data-view-containers-b2b.png)

>[!ENDTABS]

「**[!UICONTROL コンテナ]**」タブでは、システムコンテナの名前を変更し、カスタムコンテナを追加できます。

### システムコンテナ

データビューのコンテナの名前を指定します。 コンテナ名は、[セグメント](/help/components/segments/seg-overview.md#containers)でよく使用されます。

| コンテナ名 | 表示名（デフォルト） | 説明 |
| --- | --- | --- |
| globalAccount | [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL &#x200B; グローバルアカウント &#x200B;]** | [!UICONTROL &#x200B; グローバルアカウント &#x200B;] コンテナには、指定された時間枠内のグローバルアカウントのすべてのセッションとイベントが含まれます。 組織で別の用語を使用している場合は、ここでコンテナの名前を変更できます。 |
| ユーザー | **[!UICONTROL ユーザー]** | [!UICONTROL ユーザー]コンテナには、指定した期間内の訪問者に対するすべてのセッションとイベントが含まれます。 組織で別の用語（「訪問者」や「ユーザー」など）を使用している場合は、ここでコンテナの名前を変更できます。 |
| セッション | **[!UICONTROL セッション]** | [!UICONTROL セッション]コンテナでは、特定のセッションのページインタラクション、キャンペーンまたはコンバージョンを識別できます。 このコンテナの名前は、「訪問」または組織が指定したその他の用語に変更できます。 |
| 機会 | [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL 商談&#x200B;]** | [!UICONTROL 商談]コンテナには、指定した期間内の商談に対するすべてのセッションとイベントが含まれます。 組織で別の用語を使用している場合は、ここでコンテナの名前を変更できます。 |
| buyingGroup | [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL 購買グループ &#x200B;]** | [!UICONTROL 購買グループ]コンテナには、指定した期間内の購買グループに対するすべてのセッションとイベントが含まれます。 組織で別の用語を使用している場合は、ここでコンテナの名前を変更できます。 |
| イベント | **[!UICONTROL イベント]** | [!UICONTROL イベント] コンテナは、データセット内の個々のイベントを定義します。 組織で異なる用語（「ヒット」や「ページビュー」など）を使用している場合は、ここでコンテナの名前を変更できます。 |
| account | [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}<br/>**[!UICONTROL &#x200B; アカウント &#x200B;]** | [!UICONTROL アカウント]コンテナには、指定した期間内のアカウントに対するすべてのセッションとイベントが含まれます。 組織で別の用語を使用している場合は、ここでコンテナの名前を変更できます。 |

システムコンテナの名前を変更するには：

1. Select ![Edit](/help/assets/icons/Edit.svg): コンテナの&#x200B;**[!UICONTROL 表示名]**&#x200B;を編集します。
1. コンテナの新しい名前を定義します。
1. 「**[!UICONTROL 保存]**」を選択します。


### カスタムコンテナ

カスタムコンテナをデータビューに追加して、[&#x200B; サブイベント分析](/help/components/segments/sub-event.md)にこれらのコンテナを使用できるようにします。 カスタムコンテナは、次の場所から定義できます。

* 接続の一部であるデータセット内で使用可能なオブジェクトまたは配列。 例えば、**[!UICONTROL productListItems]**、**[!UICONTROL content_assets]**、または&#x200B;**[!UICONTROL placeContext.activePOIs]**&#x200B;とします。
* [Split](/help/data-views/derived-fields/derived-fields.md#split)関数を使用して配列を返す派生フィールド。
* [部分文字列](/help/data-views/component-settings/substring.md) コンポーネント設定と[区切り](/help/data-views/component-settings/substring.md#delimiter) オプションを使用して配列を返すように設定されたデータビューコンポーネント。

カスタムコンテナを追加するには：

1. Select **[!UICONTROL カスタムコンテナを追加]**。
1. **[!UICONTROL コンテナを追加]** ダイアログで、以下を行います。
   1. **[!UICONTROL Container]** ドロップダウンメニューからコンテナをSelectします。 例：**[!UICONTROL productListItems.productCategories]**。 選択すると、**[!UICONTROL スキーマパス]**&#x200B;と&#x200B;**[!UICONTROL スキーマタイプ]**&#x200B;の値が更新されます。

   1. コンテナの&#x200B;**[!UICONTROL 表示名]**&#x200B;を入力します。 例：`Product Categories`。
   1. 「**[!UICONTROL 保存]**」を選択します。

カスタムコンテナを編集するには：

1. **[!UICONTROL 表示名]**&#x200B;列のカスタムコンテナのSelect ![詳細](/help/assets/icons/More.svg)。
1. コンテキストメニューから ![編集](/help/assets/icons/Edit.svg) **[!UICONTROL 編集]** を選択します。
1. **[!UICONTROL コンテナを編集]** ダイアログで、次の操作を行います。
   1. **[!UICONTROL コンテナ]**&#x200B;または&#x200B;**[!UICONTROL 表示名]**&#x200B;またはその両方を変更します。
   1. 「**[!UICONTROL 保存]**」を選択します。

カスタムコンテナを削除するには：

1. 表示名列のカスタムコンテナのSelect ![詳細](/help/assets/icons/More.svg)。
1. Select ![削除](/help/assets/icons/Delete.svg) **[!UICONTROL 削除]**&#x200B;をコンテキストメニューから削除します。

   >[!NOTE]
   >
   >カスタムコンテナは確認せずに削除されます。
   >

カスタムコンテナのリストを変更するには：

1. Select ![ColumnSetting](/help/assets/icons/ColumnSetting.svg)。
1. **[!UICONTROL テーブルのカスタマイズ]**&#x200B;で：
   1. 表示する列をSelectします。
   1. 「**[!UICONTROL 保存]**」を選択します。


## コンポーネント

次に、データビューのコンポーネントを設定できます。つまり、スキーマ要素から指標とディメンションを作成できます。 また、標準コンポーネントも使用できます。

>[!IMPORTANT]
>
>1 つのデータビューに最大 5,000 個の指標と 5,000 個のディメンションを追加できます。

1. 「**[!UICONTROL コンポーネント]**」タブを選択します。

   ![「コンポーネント」タブ](assets/dataview-components.png)

   データセットを含む「[!UICONTROL 接続]」が左上に、その「[!UICONTROL スキーマフィールド]」が下に表示されます。  あらゆるデータビューには、イベント、人物、セッション指標、時間ディメンションなどの標準コンポーネントが含まれています。<ul><li>[&#x200B; カスタムコンテナ &#x200B;](#containers-1)を定義すると、指標は自動的に![ShowAllLayer](/help/assets/icons/ShowAllLayer.svg) **[!UICONTROL _カスタムコンテナ名&#x200B;_件]**&#x200B;として追加されます。</li><li>システムは、デフォルトで&#x200B;**[!UICONTROL は非推奨]** フィルターを適用しないため、非推奨のスキーマフィールドのみが表示されます。</li></ul>

1. ![検索アイコン](/help/assets/icons/Search.svg) **[!UICONTROL 「検索スキーマ」フィールド]**&#x200B;を使用してスキーマフィールドを検索するか、![フォルダー](/help/assets/icons/Folder.svg) **[!UICONTROL イベントデータセット]** または ![フォルダー](/help/assets/icons/Folder.svg) **[!UICONTROL ルックアップデータセット]** などのデータセットコレクションに移動してフィールドを検索します。 イベントデータセットの場合、![&#x200B; フォルダー](/help/assets/icons/Folder.svg) **[!UICONTROL XDM フィールド]**&#x200B;と![&#x200B; フォルダー](/help/assets/icons/Folder.svg) **[!UICONTROL アドホックおよびリレーショナルフィールド]**&#x200B;の個別のコレクションを使用できます。<br/>または、![&#x200B; データアイコン &#x200B;](/help/assets/icons/Data.svg) **派生フィールドの作成**&#x200B;を使用して派生フィールドを作成することもできます。 詳しくは、[派生フィールド](./derived-fields/derived-fields.md)を参照してください。

1. 特定のスキーマフィールドを見つけるか、派生フィールドを定義したら、左側のパネルから![&#x200B; ハンドルアイコン &#x200B;](/help/assets/icons/DragHandle.svg) **[!UICONTROL ページ名]**&#x200B;などのフィールドを&#x200B;**[!UICONTROL 指標]**&#x200B;または&#x200B;**[!UICONTROL ディメンション]** セクションの&#x200B;**[!UICONTROL 含まれるコンポーネント]**&#x200B;の下にドラッグします。
同じスキーマフィールドをディメンションまたは指標セクションに複数回ドラッグし、同じディメンションまたは指標を異なる方法で設定できます。 例えば、pageName フィールドから、右側の異なる[&#x200B; コンポーネント設定](component-settings/overview.md)を使用して、`Product Pages`および`Error pages` ディメンションを作成します。
スキーマフィールドフォルダーを左側のパネルからドラッグすると、フォルダー内のフィールドは適切なセクションに自動的に並べ替えられます。 文字列フィールドは [!UICONTROL ディメンション] セクションで終わり、数値スキーマタイプは [!UICONTROL 指標] セクションで終わります。 「**[!UICONTROL すべてを追加]**」をクリックして、すべてのスキーマフィールドをそれぞれのセクションに追加することもできます。

1. コンポーネントを選択します。右側に設定が表示されます。

   ![データビューコンポーネントの選択](assets/dataview-component-pagename.png)

   [コンポーネント設定](component-settings/overview.md) を使用してコンポーネントを設定します。 使用可能なコンポーネント設定は、そのコンポーネントがディメンションか指標か、およびスキーマのデータタイプによって異なります。 「設定」には次の項目が含まれます。

   * [[!UICONTROL アトリビューション]](component-settings/attribution.md)
   * [[!UICONTROL 動作]](component-settings/behavior.md)
   * [[!UICONTROL 書式]](component-settings/format.md)
   * [[!UICONTROL 値を含める / 除外]](component-settings/include-exclude-values.md)
   * [[!UICONTROL 指標の重複の除外]](component-settings/metric-deduplication.md)
   * [[!UICONTROL 値オプションなし]](component-settings/no-value-options.md)
   * [[!UICONTROL 永続性]](component-settings/persistence.md)
   * [[!UICONTROL 値のバケット化]](component-settings/value-bucketing.md)

1. 「**[!UICONTROL 保存して続行]**」を選択して、新規または既存のデータ ビューの設定を続行します。 「**[!UICONTROL 保存]**」を選択して、既存のデータビューの設定を保存します。

### 指標またはディメンションの複製

指標やディメンションを複製し、特定の設定を変更することは、単一のスキーマフィールドから複数の指標やディメンションを効率的に作成する方法です。 右上の指標またはディメンションの名前の下にある[!UICONTROL 重複]設定をSelectします。 新しいディメンションまたは指標を変更し、わかりやすい名前で保存します。

### スキーマフィールドまたはデータセットのフィルタリング

左側のパネルの![フィルターアイコン](/help/assets/icons/Filter.svg)スキーマフィールドは、[!UICONTROL データタイプ]、[!UICONTROL データセット]、[!UICONTROL データガバナンス]、[!UICONTROL その他]の条件（[!UICONTROL データを含む]、[!UICONTROL ID である]、[!UICONTROL 非推奨ではない]）によってフィルタリングできます。

![フィールドのフィルタリング](assets/dataview-components-filter.png)

>[!TIP]
>
>データビューでコンポーネントが正しく読み込まれず、エラーメッセージが表示される場合は、解決について[権限の欠如](../troubleshooting/lack-of-permissions.md)を参照してください。


### 含まれるコンポーネント {#included-components}

>[!CONTEXTUALHELP]
>id="dataview_includedcomponents_filter_datagovernance_custom"
>title="カスタムラベル"
>abstract="アドビが提供するラベルに加えて、組織に独自のカスタムラベルを定義することもできます。"
>additional-url="https://experienceleague.adobe.com/ja/docs/experience-platform/data-governance/labels/overview" text="データ使用状況ラベルの概要"

>[!CONTEXTUALHELP]
>id="dataview_includedcomponents_filter_datagovernance_contract"
>title="契約ラベル"
>abstract="(C) で始まる契約ラベルは、契約上の義務があるデータや、組織のデータガバナンス方針に関連するデータの分類に使用されます。"
>additional-url="https://experienceleague.adobe.com/ja/docs/experience-platform/data-governance/labels/overview" text="データ使用状況ラベルの概要"

>[!CONTEXTUALHELP]
>id="dataview_includedcomponents_filter_datagovernance_identity"
>title="ID ラベル"
>abstract="(I) で始まる ID ラベルは、個人の特定や個人への連絡に使用できるデータの分類に使用されます。"
>additional-url="https://experienceleague.adobe.com/ja/docs/experience-platform/data-governance/labels/overview" text="データ使用状況ラベルの概要"

>[!CONTEXTUALHELP]
>id="dataview_includedcomponents_filter_datagovernance_sensitive"
>title="機密ラベル"
>abstract="(S) で始まる機密ラベルは、自分自身および組織が機密性が高いと見なすデータの分類に使用されます。"
>additional-url="https://experienceleague.adobe.com/ja/docs/experience-platform/data-governance/labels/overview" text="データ使用状況ラベルの概要"


>[!CONTEXTUALHELP]
>id="dataview_includedcomponents_filter_datagovernance_partnerecosystem"
>title="パートナーエコシステム"
>abstract="パートナーエコシステム（P）ラベルは、サードパーティパートナーと共有されるデータの分類に使用されます。"
>additional-url="https://experienceleague.adobe.com/ja/docs/experience-platform/data-governance/labels/overview" text="データ使用状況ラベルの概要"

>[!CONTEXTUALHELP]
>id="dataview_includedcomponents_filter_datagovernance_policies"
>title="ポリシー"
>abstract="データコンプライアンスをサポートするには、データ使用ポリシーを実装します。 これらのポリシーでは、Experience Platform 内のデータに対して許可または制限されるマーケティングアクションについて説明します。 ポリシーフィルターは、有効なポリシーをデータビューに適用します。"
>additional-url="https://experienceleague.adobe.com/ja/docs/experience-platform/data-governance/labels/overview" text="データ使用状況ラベルの概要"


>[!CONTEXTUALHELP]
>id="dataview_includedcomponents_filter_datagovernance_responsibleengagement"
>title="責任あるエンゲージメントラベル"
>abstract="責任あるエンゲージメントラベルは、責任あるエンゲージメントのサポートに使用されます。"
>additional-url="https://experienceleague.adobe.com/ja/docs/experience-platform/data-governance/labels/overview" text="データ使用状況ラベルの概要"


**[!UICONTROL 含まれるコンポーネント]** セクションには、データビュー用に設定した&#x200B;**[!UICONTROL 指標]**&#x200B;と&#x200B;**[!UICONTROL ディメンション]**&#x200B;のリストが含まれています。

* コンポーネントを検索するには、![検索](/help/assets/icons/Search.svg) **[!UICONTROL _コンポーネントを検索_]** を使用します。
* リストに含まれるコンポーネントをフィルタリングするには、![フィルター](/help/assets/icons/Filter.svg) を選択します。

  ![含まれるコンポーネントフィルターダイアログ](assets/dataview_includedcomponents_filter.png)

  **[!UICONTROL 次の条件でフィールドをフィルター]**&#x200B;ダイアログでは、次のカテゴリでフィルタリングできます。

  * **[!UICONTROL データタイプ]** - [!UICONTROL 文字列]、[!UICONTROL 整数]、[!UICONTROL 短整数]、[!UICONTROL ブール値]、[!UICONTROL 倍精度]、[!UICONTROL バイト]、[!UICONTROL 長整数]、[!UICONTROL 日付]、[!UICONTROL 日時]から 1 つ以上のデータタイプを選択できます。
  * **[!UICONTROL データセット]** - 1 つ以上のデータセットを選択します。
  * **[!UICONTROL データガバナンス]**: [!UICONTROL &#x200B; カスタムラベル &#x200B;]、[!UICONTROL 契約ラベル &#x200B;]、[!UICONTROL ID ラベル &#x200B;]、[!UICONTROL 機密性ラベル &#x200B;]、[!UICONTROL &#x200B; パートナーエコシステム &#x200B;]、または[!UICONTROL &#x200B; ポリシー] サブカテゴリの1つ以上のラベルをSelectで取得します。
  * **[!UICONTROL その他]** - Selectには、次の1つ以上のオプションがあります。

    * [!UICONTROL &#x200B; データを含む]

    * [!UICONTROL はID]です

    * [!UICONTROL は非推奨ではありません]

    * [!UICONTROL 説明がありません]

      このオプションを使用すると、複数のコンポーネントに対して同時に[説明を生成](/help/data-views/component-settings/overview.md)するなど、説明がまだ含まれていないコンポーネントのみを表示できます。

  「**[!UICONTROL 適用]**」を選択して、フィルターを適用します。



## 設定 {#dataview-settings}

1. 「**[!UICONTROL 設定]**」タブを選択します。

   ![データビュー設定](assets/dataview-settings.png)

1. データビュー全体に適用するセグメントを設定します。 以下の[設定（セグメント）](#segment-settings)を参照してください。
1. セッションのタイムアウトと指標を設定します。 以下の[セッション設定](#session-settings)を参照してください。

1. 「**[!UICONTROL 保存して続行]**」を選択して、新規または既存のデータ ビューの設定を続行します。 「**[!UICONTROL 保存]**」を選択して、既存のデータビューの設定を保存します。

### 設定（セグメント） {#segment-settings}

データビュー全体に適用するセグメントを追加できます。 このセグメントは、Workspace で実行するすべてのレポートに適用されます。 左側のパネルのコンポーネントから「**[!UICONTROL セグメントを追加]**」フィールドにセグメントをドラッグします。

例えば、[datastream bot detection](https://experienceleague.adobe.com/ja/docs/experience-platform/datastreams/bot-detection)が有効になっているEdge Networkを通じてデータを収集する場合、各イベントには`botDetection.score` フィールドに`0`から`1`までのボットスコアが含まれます。 このフィールドを指標としてデータビューに追加し、その指標が選択しきい値以上のイベントを除外するセグメントを作成します。 このセグメントをここに追加すると、このデータビューを使用するすべてのレポートからボットトラフィックが除外されます。

### セッション設定

イベント間の非アクティブ状態がどのくらい続くとセッションが期限切れになり、新しいセッションが開始されるかの期間を指定します。 期間を指定する必要があります。 オプションで、イベントに特定の指標が含まれている場合に、新しいセッションを強制的に開始できます。 詳しくは、[セッション設定](session-settings.md)を参照してください。

### データのプレビュー

データのプレビューでは、（様々なコンテナについて）このデータビューのデータと接続のデータを比較します。 プレビューの割合は、過去 90 日間の接続の合計数に基づきます。

プレビューが読み込まれていない場合、接続はまだバックフィル中です。

必要な設定をすべて指定したら、「**[!UICONTROL 保存して終了]**」をクリックします。
