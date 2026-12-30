---
title: "INodeIterator.NextNode"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة INodeIterator. تُرجع العقدة التالية في المجموعة وتُحرك موضع المُتكرر في المجموعة. بعد إنشاء NodeIterator، الاستدعاء الأول لـ nextNode يُرجع العقدة الأولى في المجموعة."
type: docs

url: /ar/java/com.aspose.html.dom.traversal/inodeiterator/nextnode/
---
## INodeIterator.NextNode method

يرجع العقدة التالية في المجموعة ويُقدِّم موضع المتكرر في المجموعة. بعد إنشاء NodeIterator، تُعيد الاستدعاءة الأولى لـ nextNode() العقدة الأولى في المجموعة.

```java
public Node NextNode()
```

### قيمة الإرجاع

العقدة التالية في المجموعة التي يتم تكرارها، أو null إذا لم يتبق أي أعضاء في تلك المجموعة.

### استثناءات

| استثناء | شرط |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | INVALID_STATE_ERR: يُرفع إذا تم استدعاء هذه الطريقة بعد استدعاء طريقة detach. |

### انظر أيضًا

* class [Node](../../../com.aspose.html.dom/node/)
* interface [INodeIterator](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)
