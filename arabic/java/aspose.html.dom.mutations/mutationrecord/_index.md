---
title: "فئة MutationRecord"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "الفئة com.aspose.html.dom.mutations.MutationRecord. يمثل MutationRecord تغيّر DOM فردي. وهو الكائن الذي يُمرّر إلى MutationObservers MutationCallback"
type: docs

url: /ar/java/com.aspose.html.dom.mutations/mutationrecord/
---
## MutationRecord class

يمثّل MutationRecord تغيّر DOM فردي. وهو الكائن الذي يُمرّر إلى [`MutationObserver`](../mutationobserver/)'s [`MutationCallback`](../mutationcallback/).

```java
public class MutationRecord : DOMObject
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getAddedNodes](../../com.aspose.html.dom.mutations/mutationrecord/addednodes/) إرجاع العقد المضافة. |
| [getAttributeName](../../com.aspose.html.dom.mutations/mutationrecord/attributename/) يُعيد الاسم المحلي للخاصية المتغيّرة، وإلا null. |
| [getAttributeNamespace](../../com.aspose.html.dom.mutations/mutationrecord/attributepackage/) يُعيد الحزمة للخاصية المتغيّرة، وإلا null. |
| [getNextSibling](../../com.aspose.html.dom.mutations/mutationrecord/nextsibling/) إرجاع الأخ التالي للعقد المضافة أو المُزالة، أو null. |
| [getOldValue](../../com.aspose.html.dom.mutations/mutationrecord/oldvalue/) قيمة الإرجاع تعتمد على النوع. بالنسبة لـ "attributes"، تكون قيمة الخاصية المتغيّرة قبل التغيير. بالنسبة لـ "characterData"، تكون بيانات العقدة المتغيّرة قبل التغيير. بالنسبة لـ "childList"، تكون null. |
| [getPreviousSibling](../../com.aspose.html.dom.mutations/mutationrecord/previoussibling/) يُعيد الأخ السابق للعقد المضافة أو المُزالة، أو null. |
| [getRemovedNodes](../../com.aspose.html.dom.mutations/mutationrecord/removednodes/) إرجاع العقد التي تمت إزالتها. |
| [getTarget](../../com.aspose.html.dom.mutations/mutationrecord/target/) يُرجِع العقدة التي تأثرت بالتغيير، حسب النوع. بالنسبة لـ "attributes"، تكون العنصر الذي تغيرت صفةه. بالنسبة لـ "characterData"، تكون عقدة CharacterData. بالنسبة لـ "childList"، تكون العقدة التي تغير أطفالها. |
| [getType](../../com.aspose.html.dom.mutations/mutationrecord/type/) يُرجِع "attributes" إذا كان تعديلًا على صفة، "characterData" إذا كان تعديلًا على عقدة CharacterData و "childList" إذا كان تعديلًا على شجرة العقد. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | يُستخدم هذا الأسلوب لاسترجاع كائن ECMAScript. |

### انظر أيضًا

* class [DOMObject](../../com.aspose.html.dom/domobject/)
* package [com.aspose.html.dom.mutations](../../com.aspose.html.dom.mutations/)
* package [Aspose.HTML](../../)
