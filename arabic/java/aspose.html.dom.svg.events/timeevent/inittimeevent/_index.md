---
title: "TimeEvent.InitTimeEvent"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة TimeEvent. تُستخدم طريقة initTimeEvent لتهيئة قيمة كائن TimeEvent الذي تم إنشاؤه عبر واجهة DocumentEvent. يمكن استدعاء هذه الطريقة فقط قبل أن يتم إرسال TimeEvent عبر طريقة dispatchEvent، على الرغم من أنه يمكن استدعاؤها عدة مرات خلال تلك المرحلة إذا لزم الأمر. إذا تم استدعاؤها عدة مرات، فإن الاستدعاء الأخير له أولوية."
type: docs

url: /ar/java/com.aspose.html.dom.svg.events/timeevent/inittimeevent/
---
## TimeEvent.InitTimeEvent method

طريقة initTimeEvent تُستخدم لتهيئة قيمة TimeEvent التي تم إنشاؤها عبر واجهة DocumentEvent. لا يمكن استدعاء هذه الطريقة إلا قبل أن يتم إرسال TimeEvent عبر طريقة dispatchEvent، رغم أنه يمكن استدعاؤها عدة مرات خلال تلك المرحلة إذا لزم الأمر. إذا تم استدعاؤها عدة مرات، فإن الاستدعاء الأخير له أولوية.

```java
public void InitTimeEvent(String typeArg, IAbstractView viewArg, long detailArg)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| typeArg | سلسلة | يحدد نوع الحدث. |
| viewArg | IAbstractView | يحدد AbstractView الخاص بالحدث. |
| detailArg | Int64 | يحدد detail الخاص بالحدث. |

### انظر أيضًا

* interface [IAbstractView](../../../com.aspose.html.dom.views/iabstractview/)
* class [TimeEvent](../)
* package [com.aspose.html.dom.svg.events](../../../com.aspose.html.dom.svg.events/)
* package [Aspose.HTML](../../../)
