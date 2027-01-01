---
title: "IDOMImplementation インターフェイス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.dom.IDOMImplementation インターフェイス。DOMImplementation インターフェイスは、特定のドキュメントオブジェクトモデルのインスタンスに依存しない操作を実行するための多数のメソッドを提供します。"
type: docs

url: /ja/java/com.aspose.html.dom/idomimplementation/
---
## IDOMImplementation interface

DOMImplementation インターフェイスは、特定のドキュメントオブジェクトモデルのインスタンスに依存しない操作を実行するための多数のメソッドを提供します。

```java
public interface IDOMImplementation
```

## メソッド

| 名前 | 説明 |
| --- | --- |
| [createDocument](../../com.aspose.html.dom/idomimplementation/createdocument/)(String, String, DocumentType) | 指定されたタイプの DOM Document オブジェクトを、そのドキュメント要素とともに作成します。 |
| [createDocumentType](../../com.aspose.html.dom/idomimplementation/createdocumenttype/)(String, String, String) | 空の DocumentType ノードを作成します。エンティティ宣言や表記は利用できず、エンティティ参照の展開やデフォルト属性の追加は行われません。 |
| [createHTMLDocument](../../com.aspose.html.dom/idomimplementation/createhtmldocument/)(String) | タイトル要素を含む基本的なツリーがすでに構築されたドキュメントを返します。title 引数が省略された場合は、タイトル要素は含まれません。 |
| [hasFeature](../../com.aspose.html.dom/idomimplementation/hasfeature/)() | DOM Features に指定された特定の機能とバージョンが DOM 実装でサポートされているかテストします。 |

### 関連項目

* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
