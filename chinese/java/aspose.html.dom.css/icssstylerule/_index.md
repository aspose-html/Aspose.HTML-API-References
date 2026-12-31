---
title: "ICSSStyleRule 接口"
second_title: "Aspose.HTML for Java API 参考"
description: "com.aspose.html.dom.css.ICSSStyleRule 接口。CSSStyleRule 接口表示单个 CSS 样式规则。在获取时，selectorText 属性必须返回关联选择器组序列化的结果。"
type: docs

url: /zh/java/com.aspose.html.dom.css/icssstylerule/
---
## ICSSStyleRule interface

CSSStyleRule 接口表示单个 CSS 样式规则。获取 selectorText 属性时，必须返回关联选择器组序列化后的结果。

```java
public interface ICSSStyleRule : ICSSRule
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [getSelectorText](../../com.aspose.html.dom.css/icssstylerule/selectortext/) 规则集选择器的文本表示形式。实现可能在解析选择器时已去除不重要的空白。 |
| [getStyle](../../com.aspose.html.dom.css/icssstylerule/style/) 只读的 style 属性是用于 `CSSStyleRule` 声明块的 [`CSSStyleDeclaration`](../icssstyledeclaration/) 接口。 |

### 另请参见

* interface [ICSSRule](../icssrule/)
* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
