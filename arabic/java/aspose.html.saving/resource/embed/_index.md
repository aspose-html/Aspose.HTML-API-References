---
title: "Resource.Embed"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة Resource. تُدمج هذا المورد داخل العنصر الأب عن طريق ترميزه كـ Base64. سيتم كتابة نتيجة الترميز إلى OutputUrl."
type: docs

url: /ar/java/com.aspose.html.saving/resource/embed/
---
## Resource.Embed method

تدمج هذا المورد داخل العنصر الأب عن طريق ترميزه كـ Base64. سيتم كتابة نتيجة الترميز إلى [`OutputUrl`](../outputurl/).

```java
public Resource Embed(ResourceHandlingContext context)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| السياق | ResourceHandlingContext | سياق معالجة المورد. |

### قيمة الإرجاع

هذا المورد لتتمكن من ربط الاستدعاءات.

### استثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | يُرفع إذا لم يكن هناك [`ParentResource`](../../resourcehandlingcontext/parentresource/) لأنه لا يوجد مكان لتضمين النتيجة. |

### انظر أيضًا

* class [ResourceHandlingContext](../../resourcehandlingcontext/)
* class [Resource](../)
* package [com.aspose.html.saving](../../../com.aspose.html.saving/)
* package [Aspose.HTML](../../../)
