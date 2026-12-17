---
title: Analysis Workspaceでの行列ビジュアライゼーションの設定
description: Customer Journey Analytics Analysis Workspaceで行列ビジュアライゼーションを設定する方法について説明します。これには、コンポーネント、表示オプション、設定が含まれます。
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
source-wordcount: '2077'
ht-degree: 8%
---

# 行列ビジュアライゼーションの設定

マトリックスのビジュアライゼーションは、2つのディメンションのディメンション項目の重なり合いや相関関係を示す値のグリッドです。 各セルには、行ディメンション項目と列ディメンション項目の交点が表示されます。

![行列の可視化](assets/matrix-overview.png)

## マトリックスの概要

行列の可視化について詳しくは、[行列の概要](/help/analysis-workspace/visualizations/matrix/matrix.md)を参照してください。

* 主な特長

* 潜在的なインサイト

* 行列、フリーフォームテーブル、ベン、散布図の違い

## 行列ビジュアライゼーションの作成

1. プロジェクトに空のパネルを追加し、左側のパネルで「[!UICONTROL **ビジュアライゼーション**]」アイコンを選択してから、[!UICONTROL **マトリックス**] ビジュアライゼーションをパネルにドラッグします。<!-- FOLLOW-UP: add the Matrix icon before the name when it's available in help/assets/icons. -->

   または

   [&#x200B; ビジュアライゼーションの概要](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md)の「[&#x200B; ビジュアライゼーションをパネル &#x200B;](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#add-visualizations-to-a-panel)に追加」セクションで説明されている方法で、行列ビジュアライゼーションを追加します。

   <!-- add screenshot of the Matrix configuration fields -->

1. 次の情報を指定して、行列のビジュアライゼーションを設定します。 設定の例については、[&#x200B; マトリックスの概要](/help/analysis-workspace/visualizations/matrix/matrix.md)の[潜在的なインサイト &#x200B;](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights)を参照してください。

   | フィールド | 関数 |
   |---------|----------|
   | [!UICONTROL **行列タイプ**] | マトリックスのビジュアライゼーションに重複カウントまたは相関強度が表示されているかどうか。 一部の設定は、1つのタイプでのみ使用できます。<ul><li>[!UICONTROL **重複数**]：各セルは、選択した指標の値として、行ディメンション項目と列ディメンション項目の重複量を示します。</li><li>[!UICONTROL **相関強度**]：各セルは、選択した指標に対して、行ディメンション項目と列ディメンション項目のトレンドが時間の経過とともにどの程度密接に関連しているかを示します。</li></ul><p>詳しくは、[重複数と相関強度について](#understand-overlap-count-and-correlation-strength)を参照してください。</p><!-- FOLLOW-UP: Placeholder. The field name, its options, its position in the build settings, and the default type are TBD. --> |
   | [!UICONTROL **行ディメンション**] | 項目が行列の行として表示されるディメンション。 |
   | [!UICONTROL **列ディメンション**] | 項目が行列の列として表示されるディメンション。 <p>行ディメンションと列ディメンションの両方に同じディメンションを選択した場合、行列のビジュアライゼーションはディメンション項目を互いに比較します。 例えば、両方のディメンションが&#x200B;_デバイスタイプ_&#x200B;の場合、各セルには、2つのデバイスタイプ（_携帯電話_&#x200B;や&#x200B;_タブレット_&#x200B;など）の重複または相関関係が表示されます。 対角線上と対角線下の値は互いにミラーされます。</p> |
   | [!UICONTROL **指標**] | 行ディメンション項目と列ディメンション項目の組み合わせについて、各セルが示す指標。<ul><li>**重複数：**&#x200B;指標は、行ディメンション項目と列ディメンション項目の両方を持つユーザー、セッション、またはイベント（コンテナによって異なります）に対して計算されます。 個人またはセッションコンテナでは、他のディメンション項目を含むイベントを含め、これらの人物またはセッションからのすべてのイベントが含まれます。 ユーザーまたはセッション自体をカウントするには、_ユーザー_&#x200B;または&#x200B;_セッション_&#x200B;を選択します。</li><li>**相関強度：**&#x200B;指標は、ディメンション項目ごとに経時的にトレンド化されます。</li></ul><p>詳しくは、[重複数と相関強度について](#understand-overlap-count-and-correlation-strength)を参照してください。</p> |
   | [!UICONTROL **コンテナ**]<p>重複カウントでのみ使用できます</p> | 行ディメンション項目と列ディメンション項目の重複の範囲を決定するコンテナ。 各セルは、両方のディメンション項目を持つ人物、セッション、イベントのセグメントのように機能し、そのセグメントに対して選択した指標の値を示します。 （コンテナ名が以下に示すデフォルト名と異なる場合は、データビューでカスタマイズされています）<ul><li>**人物：** （デフォルト）同じ人物が任意の順序で、任意の数のセッションにわたって両方を持っている場合、行ディメンション項目と列ディメンション項目が重複します。 例えば、同じ人が閲覧または購入した商品を指します。</li><li>**セッション：**&#x200B;行ディメンション項目と列ディメンション項目が、同じセッションで同じ順序で発生した場合に重なります。 例えば、同じセッションで表示された製品があります。</li><li>**イベント：**&#x200B;同じイベントで行ディメンション項目と列ディメンション項目が重複している。 たとえば、同じ順序で購入した商品です。</li></ul><!-- SME CHECK: Person container behavior was confirmed in the UI (Dec 7, 2026). Confirm Session and Event container behavior. --> |

1. （オプション）行または列として表示されるディメンション項目を選択します。 デフォルトでは、マトリックスのビジュアライゼーションには、選択した指標の値が最も高いディメンション項目が表示されます。 代わりに特定のディメンション項目を表示するか、検索に一致するディメンション項目のみを表示するには：

   1. [!UICONTROL **行ディメンション**] フィールドまたは&#x200B;[!UICONTROL **列ディメンション**] フィールドの横にある&#x200B;**フィルター** アイコン ![&#x200B; フィルター](/help/assets/icons/Filter.svg)をSelectします。 アイコンは、ディメンションを選択した後に表示されます。 _日_&#x200B;または&#x200B;_週_&#x200B;などの時間ディメンションでは使用できません。

   1. [!UICONTROL **検索**] ダイアログで、[!UICONTROL **単語またはフレーズ**]&#x200B;に単語またはフレーズを入力します。

      複数の基準で検索するか、特定のディメンション項目を常に除外するには、[!UICONTROL **詳細を表示**]&#x200B;を選択します。 詳細オプションは、フリーフォームテーブルをフィルタリングする場合と同じです。 詳細については、[単純または高度なフィルタリングをテーブルに適用する](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md#apply-simple-or-advanced-filtering-to-a-table)を参照してください。

      特定のディメンション項目を表示するには、ディメンション項目ごとに&#x200B;[!UICONTROL **等しい**]&#x200B;条件を1つ追加し、[!UICONTROL **条件が[!UICONTROL **&#x200B;一致&#x200B;**]に対して**]&#x200B;を満たしている場合は、を選択します。

   1. 「[!UICONTROL **適用**]」を選択します。

   <!-- SME CHECK: Does Row limit still apply to the dimension items that match the search (for example, 15 matches show only the top 10)? Is there a column limit (a built Matrix showed 10 rows but 9 columns)? The Include unspecified (none) check box appeared unavailable in the Search dialog; when is it available? Does the Filter icon change to show that a search is applied? -->

1. （オプション）次のいずれかの設定を変更します。

   | フィールド | 関数 |
   |---------|----------|
   | [!UICONTROL **行数の上限**] | 行列ビジュアライゼーションで表示される最大行数。 デフォルトは10、最大は25です。 |
   | [!UICONTROL **重なりパレット**]<p>重複カウントでのみ使用できます</p> | [重複数](#understand-overlap-count-and-correlation-strength)を示すセルのカラースケール。 |
   | [!UICONTROL **相関関係パレット**]<p>相関強度でのみ使用できます</p> | [相関強度](#understand-overlap-count-and-correlation-strength)を示すセルのカラースケール。 負と正の相関関係は異なる色を使用します。 |
   | [!UICONTROL **相関精度**]<p>相関強度でのみ使用できます</p> | [相関強度](#understand-overlap-count-and-correlation-strength)の計算に使用される時間粒度。 デフォルトでは、パネルの日付範囲に最も一致する精度が選択されます。 別の粒度を選択することもできます。 <p>次の精度を使用できます。</p><ul><li>[!UICONTROL **時間**]: 7日以内の日付範囲のデフォルト</li><li>[!UICONTROL **日**]：日付のデフォルトは7日を超え、最大3か月です</li><li>[!UICONTROL **週**]：日付のデフォルトは3か月を超え、最大1年です</li><li>[!UICONTROL **月**]: 1年を超える日付の既定値</li></ul><p>精度が相関関係に与える影響について詳しくは、[重複数と相関強度の理解](#understand-overlap-count-and-correlation-strength)を参照してください。</p><!-- SME CHECK: The SME said on Dec 4, 2026 that this setting will be a drop-down list where users choose the granularity, with a default based on the panel date range (the prototype set it automatically). The SME is confirming which granularity options will be available. Also confirm the default for each date range (the thresholds in this list are a best guess; a 14-day panel date range used Day in the prototype), and whether a granularity that you select changes if you later change the panel date range. --> |
   | [!UICONTROL **対角線のセル値**] | 行列のビジュアライゼーションで、ディメンション項目が自身を満たすセルを表示する方法。 この設定は、行ディメンションと列ディメンションが同じ場合にのみ使用できます。<ul><li>**[!UICONTROL Show]:**&#x200B;値を表示します。</li><li>**[!UICONTROL Dash]:**&#x200B;値の代わりにダッシュが表示されます。</li><li>**[!UICONTROL 空白]:** セルを空のままにします。</li></ul> |

1. 「[!UICONTROL **作成**]」を選択します。

   <!-- add screenshot -->

1. 次の節に進み、[重複数と相関強度を理解する](#understand-overlap-count-and-correlation-strength)。

## 重複数と相関強度を把握

<!-- FOLLOW-UP: This popover was written for the info icon on the overlap/correlation toggle, which was removed. Confirm where the info icon appears now (for example, next to the Matrix type field in the build settings). -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_overlap_correlation"
>title="重複カウントと相関の強さの比較"
>abstract="<p>**重複数**&#x200B;は、行ディメンション項目と列ディメンション項目の両方を持つ人物、セッション、またはイベント （コンテナによって異なります）に対して選択した指標の値です。 人物やセッションの場合は、これらの2つのディメンション項目を持つイベントだけでなく、すべてのイベントが含まれます。</p><p>**相関強度**&#x200B;は、2つのディメンション項目が指標の時間の経過とともにどの程度密接に動くかを示す–1から+1までの線形相関関係です。 値が +1 の場合は一緒に上昇および下降することを意味し、0 の場合は関係がないことを意味し、-1 の場合は反対方向に移動することを意味します。 相関の強さは重複とは別に計算されるので、重複がほとんどないディメンション項目でも強い相関を持つ場合があります。</p>"

<!-- markdownlint-enable MD034 -->

[行列ビジュアライゼーション &#x200B;](#build-a-matrix-visualization)を作成する場合、[!UICONTROL **行列タイプ**] フィールドで重複数または相関強度を表示するかどうかを選択します。

* [!UICONTROL **重複数**]：選択したコンテナ内で、各列ディメンション項目を持つ各行ディメンション項目に対して、どの程度の重複が存在するかを示します。 各セルには、行ディメンション項目と列ディメンション項目の両方を持つ人物、セッション、またはイベント（コンテナによって異なります）に対して選択した指標の値が表示されます。 個人またはセッションコンテナでは、他のディメンション項目を含むイベントを含め、これらの人物またはセッションからのすべてのイベントが含まれます。 重複としてカウントするユーザー、セッション、またはイベントを変更するには、[!UICONTROL **コンテナ**]&#x200B;設定を変更します。 詳しくは、[行列ビジュアライゼーションの作成](#build-a-matrix-visualization)を参照してください。

* [!UICONTROL **相関強度**]：各行ディメンション項目と各列ディメンション項目が、選択した指標のパネルの日付範囲をどの程度近く移動するかを、-1 ～ +1の線形相関関係で示します。 値+1は、2つのディメンション項目が常に一緒に上昇して落下することを意味し、0は関係がないことを意味し、-1は常に逆方向に移動することを意味します。 相関強度は重ね合わせとは別に計算されるので、重なり合いが少ないディメンション項目でも強い相関関係を持つことができます。<!-- SME CHECK: Confirm that the linear correlation is Pearson. -->

  相関関係は、[!UICONTROL **相関精度**]&#x200B;設定で選択された時間粒度を使用して計算されます。これにより、結果に影響が出る可能性があります。 例えば、日次データは通常、月次データよりも変動するので、同じ2つのディメンション項目では、日次の精度に対する相関関係が弱く、月次の精度に対する相関関係が強くなる場合があります。 デフォルトでは、粒度はパネルの日付範囲に基づいているため、日付範囲を変更すると相関強度も変更されます。 相関関係を異なる精度で表示するには、[!UICONTROL **相関精度**]&#x200B;設定を変更します。 詳しくは、[行列の設定の編集](#edit-the-matrix-settings)を参照してください。

マトリックスのビジュアライゼーションの右上隅にある凡例には、カラースケールが表示されます。重なりカウントの場合は低から高、相関強度の場合は負（–1）から正（+1）です。

設定の例については、[&#x200B; マトリックスの概要](/help/analysis-workspace/visualizations/matrix/matrix.md)の[潜在的なインサイト &#x200B;](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights)を参照してください。

## インサイトの表示

<!-- FOLLOW-UP: Draft based on a prototype screenshot. Add a screenshot of the insight card. -->

行列ビジュアライゼーションの下部にあるinsight カードは、行列データ内の注目すべきパターンを記述します。

<!-- SME CHECK: How are insights generated (AI)? What does the label on the card (such as ABSOLUTE) mean, and what other labels are there? Do the insights differ between the Overlap count and Correlation strength views? Are they updated when you change the settings or the panel date range? Can you hide the card? Are any permissions, entitlements, or AI settings required? -->

インサイトを表示するには：

1. 行列ビジュアライゼーションで、ビジュアライゼーションの下部にあるinsight カードを表示します。

1. Insightカードの矢印を使用して、利用可能なインサイトを確認します。

## 行列の設定の編集

行列ビジュアライゼーションを作成した後、その設定（行列タイプ、寸法、指標、コンテナなど）を変更できます。

行列の設定を編集するには：

1. マトリックス ビジュアライゼーションで、ビジュアライゼーションの上部にある字幕の横にある&#x200B;**編集** アイコン ![編集](/help/assets/icons/Edit.svg)を選択します。 サブタイトルには、指標やディメンションなどの現在の設定が要約されます。

1. [行列ビジュアライゼーションの作成](#build-a-matrix-visualization)で説明されているいずれかの設定を変更します。

1. 「[!UICONTROL **作成**]」を選択します。

<!-- SME CHECK: Confirm that the Edit icon reopens the build settings. Can you change the Matrix type when you edit the settings (the writer assumes yes), or do you need to build a new Matrix visualization? -->

## トレンドデータの表示

[行のビジュアライゼーション &#x200B;](/help/analysis-workspace/visualizations/line.md)で、セルの傾向データを表示できます。 線のビジュアライゼーションは、選択した指標がパネルの日付範囲でどのように変化するかを示します。 表示される行は、行列が[重複数または相関強度](#understand-overlap-count-and-correlation-strength)を示すかどうかに応じて異なります。

トレンドデータを表示するには：

1. 行列ビジュアライゼーションで、トレンドデータを表示するセルを右クリックします。

1. 「[!UICONTROL **トレンド**]」を選択します。

   行列ビジュアライゼーションの上にあるパネルに線ビジュアライゼーションが追加されます。

   * [!UICONTROL **重複数**]：選択した指標が1行に表示され、行ディメンション項目と列ディメンション項目の両方でフィルタリングされます。

   * [!UICONTROL **相関強度**]：選択した指標を2行に表示します。1行は行ディメンション項目、1行は列ディメンション項目を示します。 線を比較して、2つのディメンション項目がどれだけ近い傾向を持っているかを確認します。

   <!-- SME CHECK: Does the overlap count filter use the Matrix container? Is the time granularity the panel default or the Correlation granularity? Can you select multiple cells? Is the option available for diagonal cells? -->

## ベンのビジュアライゼーションで重複を表示する

[&#x200B; ベン ビジュアライゼーション &#x200B;](/help/analysis-workspace/visualizations/venn.md)では、行ディメンション項目とセルの列ディメンション項目の重なりを表示できます。

行列のビジュアライゼーションまたはベンのビジュアライゼーションを使用するタイミングについて詳しくは、[行列の概要](/help/analysis-workspace/visualizations/matrix/matrix.md)の行列、フリーフォームテーブル、ベンまたは散布図のビジュアライゼーション [&#128279;](/help/analysis-workspace/visualizations/matrix/matrix.md#choose-between-matrix-freeform-table-venn-or-scatter-visualizations)を参照してください。

ベンのビジュアライゼーションでオーバーラップを表示するには：

1. 行列ビジュアライゼーションで、重なり合うセルを右クリックします。

1. Select [!UICONTROL **ベン**]&#x200B;に表示します。

   ベンのビジュアライゼーションがパネルに追加されます。 1つの円は行ディメンション項目を表し、もう1つの円は列ディメンション項目を表します。 ベンのビジュアライゼーションでは、マトリックスのビジュアライゼーションと同じ指標を使用します。<!-- SME CHECK: Where is the Venn visualization added? Are segments created for each dimension item, and do they use the Matrix container? Is the option available for diagonal cells and in the Correlation strength view? -->

## 分類の適用

セルのデータを別のディメンションで分類して、セル値に貢献するディメンション項目を確認できます。

分類を適用するには：

1. 行列ビジュアライゼーションで、分類を適用するセルを右クリックします。

1. 「[!UICONTROL **分類**]」を選択します。

1. 分類に使用するディメンションを選択します。

   分類ディメンションの上位ディメンション項目が、新しいフリーフォームテーブルに表示されます。<!-- SME CHECK: Where is the table added? Does the breakdown use the Matrix metric and container? Can you select multiple cells? Is the option available for diagonal cells and in the Correlation strength view? -->

## セグメントの作成

行ディメンション項目とセルの列ディメンション項目に基づくセグメントを作成できます。 セグメントを作成したら、Analysis Workspace の任意の場所で使用できます。

<!-- SME CHECK: Is the segment definition the row dimension item AND the column dimension item? Does it use the Matrix container (Person, Session, or Event)? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Confirm the exact menu label. -->

セグメントを作成するには：

1. 行列ビジュアライゼーションで、セグメントの作成に使用するセルを右クリックします。

1. Select [!UICONTROL **Create segment**].

   セグメントビルダーが開きます。 [!UICONTROL **定義**] セクションでは、選択したセルの行ディメンション項目と列ディメンション項目に基づいてセグメント定義が作成されます。

1. セグメントのタイトルを指定し、その他の変更を行います。 セグメントの作成について詳しくは、[セグメントビルダー](/help/components/segments/seg-builder.md)を参照してください。

1. 「[!UICONTROL **保存**]」を選択してセグメントを保存します。

## オーディエンスの作成

行ディメンション項目とセルの列ディメンション項目に基づいて、セルに含まれるユーザーのオーディエンスを作成できます。

<!-- SME CHECK: Does the audience definition use the row dimension item AND the column dimension item, and the Matrix container? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Does the Journey canvas note about calculated metrics and summary dataset metrics apply here? Confirm the exact menu label. -->

オーディエンスを作成するには：

1. 行列ビジュアライゼーションで、オーディエンスを作成するセルを右クリックします。

1. Select [!UICONTROL **オーディエンスを作成**]。

1. [オーディエンスの作成と公開](/help/components/audiences/publish.md)の説明に従って、引き続きオーディエンスの作成と公開を行います。


