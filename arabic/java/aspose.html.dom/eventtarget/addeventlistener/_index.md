---
title: "EventTarget.AddEventListener"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة EventTarget. تُنشئ طريقة addEventListener في واجهة EventTarget دالة تُستدعى كلما تم تسليم الحدث المحدد إلى الهدف"
type: docs

url: /ar/java/com.aspose.html.dom/eventtarget/addeventlistener/
---
## AddEventListener(String, DOMEventHandler, bool) {#addeventlistener}

طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف.

يعمل عن طريق إضافة دالة أو كائن يطبق [EventListener](T:com.aspose.html.dom.events.IEventListener) إلى قائمة مستمعي الأحداث لنوع الحدث المحدد على الـ EventTarget الذي يُستدعى عليه. إذا كانت الدالة أو الكائن موجودين بالفعل في قائمة مستمعي الأحداث لهذا الهدف، فلن تُضاف مرة ثانية.

```java
public void AddEventListener(String type, DOMEventHandler handler, bool useCapture)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| type | سلسلة | نوع الحدث الذي يقوم المستخدم بالتسجيل له |
| معالج | DOMEventHandler | يأخذ دالة لتُستدعى عندما يحدث الحدث. |
| useCapture | Boolean | إذا كان true، فإن useCapture يشير إلى أن المستخدم يرغب في بدء التقاط. بعد بدء التقاط، سيتم إرسال جميع الأحداث من النوع المحدد إلى المسجلين قبل إرسالها إلى أي Event Targets تحتهم في الشجرة. الأحداث التي ترتفع عبر الشجرة في مرحلة الفقاعات لن تُفعّل أي مستهدف مخصص لاستخدام التقاط. |

## ملاحظات

إذا تم إضافة مستمع إلى أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية لكنه قد يتم تفعيله خلال مرحلة لاحقة من تدفق الحدث، مثل مرحلة الفقاعات. إذا تم تسجيل عدة مستمعين متطابقين على نفس العنصر بنفس المعلمات، يتم تجاهل النسخ المكررة. لا تتسبب في استدعاء المستمع مرتين، وبما أنها تم تجاهلها فلا تحتاج إلى إزالتها باستخدام الطريقة.

### انظر أيضًا

* delegate [DOMEventHandler](../../../com.aspose.html.dom.events/domeventhandler/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener) {#addeventlistener_1}

طريقة addEventListener() في واجهة [`EventTarget `](../) تُنشئ دالة تُستدعى كلما تم تسليم الحدث المحدد إلى الهدف.

يعمل عن طريق إضافة دالة أو كائن يطبق [`EventListener`](../../../com.aspose.html.dom.events/ieventlistener/) إلى قائمة مستمعي الأحداث لنوع الحدث المحدد على الـ EventTarget الذي يُستدعى عليه. إذا كانت الدالة أو الكائن موجودين بالفعل في قائمة مستمعي الأحداث لهذا الهدف، فلن تُضاف مرة ثانية.

```java
public void AddEventListener(String type, IEventListener listener)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| type | سلسلة | نوع الحدث الذي يقوم المستخدم بالتسجيل له |
| مستمع | IEventListener | يأخذ واجهة يطبقها المستخدم تحتوي على الطرق التي سيتم استدعاؤها عند حدوث الحدث. |

## ملاحظات

إذا تم إضافة مستمع إلى أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية لكنه قد يتم تفعيله خلال مرحلة لاحقة من تدفق الحدث، مثل مرحلة الفقاعات. إذا تم تسجيل عدة مستمعين متطابقين على نفس العنصر بنفس المعلمات، يتم تجاهل النسخ المكررة. لا تتسبب في استدعاء المستمع مرتين، وبما أنها تم تجاهلها فلا تحتاج إلى إزالتها باستخدام الطريقة.

### انظر أيضًا

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_2}

طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف.

يعمل عن طريق إضافة دالة أو كائن يطبق [EventListener](T:com.aspose.html.dom.events.IEventListener) إلى قائمة مستمعي الأحداث لنوع الحدث المحدد على الـ EventTarget الذي يُستدعى عليه. إذا كانت الدالة أو الكائن موجودين بالفعل في قائمة مستمعي الأحداث لهذا الهدف، فلن تُضاف مرة ثانية.

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| type | سلسلة | نوع الحدث الذي يقوم المستخدم بالتسجيل له |
| مستمع | IEventListener | يأخذ واجهة يطبقها المستخدم تحتوي على الطرق التي سيتم استدعاؤها عند حدوث الحدث. |
| useCapture | Boolean | إذا كان true، فإن useCapture يشير إلى أن المستخدم يرغب في بدء التقاط. بعد بدء التقاط، سيتم إرسال جميع الأحداث من النوع المحدد إلى المسجلين قبل إرسالها إلى أي Event Targets تحتهم في الشجرة. الأحداث التي ترتفع عبر الشجرة في مرحلة الفقاعات لن تُفعّل أي مستهدف مخصص لاستخدام التقاط. |

## ملاحظات

إذا تم إضافة مستمع إلى أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية لكنه قد يتم تفعيله خلال مرحلة لاحقة من تدفق الحدث، مثل مرحلة الفقاعات. إذا تم تسجيل عدة مستمعين متطابقين على نفس العنصر بنفس المعلمات، يتم تجاهل النسخ المكررة. لا تتسبب في استدعاء المستمع مرتين، وبما أنها تم تجاهلها فلا تحتاج إلى إزالتها باستخدام الطريقة.

### انظر أيضًا

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
