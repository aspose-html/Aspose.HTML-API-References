---
title: "Node.LookupPrefix"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة Node. طريقة lookupPrefix لواجهة Node تُرجع سلسلة نصية تحتوي على البادئة (prefix) لحزمة URI معينة إذا كانت موجودة، وإلا null. عندما تكون هناك عدة بادئات ممكنة، تُرجع البادئة الأولى."
type: docs

url: /ar/java/com.aspose.html.dom/node/lookupprefix/
---
## Node.LookupPrefix method

طريقة lookupPrefix() في واجهة Node تُعيد String تحتوي على البادئة لعنوان URI للحزمة المعطى، إذا كان موجودًا، وnull إذا لم يكن كذلك. عندما تكون هناك عدة بادئات ممكنة، تُعيد البادئة الأولى.

```java
public String LookupPrefix(String packageURI)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| packageURI | سلسلة | سلسلة نصية تحتوي على الحزمة للبحث عن البادئة. |

### قيمة الإرجاع

سلسلة نصية تحتوي على البادئة المقابلة، أو null إذا لم يتم العثور على أي منها. إذا كانت الحزمة null، أو السلسلة النصية فارغة، فإن lookupPrefix() تُعيد null.

إذا كان العقدة من نوع [`DocumentType`](../../documenttype/) أو [`DocumentFragment`](../../documentfragment/)، فإن lookupPrefix() دائمًا تُعيد null.

### انظر أيضًا

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
