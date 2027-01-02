---
title: "TimeEvent.InitTimeEvent"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод TimeEvent. Метод initTimeEvent используется для инициализации значения TimeEvent, созданного через интерфейс DocumentEvent. Этот метод может быть вызван только до того, как TimeEvent будет отправлен через метод dispatchEvent, хотя при необходимости его можно вызвать несколько раз в этом этапе. Если вызвать его несколько раз, приоритет имеет последнее вызов"
type: docs

url: /ru/java/com.aspose.html.dom.svg.events/timeevent/inittimeevent/
---
## TimeEvent.InitTimeEvent method

Метод initTimeEvent используется для инициализации значения TimeEvent, созданного через интерфейс DocumentEvent. Этот метод может быть вызван только до того, как TimeEvent будет отправлен с помощью метода dispatchEvent, хотя при необходимости его можно вызвать несколько раз в этом этапе. Если вызвано несколько раз, последующий вызов имеет приоритет.

```java
public void InitTimeEvent(String typeArg, IAbstractView viewArg, long detailArg)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| typeArg | String | Указывает тип события. |
| viewArg | IAbstractView | Указывает AbstractView события. |
| detailArg | Int64 | Указывает detail события. |

### См. также

* interface [IAbstractView](../../../com.aspose.html.dom.views/iabstractview/)
* class [TimeEvent](../)
* package [com.aspose.html.dom.svg.events](../../../com.aspose.html.dom.svg.events/)
* package [Aspose.HTML](../../../)
