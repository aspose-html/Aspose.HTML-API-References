---
title: "Document.CreateNodeIterator"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Document метод. Создает новый NodeIterator над поддеревом, корнем которого является указанный узел"
type: docs

url: /ru/java/com.aspose.html.dom/document/createnodeiterator/
---
## CreateNodeIterator(Node) {#createnodeiterator}

Создаёт новый NodeIterator для поддерева, корнем которого является указанный узел.

```java
public INodeIterator CreateNodeIterator(Node root)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| корень | Узел | Узел, который будет итерироваться вместе со своими дочерними элементами. Итератор изначально позиционируется сразу перед этим узлом. Флаги whatToShow и фильтр, если они заданы, не учитываются при установке этой позиции. Корень не должен быть null. |

### Возвращаемое значение

Новосозданный NodeIterator.

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../domexception/) | NOT_SUPPORTED_ERR: Вызывается, если указанный корень равен null. |

### См. также

* interface [INodeIterator](../../../com.aspose.html.dom.traversal/inodeiterator/)
* class [Node](../../node/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## CreateNodeIterator(Node, long) {#createnodeiterator_1}

Создаёт новый NodeIterator для поддерева, корнем которого является указанный узел.

```java
public INodeIterator CreateNodeIterator(Node root, long whatToShow)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| корень | Узел | Узел, который будет итерироваться вместе со своими дочерними элементами. Итератор изначально позиционируется сразу перед этим узлом. Флаги whatToShow и фильтр, если они заданы, не учитываются при установке этой позиции. Корень не должен быть null. |
| whatToShow | Int64 | флаг указывает, какие типы узлов могут появляться в логическом представлении дерева, предоставляемого итератором. См. описание NodeFilter для набора возможных значений SHOW_. Эти флаги можно комбинировать с помощью OR. |

### Возвращаемое значение

Новосозданный NodeIterator.

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../domexception/) | NOT_SUPPORTED_ERR: Вызывается, если указанный корень равен null. |

### См. также

* interface [INodeIterator](../../../com.aspose.html.dom.traversal/inodeiterator/)
* class [Node](../../node/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## CreateNodeIterator(Node, long, INodeFilter) {#createnodeiterator_2}

Создаёт новый NodeIterator для поддерева, корнем которого является указанный узел.

```java
public INodeIterator CreateNodeIterator(Node root, long whatToShow, INodeFilter filter)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| корень | Узел | Узел, который будет итерироваться вместе со своими дочерними элементами. Итератор изначально позиционируется сразу перед этим узлом. Флаги whatToShow и фильтр, если они заданы, не учитываются при установке этой позиции. Корень не должен быть null. |
| whatToShow | Int64 | флаг указывает, какие типы узлов могут появляться в логическом представлении дерева, предоставляемого итератором. См. описание NodeFilter для набора возможных значений SHOW_. Эти флаги можно комбинировать с помощью OR. |
| фильтр | INodeFilter | NodeFilter, используемый с этим TreeWalker, или null для указания отсутствия фильтра. |

### Возвращаемое значение

Новосозданный NodeIterator.

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../domexception/) | NOT_SUPPORTED_ERR: Вызывается, если указанный корень равен null. |

### См. также

* interface [INodeIterator](../../../com.aspose.html.dom.traversal/inodeiterator/)
* class [Node](../../node/)
* interface [INodeFilter](../../../com.aspose.html.dom.traversal/inodefilter/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
