---
title: "EventTarget.DispatchEvent"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة EventTarget. تُرسل حدثًا إلى EventTarget المحدد بشكل متزامن، مستدعية مستمعي الأحداث المتأثرين بالترتيب المناسب. تُطبق قواعد معالجة الأحداث العادية بما في ذلك مرحلة الالتقاط والفقاعة الاختيارية أيضًا على الأحداث التي تُرسل يدويًا باستخدام dispatchEvent"
type: docs

url: /ar/java/com.aspose.html.dom/eventtarget/dispatchevent/
---
## EventTarget.DispatchEvent method

تُرسل حدثًا إلى [`EventTarget`](../../../com.aspose.html.dom.events/ieventtarget/)، (متزامنًا) مستدعية مستمعي الأحداث المتأثرين بالترتيب المناسب. تُطبق قواعد معالجة الأحداث العادية (بما في ذلك مرحلة الالتقاط والفقاعة الاختيارية) أيضًا على الأحداث التي تُرسل يدويًا باستخدام [`dispatchEvent()`](../../../com.aspose.html.dom.events/ieventtarget/dispatchevent/).

```java
public bool DispatchEvent(Event @event)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| حدث | الحدث | يحدد نوع الحدث والسلوك والمعلومات السياقية التي ستُستخدم في معالجة الحدث. |

### قيمة الإرجاع

قيمة الإرجاع تشير ما إذا كان أي من المستمعين الذين عالجوا الحدث قد تم استدعاؤه. إذا تم استدعاؤه تكون القيمة false، وإلا تكون القيمة true.

### استثناءات

| استثناء | شرط |
| --- | --- |
| [dOMException](../../domexception/) |  |

## ملاحظات

الأحداث المرسلة بهذه الطريقة ستحافظ على سلوك التقاط والفقاعات نفسه كما في الأحداث المرسلة مباشرةً من قبل التنفيذ. هدف الحدث هو العنصر الذي يتم استدعاؤه.

### انظر أيضًا

* class [Event](../../../com.aspose.html.dom.events/event/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
