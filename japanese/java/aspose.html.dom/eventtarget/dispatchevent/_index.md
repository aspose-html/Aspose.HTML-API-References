---
title: "EventTarget.DispatchEvent"
second_title: "Aspose.HTML for Java API リファレンス"
description: "EventTarget メソッド。指定された EventTarget に対してイベントを同期的にディスパッチし、影響を受けた EventListener を適切な順序で呼び出します。キャプチャフェーズやオプションのバブリングフェーズを含む通常のイベント処理ルールは、dispatchEvent で手動でディスパッチされたイベントにも適用されます"
type: docs

url: /ja/java/com.aspose.html.dom/eventtarget/dispatchevent/
---
## EventTarget.DispatchEvent method

指定された[`EventTarget`](../../../com.aspose.html.dom.events/ieventtarget/)にイベントをディスパッチし、（同期的に）影響を受けた EventListener を適切な順序で呼び出します。キャプチャおよびオプションのバブリングフェーズを含む通常のイベント処理ルールは、[`dispatchEvent()`](../../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) を使用して手動でディスパッチされたイベントにも適用されます。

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
| [dOMException](../../domexception/) |  |

## Remarks

この方法でディスパッチされたイベントは、実装が直接ディスパッチするイベントと同じキャプチャおよびバブリングの動作を持ちます。イベントのターゲットは、呼び出される対象です。

### 関連項目

* class [Event](../../../com.aspose.html.dom.events/event/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
