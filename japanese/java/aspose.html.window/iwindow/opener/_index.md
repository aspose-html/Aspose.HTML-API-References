---
title: "IWindow.Opener"
second_title: "Aspose.HTML for Java API リファレンス"
description: "IWindow プロパティ。Window オブジェクトの opener IDL 属性を取得した場合、現在のブラウジングコンテキストが作成された元のブラウジングコンテキスト（opener ブラウジングコンテキスト）が存在し、かつ利用可能で、かつ現在のブラウジングコンテキストがその opener を放棄していない場合は、WindowProxy オブジェクトを返す。そうでない場合は null を返す。設定時に新しい値が null の場合、現在のブラウジングコンテキストは opener を放棄しなければならない。新しい値がそれ以外の場合、ユーザーエージェントは Window オブジェクトの内部メソッド DefineOwnProperty を呼び出し、プロパティ名 \"opener\" をキーとして、プロパティ記述子 { Value: value, Writable: true, Enumerable: true, Configurable: true } を渡す。ここで value は新しい値である。"
type: docs

url: /ja/java/com.aspose.html.window/iwindow/opener/
---
## IWindow.Opener property

Window オブジェクトの opener IDL 属性を取得した場合、現在のブラウジングコンテキストが作成された元のブラウジングコンテキスト（その opener ブラウジングコンテキスト）が存在し、利用可能で、かつ現在のブラウジングコンテキストがその opener を放棄していないときは WindowProxy オブジェクトを返す。そうでなければ null を返す。設定時に新しい値が null の場合、現在のブラウジングコンテキストは opener を放棄しなければならない。新しい値がそれ以外の場合、ユーザーエージェントは Window オブジェクトの内部メソッド [[DefineOwnProperty]] を呼び出し、プロパティ名 "opener" をプロパティキーとして、プロパティ記述子 { [[Value]]: value, [[Writable]]: true, [[Enumerable]]: true, [[Configurable]]: true } を渡す。ここで value は新しい値である。

```java
public IWindow Opener { get; }
```

### Property Value

opener。

### 関連項目

* interface [IWindow](../)
* package [com.aspose.html.window](../../../com.aspose.html.window/)
* package [Aspose.HTML](../../../)
