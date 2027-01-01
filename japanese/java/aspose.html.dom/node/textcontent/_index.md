---
title: "Node.TextContent"
second_title: "Aspose.HTML for Java API リファレンス"
description: "Node プロパティ。Node インターフェイスの textContent プロパティは、ノードとその子孫のテキストコンテンツを表します"
type: docs

url: /ja/java/com.aspose.html.dom/node/textcontent/
---
## Node.TextContent property

[`Node`](../) インターフェイスの textContent プロパティは、ノードとその子孫のテキストコンテンツを表します。

```java
public String TextContent { get; set; }
```

### Property Value

文字列または null。値は状況に依存します：

ノードが document または doctype の場合、textContent は null を返します。注: ドキュメント全体のテキストと CDATA データを取得するには、document.documentElement.textContent を使用してください。ノードが CDATA セクション、コメント、ProcessingInstruction、またはテキストノードの場合、textContent はノード内のテキストを返すか、設定します。つまり、[`Node.nodeValue`](../nodevalue/) です。他のノードタイプの場合、textContent は子ノードの textContent をすべて連結したものを返します（コメントと ProcessingInstruction は除外）。

## Remarks

参照:

[DOM Standard](https://dom.spec.whatwg.org/) - defines a platform-neutral model for events, aborting activities, and node trees.[DOM Standard (DOM) # dom-node-textcontent](https://dom.spec.whatwg.org/#dom-node-textcontent).[GitHub](https://github.com/whatwg/dom) - repository hosts the DOM Standard.

### 関連項目

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
