---
title: "IEventTarget.DispatchEvent"
second_title: "Aspose.HTML for Java API リファレンス"
description: "IEventTarget メソッド。指定された EventTarget に対してイベントを同期的にディスパッチし、影響を受けた EventListener を適切な順序で呼び出します。キャプチャフェーズおよびオプションのバブリングフェーズを含む通常のイベント処理規則は、dispatchEvent を使用して手動でディスパッチされたイベントにも適用されます。"
type: docs

url: /ja/java/com.aspose.html.dom.events/ieventtarget/dispatchevent/
---
## IEventTarget.DispatchEvent method

指定された EventTarget に対してイベントをディスパッチし（同期的に）、影響を受ける EventListener を適切な順序で呼び出します。通常のイベント処理規則（キャプチャフェーズやオプションのバブリングフェーズを含む）も、dispatchEvent() で手動でディスパッチされたイベントに適用されます。

```java
public bool DispatchEvent(Event @event)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| イベント | イベント | イベントの処理に使用されるイベントタイプ、動作、およびコンテキスト情報を指定します。 |

### 戻り値

戻り値は、イベントを処理したリスナーが呼び出されたかどうかを示します。呼び出された場合は false、そうでない場合は true です。

### 例外

| 例外 | 条件 |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | イベントハンドラがスローした例外は、未捕捉例外として報告されます。イベントハンドラはネストされたコールスタック上で実行され、完了するまで呼び出し元をブロックしますが、例外は呼び出し元へ伝搬しません。 |

## Remarks

この方法でディスパッチされたイベントは、実装が直接ディスパッチするイベントと同じキャプチャおよびバブリングの動作を持ちます。イベントのターゲットは、呼び出される対象です。

### 関連項目

* class [Event](../../event/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
