---
title: "SVGZoomEvent 类"
second_title: "Aspose.HTML for Java API 参考"
description: "com.aspose.html.dom.svg.events.SVGZoomEvent 类。缩放事件在用户发起导致 SVG 文档片段当前视图重新缩放的操作时触发。事件处理程序仅在 svg 元素上被识别。"
type: docs

url: /zh/java/com.aspose.html.dom.svg.events/svgzoomevent/
---
## SVGZoomEvent class

当用户发起导致 SVG 文档片段当前视图重新缩放的操作时，会触发缩放事件。事件处理程序仅在 ‘svg’ 元素上被识别。

```java
public class SVGZoomEvent : Event
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) 用于指示事件是否为冒泡事件。如果事件可以冒泡，则值为 true，否则为 false。 |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) 用于指示事件是否可以阻止其默认操作。如果默认操作可以被阻止，则值为 true，否则为 false。 |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) 用于指示当前正在处理其 [`IEventListener`](../../com.aspose.html.dom.events/ieventlistener/) 的 [`IEventTarget`](../../com.aspose.html.dom.events/ieventtarget/)。这在捕获和冒泡期间特别有用。 |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) 如果在 cancelable 属性为 true 时调用了 preventDefault()，则返回 true，否则返回 false。 |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) 用于指示当前正在评估的事件流阶段。 |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) isTrusted 属性必须返回其初始化时的值。事件创建时，该属性必须初始化为 false。 |
| [getNewScale](../../com.aspose.html.dom.svg.events/svgzoomevent/newscale/) 缩放操作处理完成后将生效的比例因子。 |
| [getNewTranslate](../../com.aspose.html.dom.svg.events/svgzoomevent/newtranslate/) 在缩放操作处理完毕后，将生效的平移值。SVGPoint 对象为只读。 |
| [getPreviousScale](../../com.aspose.html.dom.svg.events/svgzoomevent/previousscale/) 先前缩放操作中使用的比例因子，在当前缩放操作发生之前已生效。 |
| [getPreviousTranslate](../../com.aspose.html.dom.svg.events/svgzoomevent/previoustranslate/) 先前缩放操作中的平移值，在当前缩放操作发生之前已生效。SVGPoint 对象为只读。 |
| [getTarget](../../com.aspose.html.dom.events/event/target/) 用于指示事件最初分派到的 [`IEventTarget`](../../com.aspose.html.dom.events/ieventtarget/)。 |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) 用于指定事件创建时的时间（相对于纪元的毫秒数）。由于某些系统可能不提供此信息，timeStamp 的值可能对所有事件并非都可用。若不可用，将返回 0。纪元时间的示例包括系统启动时间或 1970 年 1 月 1 日 UTC 0:0:0。 |
| [getType](../../com.aspose.html.dom.events/event/type/) 事件的名称（不区分大小写）。名称必须是有效的 XML 名称。 |
| [getZoomRectScreen](../../com.aspose.html.dom.svg.events/svgzoomevent/zoomrectscreen/) 以屏幕单位表示的指定缩放矩形。SVGRect 对象为只读。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | 此方法用于检索 ECMAScript 对象。 |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | The [`InitEvent`](../../com.aspose.html.dom.events/event/initevent/) method is used to initialize the value of an [`Event`](../../com.aspose.html.dom.events/event/) created through the[`IDocumentEvent`](../../com.aspose.html.dom.events/idocumentevent/) interface. |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | If an event is cancelable, the [`PreventDefault`](../../com.aspose.html.dom.events/event/preventdefault/) method is used to signify that the event is to be canceled, meaning any default action normally taken by the implementation as a result of the event will not occur. |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | 调用此方法可阻止事件到达在当前监听器之后注册的任何事件监听器，并且在树中分派时也可阻止事件到达其他对象。 |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | The [`StopPropagation`](../../com.aspose.html.dom.events/event/stoppropagation/) method is used prevent further propagation of an event during event flow. |

### 另请参见

* class [Event](../../com.aspose.html.dom.events/event/)
* package [com.aspose.html.dom.svg.events](../../com.aspose.html.dom.svg.events/)
* package [Aspose.HTML](../../)
