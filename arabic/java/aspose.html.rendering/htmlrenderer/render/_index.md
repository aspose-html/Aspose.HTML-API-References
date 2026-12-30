---
title: "HtmlRenderer.Render"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة HtmlRenderer. تعرف طريقة لتصيير عدة HTMLDocuments في IDevice محدد"
type: docs

url: /ar/java/com.aspose.html.rendering/htmlrenderer/render/
---
## Render(IDevice, TimeSpan, params HTMLDocument[]) {#render_6}

تعرف طريقة لتصيير عدة [`HTMLDocument`](../../../com.aspose.html/htmldocument/)s في [`IDevice`](../../idevice/) محدد.

```java
public void Render(IDevice device, TimeSpan timeout, params HTMLDocument[] sources)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | جهاز الإخراج. |
| timeout | TimeSpan | كائن TimeSpan يمثل عدد المللي ثانية للانتظار، أو كائن TimeSpan يمثل -1 مللي ثانية للانتظار إلى أجل غير مسمى. |
| sources | HTMLDocument[] | مستندات HTML لتصييرها. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [HtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, CancellationToken, params HTMLDocument[]) {#render_5}

تعرف طريقة لتصيير عدة [`HTMLDocument`](../../../com.aspose.html/htmldocument/)s في [`IDevice`](../../idevice/) محدد، باستخدام رمز إلغاء لتطلب إلغاء العملية.

```java
public void Render(IDevice device, CancellationToken cancellationToken, 
    params HTMLDocument[] sources)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | جهاز الإخراج. |
| cancellationToken | CancellationToken | رمز CancellationToken للمراقبة أثناء انتظار إكمال المهمة. |
| sources | HTMLDocument[] | مستندات HTML لتصييرها. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [HtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)
