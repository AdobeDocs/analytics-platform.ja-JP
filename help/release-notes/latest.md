---
title: 最新のCustomer Journey Analytics リリースノート
description: 最新のCustomer Journey Analytics リリースノート（新機能、修正済みの問題、現在延期されているリリースなど）をご覧ください。
exl-id: e8eab856-34e0-4875-b441-b1e680b9e111
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/EQKhna8E33DddZQGWe3ASBKMY9r-UsfuUcJg7DMwH0w'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: ad333ea6-e90d-4c8f-8d61-9f8690784d6f
    internal-label: Templates
  - id: ad5685a0-8296-4a0c-814c-658c10b4af12
    internal-label: Content Analytics
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: d3c978ee-1ff0-4475-968a-721e2dd99ef1
    internal-label: Freeform tables
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: ee41180fa5d78c0f18c0e8b5025c2cb5e9c83c6c
workflow-type: tm+mt
source-wordcount: '1535'
ht-degree: 14%
---
# 最新のCustomer Journey Analytics リリースノート（2026年10月～12月）

**最終更新**: 2026年12月11日（PT）

これらのリリースノートは、2026年10月から12月のリリース期間をカバーしています。 Adobe Customer Journey Analytics リリースは、[継続的な配信モデル](releases.md)に基づいて動作します。このモデルにより、機能のデプロイメントに対する、よりスケーラブルかつ段階的なアプローチが可能になります。 したがって、これらのリリースノートは月に数回更新されます。 リリースノートを定期的に確認してください。

## 新機能または更新された機能

