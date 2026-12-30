---
title: "فئة ErrorEvent"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "فئة com.aspose.html.dom.events.ErrorEvent. توفر ErrorEvent معلومات سياقية حول الأخطاء التي حدثت أثناء وقت التشغيل"
type: docs

url: /ar/java/com.aspose.html.dom.events/errorevent/
---
## ErrorEvent class

يوفر ErrorEvent معلومات سياقية حول الأخطاء التي حدثت أثناء وقت التشغيل.

```java
public class ErrorEvent : Event
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [ErrorEvent](errorevent/#constructor_1)(Exception) | ينشئ مثيلاً جديداً من الفئة `ErrorEvent`. |
| [ErrorEvent](errorevent/#constructor)(IDictionary&lt;String, object&gt;) |  |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) يُستخدم لتحديد ما إذا كان الحدث حدثًا فوارًا أم لا. إذا كان الحدث يمكن أن يَفور تكون القيمة true، وإلا تكون false. |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) يُستخدم لتحديد ما إذا كان يمكن منع الإجراء الافتراضي للحدث. إذا كان يمكن منع الإجراء الافتراضي تكون القيمة true، وإلا تكون false. |
| [getColNo](../../com.aspose.html.dom.events/errorevent/colno/) يجب أن تُعيد خاصية colno القيمة التي تم تهيئتها بها. عند إنشاء الكائن، يجب تهيئة هذه الخاصية إلى الصفر. تمثل رقم العمود الذي حدث فيه الخطأ في النص البرمجي. |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) يُستخدم لتحديد الـ[`IEventTarget`](../ieventtarget/) الذي تُعالج حالياً الـ[`IEventListener`](../ieventlistener/) الخاصة به. هذا مفيد بشكل خاص أثناء الالتقاط والفور. |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) تُعيد true إذا تم استدعاء preventDefault() بينما كانت قيمة الخاصية cancelable هي true، وتُعيد false خلاف ذلك. |
| [getError](../../com.aspose.html.dom.events/errorevent/error/) يجب أن تُعيد خاصية error القيمة التي تم تهيئتها بها. عند إنشاء الكائن، يجب تهيئة هذه الخاصية إلى null. عند الحاجة، تُضبط لتشير إلى الكائن الذي يمثل الخطأ (مثل كائن الاستثناء في حالة استثناء DOM غير مُلتقط). |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) يُستخدم لتحديد أي مرحلة من تدفق الحدث يتم تقييمها حالياً. |
| [getFileName](../../com.aspose.html.dom.events/errorevent/filename/) يجب أن تُعيد خاصية filename القيمة التي تم تهيئتها بها. عند إنشاء الكائن، يجب تهيئة هذه الخاصية إلى سلسلة فارغة. تمثل عنوان URL المطلق للنص البرمجي الذي حدث فيه الخطأ أصلاً. |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) يجب أن تُعيد خاصية isTrusted القيمة التي تم تهيئتها بها. عند إنشاء الحدث يجب تهيئة هذه الخاصية إلى false. |
| [getLineNo](../../com.aspose.html.dom.events/errorevent/lineno/) يجب أن تُعيد خاصية lineno القيمة التي تم تهيئتها بها. عند إنشاء الكائن، يجب تهيئة هذه الخاصية إلى الصفر. تمثل رقم السطر الذي حدث فيه الخطأ في النص البرمجي. |
| [getMessage](../../com.aspose.html.dom.events/errorevent/message/) يجب أن تُعيد خاصية message القيمة التي تم تهيئتها بها. عند إنشاء الكائن، يجب تهيئة هذه الخاصية إلى سلسلة فارغة. تمثل رسالة الخطأ. |
| [getTarget](../../com.aspose.html.dom.events/event/target/) يُستخدم للإشارة إلى [`IEventTarget`](../ieventtarget/) الذي تم إرسال الحدث إليه أصلاً. |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) يُستخدم لتحديد الوقت (بالمللي ثانية بالنسبة للحقبة) الذي تم إنشاء الحدث فيه. بسبب احتمال عدم توفير بعض الأنظمة لهذه المعلومة قد لا تكون قيمة timeStamp متاحة لجميع الأحداث. عندما لا تكون متاحة، سيتم إرجاع القيمة 0. من أمثلة وقت الحقبة وقت بدء النظام أو 0:0:0 بتوقيت UTC 1 يناير 1970. |
| [getType](../../com.aspose.html.dom.events/event/type/) اسم الحدث (غير حساس لحالة الأحرف). يجب أن يكون الاسم اسم XML. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | يُستخدم هذا الأسلوب لاسترجاع كائن ECMAScript. |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | طريقة [`InitEvent`](../event/initevent/) تُستخدم لتهيئة قيمة [`Event`](../event/) التي تم إنشاؤها عبر واجهة [`IDocumentEvent`](../idocumentevent/). |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | إذا كان الحدث قابلًا للإلغاء، تُستخدم طريقة [`PreventDefault`](../event/preventdefault/) للدلالة على أن الحدث سيُلغى، مما يعني أن أي إجراء افتراضي عادةً ما تتخذّه التنفيذ نتيجةً للحدث لن يحدث. |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | استدعاء هذه الطريقة يمنع الحدث من الوصول إلى أي مستمعي أحداث تم تسجيلهم بعد الحالي، وعند إرساله في شجرة يمنع أيضًا الحدث من الوصول إلى أي كائنات أخرى. |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | طريقة [`StopPropagation`](../event/stoppropagation/) تُستخدم لمنع انتشار إضافي للحدث أثناء تدفقه. |

### انظر أيضًا

* class [Event](../event/)
* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
