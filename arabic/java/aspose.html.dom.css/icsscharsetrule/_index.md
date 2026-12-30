---
title: "واجهة ICSSCharsetRule"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "واجهة com.aspose.html.dom.css.ICSSCharsetRule. تمثل واجهة CSSCharsetRule قاعدة مجموعة أحرف في ورقة أنماط CSS. لا يؤثر قيمة سمة الترميز (encoding) على ترميز بيانات النص في كائنات DOM؛ هذا الترميز دائمًا UTF-16. بعد تحميل ورقة الأنماط تصبح قيمة سمة الترميز هي القيمة الموجودة في قاعدة charset. إذا لم يكن هناك charset في المستند الأصلي فلن تُنشأ أي CSSCharsetRule. قد تُستخدم قيمة سمة الترميز أيضًا كإشارة للترميز المستخدم عند تسلسل ورقة الأنماط."
type: docs

url: /ar/java/com.aspose.html.dom.css/icsscharsetrule/
---
## ICSSCharsetRule interface

تمثل واجهة CSSCharsetRule قاعدة @charset في ورقة أنماط CSS. قيمة خاصية الترميز لا تؤثر على ترميز بيانات النص في كائنات DOM؛ هذا الترميز دائمًا UTF-16. بعد تحميل ورقة الأنماط، تكون قيمة خاصية الترميز هي القيمة الموجودة في قاعدة @charset. إذا لم توجد قاعدة @charset في المستند الأصلي، فلن يتم إنشاء CSSCharsetRule. قد تُستخدم قيمة خاصية الترميز أيضًا كإشارة للترميز المستخدم عند تسلسل ورقة الأنماط.

```java
public interface ICSSCharsetRule : ICSSRule
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
[getEncoding]
[setEncoding] The encoding information associated with the current stylesheet used in this @charset rule. |

### انظر أيضًا

* interface [ICSSRule](../icssrule/)
* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
