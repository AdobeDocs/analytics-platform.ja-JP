---
title: 会話インサイト設定の作成または編集
description: 会話インサイト設定の設定方法について説明します。
solution: Customer Journey Analytics
feature: AI Tools
role: Admin, User
autotag-review: '2026-10-02T07:00:50.074Z'
TQID: 'https://experienceleague.adobe.com/yw5FGvOYbxxpcm3CfDyKed1-T7sGFTIRkvRz3Q4xj4I'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ae3aff40-b2f6-4df1-8c01-0b0720d1510f
    internal-label: AI Tools
  - id: d7a261eb-f9ac-4dd6-bd60-1637efcd3d36
    internal-label: Conversation Insights
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 90c5f500d78fb7a9ff92f33d6e5e7f7c1f1e5043
workflow-type: tm+mt
source-wordcount: '1187'
ht-degree: 18%
---
# 設定の作成または編集

{{release-limited-testing}}

会話インサイトを活用すれば、顧客に提供するエージェント体験から会話を分析できます。 そのようなエージェントの体験は、大規模言語モデル（LLM）にもとづいて提供されるか、または人間の会話にもとづいて提供されます。 たとえば、顧客やコールセンターとのやり取りを担当するチャットボットは、文字起こしを処理します。
会話インサイトを通じて、実際のユーザーの成果に対するエージェントの影響を把握できます。

会話インサイト設定インターフェイスを使用すると、設定と関連するアーティファクト（接続、データビューなど）をすばやく作成または編集できます。

会話インサイト設定を作成または編集する際に、プロンプト、応答、フィードバックデータを含むサンドボックスとイベントデータセットを指定します。 また、これらのデータセットを追加するCustomer Journey Analytics接続も選択します。 会話インサイトの指標とディメンションを追加するデータビュー。

会話インサイト設定を作成または編集できるのはシステム管理者のみです。

