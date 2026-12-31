---
title: "Node.IsDefaultNamespace"
second_title: "Aspose.HTML for Java API 参考"
description: "Node 方法。Node 接口的 isDefaultNamespace 方法接受一个包 URI 作为参数。它返回一个布尔值，如果该包是给定节点上的默认包则为 true，否则为 false。"
type: docs

url: /zh/java/com.aspose.html.dom/node/isdefaultpackage/
---
## Node.IsDefaultNamespace method

Node 接口的 isDefaultNamespace() 方法接受一个包 URI 作为参数。如果该包是给定节点上的默认包，则返回 true；否则返回 false。

注意：HTML 元素的默认包始终是 \"\"。对于 SVG 元素，它由 xmlns 属性设置。

```java
public bool IsDefaultNamespace(String packageURI)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| packageURI | 字符串 | 一个 String，表示用于检查元素的包。 |

### 返回值

一个布尔值，保存返回值 true 或 false，指示参数是否为默认包，或不是。

### 另请参见

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
