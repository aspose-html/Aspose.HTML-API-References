---
title: "Document.Evaluate"
second_title: "Aspose.HTML for Java API リファレンス"
description: "Document メソッド。XPath 式の String を評価し、可能であれば指定された型の結果を返します。"
type: docs

url: /ja/java/com.aspose.html.dom/document/evaluate/
---
## Document.Evaluate method

XPath 式の文字列を評価し、可能であれば指定された型の結果を返します。

```java
public IXPathResult Evaluate(String expression, Node contextNode, IXPathNSResolver resolver, 
    XPathResultType type, object result)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| expression | 文字列 | 解析および評価される XPath 式文字列です。 |
| contextNode | Node | このXPath式の評価のためのコンテキストはコンテキストノードです。 |
| resolver | IXPathNSResolver | このリゾルバは、XPath式内のすべてのプレフィックス（xmlパッケージプレフィックスを含む）を適切なパッケージURIに変換できるようにします。 |
| type | XPathResultType | 特定の型が指定された場合、結果は対応する型として返されます。 |
| result | Object | 結果は、再利用可能でこのメソッドから返される特定の結果オブジェクトを指定します。 |

### 戻り値

XPath式の評価結果です。

### 関連項目

* interface [IXPathResult](../../../com.aspose.html.dom.xpath/ixpathresult/)
* class [Node](../../node/)
* interface [IXPathNSResolver](../../../com.aspose.html.dom.xpath/ixpathnsresolver/)
* enum [XPathResultType](../../../com.aspose.html.dom.xpath/xpathresulttype/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
