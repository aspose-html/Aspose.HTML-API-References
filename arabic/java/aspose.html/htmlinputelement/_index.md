---
title: "فئة HTMLInputElement"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "فئة com.aspose.html.HTMLInputElement. عنصر تحكم في النموذج. اعتمادًا على البيئة التي تُعرض فيها الصفحة قد تكون خاصية القيمة للنوع file upload للمدخل للقراءة فقط. بالنسبة لنوع المدخل password قد يتم إخفاء القيمة الفعلية لتجنب الاستخدام غير المصرح به. راجع تعريف العنصر INPUT في HTML 4.01. انظر أيضًا مواصفة نموذج كائن المستند DOM Level 2 HTML."
type: docs

url: /ar/java/com.aspose.html/htmlinputelement/
---
## HTMLInputElement class

عنصر تحكم في النموذج. اعتمادًا على البيئة التي يُعرض فيها الصفحة، قد تكون خاصية القيمة للنوع file upload للمدخل للقراءة فقط. بالنسبة للنوع \"password\"، قد يتم إخفاء القيمة الفعلية المسترجعة لمنع الاستخدام غير المصرح به. انظر تعريف عنصر INPUT في [[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)]. انظر أيضًا إلى [Document object Model (DOM) Level 2 HTML Specification](http://www.w3.org/TR/2003/REC-DOM-Level-2-HTML-20030109).

