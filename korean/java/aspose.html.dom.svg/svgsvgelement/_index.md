---
title: "SVGSVGElement 클래스"
second_title: "Aspose.HTML for Java API 참조"
description: "com.aspose.html.dom.svg.SVGSVGElement 클래스. 핵심 인터페이스 정의는 SVGSVGElement 인터페이스이며, 이는 svg 요소에 해당하는 인터페이스입니다. 이 인터페이스는 행렬 연산 및 시각적 렌더링 장치에서 다시 그리기 시간을 제어하는 기능과 같은 다양한 일반적으로 사용되는 유틸리티 메서드를 포함합니다."
type: docs

url: /ko/java/com.aspose.html.dom.svg/svgsvgelement/
---
## SVGSVGElement class

핵심 인터페이스 정의는 SVGSVGElement 인터페이스이며, 이는 ‘svg’ 요소에 해당하는 인터페이스입니다. 이 인터페이스는 행렬 연산 및 시각 렌더링 장치에서 다시 그리기 시간을 제어하는 기능과 같은 다양한 일반적으로 사용되는 유틸리티 메서드를 포함합니다.

```java
public class SVGSVGElement : SVGGraphicsElement, IDocumentEvent, ISVGFitToViewBox, ISVGZoomAndPan
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) 이 노드(요소인 경우)의 속성을 포함하는 NamedNodeMap이며, 그렇지 않으면 null을 반환합니다. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Node 인터페이스의 읽기 전용 baseURI 속성은 노드를 포함하는 문서의 절대 기본 URL을 반환합니다. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) 이 요소의 자식인 요소 노드 현재 개수를 반환합니다. nodeType이 1인 자식 노드가 없으면 0을 반환합니다. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Node 인터페이스의 읽기 전용 childNodes 속성은 주어진 요소의 자식 노드에 대한 실시간 [`NodeList`](../../com.aspose.html.collections/nodelist/)을 반환하며, 첫 번째 자식 노드의 인덱스는 0입니다. 자식 노드에는 요소, 텍스트 및 주석이 포함됩니다. |
| [getChildren](../../com.aspose.html.dom/element/children/) 현재 요소의 자식 요소들을 반환합니다. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) "class" 속성을 파싱하여 얻은 토큰을 포함하는 실시간 DOMTokenList를 반환합니다. |
| [getClassName](../../com.aspose.html.dom.svg/svgelement/classname/) 주어진 요소의 ‘class’ 속성에 해당합니다. |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
[getCurrentScale]
[setCurrentScale] On an outermost svg element, this attribute indicates the current scale factor relative to the initial view to take into account user magnification and panning operations, as described under Magnification and panning. DOM attributes currentScale and currentTranslate are equivalent to the 2x3 matrix [a b c d e f] = [currentScale 0 0 currentScale currentTranslate.x currentTranslate.y]. If "magnification" is enabled (i.e., zoomAndPan="magnify"), then the effect is as if an extra transformation were placed at the outermost level on the SVG document fragment (i.e., outside the outermost svg element). When accessed on an ‘svg’ element that is not an outermost svg element, it is undefined what behavior this attribute has. |
| [getCurrentTranslate](../../com.aspose.html.dom.svg/svgsvgelement/currenttranslate/) 최외곽 svg 요소에서 사용자 \"magnification\"을 고려한 해당 변환 계수를 제공합니다. 최외곽 svg 요소가 아닌 ‘svg’ 요소에서 접근할 경우, 이 속성의 동작은 정의되지 않습니다. |
| [getFarthestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/farthestviewportelement/) 가장 먼 조상 ‘svg’ 요소입니다. 현재 요소가 가장 바깥쪽 svg 요소인 경우 null입니다. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) [`Node`](../../com.aspose.html.dom/node/) 인터페이스의 읽기 전용 firstChild 속성은 트리에서 노드의 첫 번째 자식을 반환하며, 자식이 없으면 null을 반환합니다. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) 이 요소의 첫 번째 자식 요소 노드를 반환합니다. 자식 요소가 없으면 null을 반환합니다. |
| [getHeight](../../com.aspose.html.dom.svg/svgsvgelement/height/) 지정된 ‘svg’ 요소의 ‘height’ 속성에 해당합니다. |
[getId]
[setId] The value of the ‘id’ attribute on the given element, or the empty String if ‘id’ is not present. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) [`Node`](../../com.aspose.html.dom/node/) 인터페이스의 읽기 전용 lastChild 속성은 노드의 마지막 자식을 반환합니다. 부모가 요소인 경우, 자식은 일반적으로 요소 노드, 텍스트 노드 또는 주석 노드입니다. 자식 요소가 없으면 null을 반환합니다. |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) 이 요소의 마지막 자식 요소 노드를 반환합니다. 자식 요소가 없으면 null을 반환합니다. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) 이 노드의 한정 이름에서 로컬 부분을 반환합니다. ELEMENT_NODE와 ATTRIBUTE_NODE가 아닌 모든 유형의 노드 및 Document.createElement()와 같은 DOM Level 1 메서드로 생성된 노드의 경우 항상 null을 반환합니다. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) 이 노드의 패키지 URI이며, 지정되지 않은 경우 null을 반환합니다. |
| [getNearestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/nearestviewportelement/) 현재 뷰포트를 설정한 요소입니다. 일반적으로 가장 가까운 조상 ‘svg’ 요소입니다. 현재 요소가 가장 바깥쪽 svg 요소인 경우 null입니다. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) 이 요소의 다음 형제 요소 노드를 반환합니다. 문서 트리에서 이 요소 뒤에 오는 형제 요소 노드가 없으면 null을 반환합니다. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) [`Node`](../../com.aspose.html.dom/node/) 인터페이스의 읽기 전용 nextSibling 속성은 부모의 [`childNodes`](../../com.aspose.html.dom/node/childnodes/)에서 지정된 노드 바로 다음에 오는 노드를 반환하며, 지정된 노드가 부모 요소의 마지막 자식인 경우 null을 반환합니다. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) 이 노드의 유형에 따라 이름을 반환합니다. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) 기본 객체 유형을 나타내는 코드. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | 현재 노드의 값을 반환하거나 설정하는 [`Node `](../../com.aspose.html.dom/node/) 인터페이스의 nodeValue 속성입니다. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) 읽기 전용 ownerDocument 속성은 Node 인터페이스에서 노드의 최상위 문서 객체를 반환합니다. |
| [getOwnerSVGElement](../../com.aspose.html.dom.svg/svgelement/ownersvgelement/) 가장 가까운 상위 ‘svg’ 요소입니다. 주어진 요소가 최외곽 svg 요소인 경우 null을 반환합니다. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) 읽기 전용 parentElement 속성은 [`Node`](../../com.aspose.html.dom/node/) 인터페이스에서 DOM 노드의 상위 [`Element`](../../com.aspose.html.dom/element/)을 반환하며, 노드에 상위가 없거나 상위가 DOM Element가 아닌 경우 null을 반환합니다. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) 읽기 전용 parentNode 속성은 Node 인터페이스에서 지정된 노드의 DOM 트리 상위 노드를 반환합니다. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) 이 노드의 패키지 접두사이며, 지정되지 않은 경우 null을 반환합니다. null로 정의된 경우 설정해도 효과가 없습니다. |
| [getPreserveAspectRatio](../../com.aspose.html.dom.svg/svgsvgelement/preserveaspectratio/) 지정된 요소의 ‘preserveAspectRatio’ 속성에 해당합니다. |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) 이 요소의 이전 형제 요소 노드를 반환합니다. 문서 트리에서 이 요소보다 앞에 있는 형제 요소 노드가 없으면 null을 반환합니다. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) 읽기 전용 previousSibling 속성은 [`Node`](../../com.aspose.html.dom/node/) 인터페이스에서 지정된 노드의 부모 [`childNodes`](../../com.aspose.html.dom/node/firstchild/) 목록에서 바로 앞에 있는 노드를 반환하며, 지정된 노드가 목록의 첫 번째인 경우 null을 반환합니다. |
| [getRequiredExtensions](../../com.aspose.html.dom.svg/svggraphicselement/requiredextensions/) 지정된 요소의 ‘requiredExtensions’ 속성에 해당합니다. |
| [getRequiredFeatures](../../com.aspose.html.dom.svg/svggraphicselement/requiredfeatures/) 지정된 요소의 ‘requiredFeatures’ 속성에 해당합니다. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) 이 요소에 저장된 shadowRoot를 반환하며, 닫힌 경우 null을 반환합니다. |
| [getStyle](../../com.aspose.html.dom.svg/svgelement/style/) 주어진 요소의 ‘style’ 속성에 해당합니다. 사용자 에이전트가 CSS 스타일링을 지원하지 않을 경우, 이 속성은 항상 null 값을 가져야 합니다. |
| [getSystemLanguage](../../com.aspose.html.dom.svg/svggraphicselement/systemlanguage/) 지정된 요소의 ‘systemLanguage’ 속성에 해당합니다. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) 요소의 이름입니다. |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | 이 속성은 이 노드와 그 하위 노드들의 텍스트 내용을 반환합니다. null로 정의된 경우, 설정해도 효과가 없습니다. 설정 시, 이 노드가 가질 수 있는 모든 자식이 제거되고, 새로운 문자열이 비어 있지 않거나 null이 아니면 해당 문자열을 포함하는 단일 Text 노드로 교체됩니다. |
| [getTransform](../../com.aspose.html.dom.svg/svggraphicselement/transform/) 지정된 요소의 ‘transform’ 속성에 해당합니다. |
| [getViewBox](../../com.aspose.html.dom.svg/svgsvgelement/viewbox/) 지정된 요소의 ‘viewBox’ 속성에 해당합니다. |
| [getViewportElement](../../com.aspose.html.dom.svg/svgelement/viewportelement/) 현재 뷰포트를 설정한 요소입니다. 일반적으로 가장 가까운 상위 ‘svg’ 요소이며, 주어진 요소가 최외곽 svg 요소인 경우 null을 반환합니다. |
| [getWidth](../../com.aspose.html.dom.svg/svgsvgelement/width/) 지정된 ‘svg’ 요소의 ‘width’ 속성에 해당합니다. |
| [X](../../com.aspose.html.dom.svg/svgsvgelement/x/) { get; } | 주어진 ‘svg’ 요소의 ‘x’ 속성에 해당합니다. |
| [Y](../../com.aspose.html.dom.svg/svgsvgelement/y/) { get; } | 주어진 ‘svg’ 요소의 ‘y’ 속성에 해당합니다. |
[getZoomAndPan]
[setZoomAndPan] Corresponds to attribute ‘zoomAndPan’ on the given element. The value must be one of the SVG_ZOOMANDPAN_* constants defined on this interface. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | `[`EventTarget `](../../com.aspose.html.dom/eventtarget/) 인터페이스의 addEventListener() 메서드는 지정된 이벤트가 대상에 전달될 때마다 호출되는 함수를 설정합니다. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | [EventTarget ](T:com.aspose.html.dom.EventTarget) 인터페이스의 addEventListener() 메서드는 지정된 이벤트가 대상에 전달될 때마다 호출되는 함수를 설정합니다. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | [EventTarget ](T:com.aspose.html.dom.EventTarget) 인터페이스의 addEventListener() 메서드는 지정된 이벤트가 대상에 전달될 때마다 호출되는 함수를 설정합니다. |
| [animationsPaused](../../com.aspose.html.dom.svg/svgsvgelement/animationspaused/)() | 이 SVG 문서 조각이 일시 중지 상태이면 true를 반환합니다. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Node 인터페이스의 appendChild() 메서드는 지정된 부모 노드의 자식 목록 끝에 노드를 추가합니다. 주어진 자식이 문서에 이미 존재하는 노드에 대한 참조인 경우, appendChild()는 해당 노드를 현재 위치에서 새로운 위치로 이동시킵니다(다른 노드에 추가하기 전에 부모 노드에서 제거할 필요가 없습니다). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | shadow root를 생성하고 현재 요소에 연결합니다. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Node 인터페이스의 cloneNode() 메서드는 호출된 노드의 복제본을 반환합니다. 매개변수는 노드에 포함된 하위 트리를 복제할지 여부를 제어합니다. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Node 인터페이스의 cloneNode() 메서드는 호출된 노드의 복제본을 반환합니다. 매개변수는 노드에 포함된 하위 트리를 복제할지 여부를 제어합니다. |
| [createEvent](../../com.aspose.html.dom.svg/svgsvgelement/createevent/)(String) | 구현에서 지원하는 유형의 [`Event`](../../com.aspose.html.dom.events/event/)를 생성합니다. |
| [createSVGAngle](../../com.aspose.html.dom.svg/svgsvgelement/createsvgangle/)() | 문서 트리 외부에서 SVGAngle 객체를 생성합니다. 객체는 0도(단위 없음) 값으로 초기화됩니다. |
| [createSVGLength](../../com.aspose.html.dom.svg/svgsvgelement/createsvglength/)() | 문서 트리 외부에서 SVGLength 객체를 생성합니다. 객체는 0 사용자 단위 값으로 초기화됩니다. |
| [createSVGMatrix](../../com.aspose.html.dom.svg/svgsvgelement/createsvgmatrix/)() | 문서 트리 외부에서 SVGMatrix 객체를 생성합니다. 객체는 단위 행렬로 초기화됩니다. |
| [createSVGNumber](../../com.aspose.html.dom.svg/svgsvgelement/createsvgnumber/)() | 문서 트리 외부에서 SVGNumber 객체를 생성합니다. 객체는 0 값으로 초기화됩니다. |
| [createSVGPoint](../../com.aspose.html.dom.svg/svgsvgelement/createsvgpoint/)() | 문서 트리 외부에서 SVGPoint 객체를 생성합니다. 객체는 사용자 좌표계에서 (0,0) 점으로 초기화됩니다. |
| [createSVGRect](../../com.aspose.html.dom.svg/svgsvgelement/createsvgrect/)() | 문서 트리 외부에서 SVGRect 객체를 생성합니다. 객체는 모든 값이 0 사용자 단위로 설정되도록 초기화됩니다. |
| [createSVGTransform](../../com.aspose.html.dom.svg/svgsvgelement/createsvgtransform/)() | 문서 트리 외부에서 SVGTransform 객체를 생성합니다. 객체는 단위 행렬 변환(SVG_TRANSFORM_MATRIX)으로 초기화됩니다. |
| [createSVGTransformFromMatrix](../../com.aspose.html.dom.svg/svgsvgelement/createsvgtransformfrommatrix/)(SVGMatrix) | 문서 트리 외부에서 SVGTransform 객체를 생성합니다. 객체는 지정된 행렬 변환(예: SVG_TRANSFORM_MATRIX)으로 초기화됩니다. 매개변수 행렬의 값이 복사되며, 행렬 매개변수는 SVGTransform::matrix로 채택되지 않습니다. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | 지정된 [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/)에 이벤트를 디스패치하고(동기적으로) 해당 EventListener들을 적절한 순서로 호출합니다. 일반적인 이벤트 처리 규칙(캡처 및 선택적 버블링 단계 포함)도 [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/)를 사용해 수동으로 디스패치된 이벤트에 적용됩니다. |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | 관리되지 않는 리소스를 해제, 해방 또는 재설정과 관련된 애플리케이션 정의 작업을 수행합니다. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | 이름으로 속성 값을 검색합니다. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | 요소의 속성 이름을 문자열 배열로 반환합니다. 요소에 속성이 없으면 빈 배열을 반환합니다. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | 이름으로 속성 노드를 검색합니다. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | 지역 이름과 패키지 URI로 Attr 노드를 검색합니다. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | 지역 이름과 패키지 URI로 속성 값을 검색합니다. |
| [getBBox](../../com.aspose.html.dom.svg/svggraphicselement/getbbox/)() | 현재 사용자 공간(즉, ‘transform’ 속성이 적용된 경우)에서 모든 포함된 그래픽 요소의 기하학에 대한 정확한 경계 상자를 반환합니다(스트로크, 클리핑, 마스킹 및 필터 효과는 제외). getBBox는 메서드가 호출된 시점의 실제 경계 상자를 반환해야 하며, 요소가 아직 렌더링되지 않은 경우에도 마찬가지임을 유의하십시오. |
| [getCTM](../../com.aspose.html.dom.svg/svggraphicselement/getctm/)() | 현재 사용자 단위(‘transform’ 속성이 적용된 경우)에서 nearestViewportElement에 대한 뷰포트 좌표계로 변환하는 변환 행렬을 반환합니다. |
| [getCurrentTime](../../com.aspose.html.dom.svg/svgsvgelement/getcurrenttime/)() | 현재 SVG 문서 조각의 시작 시간에 대한 상대적인 현재 시간을 초 단위로 반환합니다. 문서 타임라인이 시작되기 전에 getCurrentTime이 호출되면(예: ‘script’ 요소에서 실행되는 스크립트가 문서의 SVGLoad 이벤트가 발생하기 전에 호출되는 경우) 0을 반환합니다. |
| [getElementById](../../com.aspose.html.dom.svg/svgsvgelement/getelementbyid/)(String) | 이 SVG 문서 조각(즉, 검색이 문서 트리의 일부에 제한됨)에서 elementId로 지정된 id를 가진 Element를 검색합니다. Element가 발견되면 해당 Element를 반환합니다. 해당 요소가 없으면 null을 반환합니다. 동일한 id를 가진 요소가 둘 이상 존재할 경우 동작은 정의되지 않습니다. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | 인수에 지정된 모든 클래스를 가진 [`element`](../../com.aspose.html.dom/element/) 내부의 모든 요소를 포함하는 [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) 객체를 반환합니다. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | 지정된 태그 이름을 가진 모든 [`elements`](../../com.aspose.html.dom/element/)를 문서 순서대로 포함하는 [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) 객체를 반환합니다. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | 지정된 지역 이름과 패키지 URI 문자열을 가진 모든 [`elements`](../../com.aspose.html.dom/element/)를 문서 순서대로 포함하는 [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) 객체를 반환합니다. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | 이 메서드는 ECMAScript 객체를 검색하는 데 사용됩니다. |
| [getScreenCTM](../../com.aspose.html.dom.svg/svggraphicselement/getscreenctm/)() | 현재 사용자 단위(‘transform’ 속성이 적용된 경우)에서 상위 사용자 에이전트가 인식하는 "픽셀"까지의 변환 행렬을 반환합니다. 디스플레이 장치의 경우 이는 이상적으로 물리적인 화면 픽셀을 나타냅니다. 물리적 픽셀 크기를 알 수 없는 다른 장치나 환경에서는 CSS2 정의의 "픽셀"과 유사한 알고리즘을 사용할 수 있습니다. 이 요소가 문서 트리에 연결되어 있지 않으면 null이 반환됩니다. 이 메서드는 getClientCTM이라는 이름이 더 적절했겠지만, 역사적 이유로 getScreenCTM이라는 이름이 유지됩니다. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | 주어진 이름의 속성이 이 요소에 지정되어 있거나 기본값을 가지고 있으면 true를 반환하고, 그렇지 않으면 false를 반환합니다. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | 주어진 지역 이름 및 패키지 URI를 가진 속성이 이 요소에 지정되어 있거나 기본값을 가지고 있으면 true를 반환하고, 그렇지 않으면 false를 반환합니다. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | 이 노드(요소인 경우)가 속성을 가지고 있는지 여부를 반환합니다. |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Node 인터페이스의 hasChildNodes() 메서드는 주어진 [`Node`](../../com.aspose.html.dom/node/)에 자식 노드가 있는지 여부를 나타내는 부울 값을 반환합니다. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Node 인터페이스의 insertBefore() 메서드는 지정된 부모 노드의 자식으로서 기준 노드 앞에 노드를 삽입합니다. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Node 인터페이스의 isDefaultNamespace() 메서드는 패키지 URI를 인수로 받습니다. 해당 패키지가 주어진 노드의 기본 패키지이면 true, 그렇지 않으면 false인 부울 값을 반환합니다. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | `[`Node`](../../com.aspose.html.dom/node/)` 인터페이스의 isEqualNode() 메서드는 두 노드가 같은지 테스트합니다. 두 노드는 동일한 유형, 정의 특성(요소의 경우 ID, 자식 수 등), 속성이 일치할 때 동일하며, 일치해야 하는 구체적인 데이터 포인트는 노드 유형에 따라 달라집니다. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Node 인터페이스의 isSameNode() 메서드는 === 엄격 동등 연산자에 대한 레거시 별칭입니다. 즉, 두 노드가 동일한지(다시 말해, 같은 객체를 참조하는지) 테스트합니다. |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Node 인터페이스의 lookupNamespaceURI() 메서드는 접두사를 매개변수로 받아, 해당 노드에서 찾은 경우 연결된 패키지 URI를 반환하고, 찾지 못하면 null을 반환합니다. |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Node 인터페이스의 lookupPrefix() 메서드는 주어진 패키지 URI에 대한 접두사가 있으면 해당 접두사를 포함한 문자열을 반환하고, 없으면 null을 반환합니다. 여러 접두사가 가능한 경우 첫 번째 접두사가 반환됩니다. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | 이 Node 아래의 서브 트리 전체 깊이에 있는 모든 [`Text`](../../com.aspose.html.dom/text/) 노드(속성 노드 포함)를 \"정규\" 형태로 변환합니다. 이 형태에서는 구조(예: [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), [`entity references`](../../com.aspose.html.dom/entityreference/))만이 [`Text`](../../com.aspose.html.dom/text/) 노드를 구분하도록 하여 인접한 Text 노드나 빈 Text 노드가 없게 됩니다. 이는 문서의 DOM 뷰가 저장 후 다시 로드한 것과 동일하도록 보장하는 데 사용할 수 있으며, 특정 문서 트리 구조에 의존하는 작업(예: XPointer [XPointer] 조회)에도 유용합니다. [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/)에 연결된 [`DOMConfiguration`](../../com.aspose.html/configuration/) 객체의 \"normalize-characters\" 매개변수가 true이면 이 메서드는 Text 노드의 문자도 완전히 정규화합니다. |
| [pauseAnimations](../../com.aspose.html.dom.svg/svgsvgelement/pauseanimations/)() | 이 ‘svg’ 요소에 해당하는 SVG 문서 조각 내에 정의된 현재 실행 중인 모든 애니메이션을 일시 중지(즉, 정지)시켜, 해당 문서 조각의 애니메이션 시계가 다시 재개될 때까지 멈추게 합니다. |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | 문서에서 선택자와 일치하는 첫 번째 Element를 반환합니다. |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | 문서에서 선택자와 일치하는 모든 Element의 NodeList를 반환합니다. |
| [remove](../../com.aspose.html.dom/element/remove/)() | 이 인스턴스를 제거합니다. |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | 이름으로 속성을 제거합니다. |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | 지정된 속성 노드를 제거합니다. |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | 지역 이름과 패키지 URI로 속성을 제거합니다. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Node 인터페이스의 removeChild() 메서드는 DOM에서 자식 노드를 제거하고 제거된 노드를 반환합니다. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | 이 메서드는 이벤트 대상에서 이벤트 리스너를 제거할 수 있게 합니다. 이벤트가 처리되는 중에 이벤트 리스너가 대상에서 제거되면 현재 동작에 의해 트리거되지 않습니다. 이벤트 리스너는 제거된 후에는 절대 호출될 수 없습니다. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | 이 메서드는 이벤트 대상에서 이벤트 리스너를 제거할 수 있게 합니다. 이벤트가 처리되는 중에 이벤트 리스너가 대상에서 제거되면 현재 동작에 의해 트리거되지 않습니다. 이벤트 리스너는 제거된 후에는 절대 호출될 수 없습니다. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | 이 메서드는 이벤트 대상에서 이벤트 리스너를 제거할 수 있게 합니다. 이벤트가 처리되는 중에 이벤트 리스너가 대상에서 제거되면 현재 동작에 의해 트리거되지 않습니다. 이벤트 리스너는 제거된 후에는 절대 호출될 수 없습니다. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | 자식 노드 목록에서 oldChild를 newChild로 교체하고 oldChild 노드를 반환합니다. newChild가 [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) 객체인 경우, oldChild는 해당 [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/)의 모든 자식으로 교체되며, 동일한 순서로 삽입됩니다. newChild가 이미 트리 안에 있는 경우 먼저 제거됩니다. |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | 새 속성을 추가합니다. 해당 이름의 속성이 이미 요소에 존재하면, 그 값은 value 매개변수의 값으로 변경됩니다. |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | 새 속성 노드를 추가합니다. 해당 이름(nodeName)의 속성이 이미 요소에 존재하면, 새로운 속성으로 교체됩니다. |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | 새 속성을 추가합니다. 해당 로컬 이름과 패키지 URI를 가진 속성이 이미 요소에 존재하면, 새로운 속성으로 교체됩니다. |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | 새 속성을 추가합니다. 동일한 로컬 이름과 패키지 URI를 가진 속성이 이미 요소에 존재하면, 그 접두사는 qualifiedName의 접두사 부분으로 변경되고, 값은 value 매개변수의 값으로 변경됩니다. |
| [setCurrentTime](../../com.aspose.html.dom.svg/svgsvgelement/setcurrenttime/)(float) | 이 SVG 문서 조각의 시계를 조정하여 새로운 현재 시간을 설정합니다. 문서 타임라인이 시작되기 전에 setCurrentTime이 호출되면(예: ‘script’ 요소에서 실행되는 스크립트가 문서의 SVGLoad 이벤트가 발생하기 전에 호출되는 경우) 메서드의 마지막 호출에서 전달된 초 값이 문서 타임라인이 시작될 때 문서가 이동할 시간을 지정합니다. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | force가 지정되지 않으면 qualifiedName을 "토글"하여 존재하면 제거하고 존재하지 않으면 추가합니다. force가 true이면 qualifiedName을 추가하고, false이면 qualifiedName을 제거합니다. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | force가 지정되지 않으면 qualifiedName을 "토글"하여 존재하면 제거하고 존재하지 않으면 추가합니다. force가 true이면 qualifiedName을 추가하고, false이면 qualifiedName을 제거합니다. |
| [toString](../../com.aspose.html.dom/node/toString/)() | 이 인스턴스를 나타내는 문자열을 반환합니다. |
| [unpauseAnimations](../../com.aspose.html.dom.svg/svgsvgelement/unpauseanimations/)() | SVG 문서 조각 내에 정의된 현재 실행 중인 애니메이션을 재개(즉, 일시 정지 해제)하여, 애니메이션 시계가 일시 중지된 시점부터 계속 진행되게 합니다. |

### 또 보기

* class [SVGGraphicsElement](../svggraphicselement/)
* interface [ISVGFitToViewBox](../isvgfittoviewbox/)
* interface [IDocumentEvent](../../com.aspose.html.dom.events/idocumentevent/)
* interface [IViewCSS](../../com.aspose.html.dom.css/iviewcss/)
* interface [IDocumentCSS](../../com.aspose.html.dom.css/idocumentcss/)
* interface [ISVGZoomAndPan](../isvgzoomandpan/)
* package [com.aspose.html.dom.svg](../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../)
