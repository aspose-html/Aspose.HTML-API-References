---
title: "IStyleSheetList.Item"
second_title: "Aspose.HTML for Java API リファレンス"
description: "IStyleSheetList プロパティ。itemindex メソッドはコレクション内の index 番目の CSS スタイルシートを返す必要があります。コレクションに index 番目のオブジェクトが存在しない場合、メソッドは null を返さなければなりません。"
type: docs

url: /ja/java/com.aspose.html.dom.css/istylesheetlist/item/
---
## IStyleSheetList indexer

item(index) メソッドはコレクション内の index 番目の [`CSS style sheet`](../../icssstylesheet/) を返す必要があります。コレクションに index 番目のオブジェクトが存在しない場合、メソッドは null を返さなければなりません。

```java
public ICSSStyleSheet this[int index] { get; }
```

### 戻り値

1つの [`CSSStyleSheet`](../../icssstylesheet/) オブジェクト、またはこのインデックスに対応するものが存在しない場合は null。

### Property Value

返されるコレクション内の項目のインデックスを示す整数。

## Remarks

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

参照

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-stylesheetlist-item](https://drafts.csswg.org/cssom/#dom-stylesheetlist-item) – The CSSOM definition.

### 関連項目

* interface [ICSSStyleSheet](../../icssstylesheet/)
* interface [IStyleSheetList](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
