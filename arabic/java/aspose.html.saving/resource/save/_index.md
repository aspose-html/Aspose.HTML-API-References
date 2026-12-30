---
title: "Resource.Save"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة Resource. تحفظ المورد إلى الدفق المقدم."
type: docs

url: /ar/java/com.aspose.html.saving/resource/save/
---
## Resource.Save method

يحفظ المورد إلى الدفق المقدم.

```java
public Resource Save(Stream stream, ResourceHandlingContext context)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | الدفق الذي سيُحفظ فيه المورد. |
| السياق | ResourceHandlingContext | سياق معالجة المورد. |

### قيمة الإرجاع

هذا المورد لتتمكن من ربط الاستدعاءات.

### استثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | يُرفع إذا كان [`OutputUrl`](../outputurl/) `null`. يجب تحديد [`OutputUrl`](../outputurl/) قبل حفظ المورد لأنه وإلا سيكون من المستحيل تحديد المرجع الصحيح في الموارد التي تشير إلى هذا المورد. |

### انظر أيضًا

* class [ResourceHandlingContext](../../resourcehandlingcontext/)
* class [Resource](../)
* package [com.aspose.html.saving](../../../com.aspose.html.saving/)
* package [Aspose.HTML](../../../)
