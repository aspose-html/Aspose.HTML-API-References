---
title: "IDocumentEvent.CreateEvent"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة IDocumentEvent. تُستخدم طريقة createEvent في إنشاء الأحداث عندما يكون من غير الملائم أو غير الضروري للمستخدم إنشاء حدث بنفسه."
type: docs

url: /ar/java/com.aspose.html.dom.events/idocumentevent/createevent/
---
## IDocumentEvent.CreateEvent method

طريقة createEvent تُستخدم لإنشاء الأحداث عندما يكون من غير المناسب أو غير الضروري للمستخدم إنشاء الحدث بنفسه.

```java
public Event CreateEvent(String eventType)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| eventType | سلسلة | معامل eventType يحدد نوع الواجهة التي سيتم إنشاؤها. إذا كانت الواجهة المحددة مدعومة من قبل التنفيذ، ستُعيد هذه الطريقة كائنًا جديدًا من نوع الواجهة المطلوبة. إذا كان من المقرر إرسال الواجهة عبر الطريقة، يجب استدعاء الطريقة المناسبة بعد الإنشاء لتهيئة القيم. تُستخدم الطريقة في إنشاء ... عندما يكون من غير الملائم أو غير الضروري للمستخدم إنشاءها بنفسه. في الحالات التي تكون فيها تنفيذية المقدمة غير كافية، قد يزود المستخدمون تنفيذاتهم الخاصة للاستخدام مع الطريقة. |

### قيمة الإرجاع

يعيد الحدث الذي تم إنشاؤه حديثًا من النوع المحدد.

### استثناءات

| استثناء | شرط |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: يُرفع إذا كان التنفيذ لا يدعم نوع الواجهة المطلوبة. |

### انظر أيضًا

* class [Event](../../event/)
* interface [IDocumentEvent](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
