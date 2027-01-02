---
title: "HtmlRenderer.Render"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод HtmlRenderer. Определяет метод для рендеринга нескольких HTMLDocuments в конкретное IDevice"
type: docs

url: /ru/java/com.aspose.html.rendering/htmlrenderer/render/
---
## Render(IDevice, TimeSpan, params HTMLDocument[]) {#render_6}

Определяет метод для рендеринга нескольких [`HTMLDocument`](../../../com.aspose.html/htmldocument/)s в конкретное [`IDevice`](../../idevice/).

```java
public void Render(IDevice device, TimeSpan timeout, params HTMLDocument[] sources)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| устройство | IDevice | Выходное устройство. |
| timeout | TimeSpan | Объект TimeSpan, представляющий количество миллисекунд для ожидания, либо TimeSpan, представляющий -1 миллисекунду для бесконечного ожидания. |
| sources | HTMLDocument[] | HTML документы для рендеринга. |

### См. также

* interface [IDevice](../../idevice/)
* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [HtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, CancellationToken, params HTMLDocument[]) {#render_5}

Определяет метод для рендеринга нескольких [`HTMLDocument`](../../../com.aspose.html/htmldocument/)s в конкретное [`IDevice`](../../idevice/), используя токен отмены для запроса отмены операции.

```java
public void Render(IDevice device, CancellationToken cancellationToken, 
    params HTMLDocument[] sources)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| устройство | IDevice | Выходное устройство. |
| cancellationToken | CancellationToken | Токен CancellationToken для наблюдения во время ожидания завершения задачи. |
| sources | HTMLDocument[] | HTML документы для рендеринга. |

### См. также

* interface [IDevice](../../idevice/)
* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [HtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)
