---
title: "ICSS2Properties.TextDecoration"
second_title: "Aspose.HTML for Java API リファレンス"
description: "ICSS2Properties プロパティ。このプロパティは要素のテキストに追加される装飾を記述します。ブロックレベル要素に指定された場合、要素のすべてのインラインレベルの子孫に影響します。インラインレベル要素に指定または影響を与える場合、要素によって生成されるすべてのボックスに影響します。要素にコンテンツやテキストコンテンツがない場合（例：HTML の IMG 要素）、ユーザーエージェントはこのプロパティを無視しなければなりません。"
type: docs

url: /ja/java/com.aspose.html.dom.css/icss2properties/textdecoration/
---
## ICSS2Properties.TextDecoration property

このプロパティは要素のテキストに追加される装飾を記述します。プロパティが [block-level](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#block-level) 要素に指定された場合、要素のすべてのインラインレベルの子孫に影響します。プロパティが [inline-level](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#inline-level) 要素に指定（または影響）された場合、要素によって生成されるすべてのボックスに影響します。要素にコンテンツやテキストコンテンツがない場合（例：HTML の IMG 要素）、ユーザーエージェントはこのプロパティを [ignore](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#ignore) しなければなりません。

値は以下の意味を持ちます：

none - テキスト装飾を行わない。underline - 各行のテキストに下線が付く。overline - 各行のテキストの上に線が付く。line-through - 各行のテキストに中間に線が入る。blink - テキストが点滅する（表示と非表示が交互に切り替わる）。

```java
public String TextDecoration { get; set; }
```

### 戻り値

text-decoration プロパティ

### 関連項目

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
