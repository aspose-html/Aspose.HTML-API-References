---
title: "License فئة"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "com.aspose.html.License فئة. توفر طرقاً لترخيص المكوّن"
type: docs

url: /ar/java/com.aspose.html/license/
---
## License class

يوفر طرقًا لترخيص المكوّن.

```java
public class License
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [License](license/)() | ينشئ مثيلًا جديدًا لهذه الفئة. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [setLicense](../../com.aspose.html/license/setlicense/#setlicense)(Stream) | يرخّص المكوّن. |
| [setLicense](../../com.aspose.html/license/setlicense/#setlicense_1)(String) | يرخّص المكوّن. |

## أمثلة

في هذا المثال، سيتم محاولة العثور على ملف ترخيص باسم MyLicense.lic في المجلد الذي يحتوي على المكوّن، وفي المجلد الذي يحتوي على التجميع المستدعي، وفي مجلد التجميع الرئيسي، ثم في الموارد المدمجة للتجميع المستدعي.

```java
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");
```

ملف jar الخاص بالمكوّن:

```java
License license = new License();
license.setLicense("MyLicense.lic");
```

### انظر أيضًا

* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
