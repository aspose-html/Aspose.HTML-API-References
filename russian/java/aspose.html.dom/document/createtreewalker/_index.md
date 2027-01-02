---
title: "Document.CreateTreeWalker"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод Document. Создаёт новый TreeWalker над поддеревом, корнем которого является указанный узел."
type: docs

url: /ru/java/com.aspose.html.dom/document/createtreewalker/
---
## CreateTreeWalker(Node) {#createtreewalker}

Создаёт новый TreeWalker для поддерева, корнем которого является указанный узел.

```java
public ITreeWalker CreateTreeWalker(Node root)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| корень | Узел | узел, который будет служить корнем для TreeWalker. Флаги whatToShow и NodeFilter не учитываются при установке этого значения; любой тип узла будет принят в качестве корня. currentNode TreeWalker инициализируется этим узлом, независимо от того, видим он или нет. Корень служит точкой остановки для методов обхода, которые перемещаются вверх по структуре документа, таких как parentNode и nextNode. Корень не должен быть null. |

### Возвращаемое значение

Новый созданный TreeWalker.

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../domexception/) | NOT_SUPPORTED_ERR: Вызывается, если указанный корень равен null. |

### См. также

* interface [ITreeWalker](../../../com.aspose.html.dom.traversal/itreewalker/)
* class [Node](../../node/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## CreateTreeWalker(Node, long) {#createtreewalker_1}

Создаёт новый TreeWalker для поддерева, корнем которого является указанный узел.

```java
public ITreeWalker CreateTreeWalker(Node root, long whatToShow)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| корень | Узел | узел, который будет служить корнем для TreeWalker. Флаги whatToShow и NodeFilter не учитываются при установке этого значения; любой тип узла будет принят в качестве корня. currentNode TreeWalker инициализируется этим узлом, независимо от того, видим он или нет. Корень служит точкой остановки для методов обхода, которые перемещаются вверх по структуре документа, таких как parentNode и nextNode. Корень не должен быть null. |
| whatToShow | Int64 | флаг указывает, какие типы узлов могут появляться в логическом представлении дерева, представляемого tree-walker. См. описание NodeFilter для набора возможных значений SHOW_. Эти флаги можно комбинировать с помощью OR. |

### Возвращаемое значение

Новый созданный TreeWalker.

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../domexception/) | NOT_SUPPORTED_ERR: Вызывается, если указанный корень равен null. |

### См. также

* interface [ITreeWalker](../../../com.aspose.html.dom.traversal/itreewalker/)
* class [Node](../../node/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## CreateTreeWalker(Node, long, INodeFilter) {#createtreewalker_2}

Создаёт новый TreeWalker для поддерева, корнем которого является указанный узел.

```java
public ITreeWalker CreateTreeWalker(Node root, long whatToShow, INodeFilter filter)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| корень | Узел | узел, который будет служить корнем для TreeWalker. Флаги whatToShow и NodeFilter не учитываются при установке этого значения; любой тип узла будет принят в качестве корня. currentNode TreeWalker инициализируется этим узлом, независимо от того, видим он или нет. Корень служит точкой остановки для методов обхода, которые перемещаются вверх по структуре документа, таких как parentNode и nextNode. Корень не должен быть null. |
| whatToShow | Int64 | флаг указывает, какие типы узлов могут появляться в логическом представлении дерева, представляемого tree-walker. См. описание NodeFilter для набора возможных значений SHOW_. Эти флаги можно комбинировать с помощью OR. |
| фильтр | INodeFilter | NodeFilter, используемый с этим TreeWalker, или null для указания отсутствия фильтра. |

### Возвращаемое значение

Новый созданный TreeWalker.

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../domexception/) | NOT_SUPPORTED_ERR: Вызывается, если указанный корень равен null. |

### См. также

* interface [ITreeWalker](../../../com.aspose.html.dom.traversal/itreewalker/)
* class [Node](../../node/)
* interface [INodeFilter](../../../com.aspose.html.dom.traversal/inodefilter/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
