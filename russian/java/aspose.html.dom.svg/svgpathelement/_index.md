---
title: "SVGPathElement Класс"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.dom.svg.SVGPathElement класс. Интерфейс SVGPathElement соответствует элементу path"
type: docs

url: /ru/java/com.aspose.html.dom.svg/svgpathelement/
---
## SVGPathElement class

Интерфейс SVGPathElement соответствует элементу ‘path’.

```java
public class SVGPathElement : SVGGeometryElement, ISVGAnimatedPathData
```

## Свойства

| Имя | Описание |
| --- | --- |
| [getAnimatedPathSegList](../../com.aspose.html.dom.svg/svgpathelement/animatedpathseglist/) Предоставляет доступ к текущему анимированному содержимому атрибута ‘d’ в форме, полностью соответствующей синтаксису SVG. Если указанный атрибут или свойство анимируется, содержит текущие анимированные значения атрибута или свойства, и как сам объект, так и его содержимое доступны только для чтения. Если указанный атрибут или свойство в данный момент не анимируется, содержит то же значение, что и pathSegList. |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) NamedNodeMap, содержащая атрибуты этого узла (если это Element), или null в противном случае. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Свойство baseURI только для чтения интерфейса Node возвращает абсолютный базовый URL документа, содержащего узел. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) Возвращает текущее количество узлов-элементов, являющихся дочерними для этого элемента. 0, если у этого элемента нет дочерних узлов типа nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Свойство childNodes только для чтения интерфейса Node возвращает живой [`NodeList`](../../com.aspose.html.collections/nodelist/) дочерних узлов данного элемента, где первый дочерний узел имеет индекс 0. Дочерние узлы включают элементы, текст и комментарии. |
| [getChildren](../../com.aspose.html.dom/element/children/) Возвращает дочерние элементы текущего элемента. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) Возвращает живой DOMTokenList, содержащий токены, полученные при разборе атрибута \"class\". |
| [getClassName](../../com.aspose.html.dom.svg/svgelement/classname/) Соответствует атрибуту ‘class’ данного элемента. |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
| [getFarthestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/farthestviewportelement/) Наиболее удалённый предок ‘svg’ элемента. Null, если текущий элемент является самым внешним svg элементом. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) Свойство firstChild только для чтения интерфейса [`Node`](../../com.aspose.html.dom/node/) возвращает первый дочерний узел в дереве, или null, если у узла нет детей. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) Возвращает первый дочерний элемент этого элемента. null, если у этого элемента нет дочерних элементов. |
[getId]
[setId] The value of the ‘id’ attribute on the given element, or the empty String if ‘id’ is not present. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) Свойство lastChild только для чтения интерфейса [`Node`](../../com.aspose.html.dom/node/) возвращает последний дочерний узел. Если его родитель — элемент, то дочерний узел обычно является элементом, текстовым узлом или комментарием. Возвращает null, если нет дочерних элементов. |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) Возвращает последний дочерний элемент этого элемента. null, если у этого элемента нет дочерних элементов. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) Возвращает локальную часть квалифицированного имени этого узла. Для узлов любого типа, отличных от ELEMENT_NODE и ATTRIBUTE_NODE, а также узлов, созданных методом DOM Level 1, например Document.createElement(), всегда возвращается null. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) URI пакета этого узла, или null, если не указано. |
| [getNearestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/nearestviewportelement/) Элемент, который устанавливает текущий viewport. Часто это ближайший предок ‘svg’. Null, если текущий элемент является самым внешним элементом svg. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) Возвращает следующий соседний элемент этого элемента. null, если у этого элемента нет соседних элементных узлов, идущих после него в дереве документа. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) Свойство только для чтения nextSibling интерфейса [`Node`](../../com.aspose.html.dom/node/) возвращает узел, непосредственно следующий за указанным в массиве [`childNodes`](../../com.aspose.html.dom/node/childnodes/), или возвращает null, если указанный узел является последним дочерним элементом в родительском элементе. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) Имя этого узла, в зависимости от его типа. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) Код, представляющий тип базового объекта. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | Свойство nodeValue интерфейса [`Node `](../../com.aspose.html.dom/node/) возвращает или задает значение текущего узла. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) Свойство только для чтения ownerDocument интерфейса Node возвращает объект верхнего уровня документа узла. |
| [getOwnerSVGElement](../../com.aspose.html.dom.svg/svgelement/ownersvgelement/) Наиболее близкий предок‑элемент ‘svg’. Null, если данный элемент является внешним элементом svg. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) Свойство только для чтения parentElement интерфейса [`Node`](../../com.aspose.html.dom/node/) возвращает родительский [`Element`](../../com.aspose.html.dom/element/) DOM‑узла, или null, если у узла нет родителя или его родитель не является элементом DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Свойство только для чтения parentNode интерфейса Node возвращает родителя указанного узла в дереве DOM. |
| [getPathLength](../../com.aspose.html.dom.svg/svggeometryelement/pathlength/) Соответствует атрибуту pathLength данного элемента. |
[getPathSegList]
[setPathSegList] Provides access to the base (i.e., static) contents of the ‘d’ attribute in a form which matches one-for-one with SVG's syntax. Thus, if the ‘d’ attribute has an "absolute moveto (M)" and an "absolute arcto (A)" command, then pathSegList will have two entries: a SVG_PATHSEG_MOVETO_ABS and a SVG_PATHSEG_ARC_ABS. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) Префикс пакета этого узла, или null, если он не указан. Когда он установлен в null, попытка изменить его не оказывает эффекта. |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) Возвращает предыдущий соседний элемент‑узел данного элемента. null, если у этого элемента нет соседних элемент‑узлов, предшествующих ему в дереве документа. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) Свойство только для чтения previousSibling интерфейса [`Node`](../../com.aspose.html.dom/node/) возвращает узел, непосредственно предшествующий указанному в списке [`childNodes`](../../com.aspose.html.dom/node/firstchild/) его родителя, или null, если указанный узел является первым в этом списке. |
| [getRequiredExtensions](../../com.aspose.html.dom.svg/svggraphicselement/requiredextensions/) Соответствует атрибуту ‘requiredExtensions’ у данного элемента. |
| [getRequiredFeatures](../../com.aspose.html.dom.svg/svggraphicselement/requiredfeatures/) Соответствует атрибуту ‘requiredFeatures’ у данного элемента. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) Возвращает shadowRoot, хранящийся в этом элементе, или null, если он закрыт. |
| [getStyle](../../com.aspose.html.dom.svg/svgelement/style/) Соответствует атрибуту ‘style’ в данном элементе. Если пользовательский агент не поддерживает стилизацию с помощью CSS, этот атрибут всегда должен иметь значение null. |
| [getSystemLanguage](../../com.aspose.html.dom.svg/svggraphicselement/systemlanguage/) Соответствует атрибуту ‘systemLanguage’ у данного элемента. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) Имя элемента. |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | Этот атрибут возвращает текстовое содержимое этого узла и его потомков. Когда он установлен в null, попытка изменить его не оказывает эффекта. При установке любые возможные дочерние узлы этого узла удаляются, и если новая строка не пуста и не null, заменяется одним текстовым узлом, содержащим строку, установленную в этом атрибуте. |
| [getTransform](../../com.aspose.html.dom.svg/svggraphicselement/transform/) Соответствует атрибуту ‘transform’ у данного элемента. |
| [getViewportElement](../../com.aspose.html.dom.svg/svgelement/viewportelement/) Элемент, установивший текущий viewport. Часто это ближайший предок‑элемент ‘svg’. Null, если данный элемент является внешним элементом svg. |

