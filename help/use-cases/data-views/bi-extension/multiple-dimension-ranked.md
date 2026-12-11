---
title: 複数のDimensionのランキング
description: Customer Journey Analyticsの様々なBI ツールで、BI拡張機能のユースケースを複数のディメンションでランク付けしました
solution: Customer Journey Analytics
feature: Data Views
role: User
exl-id: 7c8d01ac-47a3-4348-83ef-fea66695fbb2
autotag-review: '2026-05-19T09:42:58.473Z'
TQID: 'https://experienceleague.adobe.com/MiPO6srBKMG9f9ijpOP7hFEHzewxjcEGVBpFZaWIilw'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: b3197353-f189-4932-8378-3f3bc40e6071
    internal-label: Data management
subfeature_v2:
  - id: f24857a4-4b64-4b25-b237-d43026362144
    internal-label: BI extension
  - id: e1471301-a189-438e-8d48-264a8db508a6
    internal-label: Data views
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: ff8dd2ce69882beaf23249929b0a3803dbec3550
workflow-type: tm+mt
source-wordcount: '1549'
ht-degree: 1%
---
# 複数ディメンションのランキング


このユースケースでは、2023年の製品カテゴリ内の製品名の購入収益と購入を示すテーブルを表示します。 さらに、いくつかのビジュアライゼーションを使用して、各製品カテゴリ内の製品カテゴリの分布と製品名の貢献度の両方を示します。

+++ Customer Journey Analytics

使用例の&#x200B;**[!UICONTROL 複数のDimension ランク]** パネルの例：