```java
public class HTMLInputElement : HTMLElement
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
[getAccept]
[setAccept] A comma-separated list of content types that a server processing this form will handle correctly. See the accept attribute definition in HTML 4.01. |
[getAccessKey]
[setAccessKey] A single character access key to give access to the form control. See the accesskey attribute definition in HTML 4.01. |
[getAlign]
[setAlign] Aligns this object (vertically or horizontally) with respect to its surrounding text. See the align attribute definition in HTML 4.01. This attribute is deprecated in HTML 4.01. |
[getAlt]
[setAlt] Alternate text for user agents not rendering the normal content of this element. See the alt attribute definition in HTML 4.01. |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) خريطة NamedNodeMap تحتوي على سمات هذه العقدة (إذا كانت عنصرًا) أو null خلاف ذلك. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) الخاصية للقراءة فقط baseURI لواجهة Node تُعيد عنوان URL الأساسي المطلق للمستند الذي يحتوي على العقدة. |
[getChecked]
[setChecked] When the `type` attribute of the element has the value "radio" or "checkbox", this represents the current state of the form control, in an interactive user agent. Changes to this attribute change the state of the form control, but do not change the value of the HTML checked attribute of the INPUT element.During the handling of a click event on an input element with a type attribute that has the value "radio" or "checkbox", some implementations may change the value of this property before the event is being dispatched in the document. If the default action of the event is canceled, the value of the property may be changed back to its original value. This means that the value of this property during the handling of click events is implementation dependent. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) يُعيد العدد الحالي لعقد العنصر التي هي أبناء لهذا العنصر. 0 إذا لم يكن لهذا العنصر أي عقد أبناء من النوع nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) الخاصية للقراءة فقط childNodes لواجهة Node تُعيد [`NodeList`](../../com.aspose.html.collections/nodelist/) حية لعقد الأطفال للعنصر المحدد حيث يُعطى أول عقدة طفل الفهرس 0. تشمل عقد الأطفال العناصر والنصوص والتعليقات. |
| [getChildren](../../com.aspose.html.dom/element/children/) يُعيد عناصر الطفل للعنصر الحالي. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) يُعيد DOMTokenList حية تحتوي على الرموز المستخرجة من تحليل السمة "class". |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
[getDefaultChecked]
[setDefaultChecked] When `type` has the value "radio" or "checkbox", this represents the HTML checked attribute of the element. The value of this attribute does not change if the state of the corresponding form control, in an interactive user agent, changes. See the checked attribute definition in HTML 4.01. |
[getDefaultValue]
[setDefaultValue] When the `type` attribute of the element has the value "text", "file" or "password", this represents the HTML value attribute of the element. The value of this attribute does not change if the contents of the corresponding form control, in an interactive user agent, changes. See the value attribute definition in HTML 4.01. |
[getDir]
[setDir] Specifies the base direction of directionally neutral text and the directionality of tables. See the dir attribute definition in HTML 4.01. |
[getDisabled]
[setDisabled] The control is unavailable in this context. See the disabled attribute definition in HTML 4.01. |
| [getFiles](../../com.aspose.html/htmlinputelement/files/) تسمح سمة IDL للملفات للسكريبتات بالوصول إلى الملفات المختارة للعنصر. عند الاستدعاء، إذا كانت سمة IDL تنطبق، يجب أن تُعيد كائن FileList يمثل الملفات المختارة حاليًا. يجب إرجاع نفس الكائن حتى يتغير قائمة الملفات المختارة. إذا لم تنطبق سمة IDL، يجب إرجاع `null` بدلاً من ذلك. [FILEAPI] |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) الخاصية للقراءة فقط firstChild لواجهة [`Node`](../../com.aspose.html.dom/node/) تُعيد أول طفل للعقدة في الشجرة، أو null إذا لم يكن للعقدة أي أطفال. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) يُعيد أول عقدة عنصر طفل لهذا العنصر. null إذا لم يكن لهذا العنصر أي عناصر طفل. |
[getForm]
[setForm] Returns the `FORM` element containing this control. Returns `null` if this control is not within the context of a form. |
[getId]
[setId] The element's identifier. See the id attribute definition in HTML 4.01. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
[getLang]
[setLang] Language code defined in RFC 1766. See the lang attribute definition in HTML 4.01. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) الخاصية للقراءة فقط lastChild لواجهة [`Node`](../../com.aspose.html.dom/node/) تُعيد آخر طفل للعقدة. إذا كان والدها عنصرًا، فإن الطفل يكون عادةً عقدة عنصر أو عقدة نص أو عقدة تعليق. تُعيد null إذا لم توجد عناصر طفل |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) يُعيد آخر عقدة عنصر طفل لهذا العنصر. null إذا لم يكن لهذا العنصر أي عناصر طفل. |
[getList]
[setList] The list attribute is used to identify an element that lists predefined options suggested to the user. If present, its value must be the ID of a datalist element in the same document. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) يُعيد الجزء المحلي من الاسم المؤهل لهذه العقدة. بالنسبة للعقد من أي نوع غير ELEMENT_NODE و ATTRIBUTE_NODE والعقد التي تم إنشاؤها باستخدام طريقة من مستوى DOM 1، مثل Document.createElement()، يكون هذا دائمًا null. |
[getMaxLength]
[setMaxLength] Maximum number of characters for text fields, when `type`has the value "text" or "password". See the maxlength attribute definition in HTML 4.01. |
[getName]
[setName] Form control or object name when submitted with a form. See the name attribute definition in HTML 4.01. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) عنوان URI للحزمة لهذه العقدة، أو null إذا لم يُحدد. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) يُعيد عقدة العنصر الشقيقة التالية لهذا العنصر. null إذا لم يكن لهذا العنصر أي عقد شقيقة عنصر تأتي بعده في شجرة المستند. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) الخاصية للقراءة فقط nextSibling لواجهة [`Node`](../../com.aspose.html.dom/node/) تُرجع العقدة التي تلي المحددة مباشرةً في [`childNodes`](../../com.aspose.html.dom/node/childnodes/) للوالد، أو تُرجع null إذا كانت العقدة المحددة هي آخر طفل في العنصر الأب. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) اسم هذه العقدة، حسب نوعها. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) رمز يُمثّل نوع الكائن الأساسي. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | خاصية nodeValue لواجهة [`Node `](../../com.aspose.html.dom/node/) تُرجع أو تعيّن قيمة العقدة الحالية. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) الخاصية للقراءة فقط ownerDocument لواجهة Node تُرجع كائن المستند الأعلى المستوى للعقدة. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) الخاصية للقراءة فقط parentElement لواجهة [`Node`](../../com.aspose.html.dom/node/) تُرجع العنصر الأب [`Element`](../../com.aspose.html.dom/element/) لعقدة DOM، أو null إذا لم يكن للعقدة أب، أو إذا كان أبها ليس عنصر DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) الخاصية للقراءة فقط parentNode لواجهة Node تُرجع أب العقدة المحددة في شجرة DOM. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) بادئة الحزمة لهذه العقدة، أو null إذا لم تُحدّد. عندما تُعرّف بأنها null، لا يؤثر تعيينها. |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) تُرجع عقدة العنصر الشقيق السابق لهذا العنصر. null إذا لم يكن لهذا العنصر أي عقد شقيقة من العناصر تسبقها في شجرة المستند. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) الخاصية للقراءة فقط previousSibling لواجهة [`Node`](../../com.aspose.html.dom/node/) تُرجع العقدة التي تسبق المحددة مباشرةً في قائمة [`childNodes`](../../com.aspose.html.dom/node/firstchild/) للوالد، أو null إذا كانت العقدة المحددة هي الأولى في تلك القائمة. |
[getReadOnly]
[setReadOnly] This control is read-only. Relevant only when `type` has the value "text" or "password". See the readonly attribute definition in HTML 4.01. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) تُرجع shadowRoot المخزّن على هذا العنصر أو null إذا كان مغلقًا. |
[getSize]
[setSize] Size information. The precise meaning is specific to each type of field. See the size attribute definition in HTML 4.01. @version DOM Level 2 |
[getSrc]
[setSrc] When the `type` attribute has the value "image", this attribute specifies the location of the image to be used to decorate the graphical submit button. See the src attribute definition in HTML 4.01. |
| [getStyle](../../com.aspose.html/htmlelement/style/) يمثل سمة نمط تسمح للمؤلف بتطبيق معلومات النمط مباشرةً على العنصر المحدد. |
[getTabIndex]
[setTabIndex] Index that represents the element's position in the tabbing order. See the tabindex attribute definition in HTML 4.01. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) اسم العنصر. |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | هذه السمة تُرجع محتوى النص لهذه العقدة وأبنائها. عندما تُعرّف بأنها null، لا يؤثر تعيينها. عند التعيين، تُزال جميع الأطفال المحتملين لهذه العقدة، وإذا لم تكن السلسلة الجديدة فارغة أو null، تُستبدل بعقدة نصية واحدة تحتوي على السلسلة التي تم تعيينها لهذه السمة. |
[getTitle]
[setTitle] The element's advisory title. See the title attribute definition in HTML 4.01. |
[getType]
[setType] The type of control created (all lower case). See the type attribute definition in HTML 4.01. @version DOM Level 2 |
[getUseMap]
[setUseMap] Use client-side image map. See the usemap attribute definition in HTML 4.01. |
[getValue]
[setValue] When the `type` attribute of the element has the value "text", "file" or "password", this represents the current contents of the corresponding form control, in an interactive user agent. Changing this attribute changes the contents of the form control, but does not change the value of the HTML value attribute of the element. When the `type` attribute of the element has the value "button", "hidden", "submit", "reset", "image", "checkbox" or "radio", this represents the HTML value attribute of the element. See the value attribute definition in HTML 4.01. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | طريقة addEventListener() لواجهة [`EventTarget `](../../com.aspose.html.dom/eventtarget/) تُعدّ دالة تُستدعى كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | طريقة appendChild() لواجهة Node تضيف عقدة إلى نهاية قائمة الأطفال لعقدة أصل محددة. إذا كان الطفل المعطى إشارة إلى عقدة موجودة في المستند، فإن appendChild() تنقلها من موقعها الحالي إلى الموقع الجديد (ليس هناك حاجة لإزالة العقدة من عقدة الأصل قبل إلحاقها بعقدة أخرى). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | ينشئ جذرًا ظلًا ويُرفقه بالعنصر الحالي. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | يُرسل حدثًا إلى [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) المحدد، (متزامنًا) مستدعيًا مستمعي الأحداث المتأثرين بالترتيب المناسب. تُطبق قواعد معالجة الأحداث العادية (بما في ذلك مرحلة الالتقاط والفقاعة الاختيارية) أيضًا على الأحداث التي تُرسل يدويًا باستخدام [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ينفّذ مهامًا محددة من قبل التطبيق مرتبطة بتحرير أو إطلاق أو إعادة تعيين الموارد غير المُدارة. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | يسترجع قيمة سمة حسب الاسم. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | يرجع أسماء السمات للعنصر كمصفوفة من السلاسل. إذا لم يكن للعنصر أي سمات، فإنه يُعيد مصفوفة فارغة. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | يسترجع عقدة سمة حسب الاسم. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | يسترجع عقدة Attr حسب الاسم المحلي ومعرّف الحزمة URI. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | يسترجع قيمة سمة حسب الاسم المحلي ومعرّف الحزمة URI. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | يرجع كائن [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) يحتوي على جميع العناصر داخل [`element`](../../com.aspose.html.dom/element/) التي لديها جميع الفئات المحددة في الوسيط. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | يرجع كائن [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) يحتوي على جميع [`elements`](../../com.aspose.html.dom/element/) ذات اسم علامة معين، بترتيب المستند. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | يرجع كائن [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) يحتوي على جميع [`elements`](../../com.aspose.html.dom/element/) ذات اسم محلي ومعرّف حزمة URI معينين، بترتيب المستند. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | يُستخدم هذا الأسلوب لاسترجاع كائن ECMAScript. |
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
| [normalize](../../com.aspose.html.dom/node/normalize/)() | يضع جميع عقد [`Text`](../../com.aspose.html.dom/text/) في العمق الكامل للشجرة الفرعية تحت هذه العقدة، بما في ذلك عقد السمات، في صيغة "عادية" حيث تفصل البنية فقط (مثلًا، [`elements`](../../com.aspose.html.dom/element/)، [`comments`](../../com.aspose.html.dom/comment/)، [`processing instructions`](../../com.aspose.html.dom/processinginstruction/)، [`CDATA sections`](../../com.aspose.html.dom/cdatasection/)، و[`entity references`](../../com.aspose.html.dom/entityreference/)) عقد [`Text`](../../com.aspose.html.dom/text/) ، أي لا توجد عقد نصية متجاورة ولا عقد نصية فارغة. يمكن استخدام ذلك لضمان أن عرض DOM لمستند يطابق ما إذا تم حفظه وإعادة تحميله، وهو مفيد عندما تُستخدم عمليات (مثل عمليات البحث XPointer [XPointer]) التي تعتمد على بنية شجرة مستند معينة. إذا كان معامل "normalize-characters" لكائن [`DOMConfiguration`](../configuration/) المرتبط بـ [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) صحيحًا، فستقوم هذه الطريقة أيضًا بتطبيع أحرف عقد النص بالكامل. |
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
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | إذا لم يتم توفير force، فإنها "تبدل" qualifiedName، بإزالته إذا كان موجودًا وإضافته إذا لم يكن موجودًا. إذا كان force true، تُضيف qualifiedName. إذا كان force false، تُزيل qualifiedName. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | إذا لم يتم توفير force، فإنها "تبدل" qualifiedName، بإزالته إذا كان موجودًا وإضافته إذا لم يكن موجودًا. إذا كان force true، تُضيف qualifiedName. إذا كان force false، تُزيل qualifiedName. |
| [toString](../../com.aspose.html.dom/node/toString/)() | يعيد سلسلة تمثل هذه المثيلة. |

## الأحداث

| الاسم | الوصف |
| --- | --- |
| event [OnAbort](../../com.aspose.html/htmlelement/onabort/) | يحصل أو يضبط معالج الحدث لحدث OnAbort. |
| event [OnBlur](../../com.aspose.html/htmlelement/onblur/) | يحصل أو يضبط معالج الحدث لحدث OnBlur. |
| event [OnCancel](../../com.aspose.html/htmlelement/oncancel/) | يحصل أو يعيّن معالج الحدث لحدث OnCancel. |
| event [OnCanplay](../../com.aspose.html/htmlelement/oncanplay/) | يحصل أو يعيّن معالج الحدث لحدث OnCanplay. |
| event [OnCanPlayThrough](../../com.aspose.html/htmlelement/oncanplaythrough/) | يحصل أو يعيّن معالج الحدث لحدث OnCanPlayThrough. |
| event [OnChange](../../com.aspose.html/htmlelement/onchange/) | يحصل أو يعيّن معالج الحدث لحدث OnChange. |
| event [OnClick](../../com.aspose.html/htmlelement/onclick/) | يحصل أو يعيّن معالج الحدث لحدث OnClick. |
| event [OnCueChange](../../com.aspose.html/htmlelement/oncuechange/) | يحصل أو يعيّن معالج الحدث لحدث OnCueChange. |
| event [OnDblClick](../../com.aspose.html/htmlelement/ondblclick/) | يحصل أو يعيّن معالج الحدث لحدث OnDblClick. |
| event [OnDurationChange](../../com.aspose.html/htmlelement/ondurationchange/) | يحصل أو يعيّن معالج الحدث لحدث OnDurationChange. |
| event [OnEmptied](../../com.aspose.html/htmlelement/onemptied/) | يحصل أو يعيّن معالج الحدث لحدث OnEmptied. |
| event [OnEnded](../../com.aspose.html/htmlelement/onended/) | يحصل أو يعيّن معالج الحدث لحدث OnEnded. |
| event [OnError](../../com.aspose.html/htmlelement/onerror/) | يحصل أو يعيّن معالج الحدث لحدث OnError. |
| event [OnFocus](../../com.aspose.html/htmlelement/onfocus/) | يحصل أو يعيّن معالج الحدث لحدث OnFocus. |
| event [OnInput](../../com.aspose.html/htmlelement/oninput/) | يحصل أو يعيّن معالج الحدث لحدث OnInput. |
| event [OnInvalid](../../com.aspose.html/htmlelement/oninvalid/) | يحصل أو يعيّن معالج الحدث لحدث OnInvalid. |
| event [OnKeyDown](../../com.aspose.html/htmlelement/onkeydown/) | يحصل أو يعيّن معالج الحدث لحدث OnKeyDown. |
| event [OnKeyPress](../../com.aspose.html/htmlelement/onkeypress/) | يحصل أو يعيّن معالج الحدث لحدث OnKeyPress. |
| event [OnKeyUp](../../com.aspose.html/htmlelement/onkeyup/) | يحصل أو يعيّن معالج الحدث لحدث OnKeyUp. |
| event [OnLoad](../../com.aspose.html/htmlelement/onload/) | يحصل أو يعيّن معالج الحدث لحدث OnLoad. |
| event [OnLoadedData](../../com.aspose.html/htmlelement/onloadeddata/) | يحصل أو يعيّن معالج الحدث لحدث OnLoadedData. |
| event [OnLoadedMetadata](../../com.aspose.html/htmlelement/onloadedmetadata/) | يحصل أو يعيّن معالج الحدث لحدث OnLoadedMetadata. |
| event [OnLoadStart](../../com.aspose.html/htmlelement/onloadstart/) | يحصل أو يعيّن معالج الحدث لحدث OnLoadStart. |
| event [OnMouseDown](../../com.aspose.html/htmlelement/onmousedown/) | يحصل أو يعيّن معالج الحدث لحدث OnMouseDown. |
| event [OnMouseEnter](../../com.aspose.html/htmlelement/onmouseenter/) | يحصل أو يعيّن معالج الحدث لحدث OnMouseEnter. |
| event [OnMouseLeave](../../com.aspose.html/htmlelement/onmouseleave/) | يحصل أو يعيّن معالج الحدث لحدث OnMouseLeave. |
| event [OnMouseMove](../../com.aspose.html/htmlelement/onmousemove/) | يحصل أو يعيّن معالج الحدث لحدث OnMouseMove. |
| event [OnMouseOut](../../com.aspose.html/htmlelement/onmouseout/) | الحصول أو تعيين معالج الحدث لحدث OnMouseOut. |
| event [OnMouseOver](../../com.aspose.html/htmlelement/onmouseover/) | الحصول أو تعيين معالج الحدث لحدث OnMouseOver. |
| event [OnMouseUp](../../com.aspose.html/htmlelement/onmouseup/) | الحصول أو تعيين معالج الحدث لحدث OnMouseUp. |
| event [OnMouseWheel](../../com.aspose.html/htmlelement/onmousewheel/) | الحصول أو تعيين معالج الحدث لحدث OnMouseWheel. |
| event [OnPause](../../com.aspose.html/htmlelement/onpause/) | الحصول أو تعيين معالج الحدث لحدث OnPause. |
| event [OnPlay](../../com.aspose.html/htmlelement/onplay/) | الحصول أو تعيين معالج الحدث لحدث OnPlay. |
| event [OnPlaying](../../com.aspose.html/htmlelement/onplaying/) | الحصول أو تعيين معالج الحدث لحدث OnPlaying. |
| event [OnProgress](../../com.aspose.html/htmlelement/onprogress/) | الحصول أو تعيين معالج الحدث لحدث OnProgress. |
| event [OnRateChange](../../com.aspose.html/htmlelement/onratechange/) | الحصول أو تعيين معالج الحدث لحدث OnRateChange. |
| event [OnReset](../../com.aspose.html/htmlelement/onreset/) | الحصول أو تعيين معالج الحدث لحدث OnReset. |
| event [OnResize](../../com.aspose.html/htmlelement/onresize/) | الحصول أو تعيين معالج الحدث لحدث OnResize. |
| event [OnScroll](../../com.aspose.html/htmlelement/onscroll/) | الحصول أو تعيين معالج الحدث لحدث OnScroll. |
| event [OnSeeked](../../com.aspose.html/htmlelement/onseeked/) | الحصول أو تعيين معالج الحدث لحدث OnSeeked. |
| event [OnSeeking](../../com.aspose.html/htmlelement/onseeking/) | الحصول أو تعيين معالج الحدث لحدث OnSeeking. |
| event [OnSelect](../../com.aspose.html/htmlelement/onselect/) | الحصول أو تعيين معالج الحدث لحدث OnSelect. |
| event [OnShow](../../com.aspose.html/htmlelement/onshow/) | الحصول أو تعيين معالج الحدث لحدث OnShow. |
| event [OnStalled](../../com.aspose.html/htmlelement/onstalled/) | الحصول أو تعيين معالج الحدث لحدث OnStalled. |
| event [OnSubmit](../../com.aspose.html/htmlelement/onsubmit/) | الحصول أو تعيين معالج الحدث لحدث OnSubmit. |
| event [OnSuspend](../../com.aspose.html/htmlelement/onsuspend/) | الحصول أو تعيين معالج الحدث لحدث OnSuspend. |
| event [OnTimeUpdate](../../com.aspose.html/htmlelement/ontimeupdate/) | الحصول أو تعيين معالج الحدث لحدث OnTimeUpdate. |
| event [OnToggle](../../com.aspose.html/htmlelement/ontoggle/) | الحصول أو تعيين معالج الحدث لحدث OnToggle. |
| event [OnVolumeChange](../../com.aspose.html/htmlelement/onvolumechange/) | الحصول أو تعيين معالج الحدث لحدث OnVolumeChange. |
| event [OnWaiting](../../com.aspose.html/htmlelement/onwaiting/) | الحصول أو تعيين معالج الحدث لحدث OnWaiting. |

## أمثلة

```java
import System;
import System.IO;
import Aspose.Html;
import com.aspose.html.forms;
...
import (var document = new HTMLDocument(inputHtmlPath))
{
	HTMLFormElement formElement = (HTMLFormElement) document.CreateElement("form");
	// عنصر التسمية - الاسم الأول
	// <label for=\"fname\">الاسم الأول:</label><br>
	HTMLLabelElement labelFirstName = (HTMLLabelElement)document.CreateElement("label");
	labelFirstName.For = "fname";
	labelFirstName.InnerHTML = "First name:";
	formElement.AppendChild(labelFirstName);
	formElement.AppendChild(document.CreateElement("br"));

	// عنصر الإدخال للاسم الأول
	// <input type=\"text\" id=\"fname\" name=\"fname\"><br>
	HTMLInputElement inputFirstName = (HTMLInputElement)document.CreateElement("input");
	inputFirstName.Type = InputElementType.Text.ToString(); // "text";
	inputFirstName.Id = "fname";
	inputFirstName.Name = "fname";
	formElement.AppendChild(inputFirstName);
	formElement.AppendChild(document.CreateElement("br"));

	// عنصر التسمية - اسم العائلة
	// <label for=\"lname\">اسم العائلة:</label><br>
	HTMLLabelElement labelLastName = (HTMLLabelElement)document.CreateElement("label");
	labelLastName.For = "lname";
	labelLastName.InnerHTML = "Last name:";
	formElement.AppendChild(labelLastName);
	formElement.AppendChild(document.CreateElement("br"));

	// عنصر الإدخال لاسم العائلة
	// <input type="text" id="lname" name="lname"><br><br>
	HTMLInputElement inputLastName = (HTMLInputElement)document.CreateElement("input");
	inputLastName.Type = InputElementType.Text.ToString(); // "text";
	inputLastName.Id = "lname";
	inputLastName.Name = "lname";
	formElement.AppendChild(inputLastName);
	formElement.AppendChild(document.CreateElement("br"));
	formElement.AppendChild(document.CreateElement("br"));

	// عنصر الإدخال - إرسال
	HTMLInputElement inputSubmit = (HTMLInputElement)document.CreateElement("input");
	inputSubmit.Type = InputElementType.Submit.ToString(); // "submit";
	inputSubmit.Value = "Submit";
	formElement.AppendChild(inputSubmit);
         
	document.Body.AppendChild(formElement);
         
	var outputFilePath = Path.Combine(outputHtmlPath, "result.html");
	document.Save(outputFilePath);
}
```

*inputHtmlPath - user input html file path.

*outputHtmlPath - user output folder path.

### انظر أيضًا

* class [HTMLElement](../htmlelement/)
* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
