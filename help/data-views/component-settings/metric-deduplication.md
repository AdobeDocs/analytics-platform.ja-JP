---
title: 指標の重複の除外コンポーネントの設定
description: レポート内の指標の最初の出現のみをカウントします。
exl-id: ced0c637-5cbe-47a4-897a-eb79961986a3
solution: Customer Journey Analytics
feature: Data Views
role: Admin
autotag-review: '2026-05-19T09:10:57.728Z'
TQID: 'https://experienceleague.adobe.com/bCgBjD9r0cQ3O73fEip-EQHItMHQSX-2AECydDxR9Ms'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b3197353-f189-4932-8378-3f3bc40e6071
    internal-label: Data management
subfeature_v2:
  - id: e1471301-a189-438e-8d48-264a8db508a6
    internal-label: Data views
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 930ce593b744f0afc0e97dda1acf48e009e9e30a
workflow-type: tm+mt
source-wordcount: '303'
ht-degree: 73%
---
# 指標の重複の除外コンポーネントの設定 {#metric-deduplication-component-settings}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="dataview_component_metric_deduplication"
>title="指標の重複の除外"
>abstract="繰り返し発生しない値のみをカウントする指標を設定します。"

<!-- markdownlint-enable MD034 -->


指標の重複の除外を使用すると、指標が同じ値を繰り返しカウントしないように設定できます。

![指標の重複の除外](../assets/metric-deduplication.png)

| 設定 | 説明 |
| --- | --- |
| [!UICONTROL 指標の重複の除外] | 指標の重複の除外を有効にするチェックボックスです。 デフォルトでは無効です。 |
| [!UICONTROL 重複の除外範囲] | 一意のチェックの実行間隔を指定します。<br/>**[!UICONTROL &#x200B; グローバルアカウント &#x200B;]**：レポートウィンドウ内の最初の指標のみがカウントされます。<br/>**[!UICONTROL &#x200B; アカウント]**：レポートウィンドウ内の最初の指標のみがカウントされます。<br/>**[!UICONTROL 商談&#x200B;]**：レポートウィンドウ内の最初の指標のみがカウントされます。<br/>**[!UICONTROL 購買グループ]**: レポートウィンドウの最初の指標のみがカウントされます。<br/>**[!UICONTROL 人物&#x200B;]**: レポートウィンドウの最初の指標のみがカウントされます。<br>**[!UICONTROL &#x200B; セッション]**: セッションの最初の指標のみがカウントされます。<br> |
| [!UICONTROL 重複の除外 ID] | 指標自体に重複の除外を適用する代わりに、ディメンションに基づいて指標の重複の除外を適用できます。 購入 ID などのディメンションで重複の除外を適用する際に役立ちます。 |
| [!UICONTROL 保持する値] | <ul><li>**最初のインスタンスを保持**：これは、指標の初期インスタンスが有効な状況で使用します。 最もよくある状況は、おそらく購入確認でしょう。 誤ってページをリロードして、購入確認の別のインスタンスが発生した場合でも、最初のイベントが有効なイベントです。</li><li>**最後のインスタンスを保持**：これは、最後のインスタンスを収集する方が理にかなっている状況で使用します。 例：オンラインプロファイルを更新する状況です。 セッションごとに、これらの更新のいずれか 1 つだけをカウントします。 ただし、セッション中にプロファイルが複数回更新される可能性があります。 最初のインスタンスを保持する場合は、イベントに関連付けられないアクティビティが存在する可能性があります。 このような場合は、最後のインスタンスを保持する方が理にかなっています。</li></ul> |

{style="table-layout:auto"}

