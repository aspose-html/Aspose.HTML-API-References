---
title: "ICSS2Properties.Clear"
second_title: "Aspose.HTML for Java API 参考"
description: "ICSS2Properties 属性。此属性指示元素盒子的哪些侧面不能与之前的浮动盒子相邻。如果元素本身有浮动子元素，clear 属性对它们没有影响。"
type: docs

url: /zh/java/com.aspose.html.dom.css/icss2properties/clear/
---
## ICSS2Properties.Clear property

此属性指示元素的盒子（们）的哪些侧面不能与之前的浮动盒子相邻。（可能元素本身有浮动后代；'clear'属性对它们没有影响。）

此属性只能用于块级元素（包括浮动元素）。对于紧凑和run-in盒子，此属性适用于该紧凑或run-in盒子所属的最终块盒子。

当应用于非浮动块盒子时，值具有以下含义：

left - 左侧 - 生成盒子的上边距增加足够，使上边框边缘位于源文档中先前元素产生的任何左浮动盒子的底部外边缘以下。right - 右侧 - 生成盒子的上边距增加足够，使上边框边缘位于源文档中先前元素产生的任何右浮动盒子的底部外边缘以下。both - 两者 - 生成的盒子被移动到源文档中先前元素的所有浮动盒子之下。.none - 无 - 对盒子相对于浮动的定位没有约束。

```java
public String Clear { get; set; }
```

### 返回值

clear 属性

### 另请参见

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
