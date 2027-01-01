---
title: "HTMLTableElement クラス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.HTMLTableElement クラス。テーブル上の作成および削除メソッドにより、作者はテーブルを構築および変更できます。HTML 4.01 では、テーブル内に CAPTION、THEAD、TFOOT 要素はそれぞれ最大1つしか存在できないと規定されています。そのため、要素が存在し、createTHead または createTFoot メソッドが呼び出された場合、メソッドは既存の THead または TFoot 要素を返します。HTML 4.01 の TABLE 要素定義を参照してください。"
type: docs

url: /ja/java/com.aspose.html/htmltableelement/
---
## HTMLTableElement class

テーブル上の create* および delete* メソッドは、作者がテーブルを構築および変更できるようにします。[[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)] では、テーブル内に `CAPTION`、`THEAD`、`TFOOT` 要素はそれぞれ最大1つしか存在できないと規定しています。したがって、既に存在し、createTHead() または createTFoot() メソッドが呼び出された場合、メソッドは既存の THead または TFoot 要素を返します。HTML 4.01 の TABLE 要素定義をご覧ください。

以下も参照してください [Document object Model (DOM) Level 2 HTML Specification](http://www.w3.org/TR/2003/REC-DOM-Level-2-HTML-20030109)。

```java
public class HTMLTableElement : HTMLElement
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
[getAlign]
[setAlign] Specifies the table's position with respect to the rest of the document. See the align attribute definition in HTML 4.01. This attribute is deprecated in HTML 4.01. |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) このノードの属性を含む NamedNodeMap（ノードが Element の場合）またはそれ以外の場合は null を返します。 |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Node インターフェイスの読み取り専用 baseURI プロパティは、ノードを含むドキュメントの絶対ベース URL を返します。 |
[getBgColor]
[setBgColor] Cell background color. See the bgcolor attribute definition in HTML 4.01. This attribute is deprecated in HTML 4.01. |
[getBorder]
[setBorder] The width of the border around the table. See the border attribute definition in HTML 4.01. |
| [getCaption](../../com.aspose.html/htmltableelement/caption/) テーブルの `CAPTION` を返します。存在しない場合は void を返します。 @version DOM Level 2 |
[getCellPadding]
[setCellPadding] Specifies the horizontal and vertical space between cell content and cell borders. See the cellpadding attribute definition in HTML 4.01. |
[getCellSpacing]
[setCellSpacing] Specifies the horizontal and vertical separation between cells. See the cellspacing attribute definition in HTML 4.01. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) この要素の子要素ノードの現在の数を返します。nodeType が 1 の子ノードがない場合は 0 を返します。 |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Node インターフェイスの読み取り専用 childNodes プロパティは、指定された要素の子ノードのライブ [`NodeList`](../../com.aspose.html.collections/nodelist/) を返します。最初の子ノードはインデックス 0 が割り当てられます。子ノードには要素、テキスト、コメントが含まれます。 |
| [getChildren](../../com.aspose.html.dom/element/children/) 現在の要素の子要素を返します。 |
| [getClassList](../../com.aspose.html.dom/element/classlist/) パースされた \"class\" 属性から取得したトークンを含むライブ DOMTokenList を返します。 |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
[getDir]
[setDir] Specifies the base direction of directionally neutral text and the directionality of tables. See the dir attribute definition in HTML 4.01. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) [`Node`](../../com.aspose.html.dom/node/) インターフェイスの読み取り専用 firstChild プロパティは、ツリー内のノードの最初の子を返します。子がない場合は null を返します。 |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) この要素の最初の子要素ノードを返します。子要素がない場合は null を返します。 |
[getFrame]
[setFrame] Specifies which external table borders to render. See the frame attribute definition in HTML 4.01. |
[getId]
[setId] The element's identifier. See the id attribute definition in HTML 4.01. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
[getLang]
[setLang] Language code defined in RFC 1766. See the lang attribute definition in HTML 4.01. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) [`Node`](../../com.aspose.html.dom/node/) インターフェイスの読み取り専用 lastChild プロパティは、ノードの最後の子を返します。親が要素の場合、子は通常要素ノード、テキストノード、またはコメントノードです。子要素がない場合は null を返します。 |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) この要素の最後の子要素ノードを返します。子要素がない場合は null を返します。 |
| [getLocalName](../../com.aspose.html.dom/element/localname/) このノードの修飾名のローカル部分を返します。ELEMENT_NODE や ATTRIBUTE_NODE 以外のノード、または Document.createElement() など DOM Level 1 メソッドで作成されたノードの場合、常に null が返されます。 |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) このノードのパッケージ URI、または未指定の場合は null を返します。 |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) この要素の次の兄弟要素ノードを返します。文書ツリーでこの要素の後に続く要素の兄弟ノードがない場合は null を返します。 |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) [`Node`](../../com.aspose.html.dom/node/) インターフェイスの読み取り専用 nextSibling プロパティは、親の [`childNodes`](../../com.aspose.html.dom/node/childnodes/) 内で指定されたノードの直後のノードを返します。指定されたノードが親要素の最後の子である場合は null を返します。 |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) このノードの名前（タイプに応じて）を返します。 |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) 基底オブジェクトの型を表すコードです。 |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | [`Node `](../../com.aspose.html.dom/node/) インターフェイスの nodeValue プロパティは、現在のノードの値を取得または設定します。 |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) Node インターフェイスの読み取り専用 ownerDocument プロパティは、ノードのトップレベルのドキュメントオブジェクトを返します。 |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) [`Node`](../../com.aspose.html.dom/node/) インターフェイスの読み取り専用 parentElement プロパティは、DOM ノードの親 [`Element`](../../com.aspose.html.dom/element/) を返します。ノードに親がない、または親が DOM Element でない場合は null です。 |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Node インターフェイスの読み取り専用 parentNode プロパティは、DOM ツリー内で指定されたノードの親を返します。 |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) このノードのパッケージプレフィックス、未指定の場合は null です。null と定義されている場合、設定しても効果はありません。 |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) この要素の前の兄弟要素ノードを返します。文書ツリーでこの要素の前に要素兄弟ノードがない場合は null です。 |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) [`Node`](../../com.aspose.html.dom/node/) インターフェイスの読み取り専用 previousSibling プロパティは、親の [`childNodes`](../../com.aspose.html.dom/node/firstchild/) リスト内で指定されたノードの直前のノードを返します。指定されたノードがリストの最初の場合は null です。 |
| [getRows](../../com.aspose.html/htmltableelement/rows/) テーブルの `TFOOT` を返します。存在しない場合は `null` を返します。 |
[getRules]
[setRules] Specifies which internal table borders to render. See the rules attribute definition in HTML 4.01. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) この要素に格納された shadowRoot を返します。閉じている場合は null です。 |
| [getStyle](../../com.aspose.html/htmlelement/style/) 特定の要素に直接スタイル情報を適用できるようにする style 属性を表します。 |
[getSummary]
[setSummary] Description about the purpose or structure of a table. See the summary attribute definition in HTML 4.01. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) 要素の名前です。 |
| [getTBodies](../../com.aspose.html/htmltableelement/tbodies/) テーブルボディのコレクション（暗黙的なものを含む）を返します。 |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | この属性は、このノードとその子孫のテキストコンテンツを返します。null と定義されている場合、設定しても効果はありません。設定すると、このノードが持つ可能性のあるすべての子が削除され、新しい文字列が空でなく null でもない場合は、その文字列を含む単一の Text ノードに置き換えられます。 |
| [getTFoot](../../com.aspose.html/htmltableelement/tfoot/) テーブルの `THEAD` を返します。存在しない場合は `null` を返します。 |
| [getTHead](../../com.aspose.html/htmltableelement/thead/) テーブルの `CAPTION` を返します。存在しない場合は void を返します。 |
[getTitle]
[setTitle] The element's advisory title. See the title attribute definition in HTML 4.01. |
[getWidth]
[setWidth] Specifies the desired table width. See the width attribute definition in HTML 4.01. |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | [`EventTarget `](../../com.aspose.html.dom/eventtarget/) インターフェイスの addEventListener() メソッドは、指定されたイベントがターゲットに配信されるたびに呼び出される関数を設定します。 |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | [EventTarget ](T:com.aspose.html.dom.EventTarget) インターフェイスの addEventListener() メソッドは、指定されたイベントがターゲットに配信されるたびに呼び出される関数を設定します。 |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | [EventTarget ](T:com.aspose.html.dom.EventTarget) インターフェイスの addEventListener() メソッドは、指定されたイベントがターゲットに配信されるたびに呼び出される関数を設定します。 |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Node インターフェイスの appendChild() メソッドは、指定された親ノードの子リストの末尾にノードを追加します。与えられた子がドキュメント内の既存ノードへの参照である場合、appendChild() はそのノードを現在の位置から新しい位置へ移動します（他のノードに追加する前に親ノードから削除する必要はありません）。 |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | シャドウルートを作成し、現在の要素にアタッチします。 |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Node インターフェイスの cloneNode() メソッドは、このメソッドが呼び出されたノードの複製を返します。そのパラメータは、ノードに含まれるサブツリーもクローンするかどうかを制御します。 |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Node インターフェイスの cloneNode() メソッドは、このメソッドが呼び出されたノードの複製を返します。そのパラメータは、ノードに含まれるサブツリーもクローンするかどうかを制御します。 |
| [createCaption](../../com.aspose.html/htmltableelement/createcaption/)() | 新しいテーブルキャプションオブジェクトを作成するか、既存のものを返します。 |
| [createTFoot](../../com.aspose.html/htmltableelement/createtfoot/)() | テーブルフッタ行を作成するか、既存のものを返します。 |
| [createTHead](../../com.aspose.html/htmltableelement/createthead/)() | テーブルヘッダ行を作成するか、既存のものを返します。 |
| [deleteCaption](../../com.aspose.html/htmltableelement/deletecaption/)() | テーブルキャプションが存在する場合、削除します。 |
| [deleteRow](../../com.aspose.html/htmltableelement/deleterow/)(int) | テーブル行を削除します。 |
| [deleteTFoot](../../com.aspose.html/htmltableelement/deletetfoot/)() | テーブルにフッタが存在する場合、削除します。 |
| [deleteTHead](../../com.aspose.html/htmltableelement/deletethead/)() | テーブルにヘッダが存在する場合、削除します。 |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | 指定された [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) に対してイベントをディスパッチし、（同期的に）影響を受けた EventListener を適切な順序で呼び出します。通常のイベント処理規則（キャプチャフェーズやオプションのバブリングフェーズを含む）も、[`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) を使用して手動でディスパッチされたイベントにも適用されます。 |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | アンマネージドリソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。 |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | 名前で属性値を取得します。 |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | 要素の属性名を文字列の配列として返します。要素に属性がない場合は空の配列を返します。 |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | 名前で属性ノードを取得します。 |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | ローカル名とパッケージURIで Attr ノードを取得します。 |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | ローカル名とパッケージURIで属性値を取得します。 |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | 引数で指定されたすべてのクラスを持つ [`element`](../../com.aspose.html.dom/element/) 内のすべての要素を含む [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) オブジェクトを返します。 |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | 指定されたタグ名を持つすべての [`elements`](../../com.aspose.html.dom/element/) を文書順に含む [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) オブジェクトを返します。 |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | 指定されたローカル名とパッケージURI文字列を持つすべての [`elements`](../../com.aspose.html.dom/element/) を文書順に含む [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) オブジェクトを返します。 |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | このメソッドは ECMAScript オブジェクトを取得するために使用されます。 |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | この要素に指定された名前の属性が存在するか、デフォルト値を持つ場合は true を返し、そうでない場合は false を返します。 |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | この要素に指定されたローカル名とパッケージURIの属性が存在するか、デフォルト値を持つ場合は true を返し、そうでない場合は false を返します。 |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | このノード（要素の場合）が属性を持っているかどうかを返します |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Node インターフェイスの hasChildNodes() メソッドは、指定された [`Node`](../../com.aspose.html.dom/node/) が子ノードを持つかどうかを示すブール値を返します。 |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Node インターフェイスの insertBefore() メソッドは、参照ノードの前にノードを挿入し、指定された親ノードの子として配置します。 |
| [insertRow](../../com.aspose.html/htmltableelement/insertrow/)(int) | テーブルに新しい空行を挿入します。新しい行はテーブル内の現在の `index` 番目の行の直前、かつ同じセクションに挿入されます。`index` が -1 もしくは行数と同じ場合、新しい行は末尾に追加されます。さらに、テーブルが空の場合、行は作成されテーブルに挿入される `TBODY` に挿入されます。テーブル行は [[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)] によれば空にできません。 |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Node インターフェイスの isDefaultNamespace() メソッドは、パッケージURI を引数として受け取ります。指定されたノードでそのパッケージがデフォルトパッケージである場合は true、そうでない場合は false のブール値を返します。 |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | [`Node`](../../com.aspose.html.dom/node/) インターフェイスの isEqualNode() メソッドは、2 つのノードが等しいかどうかをテストします。ノードが等しいとは、同じタイプであり、定義上の特性（要素の場合は ID や子ノード数など）が同じで、属性が一致するなどの場合を指します。必要となるデータポイントの具体的なセットは、ノードのタイプによって異なります。 |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Node インターフェイスの isSameNode() メソッドは、=== 厳密等価演算子のレガシーエイリアスです。つまり、2 つのノードが同一であるか（言い換えれば、同じオブジェクトを参照しているか）をテストします。 |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Node インターフェイスの lookupNamespaceURI() メソッドは、プレフィックスをパラメータとして受け取り、該当ノード上で見つかった場合はそれに関連付けられたパッケージURI を返し、見つからない場合は null を返します。 |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Node インターフェイスの lookupPrefix() メソッドは、指定されたパッケージURIに対するプレフィックスを含む文字列を返し、存在しない場合は null を返します。複数のプレフィックスが可能な場合は、最初のプレフィックスが返されます。 |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | このノードの下にあるサブツリーの全深さにあるすべての[`Text`](../../com.aspose.html.dom/text/)ノード（属性ノードを含む）を、構造（例：[`elements`](../../com.aspose.html.dom/element/)、[`comments`](../../com.aspose.html.dom/comment/)、[`processing instructions`](../../com.aspose.html.dom/processinginstruction/)、[`CDATA sections`](../../com.aspose.html.dom/cdatasection/)、[`entity references`](../../com.aspose.html.dom/entityreference/)）だけが[`Text`](../../com.aspose.html.dom/text/)ノードを分離する「標準」形に変換します。つまり、隣接する Text ノードや空の Text ノードは存在しません。この操作は、ドキュメントの DOM 表示が保存して再読み込みした場合と同じになることを保証するために使用でき、特定のドキュメントツリー構造に依存する操作（例：XPointer [XPointer] ルックアップ）を使用する際に有用です。[`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) に添付された[`DOMConfiguration`](../configuration/) オブジェクトのパラメータ "normalize-characters" が true の場合、このメソッドは Text ノードの文字も完全に正規化します。 |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | セレクタに一致するドキュメント内の最初の Element を返します |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | セレクタに一致するドキュメント内のすべての Element の NodeList を返します |
| [remove](../../com.aspose.html.dom/element/remove/)() | このインスタンスを削除します。 |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | 名前で属性を削除します。 |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | 指定された属性ノードを削除します。 |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | ローカル名とパッケージURIで属性を削除します。 |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Node インターフェイスの removeChild() メソッドは、DOM から子ノードを削除し、削除されたノードを返します。 |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。 |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。 |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | このメソッドは、イベントターゲットからイベントリスナーを削除することを可能にします。イベントが処理中にリスナーが削除されると、現在のアクションではトリガーされません。イベントリスナーは削除された後、決して呼び出されることはありません。 |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | 子ノード oldChild を newChild に置き換え、子リスト内で oldChild ノードを返します。newChild が [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) オブジェクトの場合、oldChild はその [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) のすべての子ノードに置き換えられ、同じ順序で挿入されます。newChild がすでにツリー内にある場合、まずそれが削除されます。 |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | 新しい属性を追加します。その名前の属性が要素にすでに存在する場合、その値は value パラメーターの値に変更されます。 |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | 新しい属性ノードを追加します。その名前 (nodeName) の属性が要素にすでに存在する場合、新しい属性で置き換えられます。 |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | 新しい属性を追加します。そのローカル名とパッケージ URI の属性が要素にすでに存在する場合、新しい属性で置き換えられます。 |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | 新しい属性を追加します。同じローカル名とパッケージ URI の属性が要素にすでに存在する場合、そのプレフィックスは qualifiedName のプレフィックス部分に変更され、値は value パラメーターの値に変更されます。 |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | force が指定されていない場合、qualifiedName をトグルし、存在すれば削除し、存在しなければ追加します。force が true の場合、qualifiedName を追加します。force が false の場合、qualifiedName を削除します。 |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | force が指定されていない場合、qualifiedName をトグルし、存在すれば削除し、存在しなければ追加します。force が true の場合、qualifiedName を追加します。force が false の場合、qualifiedName を削除します。 |
| [toString](../../com.aspose.html.dom/node/toString/)() | このインスタンスを表す String を返します。 |

## イベント

| 名前 | 説明 |
| --- | --- |
| event [OnAbort](../../com.aspose.html/htmlelement/onabort/) | OnAbort イベントのハンドラを取得または設定します。 |
| event [OnBlur](../../com.aspose.html/htmlelement/onblur/) | OnBlur イベントのハンドラを取得または設定します。 |
| event [OnCancel](../../com.aspose.html/htmlelement/oncancel/) | OnCancel イベントのハンドラを取得または設定します。 |
| event [OnCanplay](../../com.aspose.html/htmlelement/oncanplay/) | OnCanplay イベントのハンドラを取得または設定します。 |
| event [OnCanPlayThrough](../../com.aspose.html/htmlelement/oncanplaythrough/) | OnCanPlayThrough イベントのハンドラを取得または設定します。 |
| event [OnChange](../../com.aspose.html/htmlelement/onchange/) | OnChange イベントのハンドラを取得または設定します。 |
| event [OnClick](../../com.aspose.html/htmlelement/onclick/) | OnClick イベントのハンドラを取得または設定します。 |
| event [OnCueChange](../../com.aspose.html/htmlelement/oncuechange/) | OnCueChange イベントのハンドラを取得または設定します。 |
| event [OnDblClick](../../com.aspose.html/htmlelement/ondblclick/) | OnDblClick イベントのハンドラを取得または設定します。 |
| event [OnDurationChange](../../com.aspose.html/htmlelement/ondurationchange/) | OnDurationChange イベントのハンドラを取得または設定します。 |
| event [OnEmptied](../../com.aspose.html/htmlelement/onemptied/) | OnEmptied イベントのハンドラを取得または設定します。 |
| event [OnEnded](../../com.aspose.html/htmlelement/onended/) | OnEnded イベントのハンドラを取得または設定します。 |
| event [OnError](../../com.aspose.html/htmlelement/onerror/) | OnError イベントのハンドラを取得または設定します。 |
| event [OnFocus](../../com.aspose.html/htmlelement/onfocus/) | OnFocus イベントのハンドラを取得または設定します。 |
| event [OnInput](../../com.aspose.html/htmlelement/oninput/) | OnInput イベントのハンドラを取得または設定します。 |
| event [OnInvalid](../../com.aspose.html/htmlelement/oninvalid/) | OnInvalid イベントのハンドラを取得または設定します。 |
| event [OnKeyDown](../../com.aspose.html/htmlelement/onkeydown/) | OnKeyDown イベントのハンドラを取得または設定します。 |
| event [OnKeyPress](../../com.aspose.html/htmlelement/onkeypress/) | OnKeyPress イベントのハンドラを取得または設定します。 |
| event [OnKeyUp](../../com.aspose.html/htmlelement/onkeyup/) | OnKeyUp イベントのハンドラを取得または設定します。 |
| event [OnLoad](../../com.aspose.html/htmlelement/onload/) | OnLoad イベントのハンドラを取得または設定します。 |
| event [OnLoadedData](../../com.aspose.html/htmlelement/onloadeddata/) | OnLoadedData イベントのハンドラを取得または設定します。 |
| event [OnLoadedMetadata](../../com.aspose.html/htmlelement/onloadedmetadata/) | OnLoadedMetadata イベントのハンドラを取得または設定します。 |
| event [OnLoadStart](../../com.aspose.html/htmlelement/onloadstart/) | OnLoadStart イベントのハンドラを取得または設定します。 |
| event [OnMouseDown](../../com.aspose.html/htmlelement/onmousedown/) | OnMouseDown イベントのハンドラを取得または設定します。 |
| event [OnMouseEnter](../../com.aspose.html/htmlelement/onmouseenter/) | OnMouseEnter イベントのハンドラを取得または設定します。 |
| event [OnMouseLeave](../../com.aspose.html/htmlelement/onmouseleave/) | OnMouseLeave イベントのハンドラを取得または設定します。 |
| event [OnMouseMove](../../com.aspose.html/htmlelement/onmousemove/) | OnMouseMove イベントのハンドラを取得または設定します。 |
| event [OnMouseOut](../../com.aspose.html/htmlelement/onmouseout/) | OnMouseOut イベントのハンドラを取得または設定します。 |
| event [OnMouseOver](../../com.aspose.html/htmlelement/onmouseover/) | OnMouseOver イベントのハンドラを取得または設定します。 |
| event [OnMouseUp](../../com.aspose.html/htmlelement/onmouseup/) | OnMouseUp イベントのハンドラを取得または設定します。 |
| event [OnMouseWheel](../../com.aspose.html/htmlelement/onmousewheel/) | OnMouseWheel イベントのハンドラを取得または設定します。 |
| event [OnPause](../../com.aspose.html/htmlelement/onpause/) | OnPause イベントのハンドラを取得または設定します。 |
| event [OnPlay](../../com.aspose.html/htmlelement/onplay/) | OnPlay イベントのハンドラを取得または設定します。 |
| event [OnPlaying](../../com.aspose.html/htmlelement/onplaying/) | OnPlaying イベントのハンドラを取得または設定します。 |
| event [OnProgress](../../com.aspose.html/htmlelement/onprogress/) | OnProgress イベントのハンドラを取得または設定します。 |
| event [OnRateChange](../../com.aspose.html/htmlelement/onratechange/) | OnRateChange イベントのハンドラを取得または設定します。 |
| event [OnReset](../../com.aspose.html/htmlelement/onreset/) | OnReset イベントのハンドラを取得または設定します。 |
| event [OnResize](../../com.aspose.html/htmlelement/onresize/) | OnResize イベントのハンドラを取得または設定します。 |
| event [OnScroll](../../com.aspose.html/htmlelement/onscroll/) | OnScroll イベントのハンドラを取得または設定します。 |
| event [OnSeeked](../../com.aspose.html/htmlelement/onseeked/) | OnSeeked イベントのハンドラを取得または設定します。 |
| event [OnSeeking](../../com.aspose.html/htmlelement/onseeking/) | OnSeeking イベントのハンドラを取得または設定します。 |
| event [OnSelect](../../com.aspose.html/htmlelement/onselect/) | OnSelect イベントのハンドラを取得または設定します。 |
| event [OnShow](../../com.aspose.html/htmlelement/onshow/) | OnShow イベントのハンドラを取得または設定します。 |
| event [OnStalled](../../com.aspose.html/htmlelement/onstalled/) | OnStalled イベントのハンドラを取得または設定します。 |
| event [OnSubmit](../../com.aspose.html/htmlelement/onsubmit/) | OnSubmit イベントのハンドラを取得または設定します。 |
| event [OnSuspend](../../com.aspose.html/htmlelement/onsuspend/) | OnSuspend イベントのハンドラを取得または設定します。 |
| event [OnTimeUpdate](../../com.aspose.html/htmlelement/ontimeupdate/) | OnTimeUpdate イベントのハンドラを取得または設定します。 |
| event [OnToggle](../../com.aspose.html/htmlelement/ontoggle/) | OnToggle イベントのハンドラを取得または設定します。 |
| event [OnVolumeChange](../../com.aspose.html/htmlelement/onvolumechange/) | OnVolumeChange イベントのハンドラを取得または設定します。 |
| event [OnWaiting](../../com.aspose.html/htmlelement/onwaiting/) | OnWaiting イベントのハンドラを取得または設定します。 |

### 関連項目

* class [HTMLElement](../htmlelement/)
* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
