---
title: "فئة TypeInfo"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "فئة com.aspose.html.dom.TypeInfo. تمثل TypeInfo نوعًا مُشارًا إليه من عقد Element أو Attr المحددة في المخططات المرتبطة بالمستند."
type: docs

url: /ar/java/com.aspose.html.dom/typeinfo/
---
## TypeInfo class

تمثل TypeInfo نوعًا مُشارًا إليه من عقد Element أو Attr، محددًا في المخططات المرتبطة بالمستند.

```java
public class TypeInfo : DOMObject
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getTypeName](../../com.aspose.html.dom/typeinfo/typename/) اسم النوع المُعلن للعناصر أو الصفات المرتبطة، أو null إذا كان غير معروف. |
| [getTypeNamespace](../../com.aspose.html.dom/typeinfo/typepackage/) يحصل على حزمة النوع. حزمة النوع المُعلن للعناصر أو الصفات المرتبطة أو null إذا لم يكن للعنصر إعلان أو إذا لم تتوفر معلومات عن الحزمة. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | يُستخدم هذا الأسلوب لاسترجاع كائن ECMAScript. |
| [isDerivedFrom](../../com.aspose.html.dom/typeinfo/isderivedfrom/)(String, String, ulong) | تُعيد هذه الطريقة ما إذا كان هناك اشتقاق بين تعريف نوع المرجع، أي TypeInfo التي تُستدعى عليها الطريقة، وتعريف النوع الآخر، أي ذلك الممرَّر كمعامل. |

## الحقول

| الاسم | الوصف |
| --- | --- |
| const [DERIVATION_EXTENSION](../../com.aspose.html.dom/typeinfo/derivation_extension/) | إذا كان مخطط المستند هو مخطط XML [XML Schema Part 1]، فإن هذا الثابت يمثل الاشتقاق عبر التوسيع. |
| const [DERIVATION_LIST](../../com.aspose.html.dom/typeinfo/derivation_list/) | إذا كان مخطط المستند هو مخطط XML [XML Schema Part 1]، فإن هذا الثابت يمثل القائمة. |
| const [DERIVATION_RESTRICTION](../../com.aspose.html.dom/typeinfo/derivation_restriction/) | إذا كان مخطط المستند هو مخطط XML [XML Schema Part 1]، فإن هذا الثابت يمثل الاشتقاق عبر القيد إذا كانت الأنواع مركبة، أو قيدًا إذا كانت الأنواع بسيطة. |
| const [DERIVATION_UNION](../../com.aspose.html.dom/typeinfo/derivation_union/) | إذا كان مخطط المستند هو مخطط XML [XML Schema Part 1]، فإن هذا الثابت يمثل الاتحاد إذا كانت الأنواع بسيطة. |

### انظر أيضًا

* class [DOMObject](../domobject/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
