---
title: "ResourceHandler.HandleResourceReference"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة ResourceHandler. هذه الطريقة مسؤولة عن معالجة مرجع المورد. يمكنك في هذه الطريقة تحديد الشكل الذي سيظهر به المرجع إلى المورد الجاري معالجته."
type: docs

url: /ar/java/com.aspose.html.saving.resourcehandlers/resourcehandler/handleresourcereference/
---
## ResourceHandler.HandleResourceReference method

هذه الطريقة مسؤولة عن معالجة مرجع المورد. في هذه الطريقة، يمكنك تحديد الشكل الذي سيظهر به المرجع إلى المورد الذي يتم معالجته.

```java
public String HandleResourceReference(Resource resource, ResourceHandlingContext context)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| resource | Resource | الـ[`Resource`](../../../com.aspose.html.saving/resource/) الذي سيتم معالجته. |
| السياق | ResourceHandlingContext | سياق معالجة المورد. |

### قيمة الإرجاع

سلسلة نصية سيتم كتابتها إلى المورد الأب وتمثل مرجعاً للمورد الذي يتم معالجته حالياً.

### استثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | يتم رفع الاستثناء إذا كان [`OutputUrl`](../../../com.aspose.html.saving/resource/outputurl/) يساوي `null` وكان [`Status`](../../../com.aspose.html.saving/resource/status/) هو Saved. يجب تحديد [`OutputUrl`](../../../com.aspose.html.saving/resource/outputurl/) للمورد المحفوظ لأنه وإلا سيكون من المستحيل تحديد المرجع الصحيح في الموارد التي تشير إلى هذا المورد. |

### انظر أيضًا

* class [Resource](../../../com.aspose.html.saving/resource/)
* class [ResourceHandlingContext](../../../com.aspose.html.saving/resourcehandlingcontext/)
* class [ResourceHandler](../)
* package [com.aspose.html.saving.ResourceHandlers](../../../com.aspose.html.saving.resourcehandlers/)
* package [Aspose.HTML](../../../)
