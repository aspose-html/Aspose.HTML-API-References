---
title: "ICSSStyleSheet.OwnerRule"
second_title: "Aspose.HTML for Java API 参考"
description: "ICSSStyleSheet 属性。只读的 CSSStyleSheet 属性 ownerRule 返回对应于将样式表导入文档的 import at-rule 的 CSSImportRule。如果样式表未通过 import 导入到文档中，则返回值为 null。"
type: docs

url: /zh/java/com.aspose.html.dom.css/icssstylesheet/ownerrule/
---
## ICSSStyleSheet.OwnerRule property

只读的 CSSStyleSheet 属性 ownerRule 返回对应于将样式表导入文档的 @import at-rule 的 [`CSSImportRule`](../../icssimportrule/)。如果样式表未通过 @import 导入到文档中，则返回值为 null。

```java
public ICSSRule OwnerRule { get; }
```

### Property Value

对应于将样式表导入文档的 @import 规则的 CSSImportRule。如果样式表未通过 @import 导入到文档中，则返回值为 null。

## 备注

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

参考

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-cssstylesheet-ownerrule](https://drafts.csswg.org/cssom/#dom-cssstylesheet-ownerrule) – The CSSOM definition.

### 另请参见

* interface [ICSSRule](../../icssrule/)
* interface [ICSSStyleSheet](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
