---
title: "Интерфейс INodeIterator"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Интерфейс com.aspose.html.dom.traversal.INodeIterator. Итераторы используются для последовательного прохода по набору узлов, например набору узлов в NodeList, поддереву документа, управляемому определённым Node, результатам запроса или любому другому набору узлов. Набор узлов для итерации определяется реализацией NodeIterator. DOM Level 2 определяет единую реализацию NodeIterator для обхода поддерева документа в порядке документа. Экземпляры этих итераторов создаются вызовом DocumentTraversal .createNodeIterator."
type: docs

url: /ru/java/com.aspose.html.dom.traversal/inodeiterator/
---
## INodeIterator interface

Итераторы используются для последовательного прохода по набору узлов, например, набору узлов в NodeList, поддереву документа, управляемому определённым узлом, результатам запроса или любому другому набору узлов. Набор узлов для итерации определяется реализацией NodeIterator. DOM Level 2 задаёт единую реализацию NodeIterator для обхода поддерева документа в порядке документа. Экземпляры этих итераторов создаются вызовом DocumentTraversal .createNodeIterator().

Смотрите также [Document object Model (DOM) Level 2 Traversal and Range Specification](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113). @since DOM Level 2

```java
public interface INodeIterator : ITraversal
```

## Свойства

| Имя | Описание |
| --- | --- |
| [getPointerBeforeReferenceNode](../../com.aspose.html.dom.traversal/inodeiterator/pointerbeforereferencenode/) Значение этого флага определяет, видимы ли дочерние узлы узлов-ссылок сущностей для итератора. Если false, они и их потомки будут отклонены. Обратите внимание, что это отклонение имеет приоритет над whatToShow и фильтром. Также отметьте, что в настоящее время это единственная ситуация, когда NodeIterators могут отклонять целое поддерево, а не пропускать отдельные узлы. Чтобы получить представление документа с развернутыми ссылками сущностей и без раскрытия самого узла ссылки сущности, используйте флаги whatToShow, чтобы скрыть узел ссылки сущности, и установите expandEntityReferences в true при создании итератора. Чтобы получить представление документа с узлами ссылок сущностей без их развертывания, используйте флаги whatToShow, чтобы показать узел ссылки сущности, и установите expandEntityReferences в false. |
| [getReferenceNode](../../com.aspose.html.dom.traversal/inodeiterator/referencenode/) Текущий узел ссылки. |

## Методы

| Имя | Описание |
| --- | --- |
| [detach](../../com.aspose.html.dom.traversal/inodeiterator/detach/)() | Отсоединяет NodeIterator от набора, по которому он проходил, освобождая любые вычислительные ресурсы и переводя итератор в состояние INVALID. После вызова detach вызовы nextNode или previousNode вызовут исключение INVALID_STATE_ERR. |
| [nextNode](../../com.aspose.html.dom.traversal/inodeiterator/nextnode/)() | Возвращает следующий узел в наборе и перемещает позицию итератора вперёд в наборе. После создания NodeIterator первый вызов nextNode() возвращает первый узел в наборе. |
| [previousNode](../../com.aspose.html.dom.traversal/inodeiterator/previousnode/)() | Возвращает предыдущий узел в наборе и перемещает позицию NodeIterator назад в наборе. |

### См. также

* interface [ITraversal](../itraversal/)
* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
