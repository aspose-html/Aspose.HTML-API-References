---
title: "IWindow.Opener"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "خاصية IWindow. يجب أن تُعيد سمة IDL opener على كائن Window عند القراءة كائن WindowProxy لسياق التصفح الذي تم منه إنشاء سياق التصفح الحالي (سياق التصفح المفتوح) إذا كان موجودًا وما زال متاحًا ولم يتخلَ سياق التصفح الحالي عن مُفتَحه، وإلا تُعيد null. عند الكتابة، إذا كانت القيمة الجديدة null فإن سياق التصفح الحالي يجب أن يتخلى عن مُفتَحه؛ إذا كانت القيمة الجديدة أي شيء آخر يجب على وكيل المستخدم استدعاء الطريقة الداخلية DefineOwnProperty لكائن Window مع تمرير اسم الخاصية opener كمفتاح الخاصية ووصف الخاصية Property Descriptor  Value القيمة Writable true Enumerable true Configurable true كـ وصف الخاصية حيث تكون القيمة هي القيمة الجديدة."
type: docs

url: /ar/java/com.aspose.html.window/iwindow/opener/
---
## IWindow.Opener property

يجب على سمة opener IDL في كائن Window، عند القراءة، إرجاع كائن WindowProxy لسياق التصفح الذي تم إنشاء سياق التصفح الحالي منه (سياق التصفح المفتاح)، إذا كان موجودًا، وإذا كان لا يزال متاحًا، وإذا لم يتخلَّ سياق التصفح الحالي عن المفتاح الخاص به؛ وإلا، يجب إرجاع null. عند الكتابة، إذا كانت القيمة الجديدة null يجب على سياق التصفح الحالي أن يتخلى عن المفتاح الخاص به؛ إذا كانت القيمة الجديدة أي شيء آخر يجب على وكيل المستخدم استدعاء الطريقة الداخلية [[DefineOwnProperty]] لكائن Window، مع تمرير اسم السمة "opener" كمفتاح السمة، ووصف الخاصية { [[Value]]: value, [[Writable]]: true, [[Enumerable]]: true, [[Configurable]]: true } كوصف الخاصية، حيث value هي القيمة الجديدة.

```java
public IWindow Opener { get; }
```

### Property Value

المفتاح.

### انظر أيضًا

* interface [IWindow](../)
* package [com.aspose.html.window](../../../com.aspose.html.window/)
* package [Aspose.HTML](../../../)
