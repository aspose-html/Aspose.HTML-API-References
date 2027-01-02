---
title: "ITreeWalker.ParentNode"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод ITreeWalker. Перемещает и возвращает ближайший видимый предковый узел текущего узла. Если поиск parentNode пытается подняться выше корневого узла TreeWalker'а или не находит видимого предкового узла, метод сохраняет текущую позицию и возвращает null."
type: docs

url: /ru/java/com.aspose.html.dom.traversal/itreewalker/parentnode/
---
## ITreeWalker.ParentNode method

Перемещается к ближайшему видимому предку текущего узла и возвращает его. Если поиск parentNode пытается подняться выше корневого узла TreeWalker, или если не удаётся найти видимого предка, метод сохраняет текущую позицию и возвращает null.

```java
public Node ParentNode()
```

### Возвращаемое значение

Новый родительский узел, или null, если у текущего узла нет родителя в логическом представлении TreeWalker'а.

### См. также

* class [Node](../../../com.aspose.html.dom/node/)
* interface [ITreeWalker](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)
