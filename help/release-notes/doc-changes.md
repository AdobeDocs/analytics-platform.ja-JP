---
title: Customer Journey Analytics ドキュメントの更新
description: 2019年12月以降の Customer Journey Analytics ドキュメントセットのコンテンツ更新を一覧します。
exl-id: 1cfb9810-e083-4a68-9c58-295e674da8d7
solution: Customer Journey Analytics
feature: Release Notes
autotag-review: '2026-05-19T11:00:09.733Z'
TQID: 'https://experienceleague.adobe.com/hHcvSYqGtYuKbPLvtu2qALBNLA0cogWxEUYxu-ktUvM'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b743a5d9-dc51-41ed-8b2f-86a1f8de430f
    internal-label: Analytics dashboards
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
  - id: e634a07b-b7ca-4af3-a124-3024ce559e17
    internal-label: Workspace panels
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
  - id: eb00932f-4d46-46bc-b1d8-10de7588db8d
    internal-label: Data governance
subfeature_v2:
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: e182afd27c3541b9cf06170e75d63b6b3082c724
workflow-type: tm+mt
source-wordcount: '7581'
ht-degree: 90%
---

# Customer Journey Analytics - ドキュメントのアップデート

Customer Journey Analytics ドキュメントには、初回リリース以降に次の更新が行われました。

## 2026

