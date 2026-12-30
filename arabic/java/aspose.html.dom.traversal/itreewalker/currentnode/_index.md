---
title: "ITreeWalker.CurrentNode"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "خاصية ITreeWalker. العقدة التي يقع فيها TreeWalker حاليًا. قد تتسبب التعديلات على شجرة DOM في عدم قبول العقدة الحالية من قبل الفلتر المرتبط بـ TreeWalker. يمكن أيضًا تعيين currentNode صراحةً إلى أي عقدة سواء كانت ضمن الشجرة الفرعية المحددة بواسطة العقدة الجذرية أو لا، أو ما إذا كانت ستُقبل بواسطة الفلتر وعلامات whatToShow. يستمر التجوال بالنسبة إلى currentNode حتى وإن لم تكن جزءًا من العرض الحالي عن طريق تطبيق الفلاتر في الاتجاه المطلوب؛ إذا لم يكن أي تجوال ممكن لا يتم تغيير currentNode."
type: docs

url: /ar/java/com.aspose.html.dom.traversal/itreewalker/currentnode/
---
## ITreeWalker.CurrentNode property

The node at which the TreeWalker is currently positioned. Alterations to the DOM tree may cause the current node to no longer be accepted by the TreeWalker's associated filter. currentNode may also be explicitly set to any node, whether or not it is within the subtree specified by the root node or would be accepted by the filter and whatToShow flags. Further traversal occurs relative to currentNode even if it is not part of the current view, by applying the filters in the requested direction; if no traversal is possible, currentNode is not changed.

```java
public Node CurrentNode { get; set; }
```

### Property Value

The current node.

### استثناءات

| استثناء | شرط |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: Raised if an attempt is made to set currentNode to null. |

### انظر أيضًا

* class [Node](../../../com.aspose.html.dom/node/)
* interface [ITreeWalker](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)
