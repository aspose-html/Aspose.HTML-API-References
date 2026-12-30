---
title: "فئة EventTarget"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "فئة com.aspose.html.dom.EventTarget. يتم تنفيذ واجهة EventTarget بواسطة الكائنات التي يمكنها استقبال الأحداث وقد يكون لديها مستمعون لها. بعبارة أخرى، أي هدف للأحداث ينفذ الطرق الثلاث المرتبطة بهذه الواجهة."
type: docs

url: /ar/java/com.aspose.html.dom/eventtarget/
---
## EventTarget class

تُطبق واجهة EventTarget بواسطة الكائنات التي يمكنها استقبال الأحداث وقد يكون لها مستمعون لها. بعبارة أخرى، أي هدف للأحداث يُنفّذ الطرق الثلاث المرتبطة بهذه الواجهة.

[`Element`](../element/), and its children, as well as [`Document`](../document/) and Window, are the most common event targets, but other objects can be event targets, too.

```java
public class EventTarget : DOMObject, IDisposable, IEventTarget
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [EventTarget](eventtarget/)() | يُنشئ مثلاً جديداً لكائن EventTarget. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/#addeventlistener_1)(String, IEventListener) | طريقة addEventListener() في واجهة `EventTarget ` تُعدّ دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/#addeventlistener)(String, DOMEventHandler, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/#addeventlistener_2)(String, IEventListener, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | يُرسل حدثًا إلى [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) المحدد، (متزامنًا) مستدعيًا مستمعي الأحداث المتأثرين بالترتيب المناسب. تُطبق قواعد معالجة الأحداث العادية (بما في ذلك مرحلة الالتقاط والفقاعة الاختيارية) أيضًا على الأحداث التي تُرسل يدويًا باستخدام [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ينفّذ مهامًا محددة من قبل التطبيق مرتبطة بتحرير أو إطلاق أو إعادة تعيين الموارد غير المُدارة. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | يُستخدم هذا الأسلوب لاسترجاع كائن ECMAScript. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/#removeeventlistener_1)(String, IEventListener) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/#removeeventlistener)(String, DOMEventHandler, bool) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/#removeeventlistener_2)(String, IEventListener, bool) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |

### انظر أيضًا

* class [DOMObject](../domobject/)
* interface [IEventTarget](../../com.aspose.html.dom.events/ieventtarget/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
