---
title: "Attr वर्ग"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.Attr class. Attr इंटरफ़ेस एक Element ऑब्जेक्ट में एक attribute का प्रतिनिधित्व करता है। सामान्यतः attribute के लिए अनुमत मान दस्तावेज़ से जुड़े schema में परिभाषित होते हैं।"
type: docs

url: /hi/java/com.aspose.html.dom/attr/
---
## Attr class

Attr इंटरफ़ेस एक Element ऑब्जेक्ट में एट्रिब्यूट का प्रतिनिधित्व करता है। सामान्यतः एट्रिब्यूट के अनुमत मान दस्तावेज़ से जुड़े स्कीमा में परिभाषित होते हैं।

```java
public sealed class Attr : Node
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Node इंटरफ़ेस की केवल‑पढ़ने योग्य baseURI प्रॉपर्टी उस दस्तावेज़ की पूर्ण बेस URL लौटाती है जिसमें नोड शामिल है। |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Node इंटरफ़ेस की केवल‑पढ़ने योग्य childNodes प्रॉपर्टी दिए गए तत्व के चाइल्ड नोड्स की एक लाइव [`NodeList`](../../com.aspose.html.collections/nodelist/) लौटाती है जहाँ पहला चाइल्ड नोड इंडेक्स 0 को सौंपा जाता है। चाइल्ड नोड्स में तत्व, टेक्स्ट और टिप्पणी शामिल हैं। |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) [`Node`](../node/) इंटरफ़ेस की read-only firstChild प्रॉपर्टी ट्री में नोड का पहला चाइल्ड लौटाती है, या यदि नोड के कोई चाइल्ड नहीं हैं तो null लौटाती है। |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) [`Node`](../node/) इंटरफ़ेस की read-only lastChild प्रॉपर्टी नोड का अंतिम चाइल्ड लौटाती है। यदि इसका पैरेंट एक element है, तो चाइल्ड सामान्यतः एक element नोड, एक टेक्स्ट नोड, या एक कमेंट नोड होता है। यदि कोई चाइल्ड एलिमेंट नहीं हैं तो यह null लौटाती है। |
| [getLocalName](../../com.aspose.html.dom/attr/localname/) इस नोड के योग्य नाम का स्थानीय भाग लौटाता है। ELEMENT_NODE और ATTRIBUTE_NODE के अलावा किसी भी प्रकार के नोड्स और DOM Level 1 विधि जैसे Document.createElement() से बनाए गए नोड्स के लिए, यह हमेशा null रहता है। |
| [getName](../../com.aspose.html.dom/attr/name/) इस attribute का नाम लौटाता है। |
| [getNamespaceURI](../../com.aspose.html.dom/attr/packageuri/) इस नोड का पैकेज URI, या यदि निर्दिष्ट नहीं है तो null। |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) [`Node`](../node/) इंटरफ़ेस की read-only nextSibling प्रॉपर्टी निर्दिष्ट नोड के बाद उसके पैरेंट के [`childNodes`](../node/childnodes/) में तुरंत आने वाले नोड को लौटाती है, या यदि निर्दिष्ट नोड पैरेंट एलिमेंट में अंतिम चाइल्ड है तो null लौटाती है। |
| [getNodeName](../../com.aspose.html.dom/attr/nodename/) इस नोड का नाम, उसके प्रकार के आधार पर। |
| [getNodeType](../../com.aspose.html.dom/attr/nodetype/) अंतर्निहित ऑब्जेक्ट के प्रकार को दर्शाने वाला कोड। |
| [nodeValue](../../com.aspose.html.dom/attr/nodevalue/) { get; set; } | इस नोड का मान, उसके प्रकार के आधार पर। |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) पढ़ने‑के‑लिए‑केवल ownerDocument प्रॉपर्टी Node इंटरफ़ेस का नोड का शीर्ष‑स्तरीय दस्तावेज़ ऑब्जेक्ट लौटाती है। |
| [getOwnerElement](../../com.aspose.html.dom/attr/ownerelement/) वह Element नोड जिससे यह attribute जुड़ा है या यदि यह attribute उपयोग में नहीं है तो null। |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) [`Node`](../node/) इंटरफ़ेस की read-only parentElement प्रॉपर्टी DOM नोड के पैरेंट [`Element`](../element/) को लौटाती है, या यदि नोड का कोई पैरेंट नहीं है या उसका पैरेंट DOM Element नहीं है तो null। |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) पढ़ने‑के‑लिए‑केवल parentNode प्रॉपर्टी Node इंटरफ़ेस का निर्दिष्ट नोड का पैरेंट DOM ट्री में लौटाती है। |
| [getPrefix](../../com.aspose.html.dom/attr/prefix/) इस नोड का पैकेज प्रीफ़िक्स, या यदि निर्दिष्ट नहीं है तो null। जब इसे null पर सेट किया जाता है, तो इसका कोई प्रभाव नहीं पड़ता। |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) [`Node`](../node/) इंटरफ़ेस की read-only previousSibling प्रॉपर्टी उसके पैरेंट के [`childNodes`](../node/firstchild/) सूची में निर्दिष्ट नोड से तुरंत पहले वाले नोड को लौटाती है, या यदि निर्दिष्ट नोड सूची में पहला है तो null। |
| [getSpecified](../../com.aspose.html.dom/attr/specified/) यदि इस attribute को instance दस्तावेज़ में स्पष्ट रूप से मान दिया गया हो तो true, अन्यथा false। |
| [textContent](../../com.aspose.html.dom/attr/textcontent/) { get; set; } | यह एट्रिब्यूट इस नोड और उसके सभी वंशजों का टेक्स्ट कंटेंट लौटाता है। जब इसे null पर निर्धारित किया जाता है, तो इसे सेट करने से कोई प्रभाव नहीं पड़ता। सेट करने पर, इस नोड के सभी संभावित चाइल्ड हटाए जाते हैं और यदि नया स्ट्रिंग खाली या null नहीं है, तो उसे एकल Text नोड से प्रतिस्थापित किया जाता है जिसमें वह स्ट्रिंग हो। |
[getValue]
[setValue] On retrieval, the value of the attribute is returned as a String. |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | addEventListener() मेथड [`EventTarget `](../eventtarget/) इंटरफ़ेस का एक फ़ंक्शन सेट करता है जो जब भी निर्दिष्ट इवेंट लक्ष्य को वितरित किया जाता है, कॉल किया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | appendChild() मेथड Node इंटरफ़ेस का एक नोड को निर्दिष्ट पैरेंट नोड के बच्चों की सूची के अंत में जोड़ता है। यदि दिया गया चाइल्ड दस्तावेज़ में मौजूदा नोड का रेफ़रेंस है, तो appendChild() इसे उसकी वर्तमान स्थिति से नई स्थिति में ले जाता है (नोड को उसके पैरेंट नोड से हटाने की कोई आवश्यकता नहीं है इससे पहले कि इसे किसी अन्य नोड में जोड़ें)। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | निर्दिष्ट [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) पर एक इवेंट डिस्पैच करता है, (सिंक्रोनस रूप से) प्रभावित EventListeners को उचित क्रम में बुलाता है। सामान्य इवेंट प्रोसेसिंग नियम (कैप्चरिंग और वैकल्पिक बबलींग चरण सहित) उन इवेंट्स पर भी लागू होते हैं जो मैन्युअली [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) के साथ डिस्पैच किए जाते हैं। |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ऐप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित हैं। |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | hasChildNodes() मेथड Node इंटरफ़ेस का एक बूलियन मान लौटाता है जो दर्शाता है कि दिया गया [`Node`](../node/) के चाइल्ड नोड्स हैं या नहीं। |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | insertBefore() मेथड Node इंटरफ़ेस का एक नोड को रेफ़रेंस नोड से पहले निर्दिष्ट पैरेंट नोड के चाइल्ड के रूप में डालता है। |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | isDefaultNamespace() मेथड Node इंटरफ़ेस का एक पैकेज URI को आर्ग्यूमेंट के रूप में स्वीकार करता है। यह एक बूलियन मान लौटाता है जो true होता है यदि पैकेज दिए गए नोड पर डिफ़ॉल्ट पैकेज है और नहीं तो false। |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | isEqualNode() मेथड [`Node`](../node/) इंटरफ़ेस का दो नोड्स समान हैं या नहीं का परीक्षण करता है। दो नोड्स समान होते हैं जब उनका प्रकार समान हो, परिभाषित विशेषताएँ (elements के लिए, यह उनका ID, चाइल्ड की संख्या, आदि) मेल खाती हों, उनके attributes मेल खाते हों, आदि। किन डेटा बिंदुओं का मिलान आवश्यक है, यह नोड्स के प्रकार पर निर्भर करता है। |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | isSameNode() मेथड Node इंटरफ़ेस का एक लेगेसी उपनाम है === सख्त समानता ऑपरेटर का। अर्थात, यह परीक्षण करता है कि दो नोड समान हैं या नहीं (दूसरे शब्दों में, क्या वे एक ही ऑब्जेक्ट को रेफ़रेंस करते हैं)। |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | lookupNamespaceURI() मेथड Node इंटरफ़ेस का एक प्रीफ़िक्स को पैरामीटर के रूप में लेता है और यदि पाया जाए तो दिए गए नोड पर उससे संबंधित पैकेज URI लौटाता है (और यदि नहीं मिला तो null)। |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | lookupPrefix() मेथड Node इंटरफ़ेस का एक String लौटाता है जिसमें दिए गए पैकेज URI के लिए प्रीफ़िक्स होता है, यदि मौजूद हो, और यदि नहीं तो null लौटाता है। जब कई प्रीफ़िक्स संभव हों, तो पहला प्रीफ़िक्स लौटाया जाता है। |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | इस नोड के नीचे उप‑वृक्ष की पूरी गहराई में सभी [`Text`](../text/) नोड्स को, गुणधर्म नोड्स सहित, एक "सामान्य" रूप में रखता है जहाँ केवल संरचना (जैसे, [`elements`](../element/), [`comments`](../comment/), [`processing instructions`](../processinginstruction/), [`CDATA sections`](../cdatasection/), और [`entity references`](../entityreference/)) ही [`Text`](../text/) नोड्स को अलग करती है, अर्थात कोई सटे हुए टेक्स्ट नोड्स या खाली टेक्स्ट नोड्स नहीं होते। इसका उपयोग यह सुनिश्चित करने के लिए किया जा सकता है कि किसी दस्तावेज़ का DOM दृश्य उसी तरह हो जैसा कि उसे सहेजा गया हो और पुनः लोड किया गया हो, और यह तब उपयोगी होता है जब ऐसे संचालन (जैसे XPointer [XPointer] लुकअप) जो किसी विशेष दस्तावेज़ वृक्ष संरचना पर निर्भर करते हैं, उपयोग किए जाने हों। यदि [`DOMConfiguration`](../../com.aspose.html/configuration/) ऑब्जेक्ट के "normalize-characters" पैरामीटर, जो [`Node.ownerDocument`](../node/ownerdocument/) से जुड़ा है, सत्य है, तो यह विधि टेक्स्ट नोड्स के अक्षरों को भी पूरी तरह सामान्यीकृत कर देगी। |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Node इंटरफ़ेस का removeChild() मेथड DOM से एक चाइल्ड नोड हटाता है और हटाए गए नोड को लौटाता है। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | बच्चे की सूची में बच्चा नोड oldChild को newChild से बदलता है और oldChild नोड को लौटाता है। यदि newChild एक [`DocumentFragment`](../documentfragment/) ऑब्जेक्ट है, तो oldChild को सभी [`DocumentFragment`](../documentfragment/) बच्चों द्वारा बदला जाता है, जिन्हें उसी क्रम में सम्मिलित किया जाता है। यदि newChild पहले से ही वृक्ष में मौजूद है, तो उसे पहले हटा दिया जाता है। |
| [toString](../../com.aspose.html.dom/node/toString/)() | एक स्ट्रिंग लौटाता है जो इस उदाहरण का प्रतिनिधित्व करती है। |

### संबंधित देखें

* class [Node](../node/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
