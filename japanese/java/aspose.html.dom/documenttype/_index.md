---
title: "DocumentType クラス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.dom.DocumentType クラス。DocumentType は、ドキュメント用に定義されたエンティティのリストへのインターフェイスを提供します。"
type: docs

url: /ja/java/com.aspose.html.dom/documenttype/
---
## DocumentType class

DocumentType は、ドキュメントに定義されたエンティティの一覧へのインターフェイスを提供します。

```java
public class DocumentType : Node
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [DocumentType](documenttype/)(String, String, String, String, Document) | `DocumentType` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Node インターフェイスの読み取り専用 baseURI プロパティは、ノードを含むドキュメントの絶対ベース URL を返します。 |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Node インターフェイスの読み取り専用 childNodes プロパティは、指定された要素の子ノードのライブ [`NodeList`](../../com.aspose.html.collections/nodelist/) を返します。最初の子ノードはインデックス 0 が割り当てられます。子ノードには要素、テキスト、コメントが含まれます。 |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) [`Node`](../node/) インターフェイスの読み取り専用 firstChild プロパティは、ツリー内のノードの最初の子ノードを返します。子ノードがない場合は null を返します。 |
| [getInternalSubset](../../com.aspose.html.dom/documenttype/internalsubset/) 内部サブセットを文字列として返します。存在しない場合は null です。 |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) 読み取り専用の lastChild プロパティ（[`Node`](../node/) インターフェイス）はノードの最後の子ノードを返します。親が要素の場合、子は通常要素ノード、テキストノード、またはコメントノードです。子要素が存在しない場合は null を返します |
| [getLocalName](../../com.aspose.html.dom/node/localname/) このノードの修飾名のローカル部分を返します。[`ELEMENT_NODE`](../node/element_node/) および [`ATTRIBUTE_NODE`](../node/attribute_node/) 以外のタイプのノードや、[`Document.createElement()`](../document/createelement/) など DOM Level 1 のメソッドで作成されたノードの場合、常に null が返されます。 |
| [getName](../../com.aspose.html.dom/documenttype/name/) DTD の名前です。つまり、DOCTYPE キーワードの直後に続く名前です。 |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) Element.packageURI 読み取り専用プロパティは要素のパッケージ URI を返します。要素がパッケージに属していない場合は null です。 |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) 読み取り専用の nextSibling プロパティ（[`Node`](../node/) インターフェイス）は、指定されたノードの直後にある、親の [`childNodes`](../node/childnodes/) 内のノードを返します。指定されたノードが親要素の最後の子である場合は null を返します。 |
| [getNodeName](../../com.aspose.html.dom/documenttype/nodename/) このノードの名前です。タイプに応じて異なります。 |
| [getNodeType](../../com.aspose.html.dom/documenttype/nodetype/) 基底オブジェクトのタイプを表すコードです。 |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | `[`Node `](../node/)` インターフェイスの nodeValue プロパティは、現在のノードの値を取得または設定します。 |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) Node インターフェイスの読み取り専用 ownerDocument プロパティは、ノードのトップレベルのドキュメントオブジェクトを返します。 |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) 読み取り専用の parentElement プロパティ（[`Node`](../node/) インターフェイス）は、DOM ノードの親 [`Element`](../element/) を返します。ノードに親がない、または親が DOM Element でない場合は null です。 |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Node インターフェイスの読み取り専用 parentNode プロパティは、DOM ツリー内で指定されたノードの親を返します。 |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | prefix 読み取り専用プロパティは指定された要素のパッケージプレフィックスを返します。プレフィックスが指定されていない場合は null です。 |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) 読み取り専用の previousSibling プロパティ（[`Node`](../node/) インターフェイス）は、指定されたノードの直前にある、親の [`childNodes`](../node/firstchild/) リスト内のノードを返します。指定されたノードがリストの最初の場合は null を返します。 |
| [getPublicId](../../com.aspose.html.dom/documenttype/publicid/) 外部サブセットの公開識別子です。 |
| [getSystemId](../../com.aspose.html.dom/documenttype/systemid/) 外部サブセットのシステム識別子です。絶対 URI の場合もあり、そうでない場合もあります。 |
| [textContent](../../com.aspose.html.dom/node/textcontent/) { get; set; } | `[`Node`](../node/)` インターフェイスの textContent プロパティは、ノードおよびその子孫のテキストコンテンツを表します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | addEventListener() メソッド（[`EventTarget `](../eventtarget/) インターフェイス）は、指定されたイベントがターゲットに送信されるたびに呼び出される関数を設定します。 |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | [EventTarget ](T:com.aspose.html.dom.EventTarget) インターフェイスの addEventListener() メソッドは、指定されたイベントがターゲットに配信されるたびに呼び出される関数を設定します。 |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | [EventTarget ](T:com.aspose.html.dom.EventTarget) インターフェイスの addEventListener() メソッドは、指定されたイベントがターゲットに配信されるたびに呼び出される関数を設定します。 |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Node インターフェイスの appendChild() メソッドは、指定された親ノードの子リストの末尾にノードを追加します。与えられた子がドキュメント内の既存ノードへの参照である場合、appendChild() はそのノードを現在の位置から新しい位置へ移動します（他のノードに追加する前に親ノードから削除する必要はありません）。 |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Node インターフェイスの cloneNode() メソッドは、このメソッドが呼び出されたノードの複製を返します。そのパラメータは、ノードに含まれるサブツリーもクローンするかどうかを制御します。 |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Node インターフェイスの cloneNode() メソッドは、このメソッドが呼び出されたノードの複製を返します。そのパラメータは、ノードに含まれるサブツリーもクローンするかどうかを制御します。 |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | 指定された [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) に対してイベントをディスパッチし、（同期的に）影響を受けた EventListener を適切な順序で呼び出します。通常のイベント処理規則（キャプチャフェーズやオプションのバブリングフェーズを含む）も、[`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) を使用して手動でディスパッチされたイベントにも適用されます。 |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | アンマネージドリソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。 |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | このメソッドは ECMAScript オブジェクトを取得するために使用されます。 |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | hasChildNodes() メソッド（Node インターフェイス）は、指定された [`Node`](../node/) が子ノードを持つかどうかを示すブール値を返します。 |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Node インターフェイスの insertBefore() メソッドは、参照ノードの前にノードを挿入し、指定された親ノードの子として配置します。 |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Node インターフェイスの isDefaultNamespace() メソッドは、パッケージURI を引数として受け取ります。指定されたノードでそのパッケージがデフォルトパッケージである場合は true、そうでない場合は false のブール値を返します。 |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | isEqualNode() メソッド（[`Node`](../node/) インターフェイス）は、2 つのノードが等しいかどうかをテストします。ノードが等しいとは、同じタイプであり、定義上の特性（要素の場合は ID や子ノード数など）が一致し、属性も一致することを意味します。必要なデータ項目の具体的なセットは、ノードのタイプに応じて異なります。 |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Node インターフェイスの isSameNode() メソッドは、=== 厳密等価演算子のレガシーエイリアスです。つまり、2 つのノードが同一であるか（言い換えれば、同じオブジェクトを参照しているか）をテストします。 |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Node インターフェイスの lookupNamespaceURI() メソッドは、プレフィックスをパラメータとして受け取り、該当ノード上で見つかった場合はそれに関連付けられたパッケージURI を返し、見つからない場合は null を返します。 |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Node インターフェイスの lookupPrefix() メソッドは、指定されたパッケージURIに対するプレフィックスを含む文字列を返し、存在しない場合は null を返します。複数のプレフィックスが可能な場合は、最初のプレフィックスが返されます。 |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | すべての [`Text`](../text/) ノードを、この Node の下位サブツリー全体（属性ノードを含む）に対して、構造（例：[`elements`](../element/)、[`comments`](../comment/)、[`processing instructions`](../processinginstruction/)、[`CDATA sections`](../cdatasection/)、[`entity references`](../entityreference/)）だけが [`Text`](../text/) ノードを分離する「正規」形に変換します。つまり、隣接する Text ノードや空の Text ノードは存在しません。この操作は、ドキュメントの DOM 表示が保存して再読み込みした場合と同じになることを保証し、特定のドキュメントツリー構造に依存する操作（例：XPointer [XPointer] ルックアップ）で有用です。[`Node.ownerDocument`](../node/ownerdocument/) に添付された [`DOMConfiguration`](../../com.aspose.html/configuration/) オブジェクトのパラメータ "normalize-characters" が true の場合、このメソッドは Text ノードの文字も完全に正規化します。 |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Node インターフェイスの removeChild() メソッドは、DOM から子ノードを削除し、削除されたノードを返します。 |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。 |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。 |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。 |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | 子ノード oldChild を newChild に置き換え、子ノードのリスト内で oldChild ノードを返します。newChild が [`DocumentFragment`](../documentfragment/) オブジェクトの場合、oldChild はその [`DocumentFragment`](../documentfragment/) のすべての子ノードに置き換えられ、同じ順序で挿入されます。newChild がすでにツリー内にある場合は、まず削除されます。 |
| [toString](../../com.aspose.html.dom/documenttype/toString/)() | このインスタンスを表す String を返します。 |

### 関連項目

* class [Node](../node/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
