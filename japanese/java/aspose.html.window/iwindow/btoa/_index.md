---
title: "IWindow.Btoa"
second_title: "Aspose.HTML for Java API リファレンス"
description: "IWindow メソッド。入力データを Unicode 文字列（範囲 U+0000 から U+00FF の文字のみで、各文字は 0x00 から 0xFF のバイナリバイトを表す）として受け取り、Base64 表現に変換して返す。"
type: docs

url: /ja/java/com.aspose.html.window/iwindow/btoa/
---
## IWindow.Btoa method

入力データを、U+0000 から U+00FF の範囲の文字のみを含む Unicode 文字列として受け取り、各文字が 0x00 から 0xFF のバイナリバイトを表すものとして、Base64 表現に変換し、返します。

```java
public String Btoa(String data)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| データ | 文字列 | 範囲 U+0000 から U+00FF の文字のみを含む Unicode 文字列。 |

### 戻り値

Base64 文字列。

### 例外

| 例外 | 条件 |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | 入力文字列に範囲外の文字が含まれている場合、"InvalidCharacterError" DOMException 例外をスローする。 |

### 関連項目

* interface [IWindow](../)
* package [com.aspose.html.window](../../../com.aspose.html.window/)
* package [Aspose.HTML](../../../)
