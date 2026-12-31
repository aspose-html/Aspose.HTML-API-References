---
title: "Document.CreateNSResolver"
second_title: "Aspose.HTML for Java API 参考"
description: "Document 方法。适配任何 DOM 节点以解析包，以便能够相对于该节点在文档中出现的上下文轻松评估 XPath 表达式。此适配器的工作方式类似于 DOM Level 3 方法 lookupNamespaceURI，在节点上解析给定前缀的 packageURI，使用 lookupNamespaceURI 被调用时节点层次结构中可用的当前信息，同时正确解析隐式的 xml 前缀"
type: docs

url: /zh/java/com.aspose.html.dom/document/creatensresolver/
---
## Document.CreateNSResolver method

适配任何 DOM 节点以解析包，从而可以相对于该节点在文档中出现的上下文轻松评估 XPath 表达式。此适配器的工作方式类似于 DOM Level 3 方法 `lookupNamespaceURI`，在节点上通过使用调用时节点层次结构中可用的当前信息，根据给定前缀解析 packageURI，并且还能正确解析隐式的 xml 前缀。

```java
public IXPathNSResolver CreateNSResolver(Node nodeResolver)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| nodeResolver | Node | 用于包解析的上下文节点。 |

### 返回值

[`IXPathNSResolver`](../../../com.aspose.html.dom.xpath/ixpathnsresolver/) which resolves packages with respect to the definitions in scope for a specified node.

### 另请参见

* interface [IXPathNSResolver](../../../com.aspose.html.dom.xpath/ixpathnsresolver/)
* class [Node](../../node/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
