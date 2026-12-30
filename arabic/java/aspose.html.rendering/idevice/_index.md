---
title: "واجهة IDevice"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "واجهة com.aspose.html.rendering.IDevice. تحدد الطرق والخصائص التي تدعم العرض المخصص للعناصر الرسومية مثل المسارات والنصوص والصور."
type: docs

url: /ar/java/com.aspose.html.rendering/idevice/
---
## IDevice interface

يحدد الطرق والخصائص التي تدعم العرض المخصص للعناصر الرسومية مثل المسارات والنصوص والصور.

```java
public interface IDevice : IDisposable
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getGraphicContext](../../com.aspose.html.rendering/idevice/graphiccontext/) يحصل على سياق الرسوم. |
| [getOptions](../../com.aspose.html.rendering/idevice/options/) يحصل على خيارات العرض. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [addRect](../../com.aspose.html.rendering/idevice/addrect/)(RectangleF) | يضيف مستطيلًا إلى المسار الحالي كمسار فرعي كامل. |
| [beginDocument](../../com.aspose.html.rendering/idevice/begindocument/)(Document) | يبدأ تصيير المستند. |
| [beginElement](../../com.aspose.html.rendering/idevice/beginelement/)(Element, RectangleF) | يبدأ عرض العنصر. |
| [beginPage](../../com.aspose.html.rendering/idevice/beginpage/)(SizeF) | يبدأ تصيير الصفحة الجديدة. |
| [clip](../../com.aspose.html.rendering/idevice/clip/)(FillRule) | يعدل مسار القطع الحالي عن طريق تقاطعه مع المسار الحالي، باستخدام FillRule لتحديد المنطقة التي سيتم تعبئتها. تنهي هذه الطريقة المسار الحالي. |
| [closePath](../../com.aspose.html.rendering/idevice/closepath/)() | يغلق المسار الفرعي الحالي بإضافة مقطع خط مستقيم من النقطة الحالية إلى نقطة البداية للمسار الفرعي. إذا كان المسار الفرعي الحالي مغلقًا بالفعل، فإن "ClosePath" لا يفعل شيئًا. هذا المشغل ينهي المسار الفرعي الحالي. إضافة مقطع آخر إلى المسار الحالي يبدأ مسارًا فرعيًا جديدًا، حتى إذا بدأ المقطع الجديد عند نقطة النهاية التي وصل إليها أسلوب "ClosePath". |
| [cubicBezierTo](../../com.aspose.html.rendering/idevice/cubicbezierto/)(PointF, PointF, PointF) | يضيف منحنى بيزيه مكعب إلى المسار الحالي. يمتد المنحنى من النقطة الحالية إلى النقطة pt3، باستخدام pt1 و pt2 كنقاط تحكم بيزيه. النقطة الحالية الجديدة هي pt3. |
| [drawImage](../../com.aspose.html.rendering/idevice/drawimage/)(byte[], WebImageFormat, RectangleF) | يرسم الصورة المحددة. |
| [endDocument](../../com.aspose.html.rendering/idevice/enddocument/)() | ينهي عرض المستند. |
| [endElement](../../com.aspose.html.rendering/idevice/endelement/)(Element) | ينهي عرض العنصر. |
| [endPage](../../com.aspose.html.rendering/idevice/endpage/)() | ينهي تصيير الصفحة الحالية. |
| [fill](../../com.aspose.html.rendering/idevice/fill/)(FillRule) | يملأ المنطقة الكاملة المحاطة بالمسار الحالي. إذا كان المسار يتكون من عدة مسارات فرعية غير متصلة، فإنه يملأ داخل جميع المسارات الفرعية معًا. تُنهي هذه الطريقة المسار الحالي. |
| [fillText](../../com.aspose.html.rendering/idevice/filltext/)(String, PointF) | يملأ سلسلة النص المحددة في الموقع المحدد. |
| [flush](../../com.aspose.html.rendering/idevice/flush/)() | يفرغ جميع البيانات إلى تدفق الإخراج. |
| [lineTo](../../com.aspose.html.rendering/idevice/lineto/)(PointF) | يضيف مقطع خط مستقيم من النقطة الحالية إلى النقطة (pt). النقطة الحالية الجديدة هي pt. |
| [moveTo](../../com.aspose.html.rendering/idevice/moveto/)(PointF) | يبدأ مسارًا فرعيًا جديدًا بنقل النقطة الحالية إلى إحداثيات المعامل pt، متجنبًا أي مقطع خط وصل. إذا كانت طريقة بناء المسار السابقة في المسار الحالي هي أيضًا \"MoveTo\", فإن \"MoveTo\" الجديد يتجاوزها؛ لا يبقى أي أثر لعملية \"MoveTo\" السابقة في المسار. |
| [restoreGraphicContext](../../com.aspose.html.rendering/idevice/restoregraphiccontext/)() | يعيد سياق الرسوم بالكامل إلى قيمته السابقة عن طريق إزالته من المكدس. |
| [saveGraphicContext](../../com.aspose.html.rendering/idevice/savegraphiccontext/)() | يدفع نسخة من سياق الرسوم بالكامل إلى المكدس. |
| [stroke](../../com.aspose.html.rendering/idevice/stroke/)() | يرسم خطًا على طول المسار الحالي. يتبع الخط المرسوم كل مقطع مستقيم أو منحني في المسار، مركزيًا على المقطع مع جوانب موازية له. يتم التعامل مع كل مسار فرعي للمسار بشكل منفصل. تنهي هذه الطريقة المسار الحالي. |
| [strokeAndFill](../../com.aspose.html.rendering/idevice/strokeandfill/)(FillRule) | يرسم ويملأ المسار الحالي. تنهي هذه الطريقة المسار الحالي. |
| [strokeText](../../com.aspose.html.rendering/idevice/stroketext/)(String, PointF) | يرسم سلسلة النص المحددة في الموقع المحدد. |

### انظر أيضًا

* package [com.aspose.html.rendering](../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../)
