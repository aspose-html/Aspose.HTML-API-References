---
title: "Event.PreventDefault"
second_title: "Aspose.HTML for Java API リファレンス"
description: "Event メソッド。イベントがキャンセル可能な場合、PreventDefault メソッドはイベントがキャンセルされることを示すために使用されます。これにより、イベントの結果として実装が通常行うデフォルトアクションは実行されません。"
type: docs

url: /ja/java/com.aspose.html.dom.events/event/preventdefault/
---
## Event.PreventDefault method

イベントがキャンセル可能な場合、`PreventDefault` メソッドはイベントがキャンセルされることを示すために使用され、実装が通常イベントの結果として行うデフォルトのアクションは実行されません。

```java
public void PreventDefault()
```

## Remarks

イベントフローの任意の段階で `PreventDefault` メソッドが呼び出されると、イベントはキャンセルされます。イベントに関連付けられたデフォルトのアクションは実行されません。キャンセル不可能なイベントに対してこのメソッドを呼び出しても効果はありません。`PreventDefault` が呼び出された後は、イベントの伝播が残りの間ずっと有効です。このメソッドはイベントフローの任意の段階で使用できます。

### 関連項目

* class [Event](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
