---
title: "InputElement クラス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.forms.InputElement クラス。InputElement は HTMLInputElement に関連付けられたラッパーを表します。"
type: docs

url: /ja/java/com.aspose.html.forms/inputelement/
---
## InputElement class

InputElement は HTMLInputElement に関連付けられたラッパーを表します。

```java
public class InputElement : FormElement<HTMLInputElement>
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [getElementType](../../com.aspose.html.forms/formelement/elementtype/) 要素のタイプを取得します。 |
| [getHtmlElement](../../com.aspose.html.forms/formelement-1/htmlelement/) |
| [id](../../com.aspose.html.forms/inputelement/id/) { get; set; } | 入力要素の Id 属性を表します。 |
| [getList](../../com.aspose.html.forms/inputelement/list/) はオプションのリストを表します。 |
| [name](../../com.aspose.html.forms/inputelement/name/) { get; set; } | 入力要素の name 属性を表します。 |
[getType]
[setType] Type of the form control. |
| [value](../../com.aspose.html.forms/inputelement/value/) { get; set; } | 入力要素の文字列値を表し、'value' 属性に直接マッピングされます。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [addFile](../../com.aspose.html.forms/inputelement/addfile/)(String) | このメソッドは、次の Web リクエスト時に送信される [`Files`](../../com.aspose.html/htmlinputelement/files/) コレクションにファイルを追加します。 |
| [getCheckboxValue](../../com.aspose.html.forms/inputelement/getcheckboxvalue/)() | チェックボックスタイプの入力要素のチェック状態を返します。 |
| [getColorValue](../../com.aspose.html.forms/inputelement/getcolorvalue/)() | このメソッドは値をカラーとして取得するために使用します。入力要素のタイプが \"color\" の場合にのみ有効です。 |
| [getDateTimeLocalValue](../../com.aspose.html.forms/inputelement/getdatetimelocalvalue/)() | このメソッドは値を DateTime オブジェクトとして取得するために使用します。入力要素のタイプが \"datetime-local\" の場合にのみ有効です。 |
| [getDateValue](../../com.aspose.html.forms/inputelement/getdatevalue/)() | このメソッドは値を DateTime オブジェクトとして取得するために使用します。入力要素のタイプが \"date\" の場合にのみ有効です。 |
| [getEmailValue](../../com.aspose.html.forms/inputelement/getemailvalue/)() | このメソッドは値をメール文字列オブジェクトとして取得するために使用します。入力要素のタイプが \"email\" の場合にのみ有効です。 |
| [getMonthValue](../../com.aspose.html.forms/inputelement/getmonthvalue/)() | このメソッドは値を DateTime オブジェクトとして取得するために使用します。入力要素のタイプが \"month\" の場合にのみ有効です。 |
| [getNumberValue](../../com.aspose.html.forms/inputelement/getnumbervalue/)() | このメソッドは値を数値として取得するために使用します。入力要素のタイプが \"number\" の場合にのみ有効です。 |
| [getPasswordValue](../../com.aspose.html.forms/inputelement/getpasswordvalue/)() | このメソッドは値をパスワード文字列オブジェクトとして取得するために使用します。入力要素のタイプが \"password\" の場合にのみ有効です。 |
| [getRadioValue](../../com.aspose.html.forms/inputelement/getradiovalue/)() | ラジオタイプの入力要素のチェック状態を返します。 |
| [getTimeValue](../../com.aspose.html.forms/inputelement/gettimevalue/)() | このメソッドは値を TimeSpan オブジェクトとして取得するために使用します。入力要素のタイプが \"time\" の場合にのみ有効です。 |
| [getUrlValue](../../com.aspose.html.forms/inputelement/geturlvalue/)() | このメソッドは値を [`Url`](../../com.aspose.html/url/) オブジェクトとして取得するために使用します。入力要素のタイプが \"url\" の場合にのみ有効です。 |
| [getWeekValue](../../com.aspose.html.forms/inputelement/getweekvalue/)() | このメソッドは、値を week 文字列として取得するために使用されます。入力要素のタイプが "week" のみの場合にこのメソッドは有効です。 |
| [setCheckboxValue](../../com.aspose.html.forms/inputelement/setcheckboxvalue/)(bool) | チェックボックスタイプの入力要素のチェック状態を設定します。 |
| [setColorValue](../../com.aspose.html.forms/inputelement/setcolorvalue/)(Color) | このメソッドは、入力要素の値として色を設定するために使用されます。入力要素のタイプが "color" のみの場合にこのメソッドは有効です。 |
| [setDateTimeLocalValue](../../com.aspose.html.forms/inputelement/setdatetimelocalvalue/)(DateTime) | このメソッドは、入力要素の値として DateTime オブジェクトを設定するために使用されます。入力要素のタイプが "datetime-local" のみの場合にこのメソッドは有効です。 |
| [setDateValue](../../com.aspose.html.forms/inputelement/setdatevalue/)(DateTime) | このメソッドは、入力要素の値として DateTime オブジェクトを設定するために使用されます。入力要素のタイプが "date" のみの場合にこのメソッドは有効です。 |
| [setEmailValue](../../com.aspose.html.forms/inputelement/setemailvalue/)(String) | このメソッドは、入力要素の値として email 文字列を設定するために使用されます。入力要素のタイプが "email" のみの場合にこのメソッドは有効です。 |
| [setMonthValue](../../com.aspose.html.forms/inputelement/setmonthvalue/)(DateTime) | このメソッドは、入力要素の値として DateTime オブジェクトを設定するために使用されます。入力要素のタイプが "month" のみの場合にこのメソッドは有効です。 |
| [setNumberValue](../../com.aspose.html.forms/inputelement/setnumbervalue/)(float) | このメソッドは、入力要素の値として数値を設定するために使用されます。入力要素のタイプが "number" のみの場合にこのメソッドは有効です。 |
| [setPasswordValue](../../com.aspose.html.forms/inputelement/setpasswordvalue/)(String) | このメソッドは、入力要素の値として password 文字列を設定するために使用されます。入力要素のタイプが "password" のみの場合にこのメソッドは有効です。 |
| [setRadioValue](../../com.aspose.html.forms/inputelement/setradiovalue/)(bool) | ラジオタイプの入力要素のチェック状態を設定します。 |
| [setTimeValue](../../com.aspose.html.forms/inputelement/settimevalue/)(TimeSpan) | このメソッドは、入力要素の値として TimeSpan オブジェクトを設定するために使用されます。入力要素のタイプが "time" のみの場合にこのメソッドは有効です。 |
| [setUrlValue](../../com.aspose.html.forms/inputelement/seturlvalue/)(Url) | このメソッドは、入力要素の値として [`Url`](../../com.aspose.html/url/) オブジェクトを設定するために使用されます。入力要素のタイプが "url" のみの場合にこのメソッドは有効です。 |
| [setWeekValue](../../com.aspose.html.forms/inputelement/setweekvalue/)(String) | このメソッドは、入力要素の値として 'week' 文字列を設定するために使用されます。入力要素のタイプが "week" のみの場合にこのメソッドは有効です。 |

### 関連項目

* class [FormElement&lt;T&gt;](../formelement-1/)
* class [HTMLInputElement](../../com.aspose.html/htmlinputelement/)
* package [com.aspose.html.forms](../../com.aspose.html.forms/)
* package [Aspose.HTML](../../)
