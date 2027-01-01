---
title: "IDocumentEvent.CreateEvent"
second_title: "Aspose.HTML for Java API リファレンス"
description: "IDocumentEvent メソッド。createEvent メソッドは、ユーザーが自分で Event を作成するのが不便または不要な場合に Event を作成するために使用されます。"
type: docs

url: /ja/java/com.aspose.html.dom.events/idocumentevent/createevent/
---
## IDocumentEvent.CreateEvent method

createEvent メソッドは、ユーザーが自らイベントを作成するのが不便または不要な場合に、イベントを作成するために使用されます。

```java
public Event CreateEvent(String eventType)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| eventType | 文字列 | eventType パラメータは作成するインターフェイスのタイプを指定します。指定されたインターフェイスが実装でサポートされている場合、このメソッドは要求されたインターフェイス型の新しいインスタンスを返します。メソッドを介してディスパッチされる場合は、作成後に適切なメソッドを呼び出して値を初期化する必要があります。このメソッドは、ユーザーが自分で作成するのが不便または不要な s を作成する際に使用されます。実装が不十分な場合、ユーザーは独自の実装を提供してこのメソッドで使用することができます。 |

### 戻り値

指定されたイベントタイプの新しく作成されたイベントを返します。

### 例外

| 例外 | 条件 |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: 実装が要求されたインターフェイスのタイプをサポートしていない場合に発生します。 |

### 関連項目

* class [Event](../../event/)
* interface [IDocumentEvent](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
