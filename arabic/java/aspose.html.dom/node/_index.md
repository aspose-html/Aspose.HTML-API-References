---
title: "فئة Node"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "فئة com.aspose.html.dom.Node. واجهة Node هي النوع الأساسي للبيانات لكامل نموذج كائن المستند (Document Object Model). تمثل عقدة واحدة في شجرة المستند. بينما جميع الكائنات التي تُطبق واجهة Node تُظهر طرقًا للتعامل مع الأطفال، ليس كل الكائنات التي تُطبق واجهة Node قد يكون لها أطفال. على سبيل المثال، قد لا تحتوي عقد النص (Text) على أطفال، وإضافة أطفال إلى مثل هذه العقد يؤدي إلى رفع استثناء DOMException."
type: docs

url: /ar/java/com.aspose.html.dom/node/
---
## Node class

واجهة Node هي النوع الأساسي للبيانات لكامل نموذج كائن المستند (Document Object Model). تمثل عقدة واحدة في شجرة المستند. بينما جميع الكائنات التي تُطبق واجهة Node تُظهر طرقًا للتعامل مع الأطفال، ليس كل الكائنات التي تُطبق واجهة Node قد يكون لها أطفال. على سبيل المثال، قد لا تحتوي عقد [`Text`](../text/) على أطفال، وإضافة أطفال إلى مثل هذه العقد يؤدي إلى رفع [`DOMException`](../domexception/).

تُدرج السمات [`nodeName`](./nodename/)، [`nodeValue`](./nodevalue/) والسمات كآلية للوصول إلى معلومات العقدة دون التحويل إلى الواجهة المشتقة المحددة. في الحالات التي لا يوجد فيها تعيين واضح لهذه السمات لنوع عقدة معين [`nodeType`](./nodetype/) (مثلاً، nodeValue لعنصر [`Element`](../element/) أو السمات لـ[`Comment`](../comment/))، تُعيد هذه القيمة null. لاحظ أن الواجهات المتخصصة قد تحتوي على آليات إضافية وأكثر ملاءمة للحصول على المعلومات ذات الصلة وتعيينها.

