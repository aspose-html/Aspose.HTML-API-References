---
title: "SvgRenderer.Render"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод SvgRenderer. Определяет метод для отрисовки нескольких SVGDocument в конкретный IDevice. Отрисовка будет выполнена, когда не будет никаких сетевых операций по загрузке ресурсов, активных таймеров, анимационных задач или когда истечёт указанный тайм‑аут."
type: docs

url: /ru/java/com.aspose.html.rendering/svgrenderer/render/
---
## Render(IDevice, TimeSpan, params SVGDocument[]) {#render_6}

Определяет метод для отрисовки нескольких [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в конкретный [`IDevice`](../../idevice/). Отрисовка будет выполнена, когда не будет никаких сетевых операций по загрузке ресурсов, активных таймеров, анимационных задач или когда истечёт указанный тайм‑аут.

```java
public void Render(IDevice device, TimeSpan timeout, params SVGDocument[] sources)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| устройство | IDevice | Выходное устройство. |
| timeout | TimeSpan | Объект TimeSpan, представляющий количество миллисекунд для ожидания, либо TimeSpan, представляющий -1 миллисекунду для бесконечного ожидания. |
| документы | SVGDocument[] | Документы для рендеринга. |

### См. также

* interface [IDevice](../../idevice/)
* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [SvgRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, CancellationToken, params SVGDocument[]) {#render_5}

Определяет метод для отрисовки нескольких [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в конкретный [`IDevice`](../../idevice/), используя токен отмены для запроса отмены операции.

```java
public void Render(IDevice device, CancellationToken cancellationToken, 
    params SVGDocument[] sources)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| устройство | IDevice | Выходное устройство. |
| cancellationToken | CancellationToken | Токен отмены, который следует отслеживать во время ожидания завершения задачи. |
| sources | SVGDocument[] | SVG‑документы для отрисовки. |

### См. также

* interface [IDevice](../../idevice/)
* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [SvgRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)
