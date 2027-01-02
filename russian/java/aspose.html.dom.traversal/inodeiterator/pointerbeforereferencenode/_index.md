---
title: "INodeIterator.PointerBeforeReferenceNode"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Свойство INodeIterator. Значение этого флага определяет, видны ли дочерние узлы узлов ссылок сущностей итератору. Если false, они и их потомки будут отклонены. Обратите внимание, что это отклонение имеет приоритет над whatToShow и фильтром. Также отметьте, что в текущий момент это единственная ситуация, когда NodeIterators могут отклонять целое поддерево, а не пропускать отдельные узлы. Чтобы получить представление документа с развернутыми ссылками сущностей и не раскрывать сам узел ссылки сущности, используйте флаги whatToShow, чтобы скрыть узел ссылки сущности, и установите expandEntityReferences в true при создании итератора. Чтобы получить представление документа с узлами ссылок сущностей без их развертывания, используйте флаги whatToShow, чтобы показать узел ссылки сущности, и установите expandEntityReferences в false."
type: docs

url: /ru/java/com.aspose.html.dom.traversal/inodeiterator/pointerbeforereferencenode/
---
## INodeIterator.PointerBeforeReferenceNode property

Значение этого флага определяет, видны ли дочерние узлы узлов ссылок сущностей итератору. Если false, они и их потомки будут отклонены. Обратите внимание, что это отклонение имеет приоритет над whatToShow и фильтром. Также отметьте, что в текущий момент это единственная ситуация, когда NodeIterators могут отклонять целое поддерево, а не пропускать отдельные узлы. Чтобы получить представление документа с развернутыми ссылками сущностей и не раскрывать сам узел ссылки сущности, используйте флаги whatToShow, чтобы скрыть узел ссылки сущности, и установите expandEntityReferences в true при создании итератора. Чтобы получить представление документа с узлами ссылок сущностей без их развертывания, используйте флаги whatToShow, чтобы показать узел ссылки сущности, и установите expandEntityReferences в false.

```java
public bool PointerBeforeReferenceNode { get; }
```

### Property Value

`true` если [expand entity references]; иначе, `false`.

### См. также

* interface [INodeIterator](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)
