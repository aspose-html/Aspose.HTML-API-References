---
title: "ICSS2Properties.FontWeight"
second_title: "Aspose.HTML for Java API 参考"
description: "ICSS2Properties 属性。font-weight 属性指定字体的粗细。值具有以下含义"
type: docs

url: /zh/java/com.aspose.html.dom.css/icss2properties/fontweight/
---
## ICSS2Properties.FontWeight property

‘font-weight’ 属性指定字体的粗细。值具有以下含义：

100 到 900 - 这些值形成有序序列，每个数字表示的粗细至少与其前一个相同或更粗。normal - 等同于 '400'。bold - 等同于 '700'。bolder - 指定分配给比继承的字体更粗的下一个粗细。如果不存在这样的粗细，它将直接使用下一个更粗的数值（且字体保持不变），除非继承值为 '900'，此时结果粗细仍为 '900'。lighter - 指定分配给比继承的字体更细的下一个粗细。如果不存在这样的粗细，它将直接使用下一个更细的数值（且字体保持不变），除非继承值为 '100'，此时结果粗细仍为 '100'。

```java
public String FontWeight { get; set; }
```

### 返回值

font-weight 属性

### 另请参见

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
