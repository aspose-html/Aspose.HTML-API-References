---
title: "Класс ResourceHandler"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.saving.ResourceHandlers.ResourceHandler класс. Этот класс отвечает за обработку ресурсов. Он предоставляет методы, позволяющие контролировать, что будет сделано с ресурсом, а также какую ссылку будет записано в родительский ресурс"
type: docs

url: /ru/java/com.aspose.html.saving.resourcehandlers/resourcehandler/
---
## ResourceHandler class

Этот класс отвечает за обработку ресурсов. Он предоставляет методы, позволяющие контролировать, что будет сделано с [`Resource`](../../com.aspose.html.saving/resource/), а также какую ссылку будет записано в родительский [`Resource`](../../com.aspose.html.saving/resource/).

```java
public abstract class ResourceHandler
```

## Методы

| Имя | Описание |
| --- | --- |
| abstract [HandleResource](../../com.aspose.html.saving.resourcehandlers/resourcehandler/handleresource/)(Resource, ResourceHandlingContext) | Этот метод отвечает за обработку ресурса. В нём вы можете сохранить [`Resource`](../../com.aspose.html.saving/resource/) в поток или встроить его в родительский ресурс. |
| [handleResourceReference](../../com.aspose.html.saving.resourcehandlers/resourcehandler/handleresourcereference/)(Resource, ResourceHandlingContext) | Этот метод отвечает за обработку ссылки на ресурс. В этом методе вы можете задать, как будет выглядеть ссылка на обрабатываемый ресурс. |

### См. также

* package [com.aspose.html.saving.ResourceHandlers](../../com.aspose.html.saving.resourcehandlers/)
* package [Aspose.HTML](../../)
