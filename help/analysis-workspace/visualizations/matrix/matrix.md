---
title: Analysis Workspaceでの行列の視覚化の概要
description: Customer Journey Analytics Analysis Workspaceの行列ビジュアライゼーションについて、その内容、使用するタイミング、他のビジュアライゼーションとの比較などについて説明します。
feature: Visualizations
role: User
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
subfeature_v2:
  - id: ddf59f64-0e46-4986-a525-056acc143c70
    internal-label: Workspace visualizations
  - id: bee1d787-7e5f-52f2-a27b-db3204cbc423
    internal-label: Visualizations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: f0d52263c41937e480bca0da7f5884c49c3fec11
workflow-type: tm+mt
source-wordcount: '1816'
ht-degree: 1%
---

# マトリックスの概要 {#matrix-overview}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_button"
>title="マトリックス"
>abstract="選択した指標に基づいて、2つのディメンションのディメンション項目がどのように重複または相関しているかを表示します。"

<!-- markdownlint-enable MD034 -->

Analysis Workspaceの行列ビジュアライゼーションを使用すると、2つのディメンションのディメンション項目の重なり合いや相関関係を確認できます。

1つのディメンションのDimension項目は行（Y軸に沿って）に表示され、他のディメンションのディメンション項目は列（X軸に沿って）に表示されます。 交差する各セルには、選択した指標に基づいて、重複データまたは相関データが表示されます。

例えば、次のマトリックスのビジュアライゼーションは、デバイス名のイベントの重複カウントを国コードで示しています。

* Dimension 1 （行ディメンション）：デバイス名

* Dimension 2 （列ディメンション）：国コード

* 指標：イベント