| 機能 | 説明 |
|---|---|
| **2026年12月** | |
| B2B バイヤーとアカウントの連携を強化するためのガードレール | アカウントごとのレポート可能な行に[&#x200B; ガードレール &#x200B;](/help/technotes/guardrails.md)を追加し、B2B ユーザーがルックバックウィンドウと再生頻度のステッチをアカウントに追加しました。 また、重複する行を削除し、データビューガードレールの名前を明確にしました。 |
| 1年あたりの接続あたりの行のガードレール | 一部のデータセンターで上限が高くなっている接続ごとの行の[&#x200B; ガードレールを年](/help/technotes/guardrails.md#data-transfer-limits)ごとに更新しました。 |
| **2026年11月** | |
| Customer Journey Analyticsにアップグレードする際にCoworkerを使用する | アップグレード手順の生成やデータの検証など、新しいAdobe CX Enterprise Coworker機能へのリンクを含む[Adobe AnalyticsからCustomer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md)へのアップグレードを更新しました。 |
| 指標の重複排除の範囲 | [指標の重複排除スコープがPerson](/help/data-views/component-settings/metric-deduplication.md)に設定された際に適用された注意を削除しました。この際、指標は完全な暦月で評価されたと記載されていました。 重複排除スコープが「個人」に設定されている指標の場合、重複排除は、選択したレポートウィンドウ内でのみ適用されるようになりました。 |
| **2026年10月** | |
| データビューのガードレール | 組織のデータビューの最大数（2,000から5,000まで）の[guadrail](/help/technotes/guardrails.md)を更新しました。 |
| 有料メディアデータをweb データに結合 | [&#x200B; ユースケースガイド &#x200B;](/help/use-cases/cross-channel/paid-media-web.md)有料メディアデータをweb データと結合する方法。 |
| ビジュアライゼーションの選択をロック | [&#x200B; データソースの管理](/help/analysis-workspace/visualizations/t-sync-visualization.md)を再構築し、データソース設定の設定と選択範囲のロックを分離しました。 また、フリーフォームテーブル内の行にビジュアライゼーションをロックする場合の[&#x200B; ロック選択](/help/analysis-workspace/visualizations/t-sync-visualization.md#lock-selection)の仕組みについても説明しました。これには、ロックされたブレークダウン行がテーブル内に存在しなくなった場合の処理も含まれます。 |
| セグメント演算子の大文字と小文字の区別 | [標準演算子](/help/components/segments/seg-operators.md#standard-operators)を使用する場合、**[!UICONTROL 一致]**&#x200B;と&#x200B;**[!UICONTROL 一致しない]**&#x200B;を除き、結果は大文字と小文字を区別しないことを明確にしました。 |
| テーブル列のキーボードナビゲーション | スクリーンリーダーのフィードバックを含め、Analysis Workspaceで[&#x200B; サイズ変更](/help/analysis-workspace/workspace-faq/aw-accessibility.md#resize-columns)および[&#x200B; テーブル列の並べ替え](/help/analysis-workspace/workspace-faq/aw-accessibility.md#rearrange-columns)をキーボードを使用して行う方法について説明しました。 [&#x200B; テーブル列のアクション &#x200B;](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#table-column-actions) セクションをホットキーに追加しました。 |
| AI アシスタントとData Insights Agentは同僚に置き換えられました | AI アシスタントとData Insights Agentの記事を削除しました。 Adobe CX Enterprise Coworkerは、その両方の能力に取って代わります。 詳しくは、[同僚チャットによるデータ分析](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/use-cases/data-insights/analytics-overview)を参照してください。 また、[Customer Journey Analytics機能のサポート &#x200B;](/help/getting-started/aa-vs-cja/cja-aa.md#cja-not-aa)を更新して、この変更を反映しました。 |
| Content Analyticsの有料メディアチャネル | 有料メディアソースコネクタ（Google AdsやMeta Adsなど）を使用し、Content Analytics有料メディアチャネルを設定および有効にすることで生じるデータセットとデータビューコンポーネントの自動設定に関する包括的な[&#x200B; ドキュメント &#x200B;](/help/content-analytics/config/paid-media.md)。 |
| 会話インサイト | 会話インサイト用の[&#x200B; ドキュメント &#x200B;](/help/conversation-insights/overview.md)。 |
| ブランドの可視性 | 詳しくは、[ブランドの可視性インバウンド統合](/help/integrations/bv/bv.md#inbound-integration)のドキュメントを更新しました。 |
| **2026年9月** | |
| 矢印とフォールアウトのジャーニーキャンバスの比較 | [&#x200B; ジャーニーの各ノード、矢印、フォールアウトに日付範囲の変化率が表示されるように、ジャーニーキャンバスのビジュアライゼーション &#x200B;](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings)の「[!UICONTROL 比較先]」設定を更新しました。 |
| 統合されたブログ投稿 | 以下のブログ記事を掲載しました。<ul><li>[Adobe CJAで「値なし」を処理するための完全なプレイブック &#x200B;](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/the-complete-playbook-for-handling-no-value-in-adobe-cja-12769?lang=ja#M598)</li><li>[Adobe Experience PlatformとCustomer Journey Analytics Data Egressの使用例の詳細](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/adobe-experience-platform-customer-journey-analytics-data-egress-use-cases-deep-dive-12725?lang=ja)</li></ul>[&#x200B; データの書き出し](/help/use-cases/data-export/overview.md)のユースケースと、新しい[値なし](/help/use-cases/data-views/no-value.md)のユースケースの記事で。 |
| 新しいサイズ変更ショートカットアクション | Analysis Workspaceの新しいキーボードショートカットを使用すると、パネルまたはビジュアライゼーションのサイズを[変更できます](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#resize-panel-or-visualization)幅、幅、高さ、短くできます。 |
| **2026年8月** | |
| オーディエンスの更新に関する情報を明確化 | [&#x200B; オーディエンスを公開](/help/components/audiences/publish.md#audience-builder)すると、更新するようにスケジュールできるオーディエンスの数は、Customer Journey Analyticsの使用権限によって異なり、75 ～ 150であることが明確になりました。 |
| **2026年7月** | |
| ブランドの可視性 | [ブランドの可視性インバウンド統合](/help/integrations/bv/bv.md#inbound-integration)のドキュメント。 |
| 使用状況インターフェイス | Connectionsの[使用インターフェイス &#x200B;](/help/connections/manage-connections.md#usage) ドキュメントを更新しました。 |
| サブイベント分析 | [&#x200B; サブイベント分析](/help/components/segments/sub-event.md)および[&#x200B; カスタムコンテナ &#x200B;](/help/data-views/create-dataview.md#custom-containers)のドキュメント。 |
| インライン分類 | [&#x200B; インライン分類](/help/analysis-workspace/visualizations/freeform-table/column-row-settings/table-settings.md#inline-classifications)のドキュメント。 |
| **2026年6月** | |
| 新しいGA4 ガイド | [Google Analytics 4からCustomer Journey Analytics](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/compare-aa-cja/ga-to-cja/home)への移行を追加しました。 |
| **2026年5月** | |
| コンテンツ分析の Javascript ライブラリ | Experience Platform データ収集タグを必要とせずに、[コンテンツ分析 JavaScript ライブラリ](/help/content-analytics/config/tags-agnostic.md)を使用して web チャネルにコンテンツ分析を実装する方法に関するドキュメント。 |
| データミラーの考慮事項 | [データミラーデータセット](/help/data-mirror/data-mirror.md)を設定する際に考慮する必要がある要因を説明する[ドキュメント](/help/data-mirror/considerations.md)。 |
| コンテンツ分析モバイルチャネル | コンテンツ分析モバイルチャネルの機能と設定について説明する[コンテンツ分析ドキュメント](/help/content-analytics/content-analytics.md)の更新。 |
| **2026年4月** | |
| 派生フィールドガイドライン | 派生フィールドを操作するための[ガイドライン](/help/use-cases/data-views/derived-fields/guidelines.md)（ベストプラクティス、ガードレール、一般的な落とし穴）付きの記事を追加しました。 |
| Journey Optimizer を統合する際に含めることができる 2 つのデータセットについて欠落している追加されたドキュメント | IMS 組織で高スループットトランザクションメッセージアドオンが有効になっている場合、[2 つの追加のプロファイル以外のシステム生成データセット](/help/integrations/ajo.md#high-throughput-add-on-datasets)が接続に含まれます。 |
| 更新されたコホート分析のユースケース | フィードバックにもとづいて、Analysis Workspaceの例をコホート分析のユースケースに追加しました。 |
| **2026年3月** | |
| パネルの分類 | 新しい[分類](/help/analysis-workspace/c-panels/panels.md#break-down-a-panel)機能にサポートするために、[パネルのドロップゾーン](/help/analysis-workspace/c-panels/panels.md#drop-zone)に関するドキュメントを再構築しました。 |
| 不正な ID（BAVID）に関するテクニカルノート | [不正な ID に関する新しいテクニカルノート](/help/technotes/badids.md)。 このテクニカルノートでは、不正な ID の定義、Customer Journey Analytics インターフェイスで不正な ID が使用される場所、不正な ID の接続内のデータを調査する方法について説明します。 |
| 接続でのデータセットのプレビューの再設計 | ユーザーベースの接続でデータセットを[追加](/help/connections/create-connection.md#add-datasets)または[編集](/help/connections/create-connection.md#edit-a-dataset)する際のデータプレビューエクスペリエンスの向上に関するドキュメントを更新しました。これには、ステッチが有効なデータセットの追加の[ステッチプレビュー情報](/help/stitching/use-stitching-ui.md#datasets-preview)に関するドキュメントが含まれます。 |
| コンテンツ分析のサムネイルとプレビュー | コンテンツ分析の追加のビジュアライゼーションの[サムネイル](/help/content-analytics/report/report.md#thumbnails)と[プレビュー](/help/content-analytics/report/report.md#previews)に関するドキュメント。 |
| **2026年2月** | |
| ヘッダーの上書き | コンテンツ分析の追加の[ヘッダーの上書き設定](/help/content-analytics/config/guided.md#header-overrides)に関するドキュメント。 |
| 計算指標ガードレール | [組織の計算指標の最大数に関するガードレール](/help/technotes/guardrails.md#segments-and-calculated-metrics)を更新しました。 最大数は 50,000 になりました。 |
| スタンドアロンコンテンツ分析 | [コンテンツ分析のスタンドアロン設定](/help/content-analytics/config/standalone.md)に関するドキュメントを追加しました。 |
| **2026年1月** | |
| スキーマを設計 | [Customer Journey Analytics で使用するスキーマを設計](/help/getting-started/cja-upgrade/cja-upgrade-schema-architect.md)するために、重要な情報とコンテキストを追加しました。 |


## 2025年

| 機能 | 説明 |
| --- | --- |
| **2025年12月** | |
| サンドボックスの変更の影響 | サンドボックスの削除またはリセットの影響を[削除とリセットの影響](/help/technotes/deletion.md)の記事に追加しました。 |
| **2025年11月** | |
| 1 件の接続の 1 日あたりの行のガードレール | 1 件の接続の 1 日あたりの最大平均行数についての[データ転送制限のガードレール情報](/help/technotes/guardrails.md)を追加しました。 |
| **2025年10月** | |
| Data Insights Agent へのアクセスの管理 | [データビューを有効にするための権限要件とプロセス](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2c-overview/data-analysis-ai)を更新しました。 |
| アトリビューション設定 | モデル、コンテナ、ルックバックウィンドウの新しいアトリビューション設定オプションを反映する追加の更新。 |
| Experience Platform オーディエンスの取り込みと使用 | [Experience Platform オーディエンスの取り込みと使用](/help/use-cases/data-ingestion/ingest-aep-segments.md)方法に関するユースケースの記事を更新しました。 |
| Customer Journey Analytics にアップグレードする組織の準備 | [Customer Journey Analytics にアップグレードする組織の準備](/help/getting-started/cja-upgrade/cja-upgrade-org-readiness.md)方法に関する情報を追加しました。 |
| LLM および AI 生成トラフィックのレポート | 派生フィールドを基礎として使用して、LLM と AI で生成されたトラフィックをレポートする方法に関する[ユースケース記事](/help/use-cases/data-views/derived-fields/ai-traffic.md)を追加しました。 この記事は、ブログ記事 [Adobe Customer Journey Analytics での LLM と AI で生成されたトラフィックの追跡と分析](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/tracking-and-analyzing-llm-and-ai-generated-traffic-in-adobe/ba-p/771967?profile.language=ja)に基づいています。 |
| **2025年9月** | |
| 1900 年より前の日付 | Customer Journey Analytics での 1900 年より前の日付の処理方法に関する[メモ](/help/connections/create-connection.md#datasets)を追加しました。 |
| リアルタイムレポート | Customer Journey Analytics に[リアルタイムレポート](/help/components/real-time/real-time.md)に関するドキュメントを追加しました。 |
| 使用状況インターフェイス | 接続の更新済み[使用状況インターフェイス](/help/connections/manage-connections.md#usage)に関するドキュメントを追加しました。 |
| Journey Optimizer データセットのステッチ | 結合に使用できる自動生成されたJourney Optimizer データセット [&#128279;](/help/stitching/overview.md#journey-optimizer-datasets)の リストを文書化しました。 |
| コンテキストラベル | データビューコンポーネントでの [コンテキストラベル](/help/data-views/component-settings/overview.md#context-labels) の使用と目的に関する背景情報を追加しました。 |
| **2025年8月** | |
| Adobe Advertising との新しい統合 | [Adobe Advertising との統合](/help/integrations/advertising.md)に関する情報を追加しました。 |
| 新しい派生フィールド関数 | 新しい派生フィールド関数に関するドキュメント：[日付計算](/help/data-views/derived-fields/derived-fields.md#date-math)、[深度](/help/data-views/derived-fields/derived-fields.md#depth)および[型キャスト](/help/data-views/derived-fields/derived-fields.md#typecast)。 |
| **2025年7月** | |
| デバッガー | Analysis Workspace でプロジェクトデバッガーを有効、使用、無効にする方法に関する新しい記事です。 |
| フロービジュアライゼーションパフォーマンスの推奨事項 | 1 つのフロービジュアライゼーションで 10 個を超えるノードを展開すると、レポート時間に影響を与える可能性があるという情報を追加しました。 |
| Adobe Azure アプリがキーにアクセスするのを許可する別の方法 | Azure 上の Customer Journey Analytics に対して[顧客管理キーを設定](/help/privacy/cmk.md#set-up-customer-managed-keys-for-customer-journey-analytics-on-azure)する際に、認証の同意を通じて権限を付与する方法に関する情報を追加しました。 |
| **2025年6月** | |
| 新しいショートカットアクション | Analysis Workspace の新しいキーボードショートカットを使用すると、プロジェクトで上下に [Workspace パネルを移動](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#move-panel-actions)できるようになりました。 |
| **2025年5月** | |
| Customer Journey Analytics [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} | 今後の Customer Journey Analytics B2B Edition に関するドラフトドキュメントには、次の内容が含まれます。 <ul><li>新しい[概要](/help/getting-started/cja-b2b-edition.md)、[概念と機能](/help/getting-started/cja-b2b-concepts-features.md)、[クイックスタートガイド](/help/getting-started/cja-b2b-quick-start-guide.md)、[移行ガイド](/help/getting-started/cja-b2b-transition.md)、[ユースケース](/help/use-cases/b2b/b2b-edition/use-cases-overview.md)の記事、</li><li>既存のドキュメントの多数のアップデート。</li></ul>Customer Journey B2B Edition のドキュメント、記事、機能には、[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} バッジがラベル付けされています。 |
| ステッチの検証 | 識別ステッチが認証の成功率と全体的な個人識別パフォーマンスに与える影響を[検証](/help/stitching/validate.md)するためのドキュメントを追加しました。 |
| イベント深度ディメンション | データビューの[標準ディメンション](/help/components/dimensions/overview.md#standard-dimensions)の一部としての新しいイベント深度ディメンションのドキュメント。 |
| **2025年4月** | |
| 完全なテーブルの書き出し制限の引き上げ | 顧客が完全なテーブルの書き出しで使用できる[列数](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-workspace/export/export-cloud#comparison-of-full-table-export-in-customer-journey-analytics-to-data-warehouse-in-adobe-analytics)を 5 つのディメンションと 5 つの指標から 10 のディメンションと 10 の指標に変更しました。 |
| 接続 | 今後の Customer Journey Analytics B2B Edition に向けて、Customer Journey Connections のドキュメントを再構成し、更新しました。 |
| 製品分析のユースケース | [Customer Journey Analytics の製品分析](/help/use-cases/product-analysis.md)を追加しました。 |
| 共有指標とディメンション | [共有指標とディメンション](/help/data-views/shared-metrics-dimensions/smd-overview.md)機能に関するドキュメントを追加しました。 |
| Report Builder | [Report Builder](/help/report-builder/rb-overview.md) のドキュメントを見直して更新しました。 |
| 使用状況の表示と管理 | Customer Journey Analytics の使用状況を[表示](/help/connections/manage-connections.md#usage)および[管理](/help/technotes/estimate-usage.md)する方法に関するドキュメントを改訂しました |
| Adobe Content Analytics | [Content Analytics](/help/content-analytics/content-analytics.md) を使用すると、大量のコンテンツデータをすばやく簡単に調査して、トレンドを明らかにし、異常を発見し、コンテンツの疲労を特定し、コンテンツの閲覧状況からインサイトを取得できます。 |
| Adobe Experience Platform にストリーミングメディアデータを収集するための XDM フィールドを更新しました | ストリーミングメディアデータを Adobe Experience Platform に収集する際、ストリーミングメディアパラメーターのドキュメントの「XDM フィールドパス」の見出しの下に表示されている XDM フィールドパスは使用できなくなりました。 これらのフィールドパスは、[オーディオおよびビデオパラメーター](https://experienceleague.adobe.com/ja/docs/media-analytics/using/implementation/variables/audio-video-parameters)、[広告パラメーター](https://experienceleague.adobe.com/ja/docs/media-analytics/using/implementation/variables/ad-parameters)、[チャプターパラメーター](https://experienceleague.adobe.com/ja/docs/media-analytics/using/implementation/variables/chapter-parameters)、[プレーヤー状態パラメーター](https://experienceleague.adobe.com/ja/docs/media-analytics/using/implementation/variables/player-state-parameters)および[品質パラメーター](https://experienceleague.adobe.com/ja/docs/media-analytics/using/implementation/variables/quality-parameters)で表示されますが、「廃止」としてマークされています。 |
| メディアコレクション：新しいメディアレポート XDM に対応した Adobe ソースコネクタのアップデート | Analytics ソースコネクタは、Adobe Analytics のストリーミングメディアデータを、Web SDK で使用される同じフィールドに自動的にマッピングします。 以前は、データは古い場所と新しい場所の両方にマッピングされていましたが、今後は新しい場所のみが使用されます。 [詳細情報](https://experienceleague.adobe.com/ja/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| 用語の変更：「フィルター」から「セグメント」へ | 以前、Adobe Customer Journey Analytics では、セグメントを「フィルター」と呼んでいました。 この用語は Adobe Analytics の用語と統一されました。 「フィルター」は「セグメント」と呼ばれるようになりました。 （検索フィルターは引き続き「フィルター」と呼ばれます。） UI とドキュメントは更新されました。 |
| **2025年3月** | |
| Quantum Metric のユースケース | [量子指標](/help/use-cases/third-party/quantum-metric/qm-overview.md)からデータを収集するためのユースケースを追加しました。 |
| 製品使用状況テンプレート | 新しい Workspace テンプレートを使用すると、組織内で Customer Journey Analytics がどのように利用されているかを表示できます。 [学習を増やす](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-workspace/templates/use-templates)。 |
| Customer Journey Analytics アップグレードガイド | Adobe Analytics から Customer Journey Analytics にアップグレードするためのステップバイステップガイドを生成できます。 カスタムガイドの生成を開始するには、[!DNL Customer Journey Analytics] にログインし、「**[!UICONTROL ワークスペース]**」タブで「**[!UICONTROL Customer Journey Analytics にアップグレード]**」を選択します。 [詳細情報](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/compare-aa-cja/upgrade-to-cja/cja-upgrade-recommendations#upgrade-process) |
| 数値ディメンションの「値なし」行項目の更新 | 数値ディメンションの場合、この更新により、セグメントで「値なし」ディメンション項目を使用して「値なし」行項目に関するレポートで分類を実行できます。 [詳細情報](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-dataviews/component-settings/no-value-options#numeric) |
| メディアコレクション：新しいメディアレポート XDM 用のアドビソースコネクタの更新 | Analytics ソースコネクタは、Adobe Analytics のストリーミングメディアデータを、Web SDK で使用される同じフィールドに自動的にマッピングします。 以前は、データは古い場所と新しい場所の両方にマッピングされていましたが、今後は新しい場所のみが使用されます。 [詳細情報](https://experienceleague.adobe.com/ja/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| **2025年2月** |  |
| メディアコレクション：新しいメディアレポート XDM 用のアドビソースコネクタの更新 | Analytics ソースコネクタは、[Adobe Analytics のストリーミングメディアデータ](https://experienceleague.adobe.com/ja/docs/analytics/implementation/aep-edge/xdm-var-mapping?lang=ja)を、Web SDK で使用する同じフィールドに自動的にマッピングします。 以前は、データは古い場所と新しい場所の両方にマッピングされていましたが、今後は新しい場所のみが使用されます。 |
| BI 拡張機能 – サポートの拡張 | Customer Journey Analytics BI 拡張機能は、[Looker、Jupyter Notebook、R Studio をサポート](/help/use-cases/data-views/bi-extension-usecases.md)するようになりました。 |
| **2025年1月** |  |
| 接続の使用状況エクスペリエンスの更新 | 接続の「[使用状況](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-connections/manage-connections?lang=en#connections-usage)」タブでは、コアデータ、取り込まれたデータ、履歴データなどのレポート可能な行数のビジュアライゼーションが強化されました。 また、接続別、データセット別、サンドボックス別、タグ別に使用状況データを表示して分類することもできます。 |
| 使用状況指標 | 改善された[使用状況指標](/help/connections/manage-connections.md#usage)インターフェイスに関するドキュメントを更新しました。 |
| 製品の使用状況 | [製品の使用状況](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/tools/product-usage/usage-overview)では、組織が Customer Journey Analytics をどのように使用しているかを示します。 |
| ガイド付き分析 | ガイド付き分析内から提供されている[ガイド付き分析](/help/guided-analysis/overview.md)のドキュメントを更新しました。 |
| Journey Optimizer のレポートページでの Customer Journey Analytics のカスタムテンプレートの使用に関するドキュメント | [Customer Journey Analytics でテンプレートを作成または編集](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-workspace/templates/create-templates?lang=ja)し、Journey Optimizer のレポートページで使用するテンプレートを保存して、Adobe Journey Optimizer の新しいレポートインターフェイスをカスタマイズできるようになりました。 以前は、Adobe Journey Optimizer の新しいレポートインターフェイスをカスタマイズできませんでした。 |
| Analysis Workspace のテンプレート | [事前定義済みテンプレート](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-workspace/templates/use-templates)および[会社テンプレート](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-workspace/templates/create-templates)を Customer Journey Analytics で使用できるようになりました。 |
| インテリジェントキャプション v2 | [インテリジェントキャプション](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-workspace/visualizations/intelligent-captions?lang=ja)は、複数の折れ線グラフ、棒グラフ、横棒グラフ、ドーナツグラフ、面グラフ、フロー、フォールアウトなどのビジュアライゼーションでサポートされるようになりました。 すべてのインテリジェントキャプションを一度に拡張ビューで表示するか、個々のインテリジェントキャプションを 1 つずつ表示するかを選択できます。 |

## 2024

| 機能 | 説明 |
| --- | --- |
| **2024年11月** | |
| BI 拡張機能のユースケース | Power BI デスクトップや Tableau Desktop などの BI ツールのいくつかの [BI 拡張機能のユースケース](/help/use-cases/data-views/bi-extension-usecases.md)のドキュメント。 |
| ステッチとプライバシーリクエスト | プライバシーリクエストの結果である[未ステッチプロセスの今後の変更](/help/stitching/faq.md#frequently-asked-questions)に関する通知を追加しました。 |
| **2024年10月** | |
| ジャーニーキャンバスビジュアライゼーション | [ジャーニーキャンバス](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-workspace/visualizations/journey-canvas/journey-canvas?lang=ja)は、Analysis Workspace 内のビジュアライゼーションで、ユーザーが定義済みのジャーニーをどのように進めたり、そこから離脱したりするかを分析できます。 |
| アセット転送 | 他のユーザーにプロジェクト、セグメント、計算指標などのコンポーネントの[所有権を転送](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/tools/asset-transfer/transfer-assets)して、継続的に適切なアクセス権を持てるようにします。 |
| 改善された使用状況インターフェイス | [すべての接続で取り込まれた行とレポート可能な行の使用状況](/help/connections/manage-connections.md#usage)を表示するように改善されたインターフェイスに関する記事を更新しました。 |
| 共有デバイス | 共有デバイスに関するコンテキスト、ステッチを使用して共有デバイスからのデータを処理および軽減する方法、クエリサービスを使用してデータ内の共有デバイスの漏洩を理解する方法について説明する[ユースケース記事](/help/use-cases/stitching/shared-devices.md)を追加しました。 |
| Analysis Workspace のパフォーマンスのリクエスト要因に関する新しい情報 | [Analysis Workspace のパフォーマンスの最適化](/help/technotes/optimizing-performance.md)の記事の新しい[リクエスト要因](/help/technotes/optimizing-performance.md#request-factors)の節では、リクエストの処理方法と、処理時間に影響を与える様々な要因について説明します。 |
| Workspace とコンポーネント | Analysis Workspace プロジェクト（プロジェクト、ビジュアライゼーション、パネル）とコンポーネント（注釈、ディメンション、計算指標、セグメント、日付範囲、アラート、スケジュール済みプロジェクト、オーディエンス）に関するドキュメントを更新しました。 |
| ガイド付き分析 | Analysis Workspace 内から提供されている[ガイド付き分析](/help/guided-analysis/overview.md)のドキュメントを更新しました。 |
| Audience ドキュメントの更新 | Analysis Workspace 内のビジュアライゼーションから[オーディエンスを作成](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-components/audiences/publish?lang=ja)する際に、パネルセグメントと列セグメントが追加の条件として含まれるようになりました。 |
| **2024年9月** | |
| 概要データ更新 | 概要データに関するレポートを作成する際の[ルックアップデータ](/help/data-views/summary-data.md#lookup-data)の適切な使用方法に関する情報を含む概要データに関する記事を更新しました。 |
| BI 拡張機能の更新 | BI 拡張機能ドキュメントに[デフォルトと制限](/help/data-views/bi-extension.md#defaults-and-limitations)のセクションを追加しました。 |
| アラート | Customer Journey Analytics で利用できるようになった[アラート](/help/components/c-intelligent-alerts/intelligent-alerts.md)機能のドキュメントを追加しました。 |
| 計算指標マネージャーとセグメントマネージャーの「使用場所」列に含まれる追加情報 | [計算指標マネージャー](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager?lang=ja)と[セグメントマネージャー](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-components/cja-filters/manage-filters?lang=ja)の「使用場所」列には、Report Builder とアドホックコンポーネントの新しいレポート領域が含まれています。 |
| **2024年8月** | |
| B2B プロジェクトの例 | 新しい[B2B ルックアップ用にデータセットを変換](/help/connections/transform-datasets-b2b-lookups.md)機能を使用して、Customer Journey Analytics でプロファイル（ユーザー）レベルの B2B データを設定、構成、レポートする方法について説明した[ユースケース](/help/use-cases/b2b/example.md)を追加しました。 |
| データ書き出しのユースケースを更新しました | ルックバックウィンドウを使用してセッション間でアトリビューションを適切に適用する方法を示す詳細なクエリの例を[クエリサービス（Data Distiller）とデータセットの書き出し](/help/use-cases/data-export/queryservice-export-datasets.md)に追加しました。 |
| 概要データ | [概要データ](/help/data-views/summary-data.md)、[概要データグループコンポーネント設定](/help/data-views/component-settings/summary-data-group.md)、および[概要データのユースケース](/help/use-cases/data-views/summary-data.md)に関するドキュメントを追加しました。 |
| **2024年7月** | |
| クイック計算指標に関する情報を追加しました | [計算指標ビルダーで作成された計算指標](/help/components/apply-create-metrics.md#create-calculated-metrics-for-all-projects)と [1 つのプロジェクト内でクイック計算指標として作成された計算指標](/help/components/apply-create-metrics.md#create-calculated-metrics-for-a-single-project)との違いを明確にするために、[指標](/help/components/apply-create-metrics.md)の情報を更新しました。 また、クイック計算指標の作成手順に関する詳細も追加しました。<p>計算指標ビルダーで作成した計算指標はコンポーネントリストで使用でき、組織全体のプロジェクトに適用できます。一方、クイック計算指標として作成した計算指標は、作成されたプロジェクト内でのみ使用できます。</p><p>また、[指標を作成](/help/components/calc-metrics/cm-workflow/cm-build-metrics.md)の情報を更新して、同様の説明を追加しました。</p> |
| 派生フィールド重複排除関数 | 派生フィールド[重複排除](/help/data-views/derived-fields/derived-fields.md#deduplicate)関数に関するドキュメントを追加しました。 |
| 一般的なエラーメッセージを更新しました。 | [一般的なエラーメッセージ](/help/analysis-workspace/workspace-faq/error-messages.md)に対するマイナーな更新を行いました。 |
| **2024年6月** | |
| ストリーミングメディア機能を参照する製品名を更新しました | ストリーミングメディアデータを収集して Analysis Workspace に表示するストリーミングメディア機能のセットを指す場合に、ドキュメント内の「メディア分析」と「ストリーミングメディア」という表記を、「ストリーミングメディアコレクションアドオン」と「ストリーミングメディアコレクション」という名称に置き換えました。 <p>これらの更新は、Customer Journey Analytics のドキュメントと[ストリーミングメディアコレクションのドキュメント](https://experienceleague.adobe.com/ja/docs/media-analytics/using/media-overview)の全体で利用できます。</p> |
| グラフベースのステッチ | グラフベースのステッチの導入を受けて、[ステッチドキュメント](/help/stitching/overview.md)を更新し、再構築しました。 |
| AI アシスタント | Customer Journey Analytics 用 AI アシスタントに関する[ドキュメント](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2c-overview/ai-assistant)を追加しました。 |
| B2B ルックアップ用にデータセットを変換 | B2B ルックアップデータセットの変換を使用して、アカウント、機会、マーケティングリスト、キャンペーンなどの [B2B データに対するユーザーベースのルックアップ](/help/connections//transform-datasets-b2b-lookups.md)をサポートする方法に関するドキュメントを追加しました。 |
| 派生フィールド関数と関数テンプレート | 追加の派生フィールド関数（[数学](/help/data-views/derived-fields/derived-fields.md#math)、[次または前](/help/data-views/derived-fields/derived-fields.md#next-or-previous)および[要約](/help/data-views/derived-fields/derived-fields.md#summarize)）と[関数テンプレート](/help/data-views/derived-fields/derived-fields.md#function-templates)に関するドキュメントを追加しました。 |
| **2024年5月** | |
| Target の統合 | Target と Customer Journey Analytics の統合方法に関する [Adobe 統合のセクション](/help/integrations/at.md)に記事を追加しました。 |
| 組織ポリシーの制約を使用しながら Customer Journey Analytics レポートを Google Cloud Platform に書き出す場合に必要な情報 | Customer Journey Analytics レポートの Google Cloud Platform への書き出しに関する[クラウドの書き出し場所の設定](/help/components/exports/cloud-export-locations.md)ドキュメントに、Adobe が所有する Google Cloud Platform 組織 ID を追加しました。 <p>この情報は、Google Cloud Platform で[組織ポリシーの制約](https://cloud.google.com/storage/docs/org-policy-constraints)を使用している組織にのみ必要です。</p> |
| プロジェクトへのコンポーネントの追加に関するドキュメント | [Analysis Workspace のプロジェクトに様々なタイプのコンポーネントを追加](/help/components/use-components-in-workspace.md)する方法について、一般情報を追加しました。 |
| データ書き出しのユースケース | [データ書き出しのユースケース](/help/use-cases/data-export/overview.md)および Experience Platform と Customer Journey Analytics 機能を使用してこれらのユースケースを実装する方法を説明する新しい記事のセット |
| Adobe Analytics から Customer Journey Analytics へのアップグレード用の新しいドキュメント | Adobe Analytics から Customer Journey Analytics にアップグレードする組織の場合、組織の現在の Adobe Analytics 実装と長期目標に基づいて、複数のアップグレードオプションと多くの考慮事項があることに留意する必要があります。<p>次の内容に対する理解を深めるのに役立つ、新しいドキュメントリソースが利用できるようになりました。</p><ul><li>存在する様々なアップグレードパス</li><li>組織の現在の Adobe Analytics 実装に基づいて利用可能なアップグレードパス</li><li>各アップグレードパスのメリットとデメリット</li><li>各アップグレードパスの段階的なガイダンス</li><li>履歴データの処理に関する考慮事項</li><li>その他</li></ul><p>[詳しくは、Customer Journey Analytics へのアップグレードを参照してください](/help/getting-started/cja-upgrade/cja-upgrade-getstarted.md)。</p> |
| カスタム日付範囲に関するドキュメントを更新 | 現在の製品の機能とデザインに一致させることを目的に、[日付範囲の例](/help/components/date-ranges/custom-date-ranges.md)に関連するスクリーンショットと手順を更新しました。 |
| ディメンションに関する概要情報 | [ディメンション](/help/components/dimensions/overview.md)に関する情報を追加しました。 |
| ソースコネクタの例 | データの取り込みに[ソースコネクタを使用](/help/data-ingestion/sources.md#use-a-source-connector)する方法を説明する際に使用できるソースコネクタの例を追加しました。 |
| **2024年4月** | |
| 予測統計的手法 | [予測サービスで使用される統計的手法](../analysis-workspace/c-forecast/statistics-forecasting.md)を説明する記事を追加しました。 |
| 高基数ディメンションに対して完全なテーブルの書き出しを推奨する情報を追加しました。 | [高基数ディメンションのベストプラクティス](/help/components/dimensions/high-cardinality.md)に箇条書きを追加して、高基数ディメンションに対して完全なテーブルの書き出しを使用することを推奨する内容を追加しました。 |
| モバイルスコアカードのインテリジェントキャプションに関するドキュメントを追加しました。 | [インテリジェントキャプション](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-dashboards/manage-scorecard#captions)は、アナリスト以外のユーザーがアナリストの助けを借りずにデータをより深く理解するのに役立ちます。 |
| Adobe Product Analytics 機能に関する新しいドキュメント | <ul><li>[機能マトリックス](/help/guided-analysis/types/funnel.md)</li><li>強化された[保持](/help/guided-analysis/types/retention.md)</li><li>[ファネルの強化されたインサイト](/help/guided-analysis/types/funnel.md)</li><li>1 つのファネルステップ内のイベントを比較</li></ul> |
| **2024年3月** | |
| 「使用場所」列に関する使用状況情報は、2023年9月以降のデータについてのみ利用できます。 | [プロジェクトのランディングページ](/help/getting-started/landing.md)の&#x200B;**使用場所**&#x200B;列に関する使用状況情報は、2023年9月までしか遡らないことを明確にしました。 |
| プロジェクト専用の Workspace コンポーネントの権限強化に関するドキュメントを追加しました。 | プロジェクトを他のユーザーと共有すると、それらのユーザーは、共有プロジェクトに埋め込まれた[クイックセグメント](/help/components/segments/seg-quick.md)およびその他のプロジェクト専用のコンポーネントを編集できます。 |
| **2024年2月** | |
| プロジェクト共有ドキュメントの更新 | [自分と共有されているプロジェクトを表示する](/help/analysis-workspace/curate-share/share-projects.md#view-projects-shared-with-you)方法に関する情報を追加しました。<p>また、[個々または複数のプロジェクトの共有](/help/analysis-workspace/curate-share/share-projects.md#share-a-specific-project-role)に関する情報も整理しました。</p> |
| クラウド書き出しの場所を設定する際に、Azure SAS および Azure RBAC にファイルをアップロードする権限要件を追加しました。 | [クラウド書き出しのアカウントを設定](/help/components/exports/cloud-export-accounts.md)し、[クラウド書き出しの場所を設定](/help/components/exports/cloud-export-locations.md)する際に、Azure SAS および Azure RBAC にファイルをアップロードする正確な権限要件を追加しました。 |
| クラウド書き出しの場所を設定する際に、Amazon S3 Role ARN および GCP バケットにファイルをアップロードする権限要件を追加しました。 | [クラウド書き出しの場所を設定](/help/components/exports/cloud-export-locations.md)する際に、Amazon S3 Role ARN および Google Cloud Platform バケットにファイルをアップロードする正確な権限要件を追加しました。 |
| 製品管理者が常にすべてのテーブルを書き出すアクセス権を持っていることを明確にしました。 | 製品管理者の役割が割り当てられたユーザーは、デフォルトで Analysis Workspace からすべてのテーブルを書き出すためのアクセス権を持つことを明確にするため、次の変更を行いました。 <ul><li>[製品管理者のデフォルトの権限](/help/technotes/access-control.md#product-admin-default-permissions)に新しい箇条書きを追加しました。</li><li>[クラウドに完全なテーブルを書き出す最低要件](/help/analysis-workspace/export/export-cloud.md#minimum-requirements)の下にメモを追加しました。</li></ul> |
| Adobe Analytics からのコンポーネント移行中にセグメントが再作成されることを明確にしました。 | [Adobe Analytics ユーザー向けユーザーガイド](/help/getting-started/aa-to-cja-user.md)で、セグメントはコンポーネント移行プロセスの一環として Adobe Analytics で自動的に再作成され、手動で再作成する必要がないことを明確にしました。 |
| スキップされたレコードの詳細 | 接続でのスキップされたレコードの詳細機能に関するドキュメントを追加しました。 詳しくは、[接続の詳細](../connections/manage-connections.md#connection-details)を参照してください。 |
| **2024年1月** | |
| 予測 | [予測](../analysis-workspace/c-forecast/forecasting.md)に関するドキュメントを追加しました。これは、標準指標または計算指標を、フリーフォームテーブルと折れ線グラフに対してサポートされている任意の時間精度（時間単位、日単位、週単位、月単位、年単位）で予測する新しい Analysis Workspace 機能です。 |
| 完全なテーブルを書き出す際のアカウントと場所の追加に関するドキュメントを更新しました。 | ドキュメントを更新して、[Analysis Workspace からの完全なテーブルの書き出し](/help/analysis-workspace/export/export-cloud.md#export-full-tables-from-analysis-workspace)時に新しいアカウントまたは場所を設定する際のマイナーなインターフェイスの更新を反映しました。<p>新しい「[!UICONTROL **アカウントを追加**]」オプションが&#x200B;[!UICONTROL **アカウント**]&#x200B;ドロップダウンメニューで使用できるようになりました。 以前は&#x200B;[!UICONTROL **場所名**]&#x200B;ドロップダウンメニューの横のボタンとして使用できた「[!UICONTROL **場所を追加**]」オプションが、メニュー内で使用できるようになりました。 |
| Adobe Analytics から移行する際の新しいコンポーネント移行情報 | Adobe Analytics 管理ガイドに記載されている新しい[コンポーネント移行](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/component-migration/prepare-component-migration.html?lang=ja)機能を参照する [Adobe Analytics からの進化](/help/getting-started/aa-to-cja.md)に情報を追加しました。 |
| 特定の情報は管理者のみが利用できることを明確にしました。 | [計算指標マネージャー](/help/components/calc-metrics/cm-workflow/cm-manager.md)および[セグメントマネージャー](/help/components/segments/seg-manage.md)で説明している「前回の使用」列と「使用場所」列は、システム管理者のみが使用できることを示す情報を追加しました。 |
| データセットの書き出しに必要な権限 | データセットをクラウド宛先に書き出すのに[必要な権限](/help/technotes/access-control.md)を説明した情報を追加しました。 |
| 接続の管理 | 顧客からのフィードバックに基づいて、[接続の管理](../connections/manage-connections.md)の記事を更新しました。 |
| 派生フィールド | 関数[制限](/help/data-views/derived-fields/derived-fields.md#limitations)の概要と、関数で使用される[演算子](/help/data-views/derived-fields/derived-fields.md#operators)の数を決定する方法の説明を追加しました。 |

{style="table-layout:auto"}


## 2023年

| 機能 | 説明 |
| --- | --- |
| **2023年12月** | |
| データセンター | Customer Journey Analytics の[ホスト場所](../technotes/data-centers.md)に関する記事を追加しました。 |
| ガードレール | Customer Journey Analytics の[ガードレール](../technotes/guardrails.md)をリストする記事を追加しました。 |
| 通貨換算の更新 | [通貨換算の設定](/help/data-views/component-settings/format.md)方法に関するドキュメントを明確にしました。 |
| 異常値検出ドキュメントの更新 | 異常値検出に関するドキュメントは、以前は Virtual Analyst に関するセクションにありました。 次の変更を行いました。 <ul><li>Virtual Analyst という用語はドキュメントから削除しました。</li><li>[異常値検出](/help/analysis-workspace/c-anomaly-detection/anomaly-detection.md)に関する節は、Analysis Workspace の節のすぐ下に移動しました。</li></ul> |
| **2023年10月** | |
| 派生フィールドを使用した目標とターゲットの設定 | 派生フィールドを使用して目標とターゲットを設定し、これらに関するレポートを作成する方法を説明する[ユースケース](/help/use-cases/data-views/derived-fields/goals-using-derived-fields.md)記事を追加しました。 |
| 完全なテーブルのクラウドへの書き出し | 数百万の Workspace 行を含んだ完全なテーブルのクラウド宛先への書き出しに関するドキュメントを追加しました。 <p>完全なテーブルを書き出すと、Workspace 内で設計されたデータテーブルを 1 回限りまたは予定どおりに配信でき、連結されたテーブルで、最大 5 つの分類、5 つの指標、セグメント、計算指標をすべてサポートします。 これは、Adobe Analytics のデータウェアハウスレポートの進化版で、現在のデータウェアハウスでは利用できない、リクエストの多い新機能が多数追加されています。</p><p>詳しくは、[Customer Journey Analytics レポートをクラウドに書き出し](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/export-cloud.html?lang=ja)を参照してください。 |
| レポートアクティビティマネージャー | レポートアクティビティマネージャーに関するドキュメントを追加しました。 <p>レポートアクティビティマネージャーでは、組織内の各接続のレポート処理能力を確認できます。 レポートの使用状況を詳細に把握し、レポート作成のピーク時の処理能力に関する問題を簡単に診断および修正できます。</p> <p>次の新しい記事が追加されました。<ul><li>[レポートアクティビティマネージャーの概要](/help/reporting-activity-manager/reporting-activity-overview.md)</li><li>[レポートアクティビティマネージャーでのレポートアクティビティの表示](/help/reporting-activity-manager/reporting-activity.md)</li><li>[レポートアクティビティマネージャーでのリクエストのキャンセル](/help/reporting-activity-manager/reporting-activity-cancel-requests.md)</ul> |
| 管理ページの新しい列 | [計算指標マネージャー](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager.html?lang=ja)および[セグメントマネージャー](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-filters/manage-filters.html?lang=ja)で使用できるようになった新しい列について文書化しました。 |
| Adobe Analytics との比較 | Customer Journey Analytics と Adobe Analytics の違いを比較して理解することを目的としたイントロダクションとして[概要ページ](../getting-started/aa-vs-cja/overview.md)を追加しました。 |
| その他の派生フィールド機能 | 新しい [`Lookup`](/help/data-views/derived-fields/derived-fields.md#lookup) 関数のドキュメントを更新しました。 |
| **2023年9月** | |
| メディア再生滞在時間パネルの記事の構造を更新しました。 | メディア再生滞在時間というフォルダーを削除し、フォルダーの内容を 1 つの記事である[メディア再生滞在時間](/help/analysis-workspace/c-panels/media-playback-time-spent.md)パネルに統合しました。 <p>この変更は、その他のパネルのドキュメントに沿ったものになります。</p> |
| その他の派生フィールド機能 | 新しい [`Lowercase`](/help/data-views/derived-fields/derived-fields.md#lowercase) 関数および [`Trim`](/help/data-views/derived-fields/derived-fields.md#trim) 関数と、[`Classify`](/help/data-views/derived-fields/derived-fields.md#classify) 関数に追加したその他の CSV 機能に関するドキュメントを更新しました。 |
| 地域データ収集 | [FAQ](../getting-started/cja-faq.md#12-regional-data-collection) を更新し、Customer Journey Analytics を使用する際の地域データ収集に関する情報を追加しました。 |
| **2023年8月** | |
| メディア再生滞在時間パネル | 読みやすさを向上させるために、[メディア再生滞在時間パネル](/help/analysis-workspace/c-panels/media-playback-time-spent.md)のコンテンツを更新しました。 |
| Report Builder の機能強化 | スケジュールされたタスクをダウンロードするための情報を提供するために、[ワークブックのスケジュール設定](/help/report-builder/schedule-reportbuilder.md)のコンテンツを更新しました。 開始日をディメンションとして使用するための情報を提供するために、[データブロックの作成](/help/report-builder/create-a-data-block.md)のコンテンツを更新しました。 |
| スケジュールされたプロジェクトの管理に関するコンテンツの移動 | Analytics コンポーネントガイドに[スケジュールされたプロジェクト](/help/components/scheduled-projects-manager.md)という新しい記事を作成しました。 このコンテンツは、以前は Analytics ツールガイドの[プロジェクトのスケジュール](/help/analysis-workspace/export/t-schedule-report.md)という記事に記載されていました。 |
| Adobe Customer Journey Analytics の機能のサポート | *新しい方法でサポート*&#x200B;の表に、Adobe Analytics と比較した Customer Journey Analytics のセッション機能に関する詳細情報を追加しました。 [詳細情報](../getting-started/aa-vs-cja/cja-aa.md#supported-in-a-new-way) |
| Adobe Analytics からの進化 | 派生フィールドのマーケティングチャネル関数テンプレートへの参照を含めて、*マーケティングチャネルの（再）設定*&#x200B;の節を更新しました。 [詳細情報](../getting-started/aa-to-cja.md#3-reconfigure-your-marketing-channels) |
| モバイルアプリケーションおよびその他のプラットフォーム向けデータ取り込みクイックスタートガイド | Customer Journey Analytics でモバイルアプリケーションやその他のプラットフォーム（デスクトップアプリケーション、コンソール上のゲーム、セットトップボックスや IoT デバイス上のアプリケーションなど）からデータを取り込んで使用する方法を説明するデータ取り込みクイックスタートガイドを追加しました。 [詳細情報](../data-ingestion/data-ingestion.md) |
| **2023年7月** | |
| セッション設定 | このデータビュー設定に関するトピックを追加しました。 [詳細情報](/help/data-views/session-settings.md) |
| Adobe Product Analytics | Adobe Product Analytics は、Customer Journey Analytics でクロスチャネルのデータやインサイトを操作する新しい方法です。 これらの新機能により、製品チームは、[ガイド付き分析](/help/guided-analysis/overview.md)ワークフローを通じて、製品エクスペリエンスに関するデータとインサイトをセルフサービスで提供できるようになります。 |
| 派生フィールド | [派生フィールド](/help/data-views/derived-fields/derived-fields.md)を使用すると、カスタマイズ可能なルールビルダーを使用して、（多くの場合、複雑な）データ操作をその場で定義できます。 |
| プロファイルデータおよびルックアップデータに対するルックアップサポートの拡張 | プロファイルデータセットまたはルックアップデータセット内のフィールドのルックアップとしてデータセットを追加できるようになります。 これまでは、イベントデータセットのみがサポートされていました。 [詳細情報](/help/connections/create-connection.md) |
| Report Builder の機能強化 | <ul><li>[セルからの複数データブロックのフィルタリング](/help/report-builder/select-data-view.md)</li><li>[行ヘッダーと列ヘッダーの表示／非表示の切り替え](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/create-a-data-block.html?lang=ja#build-the-data-block)</li></ul> |
| Edge Network 位置情報検索 | [データストリーム設定](https://experienceleague.adobe.com/docs/experience-platform/edge/datastreams/configure.html?lang=ja)には、統合地理データを提供する位置情報検索サービスがあります。 |
| **2023年6月** | |
| クロスチャネル分析とデータの結合 | ステッチを有効にするための変更と、ステッチを使用してクロスチャネル分析を向上させる方法をさらに明確にするための変更が今後見込まれるので、クロスチャネル分析機能に関連するドキュメントを編集して、[クロスチャネル分析](../use-cases/cross-channel/cross-channel.md)を Customer Journey Analytics の機能およびユースケースとして、また、[ステッチ](../stitching/overview.md)をそれを実現するための重要な機能として取り上げています。 |
| Power BI および Tableau から Customer Journey Analytics データビューへのアクセス | Customer Journey Analytics BI 拡張機能を使用すると、Customer Journey Analytics で定義したデータビューへの SQL アクセスが可能になります。 [詳細情報](/help/data-views/bi-extension.md) |
| Adobe Journey Optimizer データビュー | Customer Journey Analytics 管理者は、「AJO データビュー (サンドボックス名)」というタイトルの、Customer Journey Analytics のいくつかの追加データビューにアクセスできます。 [詳細情報](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/reporting/channel-report/reporting-configuration)。 |
| 通貨換算 | [通貨換算](../data-views/component-settings/format.md#currency)のサポートに関するドキュメントを更新しました。 |
| 計算指標のアップデート | 現在の Customer Journey Analytics 機能と整合させるために、計算指標のドキュメントで次の更新を行いました。 <ul><li>Customer Journey Analytics で利用可能な[デフォルトの計算指標](/help/components/calc-metrics/default-calcmetrics.md)のリストを更新しました</li><li>様々な計算指標に関する記事のスクリーンショットと手順を更新しました </li></ul> |
| **2023年5月** | |
| ディープリンク（モバイルアプリケーション）ドキュメント | ユーザーが、アプリ内のスコアカードプロジェクトに直接アクセスできるスコアカードへのリンクを送信できるようにします。 [詳細情報](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=ja#share-scorecards-using-a-shareable-link) |
| Report Builder の「セルからデータビューを選択」に関するドキュメント | この機能を使用すると、ユーザーはセルからデータブロックのデータビューを選択できます。 [詳細情報](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/select-data-view.html?lang=ja) |
| Analytics ダッシュボードアプリ（モバイルアプリ版）の更新されたホーム画面に関するドキュメント | 更新された新しいホーム画面では、すべてのスコアカードが、統合された 1 つのスコアカードリストに表示されます。 [詳細情報](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/executive.html?lang=ja#use-dashboards) |
| 最適化の更新 | [Customer Journey Analytics のパフォーマンスの最適化](/help/technotes/optimizing-performance.md)に関する記事を更新しました |
| Analysis Workspace の概要 | より一般的な概要情報と関連コンテンツへのリンクを含むように、[Analysis Workspace の概要](/help/analysis-workspace/home.md)の概要を更新しました。 |
| プロジェクトの作成 | Analysis Workspace で[プロジェクトの作成](/help/analysis-workspace/build-workspace-project/create-projects.md)を行う方法を詳しく説明する新しい記事を作成しました。 |
| 左側のパネルでのコンポーネントの並べ替え | 左側のパネルでのコンポーネントのリストの並べ替えに関する情報を追加しました。詳しくは、[コンポーネントの概要](/help/components/overview.md)の「コンポーネントリストの検索、フィルタリング、並べ替え」の節を参照してください。 |
| フリーフォームテーブルから動的ディメンションを含む行を削除 | 「x」アイコンを使用して、動的ディメンションを含む特定の行をすばやく削除する方法に関する情報を追加しました。 [テーブルのフィルタリングと並べ替え](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md)の「テーブルから特定の行をすばやく除外する」の節を参照してください。 |
| パネル内にビジュアライゼーションを追加するボタン | Analysis Workspace の各パネルの下部にある、ビジュアライゼーションをすばやく追加できる新しいボタンに関する情報を追加しました。 [ビジュアライゼーションの概要](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md)の「パネルへのビジュアライゼーションの追加」セクションを参照してください。 |
| インテリジェントキャプションドキュメント | 折れ線グラフのビジュアライゼーションの[自然言語による要約](/help/analysis-workspace/visualizations/intelligent-captions.md)を使用して、ユーザー向けのストーリーテリングを強化します。 |
| 派生フィールド | [派生フィールド](../data-views/derived-fields/derived-fields.md)機能のドキュメントを追加しました。 |
| **2023年4月** |  |
| セグメントをディメンションとして使用する方法に関するビデオ | セグメントをディメンションとして使用する方法に関するビデオを更新しました。 <p>このビデオは、[セグメントを作成](/help/components/segments/seg-create.md)ページからリンクされています。</p> <p>次に、[Analysis Workspace でセグメントをディメンションとして使用](https://experienceleague.adobe.com/docs/customer-journey-analytics-learn/tutorials/components/filters/use-filters-as-dimensions.html?lang=ja)のビデオへの直接リンクを示します。</p> |
| セグメントのドキュメント | [セグメントビルダー](/help/components/segments/seg-builder.md)を使用する方法に関する記事を追加しました。 <p>[セグメントを作成](/help/components/segments/seg-create.md)と[セグメント化の概要](/help/components/segments/seg-overview.md)のドキュメントを合理化しました。</p> |
| 実験パネルのドキュメントの更新 | [非ランダム化ディメンションの解釈](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/experimentation.html?lang=ja#non-randomized)に関する節を追加しました。 |
| プロジェクトセグメント（アドホックおよびクイックセグメント） | プロジェクトセグメントに関するドキュメントを合理化し、重複した情報を削除しました。 アドホックセグメントの作成手順は、[クイックセグメントの作成](/help/components/segments/seg-quick.md)手順と統合しました。 |
| **2023年3月** | |
| 意思決定管理データの統合 | [Customer Journey Analytics での Adobe Journey Optimizer 意思決定管理データの統合](/help/integrations/ajo-od.md)方法を説明するコンテンツを追加しました。 |
| モバイルスコアカードでのデータストーリーの作成 | [データストーリー](/help/mobile-app/create-scorecard.md#create-data-stories)は、中心的なテーマや指標に基づいて作成された、サポート対象データポイント、ビジネスコンテキスト、関連指標のコレクションです。 |
| 更新された機能のサポート | [Customer Journey Analytics 機能のサポート](/help/getting-started/aa-vs-cja/cja-aa.md)を更新して、Customer Journey Analytics で使用でき AA では使用できないかサポートされていない機能の一覧表を追加しました。 |
| デフォルトの計算指標 | [アドビが提供するデフォルトの計算指標](/help/components/calc-metrics/default-calcmetrics.md)を説明するコンテンツを追加しました。 |
| データ辞書 | <p>データ辞書の[概要](/help/components/data-dictionary/data-dictionary-overview.md)、[表示](/help/components/data-dictionary/view-data-dictionary.md)、[編集](/help/components/data-dictionary/edit-entries-data-dictionary.md)、[モニタリング](/help/components/data-dictionary/monitor-data-dictionary-health.md)など、データ辞書に関する新しいドキュメントを追加しました。</p><p>データ辞書機能を説明するために、[コンポーネントの説明の追加](/help/components/add-component-descriptions.md)の情報を更新しました。</p> |
| プロジェクトのリンク共有（ログインは不要） | <p>Analysis Workspace へのアクセス権を持たないユーザーとプロジェクトの読み取り専用リンクを共有する方法を説明するために、既存のドキュメントを更新しました。</p> <p>ユーザードキュメントの更新内容には、[プロジェクトの共有](/help/analysis-workspace/curate-share/share-projects.md)と[共有可能なリンクの作成](/help/analysis-workspace/curate-share/shareable-links.md)が含まれています。</p> <p>[環境設定](/help/analysis-workspace/user-preferences.md)に管理者向けのオプションを追加しました。</p> |
| **2023年2月** | |
| Customer Journey Analytics と BI ソリューションの比較 | Customer Journey Analytics と一般的な BI ソリューションの[比較](../getting-started/cja-vs-bi.md)に関する新しいドキュメントです。 |
| オーディエンスドキュメントの更新 | [待ち時間に関する考慮事項](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-components/audiences/publish#latency)に関する新しい節です。 |
| オーディエンスドキュメントの更新 | オーディエンスを作成すると、[新しい Customer Journey Analytics オーディエンスごとに Experience Platform ストリーミングセグメントが作成](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=ja#after-audience-created)されます。 |
| Workspace のカレンダーと日付範囲 | 内容を更新して、相対的な日付範囲、数式計算の更新およびカレンダー UI の変更について説明しました。 [パネルを基準とする相対的な日付範囲について](/help/components/date-ranges/overview.md#custom-date-ranges)を参照してください。 |
| モバイルスコアカード | 比較日付範囲の表示／非表示の切り替え方法を説明する新しいドキュメントセクション。 Customer Journey Analytics の[比較日付範囲の表示](/help/mobile-app/create-scorecard.md#show-comparison-dates)を参照してください。 |
| **2023年1月** | |
| テーブルのフィルタリングと並べ替え | [テーブルのフィルタリングと並べ替え](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md)に関する記事の内容を更新しました（手順の追加や使用可能なオプションの説明など）。 この記事の名前を「テーブルのページネーション、フィルタリングおよび並べ替え」から変更しました。 |
| データ取り込みクイックスタートガイド | Customer Journey Analytics での[データの取り込みと使用](/help/data-ingestion/data-ingestion.md)の方法に関する新しい節をドキュメントに追加しました。 |
| Workspace フォルダー | [フォルダー管理](/help/analysis-workspace/build-workspace-project/workspace-folders/about-folders.md)用の専用ページ。 |
| Workspace ユーザー環境設定 | 多くの追加のユーザー環境設定は、現在は、[環境設定](/help/analysis-workspace/user-preferences.md)で使用できます。 |
| Workspace プロジェクトの自動保存 | コンテンツが更新され、[プロジェクトの保存](/help/analysis-workspace/build-workspace-project/save-projects.md)に自動保存機能を含めるようにしました。 |
| ランディングページ | CJA の[ランディングページ](/help/getting-started/landing.md)が更新されました。 |
| ワークブックのスケジュール設定 | Report Builder で[ワークブックのスケジュールを設定](/help/report-builder/schedule-reportbuilder.md)する方法について説明する専用ページを追加しました。 |
| プロファイルおよびルックアップデータセットでのオブジェクト配列のサポート | [オブジェクトの配列の使用](/help/use-cases/object-arrays.md)および [Adobe Experience Platform オーディエンスの取り込み](/help/use-cases/data-ingestion/ingest-aep-segments.md)を更新して、プロファイルデータセットとルックアップデータセットでのオブジェクト配列のサポートを反映しました。 |

{style="table-layout:auto"}

## 2022

| 日付 | アップデートの内容 |
| --- | --- |
| **2022年12月** |  |
| 2022年12月16日 | [Customer Journey Analytics のデータ使用状況の管理](/help/technotes/estimate-usage.md)に関する新しいトピック。 |
| **2022年10月** | |
| 2022年10月 | [スケジュール済みプロジェクトのパスワード保護](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/t-schedule-report.html?lang=ja#password)に関する新しいトピック。 この機能は、[HIPAA 対応](https://www.adobe.com/trust/compliance/hipaa-ready.html)をサポートしています。 |
| 2022年10月 | [顧客管理キー](/help/privacy/cmk.md)に関する新しいトピック。 この機能は、[HIPAA 対応](https://www.adobe.com/trust/compliance/hipaa-ready.html)をサポートしています。 |
| 2022年10月 | [Customer Journey Analytics 監査ログ](/help/privacy/audit-log.md)に関する新しいトピック。 |
| 2022年10月 | [主要な指標の概要](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/visualizations/key-metric.html?lang=ja)ビジュアライゼーションに関する新しいトピック。 |
| 2022年10月 | [データビューの日付と日時の機能](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=ja#date)に関する新しい節 |
| 2022年10月 | モバイルアプリ：[カスタム詳細ビュー](https://experienceleague.adobe.com/docs/analytics/analyze/mobapp/create-scorecard.html?lang=ja#view-detail-slides)に関する新しいトピック。 |
| 2022年10月 | [Customer Journey Analytics 機能のサポート](/help/getting-started/aa-vs-cja/cja-aa.md)トピックを更新しました。 |
| **2022年9月** | |
| 2022年9月 | [Google Analytics データの Customer Journey Analytics への移行](/help/use-cases/third-party/ga/overview.md)に関する新しいユースケース。 |
| 2022年9月 | Workspace の[複合グラフ](/help/analysis-workspace/visualizations/combo-charts.md)に関する新しいトピック。 |
| 2022年9月 | Workspace の[実験パネル](/help/analysis-workspace/c-panels/experimentation.md)に関する新しいトピック。 |
| **2022年8月** | |
| 2022年8月 | [Analytics ソースコネクタのクロス地域サポート](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=ja)に関する Adobe Experience Platform の記事。 |
| 2022年8月 | [Customer Journey Analytics のアクセス制御](/help/technotes/access-control.md)に関する記事の大幅な更新。 |
| 2022年8月 | [Customer Journey Analytics でのデータガバナンスラベルおよびポリシーのサポート](/help/data-views/data-governance.md)に関する新しい記事。 |
| 2022年8月 | [Analytics ソースコネクタを通じて渡された Analytics データに関する用語の比較](/help/getting-started/aa-vs-cja/terminology.md)に関する新しい記事。 |
| 2022年8月 | [リアルタイム顧客プロファイルへのオーディエンス公開](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/audiences-overview.html?lang=ja)に関する新しいドキュメント。 |
| **2022年7月** | |
| 2022年7月 | [メディア再生滞在時間パネル](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-playback-timespent/media-playback-time-spent.html?lang=ja)に関するドキュメント。 |
| 2022年7月 | [メディア同時視聴者数パネル](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-concurrent-viewers.html?lang=ja)に関するドキュメント。 |
| 2022年7月 | [初回セッション](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=ja#new-repeat)のレポートドキュメント。 |
| **2022年6月** | |
| 2022年6月 | [AAID、ECID、AACUSTOMID および Analytics ソースコネクタ](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/cja-aa-comparison/aaid-ecid-adc.html?lang=ja)に関する新しい記事。 |
| 2022年6月 | [Adobe Analytics 処理ルール、VISTA および分類と Analytics ソースコネクタのデータ準備の比較](/help/getting-started/aa-vs-cja/pr-vista-dataprep.md)に関する新しい記事。 |
| 2022年6月 | [仮想レポート環境とサンドボックス環境](/help/getting-started/aa-vs-cja/vrs-dataview-sandbox-adc.md)に関する新しい記事。 |
| 2022年6月 | [Adobe Analytics と Customer Journey Analytics のレポート機能におけるデータ処理の比較](/help/getting-started/aa-vs-cja/data-processing-comparisons.md)に関する新しい記事。 |
| 2022年6月 | [レポートスイートと様々なスキーマの組み合わせ](/help/use-cases/aa-data/combine-report-suites.md)に関する新しい記事。 |
| 2022年6月 | [モバイルスコアカードでの注釈の共有](/help/components/annotations/mobile-annotations.md)に関する新しい記事。 |
| 2022年6月 | [Customer Journey Analytics の Analytics ラボ](/help/labs/labs.md)に関する新しい記事。 |
| 2022年6月 | [ルックアップキーおよびルックアップ値としての数値フィールドのサポート](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=ja#numeric)に関する新しいセクション。 |
| 2022年6月 | [フロービジュアライゼーションワークフロー](/help/analysis-workspace/visualizations/c-flow/create-flow.md)の更新。 |
| **2022年5月** | |
| 2022年5月 | Customer Journey Analytics での[接続の作成](/help/connections/create-connection.md)に関する記事の大幅な更新。 |
| 2022年5月 | [Customer Journey Analytics の Report Builder におけるデータブロックの管理](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=ja)方法に関する新しい記事。 |
| 2022年5月 | [Adobe Experience Platform オーディエンスの Customer Journey Analytics への取り込み](/help/use-cases/data-ingestion/ingest-aep-segments.md)に関する新しい記事。 |
| **2022年4月** | |
| 2022年4月 | [ディメンションの部分文字列](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/substring.html?lang=ja)に関するドキュメント。 |
| 2022年4月 | [Adobe Analytics ユーザー向けの Customer Journey Analytics ユーザーガイド](/help/getting-started/aa-to-cja-user.md)（新規）。 |
| **2022年3月** | |
| 2022年3月 | [Customer Journey Analytics Annotations API ドキュメント](https://developer.adobe.com/cja-apis/docs/endpoints/annotations/)（新規）。 |
| 2022年3月 | [ワークスペースでの注釈](/help/components/annotations/overview.md)に関するドキュメント（新規）。 |
| 2022年3月 | [接続サイズの予測](/help/getting-started/cja-faq.md)に関するコンテンツの大幅な更新。 |
| **2022年2月** | |
| 2022年2 月 | Adobe Analytics から Customer Journey Analytics に移行する管理者を対象とした新しいガイド：[Adobe Analytics から Customer Journey Analytics への進化](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/aa-to-cja.html?lang=ja) |
| **2022年1月** | |
| 2022年1月 | [Customer Journey Analytics でのバインディングディメンションと指標の使用](/help/use-cases/data-views/binding-dimensions-metrics.md)の新しいユースケース |
| 2022年1月 | [バインディングディメンションと指標](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/persistence.html?lang=ja#binding-dimension)、および新しい[[!UICONTROL 最初の事例]と[!UICONTROL 最後の事例]の配分設定](/help/data-views/component-settings/persistence.md#allocation-settings)に関する新機能のドキュメントを追加しました |
| 2022年1月 | [Adobe Analytics データと Customer Journey Analytics の Analytics データの比較](https://experienceleague.adobe.com/docs/analytics-platform/using/troubleshooting/compare.html?lang=ja)に関する新しい記事 |

{style="table-layout:auto"}

## 2021年

| 日付 | アップデートの内容 |
| --- | --- |
| **2021年11月** | |
| 2021 年 11 月 | 接続の詳細ページの「[[!UICONTROL スキップされたレコード]](/help/connections/manage-connections.md)」のドキュメントを更新しました。 |
| **2021年10月** | |
| 2021年10月 | Customer Journey Analytics の [Report Builder](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-reportbuilder/rb-overview) のドキュメント。 |
| 2021年10月 | Customer Journey Analytics [監査ログ](https://adobe.io/cja-apis/docs/endpoints/auditlogs/) API ドキュメント |
| 2021年10月 | ドキュメント化した [Analytics ダッシュボードのビジュアライゼーション](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=ja#apply-visualizations) |
| 2021年10月 | [!UICONTROL 接続]&#x200B;[データ保持](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=ja#set-rolling-window-for-connection-data-retention)のためのローリングウィンドウ（相対期間）のドキュメント。 |
| **2021年9月** | |
| 2021年9月 | [指標の重複の除外](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/metric-deduplication.html?lang=ja)ドキュメント |
| 2021年9月 | [レポートでの夏時間のサポート](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=ja#calendar) |
| 2021年9月 | [顧客カレンダー](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=ja#calendar)ドキュメント |
| 2021年9月 | [ブール値フィールド](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/behavior.html?lang=ja)ドキュメント |
| 2021年9月 | データビューのコンポーネント設定を個々のファイルに分割しました。<ul><li>[[!UICONTROL コンポーネント]設定の概要](/help/data-views/component-settings/overview.md)</li><li>[[!UICONTROL アトリビューション] コンポーネントの設定](/help/data-views/component-settings/attribution.md)</li><li>[[!UICONTROL 動作] コンポーネントの設定](/help/data-views/component-settings/behavior.md)</li><li>[[!UICONTROL 形式] コンポーネントの設定](/help/data-views/component-settings/format.md)</li><li>[[!UICONTROL 含む／除外] コンポーネントの設定](/help/data-views/component-settings/include-exclude-values.md)</li><li>[[!UICONTROL 指標の重複の除外] コンポーネントの設定](/help/data-views/component-settings/metric-deduplication.md)</li><li>[[!UICONTROL 値なし] コンポーネントの設定](/help/data-views/component-settings/no-value-options.md)</li><li>[[!UICONTROL 永続性]コンポーネント設定](/help/data-views/component-settings/persistence.md)</li><li>[[!UICONTROL 値のバケット化]コンポーネント設定](/help/data-views/component-settings/value-bucketing.md)</li></ul> |
| 2021年9月 | Customer Journey Analytics における[レポートスイートの結合の影響](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-overview/cja-b2c-overview/cja-faq#6.-considerations-when-merging-report-suites-in-cja)に関する新しい節。 |
| **2021年8月** | |
| 2021年8月 | Customer Journey Analytics の機能強化された[接続](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=ja)エクスペリエンスに関する新しい節。 |
| 2021年8月 | [データビューディメンションの大文字と小文字の区別](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=ja#configure-behavior-settings) に関する新しい節を追加しました。 |
| **2021年6月** | |
| 2021年6月 | ワークスペースの [以前のプロジェクトバージョン](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/build-workspace-project/save-projects.html?lang=ja#previous-version) に関する新しいドキュメントを追加しました。 |
| **2021年4月** | |
| 2021年4月 | [永続性](/help/data-views/component-settings/persistence.md) に関する新しいトピックを追加しました。 |
| 2021年4月 | ワークスペースでのスケジュール済みプロジェクトのサポートに関する新しいドキュメントを追加しました。 |
| 2021年4月 | [強化されたデータビューエクスペリエンス](/help/data-views/data-views.md) に関する新しいトピックを追加しました。 |
| 2021年4月 | [Google Analytics データの取り込み](/help/use-cases/third-party/ga/overview.md) と [データの分析](/help/use-cases/third-party/ga/report.md) に関する新しいトピックを追加しました。 |
| 2021年4月 | ワークスペースの[予定レポート](/help/analysis-workspace/export/t-schedule-report.md)に関するトピックを追加しました。 |
| 2021年4月 | [Customer Journey Analytics の高基数ディメンション](/help/components/dimensions/high-cardinality.md)に関する新しいトピック。 |
| **2021年3月** | |
| 2021 年 3 月 | [Analytics ダッシュボード](/help/mobile-app/home.md)（モバイルアプリ）のサポートに関するトピックを追加しました。 |
| 2021 年 3 月 | ワークスペースの [ユーザーの環境設定](/help/analysis-workspace/user-preferences.md) に関する新しいトピックを追加しました。 |
| **2021年2月** | |
| 2021 年 2 月 | [Adobe Experience Platform でのマーケティングチャネルディメンション](/help/use-cases/aa-data/marketing-channels.md) の使用に関する新しいトピックを追加しました。 |
| 2021 年 2 月 | 新しい [Customer Journey Analytics API](https://www.adobe.io/cja-apis/docs/) ドキュメントを公開しました。 |
| **2021年1月** | |
| 2021 年 1 月 | [データセットへの標準検索の追加](/help/connections/standard-lookups.md)に関する新しいトピックです。 |

{style="table-layout:auto"}

## 2020年

| 日付 | アップデートの内容 |
| --- | --- |
| 2020年11月13日（PT） | [クロスチャネル分析](/help/stitching/overview.md)に関する新しいトピックを追加しました。データセットのユーザー ID のキーを変更し、複数のデータセットをシームレスに組み合わせることができます。 |
| 2020年11月13日（PT） | [コールセンターと web データの読み込み](/help/use-cases/cross-channel/call-center.md) に関する新しいユースケースを追加しました。 |
| 2020年11月10日（PT） | [FAQ](/help/getting-started/cja-faq.md) に対するデータコンポーネントの削除の影響に関する節を追加しました。 |
| 2020年11月2日 | 「[Customer Journey Analytics 機能のサポート](/help/getting-started/aa-vs-cja/cja-aa.md)」ページを更新しました。 |
| 2020年11月 | 接続の [バックフィル制限の削除](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=ja#backfill-historical-data) に関する内容を追加しました。 |
| 2020年10月7日（PT） | [組み合わせイベントデータセット](/help/connections/combined-dataset.md) に関するトピックを追加しました。 |
| 2020年9月15日（PT） | [データの取り込み](/help/data-ingestion/data-ingestion.md) に関するトピックを追加しました。 |
| 2020年9月2日（PT） | [ユーザー権限](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-overview.html?lang=ja) に関する節を更新しました。 |
| 2020年7月 | [ユーザー ID の「ID マップ」オプション](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=ja) に関する情報を追加しました。 |
| 2020年7月 | [オブジェクト配列](/help/use-cases/object-arrays.md) または「データ階層」に関する新しいトピックを追加しました。 |
| 2020年4月14日（PT） | 「[接続の作成](/help/connections/create-connection.md)」トピックの最新 UI を更新しました。 |
| 2020年2月27日 | [Customer Journey Analytics 機能のサポート](/help/getting-started/aa-vs-cja/cja-aa.md)を更新しました。 |
| 2019年12月 | Customer Journey Analytics ドキュメントの最初のドラフト |

{style="table-layout:auto"}
