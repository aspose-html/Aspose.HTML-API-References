---
title: "ICanvasRenderingContext2D.PutImageData"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة ICanvasRenderingContext2D. ترسم البيانات من كائن ImageData المعطى على البت ماب. إذا تم توفير مستطيل متسخ، تُرسم فقط البكسلات داخل ذلك المستطيل. لا يتأثر هذا الأسلوب بمصفوفة تحويل القماش."
type: docs

url: /ar/java/com.aspose.html.dom.canvas/icanvasrenderingcontext2d/putimagedata/
---
## PutImageData(IImageData, double, double) {#putimagedata}

يرسم البيانات من كائن ImageData المحدد على البت ماب. إذا تم توفير مستطيل متسخ، يتم رسم البكسلات الموجودة فقط في ذلك المستطيل. لا تتأثر هذه الطريقة بمصفوفة تحويل اللوحة.

```java
public void PutImageData(IImageData imagedata, double dx, double dy)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| imagedata | IImageData | كائن ImageData يحتوي على مصفوفة قيم البكسل. |
| dx | Double | الموضع الأفقي (الإحداثي س) الذي يتم وضع بيانات الصورة فيه على لوحة الرسم الوجهة. |
| dy | Double | الموضع الرأسي (الإحداثي ص) الذي يتم وضع بيانات الصورة فيه على لوحة الرسم الوجهة. |

### انظر أيضًا

* interface [IImageData](../../iimagedata/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## PutImageData(IImageData, double, double, double, double, double, double) {#putimagedata_1}

يرسم البيانات من كائن ImageData المحدد على البت ماب. إذا تم توفير مستطيل متسخ، يتم رسم البكسلات الموجودة فقط في ذلك المستطيل. لا تتأثر هذه الطريقة بمصفوفة تحويل اللوحة.

```java
public void PutImageData(IImageData imagedata, double dx, double dy, double dirtyX, double dirtyY, 
    double dirtyWidth, double dirtyHeight)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| imagedata | IImageData | كائن ImageData يحتوي على مصفوفة قيم البكسل. |
| dx | Double | الموضع الأفقي (الإحداثي س) الذي يتم وضع بيانات الصورة فيه على لوحة الرسم الوجهة. |
| dy | Double | الموضع الرأسي (الإحداثي ص) الذي يتم وضع بيانات الصورة فيه على لوحة الرسم الوجهة. |
| dirtyX | Double | الموضع الأفقي (الإحداثي س). إحداثي س للزاوية العلوية اليسرى لبيانات الصورة الخاصة بك. القيمة الافتراضية 0. |
| dirtyY | Double | الموضع الرأسي (الإحداثي ص). إحداثي ص للزاوية العلوية اليسرى لبيانات الصورة الخاصة بك. القيمة الافتراضية 0. |
| dirtyWidth | Double | عرض المستطيل الذي سيتم رسمه. القيمة الافتراضية هي عرض بيانات الصورة. |
| dirtyHeight | Double | ارتفاع المستطيل الذي سيتم رسمه. القيمة الافتراضية هي ارتفاع بيانات الصورة. |

### انظر أيضًا

* interface [IImageData](../../iimagedata/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
