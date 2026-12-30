---
title: "واجهة ICSSValueList"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "واجهة com.aspose.html.dom.css.ICSSValueList. تُشتق واجهة CSSValueList من واجهة CSSValue وتوفر تجريدًا لمجموعة مرتبة من قيم CSS."
type: docs

url: /ar/java/com.aspose.html.dom.css/icssvaluelist/
---
## ICSSValueList interface

تُشتق واجهة CSSValueList من واجهة [`CSSValue`](../cssvalue/) وتوفر تجريدًا لمجموعة مرتبة من قيم CSS.

بعض الخصائص تسمح بقائمة فارغة في صيغتها. في هذه الحالة، تتخذ هذه الخصائص المعرف none. لذا، تعني القائمة الفارغة أن الخاصية لها القيمة none.

العناصر في CSSValueList يمكن الوصول إليها عبر فهرس عددي، يبدأ من 0.

```java
public interface ICSSValueList
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getItem](../../com.aspose.html.dom.css/icssvaluelist/item/) تُستخدم هذه الطريقة لاسترجاع CSSValue حسب الفهرس الترتيبي. يمثل الترتيب في هذه المجموعة ترتيب القيم في خاصية نمط CSS. إذا كان الفهرس أكبر من أو يساوي عدد القيم في القائمة، تُعيد هذه القيمة null. |
| [getLength](../../com.aspose.html.dom.css/icssvaluelist/length/) تمثل الخاصية للقراءة فقط length في واجهة CSSValueList عدد CSSValues في القائمة. النطاق القابل للقيم الصحيحة للفهارس هو من 0 إلى length-1 شاملًا. |

## ملاحظات

كان هذا الواجهة جزءًا من محاولة لإنشاء نموذج كائن CSS مكتوب بنوع. تم التخلي عن هذه المحاولة، ومعظم المتصفحات لا تنفذها.

لتحقيق هدفك، يمكنك استخدام:

النموذج غير المكتوب بنوع [CSS Object Model](https://drafts.csswg.org/cssom/)، مدعوم على نطاق واسع، أو الـ[CSS Typed Object Model API](https://drafts.css-houdini.org/css-typed-om/#stylevalue-objects)، أقل دعمًا ويُعتبر تجريبيًا.

### انظر أيضًا

* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
