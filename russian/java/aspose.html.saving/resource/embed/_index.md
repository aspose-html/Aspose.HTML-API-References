---
title: "Resource.Embed"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод Resource. Встраивает этот ресурс в его родитель, кодируя его в Base64. Результат кодирования будет записан в OutputUrl"
type: docs

url: /ru/java/com.aspose.html.saving/resource/embed/
---
## Resource.Embed method

Встраивает этот ресурс в его родитель, кодируя его в Base64. Результат кодирования будет записан в [`OutputUrl`](../outputurl/).

```java
public Resource Embed(ResourceHandlingContext context)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| контекст | ResourceHandlingContext | Контекст обработки ресурса. |

### Возвращаемое значение

Этот ресурс, чтобы вы могли цепочкой вызывать методы.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Вызывается, если нет [`ParentResource`](../../resourcehandlingcontext/parentresource/), потому что нет места для встраивания результата. |

### См. также

* class [ResourceHandlingContext](../../resourcehandlingcontext/)
* class [Resource](../)
* package [com.aspose.html.saving](../../../com.aspose.html.saving/)
* package [Aspose.HTML](../../../)