```java
public abstract class Node : EventTarget, IXPathNSResolver
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) الخاصية للقراءة فقط baseURI لواجهة Node تُعيد عنوان URL الأساسي المطلق للمستند الذي يحتوي على العقدة. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) الخاصية للقراءة فقط childNodes لواجهة Node تُعيد [`NodeList`](../../com.aspose.html.collections/nodelist/) حية لعقد الأطفال للعنصر المحدد حيث يُعطى أول عقدة طفل الفهرس 0. تشمل عقد الأطفال العناصر والنصوص والتعليقات. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) الخاصية read-only firstChild لواجهة `Node` تُرجِع الطفل الأول للعقدة في الشجرة، أو null إذا لم يكن للعقدة أي أطفال. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) الخاصية read-only lastChild لواجهة `Node` تُرجِع الطفل الأخير للعقدة. إذا كان أبها عنصرًا، فإن الطفل يكون عادةً عقدة عنصر، أو عقدة نص، أو عقدة تعليق. تُعيد null إذا لم توجد عناصر أطفال. |
| [getLocalName](../../com.aspose.html.dom/node/localname/) يُرجِع الجزء المحلي من الاسم المؤهل لهذه العقدة. بالنسبة للعقد من أي نوع غير [`ELEMENT_NODE`](./element_node/) و[`ATTRIBUTE_NODE`](./attribute_node/) والعقد التي تم إنشاؤها باستخدام طريقة من مستوى DOM 1، مثل [`Document.createElement()`](../document/createelement/)، تكون القيمة دائمًا null. |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) خاصية Element.packageURI للقراءة فقط تُرجع URI الحزمة للعنصر، أو null إذا لم يكن العنصر في حزمة. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) الخاصية read-only nextSibling لواجهة `Node` تُعيد العقدة التي تلي المحددة مباشرةً في [`childNodes`](./childnodes/) للوالد، أو تُعيد null إذا كانت العقدة المحددة هي آخر طفل في العنصر الأب. |
| abstract [getNodeName](../../com.aspose.html.dom/node/nodename/) الخاصية read-only nodeName لواجهة Node تُعيد اسم العقدة الحالية كسلسلة نصية. |
| abstract [getNodeType](../../com.aspose.html.dom/node/nodetype/) رمز يُمثّل نوع الكائن الأساسي. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | خاصية nodeValue لواجهة `Node` تُعيد أو تُعيّن قيمة العقدة الحالية. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) الخاصية للقراءة فقط ownerDocument لواجهة Node تُرجع كائن المستند الأعلى المستوى للعقدة. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) الخاصية read-only parentElement لواجهة `Node` تُعيد العنصر الأب [`Element`](../element/) لعقدة DOM، أو null إذا لم يكن للعقدة أب، أو إذا كان أبها ليس عنصر DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) الخاصية للقراءة فقط parentNode لواجهة Node تُرجع أب العقدة المحددة في شجرة DOM. |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | خاصية prefix للقراءة فقط تُرجع بادئة الحزمة للعنصر المحدد، أو null إذا لم تُحدَّد أي بادئة. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) الخاصية read-only previousSibling لواجهة `Node` تُعيد العقدة التي تسبق المحددة مباشرةً في قائمة [`childNodes`](./firstchild/) للوالد، أو null إذا كانت العقدة المحددة هي الأولى في تلك القائمة. |
| [textContent](../../com.aspose.html.dom/node/textcontent/) { get; set; } | خاصية textContent لواجهة `Node` تمثّل محتوى النص للعقدة وتوابعها. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | طريقة addEventListener() للواجهة [`EventTarget `](../eventtarget/) تُعدّ دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | طريقة appendChild() لواجهة Node تضيف عقدة إلى نهاية قائمة الأطفال لعقدة أصل محددة. إذا كان الطفل المعطى إشارة إلى عقدة موجودة في المستند، فإن appendChild() تنقلها من موقعها الحالي إلى الموقع الجديد (ليس هناك حاجة لإزالة العقدة من عقدة الأصل قبل إلحاقها بعقدة أخرى). |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/#clonenode)() | طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/#clonenode_1)(bool) | طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | يُرسل حدثًا إلى [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) المحدد، (متزامنًا) مستدعيًا مستمعي الأحداث المتأثرين بالترتيب المناسب. تُطبق قواعد معالجة الأحداث العادية (بما في ذلك مرحلة الالتقاط والفقاعة الاختيارية) أيضًا على الأحداث التي تُرسل يدويًا باستخدام [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ينفّذ مهامًا محددة من قبل التطبيق مرتبطة بتحرير أو إطلاق أو إعادة تعيين الموارد غير المُدارة. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | يُستخدم هذا الأسلوب لاسترجاع كائن ECMAScript. |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | طريقة hasChildNodes() لواجهة Node تُعيد قيمة منطقية تُشير إلى ما إذا كانت `Node` المعطاة تحتوي على عقد فرعية أم لا. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | طريقة insertBefore() لواجهة Node تُدرج عقدة قبل عقدة مرجعية كطفل لعقدة أصل محددة. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | طريقة isDefaultNamespace() لواجهة Node تقبل معرّف حزمة URI كمعامل. تُعيد قيمة منطقية تكون true إذا كانت الحزمة هي الحزمة الافتراضية على العقدة المعطاة وfalse إذا لم تكن كذلك. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | طريقة isEqualNode() لواجهة `Node` تختبر ما إذا كانت عقدتان متساويتان. تكون العقدتان متساويتين عندما يكون لهما نفس النوع والخصائص التعريفية (بالنسبة للعناصر، يكون ذلك المعرف ID، عدد الأطفال، وما إلى ذلك)، وتطابق سماتهما، وما إلى ذلك. مجموعة البيانات المحددة التي يجب أن تتطابق تختلف حسب نوع العقد. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | طريقة isSameNode() لواجهة Node هي اسم مستعار قديم للمشغل الصارم ===. أي أنها تختبر ما إذا كانت عقدتان هي نفسها (بمعنى آخر، ما إذا كانتا تشير إلى نفس الكائن). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | طريقة lookupNamespaceURI() لواجهة Node تأخذ بادئة كمعامل وتُعيد معرّف الحزمة URI المرتبط بها على العقدة المعطاة إذا تم العثور عليه (وnull إذا لم يُعثر). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | طريقة lookupPrefix() في واجهة Node تُعيد String تحتوي على البادئة لعنوان URI للحزمة المعطى، إذا كان موجودًا، وnull إذا لم يكن كذلك. عندما تكون هناك عدة بادئات ممكنة، تُعيد البادئة الأولى. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | يضع جميع عقد [`Text`](../text/) على كامل عمق الشجرة الفرعية تحت هذه العقدة، بما في ذلك عقد السمات، في شكل "عادي" حيث يفرق بين عقد [`Text`](../text/) فقط البنية (مثل [`elements`](../element/)، [`comments`](../comment/)، [`processing instructions`](../processinginstruction/)، [`CDATA sections`](../cdatasection/)، و[`entity references`](../entityreference/))، أي لا توجد عقد Text متجاورة ولا عقد Text فارغة. يمكن استخدام ذلك لضمان أن عرض DOM للوثيقة هو نفسه كما لو تم حفظها وإعادة تحميلها، وهو مفيد عندما تُستخدم عمليات (مثل عمليات البحث XPointer [XPointer]) التي تعتمد على بنية شجرة وثيقة معينة. إذا كان معامل "normalize-characters" لكائن [`DOMConfiguration`](../../com.aspose.html/configuration/) المرتبط بـ [`Node.ownerDocument`](./ownerdocument/) صحيحًا، فإن هذه الطريقة ستقوم أيضًا بتطبيع أحرف عقد Text بالكامل. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | طريقة removeChild() في واجهة Node تزيل child node من DOM وتعيد العقدة التي أزيلت. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | يستبدل عقدة الطفل oldChild بـ newChild في قائمة الأطفال، ويعيد عقدة oldChild. إذا كان newChild كائنًا من نوع [`DocumentFragment`](../documentfragment/)، يتم استبدال oldChild بجميع أطفال [`DocumentFragment`](../documentfragment/) الذين يتم إدراجهم بنفس الترتيب. إذا كان newChild موجودًا بالفعل في الشجرة، يتم إزالته أولاً. |
| [toString](../../com.aspose.html.dom/node/toString/)() | يعيد سلسلة تمثل هذه المثيلة. |

## الحقول

| الاسم | الوصف |
| --- | --- |
| const [ATTRIBUTE_NODE](../../com.aspose.html.dom/node/attribute_node/) | سمة [`Attribute`](../attr/) لعنصر [`Element`](../element/). |
| const [CDATA_SECTION_NODE](../../com.aspose.html.dom/node/cdata_section_node/) | ‏[`CDATASection`](../cdatasection/)، مثل &lt;!CDATA[[ … ]]&gt;. |
| const [COMMENT_NODE](../../com.aspose.html.dom/node/comment_node/) | ‏[`Comment`](../comment/)، مثل &lt;!-- … --&gt;. |
| const [DOCUMENT_FRAGMENT_NODE](../../com.aspose.html.dom/node/document_fragment_node/) | ‏[`DocumentFragment`](../documentfragment/) عقدة. |
| const [DOCUMENT_NODE](../../com.aspose.html.dom/node/document_node/) | ‏[`Document`](../document/) عقدة. |
| const [DOCUMENT_TYPE_NODE](../../com.aspose.html.dom/node/document_type_node/) | ‏[`DocumentType`](../documenttype/) عقدة، مثل &lt;!DOCTYPE html&gt;. |
| const [ELEMENT_NODE](../../com.aspose.html.dom/node/element_node/) | ‏[`Element`](../element/) عقدة مثل &lt;p&gt; أو &lt;div&gt;. |
| const [ENTITY_NODE](../../com.aspose.html.dom/node/entity_node/) | ‏[`Entity`](../entity/) عقدة. |
| const [ENTITY_REFERENCE_NODE](../../com.aspose.html.dom/node/entity_reference_node/) | ‏[`EntityReference`](../entityreference/) عقدة. |
| const [NOTATION_NODE](../../com.aspose.html.dom/node/notation_node/) | ‏[`Notation`](../notation/) عقدة |
| const [PROCESSING_INSTRUCTION_NODE](../../com.aspose.html.dom/node/processing_instruction_node/) | ‏[`ProcessingInstruction`](../processinginstruction/) لوثيقة XML، مثل &lt;?xml-stylesheet … ?&gt;. |
| const [TEXT_NODE](../../com.aspose.html.dom/node/text_node/) | النص الفعلي [`Text`](../text/) داخل عنصر [`Element`](../element/) أو سمة [`Attr`](../attr/). |

## ملاحظات

المرجع:

[DOM Standard](https://dom.spec.whatwg.org/) - defines a platform-neutral model for events, aborting activities, and node trees.[DOM Standard (DOM) # interface-node](https://dom.spec.whatwg.org/#interface-node).[GitHub](https://github.com/whatwg/dom) - repository hosts the DOM Standard.

### انظر أيضًا

* class [EventTarget](../eventtarget/)
* interface [IXPathNSResolver](../../com.aspose.html.dom.xpath/ixpathnsresolver/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
