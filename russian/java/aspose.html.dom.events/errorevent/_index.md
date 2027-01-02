---
title: "Класс ErrorEvent"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Класс com.aspose.html.dom.events.ErrorEvent. ErrorEvent предоставляет контекстную информацию об ошибках, произошедших во время выполнения"
type: docs

url: /ru/java/com.aspose.html.dom.events/errorevent/
---
## ErrorEvent class

Событие ErrorEvent предоставляет контекстную информацию об ошибках, произошедших во время выполнения.

```java
public class ErrorEvent : Event
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ErrorEvent](errorevent/#constructor_1)(Exception) | Инициализирует новый экземпляр класса `ErrorEvent`. |
| [ErrorEvent](errorevent/#constructor)(IDictionary&lt;String, object&gt;) |  |

## Свойства

| Имя | Описание |
| --- | --- |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) Используется для указания, является ли событие всплывающим. Если событие может всплывать, значение true, иначе false. |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) Используется для указания, может ли действие события быть отменено. Если действие может быть отменено, значение true, иначе false. |
| [getColNo](../../com.aspose.html.dom.events/errorevent/colno/) Атрибут colno должен возвращать значение, с которым он был инициализирован. При создании объекта этот атрибут должен быть инициализирован нулём. Он представляет номер столбца, где в скрипте произошла ошибка. |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) Используется для указания [`IEventTarget`](../ieventtarget/), чьи [`IEventListener`](../ieventlistener/) в данный момент обрабатываются. Это особенно полезно во время захвата и всплытия. |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) Возвращает true, если был вызван preventDefault() при значении атрибута cancelable, равном true, иначе возвращает false. |
| [getError](../../com.aspose.html.dom.events/errorevent/error/) Атрибут error должен возвращать значение, с которым он был инициализирован. При создании объекта этот атрибут должен быть инициализирован null. При необходимости он устанавливается в объект, представляющий ошибку (например, объект исключения в случае необработанного исключения DOM). |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) Используется для указания, какая фаза потока событий в данный момент оценивается. |
| [getFileName](../../com.aspose.html.dom.events/errorevent/filename/) Атрибут filename должен возвращать значение, с которым он был инициализирован. При создании объекта этот атрибут должен быть инициализирован пустой строкой. Он представляет абсолютный URL скрипта, в котором изначально произошла ошибка. |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) Атрибут isTrusted должен возвращать значение, с которым он был инициализирован. При создании события этот атрибут должен быть инициализирован false. |
| [getLineNo](../../com.aspose.html.dom.events/errorevent/lineno/) Атрибут lineno должен возвращать значение, с которым он был инициализирован. При создании объекта этот атрибут должен быть инициализирован нулём. Он представляет номер строки, в которой произошла ошибка в скрипте. |
| [getMessage](../../com.aspose.html.dom.events/errorevent/message/) Атрибут message должен возвращать значение, с которым он был инициализирован. При создании объекта этот атрибут должен быть инициализирован пустой строкой. Он представляет сообщение об ошибке. |
| [getTarget](../../com.aspose.html.dom.events/event/target/) Используется для указания [`IEventTarget`](../ieventtarget/) к которому событие изначально было отправлено. |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) Используется для указания времени (в миллисекундах относительно эпохи), когда событие было создано. Поскольку некоторые системы могут не предоставлять эту информацию, значение timeStamp может быть недоступно для всех событий. Когда недоступно, будет возвращено значение 0. Примерами времени эпохи являются время запуска системы или 0:0:0 UTC 1 января 1970 г. |
| [getType](../../com.aspose.html.dom.events/event/type/) Имя события (без учёта регистра). Имя должно быть XML‑именем. |

## Методы

| Имя | Описание |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Этот метод используется для получения объекта ECMAScript. |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | Метод [`InitEvent`](../event/initevent/) используется для инициализации значения [`Event`](../event/), созданного через интерфейс[`IDocumentEvent`](../idocumentevent/). |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | Если событие отменяемо, метод [`PreventDefault`](../event/preventdefault/) используется для указания, что событие должно быть отменено, то есть любое действие по умолчанию, которое обычно выполняет реализация в результате события, не произойдёт. |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | Вызов этого метода препятствует доставке события к любым обработчикам событий, зарегистрированным после текущего, и при распространении в дереве также препятствует доставке события к другим объектам. |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | Метод [`StopPropagation`](../event/stoppropagation/) используется для предотвращения дальнейшего распространения события во время потока событий. |

### См. также

* class [Event](../event/)
* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
