---
title: "Resource.Save"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод Resource. Сохраняет ресурс в предоставленный поток"
type: docs

url: /ru/java/com.aspose.html.saving/resource/save/
---
## Resource.Save method

Сохраняет ресурс в предоставленный поток.

```java
public Resource Save(Stream stream, ResourceHandlingContext context)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | Stream | Поток, в который будет сохранён ресурс. |
| контекст | ResourceHandlingContext | Контекст обработки ресурса. |

### Возвращаемое значение

Этот ресурс, чтобы вы могли цепочкой вызывать методы.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Вызывается, если [`OutputUrl`](../outputurl/) равен `null`. [`OutputUrl`](../outputurl/) должен быть указан перед сохранением ресурса, иначе невозможно указать правильную ссылку в ресурсах, ссылающихся на этот. |

### См. также

* class [ResourceHandlingContext](../../resourcehandlingcontext/)
* class [Resource](../)
* package [com.aspose.html.saving](../../../com.aspose.html.saving/)
* package [Aspose.HTML](../../../)
