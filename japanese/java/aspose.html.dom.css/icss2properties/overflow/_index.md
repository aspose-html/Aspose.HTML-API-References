---
title: "ICSS2Properties.Overflow"
second_title: "Aspose.HTML for Java API リファレンス"
description: "ICSS2Properties プロパティ。このプロパティは、ブロックレベル要素のコンテンツが、コンテンツの包含ブロックとして機能する要素のボックスを超えてオーバーフローしたときにクリップされるかどうかを指定します。値は次の意味があります"
type: docs

url: /ja/java/com.aspose.html.dom.css/icss2properties/overflow/
---
## ICSS2Properties.Overflow property

このプロパティは、ブロックレベル要素のコンテンツが、コンテンツの包含ブロックとして機能する要素のボックスを超えてオーバーフローしたときにクリップされるかどうかを指定します。値は次の意味があります:

visible - この値はコンテンツがクリップされず、ブロックボックスの外側に描画される可能性があることを示します。hidden - この値はコンテンツがクリップされ、クリッピング領域外のコンテンツを表示するスクロール機構を提供すべきでないことを示します。ユーザーはクリップされたコンテンツにアクセスできません。クリッピング領域のサイズと形状は ['clip'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visufx.html#propdef-clip) プロパティで指定されます。scroll - この値はコンテンツがクリップされ、ユーザーエージェントが画面上に表示されるスクロール機構（スクロールバーやパンナーなど）を使用する場合、その機構をコンテンツがクリップされているかどうかに関わらずボックスに表示すべきことを示します。これにより、動的環境でスクロールバーの出現・消失による問題を回避できます。この値が指定され、対象メディアが 'print' または 'projection' の場合、オーバーフローしたコンテンツは印刷されるべきです。auto - 'auto' の動作はユーザーエージェント依存ですが、オーバーフローしたボックスに対してスクロール機構を提供すべきです。

```java
public String Overflow { get; set; }
```

### 戻り値

overflow プロパティ

### 関連項目

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
