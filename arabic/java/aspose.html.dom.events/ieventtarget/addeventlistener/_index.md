---
title: "IEventTarget.AddEventListener"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة IEventTarget. طريقة EventTarget addEventListener تُعد دالة سيتم استدعاؤها كلما تم تسليم الحدث المحدد إلى الهدف."
type: docs

url: /ar/java/com.aspose.html.dom.events/ieventtarget/addeventlistener/
---
## AddEventListener(String, IEventListener) {#addeventlistener}

طريقة EventTarget addEventListener() تُعد دالة تُستدعى كلما تم تسليم الحدث المحدد إلى الهدف.

الأهداف الشائعة هي Element و Document و Window، لكن الهدف قد يكون أي كائن يدعم الأحداث (مثل XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| type | سلسلة | سلسلة حساسة لحالة الأحرف تمثل نوع الحدث المراد الاستماع إليه. |
| مستمع | IEventListener | يأخذ واجهة يطبقها المستخدم تحتوي على الطرق التي سيتم استدعاؤها عند حدوث الحدث. |

## ملاحظات

إذا تم إضافة مستمع إلى أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية لكنه قد يتم تفعيله خلال مرحلة لاحقة من تدفق الحدث، مثل مرحلة الفقاعات. إذا تم تسجيل عدة مستمعين متطابقين على نفس العنصر بنفس المعلمات، يتم تجاهل النسخ المكررة. لا تتسبب في استدعاء المستمع مرتين، وبما أنها تم تجاهلها فلا تحتاج إلى إزالتها باستخدام الطريقة.

### انظر أيضًا

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_1}

طريقة EventTarget addEventListener() تُعد دالة تُستدعى كلما تم تسليم الحدث المحدد إلى الهدف.

الأهداف الشائعة هي Element و Document و Window، لكن الهدف قد يكون أي كائن يدعم الأحداث (مثل XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| type | سلسلة | سلسلة حساسة لحالة الأحرف تمثل نوع الحدث المراد الاستماع إليه. |
| مستمع | IEventListener | يأخذ واجهة يطبقها المستخدم تحتوي على الطرق التي سيتم استدعاؤها عند حدوث الحدث. |
| useCapture | Boolean | إذا كان true، فإن useCapture يشير إلى أن المستخدم يرغب في بدء التقاط. بعد بدء التقاط، سيتم إرسال جميع الأحداث من النوع المحدد إلى المسجلين قبل إرسالها إلى أي Event Targets تحتهم في الشجرة. الأحداث التي ترتفع عبر الشجرة في مرحلة الفقاعات لن تُفعّل أي مستهدف مخصص لاستخدام التقاط. |

## ملاحظات

إذا تم إضافة مستمع إلى أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية لكنه قد يتم تفعيله خلال مرحلة لاحقة من تدفق الحدث، مثل مرحلة الفقاعات. إذا تم تسجيل عدة مستمعين متطابقين على نفس العنصر بنفس المعلمات، يتم تجاهل النسخ المكررة. لا تتسبب في استدعاء المستمع مرتين، وبما أنها تم تجاهلها فلا تحتاج إلى إزالتها باستخدام الطريقة.

### انظر أيضًا

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
