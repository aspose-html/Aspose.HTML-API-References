---
title: "XPathResultType 枚举"
second_title: "Aspose.HTML for Java API 参考"
description: "com.aspose.html.dom.xpath.XPathResultType 枚举。一个无符号短整数，指示此结果的类型。如果指定了特定类型，则结果将使用 XPath 类型转换返回为相应类型（在需要且可能的情况下）。"
type: docs

url: /zh/java/com.aspose.html.dom.xpath/xpathresulttype/
---
## XPathResultType enumeration

一个无符号短整数，指示此结果的类型。如果指定了特定的 `type`，则结果将以相应的类型返回，并在需要和可能的情况下使用 XPath 类型转换。

```java
public enum XPathResultType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Any | `0` | 此代码不表示特定类型。对 XPath 表达式的求值永远不会产生此类型。如果请求此类型，则求值返回表达式求值自然产生的任何类型。如果自然结果是节点集且请求了 `Any` 类型，则 `UnorderedNodeIterator` 始终是返回的类型。任何其他形式的节点集必须显式请求。 |
| Number | `1` | 该结果是一个数字，定义见 [XPath 1.0]。文档修改不会使数字失效，但可能导致重新求值时得到的数字不同。 |
| String | `2` | 该结果是一个字符串，定义见 [XPath 1.0]。文档修改不会使字符串失效，但可能导致字符串不再对应当前文档。 |
| Boolean | `3` | 该结果是一个布尔值，定义见 [XPath 1.0]。文档修改不会使布尔值失效，但可能导致重新求值时得到的布尔值不同。 |
| UnorderedNodeIterator | `4` | 该结果是一个节点集，定义见 [XPath 1.0]，将以迭代方式访问，可能不会按特定顺序产生节点。文档修改会使迭代失效。如果结果是节点集且请求了 `Any` 类型，这是默认返回的类型。 |
| OrderedNodeIterator | `5` | 该结果是一个节点集，定义见 [XPath 1.0]，将以迭代方式访问，且会产生文档顺序的节点。文档修改会使迭代失效。 |
| UnorderedNodeSnapshot | `6` | 该结果是一个节点集，定义见 [XPath 1.0]，将作为快照列表访问，节点可能不按特定顺序。文档修改不会使快照失效，但可能导致重新求值时快照不同，且快照中的节点可能已被更改、移动或从文档中移除。 |
| OrderedNodeSnapshot | `7` | 该结果是一个节点集，定义见 [XPath 1.0]，将作为快照列表访问，节点将保持原始文档顺序。文档修改不会使快照失效，但可能导致重新求值时快照不同，且快照中的节点可能已被更改、移动或从文档中移除。 |
| AnyUnorderedNode | `8` | 该结果是一个节点集，定义见 [XPath 1.0]，将作为单节点访问，如果节点集为空则可能为 `null`。文档修改不会使节点失效，但可能导致结果节点不再对应当前文档。这是一种便利，可实现优化，因为实现可以在找到结果集中的任意节点后停止。如果实际结果中有多个节点，返回的单节点可能不是文档顺序中的第一个。 |
| FirstOrderedNode | `9` | 该结果是一个节点集，定义见 [XPath 1.0]，将作为单节点访问，如果节点集为空则可能为 `null`。文档修改不会使节点失效，但可能导致结果节点不再对应当前文档。这是一种便利，可实现优化，因为实现可以在找到结果集中文档顺序的第一个节点后停止。如果实际结果中有多个节点，返回的单节点将是文档顺序中的第一个。 |

### 另请参见

* package [com.aspose.html.dom.xpath](../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../)
