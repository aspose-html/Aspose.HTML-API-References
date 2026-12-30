---
title: "واجهة IBlob"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "واجهة com.aspose.html.io.IBlob. كائن Blob يشير إلى تسلسل بايتات وله سمة size التي تمثل إجمالي عدد البايتات في التسلسل وسمة type التي هي سلسلة نصية مشفرة بـ ASCII بأحرف صغيرة تمثل نوع الوسائط للتسلسل."
type: docs

url: /ar/java/com.aspose.html.io/iblob/
---
## IBlob interface

كائن Blob يشير إلى تسلسل بايتات، وله سمة الحجم التي تمثل إجمالي عدد البايتات في التسلسل، وسمة النوع التي هي سلسلة مشفرة بـ ASCII بحروف صغيرة تمثل نوع الوسائط للتسلسل.

```java
public interface IBlob
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getSize](../../com.aspose.html.io/iblob/size/) يُرجع حجم تسلسل البايتات عددًا من البايتات. عند الحصول عليه، يجب على وكلاء المستخدم المتوافقين إرجاع إجمالي عدد البايتات التي يمكن قراءتها بواسطة كائن FileReader أو FileReaderSync، أو 0 إذا لم يحتوي Blob على بايتات للقراءة. |
| [getType](../../com.aspose.html.io/iblob/type/) السلسلة المشفرة بـ ASCII بأحرف صغيرة التي تمثل نوع وسائط الـ Blob. عند الحصول عليها، يجب على وكلاء المستخدم إرجاع نوع الـ Blob كسلسلة مشفرة بـ ASCII بأحرف صغيرة، بحيث عندما تُحوَّل إلى تسلسل بايتات تكون نوع MIME قابلًا للتحليل، أو السلسلة الفارغة – 0 بايت – إذا تعذر تحديد النوع. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [slice](../../com.aspose.html.io/iblob/slice/)(ulong, ulong, String) | يرجع كائن Blob جديد يحتوي على بايتات تتراوح من المعامل الاختياري start حتى قبل المعامل الاختياري end، ومع سمة type التي تكون قيمة المعامل الاختياري contentType. |

### انظر أيضًا

* package [com.aspose.html.io](../../com.aspose.html.io/)
* package [Aspose.HTML](../../)
