---
title: "EpubRenderer.Render"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة EpubRenderer. تعرف طريقة لتصيير عدة EPub Streams في IDevice محدد. سيتم تنفيذ التصيير بمجرد عدم وجود أي عمليات شبكة لتحميل الموارد أو مؤقتات نشطة أو مهام رسوم متحركة أو انتهاء المهلة المحددة"
type: docs

url: /ar/java/com.aspose.html.rendering/epubrenderer/render/
---
## Render(IDevice, TimeSpan, params Stream[]) {#render_10}

تعرف طريقة لتصيير عدة EPub Streams في [`IDevice`](../../idevice/) محدد. سيتم تنفيذ التصيير بمجرد عدم وجود أي عمليات شبكة لتحميل الموارد، مؤقتات نشطة، مهام رسوم متحركة أو انتهاء المهلة المحددة.

```java
public void Render(IDevice device, TimeSpan timeout, params Stream[] sources)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | جهاز الإخراج. |
| timeout | TimeSpan | كائن TimeSpan يمثل عدد المللي ثانية للانتظار، أو كائن TimeSpan يمثل -1 مللي ثانية للانتظار إلى أجل غير مسمى. |
| المستندات | Stream[] | المستندات لتصويرها. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, CancellationToken, params Stream[]) {#render_9}

تعرف طريقة لتصيير عدة مستندات EPub في [`IDevice`](../../idevice/) محدد، باستخدام رمز إلغاء لتطلب إلغاء العملية.

```java
public void Render(IDevice device, CancellationToken cancellationToken, 
    params Stream[] sources)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | جهاز الإخراج. |
| cancellationToken | CancellationToken | رمز CancellationToken للمراقبة أثناء انتظار إكمال المهمة. |
| sources | Stream[] | مستندات EPub للتصيير. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration) {#render_4}

يقوم بتصيير مستند EPub إلى الـ[`IDevice`](../../idevice/) المحدد.

```java
public void Render(IDevice device, Stream source, Configuration configuration)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | الجهاز. |
| مستند | Stream | المستند. |
| التكوين | التكوين | التكوين. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration, TimeSpan) {#render_5}

يقوم بتصيير مستند EPub إلى الـ[`IDevice`](../../idevice/) المحدد. سيتم تنفيذ التصيير بمجرد عدم وجود أي عمليات شبكة لتحميل الموارد، أو مؤقتات نشطة، أو مهام رسوم متحركة، أو انتهاء المهلة المحددة.

```java
public void Render(IDevice device, Stream source, Configuration configuration, TimeSpan timeout)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | الجهاز. |
| مستند | Stream | المستند. |
| التكوين | التكوين | التكوين. |
| timeout | TimeSpan | كائن TimeSpan يمثل عدد المللي ثانية للانتظار، أو كائن TimeSpan يمثل -1 مللي ثانية للانتظار إلى أجل غير مسمى. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration) {#render_1}

يقوم بتصيير مستندات EPub متعددة إلى الـ[`IDevice`](../../idevice/) المحدد.

```java
public void Render(IDevice device, IList<Stream> sources, Configuration configuration)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | الجهاز. |
| المستندات | IList`1 | قائمة IList للمستندات التي سيتم تصييرها. |
| التكوين | التكوين | التكوين. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration, TimeSpan) {#render_2}

يقوم بتصيير مستندات EPub متعددة إلى الـ[`IDevice`](../../idevice/) المحدد. سيتم تنفيذ التصيير بمجرد عدم وجود أي عمليات شبكة لتحميل الموارد، أو مؤقتات نشطة، أو مهام رسوم متحركة، أو انتهاء المهلة المحددة.

```java
public void Render(IDevice device, IList<Stream> sources, Configuration configuration, 
    TimeSpan timeout)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | الجهاز. |
| المستندات | IList`1 | قائمة IList للمستندات التي سيتم تصييرها. |
| التكوين | التكوين | التكوين. |
| timeout | TimeSpan | كائن TimeSpan يمثل عدد المللي ثانية للانتظار، أو كائن TimeSpan يمثل -1 مللي ثانية للانتظار إلى أجل غير مسمى. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)
