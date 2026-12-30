---
title: "HTMLTableElement.DeleteRow"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "HTMLTableElement طريقة. حذف صف جدول"
type: docs

url: /ar/java/com.aspose.html/htmltableelement/deleterow/
---
## HTMLTableElement.DeleteRow method

احذف صفًا من الجدول.

```java
public void DeleteRow(int index)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| index | Int32 | فهرس الصف المراد حذفه. يبدأ هذا الفهرس من 0 وهو نسبي لترتيب المنطق (ليس ترتيب المستند) لجميع الصفوف الموجودة داخل الجدول. إذا كان الفهرس -1 يتم حذف آخر صف في الجدول. |

### استثناءات

| استثناء | شرط |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | INDEX_SIZE_ERR: يُرفع إذا كان الفهرس المحدد أكبر من أو يساوي عدد الصفوف أو إذا كان الفهرس رقمًا سالبًا غير -1. @version DOM Level 2 |

### انظر أيضًا

* class [HTMLTableElement](../)
* package [com.aspose.html](../../../com.aspose.html/)
* package [Aspose.HTML](../../../)
