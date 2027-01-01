---
title: "EventTarget.RemoveEventListener"
second_title: "Aspose.HTML for Java API リファレンス"
description: "EventTarget メソッド。このメソッドはイベントターゲットからイベントリスナーを削除することを可能にします。イベントの処理中にリスナーが削除された場合、現在のアクションではトリガーされません。削除されたイベントリスナーは二度と呼び出されることはありません"
type: docs

url: /ja/java/com.aspose.html.dom/eventtarget/removeeventlistener/
---
## RemoveEventListener(String, DOMEventHandler, bool) {#removeeventlistener}

このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。

```java
public void RemoveEventListener(String type, DOMEventHandler handler, bool useCapture)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| type | 文字列 | 削除される対象のイベントタイプを指定します。 |
| ハンドラ | DOMEventHandler | パラメーターは削除される対象を示します。 |
| useCapture | Boolean | 削除される EventListener がキャプチャリングリスナーとして登録されていたかどうかを指定します。リスナーが 2 回登録されている場合（1 回はキャプチャあり、もう 1 回はなし）、それぞれを個別に削除する必要があります。キャプチャリングリスナーの削除は、同じリスナーの非キャプチャリングバージョンには影響せず、その逆も同様です。 |

### 関連項目

* delegate [DOMEventHandler](../../../com.aspose.html.dom.events/domeventhandler/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## RemoveEventListener(String, IEventListener) {#removeeventlistener_1}

このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。

```java
public void RemoveEventListener(String type, IEventListener listener)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| type | 文字列 | 削除される対象のイベントタイプを指定します。 |
| リスナー | IEventListener | パラメーターは削除される対象を示します。 |

### 関連項目

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## RemoveEventListener(String, IEventListener, bool) {#removeeventlistener_2}

このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。

```java
public void RemoveEventListener(String type, IEventListener listener, bool useCapture)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| type | 文字列 | 削除される対象のイベントタイプを指定します。 |
| リスナー | IEventListener | パラメーターは削除される対象を示します。 |
| useCapture | Boolean | 削除される EventListener がキャプチャリングリスナーとして登録されていたかどうかを指定します。リスナーが 2 回登録されている場合（1 回はキャプチャあり、もう 1 回はなし）、それぞれを個別に削除する必要があります。キャプチャリングリスナーの削除は、同じリスナーの非キャプチャリングバージョンには影響せず、その逆も同様です。 |

### 関連項目

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
