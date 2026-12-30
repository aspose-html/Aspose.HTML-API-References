---
title: "فئة HTMLDocument"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "فئة com.aspose.html.HTMLDocument. تمثل مستند HTML. تُضاف جميع كائنات HTML ذات المستوى الأعلى إلى هذا الكائن. تمثل هذه الفئة صفحة HTML كما نراها في المتصفح. تُضاف جميع النماذج والجداول والسكريبتات ... إلى صفحة HTML عبر واجهات هذه الفئة. HTMLDocument هو تنفيذ HTML لأكثر واجهة وثيقة عامة، وكلاهما نقطة جوهرية أو جذرية في DOM - نموذج كائن المستند. هذه المفاهيم تتوافق تماماً مع أساسيات أو معايير تطوير الويب الرسمية. لأغراض تطوير الويب يمكنك عمومًا اعتبار HTMLDocument كاسم مستعار للوثيقة التي يُبنى عليها HTMLDocument."
type: docs

url: /ar/java/com.aspose.html/htmldocument/
---
## HTMLDocument class

يمثل مستند HTML. يتم إضافة جميع كائنات HTML ذات المستوى الأعلى إلى هذا الكائن. تمثل هذه الفئة صفحة HTML كما نراها في المتصفح. يتم إضافة جميع النماذج والجداول والبرمجيات النصية، ... إلى صفحة HTML عبر واجهات هذه الفئة. [HTMLDocument](https://dom.spec.whatwg.org/#ref-for-dom-domimplementation-createhtmldocument) هو تنفيذ HTML لأكثر واجهة عامة [Document](https://dom.spec.whatwg.org/#document) وكلاهما نقطة أساسية أو جذرية لـ [DOM](https://dom.spec.whatwg.org/) - نموذج كائن المستند. هذه المفاهيم تتوافق تمامًا مع أساسيات أو معايير تطوير الويب الرسمية. لأغراض تطوير الويب، يمكنك عمومًا التفكير في HTMLDocument كاسم مستعار لـ Document، الذي يعتمد عليه HTMLDocument.

```java
public class HTMLDocument : Document, IDocumentCSS
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [HTMLDocument](htmldocument/#constructor)() | ينشئ مُنشئ HTMLDocument كائن مستند HTML جديد يكون صفحة ويب محمَّلة في المتصفح وتعمل كنقطة دخول إلى محتوى الصفحة. |
| [HTMLDocument](htmldocument/#constructor_1)(Configuration) | ينشئ مُنشئ HTMLDocument كائن مستند HTML جديد يكون صفحة ويب محمَّلة في المتصفح وتعمل كنقطة دخول إلى محتوى الصفحة. |
| [HTMLDocument](htmldocument/#constructor_2)(RequestMessage) | ينشئ مستند HTML من كائن [`RequestMessage`](../../com.aspose.html.net/requestmessage/). |
| [HTMLDocument](htmldocument/#constructor_10)(String) | يقوم بتحميل مستند HTML من عنوان. |
| [HTMLDocument](htmldocument/#constructor_4)(Url) | يقوم بتحميل مستند HTML من عنوان URL. |
| [HTMLDocument](htmldocument/#constructor_3)(RequestMessage, Configuration) | ينشئ مستند HTML من كائن [RequestMessage](T:com.aspose.html.net.RequestMessage). |
| [HTMLDocument](htmldocument/#constructor_8)(Stream, String) | ينشئ مستند HTML من محتوى [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream) مع base-uri محدد يُستخدم لحل مسار الموارد النسبية. |
| [HTMLDocument](htmldocument/#constructor_6)(Stream, Url) | ينشئ مستند HTML من محتوى [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream) مع base-uri محدد يُستخدم لحل مسار الموارد النسبية. |
| [HTMLDocument](htmldocument/#constructor_11)(String, Configuration) | يقوم بتحميل مستند HTML من عنوان مع إعدادات تكوين البيئة المحددة. |
| [HTMLDocument](htmldocument/#constructor_14)(String, String) | ينشئ مستند HTML من محتوى سلسلة نصية مع base-uri محدد. |
| [HTMLDocument](htmldocument/#constructor_12)(String, Url) | ينشئ مستند HTML من محتوى سلسلة نصية مع base-uri محدد. |
| [HTMLDocument](htmldocument/#constructor_5)(Url, Configuration) | يقوم بتحميل مستند HTML من عنوان URL مع إعدادات تكوين البيئة المحددة. |
| [HTMLDocument](htmldocument/#constructor_9)(Stream, String, Configuration) | ينشئ مستند HTML من محتوى [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream) مع base-uri محدد وإعدادات تكوين البيئة. |
| [HTMLDocument](htmldocument/#constructor_7)(Stream, Url, Configuration) | ينشئ مستند HTML من محتوى [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream) مع base-uri محدد وإعدادات تكوين البيئة. |
| [HTMLDocument](htmldocument/#constructor_15)(String, String, Configuration) | ينشئ مستند HTML من محتوى سلسلة نصية مع base-uri محدد وإعدادات تكوين البيئة. |
| [HTMLDocument](htmldocument/#constructor_13)(String, Url, Configuration) | ينشئ مستند HTML من محتوى سلسلة نصية مع base-uri محدد وإعدادات تكوين البيئة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getAnchors](../../com.aspose.html/htmldocument/anchors/) مجموعة من جميع عناصر الربط (`A`) في المستند التي لها قيمة لخاصية `name`. لأسباب تتعلق بالتوافق مع الإصدارات السابقة، تحتوي مجموعة الروابط المعادة فقط على تلك التي تم إنشاؤها باستخدام خاصية `name`، وليس تلك التي تم إنشاؤها باستخدام خاصية `id`. لاحظ أنه في [[XHTML 1.0](http://www.w3.org/TR/2002/REC-xhtml1-20020801)]، لا تحمل خاصية `name` (انظر القسم 4.10) أي معنى وتوجد فقط لأغراض الوكلاء المستخدمين القديمين: تُستبدل بخاصية `id`. يجب على المستخدمين تفضيل آليات التكرار التي توفرها [[DOM Level 2 Traversal](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113)] بدلاً من ذلك. |
| [getApplets](../../com.aspose.html/htmldocument/applets/) مجموعة من جميع عناصر `OBJECT` التي تشمل التطبيقات الصغيرة (applets) وعناصر `APPLET` (المهملة) في المستند. |
| [getBaseURI](../../com.aspose.html.dom/document/baseuri/) عنوان URI الأساسي المطلق لهذا العقد أو null إذا لم يتمكن التنفيذ من الحصول على URI مطلق. |
[getBody]
[setBody] The element that contains the content for the document. In documents with `BODY` contents, returns the `BODY`element. In frameset documents, this returns the outermost `FRAMESET` element. |
| [getCharacterSet](../../com.aspose.html.dom/document/characterset/) يحصل على ترميز المستند. |
| [getCharset](../../com.aspose.html.dom/document/charset/) يحصل على ترميز المستند. |
| [getChildElementCount](../../com.aspose.html.dom/document/childelementcount/) يُرجع العدد الحالي لعقد العنصر التي هي أبناء هذا العنصر. 0 إذا لم يكن لهذا العنصر أي عقد أبناء من نوع nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) الخاصية للقراءة فقط childNodes لواجهة Node تُعيد [`NodeList`](../../com.aspose.html.collections/nodelist/) حية لعقد الأطفال للعنصر المحدد حيث يُعطى أول عقدة طفل الفهرس 0. تشمل عقد الأطفال العناصر والنصوص والتعليقات. |
| [getChildren](../../com.aspose.html.dom/document/children/) يُرجع العناصر الفرعية. |
| [getContentType](../../com.aspose.html.dom/document/contenttype/) يحصل على نوع محتوى المستند. |
| [getContext](../../com.aspose.html.dom/document/context/) يحصل على سياق التصفح الحالي. |
| [getDefaultView](../../com.aspose.html.dom/document/defaultview/) سمة IDL defaultView لواجهة Document، عند الحصول عليها يجب أن تُعيد كائن WindowProxy لسياق تصفح هذا المستند إذا كان للمستند سياق تصفح مرتبط، أو null خلاف ذلك. |
| [getDoctype](../../com.aspose.html.dom/document/doctype/) إعلان نوع المستند (Document Type Declaration) المرتبط بهذا المستند. |
| [getDocumentElement](../../com.aspose.html.dom/document/documentelement/) هذه سمة تسهيلية تسمح بالوصول المباشر إلى عقدة الطفل التي هي عنصر المستند للمستند. |
| [getDocumentURI](../../com.aspose.html.dom/document/documenturi/) موقع المستند أو null إذا كان غير معرف أو إذا تم إنشاء المستند باستخدام DOMImplementation.createDocument. |
| [getDomain](../../com.aspose.html/htmldocument/domain/) اسم النطاق الخاص بالخادم الذي قدم المستند، أو `null` إذا تعذر تحديد الخادم باسم نطاق. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) الخاصية للقراءة فقط firstChild لواجهة [`Node`](../../com.aspose.html.dom/node/) تُعيد أول طفل للعقدة في الشجرة، أو null إذا لم يكن للعقدة أي أطفال. |
| [getFirstElementChild](../../com.aspose.html.dom/document/firstelementchild/) يُرجع أول عقدة عنصر فرعي لهذا العنصر. null إذا لم يكن لهذا العنصر أي عناصر فرعية. |
| [getForms](../../com.aspose.html/htmldocument/forms/) مجموعة من جميع نماذج المستند. |
| [getImages](../../com.aspose.html/htmldocument/images/) مجموعة من جميع عناصر `IMG` في المستند. يقتصر السلوك على عناصر `IMG` للتوافق مع الإصدارات السابقة. كما هو مقترح في [[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)]، لإدراج الصور قد يستخدم المؤلفون عنصر `OBJECT` أو عنصر `IMG`. لذلك يُنصح بعدم استخدام هذه الخاصية للعثور على الصور في المستند بل استخدام `getElementsByTagName` مع HTML 4.01 أو `getElementsByTagNameNS` مع XHTML 1.0. |
| [getImplementation](../../com.aspose.html.dom/document/implementation/) كائن DOMImplementation الذي يتعامل مع هذا المستند. |
| [getInputEncoding](../../com.aspose.html.dom/document/inputencoding/) يحصل على ترميز المستند. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) الخاصية للقراءة فقط lastChild لواجهة [`Node`](../../com.aspose.html.dom/node/) تُعيد آخر طفل للعقدة. إذا كان والدها عنصرًا، فإن الطفل يكون عادةً عقدة عنصر أو عقدة نص أو عقدة تعليق. تُعيد null إذا لم توجد عناصر طفل |
| [getLastElementChild](../../com.aspose.html.dom/document/lastelementchild/) يُرجع آخر عقدة عنصر فرعي لهذا العنصر. null إذا لم يكن لهذا العنصر أي عناصر فرعية. |
| [getLinks](../../com.aspose.html/htmldocument/links/) مجموعة من جميع عناصر `AREA` وعناصر الربط (`A`) في مستند يحتوي على قيمة لخاصية `href`. |
| [getLocalName](../../com.aspose.html.dom/node/localname/) يُرجع الجزء المحلي من الاسم المؤهل لهذا العقدة. بالنسبة للعقد من أي نوع غير [`ELEMENT_NODE`](../../com.aspose.html.dom/node/element_node/) و[`ATTRIBUTE_NODE`](../../com.aspose.html.dom/node/attribute_node/) والعقد التي تم إنشاؤها باستخدام طريقة من DOM المستوى 1، مثل [`Document.createElement()`](../../com.aspose.html.dom/document/createelement/)، يكون هذا دائمًا null. |
| [getLocation](../../com.aspose.html.dom/document/location/) موقع المستند. |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) خاصية Element.packageURI للقراءة فقط تُرجع URI الحزمة للعنصر، أو null إذا لم يكن العنصر في حزمة. |
| [getNextElementSibling](../../com.aspose.html.dom/document/nextelementsibling/) تُرجع عقدة العنصر الشقيقة التالية لهذا العنصر. null إذا لم يكن لهذا العنصر أي عقد شقيقة عنصرية تأتي بعده في شجرة المستند. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) الخاصية للقراءة فقط nextSibling لواجهة [`Node`](../../com.aspose.html.dom/node/) تُرجع العقدة التي تلي المحددة مباشرةً في [`childNodes`](../../com.aspose.html.dom/node/childnodes/) للوالد، أو تُرجع null إذا كانت العقدة المحددة هي آخر طفل في العنصر الأب. |
| [getNodeName](../../com.aspose.html.dom/document/nodename/) اسم هذه العقدة، حسب نوعها. |
| [getNodeType](../../com.aspose.html.dom/document/nodetype/) رمز يُمثّل نوع الكائن الأساسي. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | خاصية nodeValue لواجهة [`Node `](../../com.aspose.html.dom/node/) تُرجع أو تعيّن قيمة العقدة الحالية. |
| [getOrigin](../../com.aspose.html.dom/document/origin/) يحصل على أصل المستند. |
| [getOwnerDocument](../../com.aspose.html.dom/document/ownerdocument/) يحصل على المستند المالك. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) الخاصية للقراءة فقط parentElement لواجهة [`Node`](../../com.aspose.html.dom/node/) تُرجع العنصر الأب [`Element`](../../com.aspose.html.dom/element/) لعقدة DOM، أو null إذا لم يكن للعقدة أب، أو إذا كان أبها ليس عنصر DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) الخاصية للقراءة فقط parentNode لواجهة Node تُرجع أب العقدة المحددة في شجرة DOM. |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | خاصية prefix للقراءة فقط تُرجع بادئة الحزمة للعنصر المحدد، أو null إذا لم تُحدَّد أي بادئة. |
| [getPreviousElementSibling](../../com.aspose.html.dom/document/previouselementsibling/) تُرجع عقدة العنصر الشقيقة السابقة لهذا العنصر. null إذا لم يكن لهذا العنصر أي عقد شقيقة عنصرية تأتي قبلها في شجرة المستند. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) الخاصية للقراءة فقط previousSibling لواجهة [`Node`](../../com.aspose.html.dom/node/) تُرجع العقدة التي تسبق المحددة مباشرةً في قائمة [`childNodes`](../../com.aspose.html.dom/node/firstchild/) للوالد، أو null إذا كانت العقدة المحددة هي الأولى في تلك القائمة. |
| [getReadyState](../../com.aspose.html.dom/document/readystate/) تُرجع حالة جاهزية المستند. "loading" أثناء تحميل المستند، "interactive" بمجرد انتهاء التحليل لكنه لا يزال يحمل الموارد الفرعية، و"complete" بمجرد أن يتم التحميل. |
| [getReferrer](../../com.aspose.html/htmldocument/referrer/) يُرجع URI [[IETF RFC 2396](http://www.ietf.org/rfc/rfc2396.txt)] للصفحة التي ربطت إلى هذه الصفحة. تكون القيمة سلسلة فارغة إذا انتقل المستخدم إلى الصفحة مباشرة (ليس عبر رابط، ولكن، على سبيل المثال، عبر إشارة مرجعية). |
[getStrictErrorChecking]
[setStrictErrorChecking] An attribute specifying whether error checking is enforced or not. When set to false, the implementation is free to not test every possible error case normally defined on DOM operations, and not raise any DOMException on DOM operations or report errors while using Document.normalizeDocument(). In case of error, the behavior is undefined. This attribute is true by default. |
| [getStyleSheets](../../com.aspose.html.dom/document/stylesheets/) قائمة تحتوي على جميع أوراق الأنماط المرتبطة صراحةً أو المدمجة في مستند. بالنسبة لمستندات HTML، تشمل أوراق الأنماط الخارجية، المضمنة عبر عنصر HTML LINK، وعناصر STYLE المضمنة. |
| [textContent](../../com.aspose.html.dom/node/textcontent/) { get; set; } | خاصية textContent لواجهة [`Node`](../../com.aspose.html.dom/node/) تمثل محتوى النص للعقدة ومستقبلاتها. |
[getTitle]
[setTitle] The title of a document as specified by the `TITLE` element in the head of the document. |
[getXmlStandalone]
[setXmlStandalone] An attribute specifying, as part of the XML declaration, whether this document is standalone. This is false when unspecified. |
[getXmlVersion]
[setXmlVersion] An attribute specifying, as part of the XML declaration, the version number of this document. If there is no declaration and if this document supports the "XML" feature, the value is "1.0". If this document does not support the "XML" feature, the value is always null. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | طريقة addEventListener() لواجهة [`EventTarget `](../../com.aspose.html.dom/eventtarget/) تُعدّ دالة تُستدعى كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | طريقة appendChild() لواجهة Node تضيف عقدة إلى نهاية قائمة الأطفال لعقدة أصل محددة. إذا كان الطفل المعطى إشارة إلى عقدة موجودة في المستند، فإن appendChild() تنقلها من موقعها الحالي إلى الموقع الجديد (ليس هناك حاجة لإزالة العقدة من عقدة الأصل قبل إلحاقها بعقدة أخرى). |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا. |
| [createAttribute](../../com.aspose.html.dom/document/createattribute/)(String) | طريقة Document.createAttribute() تنشئ عقدة سمة جديدة، وتُرجعها. الكائن المُنشأ هو عقدة تُنفّذ واجهة [`Attr`](../../com.aspose.html.dom/attr/). لا يفرض DOM أي قيود على نوع السمات التي يمكن إضافتها إلى عنصر معين بهذه الطريقة. |
| [createAttributeNS](../../com.aspose.html.dom/document/createattributens/)(String, String) | طريقة Document.createAttribute() تنشئ عقدة سمة جديدة، وتُرجعها. الكائن المُنشأ هو عقدة تُنفّذ الواجهة [Attr](T:com.aspose.html.dom.Attr). لا يفرض DOM أي قيود على نوع السمات التي يمكن إضافتها إلى عنصر معين بهذه الطريقة. |
| [createCDATASection](../../com.aspose.html.dom/document/createcdatasection/)(String) | ينشئ عقدة [`CDATASection`](../../com.aspose.html.dom/cdatasection/) تكون قيمتها السلسلة المحددة. |
| [createComment](../../com.aspose.html.dom/document/createcomment/)(String) | ينشئ عقدة [`Comment`](../../com.aspose.html.dom/comment/) بناءً على السلسلة المحددة. |
| [createDocumentFragment](../../com.aspose.html.dom/document/createdocumentfragment/)() | ينشئ [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) فارغًا جديدًا يمكن إضافة عقد DOM إليه لبناء شجرة DOM غير مرئية. |
| [createDocumentType](../../com.aspose.html.dom/document/createdocumenttype/)(String, String, String, String) | تُرجع الطريقة كائن [`DocumentType`](../../com.aspose.html.dom/documenttype/) يمكن إما استخدامه مع DOMImplementation.createDocument عند إنشاء المستند أو إدراجه في المستند عبر طرق مثل Node.insertBefore() أو Node.replaceChild(). |
| [createElement](../../com.aspose.html.dom/document/createelement/)(String) | في مستند HTML، تُنشئ طريقة document.createElement() العنصر HTML المحدد بـ tagName، أو [`HTMLUnknownElement`](../htmlunknownelement/) إذا لم يتم التعرف على tagName. |
| [createElementNS](../../com.aspose.html.dom/document/createelementns/)(String, String) | ينشئ عنصرًا بالاسم المؤهل المحدد وURI الحزمة. |
| [createEntityReference](../../com.aspose.html.dom/document/createentityreference/)(String) | ينشئ كائن EntityReference. بالإضافة إلى ذلك، إذا كان الكيان المشار إليه معروفًا، يتم جعل قائمة الأطفال لعقدة EntityReference مماثلة لتلك الخاصة بعقدة Entity المقابلة. |
| [createEvent](../../com.aspose.html.dom/document/createevent/)(String) | ينشئ [`Event`](../../com.aspose.html.dom.events/event/) من نوع يدعمه التنفيذ. |
| [createExpression](../../com.aspose.html.dom/document/createexpression/)(String, IXPathNSResolver) | ينشئ تعبير XPath محلل مع حزم محلولة. هذا مفيد عندما يتم إعادة استخدام التعبير في تطبيق لأنه يجعل من الممكن تجميع سلسلة String إلى شكل داخلي أكثر كفاءة وإعادة حل جميع بادئات الحزم التي تظهر داخل التعبير مسبقًا. |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/)(Node) | إنشاء NodeIterator جديد على الشجرة الفرعية التي جذورها العقدة المحددة. |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/)(Node, long) | إنشاء NodeIterator جديد على الشجرة الفرعية التي جذورها العقدة المحددة. |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/)(Node, long, INodeFilter) | إنشاء NodeIterator جديد على الشجرة الفرعية التي جذورها العقدة المحددة. |
| [createNSResolver](../../com.aspose.html.dom/document/creatensresolver/)(Node) | يتكيف مع أي عقدة DOM لحل الحزم بحيث يمكن تقييم تعبير XPath بسهولة بالنسبة لسياق العقدة التي ظهرت فيها داخل المستند. يعمل هذا المحول مثل طريقة DOM Level 3 `lookupNamespaceURI` على العقد في حل packageURI من بادئة معينة باستخدام المعلومات الحالية المتاحة في تسلسل العقدة الهرمي في الوقت الذي يتم فيه استدعاء lookupNamespaceURI، كما يقوم بحل البادئة الضمنية xml بشكل صحيح. |
| [createProcessingInstruction](../../com.aspose.html.dom/document/createprocessinginstruction/)(String, String) | ينشئ عقدة ProcessingInstruction بناءً على الاسم والبيانات المحددين في السلاسل Strings. |
| [createTextNode](../../com.aspose.html.dom/document/createtextnode/)(String) | ينشئ عقدة Text بناءً على السلسلة String المحددة. |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/)(Node) | إنشاء TreeWalker جديد على الشجرة الفرعية التي جذورها العقدة المحددة. |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/)(Node, long) | إنشاء TreeWalker جديد على الشجرة الفرعية التي جذورها العقدة المحددة. |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/)(Node, long, INodeFilter) | إنشاء TreeWalker جديد على الشجرة الفرعية التي جذورها العقدة المحددة. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | يُرسل حدثًا إلى [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) المحدد، (متزامنًا) مستدعيًا مستمعي الأحداث المتأثرين بالترتيب المناسب. تُطبق قواعد معالجة الأحداث العادية (بما في ذلك مرحلة الالتقاط والفقاعة الاختيارية) أيضًا على الأحداث التي تُرسل يدويًا باستخدام [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ينفّذ مهامًا محددة من قبل التطبيق مرتبطة بتحرير أو إطلاق أو إعادة تعيين الموارد غير المُدارة. |
| [evaluate](../../com.aspose.html.dom/document/evaluate/)(String, Node, IXPathNSResolver, XPathResultType, object) | يقيم سلسلة تعبير XPath String ويعيد نتيجة من النوع المحدد إذا كان ذلك ممكنًا. |
| [getElementById](../../com.aspose.html.dom/document/getelementbyid/)(String) | طريقة Document getElementById() تُعيد كائن [`Element`](../../com.aspose.html.dom/element/) يمثل العنصر الذي تتطابق خاصية id الخاصة به مع السلسلة String المحددة. نظرًا لأن معرفات العناصر يجب أن تكون فريدة إذا تم تحديدها، فهي طريقة مفيدة للوصول إلى عنصر محدد بسرعة. |
| [getElementsByClassName](../../com.aspose.html.dom/document/getelementsbyclassname/)(String) | طريقة getElementsByClassName في واجهة [`Document`](../../com.aspose.html.dom/document/) تُعيد كائنًا شبيهًا بالمصفوفة يحتوي على جميع العناصر الفرعية التي تحمل جميع أسماء الفئات المعطاة. |
| [getElementsByTagName](../../com.aspose.html.dom/document/getelementsbytagname/)(String) | طريقة getElementsByTagName في واجهة [`Document`](../../com.aspose.html.dom/document/) تُعيد [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) من العناصر التي تحمل اسم الوسم المحدد. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/document/getelementsbytagnamens/)(String, String) | يعيد قائمة بالعناصر التي تحمل اسم الوسم المحدد وتخص الحزمة المحددة. يتم البحث في المستند بالكامل، بما في ذلك العقدة الجذرية. |
| [getOverrideStyle](../../com.aspose.html/htmldocument/getoverridestyle/)(Element, String) | تُستخدم هذه الطريقة لاسترجاع إعلان نمط التجاوز لعنصر محدد وعنصر شبه-عنصري محدد. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | يُستخدم هذا الأسلوب لاسترجاع كائن ECMAScript. |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | طريقة hasChildNodes() لواجهة Node تُعيد قيمة منطقية تشير إلى ما إذا كان الـ[`Node`](../../com.aspose.html.dom/node/) المعطى يحتوي على عقد أطفال أم لا. |
| [importNode](../../com.aspose.html.dom/document/importnode/)(Node, bool) | يستورد عقدة من مستند آخر إلى هذا المستند، دون تعديل أو إزالة العقدة المصدر من المستند الأصلي؛ هذه الطريقة تنشئ نسخة جديدة من العقدة المصدر. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | طريقة insertBefore() لواجهة Node تُدرج عقدة قبل عقدة مرجعية كطفل لعقدة أصل محددة. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | طريقة isDefaultNamespace() لواجهة Node تقبل معرّف حزمة URI كمعامل. تُعيد قيمة منطقية تكون true إذا كانت الحزمة هي الحزمة الافتراضية على العقدة المعطاة وfalse إذا لم تكن كذلك. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | طريقة isEqualNode() لواجهة [`Node`](../../com.aspose.html.dom/node/) تختبر ما إذا كانت عقدتان متساويتان. تكون العقدتان متساويتين عندما يكون لهما نفس النوع والخصائص التعريفية (بالنسبة للعناصر، قد تكون المعرف، عدد الأطفال، وما إلى ذلك)، وتطابق سماتهما، وهكذا. مجموعة البيانات المحددة التي يجب أن تتطابق تختلف حسب أنواع العقد. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | طريقة isSameNode() لواجهة Node هي اسم مستعار قديم للمشغل الصارم ===. أي أنها تختبر ما إذا كانت عقدتان هي نفسها (بمعنى آخر، ما إذا كانتا تشير إلى نفس الكائن). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | طريقة lookupNamespaceURI() لواجهة Node تأخذ بادئة كمعامل وتُعيد معرّف الحزمة URI المرتبط بها على العقدة المعطاة إذا تم العثور عليه (وnull إذا لم يُعثر). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | طريقة lookupPrefix() في واجهة Node تُعيد String تحتوي على البادئة لعنوان URI للحزمة المعطى، إذا كان موجودًا، وnull إذا لم يكن كذلك. عندما تكون هناك عدة بادئات ممكنة، تُعيد البادئة الأولى. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(RequestMessage) | يقوم بتحميل المستند بناءً على كائن الطلب المحدد، مستبدلًا المحتوى السابق. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(String) | يقوم بتحميل المستند من عنوان الموارد الموحد (URL) المحدد إلى النسخة الحالية، مستبدلًا المحتوى السابق. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(Url) | يقوم بتحميل المستند من عنوان الموارد الموحد (URL) المحدد إلى النسخة الحالية، مستبدلًا المحتوى السابق. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(Stream, String) | يقوم بتحميل المستند من المحتوى المحدد باستخدام baseUri لحل الموارد النسبية، مستبدلًا المحتوى السابق. يبدأ تحميل المستند من الموضع الحالي في الدفق. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(Stream, Url) | يقوم بتحميل المستند من المحتوى المحدد باستخدام baseUri لحل الموارد النسبية، مستبدلًا المحتوى السابق. يبدأ تحميل المستند من الموضع الحالي في الدفق. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(String, String) | يقوم بتحميل المستند من المحتوى المحدد باستخدام baseUri لحل الموارد النسبية، مستبدلًا المحتوى السابق. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(String, Url) | يقوم بتحميل المستند من المحتوى المحدد باستخدام baseUri لحل الموارد النسبية، مستبدلًا المحتوى السابق. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | يضع جميع عقد [`Text`](../../com.aspose.html.dom/text/) في العمق الكامل للشجرة الفرعية تحت هذه العقدة، بما في ذلك عقد السمات، في صيغة "عادية" حيث تفصل البنية فقط (مثلًا، [`elements`](../../com.aspose.html.dom/element/)، [`comments`](../../com.aspose.html.dom/comment/)، [`processing instructions`](../../com.aspose.html.dom/processinginstruction/)، [`CDATA sections`](../../com.aspose.html.dom/cdatasection/)، و[`entity references`](../../com.aspose.html.dom/entityreference/)) عقد [`Text`](../../com.aspose.html.dom/text/) ، أي لا توجد عقد نصية متجاورة ولا عقد نصية فارغة. يمكن استخدام ذلك لضمان أن عرض DOM لمستند يطابق ما إذا تم حفظه وإعادة تحميله، وهو مفيد عندما تُستخدم عمليات (مثل عمليات البحث XPointer [XPointer]) التي تعتمد على بنية شجرة مستند معينة. إذا كان معامل "normalize-characters" لكائن [`DOMConfiguration`](../configuration/) المرتبط بـ [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) صحيحًا، فستقوم هذه الطريقة أيضًا بتطبيع أحرف عقد النص بالكامل. |
| [querySelector](../../com.aspose.html.dom/document/queryselector/)(String) | يعيد العنصر الأول Element في المستند الذي يطابق selector. |
| [querySelectorAll](../../com.aspose.html.dom/document/queryselectorall/)(String) | يعيد NodeList يحتوي على جميع العناصر Elements في المستند التي تطابق selector. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | طريقة removeChild() في واجهة Node تزيل child node من DOM وتعيد العقدة التي أزيلت. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [renderTo](../../com.aspose.html/htmldocument/renderto/)(IDevice) | تُستخدم هذه الطريقة لطباعة محتويات المستند الحالي إلى الجهاز المحدد. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | يستبدل عقدة الطفل oldChild بـ newChild في قائمة الأطفال، ويعيد عقدة oldChild. إذا كان newChild كائنًا من نوع [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/)، يتم استبدال oldChild بجميع أطفال [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) الذين يُدرجون بنفس الترتيب. إذا كان newChild موجودًا بالفعل في الشجرة، فسيُزال أولاً. |
| [save](../../com.aspose.html/htmldocument/save/#save)(ResourceHandler) | يحفظ محتوى المستند والموارد باستخدام [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| [save](../../com.aspose.html/htmldocument/save/#save_10)(String) | يحفظ المستند إلى ملف محلي محدد بالمسار. سيتم حفظ جميع الموارد المستخدمة في هذا المستند في مجلد مجاور، يُنشأ اسمه كالتالي: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_5)(Url) | يحفظ المستند إلى ملف محلي محدد بعنوان URL. سيتم حفظ جميع الموارد المستخدمة في هذا المستند في مجلد مجاور، يُنشأ اسمه كالتالي output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_1)(ResourceHandler, HTMLSaveFormat) | يحفظ محتوى المستند والموارد باستخدام [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| [save](../../com.aspose.html/htmldocument/save/#save_2)(ResourceHandler, HTMLSaveOptions) | يحفظ محتوى المستند والموارد باستخدام [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| [save](../../com.aspose.html/htmldocument/save/#save_3)(ResourceHandler, MarkdownSaveOptions) | يحفظ محتوى المستند والموارد باستخدام [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| [save](../../com.aspose.html/htmldocument/save/#save_4)(ResourceHandler, MHTMLSaveOptions) | يحفظ محتوى المستند والموارد باستخدام [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| [save](../../com.aspose.html/htmldocument/save/#save_11)(String, HTMLSaveFormat) | يحفظ المستند إلى ملف محلي محدد بالمسار. سيتم حفظ جميع الموارد المستخدمة في هذا المستند في مجلد مجاور، يُنشأ اسمه كالتالي: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_12)(String, HTMLSaveOptions) | يحفظ المستند إلى ملف محلي محدد بالمسار. سيتم حفظ جميع الموارد المستخدمة في هذا المستند في مجلد مجاور، يُنشأ اسمه كالتالي: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_13)(String, MarkdownSaveOptions) | يحفظ المستند إلى ملف محلي محدد بالمسار. سيتم حفظ جميع الموارد المستخدمة في هذا المستند في مجلد مجاور، يُنشأ اسمه كالتالي: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_14)(String, MHTMLSaveOptions) | يحفظ المستند إلى ملف محلي محدد بالمسار. سيتم حفظ جميع الموارد المستخدمة في هذا المستند في مجلد مجاور، يُنشأ اسمه كالتالي: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_6)(Url, HTMLSaveFormat) | يحفظ المستند إلى ملف محلي محدد بعنوان URL. سيتم حفظ جميع الموارد المستخدمة في هذا المستند في مجلد مجاور، يُنشأ اسمه كالتالي output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_7)(Url, HTMLSaveOptions) | يحفظ المستند إلى ملف محلي محدد بعنوان URL. سيتم حفظ جميع الموارد المستخدمة في هذا المستند في مجلد مجاور، يُنشأ اسمه كالتالي: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_8)(Url, MarkdownSaveOptions) | يحفظ المستند إلى ملف محلي محدد بعنوان URL. سيتم حفظ جميع الموارد المستخدمة في هذا المستند في مجلد مجاور، يُنشأ اسمه كالتالي: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_9)(Url, MHTMLSaveOptions) | يحفظ المستند إلى ملف محلي محدد بعنوان URL. سيتم حفظ جميع الموارد المستخدمة في هذا المستند في مجلد مجاور، يُنشأ اسمه كالتالي: output_file_name + "_files". |
| [toString](../../com.aspose.html.dom/node/toString/)() | يعيد سلسلة تمثل هذه المثيلة. |
| [write](../../com.aspose.html.dom/document/write/)(params String[]) | اكتب سلسلة نصية إلى تدفق المستند المفتوح بواسطة open(). لاحظ أن الدالة قد تنتج مستندًا لا يُدار بالضرورة بواسطة DTD وبالتالي قد ينتج نتيجة غير صالحة في سياق المستند. |
| [writeLn](../../com.aspose.html.dom/document/writeln/)(params String[]) | اكتب سلسلة نصية متبوعة بحرف سطر جديد إلى تدفق المستند المفتوح بواسطة open(). لاحظ أن الدالة قد تنتج مستندًا لا يُدار بالضرورة بواسطة DTD وبالتالي قد ينتج نتيجة غير صالحة في سياق المستند. |

## الأحداث

| الاسم | الوصف |
| --- | --- |
| event [OnAbort](../../com.aspose.html.dom/document/onabort/) | يحصل أو يضبط معالج الحدث لحدث OnAbort. |
| event [OnBlur](../../com.aspose.html.dom/document/onblur/) | يحصل أو يضبط معالج الحدث لحدث OnBlur. |
| event [OnCancel](../../com.aspose.html.dom/document/oncancel/) | يحصل أو يعيّن معالج الحدث لحدث OnCancel. |
| event [OnCanplay](../../com.aspose.html.dom/document/oncanplay/) | يحصل أو يعيّن معالج الحدث لحدث OnCanplay. |
| event [OnCanPlayThrough](../../com.aspose.html.dom/document/oncanplaythrough/) | يحصل أو يعيّن معالج الحدث لحدث OnCanPlayThrough. |
| event [OnChange](../../com.aspose.html.dom/document/onchange/) | يحصل أو يعيّن معالج الحدث لحدث OnChange. |
| event [OnClick](../../com.aspose.html.dom/document/onclick/) | يحصل أو يعيّن معالج الحدث لحدث OnClick. |
| event [OnCueChange](../../com.aspose.html.dom/document/oncuechange/) | يحصل أو يعيّن معالج الحدث لحدث OnCueChange. |
| event [OnDblClick](../../com.aspose.html.dom/document/ondblclick/) | يحصل أو يعيّن معالج الحدث لحدث OnDblClick. |
| event [OnDurationChange](../../com.aspose.html.dom/document/ondurationchange/) | يحصل أو يعيّن معالج الحدث لحدث OnDurationChange. |
| event [OnEmptied](../../com.aspose.html.dom/document/onemptied/) | يحصل أو يعيّن معالج الحدث لحدث OnEmptied. |
| event [OnEnded](../../com.aspose.html.dom/document/onended/) | يحصل أو يعيّن معالج الحدث لحدث OnEnded. |
| event [OnError](../../com.aspose.html.dom/document/onerror/) | يحصل أو يعيّن معالج الحدث لحدث OnError. |
| event [OnFocus](../../com.aspose.html.dom/document/onfocus/) | يحصل أو يعيّن معالج الحدث لحدث OnFocus. |
| event [OnInput](../../com.aspose.html.dom/document/oninput/) | يحصل أو يعيّن معالج الحدث لحدث OnInput. |
| event [OnInvalid](../../com.aspose.html.dom/document/oninvalid/) | يحصل أو يعيّن معالج الحدث لحدث OnInvalid. |
| event [OnKeyDown](../../com.aspose.html.dom/document/onkeydown/) | يحصل أو يعيّن معالج الحدث لحدث OnKeyDown. |
| event [OnKeyPress](../../com.aspose.html.dom/document/onkeypress/) | يحصل أو يعيّن معالج الحدث لحدث OnKeyPress. |
| event [OnKeyUp](../../com.aspose.html.dom/document/onkeyup/) | يحصل أو يعيّن معالج الحدث لحدث OnKeyUp. |
| event [OnLoad](../../com.aspose.html.dom/document/onload/) | يحصل أو يعيّن معالج الحدث لحدث OnLoad. |
| event [OnLoadedData](../../com.aspose.html.dom/document/onloadeddata/) | يحصل أو يعيّن معالج الحدث لحدث OnLoadedData. |
| event [OnLoadedMetadata](../../com.aspose.html.dom/document/onloadedmetadata/) | يحصل أو يعيّن معالج الحدث لحدث OnLoadedMetadata. |
| event [OnLoadStart](../../com.aspose.html.dom/document/onloadstart/) | يحصل أو يعيّن معالج الحدث لحدث OnLoadStart. |
| event [OnMouseDown](../../com.aspose.html.dom/document/onmousedown/) | يحصل أو يعيّن معالج الحدث لحدث OnMouseDown. |
| event [OnMouseEnter](../../com.aspose.html.dom/document/onmouseenter/) | يحصل أو يعيّن معالج الحدث لحدث OnMouseEnter. |
| event [OnMouseLeave](../../com.aspose.html.dom/document/onmouseleave/) | يحصل أو يعيّن معالج الحدث لحدث OnMouseLeave. |
| event [OnMouseMove](../../com.aspose.html.dom/document/onmousemove/) | يحصل أو يعيّن معالج الحدث لحدث OnMouseMove. |
| event [OnMouseOut](../../com.aspose.html.dom/document/onmouseout/) | الحصول أو تعيين معالج الحدث لحدث OnMouseOut. |
| event [OnMouseOver](../../com.aspose.html.dom/document/onmouseover/) | الحصول أو تعيين معالج الحدث لحدث OnMouseOver. |
| event [OnMouseUp](../../com.aspose.html.dom/document/onmouseup/) | الحصول أو تعيين معالج الحدث لحدث OnMouseUp. |
| event [OnMouseWheel](../../com.aspose.html.dom/document/onmousewheel/) | الحصول أو تعيين معالج الحدث لحدث OnMouseWheel. |
| event [OnPause](../../com.aspose.html.dom/document/onpause/) | الحصول أو تعيين معالج الحدث لحدث OnPause. |
| event [OnPlay](../../com.aspose.html.dom/document/onplay/) | الحصول أو تعيين معالج الحدث لحدث OnPlay. |
| event [OnPlaying](../../com.aspose.html.dom/document/onplaying/) | الحصول أو تعيين معالج الحدث لحدث OnPlaying. |
| event [OnProgress](../../com.aspose.html.dom/document/onprogress/) | الحصول أو تعيين معالج الحدث لحدث OnProgress. |
| event [OnRateChange](../../com.aspose.html.dom/document/onratechange/) | الحصول أو تعيين معالج الحدث لحدث OnRateChange. |
| event [OnReadyStateChange](../../com.aspose.html.dom/document/onreadystatechange/) | الحصول أو تعيين معالج الحدث لحدث OnReadyStateChange. |
| event [OnReset](../../com.aspose.html.dom/document/onreset/) | الحصول أو تعيين معالج الحدث لحدث OnReset. |
| event [OnResize](../../com.aspose.html.dom/document/onresize/) | الحصول أو تعيين معالج الحدث لحدث OnResize. |
| event [OnScroll](../../com.aspose.html.dom/document/onscroll/) | الحصول أو تعيين معالج الحدث لحدث OnScroll. |
| event [OnSeeked](../../com.aspose.html.dom/document/onseeked/) | الحصول أو تعيين معالج الحدث لحدث OnSeeked. |
| event [OnSeeking](../../com.aspose.html.dom/document/onseeking/) | الحصول أو تعيين معالج الحدث لحدث OnSeeking. |
| event [OnSelect](../../com.aspose.html.dom/document/onselect/) | الحصول أو تعيين معالج الحدث لحدث OnSelect. |
| event [OnShow](../../com.aspose.html.dom/document/onshow/) | الحصول أو تعيين معالج الحدث لحدث OnShow. |
| event [OnStalled](../../com.aspose.html.dom/document/onstalled/) | الحصول أو تعيين معالج الحدث لحدث OnStalled. |
| event [OnSubmit](../../com.aspose.html.dom/document/onsubmit/) | الحصول أو تعيين معالج الحدث لحدث OnSubmit. |
| event [OnSuspend](../../com.aspose.html.dom/document/onsuspend/) | الحصول أو تعيين معالج الحدث لحدث OnSuspend. |
| event [OnTimeUpdate](../../com.aspose.html.dom/document/ontimeupdate/) | الحصول أو تعيين معالج الحدث لحدث OnTimeUpdate. |
| event [OnToggle](../../com.aspose.html.dom/document/ontoggle/) | الحصول أو تعيين معالج الحدث لحدث OnToggle. |
| event [OnVolumeChange](../../com.aspose.html.dom/document/onvolumechange/) | الحصول أو تعيين معالج الحدث لحدث OnVolumeChange. |
| event [OnWaiting](../../com.aspose.html.dom/document/onwaiting/) | الحصول أو تعيين معالج الحدث لحدث OnWaiting. |

## ملاحظات

يمكن الحصول على مزيد من المعلومات حول HTMLDocument و Document و DOM في موارد تطوير الويب الشائعة:

[General Document interface](https://developer.mozilla.org/en-US/docs/Web/API/Document).[Html specific HTMLDocument interface](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDocument).[What is the HTML DOM](https://www.w3schools.com/js/js_htmldom.asp).

مرجع المعايير:

[DOM Standard](https://dom.spec.whatwg.org/) - defines a platform-neutral model for events, aborting activities, and node trees.[DOM Standard (DOM) # htmldocument](https://html.spec.whatwg.org/multipage/window-object.html#htmldocument).[GitHub](https://github.com/whatwg/dom) - repository hosts the DOM Standard.

## أمثلة

```java
    // إنشاء نسخة من مستند HTML
	using (var document = new HTMLDocument())
      {
        // إنشاء عنصر نمط وتعيين اللون الأخضر لجميع العناصر التي يكون اسم الفئة لها يساوي 'gr'.
        var style = document.CreateElement("style");
        style.TextContent = ".gr { color: green }";

        // العثور على عنصر رأس المستند وإلحاق عنصر النمط به.
        var head = document.GetElementsByTagName("head").First();
        head.AppendChild(style);

        // إنشاء عنصر فقرة باسم الفئة 'gr'.
        var p = (HTMLParagraphElement)document.CreateElement("p");
        p.ClassName = "gr";

        // إنشاء عقدة نصية
        var text = document.CreateTextNode("Hello World!!");

        // إلحاق عقدة النص إلى الفقرة
        p.AppendChild(text);

        // إلحاق الفقرة إلى عنصر جسم المستند
        document.Body.AppendChild(p);

        // حفظ مستند HTML إلى ملف 
        document.Save(Path.Combine(OutputDir, "using-dom.html"));

        // إنشاء نسخة من جهاز إخراج PDF وتصيير المستند في هذا الجهاز
        using (var device = new PdfDevice(Path.Combine(OutputDir, "using-dom.pdf")))
        {
          // تصيير HTML إلى PDF
          document.RenderTo(device);
        }
      }       
```

### انظر أيضًا

* class [Document](../../com.aspose.html.dom/document/)
* interface [IDocumentCSS](../../com.aspose.html.dom.css/idocumentcss/)
* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
