---
title: データフィードでのセグメント化
description: Customer Journey Analytics データフィードにセグメントを適用する方法と、日付範囲と30日間の処理ウィンドウがセグメントの選定にどのように影響するかを説明します。
keywords: クリックストリーム；データフィード；データフィード；セグメンテーション；セグメント；日付範囲
feature: Components
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 3ac48685b2139425c9954b4edc4b911296ee7cb9
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---

# データフィードでのセグメント化

{{release-limited-testing}}

Customer Journey Analyticsのデータフィードでセグメンテーションをサポートし、各フィード配信に含まれる行をフィルタリングできます。 セグメントは、データビューレベル、フィードレベル、またはその両方で適用できます。

## セグメントが適用される場所

データフィードには、次の2つの場所でセグメントを適用できます。

- **データビュー**：そのデータビューを使用するすべてのフィードに適用される、データビューで設定されたセグメント。
- **データフィード**：任意のデータビューセグメントに加えて、個々のフィードに直接適用されたセグメント。

両方が設定されている場合、Customer Journey Analyticsはそれらを組み合わせます。両方のセグメントを満たす行のみがフィード出力に含まれます。

## 日付範囲を含むセグメント

データフィードに日付範囲を含むセグメントを使用できます。 ただし、各デリバリーには、フィードの頻度ウィンドウ（1時間または1日）にイベントが常に含まれます。 セグメントに日付範囲が含まれている場合、ウィンドウ自体を移動または拡張することなく、周波数ウィンドウ内の行をフィルタリングします。

これは、日付範囲を含むセグメントを適用すると、アクティブなレポートウィンドウがセグメントの日付範囲に合わせて変更されるAnalysis Workspaceとは異なります。

## セグメントの選定と処理ウィンドウ

個人またはセッションコンテナを使用するセグメントの場合、選定は、頻度ウィンドウだけでなく、処理ウィンドウ内のイベントによって決まります。 処理ウィンドウは、周波数ウィンドウまでの30日間のローリング期間です。 それは変えられません。 処理ウィンドウより前のイベントは考慮されません。

コンテナ設定によってスコープが決まります。

- **イベントコンテナ**：頻度ウィンドウ内のセグメント条件に一致するイベントのみが含まれます。
- **セッションコンテナ**：頻度ウィンドウ内の適格セッション内のすべてのイベントが含まれ、セッションの選定は処理ウィンドウで評価されます。
- **人物コンテナ**：処理ウィンドウ中に適格な人物に対して、頻度ウィンドウ内のすべてのイベントが含まれます。

処理ウィンドウとその影響セグメントの選定について詳しくは、[処理ウィンドウの理解](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window)を参照してください。

