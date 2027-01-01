---
title: "IEventListener インターフェイス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.dom.events.IEventListener インターフェイス。インターフェイスはイベント処理の主要な手段です。ユーザーはインターフェイスを実装し、メソッドを使用してリスナーを登録します。ユーザーは使用後にリスナーを削除する必要があります。"
type: docs

url: /ja/java/com.aspose.html.dom.events/ieventlistener/
---
## IEventListener interface

このインターフェイスは、イベント処理の主要な手段です。ユーザーはインターフェイスを実装し、メソッドを使用してリスナーを登録します。リスナーの使用が完了したら、ユーザーはそれを削除すべきです。

```java
public interface IEventListener
```

## メソッド

| 名前 | 説明 |
| --- | --- |
| [handleEvent](../../com.aspose.html.dom.events/ieventlistener/handleevent/)(Event) | このメソッドは、インターフェイスが登録されたタイプのイベントが発生するたびに呼び出されます。 |

## Remarks

Node を cloneNode メソッドでコピーすると、ソース Node に付随していた Event Listeners はコピーされた Node には付随しません。同じ Event Listeners を新しく作成されたコピーに追加したい場合、ユーザーは手動で追加しなければなりません。

### 関連項目

* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
