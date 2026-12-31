---
title: "TimeEvent.InitTimeEvent"
second_title: "Aspose.HTML for Java API 参考"
description: "TimeEvent 方法。initTimeEvent 方法用于初始化通过 DocumentEvent 接口创建的 TimeEvent 的值。此方法只能在 TimeEvent 通过 dispatchEvent 方法分发之前调用，尽管在该阶段如有必要可以多次调用。如果多次调用，则以最后一次调用为准。"
type: docs

url: /zh/java/com.aspose.html.dom.svg.events/timeevent/inittimeevent/
---
## TimeEvent.InitTimeEvent method

The initTimeEvent method is used to initialize the value of a TimeEvent created through the DocumentEvent interface. This method may only be called before the TimeEvent has been dispatched via the dispatchEvent method, though it may be called multiple times during that phase if necessary. If called multiple times, the final invocation takes precedence.

```java
public void InitTimeEvent(String typeArg, IAbstractView viewArg, long detailArg)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| typeArg | 字符串 | 指定事件类型。 |
| viewArg | IAbstractView | 指定事件的 AbstractView。 |
| detailArg | Int64 | 指定事件的 detail。 |

### 另请参见

* interface [IAbstractView](../../../com.aspose.html.dom.views/iabstractview/)
* class [TimeEvent](../)
* package [com.aspose.html.dom.svg.events](../../../com.aspose.html.dom.svg.events/)
* package [Aspose.HTML](../../../)