![&#x200B; マトリックスの概要](assets/matrix-overview.png)

## 主な特長

* **2つの異なるディメンションを比較**：あるディメンションのディメンション項目が別のディメンションのディメンション項目にどのように関連しているかを確認します。

* **ディメンションと自分自身を比較する**：同じディメンション内のディメンション項目が互いにどのように関連付けられているかを確認します。

* **比較するディメンション項目を選択**：デフォルトでは、指標の値が最も高いディメンション項目がマトリックスに含まれます。 または、比較する特定のディメンション項目を検索することもできます。 詳しくは、[行列ビジュアライゼーションの作成](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)を参照してください。

* **重複**：行ディメンション項目と列ディメンション項目の両方を含む人物、セッション、またはイベントについて、選択した指標の値を表示します。 詳しくは、[重複数と相関強度について](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)を参照してください。

* **相関関係**: -1 （常に反対方向に移動）から+1 （常に一緒に移動）までのスケールで、ディメンション項目の傾向を詳しく確認します。 詳しくは、[重複数と相関強度について](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)を参照してください。

* **ヒートマップの色**：セルの色は、重なり合いが高いか低いか、または相関関係が正か負か、およびどの程度強いかを示します。 オーバーラップと相関関係には、別々のカラーパレットがあります。 詳しくは、[重複数と相関強度について](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)を参照してください。

## 潜在的なインサイト

### 重複

行列ビジュアライゼーションを作成するときに&#x200B;[!UICONTROL **重複数**]&#x200B;を選択し、選択したコンテナ内でディメンション項目が同時に発生する場所を見つけます。

| インサイト | 例 | 行列の設定 |
|---------|----------|---------|
| どの商品を一緒に購入または閲覧したかを分析します。 | <ul><li>どの商品が同じ順序で一緒に購入されますか？</li><li>同じ人物が同じ商品を閲覧したり、カートに追加したり、購入したりするのはどの組み合わせですか？</li></ul> | 例えば、[行列ビジュアライゼーション &#x200B;](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)を設定する場合、次のコンポーネントと値を使用して、どの製品が同じ順序で一緒に購入されているかを確認できます。<ul><li>[!UICONTROL **マトリックスの種類**]: [!UICONTROL **重複数**]</li><li>[!UICONTROL **行ディメンション**]: _製品名_</li><li>[!UICONTROL **列ディメンション**]: _製品名_</li><li>[!UICONTROL **指標**]: _注文_</li><li>[!UICONTROL **コンテナ**]: [!UICONTROL **イベント**]</li></ul><p>各セルには、両方の製品を含む注文数が表示されます。</p><p>同じユーザーが操作する製品のペアを確認するには、指標として&#x200B;_人物_、コンテナとして&#x200B;[!UICONTROL **人物**]&#x200B;を使用します。 各セルには、1つの製品を閲覧したり、もう1つの製品を購入したりするなど、イベントで両方の製品を持っていた人の数が表示されます。</p> |
| クロスチャネル行動の分析： | <ul><li>各マーケティングチャネルの組み合わせから何人の人が来たのでしょうか？</li><li>同じセッション内で、デバイスまたはデータソース（携帯電話とタブレットの両方など）の各組み合わせを使用するユーザー数はどれくらいですか？</li></ul> | 例えば、[行列ビジュアライゼーション &#x200B;](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)を設定する場合、次のコンポーネントと値を使用して、マーケティングチャネルの各組み合わせから何人が来たのかを確認できます。<ul><li>[!UICONTROL **マトリックスの種類**]: [!UICONTROL **重複数**]</li><li>[!UICONTROL **行ディメンション**]: _マーケティングチャネル_</li><li>[!UICONTROL **列ディメンション**]: _マーケティングチャネル_</li><li>[!UICONTROL **指標**]: _人_</li><li>[!UICONTROL **コンテナ**]: [!UICONTROL **人物**]</li></ul><p>各セルには、両方のマーケティングチャネルから来た人の数が表示されます。</p><p>次のコンポーネントと値を使用して、同じセッション内でデバイスまたはデータソース（携帯電話とタブレットの両方など）の各組み合わせを使用するユーザー数を確認できます。</p> <ul><li>[!UICONTROL **マトリックスの種類**]: [!UICONTROL **重複数**]</li><li>[!UICONTROL **行ディメンション**]: _デバイス_</li><li>[!UICONTROL **列ディメンション**]: _デバイス_</li><li>[!UICONTROL **指標**]: _人_</li><li>[!UICONTROL **コンテナ**]: [!UICONTROL **セッション**]</li></ul> <p>各セルには、同じセッションで両方のデバイスを使用したユーザーの数が表示されます。</p> |
| 2つの側面のパターンとギャップを見つける。 | <ul><li>一部の地域では効果を発揮するものの、他の地域では効果を発揮しないキャンペーンはどれか？</li><li>各デバイスタイプで最もパフォーマンスが高いコンテンツの種類は？</li></ul> | 例えば、[行列ビジュアライゼーションを設定する場合](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)は、次のコンポーネントと値を使用して、一部の地域ではパフォーマンスが高く、他の地域ではパフォーマンスが低いキャンペーンを確認できます。<ul><li>[!UICONTROL **マトリックスの種類**]: [!UICONTROL **重複数**]</li><li>[!UICONTROL **行ディメンション**]: _キャンペーン_</li><li>[!UICONTROL **列ディメンション**]: _地域_</li><li>[!UICONTROL **指標**]: _注文_</li><li>[!UICONTROL **コンテナ**]: [!UICONTROL **セッション**]</li></ul><p>各セルには、キャンペーンと地域の両方を含むセッションからの注文が表示されます。 キャンペーンの行のセルを比較して、キャンペーンのパフォーマンスが高い領域と低い領域を確認します。</p> |

{style="table-layout:auto"}

### クロス集計

行列ビジュアライゼーションを作成する際に、[!UICONTROL **相関強度**]&#x200B;を選択して、トレンドラインが一緒に、または反対方向に移動するディメンション項目を見つけます。 ビジュアライゼーション内の任意のセルを右クリックして、[&#x200B; トレンドデータを表示](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#view-trend-data)できます。

| インサイト | 例 | 行列の設定 |
|---------|----------|---------|
| [Adobe Marketing Campaign Analytics](https://experienceleague.adobe.com/ja/docs/marketing-campaign-analytics/using/overview)で使用した費用データなど、チャネル別のマーケティング費用を比較します。 | <ul><li>その傾向に応じて、どのマーケティングチャネルが多く支出しているか？ これにより、「ホリデーキャンペーン中にテレビと有料ソーシャル広告の両方の費用が増加しますか？」といった質問を把握できます。</li><li>他のチャネルとは独立して、または反対の方向に移動する支出があるチャネルはどれですか？ これは、予算をテレビから有料ソーシャル広告に移行する際に、有料ソーシャル広告の支出が増加するにつれてテレビの支出が減少するといった質問を理解するのに役立ちます。</li></ul> | 例えば、[行列ビジュアライゼーション &#x200B;](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)を設定する場合、次のコンポーネントと値を使用して、トレンドの支出額があるマーケティングチャネルを確認できます。<ul><li>[!UICONTROL **行列タイプ**]: [!UICONTROL **相関強度**]</li><li>[!UICONTROL **行ディメンション**]: _マーケティングチャネル_</li><li>[!UICONTROL **列ディメンション**]: _マーケティングチャネル_</li><li>[!UICONTROL **指標**]: _支出_</li></ul><p>各セルは、2つのマーケティングチャネルのトレンドに対して、-1から+1まで、どの程度支出しているかを示しています。</p> |
| ページや商品のトレンドを比較。 | <ul><li>ページビューの傾向が強いページはどれですか？ これにより、発売後に新製品ページのページビューが増加した場合、その製品のFAQ ページのページビューも増加するといった質問を把握できます。</li><li>どんな商品が売れ行きが一緒になって、どんなトレンドが逆方向にあるのか？ これにより、「新しいモデルの販売が増加した場合、以前のモデルの販売は減少しますか？」といった質問を把握できます。</li></ul> | 例えば、[行列ビジュアライゼーション &#x200B;](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)を設定する場合、次のコンポーネントと値を使用して、トレンドが一緒になるページビューを持つページを確認できます。<ul><li>[!UICONTROL **行列タイプ**]: [!UICONTROL **相関強度**]</li><li>[!UICONTROL **行ディメンション**]: _ページ_</li><li>[!UICONTROL **列ディメンション**]: _ページ_</li><li>[!UICONTROL **指標**]: _ページビュー_</li></ul><p>各セルは、2つのページのページビューが–1から+1まで、どの程度密接に推移しているかを示します。</p> |
| 季節性やキャンペーンなど、共通の外部要因を特定する。 Dimensionのアイテムは、一緒に発生することはほとんどない場合でも、一緒にトレンドを取り入れることができます。 | <ul><li>めったに一緒に買われないにもかかわらず、売れ行きが上がったり下がったりする商品はどれですか？ これにより、「日焼け止めと水着の売上は夏に増加しますか？」といった質問を把握できます。</li></ul> | 例えば、[行列の可視化](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)を設定する場合、次のコンポーネントと値を使用して、上昇率と下降率が一緒に発生する製品を確認できます。<ul><li>[!UICONTROL **行列タイプ**]: [!UICONTROL **相関強度**]</li><li>[!UICONTROL **行ディメンション**]: _製品名_</li><li>[!UICONTROL **列ディメンション**]: _製品名_</li><li>[!UICONTROL **指標**]: _収益_</li></ul><p>各セルは、2つの製品の売上が–1から+1まで、どの程度密接に推移しているかを示しています。 めったに一緒に購入されない製品間の強い相関関係は、季節性などの共通の外部影響を示すことができます。</p> |

{style="table-layout:auto"}

<!-- SME CHECK: The SME said that marketing spend by channel (for Marketing Campaign Analytics) is one of the main use cases. Where does the spend data come from (such as summary data), and which metric and dimension do users typically choose (the table uses Marketing Channel and Spend as placeholders)? Is there a reason to call out, such as channels whose spend moves together being hard to separate in a mix model? Marketing Campaign Analytics spend data is often weekly. Should the doc tell users to select Week or a coarser Correlation granularity for spend data to correlate meaningfully? -->

## 行列、フリーフォームテーブル、ベン、散布図のいずれかを選択します

マトリックスのビジュアライゼーションは、フリーフォームテーブル [&#128279;](/help/analysis-workspace/visualizations/freeform-table/freeform-table-multidimensions.md)で複数のディメンション列を使用すると類似しており、[&#x200B; ベンのビジュアライゼーション &#x200B;](/help/analysis-workspace/visualizations/venn.md)、[散布型のビジュアライゼーション &#x200B;](/help/analysis-workspace/visualizations/scatterplot.md)があります。 これらのビジュアライゼーションでは、コンポーネント同士がどのように関連しているかを示しますが、使用するコンポーネントと結果の表示方法が異なります。

### 各ビジュアライゼーションを使用するタイミング

分析に最適なビジュアライゼーションを選択します。

| ビジュアライゼーション | 使用するタイミング |
| --- | --- |
| **マトリックス** | 特定の指標について、あるディメンションの各ディメンション項目が、他のディメンション項目の各ディメンション項目とどのように関連しているかを確認します。これには、一緒に傾向があるギャップやディメンション項目も含まれます。<p>![2つのディメンションのディメンション項目のグリッドを表示するマトリックスのビジュアライゼーション &#x200B;](assets/matrix-overview.png){width="600"}</p> |
| **複数のディメンション列を持つフリーフォームテーブル** | フリーフォームテーブルには、最大5つのディメンションを別々の列として追加できます。 テーブルの同じ行に表示されるDimension項目は連結されます。 テーブルに任意の数の指標を追加して、連結されたディメンション項目ごとに指標データを表示します。 連結されたディメンション項目に分類をフィルタリング、並べ替え、追加します。<p>![複数のディメンション列を持つフリーフォームテーブル。各行は、各ディメンションから1つのディメンション項目を組み合わせています](../freeform-table/assets/multi-dim-example.png){width="600"}</p> |
| **ベン図** | 1つの指標の場合、最大3つのセグメントの重複を表示します。<p>3つのセグメントの重複を示す![&#x200B; ベンのビジュアライゼーション &#x200B;](../assets/venn.png){width="600"}</p> |
| **散布図** | 2つまたは3つの指標のディメンション項目を比較して、パターンと異常値を見つけることができます。<p>![&#x200B; ディメンション項目を2つの指標でプロットする散布図のビジュアライゼーション &#x200B;](../assets/scatter.png){width="600"}</p> |

{style="table-layout:auto"}

### 違いについて

<!-- SME CHECK: Confirm the Matrix cells: segments can't be used as rows or columns. Container row: confirm that freeform combinations are based on the dimension items that apply to each event. -->

| 関数 | マトリックス | フリーフォームテーブルの複数のディメンション列 | ベン図 | 散布図 |
| --- | --- | --- | --- | --- |
| **使用されるコンポーネント** | 2次元；1指標<p>2つのディメンションまたは1つのディメンションのディメンション項目をそれ自体と比較します。</p> | 最大5つのディメンション（任意の数の指標）<p>同じ行に表示されるDimension項目は、連結され、1つのディメンション項目のように動作します。 連結された行は、指標の値によって比較されます。</p> | 最大3 セグメント、1指標<p>セグメント間の重複を比較します。</p> | 1 ディメンション、最大3つの指標<p>指標をまたいでディメンション項目を比較します。</p> |
| **コンテナ** | ビジュアライゼーションで設定する：人物（デフォルト）、セッション、イベント<p>Dimensionの項目が重複するのは、同じ人物、同じセッション、または同じイベントに両方が存在する場合のみです。 個人とセッションの場合、ディメンション項目は任意の順序で発生する可能性があります。 各セルは、コンテナ内の両方のディメンション項目を含むセグメントのように機能します。</p><p>重複カウントでのみ使用できます。</p> | コンテナ設定なし<p>各行は、同じイベントに適用されるディメンション項目を組み合わせます。 ユーザーやセッションなど、選択した指標によって、カウントされる指標が決まります。</p> | 各セグメントに設定<p>各セグメントは、独自の[&#x200B; コンテナ &#x200B;](/help/components/segments/seg-overview.md#containers) （人物、セッション、イベント）を使用します。 この指標は、各オーバーラップでカウントされる内容を決定します。</p> | コンテナ設定なし<p>カウントされる指標は選択した指標によって決まります。</p> |
| **レイアウト** | ピボットテーブルと同様のグリッド<p>1つのディメンションのDimension項目は行で、他のディメンションのディメンション項目は列です。</p> | リスト<p>各行は、各次元列の1つの次元項目を結合します。</p> | 重なり合う円 | X軸とY軸のドット |
| **重複を表示** | はい<p>行の各ディメンション項目と列の各ディメンション項目の重なりを示します。</p><p>行列の作成時に&#x200B;**[!UICONTROL 重複数]**&#x200B;を選択します。</p> | はい<p>ディメンション項目の各組み合わせ（行ごとに1つの組み合わせ）の指標を表示します。</p> | はい<p>セグメント間の重複を表示します。</p> | いいえ |
| **相関関係を表示** | はい、ディメンション項目間<p>ディメンション項目が時間の経過とともにどのように近い傾向を示し、-1 （反対方向）から+1 （一緒）までのスケールで示します。</p><p>行列を作成するときは、**[!UICONTROL 相関強度]**&#x200B;を選択します。</p> | いいえ | いいえ | はい、指標の間<p>指標が互いにどのように関連付けられているかを示します。 各ドットは、最大3つの指標でプロットされたディメンション項目です。</p> |

{style="table-layout:auto"}

