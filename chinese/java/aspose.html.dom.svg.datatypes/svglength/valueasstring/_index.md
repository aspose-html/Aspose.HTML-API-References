---
title: "SVGLength.ValueAsString"
second_title: "Aspose.HTML for Java API 参考"
description: "SVGLength 属性。该值以 String 形式表示，单位由 unitType 表示。设置此属性将导致 value、valueInSpecifiedUnits 和 unitType 自动更新以反映此设置"
type: docs

url: /zh/java/com.aspose.html.dom.svg.datatypes/svglength/valueasString/
---
## SVGLength.ValueAsString property

该值为 String 类型，单位由 unitType 表示。设置此属性将导致 value、valueInSpecifiedUnits 和 unitType 自动更新以反映此设置。

```java
public String ValueAsString { get; set; }
```

### Property Value

该值为字符串。

### 异常

| 异常 | 条件 |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | 代码 [`SYNTAX_ERR`](../../../com.aspose.html.dom/domexception/syntax_err/)如果分配的 String 不能解析为有效的长度，则抛出。 |
| [dOMException](../../../com.aspose.html.dom/domexception/) | 代码 [`NO_MODIFICATION_ALLOWED_ERR`](../../../com.aspose.html.dom/domexception/no_modification_allowed_err/) 在长度对应只读属性或对象本身为只读时抛出。 |

### 另请参见

* class [SVGLength](../)
* package [com.aspose.html.dom.svg.datatypes](../../../com.aspose.html.dom.svg.datatypes/)
* package [Aspose.HTML](../../../)