![Customer Journey Analytics複数のDimension ランク付けパネル &#x200B;](../assets/cja-multiple-dimension-ranked.png)

+++

+++ BI ツール

>[!PREREQUISITES]
>
>接続が成功したことを[検証し、データビューを一覧表示でき、このユースケースを試すBI ツールにデータビュー](connect-and-validate.md)を使用していることを確認します。
>

>[!BEGINTABS]

>[!TAB Power BI デスクトップ ]

1. 日付範囲がすべてのビジュアライゼーションに適用されるようにするには、**[!UICONTROL daterangeday]**&#x200B;を&#x200B;**[!UICONTROL Data]** ペインからドラッグ&amp;ドロップして、このページ **の** フィルターに追加します。
   1. Selectこのページの&#x200B;**[!UICONTROL フィルター]**&#x200B;の&#x200B;**[!UICONTROL daterangedayは（すべて）]**&#x200B;です。
   1. Select **[!UICONTROL 相対日付]**&#x200B;を&#x200B;**[!UICONTROL フィルタータイプ]**&#x200B;として指定します。
   1. 値&#x200B;**&#x200B;**&#x200B;[!UICONTROL &#x200B;が過去&#x200B;]&#x200B;**`1`**&#x200B;[!UICONTROL &#x200B;暦年&#x200B;]&#x200B;**の場合、フィルターを**&#x200B;項目を表示するように定義します。
   1. Select **[!UICONTROL フィルターを適用]**。

1. **[!UICONTROL データ]** ペインで、次の操作を行います。
   1. Select **[!UICONTROL datarangeday]**。
   1. Select **[!UICONTROL product_category]**。
   1. Select **[!UICONTROL product_name]**。
   1. Select **[!UICONTROL 購入額の合計]**
   1. Select **[!UICONTROL 購入額の合計]**

1. 縦棒グラフを表に変更するには、表が選択されていることを確認し、**[!UICONTROL ビジュアライゼーション]** ペインから&#x200B;**[!UICONTROL マトリックス]**&#x200B;を選択します。
   * **[!UICONTROL 列]**&#x200B;から&#x200B;**[!UICONTROL product_name]**&#x200B;をドラッグし、**[!UICONTROL ビジュアライゼーション]** ペインの&#x200B;**[!UICONTROL 行]**&#x200B;に&#x200B;**[!UICONTROL product_categor]**&#x200B;yの下にフィールドをドロップします。

1. テーブル内に表示される製品の数を制限するには、**[!UICONTROL フィルター]** ペインで&#x200B;**[!UICONTROL product_name is （All）]**&#x200B;を選択します。

   1. Select **[!UICONTROL 詳細フィルタリング]**。
   1. Select **[!UICONTROL フィルタータイプ]** **[!UICONTROL 上位N]** **[!UICONTROL 項目を表示]** **[!UICONTROL 上位]** `15` **[!UICONTROL 値]**。
   1. **[!UICONTROL 購入]**&#x200B;を&#x200B;**[!UICONTROL データ]** ペインから&#x200B;**[!UICONTROL データ フィールドをここに追加]**&#x200B;にドラッグします。
   1. Select **[!UICONTROL フィルターを適用]**。

1. 読みやすさを向上させるには、上部メニューから&#x200B;**[!UICONTROL 表示]**&#x200B;を選択し、**[!UICONTROL ページビュー]** > **[!UICONTROL 実際のサイズ]**&#x200B;を選択して、テーブルのビジュアライゼーションのサイズを変更します。

1. テーブル内の各カテゴリを分類するには、製品カテゴリ レベルで&#x200B;**[!UICONTROL +]**&#x200B;を選択します。 Power BI デスクトップは以下のようになります。

   ![Power BI デスクトップ複数ディメンションのランク付けマトリックス テーブル &#x200B;](../assets/uc6-powerbi-data.png)

1. 上部メニューからSelect **[!UICONTROL ホーム]**&#x200B;を選択し、**[!UICONTROL 新規ビジュアル]**&#x200B;を選択します。 レポートに新しいビジュアルが追加されます。

1. **[!UICONTROL データ]** ペインで、次の操作を行います。
   1. Select **[!UICONTROL product_category]**。
   1. Select **[!UICONTROL product_name]**。
   1. Select **[!UICONTROL purchase_revenue]**。

1. ビジュアルを変更するには、棒グラフを選択し、**[!UICONTROL ビジュアライゼーション]** ペインから&#x200B;**[!UICONTROL ツリーマップ]**&#x200B;を選択します。
1. **[!UICONTROL product_category]**&#x200B;が&#x200B;**[!UICONTROL Category]**&#x200B;の下に表示され、**[!UICONTROL product_name]**&#x200B;が&#x200B;**[!UICONTROL ビジュアライゼーション]** ペインの&#x200B;**[!UICONTROL Details]**&#x200B;の下に表示されていることを確認します。

   Power BI デスクトップは以下のようになります。

   ![Power BI デスクトップ複数ディメンション ランク ツリーマップ &#x200B;](../assets/uc6-powerbi-treemap.png)

1. 上部メニューからSelect **[!UICONTROL ホーム]**&#x200B;を選択し、**[!UICONTROL 新規ビジュアル]**&#x200B;を選択します。 レポートに新しいビジュアルが追加されます。

1. **[!UICONTROL データ]** ペインで、次の操作を行います。
   1. Select **[!UICONTROL product_category]**。
   1. Select **[!UICONTROL purchase_revenue]**。
   1. Select **[!UICONTROL 購入]**。

1. **[!UICONTROL ビジュアライゼーション]** ペインで、次の操作を行います。
   1. ビジュアライゼーションを変更するには、**[!UICONTROL 折れ線グラフと積み上げ棒グラフ]**&#x200B;を選択します。
   1. **[!UICONTROL sum_of_purchases]**&#x200B;を&#x200B;**[!UICONTROL 列y軸]**&#x200B;から&#x200B;**[!UICONTROL 行y軸]**&#x200B;にドラッグします。

1. レポートで、個々のビジュアライゼーションを切り替えます。

   Power BI デスクトップは以下のようになります。

   ![Power BI デスクトップ複数ディメンションが最終版にランク付けされました](../assets/uc6-powerbi-final.png)


>[!TAB Tableau Desktop]

1. 下部の「**[!UICONTROL シート 1]**」タブをSelectして、**[!UICONTROL データソース]**&#x200B;から切り替えます。 **[!UICONTROL シート 1]** ビューで：
   1. **[!UICONTROL Data]** ペインの&#x200B;**[!UICONTROL Tables]** リストから&#x200B;**[!UICONTROL Daterange]** エントリをドラッグし、エントリを&#x200B;**[!UICONTROL Filters]** シェルフにドロップします。
   1. **[!UICONTROL フィルターフィールド \[Daterange\]]** ダイアログで、**[!UICONTROL 日付の範囲]**&#x200B;を選択し、**[!UICONTROL 次>]**&#x200B;を選択します。
   1. **[!UICONTROL フィルター\[Daterange\]]** ダイアログで、**[!UICONTROL 相対日付]**&#x200B;を選択し、**[!UICONTROL 年]**&#x200B;を選択し、**[!UICONTROL 前年]**&#x200B;を指定します。 Select **[!UICONTROL 適用]**&#x200B;および&#x200B;**[!UICONTROL OK]**。

      Tableau デスクトップは以下のようになります。

      ![Tableau Desktop Multiple Dimension Ranked Filter](../assets/uc6-tableau-filter.png)

   1. **[!UICONTROL 製品カテゴリ]**&#x200B;をドラッグし、**[!UICONTROL 列]**&#x200B;の横にドロップします。
   1. **[!UICONTROL 購入収益]**&#x200B;をドラッグし、**[!UICONTROL 行]**&#x200B;の横にドロップします。 値が&#x200B;**[!UICONTROL SUM （購入収益）]**&#x200B;に変更されます。
   1. 購入をドラッグして、**[!UICONTROL 行]**&#x200B;の横にドロップします。 値が&#x200B;**[!UICONTROL SUM （Purchases）]**&#x200B;に変更されます。
   1. Select **[!UICONTROL SUM （Purchases）]**&#x200B;で、ドロップダウンメニューから「**[!UICONTROL デュアル軸]**」を選択します。
   1. **[!UICONTROL マーク]**&#x200B;のSelect **[!UICONTROL SUM （Purchases）]**&#x200B;で、ドロップダウンメニューから&#x200B;**[!UICONTROL 行]**&#x200B;を選択します。
   1. **[!UICONTROL マーク]**&#x200B;のSelect **[!UICONTROL SUM （Purchase Revenue）]**&#x200B;を選択し、ドロップダウンメニューから&#x200B;**[!UICONTROL Bar]**&#x200B;を選択します。
   1. **[!UICONTROL フィット]** メニューのSelect **[!UICONTROL 全体像]**。
   1. グラフの「**[!UICONTROL 購入収益]**」タイトルをSelectし、購入収益が昇順になっていることを確認します。

      Tableau デスクトップは以下のようになります。

      ![Tableau Desktop複数ディメンション ランク カテゴリ &#x200B;](../assets/uc6-tableau-category.png)

1. 現在の&#x200B;**[!UICONTROL シート 1]** シートの名前を`Category`に変更します。
1. Select **[!UICONTROL 新しいワークシート]**&#x200B;を作成し、名前を`Data`に変更します。

   1. **[!UICONTROL Data]** ペインの&#x200B;**[!UICONTROL Tables]** リストから&#x200B;**[!UICONTROL Daterange]** エントリをドラッグし、エントリを&#x200B;**[!UICONTROL Filters]** シェルフにドロップします。
   1. **[!UICONTROL フィルターフィールド \[Daterange\]]** ダイアログで、**[!UICONTROL 日付の範囲]**&#x200B;を選択し、**[!UICONTROL 次>]**&#x200B;を選択します。
   1. **[!UICONTROL フィルター\[Daterange\]]** ダイアログで、**[!UICONTROL 相対日付]**&#x200B;を選択し、**[!UICONTROL 年]**&#x200B;を選択し、**[!UICONTROL 前年]**&#x200B;を指定します。 Select **[!UICONTROL 適用]**&#x200B;および&#x200B;**[!UICONTROL OK]**。
   1. **[!UICONTROL 購入収益]**&#x200B;を&#x200B;**[!UICONTROL データ]** ペインから&#x200B;**[!UICONTROL 列]**&#x200B;にドラッグします。 値が&#x200B;**[!UICONTROL SUM （購入収益）]**&#x200B;に変更されます。
   1. **[!UICONTROL 購入]**&#x200B;を&#x200B;**[!UICONTROL データ]** ペインから&#x200B;**[!UICONTROL 列]**&#x200B;へ、**[!UICONTROL 購入収益]**&#x200B;の横にドラッグします。 値が&#x200B;**[!UICONTROL SUM （Purchases）]**&#x200B;に変更されます。
   1. **[!UICONTROL 製品カテゴリ]**&#x200B;を&#x200B;**[!UICONTROL データ]** ペインから&#x200B;**[!UICONTROL 行]**&#x200B;にドラッグします。
   1. **[!UICONTROL 製品名]**&#x200B;を&#x200B;**[!UICONTROL データ]** ペインから&#x200B;**[!UICONTROL 行]**、次に&#x200B;**[!UICONTROL 製品カテゴリ]**&#x200B;にドラッグします。
   1. 2つの横棒を表に変更するには、**[!UICONTROL 自分を表示]**&#x200B;から&#x200B;**[!UICONTROL テキストテーブル]**&#x200B;を選択します。
   1. 製品数を制限するには、**[!UICONTROL 測定値]**&#x200B;で「**[!UICONTROL 購入]**」を選択します。 ドロップダウンメニューから、**[!UICONTROL フィルター]**&#x200B;を選択します。
   1. **[!UICONTROL フィルター\[購入\]]** ダイアログで、**[!UICONTROL 少なくとも]**&#x200B;を選択し、`7000`と入力します。 Select **[!UICONTROL 適用]**&#x200B;および&#x200B;**[!UICONTROL OK]**。
   1. **[!UICONTROL the]** Fit ドロップダウンメニューのSelect **[!UICONTROL Fit Width]**。

      Tableau デスクトップは以下のようになります。

      ![Tableau Desktop Multiple Dimension Ranked Data](../assets/uc6-tableau-data.png)

1. Select **[!UICONTROL 新しいワークシート]**&#x200B;を作成して、新しいシートの名前を&#x200B;**[!UICONTROL ツリーマップ]**&#x200B;に変更します。
   1. **[!UICONTROL Data]** ペインの&#x200B;**[!UICONTROL Tables]** リストから&#x200B;**[!UICONTROL Daterange]** エントリをドラッグし、エントリを&#x200B;**[!UICONTROL Filters]** シェルフにドロップします。
   1. **[!UICONTROL フィルターフィールド \[Daterange\]]** ダイアログで、**[!UICONTROL 日付の範囲]**&#x200B;を選択し、**[!UICONTROL 次>]**&#x200B;を選択します。
   1. **[!UICONTROL フィルター\[Daterange\]]** ダイアログで、**[!UICONTROL 相対日付]**&#x200B;を選択し、**[!UICONTROL 年]**&#x200B;を選択し、**[!UICONTROL 前年]**&#x200B;を指定します。 Select **[!UICONTROL 適用]**&#x200B;および&#x200B;**[!UICONTROL OK]**。
   1. **[!UICONTROL 購入収益]**&#x200B;を&#x200B;**[!UICONTROL データ]** ペインから&#x200B;**[!UICONTROL 行]**&#x200B;にドラッグします。 値が&#x200B;**[!UICONTROL SUM （購入収益）]**&#x200B;に変更されます。
   1. **[!UICONTROL 購入]**&#x200B;を&#x200B;**[!UICONTROL データ]** ペインから&#x200B;**[!UICONTROL 行]**&#x200B;へ、**[!UICONTROL 購入収益]**&#x200B;の横にドラッグします。 値が&#x200B;**[!UICONTROL SUM （Purchases）]**&#x200B;に変更されます。
   1. **[!UICONTROL 製品カテゴリ]**&#x200B;を&#x200B;**[!UICONTROL データ]** ペインから&#x200B;**[!UICONTROL 列]**&#x200B;にドラッグします。
   1. **[!UICONTROL 製品名]**&#x200B;を&#x200B;**[!UICONTROL データ]** ペインから&#x200B;**[!UICONTROL 列]**&#x200B;にドラッグします。
   1. 2つの縦棒グラフをツリーマップに変更するには、**[!UICONTROL 自分を表示]**&#x200B;から&#x200B;**[!UICONTROL ツリーマップ]**&#x200B;を選択します。
   1. 製品数を制限するには、**[!UICONTROL 測定値]**&#x200B;で「**[!UICONTROL 購入]**」を選択します。 ドロップダウンメニューから、**[!UICONTROL フィルター]**&#x200B;を選択します。
   1. **[!UICONTROL フィルター\[購入\]]** ダイアログで、**[!UICONTROL 少なくとも]**&#x200B;を選択し、`7000`と入力します。 Select **[!UICONTROL 適用]**&#x200B;および&#x200B;**[!UICONTROL OK]**。
   1. **[!UICONTROL フィット]** ドロップダウンメニューからSelect **[!UICONTROL フィット幅]**。

      Tableau デスクトップは以下のようになります。

      ![Tableau Desktop Multiple Dimension Ranked Data](../assets/uc6-tableau-treemap.png)

1. Select **[!UICONTROL 新しいダッシュボード]** タブボタン（下部）を使用して、新しい&#x200B;**[!UICONTROL ダッシュボード 1]** ビューを作成します。 **[!UICONTROL ダッシュボード 1]** ビューで、次の操作を行います。
   1. **[!UICONTROL カテゴリー]** シートを&#x200B;**[!UICONTROL シート]** シェルフから&#x200B;**[!UICONTROL ダッシュボード 1]** ビューにドラッグ&amp;ドロップします。このビューには、*シートをここにドロップ*&#x200B;します。
   1. **[!UICONTROL ダッシュボード 1]** ビューの&#x200B;**[!UICONTROL カテゴリー]** シートの下にある&#x200B;**[!UICONTROL シート]**&#x200B;棚から&#x200B;**[!UICONTROL ツリーマップ]** シートをドラッグ&amp;ドロップします。
   1. **[!UICONTROL ダッシュボード 1]** ビューの&#x200B;**[!UICONTROL ツリーマップ]** シートの下にある&#x200B;**[!UICONTROL シート]** シェルフから&#x200B;**[!UICONTROL データ]** シートをドラッグ&amp;ドロップします。
   1. ビュー内の各シートのサイズを変更します。

   **[!UICONTROL ダッシュボード 1]** ビューは次のようになります。

   ![Tableau Desktop Dashboard 1](../assets/uc6-tableau-final.png)


>[!TAB Looker]

1. Lookerの&#x200B;**[!UICONTROL Explore]** インターフェイスで、クリーンな設定が行われていることを確認します。 そうでない場合は、![設定](/help/assets/icons/Setting.svg) **[!UICONTROL フィールドとフィルターの削除]**&#x200B;を選択します。
1. **[!UICONTROL フィルター]**&#x200B;の下のSelect **[!UICONTROL +フィルター]**。
1. **[!UICONTROL フィルターを追加]** ダイアログ：
   1. Select **[!UICONTROL ‣ Cc データビュー]**
   1. フィールドのリストから、**[!UICONTROL &rbrace;‣ Daterange Date]**、次に&#x200B;**[!UICONTROL Daterange Date]**&#x200B;を選択します。
      ![Looker フィルター](../assets/uc2-looker-filter.png)
1. **[!UICONTROL Cc データビューの日付変更日]** フィルターを&#x200B;**[!UICONTROL が範囲]** **[!UICONTROL 2023/01/01]** **[!UICONTROL から（前）]** **[!UICONTROL 2024/01/01]**&#x200B;に指定します。
1. 左側のパネルの&#x200B;**[!UICONTROL ‣ Cc データビュー]** セクションから：
   1. Select **[!UICONTROL 製品カテゴリ]**。
   1. Select **[!UICONTROL 製品名]**。
1. 左側のパネルの&#x200B;**[!UICONTROL ‣カスタムフィールド]** セクションから：
   1. **[!UICONTROL + Add]** ドロップダウンメニューのSelect **[!UICONTROL Custom Measure]**。
   1. **[!UICONTROL カスタムメジャーを作成]** ダイアログで、次の操作を行います。
      1. Select **[!UICONTROL 売上]**&#x200B;を&#x200B;**[!UICONTROL フィールドから測定]** ドロップダウンメニューから購入します。
      1. **[!UICONTROL Measure type]** ドロップダウンメニューのSelect **[!UICONTROL Sum]**。
      1. **[!UICONTROL 名前]**&#x200B;のカスタムフィールド名を入力してください。 例：`Sum of Purchase Revenue`。
      1. 「**[!UICONTROL フィールドの詳細]**」タブにSelectを追加します。
      1. **[!UICONTROL 形式]** ドロップダウンメニューからSelect **[!UICONTROL 小数点]**&#x200B;を選択し、`0`が&#x200B;**[!UICONTROL 小数点]**&#x200B;に入力されていることを確認します。
         ![Looker カスタム指標フィールド &#x200B;](../assets/uc5-looker-customfield.png)
      1. 「**[!UICONTROL 保存]**」を選択します。
   1. Select **[!UICONTROL カスタム測定]**&#x200B;は、**[!UICONTROL + Add]** ドロップダウンメニューから再度実行されます。 **[!UICONTROL カスタム]**&#x200B;測定を作成ダイアログで、次の操作を行います。
      1. **[!UICONTROL フィールドから]**&#x200B;のドロップダウンメニューに&#x200B;**[!UICONTROL 購入]**&#x200B;をSelectします。
      1. **[!UICONTROL Measure type]** ドロップダウンメニューのSelect **[!UICONTROL Sum]**。
      1. **[!UICONTROL 名前]**&#x200B;のカスタムフィールド名を入力してください。 例：`Sum of Purchases`。
      1. 「**[!UICONTROL フィールドの詳細]**」タブにSelectを追加します。
      1. **[!UICONTROL 形式]** ドロップダウンメニューからSelect **[!UICONTROL 小数点]**&#x200B;を選択し、`0`が&#x200B;**[!UICONTROL 小数点]**&#x200B;に入力されていることを確認します。
      1. 「**[!UICONTROL 保存]**」を選択します。
   1. 両方のフィールドがデータビューに自動的に追加されます。
1. **[!UICONTROL フィルター]** セクションで、**[!UICONTROL + フィルター]**&#x200B;を選択します。 **[!UICONTROL フィルターを追加]** ダイアログで。 Select **[!UICONTROL ‣カスタムフィールド]**、次に&#x200B;**[!UICONTROL 購入収益]**。
1. Select **[!UICONTROL は>]**&#x200B;で、`800000`と入力して結果を制限します。
1. Select **[!UICONTROL 実行]**。
1. Select **[!UICONTROL ‣ ビジュアライゼーション]**&#x200B;を使用して、行のビジュアライゼーションを表示します。
1. ビジュアライゼーションを更新するには、**[!UICONTROL ビジュアライゼーション]**&#x200B;のSelect **[!UICONTROL Edit]**&#x200B;を使用します。 ポップアップダイアログで以下を行います。
   1. 「**[!UICONTROL プロット]**」タブをSelectします。
   1. 下にスクロールして、**[!UICONTROL チャート設定の編集]**&#x200B;を選択します。
   1. 以下のスクリーンショットのように、**[!UICONTROL グラフ設定（上書き）]**&#x200B;のJSONを変更し、**[!UICONTROL プレビュー]**&#x200B;を選択します。

      ![Looker視覚化設定](../assets/uc6-looker-visualization.png)

   1. 「**[!UICONTROL 適用]**」を選択します。
   1. ポップアップダイアログを非表示にするには、**[!UICONTROL Edit]**&#x200B;の横にあるSelect ![CrossSize75](/help/assets/icons/CrossSize75.svg)

次のようなビジュアライゼーションと表が表示されます。

![Looker結果の日次トレンド &#x200B;](../assets/uc6-looker-result.png)


>[!TAB Jupyter Notebook]

1. 新しいセルに次のステートメントを入力します。

   ```
   import seaborn as sns
   import matplotlib.pyplot as plt
   data = %sql SELECT product_category AS `Product Category`, product_name AS `Product Name`, SUM(purchase_revenue) AS `Purchase Revenue`, SUM(purchases) AS `Purchases` \
               FROM cc_data_view \
               WHERE daterange BETWEEN '2023-01-01' AND '2024-01-01' \
               GROUP BY 1, 2 \
               ORDER BY `Purchase Revenue` DESC \
               LIMIT 10;
   df = data.DataFrame()
   df = df.groupby(['Product Category', 'Product Name'], as_index=False).sum()
   plt.figure(figsize=(8, 8))
   sns.scatterplot(x='Product Category', y='Product Name', size='Purchase Revenue', sizes=(10, 200), hue='Purchases', palette='husl', data=df)
   plt.show()
   display(data)
   ```

1. セルを実行します。 以下のスクリーンショットのような出力が表示されます。

   ![Jupyter Notebookの結果](../assets/uc6-jupyter-results.png)


>[!TAB RStudio]

1. 新しいチャンクに次のコードブロックを入力します。

   ```R
   ## Multiple dimensions ranked
   df <- dv %>%
      filter(daterange >= "2023-01-01" & daterange < "2024-01-01") %>%
      group_by(product_category, product_name) %>%
      summarise(purchase_revenue = sum(purchase_revenue), purchases = sum(purchases), .groups = "keep") %>%
      arrange(desc(purchase_revenue), .by_group = FALSE)
   print(df)
   ```

1. チャンクを実行します。 以下のスクリーンショットのような出力が表示されます。

   ![RStudio結果](../assets/uc6-rstudio-results.png)


>[!ENDTABS]

+++
