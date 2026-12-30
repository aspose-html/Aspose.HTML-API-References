---
title: "IStyleSheet.OwnerNode"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "خاصية IStyleSheet. العقدة التي تربط ورقة الأنماط هذه بالمستند. بالنسبة إلى HTML قد تكون العنصر LINK أو STYLE المقابل. بالنسبة إلى XML قد تكون تعليمات المعالجة (processing instruction) للربط. بالنسبة لورقات الأنماط التي تُضمّنها ورقات أنماط أخرى تكون قيمة هذه السمة null"
type: docs

url: /ar/java/com.aspose.html.dom.css/istylesheet/ownernode/
---
## IStyleSheet.OwnerNode property

العقدة التي تربط ورقة الأنماط هذه بالمستند. بالنسبة إلى HTML، قد تكون العنصر LINK أو STYLE المقابل. بالنسبة إلى XML، قد تكون تعليمات المعالجة للربط. بالنسبة لورقات الأنماط التي تُضمّنها ورقات أنماط أخرى، تكون قيمة هذه السمة null.

```java
public Node OwnerNode { get; }
```

### Property Value

يجب أن تُعيد سمة ownerNode العقدة المالكة.

## ملاحظات

بالنسبة لورقات الأنماط التي تُضمّنها ورقات أنماط أخرى، مثل @import، تكون قيمة هذه الخاصية null.

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

المرجع

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-stylesheet-ownernode](https://drafts.csswg.org/cssom/#dom-stylesheet-ownernode) – The CSSOM definition.

### انظر أيضًا

* class [Node](../../../com.aspose.html.dom/node/)
* interface [IStyleSheet](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
