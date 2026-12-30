---
title: "ICanvasRenderingContext2D.StrokeText"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة ICanvasRenderingContext2D. ترسم حدودًا لنص معين في الموقع x y المحدد."
type: docs

url: /ar/java/com.aspose.html.dom.canvas/icanvasrenderingcontext2d/stroketext/
---
## StrokeText(String, double, double) {#stroketext}

يرسم (يضرب) نصًا معينًا في الموضع (x, y) المحدد.

```java
public void StrokeText(String text, double x, double y)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| نص | سلسلة | النص المراد رسمه باستخدام الخط الحالي، وخصائص textAlign، textBaseline، والقيم direction. |
| x | Double | محور x للإحداثيات لنقطة بدء النص. |
| y | Double | محور y للإحداثيات لنقطة بدء النص. |

### انظر أيضًا

* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## StrokeText(String, double, double, double?) {#stroketext_1}

يرسم (يضرب) نصًا معينًا في الموضع (x, y) المحدد.

```java
public void StrokeText(String text, double x, double y, double? maxWidth)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| نص | سلسلة | النص المراد رسمه باستخدام الخط الحالي، وخصائص textAlign، textBaseline، والقيم direction. |
| x | Double | محور x للإحداثيات لنقطة بدء النص. |
| y | Double | محور y للإحداثيات لنقطة بدء النص. |
| maxWidth | Nullable`1 | العرض الأقصى للرسم. إذا تم تحديده، وكانت السلسلة محسوبة بأنها أوسع من هذا العرض، يتم تعديل الخط لاستخدام خط أكثر تكثيفًا أفقيًا (إذا كان متوفرًا أو إذا كان يمكن تركيب خط مقروء بشكل معقول عن طريق تكبير الخط الحالي أفقيًا) أو خط أصغر. |

### انظر أيضًا

* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
