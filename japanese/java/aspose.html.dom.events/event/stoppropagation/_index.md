---
title: "Event.StopPropagation"
second_title: "Aspose.HTML for Java API リファレンス"
description: "Event メソッド。StopPropagation メソッドは、イベントフロー中にイベントのさらなる伝播を防止するために使用されます。"
type: docs

url: /ja/java/com.aspose.html.dom.events/event/stoppropagation/
---
## Event.StopPropagation method

`StopPropagation` メソッドは、イベントフロー中にイベントのさらなる伝播を防止するために使用されます。

```java
public void StopPropagation()
```

## Remarks

任意の [`IEventListener`](../../ieventlistener/) がこのメソッドを呼び出した場合、イベントはツリー内での伝播を停止します。イベントは現在の [`IEventTarget`](../../ieventtarget/) 上のすべてのリスナーへのディスパッチが完了した後に、イベントフローが停止します。このメソッドはイベントフローの任意の段階で使用できます。

### 関連項目

* class [Event](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
