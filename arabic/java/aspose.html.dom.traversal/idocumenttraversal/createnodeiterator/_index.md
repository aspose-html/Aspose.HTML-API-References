---
title: "IDocumentTraversal.CreateNodeIterator"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "IDocumentTraversal method. Create a new NodeIterator over the subtree rooted at the specified node"
type: docs

url: /ar/java/com.aspose.html.dom.traversal/idocumenttraversal/createnodeiterator/
---
## CreateNodeIterator(Node) {#createnodeiterator}

إنشاء NodeIterator جديد على الشجرة الفرعية التي جذورها العقدة المحددة.

```java
public INodeIterator CreateNodeIterator(Node root)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجذر | Node | node which will be iterated together with its children. The iterator is initially positioned just before this node. The whatToShow flags and the filter, if any, are not considered when setting this position. The root must not be null. |

### قيمة الإرجاع

The newly created NodeIterator.

### استثناءات

| استثناء | شرط |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: يُرفع إذا كان الجذر المحدد فارغًا. |

### انظر أيضًا

* interface [INodeIterator](../../inodeiterator/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [IDocumentTraversal](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)

---

## CreateNodeIterator(Node, long) {#createnodeiterator_1}

إنشاء NodeIterator جديد على الشجرة الفرعية التي جذورها العقدة المحددة.

```java
public INodeIterator CreateNodeIterator(Node root, long whatToShow)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجذر | Node | node which will be iterated together with its children. The iterator is initially positioned just before this node. The whatToShow flags and the filter, if any, are not considered when setting this position. The root must not be null. |
| whatToShow | Int64 | العلم يحدد أنواع العقد التي قد تظهر في العرض المنطقي للشجرة التي يقدمها المتكرر. راجع وصف NodeFilter للحصول على مجموعة القيم الممكنة لـ SHOW_. يمكن دمج هذه العلامات باستخدام OR. |

### قيمة الإرجاع

The newly created NodeIterator.

### استثناءات

| استثناء | شرط |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: يُرفع إذا كان الجذر المحدد فارغًا. |

### انظر أيضًا

* interface [INodeIterator](../../inodeiterator/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [IDocumentTraversal](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)

---

## CreateNodeIterator(Node, long, INodeFilter) {#createnodeiterator_2}

إنشاء NodeIterator جديد على الشجرة الفرعية التي جذورها العقدة المحددة.

```java
public INodeIterator CreateNodeIterator(Node root, long whatToShow, INodeFilter filter)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجذر | Node | node which will be iterated together with its children. The iterator is initially positioned just before this node. The whatToShow flags and the filter, if any, are not considered when setting this position. The root must not be null. |
| whatToShow | Int64 | العلم يحدد أنواع العقد التي قد تظهر في العرض المنطقي للشجرة التي يقدمها المتكرر. راجع وصف NodeFilter للحصول على مجموعة القيم الممكنة لـ SHOW_. يمكن دمج هذه العلامات باستخدام OR. |
| مرشح | INodeFilter | NodeFilter لاستخدامه مع هذا TreeWalker، أو null للإشارة إلى عدم وجود مرشح. |

### قيمة الإرجاع

The newly created NodeIterator.

### استثناءات

| استثناء | شرط |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: يُرفع إذا كان الجذر المحدد فارغًا. |

### انظر أيضًا

* interface [INodeIterator](../../inodeiterator/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [INodeFilter](../../inodefilter/)
* interface [IDocumentTraversal](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)
