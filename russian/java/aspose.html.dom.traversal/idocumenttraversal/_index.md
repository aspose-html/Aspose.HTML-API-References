---
title: "Интерфейс IDocumentTraversal"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Интерфейс com.aspose.html.dom.traversal.IDocumentTraversal. DocumentTraversal содержит методы, создающие итераторы и tree-walkers для обхода узла и его дочерних элементов в порядке документа, глубина‑первый обход в прямом порядке, что эквивалентно порядку, в котором стартовые теги встречаются в текстовом представлении документа. В DOM, поддерживающих функцию Traversal, DocumentTraversal будет реализован теми же объектами, которые реализуют интерфейс Document."
type: docs

url: /ru/java/com.aspose.html.dom.traversal/idocumenttraversal/
---
## IDocumentTraversal interface

DocumentTraversal содержит методы, создающие итераторы и обходчики дерева для обхода узла и его дочерних элементов в порядке документа (по глубине, предварительный обход, что эквивалентно порядку, в котором стартовые теги появляются в текстовом представлении документа). В DOM, поддерживающих функцию Traversal, DocumentTraversal будет реализован теми же объектами, которые реализуют интерфейс Document.

Смотрите также [Document object Model (DOM) Level 2 Traversal and Range Specification](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113). @since DOM Level 2

```java
public interface IDocumentTraversal
```

## Методы

| Имя | Описание |
| --- | --- |
| [createNodeIterator](../../com.aspose.html.dom.traversal/idocumenttraversal/createnodeiterator/#createnodeiterator)(Node) | Создаёт новый NodeIterator для поддерева, корнем которого является указанный узел. |
| [createNodeIterator](../../com.aspose.html.dom.traversal/idocumenttraversal/createnodeiterator/#createnodeiterator_1)(Node, long) | Создаёт новый NodeIterator для поддерева, корнем которого является указанный узел. |
| [createNodeIterator](../../com.aspose.html.dom.traversal/idocumenttraversal/createnodeiterator/#createnodeiterator_2)(Node, long, INodeFilter) | Создаёт новый NodeIterator для поддерева, корнем которого является указанный узел. |
| [createTreeWalker](../../com.aspose.html.dom.traversal/idocumenttraversal/createtreewalker/#createtreewalker)(Node) | Создаёт новый TreeWalker для поддерева, корнем которого является указанный узел. |
| [createTreeWalker](../../com.aspose.html.dom.traversal/idocumenttraversal/createtreewalker/#createtreewalker_1)(Node, long) | Создаёт новый TreeWalker для поддерева, корнем которого является указанный узел. |
| [createTreeWalker](../../com.aspose.html.dom.traversal/idocumenttraversal/createtreewalker/#createtreewalker_2)(Node, long, INodeFilter) | Создаёт новый TreeWalker для поддерева, корнем которого является указанный узел. |

### См. также

* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
