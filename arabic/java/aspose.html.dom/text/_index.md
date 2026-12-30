---
title: "فئة Text"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "فئة com.aspose.html.dom.Text. واجهة Text ترث من CharacterData وتمثل المحتوى النصي المسمى بيانات الأحرف في XML لعنصر أو صفة"
type: docs

url: /ar/java/com.aspose.html.dom/text/
---
## Text class

واجهة Text ترث من CharacterData وتمثل المحتوى النصي (المعروف ببيانات الأحرف في XML) لعنصر Element أو سمة Attr.

```java
public class Text : CharacterData
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) الخاصية للقراءة فقط baseURI لواجهة Node تُعيد عنوان URL الأساسي المطلق للمستند الذي يحتوي على العقدة. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) الخاصية للقراءة فقط childNodes لواجهة Node تُعيد [`NodeList`](../../com.aspose.html.collections/nodelist/) حية لعقد الأطفال للعنصر المحدد حيث يُعطى أول عقدة طفل الفهرس 0. تشمل عقد الأطفال العناصر والنصوص والتعليقات. |
| [data](../../com.aspose.html.dom/characterdata/data/) { get; set; } | بيانات الأحرف للعقدة التي تنفذ هذه الواجهة. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) الخاصية read-only firstChild للواجهة [`Node`](../node/) تُعيد أول طفل للعقدة في الشجرة، أو null إذا لم يكن للعقدة أي أطفال. |
| [getIsElementContentWhitespace](../../com.aspose.html.dom/text/iselementcontentwhitespace/) تُرجع ما إذا كانت عقدة النص هذه تحتوي على مسافات محتوى العنصر، وغالبًا ما تُسمى بشكل مسيء "مسافات قابلة للتجاهل". |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) الخاصية read-only lastChild للواجهة [`Node`](../node/) تُعيد آخر طفل للعقدة. إذا كان والدها عنصرًا، فإن الطفل يكون عادةً عقدة عنصر، أو عقدة نص، أو عقدة تعليق. تُعيد null إذا لم توجد عناصر طفل. |
| [getLength](../../com.aspose.html.dom/characterdata/length/) عدد الوحدات ذات 16 بت المتاحة عبر البيانات وطريقة subStringData أدناه. قد تكون القيمة صفرًا، أي قد تكون عقد CharacterData فارغة. |
| [getLocalName](../../com.aspose.html.dom/node/localname/) يُرجع الجزء المحلي من الاسم المؤهل لهذه العقدة. بالنسبة للعقد من أي نوع غير [`ELEMENT_NODE`](../node/element_node/) و[`ATTRIBUTE_NODE`](../node/attribute_node/) والعقد التي تم إنشاؤها باستخدام طريقة DOM المستوى 1، مثل [`Document.createElement()`](../document/createelement/)، تكون القيمة دائمًا null. |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) خاصية Element.packageURI للقراءة فقط تُرجع URI الحزمة للعنصر، أو null إذا لم يكن العنصر في حزمة. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) الخاصية read-only nextSibling للواجهة [`Node`](../node/) تُعيد العقدة التي تلي مباشرةً المحددة في [`childNodes`](../node/childnodes/) للوالد، أو تُعيد null إذا كانت العقدة المحددة هي آخر طفل في العنصر الأب. |
| [getNodeName](../../com.aspose.html.dom/text/nodename/) اسم هذه العقدة، حسب نوعها. |
| [getNodeType](../../com.aspose.html.dom/text/nodetype/) رمز يمثل نوع الكائن الأساسي. |
| [nodeValue](../../com.aspose.html.dom/text/nodevalue/) { get; set; } | قيمة هذه العقدة، حسب نوعها. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) الخاصية للقراءة فقط ownerDocument لواجهة Node تُرجع كائن المستند الأعلى المستوى للعقدة. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) الخاصية read-only parentElement للواجهة [`Node`](../node/) تُعيد العنصر الأب [`Element`](../element/) لعقدة DOM، أو null إذا لم يكن للعقدة أب، أو إذا لم يكن أبها عنصر DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) الخاصية للقراءة فقط parentNode لواجهة Node تُرجع أب العقدة المحددة في شجرة DOM. |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | خاصية prefix للقراءة فقط تُرجع بادئة الحزمة للعنصر المحدد، أو null إذا لم تُحدَّد أي بادئة. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) الخاصية read-only previousSibling للواجهة [`Node`](../node/) تُعيد العقدة التي تسبق مباشرةً المحددة في قائمة [`childNodes`](../node/firstchild/) للوالد، أو null إذا كانت العقدة المحددة هي الأولى في تلك القائمة. |
| [textContent](../../com.aspose.html.dom/text/textcontent/) { get; set; } | هذه السمة تُرجع محتوى النص لهذه العقدة وأبنائها. عندما تُعرّف بأنها null، لا يؤثر تعيينها. عند التعيين، تُزال جميع الأطفال المحتملين لهذه العقدة، وإذا لم تكن السلسلة الجديدة فارغة أو null، تُستبدل بعقدة نصية واحدة تحتوي على السلسلة التي تم تعيينها لهذه السمة. |
| [getWholeText](../../com.aspose.html.dom/text/wholetext/) تُرجع كل النصوص لعقد Text المتجاورة منطقيًا لهذه العقدة، مدمجة بترتيب المستند. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | طريقة addEventListener() للواجهة [`EventTarget `](../eventtarget/) تُعدّ دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | طريقة addEventListener() لواجهة [EventTarget ](T:com.aspose.html.dom.EventTarget) تقوم بإعداد دالة سيتم استدعاؤها كلما تم توصيل الحدث المحدد إلى الهدف. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | طريقة appendChild() لواجهة Node تضيف عقدة إلى نهاية قائمة الأطفال لعقدة أصل محددة. إذا كان الطفل المعطى إشارة إلى عقدة موجودة في المستند، فإن appendChild() تنقلها من موقعها الحالي إلى الموقع الجديد (ليس هناك حاجة لإزالة العقدة من عقدة الأصل قبل إلحاقها بعقدة أخرى). |
| [appendData](../../com.aspose.html.dom/characterdata/appenddata/)(String) | أضف السلسلة إلى نهاية بيانات الأحرف للعقدة. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا. |
| [deleteData](../../com.aspose.html.dom/characterdata/deletedata/)(int, int) | أزل نطاقًا من الوحدات ذات 16 بت من العقدة. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | يُرسل حدثًا إلى [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) المحدد، (متزامنًا) مستدعيًا مستمعي الأحداث المتأثرين بالترتيب المناسب. تُطبق قواعد معالجة الأحداث العادية (بما في ذلك مرحلة الالتقاط والفقاعة الاختيارية) أيضًا على الأحداث التي تُرسل يدويًا باستخدام [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ينفّذ مهامًا محددة من قبل التطبيق مرتبطة بتحرير أو إطلاق أو إعادة تعيين الموارد غير المُدارة. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | يُستخدم هذا الأسلوب لاسترجاع كائن ECMAScript. |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | طريقة hasChildNodes() للواجهة Node تُعيد قيمة منطقية تُشير إلى ما إذا كانت الـ[`Node`](../node/) المعطاة تحتوي على عقد فرعية أم لا. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | طريقة insertBefore() لواجهة Node تُدرج عقدة قبل عقدة مرجعية كطفل لعقدة أصل محددة. |
| [insertData](../../com.aspose.html.dom/characterdata/insertdata/)(int, String) | أدرج سلسلة في الإزاحة المحددة بوحدة 16 بت. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | طريقة isDefaultNamespace() لواجهة Node تقبل معرّف حزمة URI كمعامل. تُعيد قيمة منطقية تكون true إذا كانت الحزمة هي الحزمة الافتراضية على العقدة المعطاة وfalse إذا لم تكن كذلك. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | طريقة isEqualNode() للواجهة [`Node`](../node/) تختبر ما إذا كانت عقدتين متساويتين. تكون العقدتان متساويتين عندما يكون لهما نفس النوع، والخصائص التعريفية (بالنسبة للعناصر، يكون ذلك هو المعرف ID، عدد الأطفال، وما إلى ذلك)، وتطابق سماتهما، وهكذا. مجموعة البيانات المحددة التي يجب أن تتطابق تختلف حسب نوعي العقد. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | طريقة isSameNode() لواجهة Node هي اسم مستعار قديم للمشغل الصارم ===. أي أنها تختبر ما إذا كانت عقدتان هي نفسها (بمعنى آخر، ما إذا كانتا تشير إلى نفس الكائن). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | طريقة lookupNamespaceURI() لواجهة Node تأخذ بادئة كمعامل وتُعيد معرّف الحزمة URI المرتبط بها على العقدة المعطاة إذا تم العثور عليه (وnull إذا لم يُعثر). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | طريقة lookupPrefix() في واجهة Node تُعيد String تحتوي على البادئة لعنوان URI للحزمة المعطى، إذا كان موجودًا، وnull إذا لم يكن كذلك. عندما تكون هناك عدة بادئات ممكنة، تُعيد البادئة الأولى. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | يضع جميع عقد `Text` في العمق الكامل للشجرة الفرعية تحت هذا العقد، بما في ذلك عقد الصفات، في صيغة "عادية" حيث يفصل الهيكل فقط (مثلًا [`elements`](../element/)، [`comments`](../comment/)، [`processing instructions`](../processinginstruction/)، [`CDATA sections`](../cdatasection/)، و[`entity references`](../entityreference/)) بين عقد `Text`، أي لا توجد عقد نصية متجاورة ولا عقد نصية فارغة. يمكن استخدام ذلك لضمان أن عرض DOM للوثيقة هو نفسه كما لو تم حفظها وإعادة تحميلها، وهو مفيد عندما تُستخدم عمليات (مثل عمليات البحث XPointer [XPointer]) التي تعتمد على بنية شجرة وثيقة معينة. إذا كان معامل "normalize-characters" لكائن [`DOMConfiguration`](../../com.aspose.html/configuration/) المرتبط بـ [`Node.ownerDocument`](../node/ownerdocument/) صحيحًا، فستقوم هذه الطريقة أيضًا بتطبيع أحرف عقد النص بالكامل. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | طريقة removeChild() في واجهة Node تزيل child node من DOM وتعيد العقدة التي أزيلت. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | تسمح هذه الطريقة بإزالة event listeners من event target. إذا تم إزالة event listener من event target أثناء معالجة حدث، فلن يتم تفعيله بواسطة الإجراءات الحالية. لا يمكن استدعاء Event Listeners بعد إزالتها. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | يستبدل عقدة الطفل oldChild بـ newChild في قائمة الأطفال، ويعيد عقدة oldChild. إذا كان newChild كائنًا من نوع [`DocumentFragment`](../documentfragment/)، يتم استبدال oldChild بجميع أطفال [`DocumentFragment`](../documentfragment/) الذين يتم إدراجهم بنفس الترتيب. إذا كان newChild موجودًا بالفعل في الشجرة، يتم إزالته أولاً. |
| [replaceData](../../com.aspose.html.dom/characterdata/replacedata/)(int, int, String) | استبدل الأحرف بدءًا من الإزاحة المحددة بوحدة 16 بت بالسلسلة المحددة. |
| [replaceWholeText](../../com.aspose.html.dom/text/replacewholetext/)(String) | يستبدل نص العقدة الحالية وجميع العقد النصية المتجاورة منطقيًا بالنص المحدد. تُزال جميع العقد النصية المتجاورة منطقيًا بما في ذلك العقدة الحالية ما لم تكن هي المستلم للنص المستبدل. |
| [splitText](../../com.aspose.html.dom/text/splittext/)(int) | يقسم هذه العقدة إلى عقدتين عند الإزاحة المحددة، مع إبقاء كلتاهما في الشجرة كأشقاء. |
| [subStringData](../../com.aspose.html.dom/characterdata/subStringdata/)(int, int) | يستخرج نطاقًا من البيانات من العقدة. |
| [toString](../../com.aspose.html.dom/characterdata/toString/)() | يعيد سلسلة تمثل هذه المثيلة. |

### انظر أيضًا

* class [CharacterData](../characterdata/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
