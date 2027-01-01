---
title: "ICSS2Properties.SpeechRate"
second_title: "Aspose.HTML for Java API リファレンス"
description: "ICSS2Properties プロパティ。このプロパティは話す速度を指定します。絶対キーワード値と相対キーワード値の両方が font-size と比較して使用可能であることに注意してください。値は以下の意味を持ちます。"
type: docs

url: /ja/java/com.aspose.html.dom.css/icss2properties/speechrate/
---
## ICSS2Properties.SpeechRate property

このプロパティは話す速度を指定します。絶対キーワード値と相対キーワード値の両方が（['font-size'](https://www.w3.org/TR/1998/REC-CSS2-19980512/fonts.html#propdef-font-size) と比較して）使用可能であることに注意してください。値は以下の意味を持ちます：

'[number](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-number)' - 1 分間あたりの単語数で話す速度を指定します。この量は言語によって多少異なりますが、音声合成器で広くサポートされています。

x-slow - 1 分間あたり 80 語に相当します。

slow - 1 分間あたり 120 語に相当します。

medium - 1 分間あたり 180〜200 語に相当します。

fast - 1 分間あたり 300 語に相当します。

x-fast - 1 分間あたり 500 語に相当します。

faster - 現在の話す速度に 1 分間あたり 40 語を加えます。

slower - 現在の話す速度から 1 分間あたり 40 語を減らします。

```java
public String SpeechRate { get; set; }
```

### 戻り値

speech-rate プロパティ

### 関連項目

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
