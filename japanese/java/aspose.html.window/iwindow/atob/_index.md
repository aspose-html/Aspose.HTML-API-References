---
title: "IWindow.Atob"
second_title: "Aspose.HTML for Java API リファレンス"
description: "IWindow メソッド。Base64 エンコードされたバイナリデータを含む Unicode 文字列を入力として受け取り、デコードして、範囲 U+0000 から U+00FF の文字で構成される文字列を返す。各文字は 0x00 から 0xFF のバイナリバイトを表す。"
type: docs

url: /ja/java/com.aspose.html.window/iwindow/atob/
---
## IWindow.Atob method

入力データを、Base64 エンコードされたバイナリデータを含む Unicode 文字列として受け取り、デコードし、U+0000 から U+00FF の範囲の文字で構成された文字列を返します。各文字は 0x00 から 0xFF のバイナリバイトを表します。

```java
public String Atob(String data)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| データ | 文字列 | Base64 エンコードされたバイナリデータを含む Unicode 文字列。 |

### 戻り値

U+0000 から U+00FF の範囲の文字で構成される文字列

### 例外

| 例外 | 条件 |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | 入力文字列が有効な base64 データでない場合、\"InvalidCharacterError\" DOMException をスローします。 |

### 関連項目

* interface [IWindow](../)
* package [com.aspose.html.window](../../../com.aspose.html.window/)
* package [Aspose.HTML](../../../)
