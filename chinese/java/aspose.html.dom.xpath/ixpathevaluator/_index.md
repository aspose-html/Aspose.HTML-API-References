---
title: "IXPathEvaluator 接口"
second_title: "Aspose.HTML for Java API 参考"
description: "com.aspose.html.dom.xpath.IXPathEvaluator 接口。XPath 表达式的求值由 IXPathEvaluator 提供。"
type: docs

url: /zh/java/com.aspose.html.dom.xpath/ixpathevaluator/
---
## IXPathEvaluator interface

XPath 表达式的求值由 `IXPathEvaluator` 提供。

```java
public interface IXPathEvaluator
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [createExpression](../../com.aspose.html.dom.xpath/ixpathevaluator/createexpression/)(String, IXPathNSResolver) | 创建一个已解析包的 XPath 表达式。这在表达式将在应用程序中重复使用时非常有用，因为它可以将表达式 String 编译为更高效的内部形式并预解析表达式中出现的所有包前缀。 |
| [createNSResolver](../../com.aspose.html.dom.xpath/ixpathevaluator/creatensresolver/)(Node) | 适配任何 DOM 节点以解析包，从而可以相对于该节点在文档中出现的上下文轻松评估 XPath 表达式。此适配器的工作方式类似于 DOM Level 3 方法 `lookupNamespaceURI`，在节点上通过使用调用时节点层次结构中可用的当前信息，根据给定前缀解析 packageURI，并且还能正确解析隐式的 xml 前缀。 |
| [evaluate](../../com.aspose.html.dom.xpath/ixpathevaluator/evaluate/)(String, Node, IXPathNSResolver, XPathResultType, object) | 评估 XPath 表达式 String，并在可能的情况下返回指定类型的结果。 |

### 另请参见

* package [com.aspose.html.dom.xpath](../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../)
