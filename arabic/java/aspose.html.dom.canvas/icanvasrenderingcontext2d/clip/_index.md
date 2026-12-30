---
title: "ICanvasRenderingContext2D.Clip"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة ICanvasRenderingContext2D. تنشئ منطقة تقليم جديدة بحساب تقاطع منطقة التقليم الحالية والمساحة الموصوفة بالمسار باستخدام قاعدة عدد اللفات غير الصفرية. يجب إغلاق المسارات المفتوحة ضمنيًا عند حساب منطقة التقليم دون التأثير على المسارات الفعلية. تستبدل منطقة التقليم الجديدة منطقة التقليم الحالية."
type: docs

url: /ar/java/com.aspose.html.dom.canvas/icanvasrenderingcontext2d/clip/
---
## Clip() {#clip}

ينشئ منطقة قص جديدة عن طريق حساب تقاطع منطقة القص الحالية والمساحة الموصوفة بالمسار، باستخدام قاعدة عدد اللف غير الصفري. يجب إغلاق المسارات الفرعية المفتوحة ضمنيًا عند حساب منطقة القص، دون التأثير على المسارات الفرعية الفعلية. تستبدل منطقة القص الجديدة منطقة القص الحالية.

```java
public void Clip()
```

### انظر أيضًا

* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Clip(CanvasFillRule) {#clip_1}

ينشئ منطقة قص جديدة عن طريق حساب تقاطع منطقة القص الحالية والمساحة الموصوفة بالمسار، باستخدام قاعدة عدد اللف غير الصفري. يجب إغلاق المسارات الفرعية المفتوحة ضمنيًا عند حساب منطقة القص، دون التأثير على المسارات الفرعية الفعلية. تستبدل منطقة القص الجديدة منطقة القص الحالية.

```java
public void Clip(CanvasFillRule fillRule)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| fillRule | CanvasFillRule | الخوارزمية التي تحدد ما إذا كانت نقطة داخل مسار أو خارج مسار. |

### انظر أيضًا

* enum [CanvasFillRule](../../canvasfillrule/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Clip(Path2D, CanvasFillRule) {#clip_2}

ينشئ منطقة قص جديدة عن طريق حساب تقاطع منطقة القص الحالية والمساحة الموصوفة بالمسار، باستخدام قاعدة عدد اللف غير الصفري. يجب إغلاق المسارات الفرعية المفتوحة ضمنيًا عند حساب منطقة القص، دون التأثير على المسارات الفرعية الفعلية. تستبدل منطقة القص الجديدة منطقة القص الحالية.

```java
public void Clip(Path2D path, CanvasFillRule fillRule)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| المسار | Path2D | مسار Path2D للتقليم. |
| fillRule | CanvasFillRule | الخوارزمية التي تُحدد ما إذا كانت النقطة داخل مسار أم خارجه. |

### انظر أيضًا

* class [Path2D](../../path2d/)
* enum [CanvasFillRule](../../canvasfillrule/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
