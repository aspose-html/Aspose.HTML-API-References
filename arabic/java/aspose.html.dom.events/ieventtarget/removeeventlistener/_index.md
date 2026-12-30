---
title: "IEventTarget.RemoveEventListener"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة IEventTarget. تسمح هذه الطريقة بإزالة مستمعي الأحداث من هدف الحدث. إذا تمت إزالته أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء مستمعي الأحداث بعد إزالتهم."
type: docs

url: /ar/java/com.aspose.html.dom.events/ieventtarget/removeeventlistener/
---
## RemoveEventListener(String, IEventListener) {#removeeventlistener}

تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها.

```java
public void RemoveEventListener(String type, IEventListener listener)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| type | سلسلة | يحدد نوع الحدث الذي يتم إزالته. |
| مستمع | IEventListener | المعامل يشير إلى ما سيتم إزالته. |

### انظر أيضًا

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)

---

## RemoveEventListener(String, IEventListener, bool) {#removeeventlistener_1}

تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها.

```java
public void RemoveEventListener(String type, IEventListener listener, bool useCapture)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| type | سلسلة | يحدد نوع الحدث الذي يتم إزالته. |
| مستمع | IEventListener | المعامل يشير إلى ما سيتم إزالته. |
| useCapture | Boolean | يحدد ما إذا كان EventListener الذي يتم إزالته قد تم تسجيله كمستمع التقاط أم لا. إذا تم تسجيل مستمع مرتين، أحدهما بالتقاط والآخر بدون، يجب إزالة كل منهما بشكل منفصل. إزالة مستمع التقاط لا تؤثر على نسخة غير ملتقطة من نفس المستمع، والعكس صحيح. |

### انظر أيضًا

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