## Методы

| Имя | Описание |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | Метод addEventListener() интерфейса [`EventTarget `](../../com.aspose.html.dom/eventtarget/) устанавливает функцию, которая будет вызвана каждый раз, когда указанное событие доставляется цели. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | Метод addEventListener() интерфейса [EventTarget ](T:com.aspose.html.dom.EventTarget) устанавливает функцию, которая будет вызываться каждый раз, когда указанное событие доставляется к цели. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | Метод addEventListener() интерфейса [EventTarget ](T:com.aspose.html.dom.EventTarget) устанавливает функцию, которая будет вызываться каждый раз, когда указанное событие доставляется к цели. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Метод appendChild() интерфейса Node добавляет узел в конец списка дочерних элементов указанного родительского узла. Если переданный дочерний элемент является ссылкой на существующий узел в документе, appendChild() перемещает его из текущего положения в новое (не требуется удалять узел из его родительского узла перед добавлением его к другому узлу). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | Создаёт теневой корень и присоединяет его к текущему элементу. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Метод cloneNode() интерфейса Node возвращает дубликат узла, на котором был вызван этот метод. Его параметр определяет, будет ли также клонировано поддерево, содержащееся в узле, или нет. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Метод cloneNode() интерфейса Node возвращает дубликат узла, на котором был вызван этот метод. Его параметр определяет, будет ли также клонировано поддерево, содержащееся в узле, или нет. |
| [createSVGPathSegArcAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegarcabs/)(float, float, float, float, float, bool, bool) | Возвращает самостоятельный, безродительский объект SVGPathSegArcAbs. |
| [createSVGPathSegArcRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegarcrel/)(float, float, float, float, float, bool, bool) | Возвращает самостоятельный, безродительский объект SVGPathSegArcRel. |
| [createSVGPathSegClosePath](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegclosepath/)() | Возвращает самостоятельный, безродительский объект SVGPathSegClosePath. |
| [createSVGPathSegCurvetoCubicAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetocubicabs/)(float, float, float, float, float, float) | Возвращает самостоятельный, безродительский объект SVGPathSegCurvetoCubicAbs. |
| [createSVGPathSegCurvetoCubicRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetocubicrel/)(float, float, float, float, float, float) | Возвращает самостоятельный, безродительский объект SVGPathSegCurvetoCubicRel. |
| [createSVGPathSegCurvetoCubicSmoothAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetocubicsmoothabs/)(float, float, float, float) | Возвращает самостоятельный, безродительский объект SVGPathSegCurvetoCubicSmoothAbs. |
| [createSVGPathSegCurvetoCubicSmoothRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetocubicsmoothrel/)(float, float, float, float) | Возвращает самостоятельный, безродительский объект SVGPathSegCurvetoCubicSmoothRel. |
| [createSVGPathSegCurvetoQuadraticAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetoquadraticabs/)(float, float, float, float) | Возвращает самостоятельный, безродительский объект SVGPathSegCurvetoQuadraticAbs. |
| [createSVGPathSegCurvetoQuadraticRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetoquadraticrel/)(float, float, float, float) | Возвращает самостоятельный, безродительский объект SVGPathSegCurvetoQuadraticRel. |
| [createSVGPathSegCurvetoQuadraticSmoothAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetoquadraticsmoothabs/)(float, float) | Возвращает самостоятельный, безродительский объект SVGPathSegCurvetoQuadraticSmoothAbs. |
| [createSVGPathSegCurvetoQuadraticSmoothRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetoquadraticsmoothrel/)(float, float) | Возвращает самостоятельный, безродительский объект SVGPathSegCurvetoQuadraticSmoothRel. |
| [createSVGPathSegLinetoAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetoabs/)(float, float) | Возвращает самостоятельный, безродительский объект SVGPathSegLinetoAbs. |
| [createSVGPathSegLinetoHorizontalAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetohorizontalabs/)(float) | Возвращает самостоятельный, безродительский объект SVGPathSegLinetoHorizontalAbs. |
| [createSVGPathSegLinetoHorizontalRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetohorizontalrel/)(float) | Возвращает самостоятельный, безродительский объект SVGPathSegLinetoHorizontalRel. |
| [createSVGPathSegLinetoRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetorel/)(float, float) | Возвращает самостоятельный, безродительский объект SVGPathSegLinetoRel. |
| [createSVGPathSegLinetoVerticalAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetoverticalabs/)(float) | Возвращает самостоятельный, безродительский объект SVGPathSegLinetoVerticalAbs. |
| [createSVGPathSegLinetoVerticalRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetoverticalrel/)(float) | Возвращает самостоятельный, безродительский объект SVGPathSegLinetoVerticalRel. |
| [createSVGPathSegMovetoAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegmovetoabs/)(float, float) | Возвращает самостоятельный, безродительский объект SVGPathSegMovetoAbs. |
| [createSVGPathSegMovetoRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegmovetorel/)(float, float) | Возвращает отдельный, не имеющий родителя объект SVGPathSegMovetoRel. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Отправляет событие указанному [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (синхронно) вызывая затронутые EventListeners в соответствующем порядке. Обычные правила обработки событий (включая фазу захвата и необязательную фазу всплытия) также применяются к событиям, отправленным вручную с помощью [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, выпуском или сбросом неуправляемых ресурсов. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | Получает значение атрибута по имени. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | Возвращает имена атрибутов элемента в виде массива строк. Если у элемента нет атрибутов, возвращается пустой массив. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | Получает узел атрибута по имени. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | Получает узел Attr по локальному имени и URI пакета. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | Получает значение атрибута по локальному имени и URI пакета. |
| [getBBox](../../com.aspose.html.dom.svg/svggraphicselement/getbbox/)() | Возвращает плотный ограничивающий прямоугольник в текущем пользовательском пространстве (т.е. после применения атрибута ‘transform’, если он есть) для геометрии всех вложенных графических элементов, исключая обводку, обрезку, маскирование и эффекты фильтра). Обратите внимание, что getBBox должен возвращать фактический ограничивающий прямоугольник в момент вызова метода, даже если элемент ещё не был отрисован. |
| [getCTM](../../com.aspose.html.dom.svg/svggraphicselement/getctm/)() | Возвращает матрицу преобразования от текущих пользовательских единиц (т.е. после применения атрибута ‘transform’, если он есть) к системе координат viewport для nearestViewportElement. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | Возвращает объект [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/), содержащий все элементы внутри [`element`](../../com.aspose.html.dom/element/), которые имеют все классы, указанные в аргументе. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | Возвращает объект [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/), содержащий все [`elements`](../../com.aspose.html.dom/element/) с заданным именем тега, в порядке следования в документе. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | Возвращает объект [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/), содержащий все [`elements`](../../com.aspose.html.dom/element/) с заданным локальным именем и строкой URI пакета, в порядке следования в документе. |
| [getEquivalentPath](../../com.aspose.html.dom.svg/svggeometryelement/getequivalentpath/)() | Возвращает новый экземпляр [`SVGPathSegList`](../../com.aspose.html.dom.svg.paths/svgpathseglist/), который представляет [`SVGGeometryElement`](../svggeometryelement/) в виде сегментов пути. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Этот метод используется для получения объекта ECMAScript. |
| [getPointAtLength](../../com.aspose.html.dom.svg/svggeometryelement/getpointatlength/)(float) | Возвращает координату (x,y) в пользовательском пространстве, измеренную в единицах расстояния вдоль пути, используя алгоритм distance-along-a-path пользовательского агента. |
| [getScreenCTM](../../com.aspose.html.dom.svg/svggraphicselement/getscreenctm/)() | Возвращает матрицу преобразования от текущих пользовательских единиц (т.е. после применения атрибута ‘transform’, если он есть) к представлению «пикселя» родительским пользовательским агентом. Для дисплейных устройств это, как правило, физический пиксель экрана. Для других устройств или сред, где размеры физических пикселей неизвестны, может использоваться алгоритм, аналогичный определению «пикселя» в CSS2. Обратите внимание, что null возвращается, если этот элемент не включён в дерево документа. Этот метод более точно назывался бы getClientCTM, но имя getScreenCTM сохранено по историческим причинам. |
| [getTotalLength](../../com.aspose.html.dom.svg/svggeometryelement/gettotallength/)() | Возвращает вычисленное пользовательским агентом значение общей длины пути, используя алгоритм distance-along-a-path, в виде расстояния в текущей системе координат пользователя. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | Возвращает true, если атрибут с заданным именем указан у этого элемента или имеет значение по умолчанию, иначе false. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | Возвращает true, если атрибут с заданным локальным именем и URI пакета указан у этого элемента или имеет значение по умолчанию, иначе false. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | Возвращает, имеет ли этот узел (если это элемент) какие-либо атрибуты |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Метод hasChildNodes() интерфейса Node возвращает логическое значение, указывающее, имеет ли данный [`Node`](../../com.aspose.html.dom/node/) дочерние узлы. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Метод insertBefore() интерфейса Node вставляет узел перед ссылочным узлом в качестве дочернего элемента указанного родительского узла. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Метод isDefaultNamespace() интерфейса Node принимает URI пакета в качестве аргумента. Он возвращает логическое значение, которое истинно, если пакет является пакетом по умолчанию у данного узла, и ложно в противном случае. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | Метод isEqualNode() интерфейса [`Node`](../../com.aspose.html.dom/node/) проверяет, равны ли два узла. Два узла считаются равными, если они имеют один и тот же тип, определяющие характеристики (для элементов это их ID, количество дочерних элементов и т.д.), их атрибуты совпадают и т.п. Конкретный набор данных, который должен совпадать, зависит от типов узлов. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Метод isSameNode() интерфейса Node является устаревшим псевдонимом для оператора строгого равенства ===. То есть он проверяет, являются ли два узла одинаковыми (другими словами, ссылаются ли они на один и тот же объект). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Метод lookupNamespaceURI() интерфейса Node принимает префикс в качестве параметра и возвращает URI пакета, связанный с ним у данного узла, если найден (и null, если нет). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Метод lookupPrefix() интерфейса Node возвращает строку (String), содержащую префикс для заданного URI пакета, если он присутствует, и null, если нет. Когда возможно несколько префиксов, возвращается первый префикс. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Помещает все узлы [`Text`](../../com.aspose.html.dom/text/) на полной глубине поддерева под этим Node, включая узлы атрибутов, в «нормальную» форму, где только структура (например, [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), и [`entity references`](../../com.aspose.html.dom/entityreference/)) разделяет узлы [`Text`](../../com.aspose.html.dom/text/), т.е. нет соседних узлов Text и пустых узлов Text. Это можно использовать, чтобы гарантировать, что представление DOM документа совпадает с тем, как если бы он был сохранён и заново загружен, и полезно, когда операции (например, поиск XPointer [XPointer]) зависят от определённой структуры дерева документа. Если параметр "normalize-characters" объекта [`DOMConfiguration`](../../com.aspose.html/configuration/), прикреплённого к [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/), имеет значение true, этот метод также полностью нормализует символы узлов Text. |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | Возвращает первый элемент Element в документе, который соответствует селектору. |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | Возвращает NodeList всех элементов Element в документе, которые соответствуют селектору. |
| [remove](../../com.aspose.html.dom/element/remove/)() | Удаляет этот экземпляр. |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | Удаляет атрибут по имени. |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | Удаляет указанный узел атрибута. |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | Удаляет атрибут по локальному имени и URI пакета. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Метод removeChild() интерфейса Node удаляет дочерний узел из DOM и возвращает удалённый узел. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Этот метод позволяет удалять обработчики событий с целевого объекта события. Если обработчик удаляется из элемента во время обработки события, он не будет вызван текущими действиями. Обработчики событий никогда не могут быть вызваны после их удаления. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Этот метод позволяет удалять обработчики событий с целевого объекта события. Если обработчик удаляется из элемента во время обработки события, он не будет вызван текущими действиями. Обработчики событий никогда не могут быть вызваны после их удаления. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Этот метод позволяет удалять обработчики событий с целевого объекта события. Если обработчик удаляется из элемента во время обработки события, он не будет вызван текущими действиями. Обработчики событий никогда не могут быть вызваны после их удаления. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Заменяет дочерний узел oldChild узлом newChild в списке дочерних узлов и возвращает узел oldChild. Если newChild является объектом [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/), oldChild заменяется всеми дочерними узлами [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/), которые вставляются в том же порядке. Если newChild уже находится в дереве, он сначала удаляется. |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | Добавляет новый атрибут. Если атрибут с таким именем уже присутствует в элементе, его значение изменяется на значение параметра value. |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | Добавляет новый узел атрибута. Если атрибут с таким именем (nodeName) уже присутствует в элементе, он заменяется новым. |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | Добавляет новый атрибут. Если атрибут с таким локальным именем и URI пакета уже присутствует в элементе, он заменяется новым. |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | Добавляет новый атрибут. Если атрибут с тем же локальным именем и URI пакета уже присутствует в элементе, его префикс изменяется на префикс из qualifiedName, а его значение изменяется на значение параметра value. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | Если параметр force не указан, «переключает» qualifiedName, удаляя его, если он присутствует, и добавляя, если отсутствует. Если force равно true, добавляет qualifiedName. Если force равно false, удаляет qualifiedName. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | Если параметр force не указан, «переключает» qualifiedName, удаляя его, если он присутствует, и добавляя, если отсутствует. Если force равно true, добавляет qualifiedName. Если force равно false, удаляет qualifiedName. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Возвращает String, представляющий этот экземпляр. |

### См. также

* class [SVGGeometryElement](../svggeometryelement/)
* interface [ISVGAnimatedPathData](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/)
* package [com.aspose.html.dom.svg](../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../)
