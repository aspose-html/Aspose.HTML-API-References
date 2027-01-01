---
title: "ICSS2Properties.Size"
second_title: "Aspose.HTML for Java API リファレンス"
description: "ICSS2Properties プロパティ。このプロパティはページボックスのサイズと向きを指定します"
type: docs

url: /ja/java/com.aspose.html.dom.css/icss2properties/size/
---
## ICSS2Properties.Size property

このプロパティはページボックスのサイズと向きを指定します。

ページボックスのサイズは「absolute」（固定サイズ）または「relative」（スケーラブルで、利用可能な用紙サイズに合わせる）にすることができます。relative ページボックスは、ユーザーエージェントが文書を拡大縮小し、目標サイズを最適に活用できるようにします。

['size'](https://www.w3.org/TR/1998/REC-CSS2-19980512/page.html#propdef-size) プロパティの 3 つの値が relative ページボックスを作成します:

auto - ページボックスは対象シートのサイズと向きに設定されます。landscape - 対象の向きを上書きします。ページボックスは対象と同じサイズで、長辺が水平になります。portrait - 対象の向きを上書きします。ページボックスは対象と同じサイズで、短辺が水平になります。

```java
public String Size { get; set; }
```

### 戻り値

size プロパティ

### 関連項目

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
