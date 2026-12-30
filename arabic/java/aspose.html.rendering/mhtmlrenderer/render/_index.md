---
title: "MhtmlRenderer.Render"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة MhtmlRenderer. تقوم بتصوير مستندات MHTML متعددة في IDevice المحدد. سيتم تنفيذ التصوير بمجرد عدم وجود أي عمليات شبكة لتحميل الموارد أو مؤقتات نشطة أو مهام رسوم متحركة أو انتهاء المهلة المحددة"
type: docs

url: /ar/java/com.aspose.html.rendering/mhtmlrenderer/render/
---
## Render(IDevice, TimeSpan, params Stream[]) {#render_10}

يقوم بتصوير مستندات MHTML متعددة في [`IDevice`](../../idevice/). سيتم تنفيذ التصوير بمجرد عدم وجود أي عمليات شبكة لتحميل الموارد أو مؤقتات نشطة أو مهام رسوم متحركة أو انتهاء المهلة المحددة.

```java
public void Render(IDevice device, TimeSpan timeout, params Stream[] sources)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | الجهاز. |
| timeout | TimeSpan | كائن TimeSpan يمثل عدد المللي ثانية للانتظار، أو كائن TimeSpan يمثل -1 مللي ثانية للانتظار إلى أجل غير مسمى. |
| المستندات | Stream[] | المستندات لتصويرها. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, CancellationToken, params Stream[]) {#render_9}

يحدد طريقة لتصيير مستندات MHTML المتعددة إلى جهاز محدد [`IDevice`](../../idevice/)، باستخدام رمز الإلغاء لإلغاء العملية.

```java
public void Render(IDevice device, CancellationToken cancellationToken, 
    params Stream[] sources)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجهاز | IDevice | جهاز الإخراج. |
| cancellationToken | CancellationToken | رمز CancellationToken للمراقبة أثناء انتظار إكمال المهمة. |
| sources | Stream[] | مستندات MHTML التي سيتم تصييرها. |

### انظر أيضًا

* interface [IDevice](../../idevice/)
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration) {#render_4}

يقوم بتصيير مستند MHTML إلى الجهاز المحدد [`IDevice`](../../idevice/).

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
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration, TimeSpan) {#render_5}

يقوم بتصيير مستند MHTML إلى الجهاز المحدد [`IDevice`](../../idevice/). سيتم تنفيذ التصيير بمجرد عدم وجود أي عمليات شبكة لتحميل الموارد، أو مؤقتات نشطة، أو مهام رسوم متحركة، أو انتهاء المهلة المحددة.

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
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration) {#render_1}

يقوم بتصيير مستندات MHTML المتعددة إلى الجهاز المحدد [`IDevice`](../../idevice/).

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
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration, TimeSpan) {#render_2}

يقوم بتصوير مستندات MHTML متعددة في [`IDevice`](../../idevice/). سيتم تنفيذ التصوير بمجرد عدم وجود أي عمليات شبكة لتحميل الموارد أو مؤقتات نشطة أو مهام رسوم متحركة أو انتهاء المهلة المحددة.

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
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)