[会話インサイト設定インターフェイス &#x200B;](./manage.md)から設定を作成または編集します。

## 欠落しているブレンド済みデータセットを復元

設定を編集し、その設定のために生成されたブレンドデータセットが存在しなくなった場合は、**[!UICONTROL 復元]**&#x200B;を選択して、ブレンドデータセットを再生成します。


## 設定の手順

各設定について：

1. 「**[!UICONTROL 詳細]**」セクションで、次の情報を指定します。

   ![会話インサイトの詳細](assets/conversation-insights-configuration-details.png)

   | フィールド | 説明 |
   |---------|----------|
   | **[!UICONTROL 名前]** | 設定の名前を指定します。 |
   | **[!UICONTROL サンドボックス]** | Select接続に追加するプロンプト、応答、フィードバックイベントデータセットを含むExperience Platform サンドボックス。 選択したサンドボックスに互換性のあるデータセットがない場合は、通知が表示されます。 |

1. 「**[!UICONTROL データセット]**」セクションで、次の情報を指定します。

   ![会話インサイトデータセット &#x200B;](assets/conversation-insights-configuration-datasets.png)

   | フィールド | 説明 |
   |---------|----------|
   | **[!UICONTROL イベントデータセットのプロンプト]** | Select プロンプトイベントデータを含むデータセット。 |
   | **[!UICONTROL 応答イベントデータセット]** | Select応答イベントデータを含むデータセット。 |
   | **[!UICONTROL フィードバックイベントデータセット]** | Select フィードバックイベントデータを含むデータセット。 |

   データセットにプロンプトと応答の両方が含まれている場合、**[!UICONTROL プロンプトイベントデータセット]**&#x200B;と&#x200B;**[!UICONTROL 応答イベントデータセット]**&#x200B;に対して同じデータセットを選択します。

   [&#x200B; ブレンドされた会話を指定](#blend-specification) ～ **[!UICONTROL ブレンドされた仕様を設定]**&#x200B;するオプションは、1回のみ使用できます。
   * この設定は完了しました。
   * すべてのデータセットを利用できます。
   * Customer Journey Analytics [接続を編集する権限](/help/technotes/access-control.md)があります。

1. **[!UICONTROL Connection]** セクションで、接続が既に設定されていない場合は、**[!UICONTROL Select a connection]**&#x200B;を使用して接続を選択します。

   ![会話インサイト接続](assets/conversation-insights-configuration-connection.png)

   接続が既に設定されている場合は、![編集](/help/assets/icons/Edit.svg) **[!UICONTROL 編集]**&#x200B;を選択して別の接続を選択します。

   ![会話インサイト編集接続](assets/conversation-insights-configuration-edit-connection.png)

   **[!UICONTROL Select a connection]** ダイアログで、次の操作を行います。

   ![会話インサイト Select Connection](assets/conversation-insights-configuration-select-connection.png)

   1. プロンプト、応答、フィードバックイベントデータセットを追加する接続の横にあるチェックボックスをSelectします。
   1. Select **[!UICONTROL 接続を使用]**。

   * 選択する接続のリストで検索するには、![検索](/help/assets/icons/Search.svg) フィールドを使用します。
   * テーブルに表示する列を設定するには、![ColumnSetting](/help/assets/icons/ColumnSetting.svg)を選択します。 **[!UICONTROL テーブルをカスタマイズ]** ダイアログで、表示する列を選択します。 次に、**[!UICONTROL 適用]**&#x200B;を選択します。

1. 「**[!UICONTROL データビュー]**」セクションで、データビューが既に設定されていない場合は、「**[!UICONTROL Select データビュー]**」を選択してデータビューを選択します。

   データビューが既に設定されている場合は、「![編集](/help/assets/icons/Edit.svg) **[!UICONTROL データビュー選択を編集]**」を選択して、データビューの選択を再設定します。

   **[!UICONTROL Selectの複数のデータビュー]** ダイアログで、次の操作を行います。

   ![会話インサイト Select データビュー](assets/conversation-insights-configuration-select-data-views.png)

   1. 会話インサイト設定に使用する1つ以上のデータビューをSelectします。

   1. Select **[!UICONTROL データビュー]**&#x200B;を使用して、データビューを使用します。 キャンセルするには、「キャンセル」を選択します。

   * 選択するデータビューのリストで検索するには、![検索](/help/assets/icons/Search.svg) フィールドを使用します。
   * テーブルに表示する列を設定するには、![ColumnSetting](/help/assets/icons/ColumnSetting.svg)を選択します。 **[!UICONTROL テーブルをカスタマイズ]** ダイアログで、表示する列を選択します。 次に、**[!UICONTROL 適用]**&#x200B;を選択します。

1. 設定を完了するには：

   * Select **[!UICONTROL 新しい設定が作成されていないため、]**&#x200B;を破棄します。

   * 保存する新しいコンフィギュレーション用にSelect **[!UICONTROL 後で保存]**&#x200B;しますが、のアーティファクトを作成しません（データビューの更新など）。 後で設定を再確認し、設定の実際の作成を完了できます。

   * 新しい設定を作成するSelect **[!UICONTROL Create]**。

   * 変更した設定を保存するには、Select **[!UICONTROL Save]**&#x200B;してください。

   * Select **[!UICONTROL Restore]**&#x200B;を使用して設定を復元し、設定の新しいブレンド データセットを再生成します。

   * Select **[!UICONTROL 設定の変更を無視するには、]**&#x200B;を終了します。

## ブレンド仕様


>[!CONTEXTUALHELP]
>id="conversationinsights_blend_specification"
>title="ブレンド仕様の設定"
>abstract="ブレンド仕様を編集できるのは、この会話インサイト設定を完了し、すべてのデータセットが使用可能になり、接続を編集するための Customer Journey Analytics 権限を持っている場合のみです。"
>additional-url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/technotes/access-control" text="アクセス制御"


>[!CONTEXTUALHELP]
>id="conversationinsights_dataset_winner"
>title="データセット勝者"
>abstract="ブレンドされた会話データセット内の、対応する名前のフィールド（コンテナの場合はフィールド群）の値を決定するデータセットを選択します。"

設定を作成したら、[&#x200B; プロンプト、応答、フィードバック、およびシグナル データセットの会話のブレンド方法を設定できます](/help/conversation-insights/overview.md#how-it-works)。

この仕様では、ブレンドされた会話データセット内の対応する名前のフィールドまたはフィールド（コンテナの場合）の値を決定するデータセットを選択できます。

例：ブレンドされた会話データセット内の&#x200B;**[!UICONTROL 作成者]** フィールド名を、フィードバックデータセット内の類似の名前付きフィールドから定義する場合は、そのフィールドの&#x200B;**[!UICONTROL データセット勝者]** ドロップダウンメニューから&#x200B;**[!UICONTROL フィードバックデータセット]**&#x200B;を選択します。

ブレンドされた会話を指定するには：

1. Select **[!UICONTROL 描画の仕様を設定]**。

1. **[!UICONTROL ブレンドの仕様]** ダイアログで、各&#x200B;**[!UICONTROL フィールド名]**&#x200B;について、提案された&#x200B;**[!UICONTROL データセットの勝者]**&#x200B;を確認し、必要に応じて別のデータセットを選択します。

   * 有効なフィールドごとに、オプションで別の&#x200B;**[!UICONTROL データセット勝者]**&#x200B;を選択します。 **[!UICONTROL プロンプトデータセット]**、**[!UICONTROL 応答データセット]**、**[!UICONTROL フィードバックデータセット]**&#x200B;のいずれかを選択できます。
   * 各コンテナフィールドについて、オプションで別の&#x200B;**[!UICONTROL データセット勝者]**&#x200B;を選択して、コンテナに属するすべてのフィールドを更新します。 **[!UICONTROL プロンプトデータセット]**、**[!UICONTROL 応答データセット]**、**[!UICONTROL フィードバックデータセット]**&#x200B;のいずれかを選択できます。
   * 会話データセット（プロンプト、応答、フィードバック、およびシグナル）間で共有されるフィールドに対して、**[!UICONTROL データセットの勝者]**&#x200B;を選択することはできません。 これらのフィールドは、次のフィールドグループに属しています。

     | フィールド名 | フィールドグループ | データセット勝者 |
     |---|---|---|
     | **[!UICONTROL プロンプト]** | `conversation.prompt.*` | **[!UICONTROL プロンプトデータセット]** |
     | **[!UICONTROL 回答]** | `conversation.response.*` | **[!UICONTROL 応答データセット]** |
     | **[!UICONTROL フィードバック]** | `conversation.feedback.*` | **[!UICONTROL フィードバックデータセット]** |
     | **[!UICONTROL agentExperience]** | `agentExperience.*` | **[!UICONTROL 応答データセット]** |
     | **[!UICONTROL signals]** | `conversation.signals.*` | **[!UICONTROL Signals データセット]** |

   * **[!UICONTROL 会話ID]**&#x200B;や&#x200B;**[!UICONTROL ターン ID]**&#x200B;など、特定のID フィールドに使用できる&#x200B;**[!UICONTROL データセットの勝者]**&#x200B;の選択はありません。

1. Select **[!UICONTROL Save]**&#x200B;を使用して仕様を保存します。 指定をキャンセルするには、Select **[!UICONTROL キャンセル]**&#x200B;してください。

## データビューの検証

[設定手順](#configuration-steps)で設定したデータビューには、[&#x200B; データビュー](/help/data-views/manage-dataviews.md)の&#x200B;**[!UICONTROL 統合]**&#x200B;の値として&#x200B;**[!UICONTROL 会話インサイト]**&#x200B;があります。

設定された各データビューについて、次の手順を実行します。

* **Containers**: [Containers タブ &#x200B;](/help/data-views/create-dataview.md#containers)には、新しい&#x200B;**[!UICONTROL コンテナ名]**: **[!UICONTROL 会話]**&#x200B;と&#x200B;**[!UICONTROL 表示名]**: **[!UICONTROL コンテナ]**&#x200B;が追加の&#x200B;**[!UICONTROL システム]** **[!UICONTROL コンテナタイプ]**&#x200B;として含まれています。
* **コンポーネント**：追加のスキーマフィールドフォルダーが表示されます。 例：agentExperienceとconversation さらに、次のコンポーネントが自動的に追加されます。

  | 指標 | スキーマデータタイプ | スキーマパス |
  |---|---|---|
  | 顧客フィードバック | 文字列 | eventType |
  | 肯定的なセンチメント | 文字列 | 派生フィールド |
  | レコメンデーション | 文字列 | eventType |
  | 回転 | 文字列 | eventType |

  | ディメンション | スキーマデータタイプ | スキーマパス |
  |---|---|---|
  | エージェント ID | 文字列 | `agenticExperience.agents.agentID` |
  | エージェント名 | 文字列 | `agenticExperience.agents.name` |
  | Concierge 名 | 文字列 | `agenticExperience.name` |
  | Concierge のバージョン | 文字列 | `agenticExperience.version` |
  | 会話 ID | 文字列 | `conversation.conversationID` |
  | 会話名 | 文字列 | `conversation.conversationName` |
  | 会話シグナル名 | 文字列 | `conversation.signals.name` |
  | 会話の概要のブール値 | ブール値 | `conversation.signals.values.booleanValue` |
  | 会話の概要の信頼性 | Double | `conversation.signals.values.confidence` |
  | 会話の概要のメタデータキー | 文字列 | `conversation.signals.values.metadata.key` |
  | 会話の概要の数値 | Double | `conversation.signals.values.numberValue` |
  | 会話の概要の修飾子 | 文字列 | `conversation.signals.values.qualifiers` |
  | 会話トーン信号 | 文字列 | `conversation.signals.attributes.tones.values` |
  | 環境 | 文字列 | `agenticExperience.environment` |
  | フィードバックの分類 | 文字列 | 派生フィールド |
  | フィードバック評価の分類 | 文字列 | `conversation.feedback.rating.classification` |
  | フィードバックセクションの目的 | 文字列 | `conversation.feedback.raw.purpose` |
  | フィードバックソース | 文字列 | `conversation.feedback.source` |
  | フレーズ | 文字列 | `conversation.signals.attributes.subjects.values.phrase` |
  | 応答の生テキスト | 文字列 | `conversation.response.raw.text` |
  | 応答ソース | 文字列 | `conversation.response.source` |
  | センチメントの分類 | 文字列 | 派生フィールド |
  | スキル名 | 文字列 | `agenticExperience.agents.skills.name` |
  | スキルバージョン | 文字列 | `agenticExperience.agents.skills.version` |
  | 値 | 文字列 | `agenticExperience.agents.skills.parameters.value` |


<!--

1. In the Data views dialog, select the checkbox next to one or more data views that you want to use when analyzing Experience Platform audience data within Analysis Workspace. These data views are automatically configured with Experience Platform audience data for reporting.

1. Select **[!UICONTROL Use data views]**.

1. Select **[!UICONTROL Create]** to create the configuration.

   >[!IMPORTANT]
   >
   >Because the profile dataset is updated once per day, audiences are available in Customer Journey Analytics data views on the day after you create the audience analysis configuration.


1. After 24 hours, [view audience dimensions in the data view](#view-audience-dimensions-in-the-data-view) to verify that the audience dimensions are available in the data views that you selected. 


## View audience dimensions in the data view

After you [create an audience analysis configuration](#create-an-audience-analysis-configuration), you can verify that audience dimensions were added to the data views that you selected during the configuration.

To view audience dimensions in the data view, you must be a product profile administrator for the product profile that the data view is assigned to. For more information, see [Access control](/help/technotes/access-control.md).

To view the audience analysis dimensions in the data view:

1. In Customer Journey Analytics, select **[!UICONTROL Data Management]** > **[!UICONTROL Data views]**.

1. In the **[!UICONTROL Dimensions]** section, the following dimensions should now be available:

   * **[!UICONTROL Audience Name]**

   * **[!UICONTROL Audience Origin]**

   * **[!UICONTROL Exited Audience Origin]**

   * **[!UICONTROL Exited Audience Name]**

   Note that each of these dimensions was added to the profile dataset that is associated with the merge policy that you selected during the audience analysis configuration, and each was added to the new lookup dataset that was created.

   ![Audience dimensions available in the data view](assets/audience-analysis-dataview-dataset.png)

1. Use the audience analysis dimensions in Analysis Workspace. 

   Users who have access to use the data view in Analysis Workspace can now see the new dimensions and use them in their analyses. For information about how to use the audience analysis dimensions in Analysis Workspace, see [Analyze Experience Platform audiences in Customer Journey Analytics](/help/connections/audience-analysis/analyze-audiences.md).

-->