---
title: "IEventTarget Interface"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.dom.events.IEventTarget interface. Интерфейс EventTarget реализуется всеми Node в реализации, поддерживающей модель событий DOM. Поэтому этот интерфейс можно получить, используя специфические для привязки методы приведения типов к экземпляру интерфейса Node. Интерфейс позволяет регистрировать и удалять Event Listeners и отправлять события к ним."
type: docs

url: /ru/java/com.aspose.html.dom.events/ieventtarget/
---
## IEventTarget interface

Интерфейс EventTarget реализуется всеми узлами (Node) в реализации, поддерживающей модель событий DOM. Поэтому этот интерфейс можно получить, используя методы привязочного приведения типов к экземпляру интерфейса Node. Интерфейс позволяет регистрировать и удалять слушатели событий и отправлять события этому объекту.

```java
public interface IEventTarget
```

## Методы

| Имя | Описание |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom.events/ieventtarget/addeventlistener/#addeventlistener)(String, IEventListener) | Метод EventTarget addEventListener() настраивает функцию, которая будет вызываться каждый раз, когда указанное событие доставляется к цели. |
| [addEventListener](../../com.aspose.html.dom.events/ieventtarget/addeventlistener/#addeventlistener_1)(String, IEventListener, bool) | Метод EventTarget addEventListener() настраивает функцию, которая будет вызываться каждый раз, когда указанное событие доставляется к цели. |
| [dispatchEvent](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/)(Event) | Отправляет Event к указанному EventTarget (синхронно), вызывая затронутые EventListeners в соответствующем порядке. Обычные правила обработки событий (включая фазу захвата и необязательную фазу всплытия) также применяются к событиям, отправляемым вручную с помощью dispatchEvent(). |
| [removeEventListener](../../com.aspose.html.dom.events/ieventtarget/removeeventlistener/#removeeventlistener)(String, IEventListener) | Этот метод позволяет удалять обработчики событий с целевого объекта события. Если обработчик удаляется из элемента во время обработки события, он не будет вызван текущими действиями. Обработчики событий никогда не могут быть вызваны после их удаления. |
| [removeEventListener](../../com.aspose.html.dom.events/ieventtarget/removeeventlistener/#removeeventlistener_1)(String, IEventListener, bool) | Этот метод позволяет удалять обработчики событий с целевого объекта события. Если обработчик удаляется из элемента во время обработки события, он не будет вызван текущими действиями. Обработчики событий никогда не могут быть вызваны после их удаления. |

### См. также

* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
