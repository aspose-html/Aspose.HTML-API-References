---
title: "IXPathEvaluator インターフェイス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.dom.xpath.IXPathEvaluator インターフェイス。XPath 式の評価は IXPathEvaluator によって提供されます。"
type: docs

url: /ja/java/com.aspose.html.dom.xpath/ixpathevaluator/
---
## IXPathEvaluator interface

XPath 式の評価は `IXPathEvaluator` によって提供されます。

```java
public interface IXPathEvaluator
```

## メソッド

| 名前 | 説明 |
| --- | --- |
| [createExpression](../../com.aspose.html.dom.xpath/ixpathevaluator/createexpression/)(String, IXPathNSResolver) | 解決されたパッケージを持つ解析済み XPath 式を作成します。式をアプリケーションで再利用する場合に便利で、式の文字列をより効率的な内部形式にコンパイルし、式内に出現するすべてのパッケージプレフィックスを事前に解決できるようにします。 |
| [createNSResolver](../../com.aspose.html.dom.xpath/ixpathevaluator/creatensresolver/)(Node) | 任意の DOM ノードを適応させてパッケージを解決し、XPath 式をノードが文書内に現れたコンテキストに対して容易に評価できるようにします。このアダプタは、ノード上の DOM Level 3 メソッド `lookupNamespaceURI` と同様に動作し、指定されたプレフィックスから packageURI を、lookupNamespaceURI が呼び出された時点でノード階層に利用可能な現在の情報を使用して解決し、暗黙の xml プレフィックスも正しく解決します。 |
| [evaluate](../../com.aspose.html.dom.xpath/ixpathevaluator/evaluate/)(String, Node, IXPathNSResolver, XPathResultType, object) | XPath 式の文字列を評価し、可能であれば指定された型の結果を返します。 |

### 関連項目

* package [com.aspose.html.dom.xpath](../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../)
