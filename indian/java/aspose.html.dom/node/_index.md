---
title: "Node क्लास"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.Node क्लास। Node इंटरफ़ेस पूरे Document Object Model के लिए मुख्य डेटा प्रकार है। यह दस्तावेज़ वृक्ष में एक एकल नोड का प्रतिनिधित्व करता है। जबकि Node इंटरफ़ेस को लागू करने वाले सभी ऑब्जेक्ट बच्चों को संभालने के लिए मेथड्स प्रदान करते हैं, सभी ऑब्जेक्ट्स के पास बच्चे नहीं हो सकते। उदाहरण के लिए Text नोड्स के पास बच्चे नहीं हो सकते और ऐसे नोड्स में बच्चों को जोड़ने से DOMException उत्पन्न होता है।"
type: docs

url: /hi/java/com.aspose.html.dom/node/
---
## Node class

Node इंटरफ़ेस पूरे Document Object Model के लिए मुख्य डेटा प्रकार है। यह दस्तावेज़ वृक्ष में एक एकल नोड का प्रतिनिधित्व करता है। जबकि Node इंटरफ़ेस को लागू करने वाले सभी ऑब्जेक्ट बच्चों को संभालने के लिए मेथड्स प्रदान करते हैं, सभी ऑब्जेक्ट्स के पास बच्चे नहीं हो सकते। उदाहरण के लिए, [`Text`](../text/) नोड्स के पास बच्चे नहीं हो सकते, और ऐसे नोड्स में बच्चों को जोड़ने से एक [`DOMException`](../domexception/) उत्पन्न होता है।

गुणधर्म [`nodeName`](./nodename/), [`nodeValue`](./nodevalue/) और attributes को इस तरह शामिल किया गया है कि विशिष्ट व्युत्पन्न इंटरफ़ेस में कास्ट किए बिना नोड जानकारी प्राप्त की जा सके। उन मामलों में जहाँ किसी विशिष्ट [`nodeType`](./nodetype/) के लिए इन गुणधर्मों का स्पष्ट मैपिंग नहीं है (उदाहरण के लिए, एक [`Element`](../element/) के लिए nodeValue या एक [`Comment`](../comment/) के लिए attributes), यह null लौटाता है। ध्यान दें कि विशेषीकृत इंटरफ़ेस अतिरिक्त और अधिक सुविधाजनक तंत्र रख सकते हैं जो संबंधित जानकारी को प्राप्त और सेट करने में मदद करते हैं।

