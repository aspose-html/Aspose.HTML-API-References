---
title: "واجهة ISVGAnimatedPathData"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "واجهة com.aspose.html.dom.svg.paths.ISVGAnimatedPathData. تدعم واجهة SVGAnimatedPathData العناصر التي لديها سمة d التي تحمل بيانات مسار SVG وتدعم القدرة على تحريك تلك السمة"
type: docs

url: /ar/java/com.aspose.html.dom.svg.paths/isvganimatedpathdata/
---
## ISVGAnimatedPathData interface

واجهة SVGAnimatedPathData تدعم العناصر التي لديها السمة ‘d’ التي تحتوي على بيانات مسار SVG، وتدعم القدرة على تحريك تلك السمة.

```java
public interface ISVGAnimatedPathData
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getAnimatedPathSegList](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/animatedpathseglist/) يوفر الوصول إلى المحتويات المتحركة الحالية لسمة ‘d’ في صيغة تتطابق واحد لواحد مع صياغة SVG. إذا كانت السمة أو الخاصية المحددة قيد التحريك، فإنها تحتوي على القيمة المتحركة الحالية للسمة أو الخاصية، وكلا من الكائن نفسه ومحتوياته للقراءة فقط. إذا لم تكن السمة أو الخاصية المحددة قيد التحريك حالياً، فإنها تحتوي على نفس القيمة مثل pathSegList. |
| [getPathSegList](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/pathseglist/) يوفر الوصول إلى المحتويات الأساسية (أي الثابتة) لسمة ‘d’ في صيغة تتطابق واحد لواحد مع صياغة SVG. وبالتالي، إذا كانت سمة ‘d’ تحتوي على أمر "moveto مطلق (M)" وأمر "arcto مطلق (A)", فإن pathSegList سيحتوي على مدخلين: SVG_PATHSEG_MOVETO_ABS و SVG_PATHSEG_ARC_ABS. |

### انظر أيضًا

* package [com.aspose.html.dom.svg.paths](../../com.aspose.html.dom.svg.paths/)
* package [Aspose.HTML](../../)
