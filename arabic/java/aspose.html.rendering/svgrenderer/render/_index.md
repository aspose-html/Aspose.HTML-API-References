---
title: "SvgRenderer.Render"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة SvgRenderer. تحدد طريقة لتصوير مستندات SVG متعددة إلى IDevice محدد. سيتم تنفيذ التصوير بمجرد عدم وجود أي عمليات شبكة لتحميل الموارد أو مؤقتات نشطة أو مهام رسوم متحركة أو انتهاء المهلة المحددة."
type: docs

url: /ar/java/com.aspose.html.rendering/svgrenderer/render/
---
## Render(IDevice, TimeSpan, params SVGDocument[]) {#render_6}

تحدد طريقة لتصوير مستندات [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) متعددة إلى [`IDevice`](../../idevice/) محدد. سيتم تنفيذ التصوير بمجرد عدم وجود أي عمليات شبكة لتحميل الموارد أو مؤقتات نشطة أو مهام رسوم متحركة أو انتهاء المهلة المحددة.

```java
public void Render(IDevice device, TimeSpan timeout, params SVGDocument[] sources)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | جهاز الإخراج. |
| timeout | TimeSpan | كائن TimeSpan يمثل عدد المللي ثانية للانتظار، أو كائن TimeSpan يمثل -1 مللي ثانية للانتظار إلى أجل غير مسمى. |
| المستندات | SVGDocument[] | المستندات لتصويرها. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [SvgRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, CancellationToken, params SVGDocument[]) {#render_5}

تحدد طريقة لتصوير مستندات [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) متعددة إلى [`IDevice`](../../idevice/) محدد، باستخدام رمز إلغاء لمطالبة بإلغاء العملية.

```java
public void Render(IDevice device, CancellationToken cancellationToken, 
    params SVGDocument[] sources)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | جهاز الإخراج. |
| cancellationToken | CancellationToken | رمز إلغاء لمراقبته أثناء انتظار إكمال المهمة. |
| sources | SVGDocument[] | مستندات SVG التي سيتم تصويرها. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [SvgRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)
