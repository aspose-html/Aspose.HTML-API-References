---
title: "IXPathResult.SnapshotItem"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод IXPathResult. Возвращает элемент с указанным индексом в коллекции снимка. Если индекс больше или равен количеству узлов в списке, метод возвращает null. В отличие от результата итератора, снимок не становится недействительным, но может не соответствовать текущему документу, если он был изменён."
type: docs

url: /ru/java/com.aspose.html.dom.xpath/ixpathresult/snapshotitem/
---
## IXPathResult.SnapshotItem method

Возвращает `index`‑й элемент в коллекции снимка. Если `index` больше или равен количеству узлов в списке, метод возвращает `null`. В отличие от результата итератора, снимок не становится недействительным, но может не соответствовать текущему документу, если он изменён.

```java
public Node SnapshotItem(int index)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| index | Int32 | Индекс в коллекции снимка. |

### Возвращаемое значение

Узел на позиции `index` в `NodeList`, или `null`, если индекс недействителен.

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | TYPE_ERR: вызывается, если `resultType` не имеет тип `UnorderedNodeSnapshot` или тип `OrderedNodeSnapshot`. |

### См. также

* class [Node](../../../com.aspose.html.dom/node/)
* interface [IXPathResult](../)
* package [com.aspose.html.dom.xpath](../../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../../)