| 機能と説明 | [ロールアウト開始](releases.md) | [一般公開](releases.md) |
| -----------|-----------|-----------|
| **Customer Journey Analytics MCP サーバーの読み取り専用アクセス許可**<br/>&#x200B;管理者は、ユーザーにCustomer Journey Analytics MCP サーバーへの読み取り専用アクセス権を付与できるようになりました。 新しい[!UICONTROL MCP読み取り専用アクセス &#x200B;]権限アイテムでは、プロジェクト、セグメント、計算指標を作成せずに、すべての読み取り専用ツールにアクセスできます。<p>既存の[!UICONTROL MCP アクセス &#x200B;]権限項目の名前が[!UICONTROL MCP フルアクセス &#x200B;]に変更されました。 この権限を持つユーザーは、コンポーネントの作成、変更、削除を行うツールを含む、すべてのツールにアクセスできます。</p><p>詳しくは、Customer Journey Analytics MCP サーバーのドキュメントの[権限の設定](https://developer.adobe.com/analytics-mcp/docs/guides/permissions)を参照してください。</p> | | 2026年10月6日（PT） |
| **会話インサイトを利用して、Analysis WorkspaceのLLM カスタマーエクスペリエンスを分析**<br/> Customer Journey Analyticsでは、非構造化チャットデータをAnalysis Workspaceに取り込み、プロパティ全体で発生するLLMを活用した閲覧体験と購買体験についてレポートを作成できるようになりました。<p>この機能を使用すると、次のことが可能になります。</p><ul><li>Web SDKを使用して、会話型エージェント（組織のカスタムエージェントまたはAdobe Brand Concierge）からプロンプト、レスポンス、エージェントメタデータを収集します。</li><li>意図、トーン、センチメントを分析することで、顧客が何を求めているのか、担当者がどのように反応するのか、顧客がどのように感じているのかを把握できます。</li><li>既存のスキーマ、データセット、データビューを利用して大規模に分析し、Analysis Workspaceでインサイトを獲得できます。</li><li>エージェントとのやり取りを、より広範なカスタマージャーニーに結び付けることで、結果に会話を結びつけ、コンバージョンやエンゲージメントなどへの実際の影響を測定することができます。</li></ul><p>以前は、LLMを活用したエクスペリエンスを測定するのは困難で、既存のカスタマージャーニーとつながることもほぼ不可能でした。</p><p>詳しくは、[会話インサイト &#x200B;](/help/conversation-insights/overview.md)を参照してください。</p> | 2026年10月29日（PT）<p>（当初は2026年9月22日に予定）</p> | 未定 |
| **Adobe Brand Visibilityとの統合**<br/> Adobe Adobe Brand Visibilityを組織のCustomer Journey Analyticsデータと連携させて、AIを活用した発見が、web サイトの実際のエンゲージメントとビジネスの成果にどのように結びつくのかを測定できます。<p>詳しくは、[Adobe Brand Visibilityとの連携](/help/integrations/bv/bv.md)を参照してください。</p> | | 2026年10月8日（PT） |
| **ジャーニーキャンバス：パーセンテージの比較**<br/> ジャーニーを前の期間と比較する際に、新しい[!UICONTROL &#x200B; パーセンテージの比較] オプションを有効にして、各ノード、矢印、フォールアウトのパーセンテーションポイントの変化を表示できるようになりました。 これは、ノード間のリテンションやフォールアウトなどのレートを比較する場合に便利です。ジャーニーのユーザー数が日付範囲によって異なる場合でも、比較は正確に保たれます。<p>詳しくは、[ジャーニーキャンバスのビジュアライゼーションの設定](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings)の「パーセンテージの比較」を参照してください。</p> | | 2026年10月19日（PT） |
| **ビジュアライゼーションの簡潔な凡例ラベル**<br/> ビジュアライゼーションの凡例ラベルを短くできるようになりました。一目で見分けることができます。 [!UICONTROL 簡潔なラベル &#x200B;]設定では、すべてのラベルが共有する指標、セグメント、ディメンション項目、日付範囲名を削除することで、1つのラベルを他のラベルと区別する情報にインテリジェントに焦点を当てています。<p>簡潔なラベルを使用しない場合、すべての凡例ラベルは共有名を繰り返します。これにより、ホバーでのみ違いが表示される長いラベルが作成される場合があります。</p><p>簡潔なラベルはデフォルトでオフになっており、積み重ねバージョンを含むエリア、バー、コンボ、ドーナツ、ヒストグラム、水平バー、線、ベンのビジュアライゼーションで使用できます。</p><p>詳しくは、[簡潔ラベル &#x200B;](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels)を参照してください。</p> | | 2026年10月29日（PT） |
| **コンポーネントとプロジェクトの説明を自動的に生成する** <br/> ディメンション、指標、計算指標、セグメント、日付範囲の説明を自動的に生成できるようになりました。 これにより、Workspace ユーザーは、特に大規模なコンポーネントライブラリを持つ組織で、使用するコンポーネントを理解できます。 <p>1つのコンポーネントに対して説明を生成したり、同時に多くのコンポーネントに対して説明を生成したりできます。 詳しくは、[説明の自動生成](/help/components/add-component-descriptions.md#automatically-generate-descriptions)を参照してください。</p><p>また、[&#x200B; プロジェクトを保存](/help/analysis-workspace/build-workspace-project/save-projects.md)するとき、または[&#x200B; プロジェクト情報と設定](/help/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings)からWorkspace プロジェクトの説明を生成することもできます。</p> | 2026年10月29日（PT） | 2026年11月18日（PT） |
| **CX Enterprise Coworker: コンテンツに関する質問** <br/>Content Analyticsからコンテンツに関する正確な回答を得るために、共同作業者チャットを使用できるようになりました。 「前四半期に最も売上を伸ばした画像は？」などの具体的な質問や、「どのようなコンテンツを優先すればよいか？」などの一般的な質問を考えてみましょう。 Adobe Content Analyticsのデータがどのように構造化されているかを理解し、経験豊富なアナリストならではのレポートルールを適用します。そのため、Content Analyticsの専門知識がなくても、マーケターやビジネスユーザーは信頼性の高い結果を得ることができます。<p>詳しくは、[同僚チャットを使用したコンテンツに関する質問](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/use-cases/data-insights/content-performance/ask-content-questions)を参照してください。</p> | 2026年10月14日（PT） | 2026年11月3日（PT） |
| **Coworkerの製品内エクスペリエンス**<br/> Coworkerは、Analysis Workspaceのチャットパネルで利用できるようになりました。 共同作業者は、開いているプロジェクトをコンテキストとして使用するので、プロジェクトに何が含まれているかを説明せずに分析について質問できます。<p>Adobe Workfrontの製品体験を活用することで、次のことが可能になります。</p><ul><li>進行中のプロジェクトを要約し、インサイトを見つけ出して、根本原因の分析を実行します。</li><li>自然言語プロンプトを使用してプロジェクトを構築および編集します。 例えば、パネルや表を追加したり、データを分類したり、ビジュアライゼーションタイプや日付範囲を変更したり、セグメントを作成したりできます。</li></ul><p>詳しくは、[共同作業者に対する製品内エクスペリエンスの使用](/help/analysis-workspace/coworker.md)を参照してください。</p> | 2026年10月29日（PT） | 2026年12月7日（PT） |
| **Customer Journey Analytics API：高度な日付傾向レポート**<br/>&#x200B;日付範囲の比較やセグメントの追加など、日付傾向レポートの高度な機能について説明する新しいガイドです。<p>詳しくは、Customer Journey Analytics API ドキュメントの[高度な日付トレンドレポート &#x200B;](https://developer.adobe.com/cja-apis/docs/endpoints/reporting/advanced)を参照してください。</p> | | 2026年11月1日（PT） |



### Customer Journey Analytics の修正点

<!--The following list is up to Dec 11 @3:25pm-->

**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343, AN-454991 468242 467910 510057, AN – 動詞，AN – 動詞
**コンポーネント**：
**接続**: AN-511812、AN-510612
**Content Analytics**: AN-497715
**ガイド付き分析**:AN-504083、AN-504730
**エクスポート**: AN-508165、AN-505906、AN-501209、AN-509041、AN-502746、AN-495079、AN-493500、AN-498685、AN-513644、AN-497063
**データビュー**: AN-511664, AN-506759, AN-505157, AN-501126, AN-503546, AN-504076, AN-504527, AN-497685, AN-497088, AN-496558, AN-460972, AN-442279, AN-517985
**データ収集**: AN-506709, AN-504179, AN-503622, AN-504626, AN-504563, AN-502231, AN-500536, AN-498557, AN-496372, AN-499561, AN-499778, AN-490474, AN-494240, AN-492237, AN-494263, AN-498784, AN-512235, AN-512119, AN-499061, AN-491239, AN-513388 509825, AN-
**実装**:
**Report Builder**: AN-507040、AN-503623、AN-498671、AN-496203、AN-495591、AN-499565、AN-499494、AN-502100、AN-513348、AN-452887、AN-441864、AN-377504
**レポート**: AN-507802, AN-506816, AN-508473, AN-508011, AN-502941, AN-501642, AN-501548, AN-505577, AN-501963, AN-501894, AN-501767, AN-497724, AN-499212, AN-495639, AN-499369, AN-496254, AN-501809, AN-494375, AN-512476, AN-498854, AN-496975 462471 463210 511755, AN-, AN-, AN-
**セグメント化**: AN-501768、AN-504667、AN-510436、AN-510285、AN-513289、AN-458284、AN-463078、AN-465305
**スケジュール済みレポート**: AN-512029、AN-509009、AN-498635、AN-494373、AN-493900
**共有の指標とディメンション**: AN-503177、AN-496649、AN-512578
**オーディエンス分析**: AN-503070、AN-502214、AN-498642、AN-430065
**その他**: AN-458463

## 延期された機能

| 機能と説明 | [ロールアウト開始](releases.md) | [一般公開](releases.md) |
| -----------|-----------|-----------|
| **合計母集団レポート**<br/> Customer Journey Analytics接続に存在するプロファイルおよびルックアップデータセットで定義されたエンティティを分析してレポートできるようになりました。 また、分析とレポートは、イベントデータセットの時間ベースの一連のイベントにとどまりません。 <p>この能力により、ビジネスの顧客基盤のあらゆる範囲を反映する、新しいクラスのクエリ、指標、オーディエンス定義が可能になります。</p><p>（ドキュメントのリンクは以下を参照。）</p> | | 未定<p>（当初は2026年9月22日に予定）</p> |
| **ストリーミングメディアサービス：スケジュールデータのサポート** <br/>過去のライブストリーミングメディアコンテンツのスケジュールデータをアップロードして、閲覧者数をより簡単かつ正確に追跡できるようになりました。<p>次に、スケジュールデータアップロードでサポートされるライブコンテンツの例を示します。</p><ul><li>FAST （無料の広告サポート付きテレビ）プラットフォーム</li><li>ローカルストリーム</li><li>ライブスポーツ</li></ul><p>スケジュールデータをアップロードすると、アップロードファイルで指定した時間帯に放送された個々の番組の閲覧者数データを追跡できます。 特定のトピックやプログラムセグメントの閲覧者数データを収集することもできます。</p><p>これらの機能は、ストリーミングメディアコレクションの実装方法に関係なく使用できます。</p><p>以前は、ライブコンテンツを分析する際に、特定のセッションを特定のプログラムに正確に紐付けることが難しく、特定のセッションを個々のトピックやプログラムセグメントに紐付けることはできませんでした。</p><p>詳しくは、「[&#x200B; ライブコンテンツを追跡するためのスケジュールデータのアップロード &#x200B;](https://experienceleague.adobe.com/ja/docs/media-analytics/using/media-use-cases/track-schedule-data)」を参照してください。</p> | 2025年10月29日（PT） | 未定<p>（当初は2025年10月29日に予定）</p> |

>[!MORELIKETHIS]
>
>* [2026年の以前のCustomer Journey Analytics リリースノート &#x200B;](/help/release-notes/2026.md)
>* [Adobe Analytics リリースノート](https://experienceleague.adobe.com/docs/analytics/release-notes/latest.html?lang=ja)
>* [ストリーミングメディアコレクションのリリースノート](https://experienceleague.adobe.com/docs/media-analytics/using/additional-resources/release-notes.html?lang=ja)
>* [CX Enterprise リリースノート &#x200B;](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=ja)
>* [Customer Journey Analytics ドキュメントの更新](/help/release-notes/doc-changes.md)
