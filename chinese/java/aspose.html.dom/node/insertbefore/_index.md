---
title: "Node.InsertBefore"
second_title: "Aspose.HTML for Java API 参考"
description: "Node 方法。Node 接口的 insertBefore 方法将在指定父节点下，将一个节点插入到参考节点之前作为子节点。"
type: docs

url: /zh/java/com.aspose.html.dom/node/insertbefore/
---
## Node.InsertBefore method

Node 接口的 insertBefore() 方法将在指定的父节点中，将一个节点插入到参考节点之前作为子节点。

如果给定的节点已经存在于文档中，insertBefore() 会将其从当前位置移动到新位置。（即，它会在添加到指定的新父节点之前自动从原父节点中移除。）

这意味着一个节点不能同时位于文档的两个位置。

```java
public Node InsertBefore(Node node, Node child)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 节点 | Node | 要插入的节点。 |
| 子节点 | Node | newNode 被插入之前的节点。如果为 null，则 newNode 插入到该节点子节点的末尾。 |

### 返回值

返回添加的子节点（除非 newNode 是一个 [`DocumentFragment`](../../documentfragment/)，在这种情况下返回空的 [`DocumentFragment`](../../documentfragment/)）。

### 另请参见

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
