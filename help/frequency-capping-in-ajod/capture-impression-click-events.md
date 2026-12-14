---
title: インプレッションとインタラクションイベントをキャプチャする
description: インプレッションおよびインタラクションイベントをキャプチャし、Journey Optimizer 内でレポート用にデータを準備します。
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
recommendations: noDisplay, noCatalog
last-substantial-update: 2025-07-18T00:00:00.000Z
jira: KT-18526
exl-id: 7e6014b5-c5a6-467b-8e31-58c5d966464c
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
source-wordcount: '472'
ht-degree: 100%
---
# インプレッションとインタラクションイベントをキャプチャする

AJO の決定によるオファーのインプレッションとクリックに関するレポートを有効にするには、次のコンポーネントを設定する必要があります。
>[!NOTE]
>
> これらの前提条件は、[前回のチュートリアル](https://experienceleague.adobe.com/ja/docs/journey-optimizer-learn/personalizing-offers-with-real-time-weather-data/create-schema-and-dataset)の「スキーマとデータセットの作成」セクションで既に完了しています。

## &#x200B;1. Adobe Experience Platform（AEP）のデータセット

- **XDM ExperienceEvent** スキーマに基づくデータセット。

スキーマには、ページ URL、リファラーなどを取得する `Web Details` フィールドグループが含まれている必要があります。

## &#x200B;2. データストリームの設定

- Adobe Experience Platform で&#x200B;**データストリーム**&#x200B;を作成する必要があります。
- すべての Web SDK イベントが適切な宛先に正しく取り込まれるようにするには、このデータストリームを上記で設定したデータセットにリンクする必要があります。

## &#x200B;3. Adobe Experience Platform タグのプロパティ

- 前の手順で作成したデータストリームを使用するように設定された AEP Web SDK 拡張機能。
- Experience Cloud ID サービスを設定しました
- ECID というデータ要素がプロパティに追加されます
- オファーがレンダリングされるサイトに実装されます。


オファーのパフォーマンスに関するレポートを有効にするには、最初の手順として、オファーが表示された時点（インプレッション）とクリックされた時点（インタラクション）をキャプチャします。これらのイベントは、Adobe Experience Platform 内でエンゲージメントを測定し、クリックスルー率を計算し、オファーの効果を分析するための基盤となります。

alloy(&quot;sendEvent&quot;) 関数は、Adobe Journey Optimizer（AJO）から返されるオファーに対するユーザーインタラクションを記録するために使用されます。

sendEvent ペイロードは、イベントタイプ（インプレッションの場合は decisioning.propositionDisplay、クリックの場合は decisioning.propositionInteract）、一意のイベント ID、タイムスタンプ、ユーザー ID（identityMap）を含めることで、オファーのインタラクションをキャプチャします。また、正確なアトリビューションを確保するためのトラッキングトークンと共に、表示またはクリックされたオファー（提案）のリストも含まれます。この構造により、Adobe Journey Optimizer でのパーソナライズされたオファーのパフォーマンスのレポートと最適化が可能になります。

2 種類のインタラクションイベントがキャプチャされます。

## インプレッションイベント

インプレッションは、オファーがページ上でレンダリングされ、ユーザーに表示されるときに発生します。イベントは decisioning.propositionDisplay イベントタイプを使用してトラッキングされます。


```javascript
 alloy("sendEvent", {
            xdm: {
              _id: generateUUID(),
              timestamp: new Date().toISOString(),
              eventType: "decisioning.propositionDisplay",
              identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "authenticated",
                      primary: true
                    }]
                  },
              _experience: {
                decisioning: {
                  propositionEventType: {
                    display: 1
                  },
                    propositionAction: {
                            id: offerId,
                            tokens: [trackingToken]
                  },
                  
                   propositions: window.latestPropositions
                  
                }
              }
            }
          });
        }
```

## オファーインタラクション

ユーザーがレンダリングされたオファー内のコールトゥアクション（CTA）をクリックすると、インタラクションが記録されます。decisioning.propositionInteract イベントタイプを使用してイベントをトラッキングします。

```javascript
alloy("sendEvent", {
                xdm: {
                  _id: generateUUID(),
                  timestamp: new Date().toISOString(),
                  eventType: "decisioning.propositionInteract",
                  identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "ambiguous",
                      primary: true
                    }]
                  },
                  _experience: {
                    decisioning: {
                      propositionEventType: {
                        interact: 1
                      },
                      propositionAction: {
                        id: offerId,
                        tokens: [trackingToken]
                      },
                       propositions: window.latestPropositions
                    }
                  }
                }
              })
```

クリックおよびインプレッションイベントに提案を含めることは、Adobe Journey Optimizer での正確なオファーレポートに不可欠です。これらの提案は、ユーザーに提示されたオファーそのものを表しており、これによりアドビは、ユーザーインタラクション（例えば、インプレッションやクリック）をシステムによる特定の決定に関連付けることができます。

提案内の各オファーには、アドビで生成される一意の ID であるトラッキングトークンが含まれます。 このトークンは、対応するクリックイベントまたはインプレッションイベントで、受信したとおりに（変更せずに）渡す必要があります。 一致するトラッキングトークンにより、アドビではユーザーアクションを正しいオファーの決定に正確に関連付けることができ、ダウンストリームレポートと AI ベースの最適化が可能になります。
