---
title: "واجهة IElementTraversal"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "واجهة com.aspose.html.dom.traversal.IElementTraversal. واجهة ElementTraversal هي مجموعة من الخصائص للقراءة فقط تسمح للمؤلف بالتنقل بسهولة بين العناصر في المستند. في تطبيقات Element Traversal المتوافقة، يجب أن جميع الكائنات التي تنفذ Element تنفذ أيضًا واجهة ElementTraversal"
type: docs

url: /ar/java/com.aspose.html.dom.traversal/ielementtraversal/
---
## IElementTraversal interface

واجهة ElementTraversal هي مجموعة من السمات للقراءة فقط تسمح للمؤلف بالتنقل بسهولة بين العناصر في المستند. في التطبيقات المتوافقة مع Element Traversal، يجب على جميع الكائنات التي تُنفّذ Element أن تُنفّذ أيضًا واجهة ElementTraversal.

```java
public interface IElementTraversal
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getChildElementCount](../../com.aspose.html.dom.traversal/ielementtraversal/childelementcount/) تُرجع العدد الحالي لعُقَد العناصر التي هي أبناء لهذا العنصر. 0 إذا لم يكن لهذا العنصر أي عقد فرعية من النوع nodeType 1. |
| [getFirstElementChild](../../com.aspose.html.dom.traversal/ielementtraversal/firstelementchild/) تُرجع أول عقدة عنصر فرعي لهذا العنصر. null إذا لم يكن لهذا العنصر أي عناصر فرعية. |
| [getLastElementChild](../../com.aspose.html.dom.traversal/ielementtraversal/lastelementchild/) تُرجع آخر عقدة عنصر فرعي لهذا العنصر. null إذا لم يكن لهذا العنصر أي عناصر فرعية. |
| [getNextElementSibling](../../com.aspose.html.dom.traversal/ielementtraversal/nextelementsibling/) تُرجع عقدة العنصر الشقيقة التالية لهذا العنصر. null إذا لم يكن لهذا العنصر أي عقد شقيقة من العنصر تأتي بعده في شجرة المستند. |
| [getPreviousElementSibling](../../com.aspose.html.dom.traversal/ielementtraversal/previouselementsibling/) تُرجع عقدة العنصر الشقيقة السابقة لهذا العنصر. null إذا لم يكن لهذا العنصر أي عقد شقيقة من العنصر تأتي قبله في شجرة المستند. |

### انظر أيضًا

* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
