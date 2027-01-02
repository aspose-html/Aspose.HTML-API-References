---
title: "SVGSVGElement.CreateEvent"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод SVGSVGElement. Создает объект Event типа, поддерживаемого реализацией."
type: docs

url: /ru/java/com.aspose.html.dom.svg/svgsvgelement/createevent/
---
## SVGSVGElement.CreateEvent method

Создает [`Event`](../../../com.aspose.html.dom.events/event/) типа, поддерживаемого реализацией.

```java
public Event CreateEvent(String eventType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| eventType | String | Параметр eventType указывает тип интерфейса [`Event`](../../../com.aspose.html.dom.events/event/), который необходимо создать. Если указанный интерфейс [`Event`](../../../com.aspose.html.dom.events/event/) поддерживается реализацией, этот метод вернёт новый [`Event`](../../../com.aspose.html.dom.events/event/) запрошенного типа. Если [`Event`](../../../com.aspose.html.dom.events/event/) должен быть отправлен через метод [`DispatchEvent`](../../../com.aspose.html.dom/eventtarget/dispatchevent/), после создания необходимо вызвать соответствующий метод [`InitEvent`](../../../com.aspose.html.dom.events/event/initevent/), чтобы инициализировать значения [`Event`](../../../com.aspose.html.dom.events/event/). |

### Возвращаемое значение

Новосозданный [`Event`](../../../com.aspose.html.dom.events/event/)

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: Возникает, если реализация не поддерживает запрошенный тип интерфейса [`Event`](../../../com.aspose.html.dom.events/event/) |

### См. также

* class [Event](../../../com.aspose.html.dom.events/event/)
* class [SVGSVGElement](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)
