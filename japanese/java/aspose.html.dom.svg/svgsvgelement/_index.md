---
title: "SVGSVGElement クラス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.dom.svg.SVGSVGElement クラス。重要なインターフェイス定義は SVGSVGElement インターフェイスで、svg 要素に対応するインターフェイスです。このインターフェイスは、行列演算などのさまざまな一般的に使用されるユーティリティメソッドや、ビジュアルレンダリングデバイスでの再描画時間を制御する機能を含みます。"
type: docs

url: /ja/java/com.aspose.html.dom.svg/svgsvgelement/
---
## SVGSVGElement class

重要なインターフェイス定義は SVGSVGElement インターフェイスで、これは ‘svg’ 要素に対応するインターフェイスです。このインターフェイスは、行列操作や視覚レンダリングデバイスの再描画時間を制御する機能など、さまざまな一般的に使用されるユーティリティメソッドを含んでいます。

```java
public class SVGSVGElement : SVGGraphicsElement, IDocumentEvent, ISVGFitToViewBox, ISVGZoomAndPan
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) このノードの属性を含む NamedNodeMap（ノードが Element の場合）またはそれ以外の場合は null を返します。 |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Node インターフェイスの読み取り専用 baseURI プロパティは、ノードを含むドキュメントの絶対ベース URL を返します。 |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) この要素の子要素ノードの現在の数を返します。nodeType が 1 の子ノードがない場合は 0 を返します。 |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Node インターフェイスの読み取り専用 childNodes プロパティは、指定された要素の子ノードのライブ [`NodeList`](../../com.aspose.html.collections/nodelist/) を返します。最初の子ノードはインデックス 0 が割り当てられます。子ノードには要素、テキスト、コメントが含まれます。 |
| [getChildren](../../com.aspose.html.dom/element/children/) 現在の要素の子要素を返します。 |
| [getClassList](../../com.aspose.html.dom/element/classlist/) パースされた \"class\" 属性から取得したトークンを含むライブ DOMTokenList を返します。 |
| [getClassName](../../com.aspose.html.dom.svg/svgelement/classname/) 指定された要素の属性 ‘class’ に対応します。 |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
[getCurrentScale]
[setCurrentScale] On an outermost svg element, this attribute indicates the current scale factor relative to the initial view to take into account user magnification and panning operations, as described under Magnification and panning. DOM attributes currentScale and currentTranslate are equivalent to the 2x3 matrix [a b c d e f] = [currentScale 0 0 currentScale currentTranslate.x currentTranslate.y]. If "magnification" is enabled (i.e., zoomAndPan="magnify"), then the effect is as if an extra transformation were placed at the outermost level on the SVG document fragment (i.e., outside the outermost svg element). When accessed on an ‘svg’ element that is not an outermost svg element, it is undefined what behavior this attribute has. |
| [getCurrentTranslate](../../com.aspose.html.dom.svg/svgsvgelement/currenttranslate/) 最外層の svg 要素では、ユーザーの "拡大" を考慮した対応する平行移動係数を示します。最外層でない ‘svg’ 要素でアクセスした場合、この属性の動作は未定義です。 |
| [getFarthestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/farthestviewportelement/) 最も遠い先祖 ‘svg’ 要素です。現在の要素が最外層の svg 要素の場合は null になります。 |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) [`Node`](../../com.aspose.html.dom/node/) インターフェイスの読み取り専用 firstChild プロパティは、ツリー内のノードの最初の子を返します。子がない場合は null を返します。 |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) この要素の最初の子要素ノードを返します。子要素がない場合は null を返します。 |
| [getHeight](../../com.aspose.html.dom.svg/svgsvgelement/height/) 指定された ‘svg’ 要素の ‘height’ 属性に対応します。 |
[getId]
[setId] The value of the ‘id’ attribute on the given element, or the empty String if ‘id’ is not present. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) [`Node`](../../com.aspose.html.dom/node/) インターフェイスの読み取り専用 lastChild プロパティは、ノードの最後の子を返します。親が要素の場合、子は通常要素ノード、テキストノード、またはコメントノードです。子要素がない場合は null を返します。 |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) この要素の最後の子要素ノードを返します。子要素がない場合は null を返します。 |
| [getLocalName](../../com.aspose.html.dom/element/localname/) このノードの修飾名のローカル部分を返します。ELEMENT_NODE や ATTRIBUTE_NODE 以外のノード、または Document.createElement() など DOM Level 1 メソッドで作成されたノードの場合、常に null が返されます。 |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) このノードのパッケージ URI、または未指定の場合は null を返します。 |
| [getNearestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/nearestviewportelement/) 現在のビューポートを確立した要素です。通常は最も近い先祖 ‘svg’ 要素です。現在の要素が最外層の svg 要素の場合は null になります。 |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) この要素の次の兄弟要素ノードを返します。文書ツリーでこの要素の後に続く要素の兄弟ノードがない場合は null を返します。 |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) [`Node`](../../com.aspose.html.dom/node/) インターフェイスの読み取り専用 nextSibling プロパティは、親の [`childNodes`](../../com.aspose.html.dom/node/childnodes/) 内で指定されたノードの直後のノードを返します。指定されたノードが親要素の最後の子である場合は null を返します。 |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) このノードの名前（タイプに応じて）を返します。 |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) 基底オブジェクトの型を表すコードです。 |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | [`Node `](../../com.aspose.html.dom/node/) インターフェイスの nodeValue プロパティは、現在のノードの値を取得または設定します。 |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) Node インターフェイスの読み取り専用 ownerDocument プロパティは、ノードのトップレベルのドキュメントオブジェクトを返します。 |
| [getOwnerSVGElement](../../com.aspose.html.dom.svg/svgelement/ownersvgelement/) 最も近い先祖の ‘svg’ 要素です。対象の要素が最外層の svg 要素の場合は null になります。 |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) [`Node`](../../com.aspose.html.dom/node/) インターフェイスの読み取り専用 parentElement プロパティは、DOM ノードの親 [`Element`](../../com.aspose.html.dom/element/) を返します。ノードに親がない、または親が DOM Element でない場合は null です。 |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Node インターフェイスの読み取り専用 parentNode プロパティは、DOM ツリー内で指定されたノードの親を返します。 |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) このノードのパッケージプレフィックス、未指定の場合は null です。null と定義されている場合、設定しても効果はありません。 |
| [getPreserveAspectRatio](../../com.aspose.html.dom.svg/svgsvgelement/preserveaspectratio/) 指定された要素の ‘preserveAspectRatio’ 属性に対応します。 |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) この要素の前の兄弟要素ノードを返します。文書ツリーでこの要素の前に要素兄弟ノードがない場合は null です。 |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) [`Node`](../../com.aspose.html.dom/node/) インターフェイスの読み取り専用 previousSibling プロパティは、親の [`childNodes`](../../com.aspose.html.dom/node/firstchild/) リスト内で指定されたノードの直前のノードを返します。指定されたノードがリストの最初の場合は null です。 |
| [getRequiredExtensions](../../com.aspose.html.dom.svg/svggraphicselement/requiredextensions/) は、指定された要素の属性 ‘requiredExtensions’ に対応します。 |
| [getRequiredFeatures](../../com.aspose.html.dom.svg/svggraphicselement/requiredfeatures/) は、指定された要素の属性 ‘requiredFeatures’ に対応します。 |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) この要素に格納された shadowRoot を返します。閉じている場合は null です。 |
| [getStyle](../../com.aspose.html.dom.svg/svgelement/style/) 指定された要素の属性 ‘style’ に対応します。ユーザーエージェントが CSS によるスタイリングをサポートしない場合、この属性は常に null の値を持たなければなりません。 |
| [getSystemLanguage](../../com.aspose.html.dom.svg/svggraphicselement/systemlanguage/) は、指定された要素の属性 ‘systemLanguage’ に対応します。 |
| [getTagName](../../com.aspose.html.dom/element/tagname/) 要素の名前です。 |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | この属性は、このノードとその子孫のテキストコンテンツを返します。null と定義されている場合、設定しても効果はありません。設定すると、このノードが持つ可能性のあるすべての子が削除され、新しい文字列が空でなく null でもない場合は、その文字列を含む単一の Text ノードに置き換えられます。 |
| [getTransform](../../com.aspose.html.dom.svg/svggraphicselement/transform/) は、指定された要素の属性 ‘transform’ に対応します。 |
| [getViewBox](../../com.aspose.html.dom.svg/svgsvgelement/viewbox/) 指定された要素の ‘viewBox’ 属性に対応します。 |
| [getViewportElement](../../com.aspose.html.dom.svg/svgelement/viewportelement/) 現在のビューポートを確立した要素です。多くの場合、最も近い先祖の ‘svg’ 要素です。対象の要素が最外層の svg 要素の場合は null です。 |
| [getWidth](../../com.aspose.html.dom.svg/svgsvgelement/width/) 指定された ‘svg’ 要素の ‘width’ 属性に対応します。 |
| [X](../../com.aspose.html.dom.svg/svgsvgelement/x/) { get; } | 指定された ‘svg’ 要素の属性 ‘x’ に対応します。 |
| [Y](../../com.aspose.html.dom.svg/svgsvgelement/y/) { get; } | 指定された ‘svg’ 要素の属性 ‘y’ に対応します。 |
[getZoomAndPan]
[setZoomAndPan] Corresponds to attribute ‘zoomAndPan’ on the given element. The value must be one of the SVG_ZOOMANDPAN_* constants defined on this interface. |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | [`EventTarget `](../../com.aspose.html.dom/eventtarget/) インターフェイスの addEventListener() メソッドは、指定されたイベントがターゲットに配信されるたびに呼び出される関数を設定します。 |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | [EventTarget ](T:com.aspose.html.dom.EventTarget) インターフェイスの addEventListener() メソッドは、指定されたイベントがターゲットに配信されるたびに呼び出される関数を設定します。 |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | [EventTarget ](T:com.aspose.html.dom.EventTarget) インターフェイスの addEventListener() メソッドは、指定されたイベントがターゲットに配信されるたびに呼び出される関数を設定します。 |
| [animationsPaused](../../com.aspose.html.dom.svg/svgsvgelement/animationspaused/)() | この SVG ドキュメントフラグメントが一時停止状態にある場合に true を返します。 |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Node インターフェイスの appendChild() メソッドは、指定された親ノードの子リストの末尾にノードを追加します。与えられた子がドキュメント内の既存ノードへの参照である場合、appendChild() はそのノードを現在の位置から新しい位置へ移動します（他のノードに追加する前に親ノードから削除する必要はありません）。 |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | シャドウルートを作成し、現在の要素にアタッチします。 |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Node インターフェイスの cloneNode() メソッドは、このメソッドが呼び出されたノードの複製を返します。そのパラメータは、ノードに含まれるサブツリーもクローンするかどうかを制御します。 |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Node インターフェイスの cloneNode() メソッドは、このメソッドが呼び出されたノードの複製を返します。そのパラメータは、ノードに含まれるサブツリーもクローンするかどうかを制御します。 |
| [createEvent](../../com.aspose.html.dom.svg/svgsvgelement/createevent/)(String) | 実装がサポートするタイプの [`Event`](../../com.aspose.html.dom.events/event/) を作成します。 |
| [createSVGAngle](../../com.aspose.html.dom.svg/svgsvgelement/createsvgangle/)() | ドキュメントツリー外で SVGAngle オブジェクトを作成します。オブジェクトは 0 度（単位なし）に初期化されます。 |
| [createSVGLength](../../com.aspose.html.dom.svg/svgsvgelement/createsvglength/)() | ドキュメントツリー外で SVGLength オブジェクトを作成します。オブジェクトは 0 ユーザー単位に初期化されます。 |
| [createSVGMatrix](../../com.aspose.html.dom.svg/svgsvgelement/createsvgmatrix/)() | ドキュメントツリー外で SVGMatrix オブジェクトを作成します。オブジェクトは単位行列に初期化されます。 |
| [createSVGNumber](../../com.aspose.html.dom.svg/svgsvgelement/createsvgnumber/)() | ドキュメントツリー外で SVGNumber オブジェクトを作成します。オブジェクトは 0 の値に初期化されます。 |
| [createSVGPoint](../../com.aspose.html.dom.svg/svgsvgelement/createsvgpoint/)() | ドキュメントツリー外で SVGPoint オブジェクトを作成します。オブジェクトはユーザー座標系の点 (0,0) に初期化されます。 |
| [createSVGRect](../../com.aspose.html.dom.svg/svgsvgelement/createsvgrect/)() | ドキュメントツリー外で SVGRect オブジェクトを作成します。オブジェクトはすべての値が 0 ユーザー単位に設定された状態で初期化されます。 |
| [createSVGTransform](../../com.aspose.html.dom.svg/svgsvgelement/createsvgtransform/)() | ドキュメントツリー外で SVGTransform オブジェクトを作成します。オブジェクトは単位行列変換 (SVG_TRANSFORM_MATRIX) に初期化されます。 |
| [createSVGTransformFromMatrix](../../com.aspose.html.dom.svg/svgsvgelement/createsvgtransformfrommatrix/)(SVGMatrix) | ドキュメントツリー外で SVGTransform オブジェクトを作成します。オブジェクトは指定された行列変換（すなわち SVG_TRANSFORM_MATRIX）に初期化されます。パラメータ行列の値はコピーされ、matrix パラメータは SVGTransform::matrix として採用されません。 |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | 指定された [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) に対してイベントをディスパッチし、（同期的に）影響を受けた EventListener を適切な順序で呼び出します。通常のイベント処理規則（キャプチャフェーズやオプションのバブリングフェーズを含む）も、[`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) を使用して手動でディスパッチされたイベントにも適用されます。 |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | アンマネージドリソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。 |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | 名前で属性値を取得します。 |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | 要素の属性名を文字列の配列として返します。要素に属性がない場合は空の配列を返します。 |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | 名前で属性ノードを取得します。 |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | ローカル名とパッケージURIで Attr ノードを取得します。 |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | ローカル名とパッケージURIで属性値を取得します。 |
| [getBBox](../../com.aspose.html.dom.svg/svggraphicselement/getbbox/)() | 現在のユーザー空間（すなわち、‘transform’ 属性があれば適用後）における、含まれるすべてのグラフィック要素のジオメトリに対する厳密なバウンディングボックスを返します（ストローク、クリッピング、マスク、フィルター効果は除外）。なお、getBBox はメソッドが呼び出された時点の実際のバウンディングボックスを返す必要があり、要素がまだ描画されていない場合でも同様です。 |
| [getCTM](../../com.aspose.html.dom.svg/svggraphicselement/getctm/)() | 現在のユーザー単位（すなわち、‘transform’ 属性があれば適用後）から nearestViewportElement のビューポート座標系への変換行列を返します。 |
| [getCurrentTime](../../com.aspose.html.dom.svg/svgsvgelement/getcurrenttime/)() | 現在の SVG ドキュメントフラグメントの開始時刻に対する相対的な現在時刻（秒）を返します。getCurrentTime がドキュメントのタイムライン開始前に呼び出された場合（例：‘script’ 要素内のスクリプトがドキュメントの SVGLoad イベントがディスパッチされる前に実行される場合）、0 が返されます。 |
| [getElementById](../../com.aspose.html.dom.svg/svgsvgelement/getelementbyid/)(String) | この SVG ドキュメントフラグメント（検索はドキュメントツリーのサブセットに限定されます）内で、elementId で指定された id を持つ要素を検索します。要素が見つかった場合、その要素が返されます。該当する要素が存在しない場合は null を返します。同じ id を持つ要素が複数ある場合の動作は未定義です。 |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | 引数で指定されたすべてのクラスを持つ [`element`](../../com.aspose.html.dom/element/) 内のすべての要素を含む [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) オブジェクトを返します。 |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | 指定されたタグ名を持つすべての [`elements`](../../com.aspose.html.dom/element/) を文書順に含む [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) オブジェクトを返します。 |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | 指定されたローカル名とパッケージURI文字列を持つすべての [`elements`](../../com.aspose.html.dom/element/) を文書順に含む [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) オブジェクトを返します。 |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | このメソッドは ECMAScript オブジェクトを取得するために使用されます。 |
| [getScreenCTM](../../com.aspose.html.dom.svg/svggraphicselement/getscreenctm/)() | 現在のユーザー単位（すなわち、‘transform’ 属性があれば適用後）から親ユーザーエージェントが認識する「ピクセル」への変換行列を返します。ディスプレイデバイスの場合、理想的には物理的な画面ピクセルを表します。物理ピクセルサイズが不明な他のデバイスや環境では、CSS2 の「ピクセル」定義に類似したアルゴリズムが代わりに使用されます。要素がドキュメントツリーに接続されていない場合は null が返されます。このメソッドは本来 getClientCTM と名付けるべきでしたが、歴史的理由により getScreenCTM という名前が維持されています。 |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | この要素に指定された名前の属性が存在するか、デフォルト値を持つ場合は true を返し、そうでない場合は false を返します。 |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | この要素に指定されたローカル名とパッケージURIの属性が存在するか、デフォルト値を持つ場合は true を返し、そうでない場合は false を返します。 |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | このノード（要素の場合）が属性を持っているかどうかを返します |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Node インターフェイスの hasChildNodes() メソッドは、指定された [`Node`](../../com.aspose.html.dom/node/) が子ノードを持つかどうかを示すブール値を返します。 |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Node インターフェイスの insertBefore() メソッドは、参照ノードの前にノードを挿入し、指定された親ノードの子として配置します。 |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Node インターフェイスの isDefaultNamespace() メソッドは、パッケージURI を引数として受け取ります。指定されたノードでそのパッケージがデフォルトパッケージである場合は true、そうでない場合は false のブール値を返します。 |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | [`Node`](../../com.aspose.html.dom/node/) インターフェイスの isEqualNode() メソッドは、2 つのノードが等しいかどうかをテストします。ノードが等しいとは、同じタイプであり、定義上の特性（要素の場合は ID や子ノード数など）が同じで、属性が一致するなどの場合を指します。必要となるデータポイントの具体的なセットは、ノードのタイプによって異なります。 |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Node インターフェイスの isSameNode() メソッドは、=== 厳密等価演算子のレガシーエイリアスです。つまり、2 つのノードが同一であるか（言い換えれば、同じオブジェクトを参照しているか）をテストします。 |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Node インターフェイスの lookupNamespaceURI() メソッドは、プレフィックスをパラメータとして受け取り、該当ノード上で見つかった場合はそれに関連付けられたパッケージURI を返し、見つからない場合は null を返します。 |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Node インターフェイスの lookupPrefix() メソッドは、指定されたパッケージURIに対するプレフィックスを含む文字列を返し、存在しない場合は null を返します。複数のプレフィックスが可能な場合は、最初のプレフィックスが返されます。 |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | この Node の下位ツリー全体の深さにあるすべての [`Text`](../../com.aspose.html.dom/text/) ノード（属性ノードを含む）を、構造（例: [`elements`](../../com.aspose.html.dom/element/)、[`comments`](../../com.aspose.html.dom/comment/)、[`processing instructions`](../../com.aspose.html.dom/processinginstruction/)、[`CDATA sections`](../../com.aspose.html.dom/cdatasection/)、[`entity references`](../../com.aspose.html.dom/entityreference/)）だけが [`Text`](../../com.aspose.html.dom/text/) ノードを分離する「正規」形に変換します。つまり、隣接する Text ノードや空の Text ノードは存在しません。これは、ドキュメントの DOM 表示が保存して再読み込みした場合と同じになることを保証するために使用でき、特定の文書ツリー構造に依存する操作（例: XPointer [XPointer] ルックアップ）を使用する際に有用です。[`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) に添付された [`DOMConfiguration`](../../com.aspose.html/configuration/) オブジェクトのパラメータ "normalize-characters" が true の場合、このメソッドは Text ノードの文字も完全に正規化します。 |
| [pauseAnimations](../../com.aspose.html.dom.svg/svgsvgelement/pauseanimations/)() | この ‘svg’ 要素に対応する SVG ドキュメントフラグメント内で定義された、現在実行中のすべてのアニメーションを一時停止（＝pause）し、対応するアニメーション時計が再開されるまで停止した状態にします。 |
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
| [setCurrentTime](../../com.aspose.html.dom.svg/svgsvgelement/setcurrenttime/)(float) | この SVG ドキュメントフラグメントの時計を調整し、新しい現在時刻を設定します。setCurrentTime がドキュメントのタイムライン開始前に呼び出された場合（例：‘script’ 要素内のスクリプトがドキュメントの SVGLoad イベントがディスパッチされる前に実行される場合）、メソッドの最後の呼び出しで指定された秒数が、タイムライン開始後にドキュメントがシークする時刻となります。 |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | force が指定されていない場合、qualifiedName をトグルし、存在すれば削除し、存在しなければ追加します。force が true の場合、qualifiedName を追加します。force が false の場合、qualifiedName を削除します。 |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | force が指定されていない場合、qualifiedName をトグルし、存在すれば削除し、存在しなければ追加します。force が true の場合、qualifiedName を追加します。force が false の場合、qualifiedName を削除します。 |
| [toString](../../com.aspose.html.dom/node/toString/)() | このインスタンスを表す String を返します。 |
| [unpauseAnimations](../../com.aspose.html.dom.svg/svgsvgelement/unpauseanimations/)() | SVG ドキュメントフラグメント内で定義された現在実行中のアニメーションの一時停止を解除（＝unpause）し、アニメーション時計が停止された時点から再開されます。 |

### 関連項目

* class [SVGGraphicsElement](../svggraphicselement/)
* interface [ISVGFitToViewBox](../isvgfittoviewbox/)
* interface [IDocumentEvent](../../com.aspose.html.dom.events/idocumentevent/)
* interface [IViewCSS](../../com.aspose.html.dom.css/iviewcss/)
* interface [IDocumentCSS](../../com.aspose.html.dom.css/idocumentcss/)
* interface [ISVGZoomAndPan](../isvgzoomandpan/)
* package [com.aspose.html.dom.svg](../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../)
