---
title: "TimeEvent 类"
second_title: "Aspose.HTML for Java API 参考"
description: "com.aspose.html.dom.svg.events.TimeEvent class. The TimeEvent interface provides specific contextual information associated with Time events.The different types of events that can occur are beginEvent endEvent and repeatEvent"
type: docs

url: /zh/java/com.aspose.html.dom.svg.events/timeevent/
---
## TimeEvent class

TimeEvent 接口提供与时间事件相关的特定上下文信息。可能出现的不同事件类型包括：beginEvent、endEvent 和 repeatEvent。

```java
public class TimeEvent : Event
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) 用于指示事件是否为冒泡事件。如果事件可以冒泡，则值为 true，否则为 false。 |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) 用于指示事件是否可以阻止其默认操作。如果默认操作可以被阻止，则值为 true，否则为 false。 |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) 用于指示当前正在处理其 [`IEventListener`](../../com.aspose.html.dom.events/ieventlistener/) 的 [`IEventTarget`](../../com.aspose.html.dom.events/ieventtarget/)。这在捕获和冒泡期间特别有用。 |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) 如果在 cancelable 属性为 true 时调用了 preventDefault()，则返回 true，否则返回 false。 |
| [getDetail](../../com.aspose.html.dom.svg.events/timeevent/detail/) Specifies some detail information about the Event, depending on the type of the event. For this event type, indicates the repeat number for the animation. |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) 用于指示当前正在评估的事件流阶段。 |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) isTrusted 属性必须返回其初始化时的值。事件创建时，该属性必须初始化为 false。 |
| [getTarget](../../com.aspose.html.dom.events/event/target/) 用于指示事件最初分派到的 [`IEventTarget`](../../com.aspose.html.dom.events/ieventtarget/)。 |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) 用于指定事件创建时的时间（相对于纪元的毫秒数）。由于某些系统可能不提供此信息，timeStamp 的值可能对所有事件并非都可用。若不可用，将返回 0。纪元时间的示例包括系统启动时间或 1970 年 1 月 1 日 UTC 0:0:0。 |
| [getType](../../com.aspose.html.dom.events/event/type/) 事件的名称（不区分大小写）。名称必须是有效的 XML 名称。 |
| [getView](../../com.aspose.html.dom.svg.events/timeevent/view/) The view attribute identifies the AbstractView [DOM2VIEWS] from which the event was generated. |

## 方法

| 名称 | 描述 |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | 此方法用于检索 ECMAScript 对象。 |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | The [`InitEvent`](../../com.aspose.html.dom.events/event/initevent/) method is used to initialize the value of an [`Event`](../../com.aspose.html.dom.events/event/) created through the[`IDocumentEvent`](../../com.aspose.html.dom.events/idocumentevent/) interface. |
| [initTimeEvent](../../com.aspose.html.dom.svg.events/timeevent/inittimeevent/)(String, IAbstractView, long) | The initTimeEvent method is used to initialize the value of a TimeEvent created through the DocumentEvent interface. This method may only be called before the TimeEvent has been dispatched via the dispatchEvent method, though it may be called multiple times during that phase if necessary. If called multiple times, the final invocation takes precedence. |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | If an event is cancelable, the [`PreventDefault`](../../com.aspose.html.dom.events/event/preventdefault/) method is used to signify that the event is to be canceled, meaning any default action normally taken by the implementation as a result of the event will not occur. |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | 调用此方法可阻止事件到达在当前监听器之后注册的任何事件监听器，并且在树中分派时也可阻止事件到达其他对象。 |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | The [`StopPropagation`](../../com.aspose.html.dom.events/event/stoppropagation/) method is used prevent further propagation of an event during event flow. |

### 另请参见

* class [Event](../../com.aspose.html.dom.events/event/)
* package [com.aspose.html.dom.svg.events](../../com.aspose.html.dom.svg.events/)
* package [Aspose.HTML](../../)
