---
title: "Resource.Embed"
second_title: "Referencia de la API de Aspose.HTML para Java"
description: "Método de Resource. Inserta este recurso dentro de su padre codificándolo como Base64. El resultado de la codificación se escribirá en OutputUrl"
type: docs

url: /es/java/com.aspose.html.saving/resource/embed/
---
## Resource.Embed method

Inserta este recurso dentro de su padre codificándolo como Base64. El resultado de la codificación se escribirá en [`OutputUrl`](../outputurl/).

```java
public Resource Embed(ResourceHandlingContext context)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| contexto | ResourceHandlingContext | Contexto de manejo de recursos. |

### Valor de retorno

Este recurso para que pueda encadenar llamadas.

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | Se lanza si no hay [`ParentResource`](../../resourcehandlingcontext/parentresource/) porque no hay ningún lugar para incrustar el resultado. |

### Ver también

* class [ResourceHandlingContext](../../resourcehandlingcontext/)
* class [Resource](../)
* package [com.aspose.html.saving](../../../com.aspose.html.saving/)
* package [Aspose.HTML](../../../)
