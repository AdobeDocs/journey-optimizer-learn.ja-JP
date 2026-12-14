---
title: AJO の決定機能を通じて配信される Adobe Journey Optimizer（AJO）オファーのフリークエンシーキャップの実装
description: このチュートリアルでは、AJO Decisioning を使用して配信されるオファーのフリークエンシーキャップを有効にすることで、既存の Adobe Journey Optimizer（AJO）の実装を拡張します。フリークエンシーキャップで使用されるインプレッションおよびインタラクションイベントをキャプチャする方法の概要を説明します。
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2026-01-21T00:00:00.000Z
jira: KT-18526
exl-id: ae74485f-9ea1-428d-9c07-5db0c5cf93fb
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
source-wordcount: '214'
ht-degree: 100%
---
# AJO の決定機能を通じて配信される Adobe Journey Optimizer（AJO）オファーのフリークエンシーキャップの実装

このチュートリアルでは、Adobe Journey Optimizer のオファーにフリークエンシーキャップを適用して、時間の経過とともにユーザーに同じオファーが表示される頻度を制御する方法を説明します。

このチュートリアルでは、[気象条件に基づくオファーのパーソナライズに関するチュートリアル](https://experienceleague.adobe.com/ja/docs/journey-optimizer-learn/personalizing-offers-with-real-time-weather-data/introduction)に従って、AJO キャンペーンを既に設定していることを前提としています。

Adobe Web SDK を通じて decisioning.propositionDisplay および decisioning.propositionInteract イベントを取得し、Adobe Experience Platform（AEP）の XDM スキーマにマッピングすることで、Adobe Journey Optimizer ではオファーのインプレッションとインタラクションを正確にトラッキングでき、フリークエンシーキャップを有効にしてユーザーにオファーを表示する頻度を制限できます。

## このチュートリアルの前提条件

続行する前に、web サーフェスにオファーをアクティブに配信している決定を使用した、有効な Adobe Journey Optimizer キャンペーンがあることを確認してください。

このチュートリアルでは、オファー配信が既に機能していることを前提としており、フリークエンシーキャップの動作の設定と検証のみに焦点を当てています。




