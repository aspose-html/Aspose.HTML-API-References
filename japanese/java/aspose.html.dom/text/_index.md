---
title: "Text クラス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.dom.Text クラス。Text インターフェイスは CharacterData から継承し、Element または Attr の XML における文字データと呼ばれるテキスト内容を表します。"
type: docs

url: /ja/java/com.aspose.html.dom/text/
---
## Text class

Text インターフェイスは CharacterData から継承され、Element または Attr のテキストコンテンツ（XML では文字データと呼ばれる）を表します。

```java
public class Text : CharacterData
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Node インターフェイスの読み取り専用 baseURI プロパティは、ノードを含むドキュメントの絶対ベース URL を返します。 |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Node インターフェイスの読み取り専用 childNodes プロパティは、指定された要素の子ノードのライブ [`NodeList`](../../com.aspose.html.collections/nodelist/) を返します。最初の子ノードはインデックス 0 が割り当てられます。子ノードには要素、テキスト、コメントが含まれます。 |
| [data](../../com.aspose.html.dom/characterdata/data/) { get; set; } | このインターフェイスを実装するノードの文字データです。 |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) [`Node`](../node/) インターフェイスの読み取り専用 firstChild プロパティは、ツリー内のノードの最初の子ノードを返します。子ノードがない場合は null を返します。 |
| [getIsElementContentWhitespace](../../com.aspose.html.dom/text/iselementcontentwhitespace/) このテキストノードが要素コンテンツの空白（しばしば「無視できる空白」と呼ばれる）を含むかどうかを返します。 |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) 読み取り専用の lastChild プロパティ（[`Node`](../node/) インターフェイス）はノードの最後の子ノードを返します。親が要素の場合、子は通常要素ノード、テキストノード、またはコメントノードです。子要素が存在しない場合は null を返します |
| [getLength](../../com.aspose.html.dom/characterdata/length/) データおよび下記の subStringData メソッドで利用可能な 16 ビット単位の数を返します。この値はゼロになることがあり、つまり CharacterData ノードは空である可能性があります。 |
| [getLocalName](../../com.aspose.html.dom/node/localname/) このノードの修飾名のローカル部分を返します。[`ELEMENT_NODE`](../node/element_node/) および [`ATTRIBUTE_NODE`](../node/attribute_node/) 以外のタイプのノードや、[`Document.createElement()`](../document/createelement/) など DOM Level 1 のメソッドで作成されたノードの場合、常に null が返されます。 |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) Element.packageURI 読み取り専用プロパティは要素のパッケージ URI を返します。要素がパッケージに属していない場合は null です。 |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) 読み取り専用の nextSibling プロパティ（[`Node`](../node/) インターフェイス）は、指定されたノードの直後にある、親の [`childNodes`](../node/childnodes/) 内のノードを返します。指定されたノードが親要素の最後の子である場合は null を返します。 |
| [getNodeName](../../com.aspose.html.dom/text/nodename/) このノードの名前を、そのタイプに応じて返します。 |
| [getNodeType](../../com.aspose.html.dom/text/nodetype/) 基底オブジェクトのタイプを表すコードを返します。 |
| [nodeValue](../../com.aspose.html.dom/text/nodevalue/) { get; set; } | このノードの値（タイプに応じて）です。 |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) Node インターフェイスの読み取り専用 ownerDocument プロパティは、ノードのトップレベルのドキュメントオブジェクトを返します。 |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) 読み取り専用の parentElement プロパティ（[`Node`](../node/) インターフェイス）は、DOM ノードの親 [`Element`](../element/) を返します。ノードに親がない、または親が DOM Element でない場合は null です。 |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Node インターフェイスの読み取り専用 parentNode プロパティは、DOM ツリー内で指定されたノードの親を返します。 |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | prefix 読み取り専用プロパティは指定された要素のパッケージプレフィックスを返します。プレフィックスが指定されていない場合は null です。 |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) 読み取り専用の previousSibling プロパティ（[`Node`](../node/) インターフェイス）は、指定されたノードの直前にある、親の [`childNodes`](../node/firstchild/) リスト内のノードを返します。指定されたノードがリストの最初の場合は null を返します。 |
| [textContent](../../com.aspose.html.dom/text/textcontent/) { get; set; } | この属性は、このノードとその子孫のテキストコンテンツを返します。null と定義されている場合、設定しても効果はありません。設定すると、このノードが持つ可能性のあるすべての子が削除され、新しい文字列が空でなく null でもない場合は、その文字列を含む単一の Text ノードに置き換えられます。 |
| [getWholeText](../../com.aspose.html.dom/text/wholetext/) このノードに論理的に隣接する Text ノードすべてのテキストを文書順に連結して返します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | addEventListener() メソッド（[`EventTarget `](../eventtarget/) インターフェイス）は、指定されたイベントがターゲットに送信されるたびに呼び出される関数を設定します。 |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | [EventTarget ](T:com.aspose.html.dom.EventTarget) インターフェイスの addEventListener() メソッドは、指定されたイベントがターゲットに配信されるたびに呼び出される関数を設定します。 |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | [EventTarget ](T:com.aspose.html.dom.EventTarget) インターフェイスの addEventListener() メソッドは、指定されたイベントがターゲットに配信されるたびに呼び出される関数を設定します。 |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Node インターフェイスの appendChild() メソッドは、指定された親ノードの子リストの末尾にノードを追加します。与えられた子がドキュメント内の既存ノードへの参照である場合、appendChild() はそのノードを現在の位置から新しい位置へ移動します（他のノードに追加する前に親ノードから削除する必要はありません）。 |
| [appendData](../../com.aspose.html.dom/characterdata/appenddata/)(String) | 文字データの末尾に文字列を追加します。 |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Node インターフェイスの cloneNode() メソッドは、このメソッドが呼び出されたノードの複製を返します。そのパラメータは、ノードに含まれるサブツリーもクローンするかどうかを制御します。 |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Node インターフェイスの cloneNode() メソッドは、このメソッドが呼び出されたノードの複製を返します。そのパラメータは、ノードに含まれるサブツリーもクローンするかどうかを制御します。 |
| [deleteData](../../com.aspose.html.dom/characterdata/deletedata/)(int, int) | ノードから 16 ビット単位の範囲を削除します。 |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | 指定された [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) に対してイベントをディスパッチし、（同期的に）影響を受けた EventListener を適切な順序で呼び出します。通常のイベント処理規則（キャプチャフェーズやオプションのバブリングフェーズを含む）も、[`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) を使用して手動でディスパッチされたイベントにも適用されます。 |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | アンマネージドリソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。 |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | このメソッドは ECMAScript オブジェクトを取得するために使用されます。 |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | hasChildNodes() メソッド（Node インターフェイス）は、指定された [`Node`](../node/) が子ノードを持つかどうかを示すブール値を返します。 |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Node インターフェイスの insertBefore() メソッドは、参照ノードの前にノードを挿入し、指定された親ノードの子として配置します。 |
| [insertData](../../com.aspose.html.dom/characterdata/insertdata/)(int, String) | 指定された 16 ビット単位オフセットに文字列を挿入します。 |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Node インターフェイスの isDefaultNamespace() メソッドは、パッケージURI を引数として受け取ります。指定されたノードでそのパッケージがデフォルトパッケージである場合は true、そうでない場合は false のブール値を返します。 |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | isEqualNode() メソッド（[`Node`](../node/) インターフェイス）は、2 つのノードが等しいかどうかをテストします。ノードが等しいとは、同じタイプであり、定義上の特性（要素の場合は ID や子ノード数など）が一致し、属性も一致することを意味します。必要なデータ項目の具体的なセットは、ノードのタイプに応じて異なります。 |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Node インターフェイスの isSameNode() メソッドは、=== 厳密等価演算子のレガシーエイリアスです。つまり、2 つのノードが同一であるか（言い換えれば、同じオブジェクトを参照しているか）をテストします。 |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Node インターフェイスの lookupNamespaceURI() メソッドは、プレフィックスをパラメータとして受け取り、該当ノード上で見つかった場合はそれに関連付けられたパッケージURI を返し、見つからない場合は null を返します。 |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Node インターフェイスの lookupPrefix() メソッドは、指定されたパッケージURIに対するプレフィックスを含む文字列を返し、存在しない場合は null を返します。複数のプレフィックスが可能な場合は、最初のプレフィックスが返されます。 |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | `Node` の下位ツリー全体の深さにあるすべての `Text` ノードを、属性ノードを含めて「正規」形に変換します。この形では構造（例：[`elements`](../element/)、[`comments`](../comment/)、[`processing instructions`](../processinginstruction/)、[`CDATA sections`](../cdatasection/)、および [`entity references`](../entityreference/)）だけが `Text` ノードを分離し、隣接する Text ノードや空の Text ノードが存在しません。この操作は、ドキュメントの DOM ビューが保存して再読み込みした場合と同じになることを保証し、特定のドキュメントツリー構造に依存する操作（例：XPointer [XPointer] ルックアップ）で使用する際に有用です。[`Node.ownerDocument`](../node/ownerdocument/) に添付された [`DOMConfiguration`](../../com.aspose.html/configuration/) オブジェクトのパラメータ "normalize-characters" が true の場合、このメソッドは Text ノードの文字も完全に正規化します。 |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Node インターフェイスの removeChild() メソッドは、DOM から子ノードを削除し、削除されたノードを返します。 |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。 |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。 |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。 |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | 子ノード oldChild を newChild に置き換え、子ノードのリスト内で oldChild ノードを返します。newChild が [`DocumentFragment`](../documentfragment/) オブジェクトの場合、oldChild はその [`DocumentFragment`](../documentfragment/) のすべての子ノードに置き換えられ、同じ順序で挿入されます。newChild がすでにツリー内にある場合は、まず削除されます。 |
| [replaceData](../../com.aspose.html.dom/characterdata/replacedata/)(int, int, String) | 指定された 16 ビット単位オフセットから始まる文字を、指定された文字列で置き換えます。 |
| [replaceWholeText](../../com.aspose.html.dom/text/replacewholetext/)(String) | 現在のノードとすべての論理的に隣接するテキストノードのテキストを、指定されたテキストに置き換えます。論理的に隣接するテキストノードはすべて削除され、現在のノードも置換テキストの受取側でなければ削除されます。 |
| [splitText](../../com.aspose.html.dom/text/splittext/)(int) | 指定されたオフセットでこのノードを二つに分割し、両方を兄弟ノードとしてツリーに残します。 |
| [subStringData](../../com.aspose.html.dom/characterdata/subStringdata/)(int, int) | ノードからデータの範囲を抽出します。 |
| [toString](../../com.aspose.html.dom/characterdata/toString/)() | このインスタンスを表す String を返します。 |

### 関連項目

* class [CharacterData](../characterdata/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
