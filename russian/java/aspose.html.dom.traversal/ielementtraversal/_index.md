---
title: "Интерфейс IElementTraversal"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.dom.traversal.IElementTraversal интерфейс. Интерфейс ElementTraversal представляет собой набор только для чтения атрибутов, позволяющих автору легко перемещаться между элементами в документе. В соответствующих реализациях Element Traversal все объекты, реализующие Element, также должны реализовать интерфейс ElementTraversal"
type: docs

url: /ru/java/com.aspose.html.dom.traversal/ielementtraversal/
---
## IElementTraversal interface

Интерфейс ElementTraversal представляет набор только для чтения атрибутов, позволяющих автору легко перемещаться между элементами в документе. В соответствующих реализациях Element Traversal все объекты, реализующие Element, также должны реализовать интерфейс ElementTraversal.

```java
public interface IElementTraversal
```

## Свойства

| Имя | Описание |
| --- | --- |
| [getChildElementCount](../../com.aspose.html.dom.traversal/ielementtraversal/childelementcount/) Возвращает текущее количество узлов-элементов, являющихся дочерними по отношению к этому элементу. 0, если у этого элемента нет дочерних узлов типа nodeType 1. |
| [getFirstElementChild](../../com.aspose.html.dom.traversal/ielementtraversal/firstelementchild/) Возвращает первый дочерний узел-элемент этого элемента. null, если у этого элемента нет дочерних элементов. |
| [getLastElementChild](../../com.aspose.html.dom.traversal/ielementtraversal/lastelementchild/) Возвращает последний дочерний узел-элемент этого элемента. null, если у этого элемента нет дочерних элементов. |
| [getNextElementSibling](../../com.aspose.html.dom.traversal/ielementtraversal/nextelementsibling/) Возвращает следующий соседний узел-элемент этого элемента. null, если у этого элемента нет соседних узлов-элементов, следующих за ним в дереве документа. |
| [getPreviousElementSibling](../../com.aspose.html.dom.traversal/ielementtraversal/previouselementsibling/) Возвращает предыдущий соседний узел-элемент этого элемента. null, если у этого элемента нет соседних узлов-элементов, предшествующих ему в дереве документа. |

### См. также

* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
