---
title: "فئة MutationObserver"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "فئة com.aspose.html.dom.mutations.MutationObserver. يمكن استخدام كائن لمراقبة التغييرات في شجرة"
type: docs

url: /ar/java/com.aspose.html.dom.mutations/mutationobserver/
---
## MutationObserver class

يمكن استخدام كائن لمراقبة التغييرات في شجرة [`.`](../../com.aspose.html.dom/node/)

```java
public class MutationObserver : DOMObject
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [MutationObserver](mutationobserver/)(MutationCallback) | ينشئ كائن MutationObserver ويضبط [`MutationCallback`](../mutationcallback/) الخاص به إلى callback. يتم استدعاء الـ callback مع قائمة من كائنات MutationRecord كمعامل أول وكائن MutationObserver المُنشأ كمعامل ثانٍ. يتم استدعاؤه بعد أن تُغيّر العقد المسجلة باستخدام طريقة !:Observe(Node, IMutationObserverInit). |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [disconnect](../../com.aspose.html.dom.mutations/mutationobserver/disconnect/)() | يوقف المراقب عن مراقبة أي تغييرات. حتى يتم استخدام طريقة observe() مرة أخرى، لن يتم استدعاء callback الخاص بالمراقب. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | يُستخدم هذا الأسلوب لاسترجاع كائن ECMAScript. |
| [observe](../../com.aspose.html.dom.mutations/mutationobserver/observe/#observe)(Node) | يُوجه وكيل المستخدم لمراقبة هدف معين (عقدة) والإبلاغ عن أي تغييرات بناءً على المعايير المحددة في options (كائن). يسمح معامل options بتعيين خيارات مراقبة التغييرات عبر أعضاء الكائن. |
| [observe](../../com.aspose.html.dom.mutations/mutationobserver/observe/#observe_1)(Node, MutationObserverInit) | يُوجه وكيل المستخدم لمراقبة هدف معين (عقدة) والإبلاغ عن أي تغييرات بناءً على المعايير المحددة في options (كائن). يسمح معامل options بتعيين خيارات مراقبة التغييرات عبر أعضاء الكائن. |
| [takeRecords](../../com.aspose.html.dom.mutations/mutationobserver/takerecords/)() | تُعيد الطريقة نسخة من طابور السجلات ثم تُفرغ طابور السجلات. |

### انظر أيضًا

* class [DOMObject](../../com.aspose.html.dom/domobject/)
* package [com.aspose.html.dom.mutations](../../com.aspose.html.dom.mutations/)
* package [Aspose.HTML](../../)
