---
title: "ICSS2Properties.Position"
second_title: "Aspose.HTML for Java API 参考"
description: "ICSS2Properties 属性。此属性的取值具有以下含义"
type: docs

url: /zh/java/com.aspose.html.dom.css/icss2properties/position/
---
## ICSS2Properties.Position property

此属性的取值具有以下含义：

static - 盒子是普通盒子，按照 [normal flow](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#normal-flow) 布局。['left'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-left) 和 ['top'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-top) 属性不适用。 relative - 盒子的位置根据 [normal flow](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#normal-flow) 计算（这称为在正常流中的位置）。然后盒子相对于其正常位置 [relative](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#relative-positioning) 偏移。当盒子 B 为相对定位时，后续盒子的计算位置好像 B 没有偏移。 absolute - 盒子的位置（以及可能的尺寸）由 ['left'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-left)、['right'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-right)、['top'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-top) 和 ['bottom'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-bottom) 属性指定。这些属性相对于盒子的 [containing block](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#containing-block) 指定偏移。绝对定位的盒子脱离正常流，这意味着它们不会影响后续兄弟元素的布局。此外，虽然 [absolutely positioned](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#absolutely-positioned) 盒子有外边距，但它们不会与任何其他外边距 [collapse](https://www.w3.org/TR/1998/REC-CSS2-19980512/box.html#collapsing-margins) 合并。 fixed - 盒子的位置按照 'absolute' 模型计算，但另外，盒子相对于某个参考点 [fixed](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#fixed-positioning) 固定。在 [continuous media](https://www.w3.org/TR/1998/REC-CSS2-19980512/media.html#continuous-media-group) 情况下，盒子相对于 [viewport](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#viewport) 固定（滚动时不移动）。在 [paged media](https://www.w3.org/TR/1998/REC-CSS2-19980512/media.html#paged-media-group) 情况下，盒子相对于页面固定，即使页面通过 [viewport](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#viewport) 查看（例如打印预览）。作者可能希望以媒体相关的方式指定 'fixed'。

```java
public String Position { get; set; }
```

### 返回值

position 属性

### 另请参见

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
