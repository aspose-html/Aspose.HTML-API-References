---
title: "IXPathResult.IterateNext"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة IXPathResult. تتكرر وتعيد العقدة التالية من مجموعة العقد أو null إذا لم تتبق أي عقد."
type: docs

url: /ar/java/com.aspose.html.dom.xpath/ixpathresult/iteratenext/
---
## IXPathResult.IterateNext method

يتكرر ويعيد العقدة التالية من مجموعة العقد أو `null` إذا لم يتبق أي عقد.

```java
public Node IterateNext()
```

### قيمة الإرجاع

يعيد العقدة التالية.

### استثناءات

| استثناء | شرط |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | TYPE_ERR: يُرفع إذا لم يكن `resultType` من نوع `UnorderedNodeIterator` أو `OrderedNodeIterator`. |
| [dOMException](../../../com.aspose.html.dom/domexception/) | INVALID_STATE_ERR: تم تعديل المستند منذ إرجاع النتيجة. |

### انظر أيضًا

* class [Node](../../../com.aspose.html.dom/node/)
* interface [IXPathResult](../)
* package [com.aspose.html.dom.xpath](../../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../../)
