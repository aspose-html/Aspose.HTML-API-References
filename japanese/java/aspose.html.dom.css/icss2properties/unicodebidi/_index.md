---
title: "ICSS2Properties.UnicodeBidi"
second_title: "Aspose.HTML for Java API リファレンス"
description: "ICSS2Properties プロパティ。このプロパティの値は以下の意味を持ちます"
type: docs

url: /ja/java/com.aspose.html.dom.css/icss2properties/unicodebidi/
---
## ICSS2Properties.UnicodeBidi property

このプロパティの値は以下の意味を持ちます：

normal - 要素は双方向アルゴリズムに対して追加の埋め込みレベルを開きません。インラインレベルの要素の場合、暗黙の再配置は要素境界を越えて機能します。embed - 要素がインラインレベルの場合、この値は双方向アルゴリズムに対して追加の埋め込みレベルを開きます。この埋め込みレベルの方向は ['direction'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-direction) プロパティで指定されます。要素内部では、再配置は暗黙的に行われます。これは、要素の先頭に LRE (U+202A; for 'direction: ltr') または RLE (U+202B; for 'direction: rtl') を追加し、要素の末尾に PDF (U+202C) を付加することに相当します。bidi-override - 要素がインラインレベル、またはインラインレベル要素のみを含むブロックレベル要素の場合、これによりオーバーライドが作成されます。つまり、要素内部の再配置は ['direction'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-direction) プロパティに従って厳密に順序付けられ、双方向アルゴリズムの暗黙的部分は無視されます。これは、要素の先頭に LRO (U+202D; for 'direction: ltr') または RLO (U+202E; for 'direction: rtl') を追加し、要素の末尾に PDF (U+202C) を付加することに相当します。

```java
public String UnicodeBidi { get; set; }
```

### 戻り値

unicode-bidi プロパティ

### 関連項目

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