```java
public abstract class Node : EventTarget, IXPathNSResolver
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Node इंटरफ़ेस की केवल‑पढ़ने योग्य baseURI प्रॉपर्टी उस दस्तावेज़ की पूर्ण बेस URL लौटाती है जिसमें नोड शामिल है। |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Node इंटरफ़ेस की केवल‑पढ़ने योग्य childNodes प्रॉपर्टी दिए गए तत्व के चाइल्ड नोड्स की एक लाइव [`NodeList`](../../com.aspose.html.collections/nodelist/) लौटाती है जहाँ पहला चाइल्ड नोड इंडेक्स 0 को सौंपा जाता है। चाइल्ड नोड्स में तत्व, टेक्स्ट और टिप्पणी शामिल हैं। |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) `Node` इंटरफ़ेस की केवल-पढ़ने योग्य firstChild प्रॉपर्टी नोड के वृक्ष में पहला बच्चा लौटाती है, या यदि नोड के पास कोई बच्चा नहीं है तो null। |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) `Node` इंटरफ़ेस की केवल-पढ़ने योग्य lastChild प्रॉपर्टी नोड का अंतिम बच्चा लौटाती है। यदि इसका पैरेंट एक तत्व है, तो बच्चा सामान्यतः एक element node, एक text node, या एक comment node होता है। यदि कोई बच्चा तत्व नहीं है तो यह null लौटाता है। |
| [getLocalName](../../com.aspose.html.dom/node/localname/) इस नोड के योग्य नाम का स्थानीय भाग लौटाता है। किसी भी प्रकार के नोड्स के लिए, जो [`ELEMENT_NODE`](./element_node/) और [`ATTRIBUTE_NODE`](./attribute_node/) नहीं हैं और जो DOM Level 1 विधि जैसे [`Document.createElement()`](../document/createelement/) से बनाए गए हैं, यह हमेशा null होता है। |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) Element.packageURI केवल‑पढ़ने‑योग्य प्रॉपर्टी तत्व का पैकेज URI लौटाती है, या null यदि तत्व किसी पैकेज में नहीं है। |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) पढ़ने-के-लिए-केवल nextSibling प्रॉपर्टी `Node` इंटरफ़ेस का, निर्दिष्ट नोड के पैरेंट के [`childNodes`](./childnodes/) में तुरंत बाद वाला नोड लौटाती है, या यदि निर्दिष्ट नोड पैरेंट एलिमेंट का अंतिम चाइल्ड है तो null लौटाती है। |
| abstract [getNodeName](../../com.aspose.html.dom/node/nodename/) पढ़ने-के-लिए-केवल nodeName प्रॉपर्टी Node का, वर्तमान नोड का नाम एक स्ट्रिंग के रूप में लौटाती है। |
| abstract [getNodeType](../../com.aspose.html.dom/node/nodetype/) अंतर्निहित ऑब्जेक्ट के प्रकार को दर्शाने वाला कोड। |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | nodeValue प्रॉपर्टी `Node` इंटरफ़ेस वर्तमान नोड का मान लौटाती है या सेट करती है। |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) पढ़ने‑के‑लिए‑केवल ownerDocument प्रॉपर्टी Node इंटरफ़ेस का नोड का शीर्ष‑स्तरीय दस्तावेज़ ऑब्जेक्ट लौटाती है। |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) पढ़ने-के-लिए-केवल parentElement प्रॉपर्टी `Node` इंटरफ़ेस का, DOM नोड का पैरेंट [`Element`](../element/) लौटाती है, या यदि नोड का कोई पैरेंट नहीं है या उसका पैरेंट DOM Element नहीं है तो null लौटाती है। |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) पढ़ने‑के‑लिए‑केवल parentNode प्रॉपर्टी Node इंटरफ़ेस का निर्दिष्ट नोड का पैरेंट DOM ट्री में लौटाती है। |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | prefix केवल‑पढ़ने योग्य प्रॉपर्टी निर्दिष्ट तत्व का पैकेज प्रीफ़िक्स लौटाती है, या null यदि कोई प्रीफ़िक्स निर्दिष्ट नहीं है। |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) पढ़ने-के-लिए-केवल previousSibling प्रॉपर्टी `Node` इंटरफ़ेस की, उसके पैरेंट के [`childNodes`](./firstchild/) सूची में निर्दिष्ट नोड से तुरंत पहले वाला नोड लौटाती है, या यदि निर्दिष्ट नोड उस सूची में पहला है तो null लौटाती है। |
| [textContent](../../com.aspose.html.dom/node/textcontent/) { get; set; } | textContent प्रॉपर्टी `Node` इंटरफ़ेस का, नोड और उसके वंशजों की टेक्स्ट सामग्री को दर्शाती है। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | addEventListener() मेथड [`EventTarget `](../eventtarget/) इंटरफ़ेस का एक फ़ंक्शन सेट करता है जो जब भी निर्दिष्ट इवेंट लक्ष्य को वितरित किया जाता है, कॉल किया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | appendChild() मेथड Node इंटरफ़ेस का एक नोड को निर्दिष्ट पैरेंट नोड के बच्चों की सूची के अंत में जोड़ता है। यदि दिया गया चाइल्ड दस्तावेज़ में मौजूदा नोड का रेफ़रेंस है, तो appendChild() इसे उसकी वर्तमान स्थिति से नई स्थिति में ले जाता है (नोड को उसके पैरेंट नोड से हटाने की कोई आवश्यकता नहीं है इससे पहले कि इसे किसी अन्य नोड में जोड़ें)। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/#clonenode)() | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/#clonenode_1)(bool) | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | निर्दिष्ट [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) पर एक इवेंट डिस्पैच करता है, (सिंक्रोनस रूप से) प्रभावित EventListeners को उचित क्रम में बुलाता है। सामान्य इवेंट प्रोसेसिंग नियम (कैप्चरिंग और वैकल्पिक बबलींग चरण सहित) उन इवेंट्स पर भी लागू होते हैं जो मैन्युअली [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) के साथ डिस्पैच किए जाते हैं। |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ऐप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित हैं। |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | hasChildNodes() मेथड Node इंटरफ़ेस का, यह दर्शाने वाला बूलियन मान लौटाता है कि दिया गया `Node` के पास चाइल्ड नोड्स हैं या नहीं। |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | insertBefore() मेथड Node इंटरफ़ेस का एक नोड को रेफ़रेंस नोड से पहले निर्दिष्ट पैरेंट नोड के चाइल्ड के रूप में डालता है। |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | isDefaultNamespace() मेथड Node इंटरफ़ेस का एक पैकेज URI को आर्ग्यूमेंट के रूप में स्वीकार करता है। यह एक बूलियन मान लौटाता है जो true होता है यदि पैकेज दिए गए नोड पर डिफ़ॉल्ट पैकेज है और नहीं तो false। |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | isEqualNode() मेथड `Node` इंटरफ़ेस का, दो नोड्स समान हैं या नहीं परीक्षण करता है। दो नोड्स समान तब होते हैं जब उनका प्रकार, परिभाषित विशेषताएँ (एलिमेंट्स के लिए, उनका ID, चाइल्ड्स की संख्या आदि), उनके एट्रिब्यूट्स मेल खाते हों, आदि। किन डेटा पॉइंट्स का मिलना आवश्यक है, यह नोड्स के प्रकार पर निर्भर करता है। |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | isSameNode() मेथड Node इंटरफ़ेस का एक लेगेसी उपनाम है === सख्त समानता ऑपरेटर का। अर्थात, यह परीक्षण करता है कि दो नोड समान हैं या नहीं (दूसरे शब्दों में, क्या वे एक ही ऑब्जेक्ट को रेफ़रेंस करते हैं)। |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | lookupNamespaceURI() मेथड Node इंटरफ़ेस का एक प्रीफ़िक्स को पैरामीटर के रूप में लेता है और यदि पाया जाए तो दिए गए नोड पर उससे संबंधित पैकेज URI लौटाता है (और यदि नहीं मिला तो null)। |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | lookupPrefix() मेथड Node इंटरफ़ेस का एक String लौटाता है जिसमें दिए गए पैकेज URI के लिए प्रीफ़िक्स होता है, यदि मौजूद हो, और यदि नहीं तो null लौटाता है। जब कई प्रीफ़िक्स संभव हों, तो पहला प्रीफ़िक्स लौटाया जाता है। |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | इस Node के नीचे स्थित सब‑ट्री की पूरी गहराई में सभी [`Text`](../text/) नोड्स को, एट्रिब्यूट नोड्स सहित, एक "सामान्य" रूप में रखता है जहाँ केवल संरचना (जैसे [`elements`](../element/), [`comments`](../comment/), [`processing instructions`](../processinginstruction/), [`CDATA sections`](../cdatasection/), और [`entity references`](../entityreference/)) ही [`Text`](../text/) नोड्स को अलग करती है, अर्थात् कोई आसन्न Text नोड्स या खाली Text नोड्स नहीं होते। यह उपयोग किया जा सकता है यह सुनिश्चित करने के लिए कि दस्तावेज़ का DOM दृश्य उसी तरह हो जैसा कि इसे सहेजा गया हो और पुनः लोड किया गया हो, और यह तब उपयोगी है जब ऐसे ऑपरेशन (जैसे XPointer [XPointer] लुकअप) जो किसी विशेष दस्तावेज़ ट्री संरचना पर निर्भर होते हैं, उपयोग किए जाने हों। यदि [`DOMConfiguration`](../../com.aspose.html/configuration/) ऑब्जेक्ट के "normalize-characters" पैरामीटर, जो [`Node.ownerDocument`](./ownerdocument/) से जुड़ा है, true है, तो यह मेथड Text नोड्स के अक्षरों को भी पूरी तरह सामान्य करेगा। |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Node इंटरफ़ेस का removeChild() मेथड DOM से एक चाइल्ड नोड हटाता है और हटाए गए नोड को लौटाता है। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | बच्चे की सूची में बच्चा नोड oldChild को newChild से बदलता है और oldChild नोड को लौटाता है। यदि newChild एक [`DocumentFragment`](../documentfragment/) ऑब्जेक्ट है, तो oldChild को सभी [`DocumentFragment`](../documentfragment/) बच्चों द्वारा बदला जाता है, जिन्हें उसी क्रम में सम्मिलित किया जाता है। यदि newChild पहले से ही वृक्ष में मौजूद है, तो उसे पहले हटा दिया जाता है। |
| [toString](../../com.aspose.html.dom/node/toString/)() | एक स्ट्रिंग लौटाता है जो इस उदाहरण का प्रतिनिधित्व करती है। |

## फ़ील्ड्स

| नाम | विवरण |
| --- | --- |
| const [ATTRIBUTE_NODE](../../com.aspose.html.dom/node/attribute_node/) | `Element` का एक [`Attribute`](../attr/)। |
| const [CDATA_SECTION_NODE](../../com.aspose.html.dom/node/cdata_section_node/) | एक [`CDATASection`](../cdatasection/), जैसे &lt;!CDATA[[ … ]]&gt;। |
| const [COMMENT_NODE](../../com.aspose.html.dom/node/comment_node/) | एक [`Comment`](../comment/) नोड, जैसे &lt;!-- … --&gt;। |
| const [DOCUMENT_FRAGMENT_NODE](../../com.aspose.html.dom/node/document_fragment_node/) | एक [`DocumentFragment`](../documentfragment/) नोड। |
| const [DOCUMENT_NODE](../../com.aspose.html.dom/node/document_node/) | एक [`Document`](../document/) नोड। |
| const [DOCUMENT_TYPE_NODE](../../com.aspose.html.dom/node/document_type_node/) | एक [`DocumentType`](../documenttype/) नोड, जैसे &lt;!DOCTYPE html&gt;। |
| const [ELEMENT_NODE](../../com.aspose.html.dom/node/element_node/) | एक [`Element`](../element/) नोड जैसे &lt;p&gt; या &lt;div&gt;। |
| const [ENTITY_NODE](../../com.aspose.html.dom/node/entity_node/) | एक [`Entity`](../entity/) नोड। |
| const [ENTITY_REFERENCE_NODE](../../com.aspose.html.dom/node/entity_reference_node/) | एक [`EntityReference`](../entityreference/) नोड। |
| const [NOTATION_NODE](../../com.aspose.html.dom/node/notation_node/) | एक [`Notation`](../notation/) नोड |
| const [PROCESSING_INSTRUCTION_NODE](../../com.aspose.html.dom/node/processing_instruction_node/) | एक XML दस्तावेज़ की [`ProcessingInstruction`](../processinginstruction/), जैसे &lt;?xml-stylesheet … ?&gt;। |
| const [TEXT_NODE](../../com.aspose.html.dom/node/text_node/) | एक [`Element`](../element/) या [`Attr`](../attr/) के भीतर वास्तविक [`Text`](../text/)। |

## टिप्पणियाँ

संदर्भ:

[DOM Standard](https://dom.spec.whatwg.org/) - defines a platform-neutral model for events, aborting activities, and node trees.[DOM Standard (DOM) # interface-node](https://dom.spec.whatwg.org/#interface-node).[GitHub](https://github.com/whatwg/dom) - repository hosts the DOM Standard.

### संबंधित देखें

* class [EventTarget](../eventtarget/)
* interface [IXPathNSResolver](../../com.aspose.html.dom.xpath/ixpathnsresolver/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
