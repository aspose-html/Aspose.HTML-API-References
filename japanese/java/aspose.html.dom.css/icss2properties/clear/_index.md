---
title: "ICSS2Properties.Clear"
second_title: "Aspose.HTML for Java API リファレンス"
description: "ICSS2Properties プロパティ。このプロパティは、要素のボックスのどの側が以前のフロートボックスに隣接できないかを示します。要素自体にフロートした子要素がある場合、clear プロパティはそれらには影響しません。"
type: docs

url: /ja/java/com.aspose.html.dom.css/icss2properties/clear/
---
## ICSS2Properties.Clear property

このプロパティは、要素のボックス（複数可）のどの側が以前のフロートボックスに隣接できないかを示します。（要素自体にフロートした子要素がある場合もあり、その場合は 'clear' プロパティは影響しません。）

このプロパティはブロックレベル要素（フロートを含む）にのみ指定できます。コンパクトボックスやランインボックスの場合、このプロパティはそれらが属する最終ブロックボックスに適用されます。

非フロートブロックボックスに適用された場合、値は以下の意味を持ちます：

left - 生成されたボックスの上余白が十分に増加し、上罫線がソース文書で以前の要素から生成された左フロートボックスの下外側エッジより下になるようにします。right - 生成されたボックスの上余白が十分に増加し、上罫線がソース文書で以前の要素から生成された右フロートボックスの下外側エッジより下になるようにします。both - 生成されたボックスがソース文書で以前の要素のすべてのフロートボックスの下に移動します。none - フロートに対するボックスの位置に制約はありません。

```java
public String Clear { get; set; }
```

### 戻り値

clear プロパティ

### 関連項目

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
