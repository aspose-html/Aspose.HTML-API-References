---
title: "MutationObserver クラス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.dom.mutations.MutationObserver クラス。オブジェクトはツリーの変異を観測するために使用できます"
type: docs

url: /ja/java/com.aspose.html.dom.mutations/mutationobserver/
---
## MutationObserver class

オブジェクトはツリーの変異を観測するために使用できます [`.`](../../com.aspose.html.dom/node/)

```java
public class MutationObserver : DOMObject
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [MutationObserver](mutationobserver/)(MutationCallback) | MutationObserver オブジェクトを構築し、その [`MutationCallback`](../mutationcallback/) をコールバックに設定します。コールバックは、最初の引数として MutationRecord オブジェクトのリスト、二番目の引数として構築された MutationObserver オブジェクトが渡されて呼び出されます。これは、!:Observe(Node, IMutationObserverInit) メソッドで登録されたノードが変異した後に呼び出されます。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [disconnect](../../com.aspose.html.dom.mutations/mutationobserver/disconnect/)() | オブザーバが変異の観測を停止します。observe() メソッドが再度使用されるまで、オブザーバのコールバックは呼び出されません。 |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | このメソッドは ECMAScript オブジェクトを取得するために使用されます。 |
| [observe](../../com.aspose.html.dom.mutations/mutationobserver/observe/#observe)(Node) | ユーザーエージェントに対し、指定された対象（ノード）を観測し、options（オブジェクト）で指定された基準に基づいて変異を報告するよう指示します。options 引数はオブジェクトのメンバーを通じて変異観測オプションを設定できるようにします。 |
| [observe](../../com.aspose.html.dom.mutations/mutationobserver/observe/#observe_1)(Node, MutationObserverInit) | ユーザーエージェントに対し、指定された対象（ノード）を観測し、options（オブジェクト）で指定された基準に基づいて変異を報告するよう指示します。options 引数はオブジェクトのメンバーを通じて変異観測オプションを設定できるようにします。 |
| [takeRecords](../../com.aspose.html.dom.mutations/mutationobserver/takerecords/)() | このメソッドはレコードキューのコピーを返し、レコードキューを空にします。 |

### 関連項目

* class [DOMObject](../../com.aspose.html.dom/domobject/)
* package [com.aspose.html.dom.mutations](../../com.aspose.html.dom.mutations/)
* package [Aspose.HTML](../../)
