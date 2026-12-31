---
title: "IXPathEvaluator.CreateNSResolver"
second_title: "Aspose.HTML for Java API 参考"
description: "IXPathEvaluator 方法。将任何 DOM 节点适配为解析包，以便能够相对于节点出现的文档上下文轻松评估 XPath 表达式。此适配器的工作方式类似于 DOM Level 3 方法 lookupNamespaceURI，在解析给定前缀的 packageURI 时使用节点层次结构中当前可用的信息，并且还能正确解析隐式的 xml 前缀。"
type: docs

url: /zh/java/com.aspose.html.dom.xpath/ixpathevaluator/creatensresolver/
---
## IXPathEvaluator.CreateNSResolver method

适配任何 DOM 节点以解析包，从而可以相对于该节点在文档中出现的上下文轻松评估 XPath 表达式。此适配器的工作方式类似于 DOM Level 3 方法 `lookupNamespaceURI`，在节点上通过使用调用时节点层次结构中可用的当前信息，根据给定前缀解析 packageURI，并且还能正确解析隐式的 xml 前缀。

```java
public IXPathNSResolver CreateNSResolver(Node nodeResolver)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| nodeResolver | Node | 用于包解析的上下文节点。 |

### 返回值

[`IXPathNSResolver`](../../ixpathnsresolver/) which resolves packages with respect to the definitions in scope for a specified node.

### 另请参见

* interface [IXPathNSResolver](../../ixpathnsresolver/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [IXPathEvaluator](../)
* package [com.aspose.html.dom.xpath](../../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../../)
