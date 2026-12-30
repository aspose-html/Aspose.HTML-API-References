---
title: "IStyleSheet.ParentStyleSheet"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "خاصية IStyleSheet. للغات ورق الأنماط التي تدعم مفهوم تضمين ورقة الأنماط تمثل هذه السمة ورقة الأنماط المتضمنة إذا وجدت. إذا كانت ورقة الأنماط ورقة أنماط عليا أو إذا كانت لغة ورقة الأنماط لا تدعم التضمين، تكون قيمة هذه السمة null."
type: docs

url: /ar/java/com.aspose.html.dom.css/istylesheet/parentstylesheet/
---
## IStyleSheet.ParentStyleSheet property

للغات ورق الأنماط التي تدعم مفهوم تضمين ورقة الأنماط، تمثل هذه السمة ورقة الأنماط المتضمنة إذا وجدت. إذا كانت ورقة الأنماط ورقة أنماط عليا، أو إذا كانت لغة ورقة الأنماط لا تدعم التضمين، تكون قيمة هذه السمة null.

```java
public IStyleSheet ParentStyleSheet { get; }
```

### Property Value

يجب أن تُعيد خاصية parentStyleSheet ورقة الأنماط CSS الأصلية [`CSS style sheet`](../../icssstylesheet/).

## ملاحظات

تُعيد هذه الخاصية null إذا كانت ورقة الأنماط الحالية ورقة أنماط عليا أو إذا لم يكن تضمين ورقة الأنماط مدعومًا.

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

المرجع

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-stylesheet-parentstylesheet](https://drafts.csswg.org/cssom/#dom-stylesheet-parentstylesheet) – The CSSOM definition.

### انظر أيضًا

* interface [IStyleSheet](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
