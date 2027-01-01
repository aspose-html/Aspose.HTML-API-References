---
title: "IWindow インターフェイス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.window.IWindow インターフェイス。window オブジェクトは DOM ドキュメントを含むウィンドウを表します。"
type: docs

url: /ja/java/com.aspose.html.window/iwindow/
---
## IWindow interface

window オブジェクトは、DOM ドキュメントを含むウィンドウを表します。

```java
public interface IWindow : IDisposable, IDocumentView, IEventTarget, IGlobalEventHandlers, 
    IWindowEventHandlers, IWindowTimers
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [getDocument](../../com.aspose.html.window/iwindow/document/) document 属性は Window オブジェクトの最新の Document オブジェクトを返す必要があります。 |
| [getFrameElement](../../com.aspose.html.window/iwindow/frameelement/) Document の frameElement オブジェクトです。 |
| [getLocalStorage](../../com.aspose.html.window/iwindow/localstorage/) ユーザーエージェントにキー/バリューのペアを保存できる Storage オブジェクトを返します。 |
| [getLocation](../../com.aspose.html.window/iwindow/location/) Window インターフェイスの location 属性は、その Window オブジェクトの Document に対する Location オブジェクトを返す必要があります。 |
[getName]
[setName] The name attribute of the Window object must, on getting, return the current name of the browsing context, and, on setting, set the name of the browsing context to the new value. |
| [getOpener](../../com.aspose.html.window/iwindow/opener/) Window オブジェクトの opener IDL 属性は、取得時に現在の閲覧コンテキストが作成された元の閲覧コンテキスト（opener 閲覧コンテキスト）の WindowProxy オブジェクトを返します。ただし、該当するコンテキストが存在し、利用可能であり、かつ現在の閲覧コンテキストが opener を放棄していない場合に限ります。条件を満たさない場合は null を返します。設定時に新しい値が null の場合、現在の閲覧コンテキストは opener を放棄します。新しい値がそれ以外の場合、ユーザーエージェントは Window オブジェクトの内部メソッド [[DefineOwnProperty]] を呼び出し、プロパティ名 "opener" をキーとして、プロパティ記述子 { [[Value]]: value, [[Writable]]: true, [[Enumerable]]: true, [[Configurable]]: true }（value は新しい値）を渡す必要があります。 |
| [getParent](../../com.aspose.html.window/iwindow/parent/) 閲覧コンテキスト b 内の Document の Window オブジェクトにある parent IDL 属性は、親閲覧コンテキストが存在する場合（すなわち b が子閲覧コンテキストである場合）にはその WindowProxy オブジェクトを返し、存在しない場合（トップレベル閲覧コンテキストまたは分離されたネスト閲覧コンテキストの場合）にはコンテキスト b 自身の WindowProxy オブジェクトを返します。 |
| [getSelf](../../com.aspose.html.window/iwindow/self/) Window オブジェクトの閲覧コンテキストの WindowProxy オブジェクトを返します。 |
| [getTop](../../com.aspose.html.window/iwindow/top/) 閲覧コンテキスト b 内の Document の Window オブジェクトにある top IDL 属性は、トップレベル閲覧コンテキストが存在すればその WindowProxy オブジェクト（b がトップレベルの場合は自身の WindowProxy）を返し、存在しなければ自身の WindowProxy オブジェクトを返します（例：分離されたネスト閲覧コンテキストの場合）。 |
| [getWindow](../../com.aspose.html.window/iwindow/window/) Window オブジェクトの閲覧コンテキストの WindowProxy オブジェクトを返します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [alert](../../com.aspose.html.window/iwindow/alert/)(String) | 指定されたメッセージでモーダルアラートを表示し、ユーザーが閉じるまで待機します。 |
| [atob](../../com.aspose.html.window/iwindow/atob/)(String) | 入力データを、Base64 エンコードされたバイナリデータを含む Unicode 文字列として受け取り、デコードし、U+0000 から U+00FF の範囲の文字で構成された文字列を返します。各文字は 0x00 から 0xFF のバイナリバイトを表します。 |
| [btoa](../../com.aspose.html.window/iwindow/btoa/)(String) | 入力データを、U+0000 から U+00FF の範囲の文字のみを含む Unicode 文字列として受け取り、各文字が 0x00 から 0xFF のバイナリバイトを表すものとして、Base64 表現に変換し、返します。 |
| [confirm](../../com.aspose.html.window/iwindow/confirm/)(String) | 指定されたメッセージでモーダルの OK/Cancel プロンプトを表示し、ユーザーが操作するまで待機し、ユーザーが OK をクリックした場合は true、Cancel をクリックした場合は false を返します。 |
| [matchMedia](../../com.aspose.html.window/iwindow/matchmedia/)(String) | 新しい MediaQueryList オブジェクトを返します。このオブジェクトは、ドキュメントがメディアクエリ文字列に一致するかどうかを判定したり、一致（または不一致）を検出するためにドキュメントを監視したりするのに使用できます。CSSOM View Module 仕様をご覧ください: [https://www.w3.org/TR/cssom-view/#extensions-to-the-window-interface](https://www.w3.org/TR/cssom-view/#extensions-to-the-window-interface) |
| [prompt](../../com.aspose.html.window/iwindow/prompt/)(String, String) | 指定されたメッセージでモーダルテキストフィールドのプロンプトを表示し、ユーザーがそれを閉じるのを待って、ユーザーが入力した値を返します。ユーザーがプロンプトをキャンセルした場合は、代わりに null を返します。第2引数が存在する場合、指定された値がデフォルトとして使用されます。 |

### 関連項目

* interface [IDocumentView](../../com.aspose.html.dom.views/idocumentview/)
* interface [IEventTarget](../../com.aspose.html.dom.events/ieventtarget/)
* interface [IGlobalEventHandlers](../../com.aspose.html.dom/iglobaleventhandlers/)
* interface [IWindowEventHandlers](../iwindoweventhandlers/)
* interface [IWindowTimers](../iwindowtimers/)
* package [com.aspose.html.window](../../com.aspose.html.window/)
* package [Aspose.HTML](../../)
