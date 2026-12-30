---
title: "فئة SVGSVGElement"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "فئة com.aspose.html.dom.svg.SVGSVGElement. تعريف الواجهة الرئيسية هو واجهة SVGSVGElement التي تتطابق مع عنصر svg. تحتوي هذه الواجهة على طرق مساعدة متنوعة وشائعة الاستخدام مثل عمليات المصفوفات والقدرة على التحكم في وقت إعادة الرسم على أجهزة العرض البصرية."
type: docs

url: /ar/java/com.aspose.html.dom.svg/svgsvgelement/
---
## SVGSVGElement class

تعريف الواجهة الأساسية هو واجهة SVGSVGElement، وهي الواجهة التي تتطابق مع العنصر ‘svg’. تحتوي هذه الواجهة على طرق مساعدة متنوعة وشائعة الاستخدام، مثل عمليات المصفوفات والقدرة على التحكم في وقت إعادة الرسم على أجهزة العرض البصرية.

```java
public class SVGSVGElement : SVGGraphicsElement, IDocumentEvent, ISVGFitToViewBox, ISVGZoomAndPan
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) خريطة NamedNodeMap تحتوي على سمات هذه العقدة (إذا كانت عنصرًا) أو null خلاف ذلك. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) الخاصية للقراءة فقط baseURI لواجهة Node تُعيد عنوان URL الأساسي المطلق للمستند الذي يحتوي على العقدة. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) يُعيد العدد الحالي لعقد العنصر التي هي أبناء لهذا العنصر. 0 إذا لم يكن لهذا العنصر أي عقد أبناء من النوع nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) الخاصية للقراءة فقط childNodes لواجهة Node تُعيد [`NodeList`](../../com.aspose.html.collections/nodelist/) حية لعقد الأطفال للعنصر المحدد حيث يُعطى أول عقدة طفل الفهرس 0. تشمل عقد الأطفال العناصر والنصوص والتعليقات. |
| [getChildren](../../com.aspose.html.dom/element/children/) يُعيد عناصر الطفل للعنصر الحالي. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) يُعيد DOMTokenList حية تحتوي على الرموز المستخرجة من تحليل السمة "class". |
| [getClassName](../../com.aspose.html.dom.svg/svgelement/classname/) يتطابق مع السمة ‘class’ للعنصر المحدد. |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
[getCurrentScale]
[setCurrentScale] On an outermost svg element, this attribute indicates the current scale factor relative to the initial view to take into account user magnification and panning operations, as described under Magnification and panning. DOM attributes currentScale and currentTranslate are equivalent to the 2x3 matrix [a b c d e f] = [currentScale 0 0 currentScale currentTranslate.x currentTranslate.y]. If "magnification" is enabled (i.e., zoomAndPan="magnify"), then the effect is as if an extra transformation were placed at the outermost level on the SVG document fragment (i.e., outside the outermost svg element). When accessed on an ‘svg’ element that is not an outermost svg element, it is undefined what behavior this attribute has. |
| [getCurrentTranslate](../../com.aspose.html.dom.svg/svgsvgelement/currenttranslate/) على عنصر svg الخارجي، عامل الترجمة المقابل الذي يأخذ في الاعتبار "تكبير" المستخدم. عند الوصول إليه على عنصر ‘svg’ ليس هو العنصر الخارجي، يكون سلوك هذه السمة غير معرف. |
| [getFarthestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/farthestviewportelement/) العنصر ‘svg’ السلف الأبعد. يكون Null إذا كان العنصر الحالي هو العنصر svg الخارجي. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) الخاصية للقراءة فقط firstChild لواجهة [`Node`](../../com.aspose.html.dom/node/) تُعيد أول طفل للعقدة في الشجرة، أو null إذا لم يكن للعقدة أي أطفال. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) يُعيد أول عقدة عنصر طفل لهذا العنصر. null إذا لم يكن لهذا العنصر أي عناصر طفل. |
| [getHeight](../../com.aspose.html.dom.svg/svgsvgelement/height/) يتطابق مع السمة ‘height’ على عنصر ‘svg’ المحدد. |
[getId]
[setId] The value of the ‘id’ attribute on the given element, or the empty String if ‘id’ is not present. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) الخاصية للقراءة فقط lastChild لواجهة [`Node`](../../com.aspose.html.dom/node/) تُعيد آخر طفل للعقدة. إذا كان والدها عنصرًا، فإن الطفل يكون عادةً عقدة عنصر أو عقدة نص أو عقدة تعليق. تُعيد null إذا لم توجد عناصر طفل |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) يُعيد آخر عقدة عنصر طفل لهذا العنصر. null إذا لم يكن لهذا العنصر أي عناصر طفل. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) يُعيد الجزء المحلي من الاسم المؤهل لهذه العقدة. بالنسبة للعقد من أي نوع غير ELEMENT_NODE و ATTRIBUTE_NODE والعقد التي تم إنشاؤها باستخدام طريقة من مستوى DOM 1، مثل Document.createElement()، يكون هذا دائمًا null. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) عنوان URI للحزمة لهذه العقدة، أو null إذا لم يُحدد. |
| [getNearestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/nearestviewportelement/) العنصر الذي أنشأ مساحة العرض الحالية. غالبًا ما يكون أقرب عنصر أب ‘svg’. يكون Null إذا كان العنصر الحالي هو العنصر svg الخارجي. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) يُعيد عقدة العنصر الشقيقة التالية لهذا العنصر. null إذا لم يكن لهذا العنصر أي عقد شقيقة عنصر تأتي بعده في شجرة المستند. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) الخاصية للقراءة فقط nextSibling لواجهة [`Node`](../../com.aspose.html.dom/node/) تُرجع العقدة التي تلي المحددة مباشرةً في [`childNodes`](../../com.aspose.html.dom/node/childnodes/) للوالد، أو تُرجع null إذا كانت العقدة المحددة هي آخر طفل في العنصر الأب. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) اسم هذه العقدة، حسب نوعها. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) رمز يُمثّل نوع الكائن الأساسي. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | خاصية nodeValue لواجهة [`Node `](../../com.aspose.html.dom/node/) تُرجع أو تعيّن قيمة العقدة الحالية. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) الخاصية للقراءة فقط ownerDocument لواجهة Node تُرجع كائن المستند الأعلى المستوى للعقدة. |
| [getOwnerSVGElement](../../com.aspose.html.dom.svg/svgelement/ownersvgelement/) أقرب عنصر ‘svg’ أسلاف. Null إذا كان العنصر المعطى هو العنصر svg الخارجي الأكثر. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) الخاصية للقراءة فقط parentElement لواجهة [`Node`](../../com.aspose.html.dom/node/) تُرجع العنصر الأب [`Element`](../../com.aspose.html.dom/element/) لعقدة DOM، أو null إذا لم يكن للعقدة أب، أو إذا كان أبها ليس عنصر DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) الخاصية للقراءة فقط parentNode لواجهة Node تُرجع أب العقدة المحددة في شجرة DOM. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) بادئة الحزمة لهذه العقدة، أو null إذا لم تُحدّد. عندما تُعرّف بأنها null، لا يؤثر تعيينها. |
| [getPreserveAspectRatio](../../com.aspose.html.dom.svg/svgsvgelement/preserveaspectratio/) يتطابق مع السمة ‘preserveAspectRatio’ على العنصر المحدد. |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) تُرجع عقدة العنصر الشقيق السابق لهذا العنصر. null إذا لم يكن لهذا العنصر أي عقد شقيقة من العناصر تسبقها في شجرة المستند. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) الخاصية للقراءة فقط previousSibling لواجهة [`Node`](../../com.aspose.html.dom/node/) تُرجع العقدة التي تسبق المحددة مباشرةً في قائمة [`childNodes`](../../com.aspose.html.dom/node/firstchild/) للوالد، أو null إذا كانت العقدة المحددة هي الأولى في تلك القائمة. |
| [getRequiredExtensions](../../com.aspose.html.dom.svg/svggraphicselement/requiredextensions/) يتطابق مع السمة ‘requiredExtensions’ على العنصر المحدد. |
| [getRequiredFeatures](../../com.aspose.html.dom.svg/svggraphicselement/requiredfeatures/) يتطابق مع السمة ‘requiredFeatures’ على العنصر المحدد. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) تُرجع shadowRoot المخزّن على هذا العنصر أو null إذا كان مغلقًا. |
| [getStyle](../../com.aspose.html.dom.svg/svgelement/style/) يتطابق مع السمة ‘style’ في العنصر المعطى. إذا لم يدعم عميل المستخدم التنسيق باستخدام CSS، يجب أن تكون قيمة هذه السمة دائمًا null. |
| [getSystemLanguage](../../com.aspose.html.dom.svg/svggraphicselement/systemlanguage/) يتطابق مع السمة ‘systemLanguage’ على العنصر المحدد. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) اسم العنصر. |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | هذه السمة تُرجع محتوى النص لهذه العقدة وأبنائها. عندما تُعرّف بأنها null، لا يؤثر تعيينها. عند التعيين، تُزال جميع الأطفال المحتملين لهذه العقدة، وإذا لم تكن السلسلة الجديدة فارغة أو null، تُستبدل بعقدة نصية واحدة تحتوي على السلسلة التي تم تعيينها لهذه السمة. |
| [getTransform](../../com.aspose.html.dom.svg/svggraphicselement/transform/) يتطابق مع السمة ‘transform’ على العنصر المحدد. |
| [getViewBox](../../com.aspose.html.dom.svg/svgsvgelement/viewbox/) يتطابق مع السمة ‘viewBox’ على العنصر المحدد. |
| [getViewportElement](../../com.aspose.html.dom.svg/svgelement/viewportelement/) العنصر الذي أنشأ نافذة العرض الحالية. غالبًا ما يكون أقرب عنصر ‘svg’ أسلاف. Null إذا كان العنصر المعطى هو العنصر svg الخارجي الأكثر. |
| [getWidth](../../com.aspose.html.dom.svg/svgsvgelement/width/) يتطابق مع السمة ‘width’ على عنصر ‘svg’ المحدد. |
| [X](../../com.aspose.html.dom.svg/svgsvgelement/x/) { get; } | يتطابق مع السمة ‘x’ في عنصر ‘svg’ المعطى. |
| [Y](../../com.aspose.html.dom.svg/svgsvgelement/y/) { get; } | يتطابق مع السمة ‘y’ في عنصر ‘svg’ المعطى. |
[getZoomAndPan]
[setZoomAndPan] Corresponds to attribute ‘zoomAndPan’ on the given element. The value must be one of the SVG_ZOOMANDPAN_* constants defined on this interface. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | طريقة addEventListener() لواجهة [`EventTarget `](../../com.aspose.html.dom/eventtarget/) تُعدّ دالة تُستدعى كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [animationsPaused](../../com.aspose.html.dom.svg/svgsvgelement/animationspaused/)() | يرجع true إذا كان جزء مستند SVG هذا في حالة إيقاف مؤقت. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | طريقة appendChild() لواجهة Node تضيف عقدة إلى نهاية قائمة الأطفال لعقدة أصل محددة. إذا كان الطفل المعطى إشارة إلى عقدة موجودة في المستند، فإن appendChild() تنقلها من موقعها الحالي إلى الموقع الجديد (ليس هناك حاجة لإزالة العقدة من عقدة الأصل قبل إلحاقها بعقدة أخرى). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | ينشئ جذرًا ظلًا ويُرفقه بالعنصر الحالي. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا. |
| [createEvent](../../com.aspose.html.dom.svg/svgsvgelement/createevent/)(String) | ينشئ [`Event`](../../com.aspose.html.dom.events/event/) من نوع يدعمه التنفيذ. |
| [createSVGAngle](../../com.aspose.html.dom.svg/svgsvgelement/createsvgangle/)() | ينشئ كائن SVGAngle خارج أي شجرات مستند. يتم تهيئة الكائن إلى القيمة 0 درجة (بدون وحدة). |
| [createSVGLength](../../com.aspose.html.dom.svg/svgsvgelement/createsvglength/)() | ينشئ كائن SVGLength خارج أي شجرات مستند. يتم تهيئة الكائن إلى القيمة 0 وحدة مستخدم. |
| [createSVGMatrix](../../com.aspose.html.dom.svg/svgsvgelement/createsvgmatrix/)() | ينشئ كائن SVGMatrix خارج أي شجرات مستند. يتم تهيئة الكائن إلى مصفوفة الهوية. |
| [createSVGNumber](../../com.aspose.html.dom.svg/svgsvgelement/createsvgnumber/)() | ينشئ كائن SVGNumber خارج أي شجرات مستند. يتم تهيئة الكائن إلى القيمة صفر. |
| [createSVGPoint](../../com.aspose.html.dom.svg/svgsvgelement/createsvgpoint/)() | ينشئ كائن SVGPoint خارج أي شجرات مستند. يتم تهيئة الكائن إلى النقطة (0,0) في نظام إحداثيات المستخدم. |
| [createSVGRect](../../com.aspose.html.dom.svg/svgsvgelement/createsvgrect/)() | ينشئ كائن SVGRect خارج أي شجرات مستند. يتم تهيئة الكائن بحيث يتم تعيين جميع القيم إلى 0 وحدة مستخدم. |
| [createSVGTransform](../../com.aspose.html.dom.svg/svgsvgelement/createsvgtransform/)() | ينشئ كائن SVGTransform خارج أي شجرات مستند. يتم تهيئة الكائن إلى تحويل مصفوفة هوية (SVG_TRANSFORM_MATRIX). |
| [createSVGTransformFromMatrix](../../com.aspose.html.dom.svg/svgsvgelement/createsvgtransformfrommatrix/)(SVGMatrix) | ينشئ كائن SVGTransform خارج أي شجرات مستند. يتم تهيئة الكائن إلى تحويل المصفوفة المعطى (أي SVG_TRANSFORM_MATRIX). يتم نسخ القيم من مصفوفة المعامل، ولا يتم اعتماد معامل المصفوفة كـ SVGTransform::matrix. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | يُرسل حدثًا إلى [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) المحدد، (متزامنًا) مستدعيًا مستمعي الأحداث المتأثرين بالترتيب المناسب. تُطبق قواعد معالجة الأحداث العادية (بما في ذلك مرحلة الالتقاط والفقاعة الاختيارية) أيضًا على الأحداث التي تُرسل يدويًا باستخدام [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ينفّذ مهامًا محددة من قبل التطبيق مرتبطة بتحرير أو إطلاق أو إعادة تعيين الموارد غير المُدارة. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | يسترجع قيمة سمة حسب الاسم. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | يرجع أسماء السمات للعنصر كمصفوفة من السلاسل. إذا لم يكن للعنصر أي سمات، فإنه يُعيد مصفوفة فارغة. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | يسترجع عقدة سمة حسب الاسم. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | يسترجع عقدة Attr حسب الاسم المحلي ومعرّف الحزمة URI. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | يسترجع قيمة سمة حسب الاسم المحلي ومعرّف الحزمة URI. |
| [getBBox](../../com.aspose.html.dom.svg/svggraphicselement/getbbox/)() | يعيد صندوق الإحاطة الضيق في مساحة المستخدم الحالية (أي بعد تطبيق سمة ‘transform’ إن وجدت) على هندسة جميع عناصر الرسومات المتضمنة، مستثنياً التظليل والقص والتمويه وتأثيرات الفلتر). لاحظ أن getBBox يجب أن يعيد صندوق الإحاطة الفعلي في الوقت الذي تم استدعاء الطريقة فيه، حتى في حالة لم يتم بعد عرض العنصر. |
| [getCTM](../../com.aspose.html.dom.svg/svggraphicselement/getctm/)() | يعيد مصفوفة التحويل من وحدات المستخدم الحالية (أي بعد تطبيق سمة ‘transform’ إن وجدت) إلى نظام إحداثيات مساحة العرض للعنصر nearestViewportElement. |
| [getCurrentTime](../../com.aspose.html.dom.svg/svgsvgelement/getcurrenttime/)() | يرجع الوقت الحالي بالثواني بالنسبة إلى وقت البدء لجزء مستند SVG الحالي. إذا تم استدعاء getCurrentTime قبل بدء خط الزمن للمستند (على سبيل المثال، بواسطة سكريبت يعمل في عنصر ‘script’ قبل إرسال حدث SVGLoad الخاص بالمستند)، فسيتم إرجاع 0. |
| [getElementById](../../com.aspose.html.dom.svg/svgsvgelement/getelementbyid/)(String) | يبحث في جزء مستند SVG هذا (أي أن البحث مقيد بمجموعة فرعية من شجرة المستند) عن عنصر Element whose id is given by elementId. إذا تم العثور على عنصر، يتم إرجاع ذلك العنصر. إذا لم يوجد مثل هذا العنصر، يتم إرجاع null. السلوك غير معرف إذا كان هناك أكثر من عنصر يحمل هذا المعرف. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | يرجع كائن [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) يحتوي على جميع العناصر داخل [`element`](../../com.aspose.html.dom/element/) التي لديها جميع الفئات المحددة في الوسيط. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | يرجع كائن [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) يحتوي على جميع [`elements`](../../com.aspose.html.dom/element/) ذات اسم علامة معين، بترتيب المستند. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | يرجع كائن [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) يحتوي على جميع [`elements`](../../com.aspose.html.dom/element/) ذات اسم محلي ومعرّف حزمة URI معينين، بترتيب المستند. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | يُستخدم هذا الأسلوب لاسترجاع كائن ECMAScript. |
| [getScreenCTM](../../com.aspose.html.dom.svg/svggraphicselement/getscreenctm/)() | يعيد مصفوفة التحويل من وحدات المستخدم الحالية (أي بعد تطبيق سمة ‘transform’ إن وجدت) إلى ما يلاحظه الوكيل المستخدم الأب كـ "pixel". بالنسبة لأجهزة العرض، يمثل هذا عادةً بكسل الشاشة الفعلي. بالنسبة للأجهزة أو البيئات الأخرى التي لا تُعرف فيها أحجام البكسل الفعلية، يمكن استخدام خوارزمية مشابهة لتعريف CSS2 للـ "pixel". لاحظ أن القيمة null تُعاد إذا لم يكن هذا العنصر مرتبطًا بشجرة المستند. كان من الأنسب تسمية هذه الطريقة getClientCTM، لكن تم الإبقاء على الاسم getScreenCTM لأسباب تاريخية. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | يرجع true عندما تكون سمة بالاسم المحدد مُحددة على هذا العنصر أو لها قيمة افتراضية، وإلا يرجع false. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | يرجع true عندما تكون سمة بالاسم المحلي ومعرّف الحزمة URI المحددين مُحددة على هذا العنصر أو لها قيمة افتراضية، وإلا يرجع false. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | يرجع ما إذا كانت هذه العقدة (إن كانت عنصرًا) لديها أي سمات |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | طريقة hasChildNodes() لواجهة Node تُعيد قيمة منطقية تشير إلى ما إذا كان الـ[`Node`](../../com.aspose.html.dom/node/) المعطى يحتوي على عقد أطفال أم لا. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | طريقة insertBefore() لواجهة Node تُدرج عقدة قبل عقدة مرجعية كطفل لعقدة أصل محددة. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | طريقة isDefaultNamespace() لواجهة Node تقبل معرّف حزمة URI كمعامل. تُعيد قيمة منطقية تكون true إذا كانت الحزمة هي الحزمة الافتراضية على العقدة المعطاة وfalse إذا لم تكن كذلك. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | طريقة isEqualNode() لواجهة [`Node`](../../com.aspose.html.dom/node/) تختبر ما إذا كانت عقدتان متساويتان. تكون العقدتان متساويتين عندما يكون لهما نفس النوع والخصائص التعريفية (بالنسبة للعناصر، قد تكون المعرف، عدد الأطفال، وما إلى ذلك)، وتطابق سماتهما، وهكذا. مجموعة البيانات المحددة التي يجب أن تتطابق تختلف حسب أنواع العقد. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | طريقة isSameNode() لواجهة Node هي اسم مستعار قديم للمشغل الصارم ===. أي أنها تختبر ما إذا كانت عقدتان هي نفسها (بمعنى آخر، ما إذا كانتا تشير إلى نفس الكائن). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | طريقة lookupNamespaceURI() لواجهة Node تأخذ بادئة كمعامل وتُعيد معرّف الحزمة URI المرتبط بها على العقدة المعطاة إذا تم العثور عليه (وnull إذا لم يُعثر). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | طريقة lookupPrefix() في واجهة Node تُعيد String تحتوي على البادئة لعنوان URI للحزمة المعطى، إذا كان موجودًا، وnull إذا لم يكن كذلك. عندما تكون هناك عدة بادئات ممكنة، تُعيد البادئة الأولى. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | يضع جميع عقد [`Text`](../../com.aspose.html.dom/text/) في العمق الكامل للشجرة الفرعية تحت هذا Node، بما في ذلك عقد السمات، في صيغة "عادية" حيث يفصل الهيكل فقط (مثلًا، [`elements`](../../com.aspose.html.dom/element/)، [`comments`](../../com.aspose.html.dom/comment/)، [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), و[`entity references`](../../com.aspose.html.dom/entityreference/)) عقد [`Text`](../../com.aspose.html.dom/text/)، أي لا توجد عقد Text متجاورة ولا عقد Text فارغة. يمكن استخدام ذلك لضمان أن عرض DOM للمستند هو نفسه كما لو تم حفظه وإعادة تحميله، وهو مفيد عندما تُستخدم عمليات (مثل عمليات البحث XPointer [XPointer]) التي تعتمد على بنية شجرة المستند المحددة. إذا كان معامل "normalize-characters" لكائن [`DOMConfiguration`](../../com.aspose.html/configuration/) المرتبط بـ [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) صحيحًا، فستقوم هذه الطريقة أيضًا بتطبيع أحرف عقد Text بالكامل. |
| [pauseAnimations](../../com.aspose.html.dom.svg/svgsvgelement/pauseanimations/)() | يعلق (أي يوقف مؤقتًا) جميع الرسوم المتحركة التي تعمل حاليًا والمحددة داخل جزء مستند SVG المقابل لهذا العنصر ‘svg’، مما يجعل ساعة الرسوم المتحركة المقابلة لهذا الجزء ثابتة حتى يتم إلغاء الإيقاف. |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | يعيد العنصر الأول Element في المستند الذي يطابق selector. |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | يعيد NodeList يحتوي على جميع العناصر Elements في المستند التي تطابق selector. |
| [remove](../../com.aspose.html.dom/element/remove/)() | يزيل هذه instance. |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | يزيل attribute بالاسم. |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | يزيل attribute node المحدد. |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | يزيل attribute بالاسم المحلي وpackage URI. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | طريقة removeChild() في واجهة Node تزيل child node من DOM وتعيد العقدة التي أزيلت. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | يستبدل عقدة الطفل oldChild بـ newChild في قائمة الأطفال، ويعيد عقدة oldChild. إذا كان newChild كائنًا من نوع [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/)، يتم استبدال oldChild بجميع أطفال [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) الذين يُدرجون بنفس الترتيب. إذا كان newChild موجودًا بالفعل في الشجرة، فسيُزال أولاً. |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | يضيف attribute جديد. إذا كان attribute بهذا الاسم موجودًا بالفعل في العنصر، يتم تغيير قيمته لتصبح قيمة معلمة value. |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | يضيف عقدة attribute جديدة. إذا كان attribute بهذا الاسم (nodeName) موجودًا بالفعل في العنصر، يتم استبداله بالواحدة الجديدة. |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | يضيف attribute جديد. إذا كان attribute بهذا الاسم المحلي وpackage URI موجودًا بالفعل في العنصر، يتم استبداله بالواحدة الجديدة. |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | يضيف attribute جديد. إذا كان attribute بنفس الاسم المحلي وpackage URI موجودًا بالفعل على العنصر، يتم تغيير بادئته لتصبح الجزء البادئ من qualifiedName، وتُغيّر قيمته لتصبح قيمة معلمة value. |
| [setCurrentTime](../../com.aspose.html.dom.svg/svgsvgelement/setcurrenttime/)(float) | يضبط الساعة لهذا جزء مستند SVG، مؤسسًا وقتًا حاليًا جديدًا. إذا تم استدعاء setCurrentTime قبل بدء خط الزمن للمستند (على سبيل المثال، بواسطة سكريبت يعمل في عنصر ‘script’ قبل إرسال حدث SVGLoad الخاص بالمستند)، فإن قيمة الثواني في آخر استدعاء للطريقة تعطي الوقت الذي سيتجه إليه المستند بمجرد بدء خط الزمن للمستند. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | إذا لم يتم توفير force، فإنها "تبدل" qualifiedName، بإزالته إذا كان موجودًا وإضافته إذا لم يكن موجودًا. إذا كان force true، تُضيف qualifiedName. إذا كان force false، تُزيل qualifiedName. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | إذا لم يتم توفير force، فإنها "تبدل" qualifiedName، بإزالته إذا كان موجودًا وإضافته إذا لم يكن موجودًا. إذا كان force true، تُضيف qualifiedName. إذا كان force false، تُزيل qualifiedName. |
| [toString](../../com.aspose.html.dom/node/toString/)() | يعيد سلسلة تمثل هذه المثيلة. |
| [unpauseAnimations](../../com.aspose.html.dom.svg/svgsvgelement/unpauseanimations/)() | يلغي تعليق (أي يزيل الإيقاف المؤقت) الرسوم المتحركة التي تعمل حاليًا والمحددة داخل جزء مستند SVG، مما يجعل ساعة الرسوم المتحركة تستمر من الوقت الذي تم إيقافها فيه. |

### انظر أيضًا

* class [SVGGraphicsElement](../svggraphicselement/)
* interface [ISVGFitToViewBox](../isvgfittoviewbox/)
* interface [IDocumentEvent](../../com.aspose.html.dom.events/idocumentevent/)
* interface [IViewCSS](../../com.aspose.html.dom.css/iviewcss/)
* interface [IDocumentCSS](../../com.aspose.html.dom.css/idocumentcss/)
* interface [ISVGZoomAndPan](../isvgzoomandpan/)
* package [com.aspose.html.dom.svg](../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../)
