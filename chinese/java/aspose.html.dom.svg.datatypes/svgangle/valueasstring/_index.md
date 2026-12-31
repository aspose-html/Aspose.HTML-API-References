---
title: "SVGAngle.ValueAsString"
second_title: "Aspose.HTML for Java API 参考"
description: "SVGAngle 属性。角度值以 unitType 表示的单位的字符串形式提供。设置此属性将自动更新 value、valueInSpecifiedUnits 和 unitType 以反映此设置。"
type: docs

url: /zh/java/com.aspose.html.dom.svg.datatypes/svgangle/valueasString/
---
## SVGAngle.ValueAsString property

角度值为字符串形式，使用 unitType 表示的单位。设置此属性将自动更新 value、valueInSpecifiedUnits 和 unitType 以反映此设置。

```java
public String ValueAsString { get; set; }
```

### Property Value

该值为字符串。

### 异常

| 异常 | 条件 |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | 代码 [`SYNTAX_ERR`](../../../com.aspose.html.dom/domexception/syntax_err/) 在分配的字符串无法解析为有效角度时抛出。 |
| [dOMException](../../../com.aspose.html.dom/domexception/) | 代码 [`NO_MODIFICATION_ALLOWED_ERR`](../../../com.aspose.html.dom/domexception/no_modification_allowed_err/) 当角度对应只读属性或对象本身为只读时抛出。 |

### 另请参见

* class [SVGAngle](../)
* package [com.aspose.html.dom.svg.datatypes](../../../com.aspose.html.dom.svg.datatypes/)
* package [Aspose.HTML](../../../)
