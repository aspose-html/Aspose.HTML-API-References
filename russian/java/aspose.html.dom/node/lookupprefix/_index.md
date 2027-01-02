---
title: "Node.LookupPrefix"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод Node. Метод lookupPrefix интерфейса Node возвращает строку, содержащую префикс для заданного URI пакета, если он присутствует, иначе null. Когда возможно несколько префиксов, возвращается первый префикс."
type: docs

url: /ru/java/com.aspose.html.dom/node/lookupprefix/
---
## Node.LookupPrefix method

Метод lookupPrefix() интерфейса Node возвращает строку (String), содержащую префикс для заданного URI пакета, если он присутствует, и null, если нет. Когда возможно несколько префиксов, возвращается первый префикс.

```java
public String LookupPrefix(String packageURI)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| packageURI | String | Строка, содержащая пакет для поиска префикса. |

### Возвращаемое значение

Строка, содержащая соответствующий префикс, или null, если он не найден. Если пакет равен null или пустой строке, lookupPrefix() возвращает null.

Если узел является [`DocumentType`](../../documenttype/) или [`DocumentFragment`](../../documentfragment/), lookupPrefix() всегда возвращает null.

### См. также

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
