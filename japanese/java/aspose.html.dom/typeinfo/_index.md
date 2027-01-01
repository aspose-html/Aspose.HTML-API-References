---
title: "TypeInfo クラス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.dom.TypeInfo クラス。TypeInfo は、ドキュメントに関連付けられたスキーマで指定された Element または Attr ノードから参照される型を表します。"
type: docs

url: /ja/java/com.aspose.html.dom/typeinfo/
---
## TypeInfo class

TypeInfo は、ドキュメントに関連付けられたスキーマで指定された、Element または Attr ノードから参照される型を表します。

```java
public class TypeInfo : DOMObject
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [getTypeName](../../com.aspose.html.dom/typeinfo/typename/) 関連する要素または属性に対して宣言された型の名前、または不明な場合は null。 |
| [getTypeNamespace](../../com.aspose.html.dom/typeinfo/typepackage/) 型パッケージを取得します。関連する要素または属性に対して宣言された型のパッケージ、または要素に宣言がない場合やパッケージ情報が利用できない場合は null。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | このメソッドは ECMAScript オブジェクトを取得するために使用されます。 |
| [isDerivedFrom](../../com.aspose.html.dom/typeinfo/isderivedfrom/)(String, String, ulong) | このメソッドは、参照型定義（つまりメソッドが呼び出されている TypeInfo）と他の型定義（パラメータとして渡されたもの）との間に派生関係があるかどうかを返します。 |

## フィールド

| 名前 | 説明 |
| --- | --- |
| const [DERIVATION_EXTENSION](../../com.aspose.html.dom/typeinfo/derivation_extension/) | ドキュメントのスキーマが XML スキーマ [XML Schema Part 1] の場合、この定数は拡張による派生を表します。 |
| const [DERIVATION_LIST](../../com.aspose.html.dom/typeinfo/derivation_list/) | ドキュメントのスキーマが XML スキーマ [XML Schema Part 1] の場合、この定数はリストを表します。 |
| const [DERIVATION_RESTRICTION](../../com.aspose.html.dom/typeinfo/derivation_restriction/) | ドキュメントのスキーマが XML スキーマ [XML Schema Part 1] の場合、この定数は複合型が関与している場合は制限による派生、単純型が関与している場合は制限を表します。 |
| const [DERIVATION_UNION](../../com.aspose.html.dom/typeinfo/derivation_union/) | ドキュメントのスキーマが XML スキーマ [XML Schema Part 1] の場合、この定数は単純型が関与している場合の合併を表します。 |

### 関連項目

* class [DOMObject](../domobject/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
