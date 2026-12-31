---
title: "SVGSVGElement.SetCurrentTime"
second_title: "Aspose.HTML for Java API 参考"
description: "SVGSVGElement 方法。调整此 SVG 文档片段的时钟，设定新的当前时间。如果在文档时间线开始之前调用 setCurrentTime，例如在 script 元素中的脚本运行时，文档的 SVGLoad 事件尚未分发，则该方法上一次调用中的秒数值表示文档时间线开始后文档将跳转到的时间。"
type: docs

url: /zh/java/com.aspose.html.dom.svg/svgsvgelement/setcurrenttime/
---
## SVGSVGElement.SetCurrentTime method

调整此 SVG 文档片段的时钟，建立新的当前时间。如果在文档时间线开始之前调用 setCurrentTime（例如，在文档的 SVGLoad 事件分发之前的 ‘script’ 元素中运行的脚本），则该方法上一次调用中的秒数值将作为文档时间线开始后文档将要跳转到的时间。

```java
public void SetCurrentTime(float seconds)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 秒 | Single | 相对于当前 SVG 文档片段的开始时间的新当前时间（秒）。 |

### 另请参见

* class [SVGSVGElement](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)
