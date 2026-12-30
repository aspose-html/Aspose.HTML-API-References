---
title: "فئة Metered"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "فئة com.aspose.html.Metered. توفر طرقًا لتعيين المفتاح المقيس"
type: docs

url: /ar/java/com.aspose.html/metered/
---
## Metered class

يوفر طرقًا لتعيين المفتاح المقاس.

```java
public class Metered
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Metered](metered/)() | ينشئ مثيلًا جديدًا لهذه الفئة. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [setMeteredKey](../../com.aspose.html/metered/setmeteredkey/)(String, String) | يضبط المفتاح العام والخاص للترخيص القائم على الاستهلاك. إذا قمت بشراء ترخيص مستهلك، عند بدء التطبيق يجب استدعاء هذه الواجهة البرمجية، عادةً يكون ذلك كافيًا. ومع ذلك، إذا فشل دائمًا في رفع بيانات الاستهلاك وتجاوز 24 ساعة، سيتم تعيين الترخيص إلى حالة التقييم؛ لتجنب ذلك، يجب عليك فحص حالة الترخيص بانتظام، إذا كانت في حالة التقييم، استدعِ هذه الواجهة البرمجية مرة أخرى. |
| static [GetConsumptionCredit](../../com.aspose.html/metered/getconsumptioncredit/)() | يحصل على رصيد الاستهلاك |
| static [GetConsumptionQuantity](../../com.aspose.html/metered/getconsumptionquantity/)() | يحصل على حجم ملف الاستهلاك |
| static [IsMeteredLicensed](../../com.aspose.html/metered/ismeteredlicensed/)() | تحقق مما إذا كان الترخيص القائم على الاستهلاك مُفعلًا |

## أمثلة

في هذا المثال، سيتم محاولة ضبط المفتاح العام والخاص للترخيص القائم على الاستهلاك

```java
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

ملف jar الخاص بالمكوّن:

```java
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### انظر أيضًا

* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
