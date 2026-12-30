---
title: "فئة DeviceTGraphicContextTRenderingOptions"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "com.aspose.html.rendering.Device2TGraphicContextTRenderingOptions فئة. يمثل الفئة الأساسية لتطبيق أجهزة تصيير معينة"
type: docs

url: /ar/java/com.aspose.html.rendering/device-2/
---
## Device&lt;TGraphicContext,TRenderingOptions&gt; class

يمثل فئة أساسية لتنفيذ أجهزة عرض معينة.

```java
public abstract class Device<TGraphicContext, TRenderingOptions> : Device, IDevice
    where TGraphicContext : GraphicContext, new()
    where TRenderingOptions : RenderingOptions
```

| معامل | الوصف |
| --- | --- |
| TGraphicContext | سياق رسومي يحتوي على معلمات التحكم الرسومية الحالية |
| TRenderingOptions | خيارات التصيير |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getGraphicContext](../../com.aspose.html.rendering/device-2/graphiccontext/) يحصل على السياق الرسومي |
| [getOptions](../../com.aspose.html.rendering/device-2/options/) يحصل على خيارات التصيير. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [addRect](../../com.aspose.html.rendering/device-2/addrect/)(RectangleF) | يضيف مستطيلًا إلى المسار الحالي كمسار فرعي كامل. |
| [beginDocument](../../com.aspose.html.rendering/device-2/begindocument/)(Document) | يبدأ تصيير المستند. |
| [beginElement](../../com.aspose.html.rendering/device-2/beginelement/)(Element, RectangleF) | يبدأ تصيير العقدة. |
| [beginPage](../../com.aspose.html.rendering/device-2/beginpage/)(SizeF) | يبدأ تصيير الصفحة الجديدة. |
| [clip](../../com.aspose.html.rendering/device-2/clip/)(FillRule) | يعدل مسار القطع الحالي عن طريق تقاطعه مع المسار الحالي، باستخدام FillRule لتحديد المنطقة التي سيتم تعبئتها. تنهي هذه الطريقة المسار الحالي. |
| [closePath](../../com.aspose.html.rendering/device-2/closepath/)() | يغلق المسار الفرعي الحالي بإضافة مقطع خط مستقيم من النقطة الحالية إلى نقطة البداية للمسار الفرعي. إذا كان المسار الفرعي الحالي مغلقًا بالفعل، فإن "ClosePath" لا يفعل شيئًا. هذا المشغل ينهي المسار الفرعي الحالي. إضافة مقطع آخر إلى المسار الحالي يبدأ مسارًا فرعيًا جديدًا، حتى إذا بدأ المقطع الجديد عند نقطة النهاية التي وصل إليها أسلوب "ClosePath". |
| [cubicBezierTo](../../com.aspose.html.rendering/device-2/cubicbezierto/)(PointF, PointF, PointF) | يضيف منحنى بيزيه مكعب إلى المسار الحالي. يمتد المنحنى من النقطة الحالية إلى النقطة pt2، باستخدام pt1 و pt2 كنقاط تحكم بيزيه. النقطة الحالية الجديدة هي pt3. |
| [dispose](../../com.aspose.html.rendering/device-2/dispose/)() | ينفّذ مهامًا محددة من قبل التطبيق مرتبطة بتحرير أو إطلاق أو إعادة تعيين الموارد غير المُدارة. |
| [drawImage](../../com.aspose.html.rendering/device-2/drawimage/)(byte[], WebImageFormat, RectangleF) | يرسم الصورة المحددة. |
| [endDocument](../../com.aspose.html.rendering/device-2/enddocument/)() | ينهي عرض المستند. |
| [endElement](../../com.aspose.html.rendering/device-2/endelement/)(Element) | ينهي تصيير العقدة. |
| [endPage](../../com.aspose.html.rendering/device-2/endpage/)() | ينهي تصيير الصفحة الحالية. |
| [fill](../../com.aspose.html.rendering/device-2/fill/)(FillRule) | يملأ المنطقة الكاملة المحاطة بالمسار الحالي. إذا كان المسار يتكون من عدة مسارات فرعية غير متصلة، فإنه يملأ داخل جميع المسارات الفرعية معًا. تُنهي هذه الطريقة المسار الحالي. |
| [fillText](../../com.aspose.html.rendering/device-2/filltext/)(String, PointF) | يملأ سلسلة النص المحددة في الموقع المحدد. |
| [flush](../../com.aspose.html.rendering/device-2/flush/)() | يفرغ جميع البيانات إلى تدفق الإخراج. |
| [lineTo](../../com.aspose.html.rendering/device-2/lineto/)(PointF) | يضيف مقطع خط مستقيم من النقطة الحالية إلى النقطة (pt). النقطة الحالية الجديدة هي pt. |
| [moveTo](../../com.aspose.html.rendering/device-2/moveto/)(PointF) | يبدأ مسارًا فرعيًا جديدًا بنقل النقطة الحالية إلى إحداثيات المعامل pt، متجنبًا أي مقطع خط وصل. إذا كانت طريقة بناء المسار السابقة في المسار الحالي هي أيضًا \"MoveTo\", فإن \"MoveTo\" الجديد يتجاوزها؛ لا يبقى أي أثر لعملية \"MoveTo\" السابقة في المسار. |
| [restoreGraphicContext](../../com.aspose.html.rendering/device-2/restoregraphiccontext/)() | يعيد سياق الرسوم بالكامل إلى قيمته السابقة عن طريق إزالته من المكدس. |
| [saveGraphicContext](../../com.aspose.html.rendering/device-2/savegraphiccontext/)() | يدفع نسخة من سياق الرسوم بالكامل إلى المكدس. |
| [stroke](../../com.aspose.html.rendering/device-2/stroke/)() | يرسم خطًا على طول المسار الحالي. يتبع الخط المرسوم كل مقطع مستقيم أو منحني في المسار، مركزيًا على المقطع مع جوانب موازية له. يتم التعامل مع كل مسار فرعي للمسار بشكل منفصل. تنهي هذه الطريقة المسار الحالي. |
| [strokeAndFill](../../com.aspose.html.rendering/device-2/strokeandfill/)(FillRule) | يرسم ويملأ المسار الحالي. تنهي هذه الطريقة المسار الحالي. |
| [strokeText](../../com.aspose.html.rendering/device-2/stroketext/)(String, PointF) | يرسم سلسلة النص المحددة في الموقع المحدد. |

## الأعضاء الآخرون

| الاسم | الوصف |
| --- | --- |
| class [DeviceConfiguration&lt;TGraphicContext,TRenderingOptions&gt;](../../com.aspose.html.rendering/device-2.deviceconfiguration-2) |  |
| enum [PageWritingStrategy&lt;TGraphicContext,TRenderingOptions&gt;](../../com.aspose.html.rendering/device-2.pagewritingstrategy-2) | يحدد أنواع الاستراتيجيات لكتابة الصفحات إلى تدفق\تدفقات الإخراج.  |

### انظر أيضًا

* class [Device](../device/)
* interface [IDevice](../idevice/)
* class [GraphicContext](../graphiccontext/)
* class [RenderingOptions](../renderingoptions/)
* package [com.aspose.html.rendering](../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../)
