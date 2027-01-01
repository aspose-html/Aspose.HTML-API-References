---
title: "IXPathEvaluator.Evaluate"
second_title: "Aspose.HTML for Java API リファレンス"
description: "IXPathEvaluator メソッド。XPath 式文字列を評価し、可能であれば指定された型の結果を返します。"
type: docs

url: /ja/java/com.aspose.html.dom.xpath/ixpathevaluator/evaluate/
---
## IXPathEvaluator.Evaluate method

XPath 式の文字列を評価し、可能であれば指定された型の結果を返します。

```java
public IXPathResult Evaluate(String expression, Node contextNode, IXPathNSResolver resolver, 
    XPathResultType type, object result)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| expression | 文字列 | 解析および評価される XPath 式文字列です。 |
| contextNode | Node | `context` はこの XPath 式の評価のためのコンテキストノードです。もし [`IXPathEvaluator`](../) が [`Document`](../../../com.aspose.html.dom/document/) をキャストして取得された場合、これは同じドキュメントが所有し、[`Document`](../../../com.aspose.html.dom/document/)、[`Element`](../../../com.aspose.html.dom/element/)、[`Attr`](../../../com.aspose.html.dom/attr/)、[`Text`](../../../com.aspose.html.dom/text/)、[`CDATASection`](../../../com.aspose.html.dom/cdatasection/)、[`Comment`](../../../com.aspose.html.dom/comment/)、[`ProcessingInstruction`](../../../com.aspose.html.dom/processinginstruction/) または XPathNamespace ノードでなければなりません。コンテキストノードが [`Text`](../../../com.aspose.html.dom/text/) または [`CDATASection`](../../../com.aspose.html.dom/cdatasection/) の場合、XPath が見る論理テキストノード全体として解釈されます。ただしノードが空の場合は XPath コンテキストとして使用できません。 |
| resolver | IXPathNSResolver | `resolver` は XPath 式内のすべてのプレフィックス（`xml` パッケージプレフィックスを含む）を適切なパッケージ URI に変換できるようにします。これが `null` に指定された場合、式内の任意のパッケージプレフィックスはコード `NAMESPACE_ERR` を持つ [`DOMException`](../../../com.aspose.html.dom/domexception/) をスローします。 |
| type | XPathResultType | 特定の `type` が指定された場合、結果は対応する型として返されます。XPath 1.0 の結果については、[`XPathResultType`](../../xpathresulttype/) 列挙体の値のいずれかでなければなりません。 |
| result | Object | `result` はこのメソッドで再利用および返却できる特定の結果オブジェクトを指定します。`null` が指定された場合、または実装が指定された結果を再利用しない場合は、新しい結果オブジェクトが作成されて返されます。XPath 1.0 の結果の場合、このオブジェクトは [`IXPathResult`](../../ixpathresult/) 型になります。 |

### 戻り値

XPath 式の評価結果です。XPath 1.0 の結果の場合、このオブジェクトは [`IXPathResult`](../../ixpathresult/) 型になります。

### 例外

| 例外 | 条件 |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | INVALID_EXPRESSION_ERR: 式が [`IXPathEvaluator`](../) の規則に従って合法でない場合に発生します。 |
| [dOMException](../../../com.aspose.html.dom/domexception/) | TYPE_ERR: 結果を指定された型に変換できない場合に発生します。 |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NAMESPACE_ERR: 式に指定された [`IXPathNSResolver`](../../ixpathnsresolver/) で解決できないパッケージプレフィックスが含まれている場合に発生します。 |
| [dOMException](../../../com.aspose.html.dom/domexception/) | WRONG_DOCUMENT_ERR: この [`IXPathEvaluator`](../) がサポートしていないドキュメントからの Node です。 |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: Node が XPath コンテキストノードとして許可された型ではないか、要求された型がこの [`IXPathEvaluator`](../) によって許可されていません。 |

### 関連項目

* interface [IXPathResult](../../ixpathresult/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [IXPathNSResolver](../../ixpathnsresolver/)
* enum [XPathResultType](../../xpathresulttype/)
* interface [IXPathEvaluator](../)
* package [com.aspose.html.dom.xpath](../../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../../)
