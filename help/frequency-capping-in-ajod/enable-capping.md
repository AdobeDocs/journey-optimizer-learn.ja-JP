---
title: AJO キャンペーンでフリークエンシーキャップを有効にする
description: Adobe Journey Optimizer のフリークエンシーキャップは、個々のオファーレベルで適用され、オファーインプレッションとクリックイベントの両方を取得する必要があります。そのためには、Adobe Web SDK を使用して decisioning.propositionDisplay および decisioning.propositionInteract イベントをトラッキングし、Adobe Experience Platform で更新された XDM エクスペリエンスイベントスキーマにマッピングする必要があります。
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2026-01-21T00:00:00.000Z
jira: KT-18526
exl-id: 34027499-0037-4ea1-813b-51be15eafe24
product_v2:
  - id: cb954087-f4fc-4456-afb9-e939cabcdc79
    internal-label: Journey Optimizer
feature_v2:
  - id: a984631b-2bae-4860-9b15-69c41a799dcb
    internal-label: APIs and SDKs
subfeature_v2:
  - id: a7a194a0-75e2-4913-8a83-14714fbf68e6
    internal-label: Decisioning API
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: d4f3ee0d644b4f962763e6807f014efe132a9a05
workflow-type: ht
source-wordcount: '230'
ht-degree: 100%
---
# AJO キャンペーンでフリークエンシーキャップを有効にする

オファーにフリークエンシーキャップを適用するには、次の手順を実行します。

## イベントスキーマの更新

* 次のようにフィールドグループを追加して、既存のイベントスキーマを更新します。
* ![イベントスキーマ](assets/schema.png)

## オファーのフリークエンシーキャップの更新


* ![オファー](assets/offer-capping.png)

## オファーにトラッキングトークンを追加

フォールバックオファーを追加して、キャンペーンで使用する決定ポリシーを編集します
![フォールバック](assets/fallback.png)

trackingToken と ItemID は、左側のナビゲーションにある決定ポリシーアイコンをクリックし、決定ツリーをドリルダウンして itemID と trackingToken を選択することで追加できます。

以下に示すように、オファーを含む div にアイテム ID とトラッキングトークンを追加します
![id-and-tracking-token](assets/id-and-tracking-token.png)

これにより、レンダリングされた各オファーに、正確なインプレッションおよびクリックイベントのトラッキングに不可欠な data-tracking-token が確実に含まれるようになります。


変更したキャンペーンをアクティブ化します。


## インプレッションおよびトラッキングイベントの送信

既存の JavaScript コードを変更して、Adobe Web SDK を使用してオファーのインプレッションおよびインタラクションイベントをキャプチャし、Adobe Experience Platform に送信します。[ここで提供されているサンプルコード](capture-impression-click-events.md)を参照してください。
