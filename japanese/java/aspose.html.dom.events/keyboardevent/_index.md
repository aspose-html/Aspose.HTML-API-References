---
title: "KeyboardEvent クラス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.dom.events.KeyboardEvent クラス。KeyboardEvent インターフェイスは、キーボードデバイスに関連する特定のコンテキスト情報を提供します。各キーボードイベントは値を使用してキーを参照します。キーボードイベントは通常、フォーカスを持つ要素に対して発生します。"
type: docs

url: /ja/java/com.aspose.html.dom.events/keyboardevent/
---
## KeyboardEvent class

KeyboardEvent インターフェイスは、キーボードデバイスに関連する特定のコンテキスト情報を提供します。各キーボードイベントは、値を使用してキーを参照します。キーボードイベントは、通常、フォーカスがある要素に対して送信されます。

```java
public class KeyboardEvent : UIEvent
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [KeyboardEvent](keyboardevent/#constructor)(String) | 新しい `KeyboardEvent` クラスのインスタンスを初期化します。 |
| [KeyboardEvent](keyboardevent/#constructor_1)(String, IDictionary&lt;String, object&gt;) |  |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [getAltKey](../../com.aspose.html.dom.events/keyboardevent/altkey/) Alt (alternative) (または \"Option\") キー修飾子が有効だった場合は true。 この属性の初期化されていない値は false である必要があります。 |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) イベントがバブリングイベントかどうかを示すために使用されます。イベントがバブリングできる場合は true、そうでない場合は false です。 |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) イベントがデフォルトのアクションを防止できるかどうかを示すために使用されます。デフォルトのアクションが防止できる場合は true、そうでない場合は false です。 |
| [getCode](../../com.aspose.html.dom.events/keyboardevent/code/) コードは、押された物理キーを識別する文字列を保持します。現在のキーボードレイアウトや修飾キーの状態の影響を受けず、特定のキーは常に同じ値を返します。 |
| [getCtrlKey](../../com.aspose.html.dom.events/keyboardevent/ctrlkey/) Control (control) キー修飾子が有効だった場合は true。 この属性の初期化されていない値は false である必要があります。 |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) 現在処理中の [`IEventTarget`](../ieventtarget/) と、その [`IEventListener`](../ieventlistener/) を示すために使用されます。これはキャプチャおよびバブリング時に特に有用です。 |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) cancelable 属性が true のときに preventDefault() が呼び出された場合は true を返し、そうでない場合は false を返します。 |
| [getDetail](../../com.aspose.html.dom.events/uievent/detail/) イベントの種類に応じた詳細情報を指定します。 |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) 現在評価中のイベントフローのフェーズを示すために使用されます。 |
| [getIsComposing](../../com.aspose.html.dom.events/keyboardevent/iscomposing/) キーイベントが合成セッションの一部として発生した場合は true（つまり、compositionstart イベントの後で、対応する compositionend イベントの前）。 この属性の初期化されていない値は false である必要があります。 |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) isTrusted 属性は初期化時の値を返す必要があります。イベントが作成されると、この属性は false に初期化されます。 |
| [getKey](../../com.aspose.html.dom.events/keyboardevent/key/) キーは押されたキーのキー値を保持します。値に印字可能な表現がある場合、空でない Unicode 文字列でなければならず、本仕様で定義されたキー値決定アルゴリズムに従います。印字可能な表現がない制御キーの場合、キー値セットで定義されたキー値のいずれかでなければなりません。キーを特定できない実装はキー値 Unidentified を使用しなければなりません。 |
| [getLocation](../../com.aspose.html.dom.events/keyboardevent/location/) location 属性はデバイス上のキーの論理的な位置を示す指標を含みます。 |
| [getMetaKey](../../com.aspose.html.dom.events/keyboardevent/metakey/) Meta (Meta) キー修飾子が有効だった場合は true。 |
| [getRepeat](../../com.aspose.html.dom.events/keyboardevent/repeat/) キーが継続的に押された場合は true。キーを押し続けると、システム設定に従ったレートで keydown、beforeinput、input イベントがこの順序で繰り返し発生します。長押し動作を持つモバイルデバイスでは、repeat 属性が true の最初のキーイベントが長押しの指標となります。繰り返しが開始されるまでにキーを押し続ける必要がある時間は設定に依存します。 |
| [getShiftKey](../../com.aspose.html.dom.events/keyboardevent/shiftkey/) Shift (Shift) キー修飾子が有効だった場合は true。 |
| [getTarget](../../com.aspose.html.dom.events/event/target/) イベントが元々ディスパッチされた [`IEventTarget`](../ieventtarget/) を示すために使用されます。 |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) イベントが作成された時刻（エポックからのミリ秒）を指定するために使用されます。一部のシステムがこの情報を提供しない場合、timeStamp の値はすべてのイベントで利用できないことがあります。利用できない場合は 0 が返されます。エポック時刻の例としてはシステム起動時や 1970年1月1日 UTC 0:0:0 などがあります。 |
| [getType](../../com.aspose.html.dom.events/event/type/) イベントの名前（大文字小文字を区別しない）を表します。名前は XML 名である必要があります。 |
| [getView](../../com.aspose.html.dom.events/uievent/view/) view 属性はイベントが生成された Window を識別します。この属性の初期化されていない値は null である必要があります。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | このメソッドは ECMAScript オブジェクトを取得するために使用されます。 |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | [`InitEvent`](../event/initevent/) メソッドは、[`IDocumentEvent`](../idocumentevent/) インターフェイスを通じて作成された [`Event`](../event/) の値を初期化するために使用されます。 |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | イベントがキャンセル可能な場合、[`PreventDefault`](../event/preventdefault/) メソッドはイベントがキャンセルされることを示すために使用され、実装が通常行うデフォルトのアクションが実行されなくなります。 |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | このメソッドを呼び出すと、現在のリスナーの後に登録されたイベントリスナーにイベントが届くのを防止し、ツリー内でディスパッチされた場合は他のオブジェクトにも届かなくなります。 |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | [`StopPropagation`](../event/stoppropagation/) メソッドは、イベントフロー中のイベントのさらなる伝播を防止するために使用されます。 |

## フィールド

| 名前 | 説明 |
| --- | --- |
| const [DOM_KEY_LOCATION_LEFT](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_left/) | キーが左側の位置からアクティブ化された場合（このキーに複数の可能な位置がある場合）。 |
| const [DOM_KEY_LOCATION_NUMPAD](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_numpad/) | キーがテンキーまたはテンキーに対応する仮想キーからアクティブ化された場合（このキーに複数の可能な位置がある場合）。NumLock キーは常に DOM_KEY_LOCATION_STANDARD の位置でエンコードされる必要があります。 |
| const [DOM_KEY_LOCATION_RIGHT](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_right/) | キーが右側の位置からアクティブ化された場合（このキーに複数の可能な位置がある場合）。 |
| const [DOM_KEY_LOCATION_STANDARD](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_standard/) | キーは左または右バージョンとして区別されるべきではなく、（NumLock キーを除き）テンキーから、またはテンキーに対応する仮想キーから起源しません。 |

### 関連項目

* class [UIEvent](../uievent/)
* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
