---
title: "ICanvasRenderingContext2D.StrokeText"
second_title: "Aspose.HTML for Java API 参考"
description: "ICanvasRenderingContext2D 方法。在给定的 x、y 位置绘制指定文本的描边。"
type: docs

url: /zh/java/com.aspose.html.dom.canvas/icanvasrenderingcontext2d/stroketext/
---
## StrokeText(String, double, double) {#stroketext}

在给定的 (x, y) 位置绘制（描绘）指定的文本。

```java
public void StrokeText(String text, double x, double y)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文本 | 字符串 | 使用当前字体、textAlign、textBaseline 和 direction 值绘制的文本。 |
| x | Double | 文本起始点坐标的 x 轴。 |
| y | Double | 文本起始点坐标的 y 轴。 |

### 另请参见

* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## StrokeText(String, double, double, double?) {#stroketext_1}

在给定的 (x, y) 位置绘制（描绘）指定的文本。

```java
public void StrokeText(String text, double x, double y, double? maxWidth)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文本 | 字符串 | 使用当前字体、textAlign、textBaseline 和 direction 值绘制的文本。 |
| x | Double | 文本起始点坐标的 x 轴。 |
| y | Double | 文本起始点坐标的 y 轴。 |
| maxWidth | Nullable`1 | 绘制的最大宽度。如果指定且字符串计算后宽于此宽度，则会调整字体，使用更水平压缩的字体（如果有可用的，或通过水平缩放当前字体合成出可读的字体），或者使用更小的字体。 |

### 另请参见

* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
