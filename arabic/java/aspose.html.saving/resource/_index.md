---
title: "فئة Resource"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "الفئة com.aspose.html.saving.Resource. تصف هذه الفئة موردًا وتوفر طرقًا لمعالجته"
type: docs

url: /ar/java/com.aspose.html.saving/resource/
---
## Resource class

تصف هذه الفئة موردًا وتوفر طرقًا لمعالجته.

```java
public class Resource
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getMimeType](../../com.aspose.html.saving/resource/mimetype/) يُرجع الـ[`MimeType`](../../com.aspose.html/mimetype/) لهذا المورد. يمكن أن يكون `null` إذا لم يُعثر على المورد. |
| [getOriginalReference](../../com.aspose.html.saving/resource/originalreference/) يُرجع سلسلة نصية تحتوي على المرجع الأصلي لهذا المورد. |
| [getOriginalUrl](../../com.aspose.html.saving/resource/originalurl/) يُرجع عنوان URL يُشير إلى مكان وجود هذا المورد. |
[getOutputUrl]
[setOutputUrl] Gets or sets the URL indicating where the resource will be located after processing. |
| [getStatus](../../com.aspose.html.saving/resource/status/) يُرجع الحالة الحالية للمورد. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [embed](../../com.aspose.html.saving/resource/embed/)(ResourceHandlingContext) | يضمّن هذا المورد داخل العنصر الأب عن طريق ترميزه كـBase64. سيتم كتابة نتيجة الترميز إلى [`OutputUrl`](./outputurl/). |
| [save](../../com.aspose.html.saving/resource/save/)(Stream, ResourceHandlingContext) | يحفظ المورد إلى الدفق المقدم. |
| [withOutputUrl](../../com.aspose.html.saving/resource/withoutputurl/)(Url) | يحدد عنوان URL الجديد الذي يُشير إلى مكان وجود المورد بعد المعالجة. |

### انظر أيضًا

* package [com.aspose.html.saving](../../com.aspose.html.saving/)
* package [Aspose.HTML](../../)
